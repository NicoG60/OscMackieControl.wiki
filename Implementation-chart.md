# Surface controls to OSC
The OSC charts is designed to works with TouchOSC mobile App (but any other OSC app or hardware can work with).
The label addresses are for send the right function label for the right audio software, following the Lexan Overlays labels.

    +-----------------------------+--------------------------------+-----------------------------+    
    |           CONTROL           |           OSC ADDRESS          |            VALUE            |    
    +-----------------------------+--------------------------------+-----------------------------+    
    |                             |                                |                             |    
    | LCD screen                  |  /char1 to /char112            |  an ASCII char              |    
    |                             |                                |                             |    
    | Assignment                  |  /Assignment                   |  ?                          |    
    |                             |                                |                             |    
    | SMPTE led                   |  /ledSMPTE                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | BEATS led                   |  /ledBEATS                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Timecode digits             |  /Timecode1 to /Timecode10     |  an ASCII char              |    
    |                             |                                |                             |    
    | Rude Solo led               |  /RudeSolo                     |  ?                          |    
    |                             |                                |                             |    
    | vPots knobs                 |  /POT1 to /POT8                |  CW : 1 / CCW : 0           |    
    |                             |                                |                             |    
    | vPots click                 |  /VPotSelect1 to VPotSelect8   |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | vPots leds ring             |  /VPotRingX1 to /VPotX11 (X =  |  On : 1 / Off : 0           |    
    |                             | chan 1 to 8)                   |                             |    
    |                             |                                |                             |    
    | VPots led                   |  /POTLed1 to /POTLed8          |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Rec btns                    |  /REC1 to /REC8                |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Rec leds                    |  /ledREC1 to /ledREC8          |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Solo btns                   |  /SOLO1 to /SOLO8              |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Solo leds                   |  /ledSOLO1 to /ledSOLO8        |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Mute btns                   |  /MUTE1 to /MUTE8              |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Mute leds                   |  /ledMUTE1 to /ledMUTE8        |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Sel btns                    |  /SEL1 to /SEL8                |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Sel leds                    |  /ledSEL1 to /ledSEL8          |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Faders                      |  /fader1 to /fader9            |  from 0 to 16838            |    
    |                             |                                |                             |    
    | Vu Meters                   |  /ledX1 to /ledX12 (X = chan 1 |  On : 1 / Off : 0           |    
    |                             |  to 8)                         |                             |    
    |                             |                                |                             |    
    | Assign Track btn            |   /Track                       |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Assign Track led            |  /ledTrack                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Assign Send btn             |   /Send                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Assign Send led             |  /ledSend                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Assign Pan btn              |   /Pan                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Assign Pan led              |  /ledPan                       |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Assign Plugin btn           |   /Plugin                      |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Assign Plugin led           |  /ledPlugin                    |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Assign EQ btn               |   /EQ                          |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Assign EQ led               |  /ledEQ                        |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Assign Instrument btn       |   /Instrument                  |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Assign Instrument led       |  /ledInstrument                |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Bank Left btn               |  /BankL                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Bank Right btn              |  /BankR                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Channel Left btn            |  /ChannelL                     |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Channel Right btn           |  /ChannelR                     |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Flip btn                    |  /Flip                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Flip led                    |  /ledFlip                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Global btn                  |  /Global                       |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Global led                  |  /ledGlobal                    |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | F1 to F8                    |  /F1 to /F8                    |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Midi Tracks btn             |  /MidiTracks                   |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Inputs btn                  |  /Inputs                       |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Audio Tracks btn            |  /AudioTracks                  |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Audio Instrument btn        |  /AudioInstrument              |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Aux btn                     |  /Aux                          |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Busses btn                  |  /Busses                       |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Outputs btn                 |  /Outputs                      |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | User btn                    |  /User                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Shift btn                   |  /Shift                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Option btn                  |  /Option                       |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Control btn                 |  /Control                      |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Alt btn                     |  /Alt                          |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Read/Off btn                |  /ReadOff                      |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Read/Off led                |  /ledReadOff                   |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Write btn                   |  /Write                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Write led                   |  /ledWrite                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Trim btn                    |  /Trim                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Trim led                    |  /ledTrim                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Touch btn                   |  /Touch                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Touch led                   |  /ledTouch                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Latch btn                   |  /Latch                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Latch led                   |  /ledLatch                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Group btn                   |  /Group                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Group led                   |  /ledGroup                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Save btn                    |  /Save                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Save led                    |  /ledSave                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Undo btn                    |  /Undo                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Undo led                    |  /ledUndo                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Cancel btn                  |  /Cancel                       |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Enter btn                   |  /Enter                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Markers btn                 |  /Markers                      |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Markers led                 |  /ledMarkers                   |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Nudge btn                   |  /Nudge                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Nudge led                   |  /ledNudge                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Cycle btn                   |  /Cycle                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Cycle led                   |  /ledCycle                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Drop btn                    |  /Drop                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Drop led                    |  /ledDrop                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Replace btn                 |  /Replace                      |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Replace led                 |  /ledReplace                   |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Click btn                   |  /Click                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Click led                   |  /ledClick                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Solo btn                    |  /Solo                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Solo led                    |  /ledSolo                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Rewind btn                  |  /Rewind                       |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Rewind led                  |  /ledRewind                    |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Forward btn                 |  /Forward                      |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Forward led                 |  /ledForward                   |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Stop btn                    |  /Stop                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Stop led                    |  /ledStop                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Play btn                    |  /Play                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Play led                    |  /ledPlay                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Rec btn                     |  /Rec                          |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Rec led                     |  /ledRec                       |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Up btn                      |  /Up                           |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Up led                      |  /ledUp                        |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Down btn                    |  /Down                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Down led                    |  /ledDown                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Scrub btn                   |  /Scrub                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Scrub led                   |  /ledScrub                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Zoom btn                    |  /Zoom                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Zoom led                    |  /ledZoom                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Left btn                    |  /Left                         |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Left led                    |  /ledLeft                      |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Right btn                   |  /Right                        |  Pressed : 1 / Released : 0 |    
    |                             |                                |                             |    
    | Right led                   |  /ledRight                     |  On : 1 / Off : 0           |    
    |                             |                                |                             |    
    | Scrub wheel                 |  /Jog                          |  CW : 0 / CCW : 1           |    
    |                             |                                |                             | 
    +-----------------------------+--------------------------------+-----------------------------+    

    +-----------------------------+--------------------------------+-----------------------------+       
    |          LABELS             |          OSC Address           |             /               |    
    +-----------------------------+--------------------------------+-----------------------------+    
    |                             |                                |                             |    
    | VPOT Assign                 |  /labelVPOTAssign              |                             |    
    |                             |                                |                             |    
    | Display                     |  /labelDisplay                 |                             |    
    |                             |                                |                             |    
    | Track                       |  /labelTrack                   |                             |    
    |                             |                                |                             |    
    | Send                        |  /labelSend                    |                             |    
    |                             |                                |                             |    
    | Pan                         |  /labelPan                     |                             |    
    |                             |                                |                             |    
    | Plugin                      |  /labelPlugin                  |                             |    
    |                             |                                |                             |    
    | EQ                          |  /labelEQ                      |                             |    
    |                             |                                |                             |    
    | Intrument                   |  /labelInstrument              |                             |    
    |                             |                                |                             |    
    | Name / Value                |  /labelNameValue1              |                             |
    |                             |  /labelNameValue2              |                             |    
    |                             |                                |                             |    
    | Smpte / Beats               |  /labelSmpteBeats1             |                             |    
    |                             |  /labelSmpteBeats2             |                             |    
    |                             |                                |                             |    
    | Flip                        |  /labelFlip                    |                             |    
    |                             |                                |                             |    
    | Global                      |  /labelGlobal                  |                             |    
    |                             |                                |                             |    
    | Function Select             |  /labelFunction                |                             |    
    |                             |                                |                             |    
    | F1                          |  /labelF1                      |                             |    
    |                             |                                |                             |    
    | F2                          |  /labelF2                      |                             |    
    |                             |                                |                             |    
    | F3                          |  /labelF3                      |                             |    
    |                             |                                |                             |    
    | F4                          |  /labelF4                      |                             |    
    |                             |                                |                             |    
    | F5                          |  /labelF5                      |                             |    
    |                             |                                |                             |    
    | F6                          |  /labelF6                      |                             |    
    |                             |                                |                             |    
    | F7                          |  /labelF7                      |                             |    
    |                             |                                |                             |    
    | F8                          |  /labelF8                      |                             |    
    |                             |                                |                             |    
    | Global View                 |  /labelGlobalView              |                             |    
    |                             |                                |                             |    
    | MIDI Tracks                 |  /labelMidiTracks1             |                             |    
    |                             |  /labelMidiTracks2             |                             |    
    |                             |                                |                             |    
    | Inputs                      |  /labelInputs                  |                             |    
    |                             |                                |                             |    
    | Audio Tracks                |  /labelAudioTracks1            |                             |    
    |                             |  /labelAudioTracks2            |                             |    
    |                             |                                |                             |    
    | Audio Instrument            |  /labelAudioInstrument1        |                             |    
    |                             |  /labelAudioInstrument2        |                             |    
    |                             |                                |                             |    
    | Aux                         |  /labelAux                     |                             |    
    |                             |                                |                             |    
    | Busses                      |  /labelBusses                  |                             |    
    |                             |                                |                             |    
    | Outputs                     |  /labelOutputs                 |                             |    
    |                             |                                |                             |    
    | User                        |  /labelUser                    |                             |    
    |                             |                                |                             |    
    | Modifiers                   |  /labelModifiers               |                             |    
    |                             |                                |                             |    
    | Shift                       |  /labelShift                   |                             |    
    |                             |                                |                             |    
    | Option                      |  /labelOption                  |                             |    
    |                             |                                |                             |    
    | Control                     |  /labelControl                 |                             |    
    |                             |                                |                             |    
    | Alt                         |  /labelAlt                     |                             |    
    |                             |                                |                             |    
    | Automation                  |  /labelAutomation              |                             |    
    |                             |                                |                             |    
    | ReadOff                     |  /labelRead/Off                |                             |    
    |                             |                                |                             |    
    | Write                       |  /labelWrite                   |                             |    
    |                             |                                |                             |    
    | Trim                        |  /labelTrim                    |                             |    
    |                             |                                |                             |    
    | Touch                       |  /labelTouch                   |                             |    
    |                             |                                |                             |    
    | Latch                       |  /labelLatch                   |                             |    
    |                             |                                |                             |    
    | Group                       |  /labelGroup                   |                             |    
    |                             |                                |                             |    
    | Utilities                   |  /labelUtilities               |                             |    
    |                             |                                |                             |    
    | Save                        |  /labelSave                    |                             |    
    |                             |                                |                             |    
    | Undo                        |  /labelUndo                    |                             |    
    |                             |                                |                             |    
    | Cancel                      |  /labelCancel                  |                             |    
    |                             |                                |                             |    
    | Enter                       |  /labelEnter                   |                             |    
    |                             |                                |                             |    
    | Transport                   |  /labelTransport               |                             |    
    |                             |                                |                             |    
    | Markers                     |  /labelMarkers                 |                             |    
    |                             |                                |                             |    
    | Nudge                       |  /labelNudge                   |                             |    
    |                             |                                |                             |    
    | Cycle                       |  /labelCycle                   |                             |    
    |                             |                                |                             |    
    | Drop                        |  /labelDrop                    |                             |    
    |                             |                                |                             |    
    | Replace                     |  /labelReplace                 |                             |    
    |                             |                                |                             |    
    | Click                       |  /labelClick                   |                             |    
    |                             |                                |                             |    
    | Solo                        |  /labelSolo                    |                             |    
    +-----------------------------+--------------------------------+-----------------------------+    

# Surface control to midi
This part is related in the pdf written by myself, in the doc folder of the repository.
