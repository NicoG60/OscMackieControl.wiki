# Installation note
The software is not able to create virtual midi ports. You will have to create them yourself, I will explain how to do that below.
It is a portable app, no need to install it, just launch it from any support you want. Beware of the windows package, all files must be in the same folder (dll libraries and others...). Mac app bundle contains every files it needs.

## On Windows
Downloads the Tobias Erichsen's software, [loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html), to create virtual midi ports.

## On Mac OS
Simply launch Audio MIDI Setup and activate IAC Driver to create virtual midi ports.

## Configuration
In both cases, create 2 virtual ports : 
+ the first will send datas from DAW to OSC, name it for example "DAW->OSC"
+ the second will send datas from OSC to DAW, name it "OSC->DAW"

Configure your DAW as if you had Mackie Control surface plugged on you computer and use the freshly created virtual ports (OSC->DAW on input, DAW->OSC on output)

Launch OscMackieControl, configure corresponding midi ports : ** /!\ the opposite of DAW config, DAW-OSC input, OSC->DAW output /!\ **, Configure IP and network ports for OSC.