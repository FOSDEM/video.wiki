## Reading EDID

- Install necessary software
<pre>sudo apt install read-edid i2c-dev</pre>

- Get the devices
<pre>sudo get-edid|grep 'buses found'</pre>

2 potential busses found: 6 7

Query the interesting bus and get it human readable
<pre>sudo get-edid -b 7 | parse-edid</pre>

Yes, that's the one!

- Dump the edid
<pre>sudo get-edid -b 7 > fosdem_usbc_portable_screen.bin</pre>

Dumped edid information for all ms2131 devices we have can be found in the repo.

## Finding the edid in the firmware
- Convert the binary edid dump we just made to something more human readable.
<pre>xxd edid_hagibis.bin > edid_hagibis.hex</pre>

- Dump the device flash and make it human readable
<pre>sudo ./cli --log-level=7 read FLASH 0 --filename=/tmp/hagibis_flash_full.bin
xxd /tmp/hagibis_flash_full.bin</pre>

- Grep around for the edid info. Find something promising at 0x005a. Dump it from flash.
<pre>sudo ./cli --log-level=7 read FLASH 0x005a 256 --filename=/tmp/hagibis_flash_edid.bin</pre>

- Compare the edid tool to the 256 bytes from flash. Yay! We have it!
<pre>diff edid_hagibis.bin hagibis_flash_edid.bin</pre>

## Editing EDID
- wxedid
  - Debian: 0.21
  - upstream: 0.29
  - limited
- https://www.analogway.com/emea/products/software-tools/aw-edid-editor/ (non-free)

## Getting the device to use a modified EDID
- Naively trying to write the modified EDID to RAM where we found it at 0x1b33:
<pre>sudo ./cli write-file RAM 0x1b33 /home/mark/Downloads/edid_hagibis_modified.bin</pre>
- This does not yield the expected result:
<pre>sudo ./cli read RAM 0x1b33 256 --filename=/tmp/edid_hagibis_modified_reread_from_ram.bin</pre>
- Dump the modified EDID into the flash we dumped:
<pre>dd if=edid_hagibis_modified.bin of=hagibis_flash_modified_nocrc.bin bs=1 seek=90 conv=notrunc</pre>
- Use the firmware checksum update function built by our in-house professional Go programmer to update this ms213x-status binary.
<pre>./ms213x-status firmware --filename hagibis_flash_modified_nocrc.bin --mode write</pre>
- Check the new crc in the binary:
<pre>./ms213x-status firmware --filename hagibis_flash_modified_nocrc.bin</pre>
- Upload the new firmware to the device:
<pre>sudo ./cli --log-level=7 write-file --verify FLASH 0 /home/mark/Downloads/hagibis_flash_modified_goodcrc.bin</pre>