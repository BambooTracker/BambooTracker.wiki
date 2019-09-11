BambooTracker is a music tracker for the Yamaha YM2608 (OPNA) sound chip which was used in NEC PC-8801/9801 series computers.

## YM2608 (OPNA)
YM2608 (OPNA) is a sound chip consisted of:

- 6 FM channels
- 3 SSG channels
- 6 internal drum sounds (bass drum, snare drum, hi-hat, cymbal, tom)
- 1 ADPCM channel

For details, refer to [[Sound Chip]].

## Tracker
A tracker is a form of composition tool. As in the list, events such as note-on are written in chronological order and moved from top to bottom for playback.

I will explain the structure of the song in this tracker.  
One data (file) created by the tracker is called a module. The module has multiple songs, instruments, and settings common to each song.  
In the song, each sound source channel is assigned to a track, and the track holds multiple patterns.  
Patterns are played by registering them in the song order. Orders are listed and are played in order from the top.  
The pattern has a structure in which the steps are arranged in chronological order. Note on / off and most events are described in steps.  
A tick is the smallest execution unit, and 1 step = n ticks. Events that vary by count (effects such as vibrato) are based on ticks.

The tracker has a jam mode and an edit mode. In edit mode, you can edit orders and patterns. Instead of editing in jam mode, you can play like a simple synthesizer using the keyboard.

The module settings and song settings are in the [[Settings Field]] and [[Module Properties]] in the upper part of the tracker. The instrument settings are [[Instrument List]] and each instrument. In the setting dialog, edit the order in [[Order List]] and edit the events in the pattern in [[Pattern Editor]]. For more detailed explanation, please refer to the page of each element.

![window](./img/window.png)
