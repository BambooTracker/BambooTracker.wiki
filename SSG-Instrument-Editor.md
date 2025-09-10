The SSG instrument editor is used to edit SSG instrument settings.

## Waveform Property
Waveform properties set the waveform sequence. Please refer to [[Sound Chip]] for a detailed explanation of the waveform.

The sequence data column shows the following order from the bottom.

- **Sq** - Square wave
- **Tri** - Triangle
- **Saw** - Sawtooth
- **InvSaw** - Inversed sawtooth
- **SMTri** - Square-masked triangle
- **SMSaw** - Square-masked sawtooth
- **SMInvSaw** - Square-masked inversed sawtooth

For square wave masks (waveforms with *SM*), the mask frequency can be set separately from the basic pitch. The frequency setting is registered by entering a sequence with either the Raw (register value) or Tone/Mask ratio method selected in the Square mask group.

- **Raw (register value)** - Absolute specification that directly writes the specified value to the square wave frequency register.
- **Tone/Mask ratio** - A relative specification that automatically sets the mask frequency to match the specified ratio of the tone (basic pitch) frequency.

![Waveform property](./img/ssg_waveform.png)

To change the square wave mask per step of an envelope, first choose a raw square wave mask value, then click on the envelope bar step you want to set.

<img width="781" height="516" alt="bamboo_tracker_how_to_set_square_mask" src="https://github.com/user-attachments/assets/5324305d-ea74-447c-80c9-3664507db6a1" />

## Tone/Noise Property
The tone/noise property sets the tone (normal waveform) and noise sequence.

Tone and Noise rows control the timbre mixer. If noise is enabled, you can set the noise period.

![Tone/Noise property](./img/ssg_tonenoise.png)

## Envelope Property
The volume change (envelope) is set in the envelope property.

The sequence data column shows the following order from the bottom.

- **0-15** - Use the software envelope. Specify the SSG volume change in a sequence with 15 as the maximum volume.
- **HEnv 0-7** - Use hardware envelope. The numbers correspond to SSGEG numbers. Please refer to [[Sound Chip]] for SSGEG.

The frequency can be set in the hardware envelope. The frequency setting is registered by entering a sequence with either the Raw (register value) or Tone/Env ratio method selected in the Hardware envelope frequency groupbox.

- **Raw (register value)** - Absolute specification that directly writes the specified value to the frequency register of the hardware envelope.
- **Tone/Env ratio** - Relative setting that automatically sets the mask frequency to the specified ratio with the tone (basic pitch) frequency.

You can select 3 types of sequence release in the envelope properties. Left-click on the release to change the type.

- **Fixed** - Executes at the specified volume from the release point when the key is off. MML is `|`.
- **Absolute** - Run from the first point after the release point that reaches the key-off volume. MML is `/`.
- **Relative** - Executes from the release point with the volume set to the maximum volume when the key is off. MML is `:`.

![Envelope property](./img/ssg_envelope.png)

## Arpeggio Property
The arpeggio property sets the pitch change sequence in semitones.

The sequence can be set to Type.

- **Absolute** - Executes the pitch with absolute change based on the pitch of the actual note.
- **Fixed** - Executes at the pitch specified in the sequence regardless of the note pitch.
- **Relative** - Runs with the actual note pitch as the initial pitch, relative to the previous tick pitch.

![Arpeggio property](./img/ssg_arpeggio.png)

## Pitch Property
The pitch property sets the pitch change sequence in pitch units.

The sequence can be set to Type.

- **Absolute** - Executes the pitch with absolute change based on the pitch of the actual note.
- **Relative** - Runs with the actual note pitch as the initial pitch, relative to the previous tick pitch.

![Pitch property](./img/ssg_pitch.png)
