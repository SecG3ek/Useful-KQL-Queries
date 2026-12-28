🚨 Threat alert: CryRaster / CryBound RAT ⚠️

SafeDep has documented CryRaster, a malware campaign that hid a full Windows installer inside the metadata of an SVG image on npm.

The attack was split across three packages: one held the encrypted payload, one decrypted it, and one was meant to launch it. No single package looked like the whole attack.

The end result is CryBound, a remote access trojan sold by subscription. It targets browser passwords, Discord accounts and crypto wallets, and it can stream the screen, webcam and microphone.

What defenders can do now:

🔹 Search projects and lockfiles for raster-svg, raster-decode and raster-run

🔹 Block breakingxz[.]lat and artxz[.]lat

🔹 Hunt for advapi32.dll loading from a user profile folder

🔹 Look for a "SecurityHealthSystray" Run key under HKCU

🔹 If the installer ran, isolate the machine and reset credentials from a clean one

***The packages have been removed from npm, but the technique is easy to reuse under new names. Behavior-based detections will outlast any hash list.***
