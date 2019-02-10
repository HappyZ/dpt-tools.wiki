Here is a list of PKGs you can flash made by me. Unless specified, all PKGs here can be flashed multiple times, and after flashing, you will receive a note saying failed, but they are actually applied.

# Prerequisite

`patch-updater-bash` has been performed in diagnosis mode (version after 02/09/2019).


# List


1. [Boot image mod](https://github.com/HappyZ/dpt-tools/tree/master/fw_updater_packer_unpacker/pkg_example/flashable_mod_boot_img). 
Enabled ADB. Suitable for `1.4.01.16100` (for RP1) or `1.4.02.09061` (for CP1).
2. [Root in Android](https://github.com/HappyZ/dpt-tools/blob/master/fw_updater_packer_unpacker/pkg_example/flashable_supersu/). Install SuperSU (no APK, binary executables only).
3. [Bluetooth HID](https://github.com/HappyZ/dpt-tools/tree/master/fw_updater_packer_unpacker/pkg_example/flashable_bluetooth_hid). Enable Bluetooth HID so you can connect to keyboard input via bluetooth. However, this will disable Bluetooth connections through DPA. 