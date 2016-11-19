# Lirc setup

The easiest way to use lirc on the Raspberry Pi is to use the lirc_rpi module. By default this module used GPIO 18 as the input pin. Unfortunately this pin is not accessible in my case as I have the Kuman 3.5" display plugged on top of the Pi and that covers pin 18. Besides that there is another issue. The display plug also covers all 3.3V connectors. My solution to this is to use a GPIO as power supply for the IR diode.

## Hardware requirements

I simply used a TSOP 4038. This can be connect directly to the GPIO pins as follows

Pin TSOP | GPIO
--------- | -------
Out Pin | GPIO 6 (pin 31)
Ground Pin | Ground (pin 34)
Vs | GPIO 12 (pin 32)

## Setup GPIO and lirc_rpi

To be able to use GPIO 12 as power supply it has to be configured in out mode and this has to be done before lirc_rpi is loaded. Unfortunately this is not that easy as lirc_rpi is loaded during boot due to it being enabled in config.txt.

I solved this as follows:

Edit /boot/config.txt
```
dtoverlay=lirc-rpi,gpio_in_pin=6,gpio_out_pin=16
```

Even though we are not using the gpio_out_pin as we are only receiving IR events, it is important to change the pin as the default pin is 17 and that is used by the display. Without changing it, the touch functionality of the display won't work properly.

Create file /etc/init.d/setup_lirc_rpi
```
modprobe -r lirc-rpi
gpio -g mode 12 out
gpio -g write 12 1
modprobe lirc-rpi gpio_in_pin=6
```

Create systemd service at /lib/systemd/system/setup_lirc_rpi.service

```
[Unit]
Description=Setup lirc_rpi
After=multi-user.target

[Service]
Type=idle
ExecStart=/bin/bash /home/pi/setup_lirc_rpi

[Install]
WantedBy=multi-user.target
```

Activate the service
```
systtemctl daemon-reload
systemctl enable setup_lirc_rpi
reboot
```

## Setup lircd.conf

The remote codes need to be added int /etc/lirc/lircd.conf

This can be done by creating the file with irrecord. I usually prefer to search for a predefined file.

## Setup /etc/lirc/hardware.conf

```
# /etc/lirc/hardware.conf
#
# Arguments which will be used when launching lircd
LIRCD_ARGS=""

#Don't start lircmd even if there seems to be a good config file
#START_LIRCMD=false

#Don't start irexec, even if a good config file seems to exist.
#START_IREXEC=false

#Try to load appropriate kernel modules
LOAD_MODULES=true

# Run "lircd --driver=help" for a list of supported drivers.
DRIVER=""
# usually /dev/lirc0 is the correct setting for systems using udev
DEVICE="/dev/lirc0"
MODULES="lirc-rpi"

# Default configuration files for your hardware if any
LIRCD_CONF=""
LIRCMD_CONF=""
```