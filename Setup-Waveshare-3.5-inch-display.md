# Setup Kuman/Waveshare 3.5 inch display

The 2 devices seem to be the same. I used the one from Kuman as I found a bundle including a case and heat sinks at Amazon.

The driver for this display is not included in Raspbian Jessie.

## Install driver

Download it from the [Waveshare Wiki](http://www.waveshare.com/wiki/3.5inch_RPi_LCD_(A))

Now run the following commands

```bash
tar xvf LCD-show-YYMMDD.tar.gz
cd LCD-show/
./LCD35-show 180
```

This will install the driver and turn the display by 180°.

## Postinstall steps

* The driver install script simply copies its version of the config.txt. So any changes done previously need to redone. In my case I had to reenable lirc_rpi.
* X11 didn't work for me as the install script copied a file to /usr/share/X11/xorg.conf.d/99-fbturbo.conf that used fb0. I changed it to fb1:
```
Section "Device"
        Identifier      "Allwinner A10/A13 FBDEV"
        Driver          "fbturbo"
        Option          "fbdev" "/dev/fb1"

        Option          "SwapbuffersWait" "true"
EndSection
```
