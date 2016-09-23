# Nginx_http_mp4 module for pseudo cutting on Debian

The idea would basicly be to:
* dump one file per room per day
* pseudo-streaming with pseudo cutting
* so for example a file name like: http://video.fosdem.org/2017/aw1125_saturday.mp4
* git (+github web interface) cutting queues: http://video.fosdem.org/2017/aw1125_saturday.mp4?start=112s&end=224s
* a simple empty page in git per room per day:
  * talk title, url with empty start & stop time
  * ask the devroom managers to poke someone in the room to do the cutting sometime near the end of the conference
  * give lots of people access to this file through github (devolved through devroom managers?)

##Build the nginx http_mp4 module

Get the source:
```apt-get source nginx```

Get the build deps:
```apt-get build-dep nginx```

Make the http_mp4 module build config changes:
<pre>cd nginx-1.10.1
vi debian/rules
> --with-http_mp4_module
</pre>
Note: make this change at the bottom of the ```--with config``` bits, or it will get confused

Build the updated package:
<pre>dpkg-buildpackage -b</pre>

##Install the package and verify
<pre>
cd ~
dpkg -i nginx-full

nginx -V | grep mp4 
</pre>

##Configure a directory for video serving

```vi /etc/nginx/sites-enabled/default```

Add a location other than the default one for video:

<pre>location /video/ {
    mp4;
    mp4_buffer_size       1m;
    mp4_max_buffer_size   5m;
    mp4_limit_rate        on;
    mp4_limit_rate_after  30s;
}
</pre>

##Optimise a video for seeking
```qt-faststart foo.mp4 bar.mp4```

...and drop it in localhost/video ...


## See also
* nginx-rtmp
* https://www.nginx.com/blog/scalable-live-video-streaming-nginx-plus-bitmovin/
* http://nginx.org/en/docs/http/ngx_http_mp4_module.html
* https://sixohthree.com/streaming-mp4-with-nginx
