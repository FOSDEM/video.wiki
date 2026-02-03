This page collects potential ideas and mentors for contributor projects in the summer of 2026.

## Contacting us

You can find us on Matrix in the [#video:fosdem.org](https://matrix.to/#/#video:fosdem.org) channel or the [video@fosdem.org](mailto:video@fosdem.org) mailing list.

## General information for contributors

The main focus for this project is to bring the [FOSDEM video streaming box](https://github.com/fosdem/video) to a mature stand-alone state, so that it can be used to stream FOSS-related conferences without relying on the existing FOSDEM infrastructure. Since this project tightly couples hardware and software, contributors should have at least some level of low-level systems and embedded knowledge. Experience with video streaming and/or audio engineering is also a plus. The main software component that runs on the video streaming box is the [Fazantix](https://github.com/FOSDEM/video-fazantix) video mixer: prospective contributors should first familiarise themselves with this codebase. For those more inclined to work with hardware or firmware, the logical entrypoint would be the `hardware/` subdirectory of the [FOSDEM video repository](https://github.com/fosdem/video)

Since it has been a while since our organisation has participated in GSoC, and we only have a few available mentors, we would accept no more than 1 or 2 contributors.

## Ideas

### Video box unified frontend
- *Description*: A web-based user interface that allows control of all functionality of the FOSDEM video box from a single place. This includes orchestrating components like the video mixer, audio interface, encoding pipeline and video capture monitoring.
- *Expected outcomes*: All functions of the video box can be controlled from a single user-friendly web interface.
- *Skills required*: Proficient in web development (HTML, typescript, CSS). Backend development skills in Go, Python or PHP would be useful.
- *Possible mentors*: [Angel Angelov](https://github.com/dexterlb)
- *Expected project size*: 350 hours
- *Difficulty*: medium

### Fazantix video mixer WebRTC support
- *Description*: Implement a WebRTC video sink in the Fazantix Video Mixer. Extra care needs to be taken to ensure a low latency stream that is usable for use-cases like multiview monitoring.
- *Expected outcomes*: Fazantix is able to serve a webpage that allows the output stream to be watched via WebRTC.
- *Skills required*: Proficient in development with Go. Knowledge of computer graphics, OpenGL and video streaming is a plus.
- *Possible mentors*: [Angel Angelov](https://github.com/dexterlb), [Martijn Braam](https://blog.brixit.nl/contact/)
- *Expected project size*: 175 hours
- *Difficulty*: medium

### Fazantix video mixer interactive configuration editor
- *Description*: Implement a web-based editor that allows the user to interactively configure Fazantix. Extend Fazantix to serve the web-based editor and to allow runtime configuration update. The tool should allow the user to define and edit video scenes and source transformations visually, and also expose general (not scene-related) configuration options as editable fields.
- *Expected outcomes*: Fazantix is able to serve a webpage that allows the user to edit every aspect of its configuration interactively.
- *Skills required*: Proficient in frontend web development (HTML, typescript, CSS). Experience with WebGL and HTML Canvas is a plus.
- *Possible mentors*: [Angel Angelov](https://github.com/dexterlb), [Martijn Braam](https://blog.brixit.nl/contact/)
- *Expected project size*: 350 hours
- *Difficulty*: medium

### Standalone tool for controlling the FOSDEM video box audio mixer
- *Description*: Implement a web-based tool for controlling the audio mixer. Extend the audio mixer firmware with any new functions deemed useful for the sake of control. The tool should consist of a frontend and backend, present the user with an interface for controlling all stages of the mixer (input gains, bus mutes, bus levels) and use the OSC low level protocol to communicate with the audio mixer. A current project already exists but is coupled tightly with the FOSDEM network infrastructure: one possible course of action would be to modify this tool to be standalone, while another would be to do a full rewrite.
- *Expected outcomes*: The audio mixer can be controlled via an intuitive user interface.
- *Skills required*: Proficient in development with Go and web development. Knowledge of the basic concepts of audio mixing.
- *Possible mentors*: [Angel Angelov](https://github.com/dexterlb), [Albert Stefanov](https://github.com/aastefanov)
- *Expected project size*: 175 hours
- *Difficulty*: easy

### Audio effects capabilities for the FOSDEM video box audio mixer

- *Description*: Extend the audio mixer firmware to support standard audio effects (particularly useful for conference streaming) like Compressor, Equaliser and Noise Gate, and also expose a coarse realtime audio histogram over OSC.
- *Expected outcomes*: The audio mixer can be instructed to apply the aforementioned effects to one or more input streams.
- *Skills required*: Proficient in embedded development and C++.
- *Possible mentors*: [Martijn Braam](https://blog.brixit.nl/contact/), [Angel Angelov](https://github.com/dexterlb)
- *Expected project size*: 350 hours
- *Difficulty*: hard


### Fazantix video mixer stream synchronisation
- *Description*: Extend the Fazantix video mixer to buffer input streams up to a specified threshold and perform timecode synchronisation between them, before the video mixing step. Research for ways of providing realtime synchronisation data to an external audio pipeline, so that synchronisation of stream audio is also possible alongside synchronisation of the video frames.
- *Expected outcomes*: Fazantix is able to synchronise the incoming streams by their embedded timecode.
- *Skills required*: Proficient in computer graphics and development in Go
- *Possible mentors*: [Angel Angelov](https://github.com/dexterlb), [Martijn Braam](https://blog.brixit.nl/contact/)
- *Expected project size*: 350 hours
- *Difficulty*: hard