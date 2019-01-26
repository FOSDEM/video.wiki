# FOSDEM 2019 VOC manual

## PRE-FOSDEM
## Preparation for VOC admins
### Install packages on your machine:
* ansible 2.7 (debian stable backports or debian buster)
* avahi-daemon avahi-discover
* mpv
* parallel-ssh
* sproxy (git clone from https://github.com/FOSDEM/video-sproxy , make static binary, drop in $PATH)
#### Firefox configuration for handling tcp links
* Start Firefox and open about:config
* Right-click -> New -> Boolean -> Name: network.protocol-handler.expose.tcp -> Value -> false
* Find a tcp:// video link:
 * If you're on the FOSDEM video network, you can grab a link from the control.video.fosdem.org section below.
 * Otherwise, here's how to fabricate your own:
   * Create a local udp multicast video stream from an mp4 file:
<pre>ffmpeg -i foo.mp4 -c copy -f mpegts 'udp://227.0.0.2:9000&overrun_nonfatal=1&buffer_size=81921024&fifo_size=178481'</pre>
   * Pick up the udp stream and create a local tcp unicast video stream on port 8899 (hardcoded) from it:
<pre>ffmpeg -i udp://227.0.0.2:9000 -c copy -f mpegts - | sproxy</pre>
* Create a html file with a link to tcp://localhost:8899.
* Click the tpc://localhost:8899 link from Firefox. This registers mpv as the application to deal with tcp:// links and starts the video.

### Study
 * read general video manual: https://github.com/FOSDEM/video/blob/master/instructions/FOSDEM_AV_manual.pdf
 * read up on ansible (see below)

## Friday buildup
## Physical buildup: server room
* set up metal racks
  * in K1105, move to server room when ready
  * video team and/or general volunteers
* unpack laptops, switch(es?)
  * TODO what switching hardware?
  * needs? 2*24 ports or 1*48? provided by network?
  * what did we use last year?
* power & network cabling
  * switch, voctops, streamdumper-local, control
  * take pictures of the physical setup for future documentation
  * TODO who? only trusted people in the server room
 
### Physical buildup: VOC
* boxes with video related gear:
  * specific corner?
  * stack on tables?
  * remove lids
* tables, chairs
* power strip
* big screen:
  * straps
  * x240 laptop
  * mini dp to hdmi adapter
* video vlan:
  * 24 port switch

### Ansible
Some ad-hoc commands:
 * <pre>ansible --user=root -a "<command-here>" <group></pre>
 * Start the video recording on all video boxes:
   <pre>ansible --user=root -a "service video-recorder start" video-box</pre>
 * Check uptime on all video related boxes:
   <pre>ansible --user=root -a "uptime" video-*</pre>
 * You can spawn a shell before executing the command. This allows you to use pipes, chain multiple commands etc:
   <pre>ansible --user=root -m shell -a "ip link | grep eth0" video-streamer-*</pre>
 * Check if all boxes respond:
   <pre>ansible --user=root -m ping video-box</pre>

### Control.video.fosdem.org
* overview screen of 26rooms
* important urls:
  * https://control.video.fosdem.org/all.html : all cams, slides, composites
  * https://control.video.fosdem.org/cams.html : cams only
  * https://control.video.fosdem.org/aw.html : aw only
  * https://control.video.fosdem.org/h.html : h only
  * https://control.video.fosdem.org/j.html : j only
  * https://control.video.fosdem.org/k.html : k only
  * https://control.video.fosdem.org/ua.html : ua only (TODO)
  * https://control.video.fosdem.org/ud.html : ud only (TODO)
    * TODO split u overview into UA <-> UD
      * outsourced by Vasil to Bulgarian gang
* TODO redeploy control.video.fosdem.org
* TODO grafana with all audio monitoring, again on a big screen
  * url? who?
* cycle through mpv playlist (strange voctomix delays, stuttering?)
  *? create a playlist on the beforehand per type: videoboxes-slides
* check correct artwork on voctops: background.raw
* switch on dumpers: TODO how? anything to do?
  * local dumper
  * remote dumper

* TODO restart the ingestion service on a specific video box?
* watch the pre-mixing mp4 stream from a specific video box
 * port 8898 = to voctop? (starts slower, no point)
 * port 8899 = to dumper? (starts immediately)
* Watch a specific cam box with the least delay possible:
<pre>mpv tcp://{{ config.room }}-cam.local:8899/?timeout=2000000</pre>
* Watch a specific slides box with the least delay possible:
<pre>mpv tcp://{{ config.room }}-slides.local:8899/?timeout=2000000</pre>
* Watch a specific voctop output stream with the least delay possible:
TODO check<pre>mpv tcp://ud2120-voctop.video.fosdem.org:8899</pre>
* ip to (m)dns mappings?
  * BOXNAME.local, just make sure you have avahi running
  * tcp://ud2120-voctop.local.... should work
  
• react to irc calls
this is old, what should it do? ->• ffmpeg -i ~/video/varia/how_not_to_launch_a_rocket.mp4 -c copy -f mpegts 'udp://227.0.0.2:9000&overrun_nonfatal=1&buffer_size=81921024&fifo_size=178481'

TODO troubleshooting physical boxes returned (we have only 1 spare per type!)
 -> Mark?
 
TODO how to deploy a different room config to a spare box running the latest box config for another room (ansible) as quickly as possible
* edit hosts in  your local checkout, set ansible_host to the IP of the target box
* ansible-playbook playbooks/site.yml  -i hosts.vk --limit BOXNAME.video.fosdem.org
* update dhcp config with new MAC
* DONE

 
TODO how to deploy a different room config to a spare voctop running the latest voctop config for another room (TODO would require a spare voctop to be deployed)
 
[test](mpv tcp://ud2220-cam.local:8899/?timeout=2000000)