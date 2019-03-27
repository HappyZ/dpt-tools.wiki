# Introduction
[KOReader](https://github.com/koreader/koreader) is a document viewer application, originally created for Kindle e-ink readers. It currently runs on Kindle, Kobo, PocketBook, Ubuntu Touch and Android devices. The supported document formats include PDF, DjVu, CBT, CBZ, ePub, fb2, mobi, doc, chm and plain text.

# Download and Install
Check [this link](https://github.com/koreader/koreader/releases) and find the latest koreader-android-arm-linux-androideabi apk (must be newer than v2019.01.1). Nightly build like [this one](http://build.koreader.rocks/download/nightly/v2019.01.1-3-gab09ded_2019-01-11/koreader-android-arm-linux-androideabi-v2019.01.1-3-gab09ded_2019-01-11.apk) or newer versions would also work.

Make sure adb deamon running on your DPT-RP1, connect it to your computer through USB. run 
```
adb install -r koreader-android-arm-linux-androideabi-v2019.01.1-3-gab09ded_2019-01-11.apk
```
The output should be like this:
```
koreader-android-arm-linux-androideabi...d. 5.6 MB/s (31220939 bytes in 5.289s)
	pkg: /data/local/tmp/koreader-android-arm-linux-androideabi-v2019.01.1-3-gab09ded_2019-01-11.apk
Success
```

# Modify DPT-RP1 Launcher
This is optional, as you can install [the launcher](https://github.com/HappyZ/dpt-tools/wiki/Suggested-Launcher-Mod) and directly find the app from the launcher. 

Refer to [DIY Launcher App, ADB Tricks](https://github.com/HappyZ/dpt-tools/wiki/ADB-Tricks,-DIY-Launcher-App) about DPT-RP1 launcher. Here are the steps specific to KOReader.

Re-mount your system to be writable (requiring sudo), and then use `NoteCreator` as a template:

```
> adb shell
$ su
# mount -o rw,remount /system
# cd /etc/dp_extensions
# cp -R NoteCreator KOReader
# cd KOReader
```

Then we need to change the filenames:
```
# for xml in NoteCreator_*.xml; do mv ${xml} KOReader_${xml#NoteCreator_}; done
# mv ic_homemenu_createnote.png ic_homemenu_koreader.png
```

Finally, we need to edit each file (use `busybox vi file/path/filename`):
1. Edit the file KOReader_extension.xml:
```
<?xml version="1.0" encoding="utf-8"?>

<Application name="NoteCreator" type="System" version="2">
    <LauncherEntry name="KOReader" category="Launcher" uri="intent:#Intent;launchFlags=0x10000000;component=org.koreader.launcher/.MainActivity;end" string="STR_ICONMENU_9999" icon="ic_homemenu_koreader.png" order="999"/>
</Application>
```
2. Edit each `KOReader_strings-****.xml`:
```
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <string name="STR_ICONMENU_9999">KOReader</string>
</resources>
```
3. You can upload a different png for icon `ic_homemenu_koreader.png` (must be 220x120 size)
4. Make sure the files under `KOReader` are all permission `0644` (`ls -la /etc/dp_extensions/KOReader/*` and `chmod 0644 /etc/dp_extensions/KOReader/*`).
5. (do so only if you reboot and applauncher crashed:) Remove the database (cache) from the Extension Manager and allow it to rebuild the database:
```
# cd /data/system
# mv ExtMgr.db ExtMgr.db_bak
# mv ExtMgr.db-journal ExtMgr.db-journal_bak
```
6. Reboot

After these steps, push the top button of DPT-RP1 and you should see the `KOReader` item in the launchpad.

# Adjust KOReader for DPT-RP1
Launch KOReader, tap the topmost part of the screen to invoke the setup menu.
1. Select the `Screen` item, make sure `Color rendering` not selected and `Keep screen on` selected.

![Setup > Screen](https://user-images.githubusercontent.com/45836108/52120481-65984900-2657-11e9-8725-590d8e7b40c4.png)

2. Select the `Screen > Screen DPI`, hold the `Custom DPI` item and set it to 200.

![Setup > Screen > Screen DPI](https://user-images.githubusercontent.com/45836108/52120461-5c0ee100-2657-11e9-9fe3-773e37284eff.png)

3. When open a PDF file for the first time, the default view mode is `scroll`, switch it to `page`.

![View mode](https://user-images.githubusercontent.com/45836108/52121525-dee56b00-265a-11e9-9fb8-2042a7ee6793.png)