# Sovereign — Beta Channel (private)

Private distribution for Sovereign beta testers. **This is experimental software that
modifies your phone's boot image. Read all of this before you flash anything.**

## ⚠️ Honest status
Sovereign beta is **still being finished.** On-device root works and is proven on a
Pixel 7 (panther), but there is more to do (wider device support, a one-tap in-app
revert). Treat this as experimental and flash deliberately.

## Device support
- **Tested: Pixel 7 (panther), current build only.**
- Any other Pixel model or build is **untested** — do **not** flash unless you are
  experienced and ready to recover your device.

## Before you start
- **Unlocked bootloader required.** Unlocking **erases all your data** — back up first.
- Keep a **stock `init_boot.img` for your exact build** on hand so you can recover.
- Don't use a phone you can't afford to be without.

## Install the app
1. Download `Sovereign-1.1.10-beta.apk` from the latest Release.
2. Install it (allow installs from your browser / files app).

## Get root (flash)
Use the app's built-in **Boot Image Patcher**:
1. Open the Boot Image Patcher in the app.
2. Pick your **stock `init_boot.img`**.
3. Let it patch, then export the patched image.
4. Reboot to the bootloader and flash **init_boot only**:
   ```
   fastboot flash init_boot patched_init_boot.img
   fastboot reboot
   ```
- **Only ever flash `init_boot`. Never flash `vbmeta` with verification disabled** —
  that can break `/data`.

## If it bootloops (recovery)
Reflash your stock `init_boot` and reboot:
```
fastboot flash init_boot stock_init_boot.img
fastboot reboot
```
Flashing `init_boot` is reversible — your data stays safe **as long as you never
touched `vbmeta`.**

## Report problems
Found a bug, or a device that doesn't boot? Tell the team **before** flashing anything
else, and include your device model and build number.

---
*Build 1.1.10-beta (versionCode 40). Signed with the Sovereign release key.*
