# About this guide

This guide provides basic rooting procedure in details. If you are new, this is the right place to start.

# Requirements

### Software

You need to install `python 3`.

You also need to do the following after getting `python 3`:

```
pip install httpsig pyserial
```

If you have Windows PC, make sure your PATH environment is correct so you can run `python` and `pip` properly.

### Hardware

You need your DPT device, of course. And you need a microUSB cable that can connect your DPT to your computer.

You also need the DPT to be charged at least 80%.

# Steps

For the following steps, we assume your device boots up normally, and has connected to WiFi. We also assumed you installed the official DPA software, at default locations.

### 0x1 Validate Successful Connection

In your laptop/desktop terminal, run `python dpt-tools.py -ip <DPT ip address>` to validate a successful connection. 

For example, `python dpt-tools.py -ip 192.168.2.100`. You can find the ip address of DPT via your router, or in DPT settings.

You can also specify your id and key files by:
```
python dpt-tools.py -id <deviceid file path> -k <your key file path> -ip <ip address>
```
Please refer to [janten's dpt-rp1-py](https://github.com/janten/dpt-rp1-py) on how do you get `deviceid` and `key` file path for your device.

Then you will enter the interactive shell mode.

### 0x2 Get Diagnosis Mode and Patch Updater Script

Download [this PKG from this example](https://github.com/HappyZ/dpt-tools/blob/master/fw_updater_packer_by_shankerzhiwu/pkg_example/hack_basics/fw.pkg).
This PKG does three things: changing diagnosis password, enabling diagnosis mode without OTG cable, and patch the updater script. Unlike previous versions, this PKG you can flash as many times as you wanted, though not really necessary.

In the interactive shell, type `fw` and press Enter key.

It'll ask the file path of the PKG. Type the full file path, or drag the file into terminal. 

It'll ask you to confirm it is the correct file. Type `yes` and press Enter key.

Your DPT will say `preparing for the update...` and then the DPT will restart.

You will see multiple lines printing, starting with the LICENSE.

For every step, it will print the files being changed and pause for 30s. You can press the HOME key to bypass the waiting. 

Note: In any case you find the printed message is weird, or errors happen that you see on the screen, you can press POWER key to roll back the original files and exit safely.

Note2: Absolute do NOT try to decompile the PKG on your computer via the unpack tool in the script.

### 0x3 Obtain Android ADB Access (Optional, Subject to Change)

If you want to install customized apps on your own, proceed. Otherwise you can stop here, and wait for flash-able PKGs coming out.

Make sure your system version is `1.4.01.16100` (for RP1) or `1.4.02.09061` (for CP1). If not, wait for corresponding modifications out.

You will need to modify your Android boot partition. Flashing the modded `boot.img` ***may*** disable the DPA connection via USB cable (but wireless still works with DPA). After making all changes to the system, you can restore your original `boot.img` if you want USB connection working again, but losing mass storage and ADB.

Download `FwUpdater.pkg` from this [example](https://github.com/HappyZ/dpt-tools/tree/master/fw_updater_packer_unpacker/pkg_example/flashable_mod_boot_img).

Boot into normal system, type `fw` in the tool (`python dpt-tools.py -ip xxx`) to update **with the downloaded PKG***. After update, it will say `update failure`, but it is actually flashed.

And you can run `adb devices` on your computer to see if your DPT appears. To address "unauthorized" issue, do the following. On your laptop/desktop, (Mac or Linux):
```
mv ~/.android/adbkey ~/.android/adbkey_bak
cp python_api/assets/adbkey ~/.android/adbkey
adb kill-server
adb devices
```
(Windows should do similar thing but at `C:\Users\<user profile>\.android\`)

### 0x4 Obtain Android Root Access (Optional, Subject to Change)

Download `FwUpdater.pkg` from this [example](https://github.com/HappyZ/dpt-tools/blob/master/fw_updater_packer_unpacker/pkg_example/flashable_supersu/).

Boot into normal system, use `fw` in the tool to update **with the downloaded PKG***. After update, it will say `update failure`, but it is actually flashed.

After then, you can do `adb shell` and then type `su` to verify if you have obtained the sudo access. You can now use `adb install` to install any packages. However, it does appear that all third party apps have super small font. 
