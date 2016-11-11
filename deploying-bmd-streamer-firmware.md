* `mkdir -p /usr/lib/firmware`
* `scp bmd-h264prorecorder.bin pi:/usr/lib/firmware/`
* check permissions
* enable jessie backports:
`deb http://ftp.debian.org/debian jessie-backports main`
* `apt-get update`
* `apt-get install ffmpeg`