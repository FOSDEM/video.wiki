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

* Clappr integrates support for this:

<pre> <html>
<head>
  <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/clappr@latest/dist/clappr.min.js"></script>
</head>


<body>
  <div id="player"></div>
  <script>
var player = new Clappr.Player({
  parentId: '#player',
  source: 'http://clappr.io/highline.mp4',
  poster: 'http://clappr.io/poster.png',
  height: 360,
  width: 640,
  playback: {
    crossOrigin: 'anonymous', // Required if track loaded from another domain
    externalTracks: [
      {lang: 'en', label: 'English', src: 'https://static.playmedia-cdn.net/clappr/en.vtt'},
    ],
  },
});
  </script>
</body>


</html>
</pre>