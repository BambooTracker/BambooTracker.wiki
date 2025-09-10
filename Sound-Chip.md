BambooTracker uses YM2608 (OPNA) sound source.
YM2608 consists of:

- 6 FM channels (3ch expansion mode available)
- 3 SSG channels
- 6 sampled rhythm sounds (bass drum, snare drum, hi-hat, cymbal, tom, rim shot)
- 1 ADPCM channel

## FM
An FM sound source is a sound source that synthesizes one tone by combining multiple sine wave units called operators, and can generate complex waveforms with time changes.
YM2608's FM sound source combines one operator with a combination of four operators.
An operator is called a carrier when its output becomes a direct timbre output, and a modulator whose frequency is modulated (specifically, phase modulated) by another operator's output.  
FM sound source can generate a wide variety of sounds by operating the parameters of each operator.  
In addition, it has a pan function, and the timbre can be uttered from the left, center, or right.

### Parameters
There are 2 parameters related to the operator structure.

| ID  | Parameter | Description                                                                                                             |
| --- | --------- | ----------------------------------------------------------------------------------------------------------------------- |
| FB  | Feedback  | Number of times to feedback your output using the output of operator 1                                                  |
| AL  | Algorithm | Parameters that determine how operators are connected<br>See below for the relationship between numbers and connections |

![FM algorithms](./img/fm_algorithms.png)

There are several parameters that control the envelope and pitch of each operator.

| ID  | Parameters    | Description                                                                                                   |
| --- | ------------- | ------------------------------------------------------------------------------------------------------------- |
| AR  | Attack Rate   | The angle at which the envelope rises immediately after key-on (strictly, the ratio of length)                |
| TL  | Total Level   | Maximum volume value of envelope that ends at AR                                                              |
| DR  | Decay Rate    | Angle at which the envelope is attenuated from TL (strictly, the ratio of length)                             |
| SL  | Sustain Level | Envelope volume value at which DR attenuation ends                                                            |
| SR  | Sustain Rate  | The angle at which the envelope is attenuated from SL (strictly, the ratio of length)                         |
| RR  | Release Rate  | Angle at which the envelope decreases immediately after key-off (strictly speaking, the ratio of length)      |
| KS  | Key Scale     | A parameter that determines the degree to which the envelope execution speed increases according to the pitch |
| ML  | Multiple      | A parameter to increase the pitch by a specified number                                                       |
| DT  | Detune        | Shift the pitch a little (detune)                                                                             |

![FM envelope](./img/fm_envelope_graph.png)

The envelope can be the same as the hardware envelope of SSG (SSGEG).
The change of the envelope of SSGEG is set by DR, SR, SL, and RR.

### Hardware LFO
The YM2608 has a hardware LFO function that can modulate the amplitude of any operator (AMS) or modulate the pitch (PMS) to add fluctuation to the timbre.

Since the LFO parameters are the same for all FM channels, changing the LFO frequency will affect all sounds that use the LFO.

### FM 3ch Effect Mode
YM2608 has a effect sound mode.
In the effect sound mode, different frequencies can be output by each operator on the third channel of FM, and more complex modulation can be produced by the modulator at different pitches by the carrier.

In BambooTracker, the effect sound mode can be selected as the FM3ch expanded mode.

## SSG
The SSG sound source can produce a square wave, noise and two mixed sounds.
You can specify the frequency for the noise, but you cannot set the volume ratio between the square wave and the noise.  
There is only one noise speaker, which is shared by all channels.  
SSG does not have a pan function.

### Hardware Envelope
The volume control of SSG is performed by writing an arbitrary volume in the volume register or by executing the built-in envelope.

The built-in envelope has 8 shapes and has the execution frequency (speed) as a parameter.

![SSG-EG](./img/ssg_envelope_gate.png)

This envelope is called hardware envelope in BambooTracker.

It is not possible to specify any pitch when using the hardware envelope.
Therefore, software envelope cannot be used when hardware envelope is used.

There is only one envelope generator for hardware envelopes, and when using hardware envelopes for multiple channels, the same volume change will occur.

### Software Envelope
Like many other PSG/SSG trackers and MML drivers, BambooTracker can execute arbitrary envelopes by performing volume operations to write values to the volume register at high speed.
This tracker calls this as software envelope.

Software envelopes can execute envelopes with complex shapes that cannot be represented by hardware envelopes.

### Buzzer Effects
Normally, SSG can only play a square wave as a tone.
However, it is possible to play the sound of the hardware envelope waveform using a buzzer effect technique that uses the hardware envelope.

You can use the buzzer effect to produce a triangular wave or sawtooth wave, but you can create a waveform that masks these waveforms with a rectangular wave, producing a more distinctive sound.
Also, since the buzzer effect changes the timbre, it can be mixed with noise in the same way as with a square wave.

Since the buzzer effect uses a hardware envelope to generate the waveform, its volume cannot be changed arbitrarily, but the volume can be artificially affected by executing a square wave mask at various frequencies. The exact effect on the volume is somewhat unpredictable and may require some testing.

To change the square wave mask in the instrument editor, first select the square wave mask value, then click on the envelope bar you want to set.

<img width="781" height="516" alt="bamboo_tracker_how_to_set_square_mask" src="https://github.com/user-attachments/assets/cca962b4-ad2c-4b2c-95ff-c284e3e7b7eb" />

## Rhythm

YM2608 provides pre-recorded bass drum, snare drum, hi-hat, cymbal and tom samples.
With the rhythm sound source, you can change the volume, pan, and overall volume of these sounds.

## ADPCM
YM2608 has an ADPCM synthesis function, allowing arbitrary sample playback.
However, ADPCM samples must be stored in a separately prepared memory.
BambooTracker provides 256KB of virtual DRAM as external memory.
