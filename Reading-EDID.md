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