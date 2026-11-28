---
title: "Bypassing OEM Restrictions: How We Brought Circle to Search to Third-Party Android Launchers"
date: 2026-11-21
tags: [case-study, guide]
publish_external: true
---

# Bypassing OEM Restrictions: How We Brought Circle to Search to Third-Party Android Launchers

If you use a third-party launcher on modern [[Android]]—whether it's Nova, Lawnchair, Niagara, or a custom minimalist launcher—you've likely hit the frustrating OEM wall: **Circle to Search (CTS) stops working the moment you set a non-stock launcher as default.**

On [[Xiaomi]]'s [[HyperOS]], Samsung's One UI, and other OEM skins, OEMs tightly couple the long-press gesture on the navigation bar pill to their stock launcher package (e.g., `com.miui.home`). As soon as you switch launchers, the system disables the gesture trigger or locks it away.

When building [[Sans Launcher]] ([GitHub](https://github.com/nichsedge/sanslauncher)), our distraction-free, high-performance Android launcher, we refused to accept losing Circle to Search. 

Here is a deep technical breakdown of why this happens, how Google's Circle to Search works under the hood, and how we bypassed OEM restrictions using direct low-level Binder IPC in [[Kotlin]].

---

## 1. The Anatomy of Circle to Search (Omni)

Contrary to popular belief, Circle to Search is **not** an exclusive private binary baked exclusively into Google Pixel or Samsung system apps. 

It is a contextual visual search feature provided by the Google App (`com.google.android.googlequicksearchbox`), interfaced through Android's internal `IVoiceInteractionManagerService`.

When you long-press the navigation handle on supported devices:
1. SystemUI or the stock launcher captures the long-press event.
2. It constructs an IPC session request payload.
3. It dispatches a Binder transaction directly to the system's `voiceinteraction` service with a specific entrypoint argument called **Omni** (`omni.entry_point`).
4. Google App receives the callback with screen assist metadata (`SHOW_WITH_ASSIST | SHOW_WITH_SCREENSHOT`), takes the screen capture, and renders the interactive frosted-glass selection overlay.

---

## 2. The OEM Problem: Why Third-Party Launchers Break

OEMs enforce artificial software moats. In HyperOS and One UI:
- Gesture navigation and the bottom pill are managed inside the OEM's proprietary Recents/Launcher component (`com.miui.home`).
- Third-party launchers are relegated to standard user-space home activities (`android.intent.category.HOME`).
- Because Android disables stock gesture bar hooks when an alternative launcher is active, the OEM navigation bar simply stops listening for the long-press gesture on the home handle.

There is no standard public Android SDK API (like `Intent.ACTION_CIRCLE_TO_SEARCH`) to invoke CTS. If you want to trigger it from a custom launcher, you must speak directly to the underlying Binder service.

---

## 3. The Solution: Low-Level Binder Invocation

Android's `IVoiceInteractionManagerService` exposes an internal IPC transaction: `TRANSACTION_SHOW_SESSION_FROM_SESSION` (transaction ID `3`).

By reflecting on `android.os.ServiceManager` to retrieve the `voiceinteraction` IBinder handle, we can manually marshal a Parcel containing:
1. Google's private Omni entrypoint key: `omni.entry_point = 1` (`OMNIENT_ENTRYPOINT_LONG_PRESS_NAV_HANDLE`).
2. Current monotonic invocation timestamp: `invocation_time_ms = SystemClock.elapsedRealtime()`.
3. Required Assist flags: `SHOW_WITH_ASSIST (1) | SHOW_WITH_SCREENSHOT (2) | SHOW_SOURCE_ASSIST_GESTURE (4) = 7`.

### The Core Implementation (`CircleToSearchHelper.kt`)

```kotlin
package com.sans.launcher

import android.content.Context
import android.os.Bundle
import android.os.IBinder
import android.os.Parcel
import android.os.SystemClock
import android.util.Log

object CircleToSearchHelper {
    private const val TAG = "SansCircleToSearch"
    private const val BINDER_DESCRIPTOR = "com.android.internal.app.IVoiceInteractionManagerService"
    private const val TRANSACTION_SHOW_SESSION_FROM_SESSION = 3
    private const val INVOCATION_TIME_MS_KEY = "invocation_time_ms"
    private const val CS_KEY = "omni.entry_point"
    private const val OMNIENT_ENTRYPOINT_LONG_PRESS_NAV_HANDLE = 1

    // VoiceInteractionSession flags:
    // SHOW_WITH_ASSIST (1) | SHOW_WITH_SCREENSHOT (2) | SHOW_SOURCE_ASSIST_GESTURE (4)
    private const val FLAGS = 7

    fun launch(context: Context): Boolean {
        return try {
            val serviceManagerClass = Class.forName("android.os.ServiceManager")
            val getServiceMethod = serviceManagerClass.getDeclaredMethod("getService", String::class.java)
            val service = getServiceMethod.invoke(null, "voiceinteraction") as? IBinder
                ?: run {
                    Log.e(TAG, "voiceinteraction service not found")
                    return false
                }

            val sessionArgs = Bundle().apply {
                putLong(INVOCATION_TIME_MS_KEY, SystemClock.elapsedRealtime())
                putInt(CS_KEY, OMNIENT_ENTRYPOINT_LONG_PRESS_NAV_HANDLE)
            }

            val data = Parcel.obtain()
            val reply = Parcel.obtain()
            try {
                data.writeInterfaceToken(BINDER_DESCRIPTOR)
                data.writeStrongBinder(null)
                data.writeInt(1)
                sessionArgs.writeToParcel(data, 0)
                data.writeInt(FLAGS)
                data.writeString(context.attributionTag)

                val status = service.transact(TRANSACTION_SHOW_SESSION_FROM_SESSION, data, reply, 0)
                reply.readException()
                val ret = reply.readInt()
                Log.i(TAG, "transact returned status=$status ret=$ret")
                status && ret != 0
            } finally {
                data.recycle()
                reply.recycle()
            }
        } catch (e: Exception) {
            Log.e(TAG, "Failed to launch Circle to Search", e)
            false
        }
    }
}
```

When this runs, logcat prints:
```text
I SansCircleToSearch: launch called
I SansCircleToSearch: transact returned status=true ret=1
```
`ret=1` confirms the system service accepted the call and fired Google's Circle to Search overlay instantly.

---

## 4. Solving the "Blurred Shade" UX Race Condition

Once the low-level binder call worked, we wanted users to be able to trigger Circle to Search from anywhere—including from a **Quick Settings Tile** in the notification shade.

However, a nasty timing issue emerged:
- When tapping a Quick Settings tile, Android's notification shade is pulled down over the screen.
- If you invoke `CircleToSearchHelper.launch()` immediately, Google App takes a screenshot of the **notification shade itself**, completely obscuring the app you wanted to search!

### The Two-Fold Fix:

1. **`startActivityAndCollapse` on Android 14+**:
   In `CircleToSearchTileService`, we use Android's modern `PendingIntent`-based collapse API:
   ```kotlin
   if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE) {
       val pendingIntent = PendingIntent.getActivity(
           this,
           0,
           intent,
           PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
       )
       startActivityAndCollapse(pendingIntent)
   }
   ```

2. **The Invisible Delayed Trampoline (`AssistActivity`)**:
   We trampoline through a lightweight, completely transparent, non-history Activity (`Theme.Translucent.NoTitleBar`) with an intentional `400ms` collapse delay:

   ```kotlin
   class AssistActivity : Activity() {
       private val handler = Handler(Looper.getMainLooper())
       private val launchRunnable = Runnable {
           CircleToSearchHelper.launch(this)
           finish()
       }

       override fun onCreate(savedInstanceState: Bundle?) {
           super.onCreate(savedInstanceState)
           val delay = intent.getLongExtra(EXTRA_DELAY_MS, 0L)
           if (delay > 0) {
               handler.postDelayed(launchRunnable, delay)
           } else {
               CircleToSearchHelper.launch(this)
               finish()
           }
       }
   }
   ```

The `400ms` window allows HyperOS / AOSP to finish the notification shade slide-up animation. By the time `launch()` executes, the screen underneath is fully exposed and ready for visual search.

---

## 5. Three Ways We Expose It to Users

In Sans Launcher, users get access to Circle to Search through three seamless vectors:

1. **In-Launcher Search Bar Quick Action**: A dedicated search icon right on the home screen query bar triggers CTS with zero delay.
2. **Global Quick Settings Tile (`CircleToSearchTileService`)**: Accessible from any app or game with one swipe down from the status bar.
3. **Hardware / Digital Assistant Gesture Binding (`AssistActivity`)**:
   By adding `<action android:name="android.intent.action.ASSIST" />` to `AssistActivity` in `AndroidManifest.xml`, users can set Sans Launcher as their default Digital Assistant app. Long-pressing the power button, double-tapping the back of the phone, or corner-swiping immediately triggers Circle to Search anywhere in the OS.

---

## Conclusion & Code

You do not have to give up Circle to Search just because you prefer a custom launcher or because your OEM disabled the navigation bar gesture. 

With direct Binder IPC, proper parcel formatting, and a small timing trampoline, third-party launchers can restore full Circle to Search capabilities without root, without Magisk modules, and without modified APKs.

- **Repository**: [https://github.com/nichsedge/sanslauncher](https://github.com/nichsedge/sanslauncher)
- **License**: MIT
- **Architecture**: 100% Kotlin, Jetpack Compose, Unidirectional Data Flow, Zero Third-Party Bloat
