Here is a list of PKGs you can flash made by me. Unless specified, all PKGs here can be flashed multiple times, and after flashing, you will receive a note saying failed, but they are actually applied.

# Prerequisite

Updater script has been patched (versions after 02/09/2019).

Note: Windows users, you may have patched the updater script manually in python script, but please double check if your device can get into diagnosis mode normally after the patch. If you edited the script with your notepad in Windows, it may alternate the newline `\n` into `\r\n` in the script which halts the system in diagnosis mode, i.e., brick.



# Installation

Just download a PKG and use `fw` in the `dpt-tools.py` (DPT in normal boot up)


# List


1. [Boot img mod to enable ADB for v 1.6.03.09261](https://github.com/HappyZ/dpt-tools/blob/f8f80741ab16f4291092172d0ae4fe888cf1f2c5/fw_updater_packer_unpacker/pkg_example/flashable_mod_boot_img_1.6.03.09261/FwUpdater.pkg). Historical versions please refer to [here](https://github.com/HappyZ/dpt-tools/wiki/The-Ultimate-Rooting-Guide#0x3-obtain-android-adb-root-access), or [here](https://github.com/HappyZ/dpt-boot-img)
2. [Root in Android](https://github.com/HappyZ/dpt-tools/blob/master/fw_updater_packer_unpacker/pkg_example/flashable_supersu/). Install SuperSU (no APK, binary executables only).
3. [Bluetooth HID](https://github.com/HappyZ/dpt-tools/tree/master/fw_updater_packer_unpacker/pkg_example/flashable_bluetooth_hid). Enable Bluetooth HID so you can connect to keyboard input via bluetooth. However, this will disable Bluetooth connections through DPA. If you cleared Dalvik cache, then you need the original Bluetooth first to create a valid dex and then use this. Looks like it has some problems for someone in [this issue](https://github.com/HappyZ/dpt-tools/issues/66).

# Officials
These are the official PKGs except I disabled the version check so you can flash any you'd like. Just make sure you are flashing the right PKG for your device model.
1. [Official CP1 v1.4.02.09061](https://mega.nz/#F!qexz1QwL!mRBd10n6xFtqeLnE18q5qg) from mega.nz
2. [Official RP1 v1.4.01.16100](https://mega.nz/#F!iSgT2YjR!MRneJGc8z0ouaMi0bHV0Lw) from mega.nz
3. ~Official CP1/RP1 v1.6.00.15110 from mega.nz~ (official PKG has bugs, no longer provided)
4. [Official CP1/RP1 v1.6.02.06240](https://mega.nz/#F!CfwVQYTQ!3rEmLucFKgV-opH7LAHwJA) from mega.nz
5. [Official CP1/RP1 v1.6.03.09261](https://mega.nz/#F!zKR2gYLC!8nxpdFNWbZ-sQnBnbaKKYA) from mega.nz
6. [Official CP1/RP1 v1.6.50.14130](https://mega.nz/folder/WGgSGSoY#ScSQg1l-uTGaE1Ntp-irdQ) from mega.nz

To recover to the official image, if you cannot boot into normal system and use `fw`, then follow [issue #31](https://github.com/HappyZ/dpt-tools/issues/31). Note: when it asks for if you offer the sparse image, say `yes` if you get the `system.img` from the official PKG!! Multiple people brick their device by saying `no`.