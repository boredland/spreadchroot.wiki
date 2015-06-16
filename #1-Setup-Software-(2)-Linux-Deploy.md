### Setup Linux deploy to start up our image
1. Startup Linux Deploy
2. Hit the options-button:
![options](http://s7.postimg.org/wliz4bc0r/screenshot_pixlr_com_2015_06_16_17_12_29.png)
3. Set the "Installation path" to the path of your image. For me it's "/mnt/internal_sd/spreadchroot.img"
4. Set username to "spreads"
5. Enable "Custom scripts", select the existing "/etc/init.d/myscript" press the options-button in the upper right corner, select edit and rename it to "/etc/init.d/spreadserver".
![Edit Scripts](http://s13.postimg.org/da4i2mcef/screenshot_drive_google_com_2015_06_16_17_24_46.png)
6. Go back to the startscreen of Linux Deploy. It will ask for SuperUser permissions, allow it.
7. Optional: Got to settings and enable "Autostart", Go back to the startscreen of Linux Deploy
8. Hit Start