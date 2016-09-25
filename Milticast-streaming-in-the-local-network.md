# idea

The idea is to be able to push UDP streams in the network, so they can be ingested from the video mixer (voctocore), and monitored in the same time by separate servers/workstations.

# pushing

~~~~~~shell
#!/bin/bash

# these are needed, because the default socket size is too small.
echo 81921024 > /proc/sys/net/core/wmem_max
echo 81921024 > /proc/sys/net/core/wmem_default

echo 81921024 > /proc/sys/net/core/rmem_max
echo 81921024 > /proc/sys/net/core/rmem_default

/usr/local/bin/bmd-streamer -f /usr/lib/firmware -k 1000 -S hdmi -F 0 | ffmpeg -i - -c copy -f mpegts 'udp://227.0.0.2:9000&overrun_nonfatal=1&buffer_size=81921024&fifo_size=178481'
~~~~~~

# viewing
~~~~~~shell
mpv udp://227.0.0.2/
~~~~~~

Otherwise, see mon.sh in https://github.com/krokodilerian/fostest as an example how to monitor multiple such streams.

# monitoring
This tells you if the stream is alive:

~~~~~~shell
mpv -vo null -ao null -frames 0 --network-timeout=10 udp://227.0.0.5:9000; echo $?
~~~~~~