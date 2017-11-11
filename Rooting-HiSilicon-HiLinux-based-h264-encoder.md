* probably a jtag connector on J1 or J2: http://gerry.safehex.be/tmp/fosdem/board.jpg
* seems to accept any rar archive as firmware update
* has a telnet(!) daemon running:
<pre>root@looksaus:~# nmap 172.20.23.106
Starting Nmap 7.40 ( https://nmap.org ) at 2017-11-11 15:38 CET
Nmap scan report for 172.20.23.106
Host is up (0.00061s latency).
Not shown: 996 closed ports
PORT     STATE SERVICE
23/tcp   open  telnet
80/tcp   open  http
554/tcp  open  rtsp
8000/tcp open  http-alt
MAC Address: 16:20:17:07:14:58 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.69 seconds
</pre>
* Root file system is most probably on the flash chip. It's a https://www.digikey.com/product-detail/en/macronix/MX25L25635FMI-10G/1092-1149-ND/4211590  could always hook a soic-16 clip up to U25, dump the flash with any number of nice, cheap tools, extract the rootfs, and jtr etc/{password,shadow}