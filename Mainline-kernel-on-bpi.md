* Debian installer for stretch
* Get it from https://www.debian.org/releases/stable/armhf/ch05s01.html.en#boot-installer-sd-image .
* Flash it:<pre>time zcat firmware.BananaPi.img.gz partition.img.gz > /dev/mmcblk0</pre>
* Interrupt u-boot from debian installer by pressing a key
* Tell u-boot to use the hdmi output as the default display instead of the serial console: <pre>setenv console tty0; saveenv; reset</pre>
* Make sure to use the most recent version of the installer to avoid missing crucial udebs (kernel modules for storage ...). Hint: uname -r inside the installer...
* LCD. Drm not released yet as of 20171101, coming in 4.15. Use simplefb. See http://linux-sunxi.org/LCD .