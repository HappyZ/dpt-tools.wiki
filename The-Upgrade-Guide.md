# About this guide

Upgrade via official approach may affect your rooted device. Therefore, here is the guide with modified PKG.

If you are new, go to the [basic hack](https://github.com/HappyZ/dpt-tools/wiki/The-Ultimate-Rooting-Guide). If you already hacked your device, it is not necessary to redo the hack unless told so.

NOTE: Sony has [announced](https://www.sony.jp/digital-paper/info/20190617.html) there's a problem with 1.6.00.15110. Please stop updating to this version.

# Assumptions
This guide assumes you are already familiar with `python dpt-tools.py`. Also we assume you already hacked your device. It does not matter what version you are on currently.

# Upgrade Process

## Preparation (except for method 1)

Download the PKG of the desired version:
* ~~[1.6.00.15110 from mega.nz](https://mega.nz/#F!fKZTQaSb!wkXMplGV5ss6Bxv6WaWU4Q)~~
  * this mod contains the adbd with root in boot img
  * it also adds modified AppLauncher with the app drawer as well as the android settings

If you were using mass storage, please clear everything in mass storage to prevent update failure due to insufficient space.

Finally, always make a backup of all your documents before you update.
**And remember that just syncing the DPT with your PC does not automatically backup your documents!**


```
Method 1 is not a clean install and may have unknown crashes.

Methods 2 and 3 will wipe the entire system partition, so you will need to re-install your apps.
```

## Method 1

This method should not wipe your apps and data, but always remember to backup first.

Step 1: do the official update (you can only do it exactly ONCE). It will remove adb functions and AppLauncher will likely crash.

Step 2: re-do the 3rd and 4th step from [this guide](https://github.com/HappyZ/dpt-tools/wiki/The-Ultimate-Rooting-Guide#0x3-obtain-android-adb-root-access)

Step 3: after getting back adb, re-apply [the AppLauncher mod](https://github.com/HappyZ/dpt-tools/wiki/Suggested-Launcher-Mod)

Enjoy.


## Method 2: if you can still get into normal system

Run `python dpt-tools.py` and type `fw`.

Enter the absolute file path of the downloaded `FwUpdater.pkg`.

Fingers crossing, and wait for it reboots.

If you have never updated to the latest firmware before, it will say "update successful". Otherwise, it will say "failed" but it is actually updated.

Enjoy.


## Method 3: if you can get into diagnosis mode

This is more like a recovery method. 

Run `python dpt-tools.py --diagnosis`, and follow the instruction to get into diagnosis mode.

Enter `install-pkg` and your PC will see the mass storage drive. Put the downloaded `FwUpdater.pkg` into the drive. Eject the drive, and follow the instruction.

Enjoy.


### Optional Readings

To independently restore `boot.img` or `system.img`, use `restore-boot-img` or `restore-system-img` and follow the instruction.

Note: since 05/17/2019, it is required to use name `boot.img` or `system.img` in the drive to make it work.

For `system.img`, when it asks you about `sparse image`, try to say `yes` first. If errors occur, try again and say `no`. 


# After Updates

## Getting back `su`

Download this [FwUpdater.pkg](https://github.com/HappyZ/dpt-tools/blob/master/fw_updater_packer_unpacker/pkg_example/flashable_supersu/FwUpdater.pkg) and use `fw` to update.

## Halting at `waiting..` with a `cancel` button

If it halts at `waiting..` with a `cancel` button, it means it misses a system folder named `Note`. To solve this, you need to press `cancel` (wait for a minute or two) and then reset the device.

After reset, when it asks you about default launcher, use `DigitalPaperApp`.

## AppLauncher crashes

Re-do [the launcher mod](https://github.com/HappyZ/dpt-tools/wiki/Suggested-Launcher-Mod). It happened because even though system partition is changed, data partition remained untouched (so do ExtMgr.db and ExtMgr.db-journal). Since I added the launcher mod to the system, to solve the crash, you need to overwrite `ExtMgr.db` and `ExtMgr.db-journal` as suggested in [the launcher mod](https://github.com/HappyZ/dpt-tools/wiki/Suggested-Launcher-Mod).

## Changing pen color does not work

Or equivalently the setting of pen color is empty. To solve this, you have to reset the device by going to "System Settings" and then "Initialize DPT". Before doing so, back up your documents.

## Weird issues on other crashes
Well, reset. If you can't get into the original system and use system settings to reset, then go to diagnosis mode and reset from there. Ways to reset is written in another wiki page.