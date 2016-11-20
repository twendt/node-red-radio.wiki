# Install Musicbox Webclient

**Install packages**

```
apt update
apt install python-pip
pip install mopidy-musicbox-webclient
```

**Activate Musicbox in Mopidy**

Add the following to /etc/mopidy/mopidy.conf

```
[musicbox_webclient]
enabled = true
musicbox = false
websocket_host =
websocket_port =
on_track_click = PLAY_ALL
```

##Links

https://github.com/pimusicbox/mopidy-musicbox-webclient