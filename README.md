![singularity icon](https://github.com/Lumince/singularity/blob/main/icon.png)

# Singularity

Singularity is an AIO fugu exploit root app for Meta VR headsets. \
Root in 3-10 seconds enjoy ;) \
The source for fugu can be found [here](https://github.com/Henry1887/fuguquest).
<br>
The source for kugel can be found [here](https://github.com/Lumince/kugel).

This supports Quest 2, pro, 3, and 3s currently. The process can take a bit to achieve root access. If you are having issues with it failing. Please power the device off and on and try again.

# Warning
I take no responsibility with what you do with your headset. Anything you do with root is not my concern or my own actions. Don't flash directly to partitions or mess with things you don't understand period. If you have to ask yourself "what is root?", you should probably do your own research before rooting your headset.

This is meant too help people use their headsets how they please without Meta breathing down their neck watching them constantly and restricting what they can and can't do with their hardware.

## Setup
1. Open Singularity
2. Setup Wireless ADB (Follow the guide that pops up)
3. Before rooting, I recommend turning on the internet kill switch (along with `enable on boot` for it) in AIO Tweaks
4. Press Root Now (If it stops and Root Now is no longer greyed out, press it again)
5. Once you gain root, it will soft reboot. Don't try to root again.
6. Check If an app called Singularity-Magisk is in Unknown Sources. If it is, open it and grant Singularity root in the Super User tab and close/reopen Singularity
### If unknown sources is empty, you will need to launch singularity and magisk with adb shell (PC required)
* Launch Singularity: `adb shell am start -n com.lumi.singularity/com.lumi.singularity.ui.activities.MainActivity`
* Launch SL-Magisk: `adb shell am start -n com.singularity.magisk/com.topjohnwu.magisk.ui.MainActivity`

If you get a black screen after root, and you had magisk modules installed before using Fugu, run this command on PC with root shell. This is nothing to worry about. Its just a magisk hiccup.

`adb shell su -c "magisk --remove-modules"`

## Features
- Root-on-boot for root
- Magisk installer built in
- Rooted/Unrooted Terminal
- Controller Pairing
- FreeXR [safe root things](https://github.com/FreeXR/safe-root-things) (LED color, UI tweaks, dogfood hub)
- Important Partition Protector
- Meta Telemetry disabler
- Update Engine disabler (Stops forced updates while rooted)
- Meta Backdoor disabler 
- Internet kill switch and Domain Blocker
- Wireless ADB Setup
- Manual Fan Controller
- Battery Charge Limter
- Frida-Server 
- Meta Based Zygisk "Fix"
- Build type spoofer (user, userdebug, eng)
- Fix Controllers option (Some have issues with controllers not working after root)
- Double Tap Passthrough disabler
- Proximity Sensor disabler (with dock charger Quest Pro detection)
- Soft Rebooting
- Boot animation switcher (Not permanent)
- USB notification auto accepting for MTP access
- Eye Calibration launcher for Quest Pro
- Loft Installation for devices missing the environment
- Simultaneous Hands & Controllers (Buggy)
- No-controller requirement
- System hang fix (prevents system from hanging in certain conditions)
- UI switching (DockUI/NavUI)
- CPU/GPU monitoring/configuration
- App manager (Installing/Uninstalling/Launching)
- Built in Magisk/Vector module manager

## Installation (ADB Method)

Download the latest APK from [releases](https://github.com/Lumince/singularity/releases), and sideload it with "**adb install -g Singularity.apk**"

"-g" will grant the needed "WRITE_SECURE_SETTINGS" permission so Singularity can enable Wireless ADB on the device.

## Installation (Quest Only Method)
Note: This is riskier because we are granting the quest internet access before updates have been blocked
1. In the quest web browser download the latest APK from [releases](https://github.com/Lumince/singularity/releases)
2. IMMEDIATELY disconnect from wifi and forget the network.
3. In the Quest file explorer find the downloaded apk, hit the three dots > Open With > Package Installer
4. Follow the prompts to allow from unknown sources & install.

## Frida

This repo contains Frida-Server, source is [here](https://github.com/frida/frida)

## CONFIRMED LATEST BUILDS
Quest 3 (Eureka) 52433670036000520 (Fugu) \
Quest 3s (Panther) 3814840024700610 (Fugu) \
Quest 2 (Hollywood) 52371960014100150 (Kugel) \
Quest Pro (Seacliff) 51583910014400340(Kugel)

Find out your incremental with this command `adb shell getprop ro.build.version.incremental` \
### **If it says unsupported, but you are on or below one of the confirmed incrementals. Open the payloads tab and try selecting another exploit.**

## Credits
- Henry for fugu exploit
- topjohnwu and the Magisk developers for Magisk
- Beom, & Darknight for their work on Pancake (ionstack quest port) (old pancake exploit)
- TrashyOne, ToastConcern, ARDiva, for testing Singularity
