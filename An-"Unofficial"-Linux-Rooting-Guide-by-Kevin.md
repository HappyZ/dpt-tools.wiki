This is being run on a Devuan ASCII 2.0 distribution, up to date.
Running Python 3.5.  I had the thing connected via USB the entire time.

0) Note that you need python3 pip installer.
Devuan by default doesn't seem to install pip for python3.
sudo apt-get install python3-pip

1) Connect it to wifi and get the IP address.
Note that we DO NOT use the device in access point mode.
Get the device on your own network.
This is one of the most braindead things about the DPT-RP1.
I have to preauthenticate a Wifi device and this is configured ... using Wifi.
Thanks assholes.

2) Check that you can get to it, browse to that ip address, port 8080.
It should give some cryptic errors, but definitely something

3) Use the https://github.com/janten/dpt-rp1-py tools to extract the client-id and key.
Stash these in some directory in your home.  (I used ~/DPThorseshit)
Inspection of the source reveals that the subsequent tools look in ~/.dpapp for deviceid.dat and privatekey.dat.  
You won't need to give explicit -id and -k arguments if you follow this convention.

4) Now we follow the steps EXACTLY as given at
https://github.com/HappyZ/dpt-tools/wiki/The-Ultimate-Rooting-Guide

NOTES:
a) Connect to the device using https://github.com/HappyZ/dpt-tools
E.g.
python3 dpt-tools.py -ip x.x.x.x -id ~/DPThorseshit/client_id -k ~/DPThorseshit/key

where x.x.x.x is the IP4 address of your DPT.

b) Make sure to be running as root locally for the diagnosis step, because you need root access to get the tty!
Alternatively, you can chmod a+rw /dev/ttyACM0 as superuser.
My distro put the device at /dev/ttyACM0

c) Once you've completed the patch-updater-bash step, type "Exit" within the DPT shell.
d) Then press the reset nub once (next to the power button, simple press)
e) Turn the device back on using the power button (simple press)

I verify that it works.
You can verify the version ID for the next step in Settings/About The Device

5) Next go to https://github.com/HappyZ/dpt-tools/wiki/PKGs-I-Made
and grab the Boot image mod, FwUpdater.pkg.

6) Run dpt-tools.py again, with the DPT itself in normal mode.
Use the fw tool with this pkg you just downloaded.
It will chill at "Preparing for update..." for a bit, even while the fw tool inside says Success.
Stay cool.
The DPT system will reboot, display some bars growing on the left side downward, flash a lol screen by HappyZ, and then drop you back into normal mode.

7) Download and install the Android SDK on your linux box.  Platform tools at a bare minimum.  You need the adb tool.

8) To get adb shell access to the device, follow the steps at https://github.com/HappyZ/dpt-tools/wiki/The-Ultimate-Rooting-Guide 0x5, for "unauthorized access."
I had to run this as root, even when I did chmod a+rw on /dev/ttyACM0.
Dunno what the issue is.
Since adb is running as root, you need to perform the 12) step for /root/.android

I confirm non-root shell access to the DPT-RP1

9) To get the damn thing easily on the network, without DPT app bullshit
adb shell am start -a android.settings.SETTINGS
And then configure your network access as you would on a normal Android device

10) Make the font reasonable (https://forum.xda-developers.com/general/help/idea-to-root-sonys-e-reader-dpt-rp1-t3654725 and top post)
adb shell wm density 200

Now we will try the SuperSU firmware.

11) 
It will power down
It will say say "Preparing for update" for about 30 seconds
Then it will show vertical bars coming down the screen
Then it will go blank
Then it will return to the welcome screen, with the rotating arrows
Then it will finish with a "Unable to update" but it will have been successful

I confirm root shell access to the DPT-RP1.
Note that you do not need root to push applications to the DPT.
You need root to modify the default launcher so that you can easily access your own custom launcher so that you can easily run applications.
Applications can be pushed and triggered via issuing intents at the adb shell (see 14))

12) Get the F-Droid open-source repository package manager
https://f-droid.org/en/packages/org.fdroid.fdroid/

13) Install it, eg
adb install -r /home/myuser/Downloads/org.fdroid.fdroid_1005150.apk
(Note that you do not need root priviledges on the DPT to install)

13.5) Go into Settings/Security and "Allow unknown sources" (sounds scary, but its not ... YET)

14) Trigger Fdroid it via the shell (non root)
adb shell monkey -p org.fdroid.fdroid 1

14.5) Go to repositories and enable FDroid Archive.
It will refresh

15) Install a launcher that you like through Fdroid
(I chose relaunchx.  It has on screen back navigation, which is essential.
It doesn't respond to intents immediately the way I expect it to and it doesn't look
very maintained.  I might try to install Play Store...)

15.5) Navigating with the adb shell
https://stackoverflow.com/questions/7789826/adb-shell-input-events
input keyevent 4 (go back)

16) Run it to make sure you like it
Note that /data/app will contain the list of apps.
When using monkey to invoke it, remove the trailing -1 from the name

16) Follow the instructions to add the launcher to the SONY Drawer button.
I replaced the SONY Settings, because that shit is useless and you can get it from the RelaunchX applications list.

17) Get Firefox
https://wiki.mozilla.org/Mobile/Platforms/Android
and then install uBlock through the Add-Ons stuff in Firefox
Then go into Firefox/Settings/Advanced and disable "Media autoplay"
Browse to about:config
Search for "mime"
Note that Firefox looks for a file that is not present on the DPT.
We will need to add this and point it to our writer/editor of choice

18) Get Book Reader
I will probably fork this and implement the writing layer, as well as remove the silly page mode flip animation and add some direct jumping features and a back button for internal links ;)

---- eventual touch event details ---

Super low level:
adb shell getevent

Low level:
adb shell getevent -lt /dev/input/event1

