Should be possible even without javascript (to be tested):

https://developer.mozilla.org/en-US/Apps/Fundamentals/Audio_and_video_delivery/Adding_captions_and_subtitles_to_HTML5_video

* Convert the subtitles to vtt:
<pre>ffmpeg -i test.srt test.vtt</pre>

* Create a static html file that references the video and the subtitle file:
<pre>
<video id="video" controls preload="metadata">
   <source src="test.mp4" type="video/mp4">
   <track label="English" kind="subtitles" srclang="en" src="test.vtt" default>
</video>
</pre>

* Tested working in FF. What about Chromium?

* https://developer.mozilla.org/en-US/Apps/Fundamentals/Audio_and_video_delivery/Adding_captions_and_subtitles_to_HTML5_video