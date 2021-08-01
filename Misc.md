Some tips about other features and playback.

## Other Features
### Menu Bar
#### Edit
- **Instrument Mask** or **Volume Mask** can be used to disable automatic instrument or volume input when you enter notes in a pattern.

#### Song
- **Transpose Song** - Transposes the entire song.
- **Swap Tracks** - Swap the data of any two tracks.
- **Hide Tracks** - Specifies which tracks to display in the order list and pattern editor. Note that all track data is stored in the file even if the track is hidden.

#### Module
- **Comments** - Display and edit module comments.
- **Cleanup** - Optimize the module to reduce the file size.
  - **Remove Unused Instruments** - Removes the instruments and instrument properties that are not used in the pattern.
  - **Remove Unused Patterns** - Removes event information registered for patterns that are not registered in the order list.
  - **Remove Duplicate Instruments** - Combines instruments with the same parameters into one.
  - **Remove Unused ADPCM Samples** - Removes unused ADPCM samples on an ADPCM instrument or ADPCM drum kit.
- **Key Signature Manager** - Set key signatures of the song.

#### Tracker
- **Set Row Marker** - Set a marker at the current step. Note that markers are different from bookmarks, and only one can be set for a song.
  You can play the song from the marker position with Ctrl+F7.
- If there is a problem with the sound, such as the sound stops playing, you can initialize the sound by pressing the F12 key.

#### About (Help)
- Display the effect list by pressing "Effect List" or the F1 key.

## Performance information
- The pitch can be controlled in 32 steps during one note (e.g. C-C#). The change is linear and is constant regardless of the pitch.
- When the buzzer effect and hardware envelope are executed at the same time in the SSG instrument, the buzzer effect has priority to perform.
- BambooTracker uses x8bit mode for ADPCM address access. Addressing is done every 32 bytes, so by setting the sample length before conversion to a multiple of 64, you can successfully loop ADPCM samples without silence.
