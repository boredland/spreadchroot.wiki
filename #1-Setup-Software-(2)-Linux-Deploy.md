### Setup Linux deploy to start up our image
1. Startup Linux Deploy
2. Hit the options-button:
![options](http://s7.postimg.org/wliz4bc0r/screenshot_pixlr_com_2015_06_16_17_12_29.png)

3. Set things accordingly:

**DEPLOY**
- Distribution:
_Debian_
- Distribution suite:
_jessie_
- Architecture:
_armhf_
- Mirror URL:
_http://ftp.de.debian.org/debian_
- Installation type:
_File_
- Installation path:
_/mnt/internal_sd/spreadchroot.img_
`Set the "Installation path" to the path of your image. For me it's "/mnt/internal_sd/spreadchroot.img"`
- Image size (MB):
_Automatic calculation_
- File system:
_Auto_
- User name:
_spreads_
- Localization
_en_US.UTF-8_
- Desktop environment:
_Other_
- Select components
_Desktop Environment:_ false;
_SSH server_: true;
_VNC server:_ false;
_X Server:_ false;

**STARTUP **
_SSH:_ true
SSH settings
_Port:_ 22
- GUI - false
- Custom scripts - true
- List of scripts:
* `Select the existing "/etc/init.d/myscript" press the options-button in the upper right corner, select edit and rename it to "/etc/init.d/spreadserver".`
![Edit Scripts](http://s13.postimg.org/da4i2mcef/screenshot_drive_google_com_2015_06_16_17_24_46.png)

4. Hit "Reconfigure"

5. Go back to the startscreen of Linux Deploy. It will ask for SuperUser permissions, allow it.

6. Hit Start