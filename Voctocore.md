#Voctocore

##Reconfigure from 1080p to 720p
* voctocore/default-config.ini
* example-scripts/default-config.sh
* get 720p mp4 aac sample file

##Run voctocore
* voctocore --vv
* example-scripts/ffmpeg/source-720p-testvideo-as-cam1.sh
* example-scripts/ffmpeg/source-720p-testvideo-as-cam2.sh
* example-scripts/control-server/set-composite-picture-in-picture.sh
* example-scripts/ffmpeg/play-mixed-ffplay.sh 

* preliminary results:
  * no voctogui required
  * enough cpu on my crappy laptop

* https://trac.ffmpeg.org/wiki/Encode/AAC -> need to recompile with libffdk_aac 