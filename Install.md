# Install guide

## Install Raspbian

Download the latest image from the Raspberry Pi homepage

See the official [Install guide](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) how to install the image on the SD Card

## Post install steps

Do the standard post install steps via raspi-config

## Install driver for TFT display

See this [page](Setup-Waveshare-3.5-inch-display.md) on how to install the LCD driver.

## Install require packages

Add Mopidy repo

```
wget -q -O - https://apt.mopidy.com/mopidy.gpg | sudo apt-key add -
sudo wget -q -O /etc/apt/sources.list.d/mopidy.list https://apt.mopidy.com/jessie.list
```

Install packages

```
apt-get update
apt-get install npm midori nodered mopidy mopidy-alsamixer unclutter x11-xserver-utils xserver-xorg-video-fbturbo xinit matchbox mopidy-spotify mosquitto lirc wiringPi 
```

## Enable services

```
systemctl enable nodered
systemctl enable mosquitto
systemctl enable mopidy
```

## Configure Mopidy

Modify /etc/mopidy/mopidy.conf 

```
[core]
cache_dir = /var/cache/mopidy
config_dir = /etc/mopidy
data_dir = /var/lib/mopidy

[logging]
config_file = /etc/mopidy/logging.conf
debug_file = /var/log/mopidy/mopidy-debug.log

[local]
data_dir = /var/lib/mopidy/local
media_dir = /var/lib/mopidy/media

[m3u]
playlists_dir = /var/lib/mopidy/playlists

[http]
hostname = 0.0.0.0

[spotify]
enabled = true
username = username
password = secret

[alsamixer]
card = 0
control = PCM

[audio]
mixer = alsamixer
mixer_volume = 70
```

## Configure Node-Red

Uncomment the following lines in **/home/pi/.node-red/settings.json**

```
flowFile: 'flows.json',
flowFilePretty: true,
```

## Install Node-Red modules

```
cd /home/pi/.node-red
npm install node-red-dashboard node-red-contrib-mopidy
```

## Add flows to Node-Red

Add flows.json from Repo to /home/pi/.node-red/flows.json

## Add nodes from repo

Currently the lirc node is not added to npmjs.com. Therefore the nodes folder from the repo has to be copied to
 /home/pi/.node-red
 
## Add startMidori script

Create /root/startMidori.sh

```
#!/bin/sh
xset -dpms # disable DPMS (Energy Star) features.
xset s off # disable screen saver
xset s noblank # don't blank the video device
unclutter &
matchbox-window-manager &
midori -e Fullscreen -a http://localhost:1880/ui
```