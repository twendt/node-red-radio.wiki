# Lirc setup

The easiest way to use lirc on the Raspberry Pi is to use the lirc_rpi module. By default this module used GPIO 18 as the input pin. Unfortunately this pin is not accessible in my case as I have the Kuman 3.5" display plugged on top of the Pi and that covers pin 18. Besides that there is another issue. The display plug also covers all 3.3V connectors. My solution to this is to use a GPIO as power supply for the IR diode.

## Hardware requirements

I simply used a TSOP 4038. This can be connect directly to the GPIO pins as follows

Out Pin -> GPIO 6 (pin 32)
Ground Pin -> Ground (pin 34)
Vs -> GPIO 12 (pin 31)

## Setup GPIO and lirc_rpi

To be able to use GPIO 12 as power supply it has to be configured in out mode and this has to be done before lirc_rpi is loaded. Unfortunately this is not that easy as lirc_rpi is loaded during boot due to it being enabled in config.txt.

I solved this as follows:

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
