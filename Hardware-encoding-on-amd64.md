We can use cheap atom hardware for decoding and encoding in software.
- There is support in ffmpeg and gstreamer (va api): https://en.wikipedia.org/wiki/Intel_Quick_Sync_Video#Linux
- Any somewhat half recent hardware, starting from Sandy bridge (2011) has support for this: https://en.wikipedia.org/wiki/Intel_Quick_Sync_Video#Hardware_decoding_and_encoding
- https://cgit.freedesktop.org/gstreamer/gstreamer-vaapi/tree/README#n55

## Hardware decoding
Let's do some decoding test first:

Install some required packages:
<pre>
apt install gstreamer1.0-vaapi i965-va-driver vainfo weston
</pre>

We're running wayland, so let's start a weston session:
<pre>
weston
LANG=C weston-terminal
time gst-launch-1.0 -v filesrc location=/tmp/test.mp4 ! qtdemux ! vaapidecodebin ! vaapisink fullscreen=true
real=2m21.558s
user=0m2.238s
sys=0m1.516s
</pre>