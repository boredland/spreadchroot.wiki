**If you're a proud owner of the Pipo P7, I recommend installing the [newest build by Oma](http://www.arctablet.com/blog/forum/rk3288-entwicklung-und-customroms-development-and-croms/rk3288-rom-pipo-p7-android-4-4-4-multi-window-custom-root-firmware-20150121/) onto your device.**

Install a ssh-client to your Computer. For Windows I like [XShell](https://www.netsarang.com/xshell_download.html), but every other one will do.

Android device: what you'll need:
* An Android device with enough power to do postprocessing. A quad-core CPU and 500-1000MB of free ram running Android should be more then enough - the more, the better.
* Your device needs to be rooted
* You should have access to the playstore, since we'll download some apps
* Your kernel - the Pipo ones does - should support loop-devices. You can check this by installing a [Terminal Emulator for Android](https://play.google.com/store/apps/details?id=jackpal.androidterm&hl=en) and type: 
`zcat /proc/config.gz | grep CONFIG_BLK_DEV_LOOP`

Android device: what you need to install:
* [USB popup prevention](https://play.google.com/store/apps/details?id=sakulstra.usbdummy)
* [Linux Deploy](https://play.google.com/store/apps/details?id=ru.meefik.linuxdeploy)
* [3C CPU Manager](https://play.google.com/store/apps/details?id=ccc71.st.cpu) - Preinstalled in OMA-Rom
* Optional: install the [Xposed Framework](http://repo.xposed.info/module/de.robv.android.xposed.installer) and its GravityBox [KK] Module to enhance you gui (Screenshots and much more)

Android Device: Internal or External SD-Card:
* Download and extract the latest Image from my [Image-Folder](http://ec2-52-28-157-49.eu-central-1.compute.amazonaws.com/) to either your internal sd-card or your external sd-card. For the Pipo P7 there's more than enough space on the internal one.
* Create a Folder named "Spreads" on either your internal or external SD-Card.