Vp9 encoding is dog slow. As of 201509 only marginal tile based multithreading gains and no frame based in libvpx vp9 encoder. See https://blogs.gnome.org/rbultje/2015/09/28/vp9-encodingdecoding-performance-vs-hevch-264/ and https://www.phoronix.com/forums/forum/software/desktop-linux/825879-how-vp9-video-encode-decode-compares-to-h-264-h-265.

Hardware vp9 encoding IR is available, but AFAIK nothing like cc6x with hardware acceleration for ffmpeg? http://www.webmproject.org/hardware/vp9/bige/
https://sites.google.com/a/webmproject.org/wiki/hardware/socs
The Mali G71 "Egil" GPU supports VP9 encoding. Released 201606 http://www.anandtech.com/show/10428/arm-announces-mali-egil-video-processor. Not really a solution for our problem :-(