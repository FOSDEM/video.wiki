* Debian installer for stretch
* Get it from https://www.debian.org/releases/stable/armhf/ch05s01.html.en#boot-installer-sd-image .
* Flash it:<pre>time zcat firmware.BananaPi.img.gz partition.img.gz > /dev/mmcblk0</pre>
* Interrupt u-boot from debian installer by pressing a key
* Tell u-boot to use the hdmi output as the default display instead of the serial console: <pre>setenv console tty0; saveenv; reset</pre>
* Make sure to use the most recent version of the installer to avoid missing crucial udebs (kernel modules for storage ...). Hint: uname -r inside the installer...
* LCD. Drm not released yet as of 20171101, coming in 4.15. Use simplefb. See http://linux-sunxi.org/LCD .
U-boot build config:<pre>
CONFIG_VIDEO_LCD_MODE="x:320,y:240,depth:24,pclk_khz:7000,le:38,ri:20,up:15,lo:4,hs:30,vs:3,sync:3,vmode:0"
CONFIG_VIDEO_LCD_POWER="PH12"
CONFIG_VIDEO_LCD_BL_EN="PH8"
CONFIG_VIDEO_LCD_BL_PWM="PB2"
</pre>
* Clone u-boot from git:
<pre>git clone git://git.denx.de/u-boot.git</pre>
* Install essential dependencies (arm cross compile tools and more):
<pre>apt-get install crossbuild-essential-armhf gcc-arm-linux-gnueabihf libfdt-dev swig libpython-dev</pre>
* Add the relevant lcd config from above to configs/Bananapi_defconfig
* Compile u-boot:
<pre>
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- Bananapi_defconfig
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-
</pre>
* Install it onto the SD card:
<pre>dd bs=1k seek=8 if=u-boot-sunxi-with-spl.bin of=/dev/mmcblk0</pre>

## Trobuleshooting
Boot into uboot. Toggle the backlight:
<pre>gpio toggle PB2</pre>

## Random hint
To generate a boot.scr from a plaintext file, run "mkimage -T script -A arm -d /srv/tftp/didaily/boot.scr.plaintext /srv/tftp/didaily/boot.scr"