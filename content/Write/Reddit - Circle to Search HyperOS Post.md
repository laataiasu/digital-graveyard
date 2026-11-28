---
title: "Reddit - Circle to Search HyperOS Post"
date: 2026-11-21
tags: [note]
publish_external: false
---

# TITLE (Pick one):
Fixed: How we brought Circle to Search to third-party launchers on HyperOS (No Root)

---

# REDDIT POST BODY (Markdown):

If you've ever tried using a third-party launcher on HyperOS (Nova, Lawnchair, Niagara, etc.), you probably ran into Xiaomi's classic restriction: **Circle to Search stops working the second you switch away from `com.miui.home`.**

Xiaomi ties the navigation pill long-press strictly to the stock launcher. Once you set another launcher as default, HyperOS simply kills the gesture trigger.

When building [Sans Launcher](https://github.com/nichsedge/sanslauncher) (an open-source minimalist launcher), we didn't want to give up Circle to Search just because HyperOS blocked it.

### How We Solved It (No Root, No Magisk)
Contrary to popular belief, Circle to Search isn't an exclusive OEM binary—it's managed by Google App via Android's internal `IVoiceInteractionManagerService`.

We bypassed Xiaomi's lock by implementing a low-level Binder IPC call in Kotlin:
1. Querying the `voiceinteraction` service directly via `ServiceManager`.
2. Dispatching transaction `TRANSACTION_SHOW_SESSION_FROM_SESSION` with Google's private bundle key `omni.entry_point = 1`.
3. Creating a **Quick Settings Tile** and an **Assist shortcut** that triggers it cleanly from anywhere in the OS without needing Xiaomi's nav bar gesture.

We also fixed the race condition where triggering CTS from the Quick Settings tile would screenshot the blurred notification shade instead of the app underneath (using a 400ms invisible trampoline activity).

---

### Links & Code
- 📖 **Full Technical Deep-Dive on Medium**: https://medium.com/@nichsedge/bypassing-oem-restrictions-how-we-brought-circle-to-search-to-third-party-android-launchers-2f12ece748e5
- ⚡ **Open Source Repository & APK**: https://github.com/nichsedge/sanslauncher
