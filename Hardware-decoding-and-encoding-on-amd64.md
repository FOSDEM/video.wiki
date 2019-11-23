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
LANG=C weston
weston-terminal
time gst-launch-1.0 -v filesrc location=/tmp/test_video_only.mp4 ! qtdemux ! vaapidecodebin ! vaapisink fullscreen=true
real=2m21.558s
user=0m2.238s
sys=0m1.516s
</pre>

Let's compare to non-accelerated:
<pre>
time mpv /tmp/test.mp4 
Playing: /tmp/test.mp4
 (+) Video --vid=1 (*) (h264 1920x1080 25.000fps)
VO: [gpu] 1920x1080 yuv420p
V: 00:02:21 / 00:02:21 (99%)

Exiting... (End of file)

real	2m21,818s
user	0m57,474s
sys	0m1,475s
</pre>

## Two steps at once: hardware decoding and recoding
<pre>
time gst-launch-1.0 -v filesrc location=/tmp/test.mp4 ! qtdemux ! vaapidecodebin ! vaapih264enc rate-control=cbr tune=high-compression ! qtmux ! filesink location=/tmp/testdecode_reencode.mp4

real	0m17.031s
user	0m1.738s
sys	0m1.386s
</pre>

## Audio and video decoding
This works, but it's not using vaapi h264 decoding:
<pre>
gst-launch-1.0 filesrc location=/tmp/test.mp4 ! qtdemux name=demux demux.audio_0 ! queue ! decodebin ! audioconvert ! audioresample ! autoaudiosink demux.video_0 ! queue ! decodebin ! videoconvert ! videoscale ! autovideosink 
</pre>

Setting gst debug levels might be helpful to discover some pipeline elements:
<pre>
gst-launch-1.0  --gst-debug-level=2 filesrc location=/tmp/test.mp4 ! qtdemux name=demux demux.audio_0 ! queue ! decodebin ! audioconvert ! audioresample ! autoaudiosink demux.video_0 ! queue ! decodebin ! videoconvert ! videoscale ! autovideosink 
</pre>

One can visually examine the pipeline playbin generates:
<pre>
cd /tmp
export GST_DEBUG_DUMP_DOT_DIR='/tmp/'
gst-launch-1.0 -v playbin uri=file:///tmp/test.mp4
ls -1 *.dot | xargs -I{} dot -Tpng {} -o{}.png
eog *.png
</pre>