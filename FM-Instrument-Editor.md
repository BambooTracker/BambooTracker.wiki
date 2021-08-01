The FM instrument editor is used to edit FM instrument settings.

---

## Envelope Property
Sets the envelope that forms the FM tone.
For the meaning of each envelope parameter, refer to [[Sound Chip]].

The current algorithm is displayed in the upper right of the editor.

Each operator is grouped, and the operator can be enabled/disabled by changing the group check status. The outline of the operator envelope is displayed on the right side of each operator group.
To use SSGEG for the envelope, check SSGEG and use the slider to select the outline.

Right-clicking on the envelope editor opens a context menu where you can copy or paste all envelope parameters or operator parameters.
When pasting an envelope, it can be read from texts written in text format such as MML.
Please refer to [[Configuration]] for the types of formats that can be imported and how to edit them.

![Envelope property](./img/fm_envelope.png)

---

## LFO Property
Use FM's hardware LFO function to modulate the tone.  
The modulation is controlled by the following three parameters. Note that these parameters are shared between **all FM instruments** at runtime.

- **Freq** - Modulation speed (frequency)
- **PMS (Phase Modulation Sensitivity)** - Phase modulation degree
- **AMS (Amplitude Modulation Sensitivity)** - Amplitude modulation degree

The timing for executing the LFO is set by Start count.

In the AM operators group, set which operators are modulated by the set LFO.

Right-clicking on the LFO editor opens a context menu that allows you to copy and paste LFO parameters.

## Operator Sequence Property
In the operator sequence property, the sequence of each envelope parameter is set. Parameter selection can be set in Operator. For the sequence editor, see [[Instrument Editor]].

## Envelope Reset
If the FM envelope is turned on immediately after the key is turned off, the rise of the envelope may change faster than specified by AR. This is because the envelope is not reset when the key is turned on, and is affected by the RR change after the previous key-off.  
To prevent this, BambooTracker has the ability to reset the envelope one tick before the next key-on. Check this to enable envelope reset.  
When using an instrument being edited on FM3ch in FM3ch expansion mode, the envelope reset can be set for each operator in the FM 3ch group.

![LFO and operator sequemce properties](./img/fm_lfo_operator_sequence.png)

---

## Arpeggio Property
The arpeggio property sets the pitch change sequence in semitones.

Set the operator to execute the sequence specified in Operator. Normally, All is selected, and each operator's own sequence can be set only when using FM3ch in FM3ch expansion mode.

The sequence can be set to Type.

- **Absolute** - Executes the pitch with absolute change based on the pitch of the actual note.
- **Fixed** - Executes at the pitch specified in the sequence regardless of the note pitch.
- **Relative** - Runs with the actual note pitch as the initial pitch, relative to the previous tick pitch.

## Pitch Property
The pitch property sets the pitch change sequence in pitch units.

Set the operator to execute the sequence specified in Operator. Normally, All is selected, and each operator's own sequence can be set only when using FM3ch in FM3ch expansion mode.

The sequence can be set to Type.

- **Absolute** - Executes the pitch with absolute change based on the pitch of the actual note.
- **Relative** - Runs with the actual note pitch as the initial pitch, relative to the previous tick pitch.

![Arpeggio and pitch properties](./img/fm_arpeggio_pitch.png)

---

## Panning property
The panning property is used to set the panning sequence.

When Left and Right are turned on at the same time, the voice will be centered; if both are turned off, the voice will be silent.
