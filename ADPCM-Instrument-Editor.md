The ADPCM instrument editor is used to edit ADPCM instrument settings.  
In ADPCM instrument editor, you can set envelope and pitch for one ADPCM sample.

## Sample Property
Set the sample in the sample properties.

To load a sample, select a file from the Import key or drag and drop the file into the editor. Please refer to [[File I/O]] for the types of files that can be read.  
The location of the loaded sample in memory can be checked in the upper right Memoory.  
Checking Repeat will play the sample in a loop.  
Use "Clear" to delete the sample.

The Root key sets the reference pitch and sample rate for sample playback. The tracker calculates the sample pitch based on this setting.

![Sample property](./img/adpcm_sample.png)

## Envelope Property
The volume change (envelope) is set in the envelope property.

You can select 3 types of sequence release in the envelope properties. Left-click on the release to change the type.

- **Fixed** - Executes at the specified volume from the release point when the key is off. MML is `|`.
- **Absolute** - Run from the first point after the release point that reaches the key-off volume. MML is `/`.
- **Relative** - Executes from the release point with the volume set to the maximum volume when the key is off. MML is `:`.

![Envelope property](./img/adpcm_envelope.png)

## Arpeggio Property
The arpeggio property sets the pitch change sequence in semitones.

The sequence can be set to Type.

- **Absolute** - Executes the pitch with absolute change based on the pitch of the actual note.
- **Fixed** - Executes at the pitch specified in the sequence regardless of the note pitch.
- **Relative** - Runs with the actual note pitch as the initial pitch, relative to the previous tick pitch.

![Arpeggio property](./img/adpcm_arpeggio.png)

## Pitch Property
The pitch property sets the pitch change sequence in pitch units.

The sequence can be set to Type.

- **Absolute** - Executes the pitch with absolute change based on the pitch of the actual note.
- **Relative** - Runs with the actual note pitch as the initial pitch, relative to the previous tick pitch.

![Pitch property](./img/adpcm_pitch.png)
