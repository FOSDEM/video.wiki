Picture of the board: http://gerry.safehex.be/tmp/fosdem/board.jpg

* JTAG is (probably) on J1
* UART is available on J2 (TX, GND, RX)
* seems to accept any rar archive as firmware update
* You can connect via telnet as root, the password is 325523
  * interrupt u-boot
  * ```setenv bootargs ${bootargs} single```
  * ```sf probe 0;sf read 0x82000000 0x100000 0x400000;bootm 0x82000000```
  * ```/etc/passwd``` contains ```root:LpD8Dq4UZSS3s:0:0::/root:/bin/sh```

* Root file system is most probably on the flash chip. It's a https://www.digikey.com/product-detail/en/macronix/MX25L25635FMI-10G/1092-1149-ND/4211590  could always hook a soic-16 clip up to U25, dump the flash with any number of nice, cheap tools, extract the rootfs, and jtr etc/{password,shadow}