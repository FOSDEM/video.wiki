#Nginx_http_mp4 module for pseudo cutting on Debian

The idea would basicly be to radically simplify video cutting.:
* ideally dump one file per room per day (but multiple partial ones would also work in case of calamities)
* pseudo-streaming with pseudo cutting (see below for technical details)
* so for example a file name like: http://video.fosdem.org/2017/aw1125_saturday.mp4
* git (+github web interface) cutting queues: http://video.fosdem.org/2017/aw1125_saturday.mp4?start=112s&end=224s
* a simple empty page in git per room per day:
  * talk title, url with empty start & stop time
* delegate all permissions to this entire repo (including granting extra access rights) to all devroom managers for devrooms and trusted video volunteers (like djnamurlug) for main tracks and lightning talks.
* auto integrate the results into the main website and/or video.fosdem.org

It is **critical** to have reliable PiP dumps for all rooms in order for this to work. The text file is flexible enough to cut full tracks from partial files, but they need to be somewhat in sync.

If we pull that off, we gain basic level cutting. No staff involvement required during the conference, if any at all.

I've thoroughly asked one devroom manager for his opinion. He's absolutely in favour. And I don't think is because he thought that would increase his chances to get a devroom again this year :-) --Mark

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

...and drop it in whatever location you defined for video ...


## See also
* nginx-rtmp
* https://www.nginx.com/blog/scalable-live-video-streaming-nginx-plus-bitmovin/
* http://nginx.org/en/docs/http/ngx_http_mp4_module.html
* https://sixohthree.com/streaming-mp4-with-nginx
