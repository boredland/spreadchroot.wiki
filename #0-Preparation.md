**If you're a proud owner of the Pipo P7, I recommend installing the [newest build by Oma](http://www.arctablet.com/blog/forum/rk3288-entwicklung-und-customroms-development-and-croms/rk3288-rom-pipo-p7-android-4-4-4-multi-window-custom-root-firmware-20150121/) onto your device.**

You'll need the following:
* An Android device with enough power to do postprocessing. A quad-core CPU and 500-1000MB of free ram running Android should be more then enough - the more, the better.
* Your device needs to be rooted
* You should have access to the playstore, since we'll download some apps
* Your kernel - the Pipo ones does - should support loop-devices. You can check this by installing a [Terminal Emulator for Android](https://play.google.com/store/apps/details?id=jackpal.androidterm&hl=en) and type: 
`zcat /proc/config.gz | grep CONFIG_BLK_DEV_LOOP`
