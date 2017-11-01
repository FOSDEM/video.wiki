* Debian installer for stretch
* https://www.debian.org/releases/stable/armhf/ch05s01.html.en#boot-installer-sd-image
* Interrupt u-boot from debian installer by pressing a key
* Tell u-boot to use the hdmi output as the default display instead of the serial console: <pre>setenv console tty0; saveenv; reset</pre>
* Damn, missing crucial kernel modules (ext4, ...).