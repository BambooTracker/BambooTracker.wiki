- [Effect List](#effect-list)
- [Effect Details](#effect-details)
  - [Arpeggio](#arpeggio)
  - [Portamento Up](#portamento-up)
  - [Portamento Down](#portamento-down)
  - [Tone Portamento](#tone-portamento)
  - [Vibrato](#vibrato)
  - [Tremolo](#tremolo)
  - [Panning](#panning)
  - [Volume Slide Down](#volume-slide-down)
  - [Volume Slide Up](#volume-slide-up)
  - [Position Jump](#position-jump)
  - [Song End](#song-end)
  - [Pattern Break](#pattern-break)
  - [Speed/Tempo Change](#speedtempo-change)
  - [Note Delay](#note-delay)
  - [Auto envelope](#auto-envelope)
  - [Hardware envelope period 1](#hardware-envelope-period-1)
  - [Hardware envelope period 2](#hardware-envelope-period-2)
  - [Groove](#groove)
  - [Detune](#detune)
  - [Note Slide Up](#note-slide-up)
  - [Note Slide Down](#note-slide-down)
  - [Note Cut](#note-cut)
  - [Transpose Delay](#transpose-delay)
  - [Tone/Noise Mix](#tonenoise-mix)
  - [Master Volume](#master-volume)
  - [Noise pitch](#noise-pitch)
  - [AR Control](#ar-control)
  - [DR Control](#dr-control)
  - [FB Control](#fb-control)
  - [Volume Delay](#volume-delay)
  - [ML Control](#ml-control)
  - [RR Control](#rr-control)
  - [TL Control](#tl-control)
- [Exclusive Effects](#exclusive-effects)
- [Trigger Events of Effects](#trigger-events-of-effects)

[Arpeggio]: #arpeggio
[Portamento Up]: #portamento-up
[Portamento Down]: #portmento-down
[Tone Portamento]: #tone-portamento
[Vibrato]: #Vibrato
[Tremolo]: #Tremolo
[Panning]: #Panning
[Volume Slide Down]: #volume-slide-down
[Volume Slide Up]: #volume-slide-up
[Position Jump]: #position-jump
[Song End]: #song-end
[Pattern Break]: #pattern-break
[Speed/Tempo Change]: #speedtempo-change
[Note Delay]: #note-delay
[Groove]: #groove
[Detune]: #detune
[Note Slide Up]: #note-slide-up
[Note Slide Down]: #note-slide-down
[Note Cut]: #note-cut
[Transpose Delay]: #transpose-delay
[Master Volume]: #master-volume
[Volume Delay]: #volume-delay
[Auto envelope]: #auto-envelope
[Hardware envelope period 1]: #hardware-envelope-period-1
[Hardware envelope period 2]: #hardware-envelope-period-2
[Tone/Noise Mix]: #tonenoise-mix
[Noise pitch]: #noise-pitch
[AR Control]: #ar-control
[DR Control]: #dr-control
[FB Control]: #fb-control
[ML Control]: #ml-control
[RR Control]: #rr-control
[TL Control]: #tl-control

-----

## Effect List
| Effect | FM                   | SSG                          | Drum                 |
| ------ | -------------------- | ---------------------------- | -------------------- |
| 00xy   | [Arpeggio]           | [Arpeggio]                   | -                    |
| 01xx   | [Portamento Up]      | [Portamento Up]              | -                    |
| 02xx   | [Portamento Down]    | [Portamento Down]            | -                    |
| 03xx   | [Tone Portamento]    | [Tone Portamento]            | -                    |
| 04xy   | [Vibrato]            | [Vibrato]                    | -                    |
| 07xy   | [Tremolo]            | [Tremolo]                    | -                    |
| 08xx   | [Panning]            | -                            | [Panning]            |
| 0A0x   | [Volume Slide Down]  | [Volume Slide Down]          | -                    |
| 0Ax0   | [Volume Slide Up]    | [Volume Slide Up]            | -                    |
| 0Bxx   | [Position Jump]      | [Position Jump]              | [Position Jump]      |
| 0Cxx   | [Song End]           | [Song End]                   | [Song End]           |
| 0Dxx   | [Pattern Break]      | [Pattern Break]              | [Pattern Break]      |
| 0Fxx   | [Speed/Tempo Change] | [Speed/Tempo Change]         | [Speed/Tempo Change] |
| 0Gxx   | [Note Delay]         | [Note Delay]                 | [Note Delay]         |
| 0Hxy   | -                    | [Auto envelope]              | -                    |
| 0Ixx   | -                    | [Hardware envelope period 1] | -                    |
| 0Jxx   | -                    | [Hardware envelope period 2] | -                    |
| 0Oxx   | [Groove]             | [Groove]                     | [Groove]             |
| 0Pxx   | [Detune]             | [Detune]                     | -                    |
| 0Qxy   | [Note Slide Up]      | [Note Slide Up]              | -                    |
| 0Rxy   | [Note Slide Down]    | [Note Slide Down]            | -                    |
| 0Sxx   | [Note Cut]           | [Note Cut]                   | [Note Cut]           |
| 0Txy   | [Transpose Delay]    | [Transpose Delay]            | -                    |
| 0Vxx   | -                    | [Tone/Noise mix]             | [Master Volume]      |
| 0Wxx   | -                    | [Noise pitch]                | -                    |
| Axyy   | [AR Control]         | -                            | -                    |
| Dxyy   | [DR Control]         | -                            | -                    |
| FBxx   | [FB Control]         | -                            | -                    |
| Mxyy   | [Volume Delay]       | [Volume Delay]               | [Volume Delay]       |
| MLxy   | [ML Control]         | -                            | -                    |
| RRxy   | [RR Control]         | -                            | -                    |
| Txyy   | [TL Control]         | -                            | -                    |

## Effect Details
### Arpeggio
- FM, SSG: `00xy`  
  x: Difference between the first sound (current sound) and the second sound [0-F]  
  y: Difference between the first sound (current sound) and the third sound [0-F]

Used for arpeggios.
Execute in order of 1→2→3→1→2→3→1→... in tick units.
The difference between each pitch is higher for notes that are pronounced later in semitone steps.
The execution is stopped to set `0000`.

### Portamento Up
- FM, SSG: `01xx`  
  xx: Depth [00-FF]

Repeats adding the depth to the current pitch in ticks.
The execution is stopped to set `0100`.

### Portamento Down
- FM, SSG: `02xx`  
  xx: Depth [00-FF]

Repeats the subtraction by the depth to the current pitch in ticks.
The execution is stopped to set `0200`.

### Tone Portamento
- FM, SSG: `03xx`  
  xx: Depth [00-FF]

The pitch changes smoothly between notes.
The pitch is changed by the depth in ticks.
It affects the notes after the same step as the effect declaration.
The execution is stopped to set `0300`.

### Vibrato
- FM, SSG: `04xy`  
  x: Period [0-F]  
  y: depth [0-F]

Performs vibrato (pitch fluctuation).
Changes pitch periodically in ticks.
As an example, the changes when period = 2 and depth = 1 are as shown in the figure below.

![Period and depth](./img/effect_waving.png)

The execution is stopped when period or depth is set to 0.

### Tremolo
- FM, SSG: `07xy`  
  x: Period [0-F]  
  y: depth [0-F]

Performs tremolo (volume fluctuation).
Changes the volume periodically in ticks.
The relationship between period and depth is similar to vibrato.
The execution is stopped when period or depth is set to 0.

### Panning
- FM, Drum: `07xx`
  
  | xx  | Position |
  | --- | -------- |
  | 00  | Silent   |
  | 01  | Right    |
  | 02  | Left     |
  | 03  | Center   |

Change the position where the sound is played.

### Volume Slide Down
- FM, SSG: `0A0x`  
  x: Depth [0-F]

Decreases the volume in ticks.
Depth is the amount of attenuation per tick.
The execution is stopped to set `0A00`.

### Volume Slide Up
- FM, SSG: `0Ax0`  
  x: Depth [0-F]

Amplifies the volume in ticks.
Depth is the amount of attenuation per tick.
The execution is stopped to set `0A00`.

### Position Jump
- FM, SSG, Drum: `0Bxx`  
  xx: Order number

After executing this step, move to the beginning of order xx.
Invalid if order xx does not exist.

### Song End
- FM, SSG, Drum: `0Cxx`  
  xx: Any value

After performing this step, the song will stop playing.

### Pattern Break
- FM, SSG, Drum: `0Dxx`  
  xx: Step number

After executing this step, move to step xx of the next order.
Invalid if step xx does not exist.

### Speed/Tempo Change
- FM, SSG, Drum: `0Fxx`
  
  | xx    | Effect |
  | ----- | ------ |
  | 00-1F | Speed  |
  | 20-FF | Tempo  |

Change the speed or tempo to xx.
Depending on the value of xx, the change target changes to either.

### Note Delay
- FM, SSG, Drum: `0Gxx`  
  xx: Delay count [00-FF]

Delay note on this step by tick xx counts.
This effect also affects the execution of effects declared in the same step.
The count that delays execution must be less than the number of ticks per step.

### Auto envelope
- SSG: `0Hxy`  
  
  | x   | Effect                                       |
  | --- | -------------------------------------------- |
  | 0   | Control envelope period by `0Ixx` and `0Jxx` |
  | 1-7 | Left-shift envelope period by 8-x            |
  | 8   | Set envelope to default period               |
  | 9-F | Right-shift envelope period by x-8           |
  
  | y      | Effect                                  |
  | ------ | --------------------------------------- |
  | 0      | Stop the execution of hardware envelope |
  | 1-3, 9 | Set envelope shape to SSGEG Type 1      |
  | 4-7, D | Set envelope shape to SSGEG Type 5      |
  | 8      | Set envelope shape to SSGEG Type 0      |
  | A      | Set envelope shape to SSGEG Type 2      |
  | B      | Set envelope shape to SSGEG Type 3      |
  | C      | Set envelope shape to SSGEG Type 4      |
  | E      | Set envelope shape to SSGEG Type 6      |
  | F      | Set envelope shape to SSGEG Type 7      |

Set hardware envelope.
For the envelope shape types, check [[Sound Chip]].  
Don't use this effect while using the buzzer effect.

### Hardware envelope period 1
- SSG: `0Ixx`  
  xx: High byte of envelope period [00-FF]

Set high byte of hardware envelope period.

### Hardware envelope period 2
- SSG: `0Jxx`  
  xx: Low byte of envelope period [00-FF]

Set low byte of hardware envelope period.

### Groove
- FM, SSG, Drum: `0Oxx`  
  xx: Groove number

Enable groove xx.
Invalid when groove xx does not exist.

### Detune
- FM, SSG: `0Pxx`  
  xx: Pitch [00-FF]

Add xx-80 to the track pitch.

### Note Slide Up
- FM, SSG: `0Qxy`  
  x: Speed [0-F]  
  y: semitone [0-F]

From the start of this step or note-on to tick x count, the current note is changed to a pitch higher by y in semitones.

### Note Slide Down
- FM, SSG: `0Rxy`  
  x: Speed [0-F]  
  y: semitone [0-F]

From the start of this step or note-on to tick x count, the current note is changed to a lower pitch by y in semitones.

### Note Cut
- FM, SSG, Drum: `0Sxx`  
  xx: Delay count [01-FF]

Take note-off after xx counts from the start of this step or note-on.

### Transpose Delay
- FM, SSG: `0Txy`
  
  | x   | Effect                  |
  | --- | ----------------------- |
  | 1-7 | Delay count（Upward）   |
  | 9-F | Delay count（Downward） |

  y: Seminote count [0-F]

The pitch is changed after xx counts from the start of this step or note-on.
The actual delay count for the downward change is x-8.
This effect affects only the notes that are sounding.

### Tone/Noise Mix
- SSG: `0Vxx`
  
  | xx  | Effect       |
  | --- | ------------ |
  | 00  | No sound     |
  | 01  | Tone         |
  | 02  | Noise        |
  | 03  | Tone & Noise |

Set tone/noise output of SSG channel.

### Master Volume
- Drum: `0Vxx`  
  xx: Volume [00-3F]

Sets the volume of the entire drum.

### Noise pitch
- SSG: `0Wxx`  
  xx: Pitch [00-1F]

Sets the SSG noise pitch.

### AR Control
- FM: `Axyy`  
  x: Operator number [1-4]
  yy: Attack rate [00-1F]

  Set the AR value of the operator x.

### DR Control
- FM: `Dxyy`  
  x: Operator number [1-4]
  yy: Decay rate [00-1F]

  Set the DR value of the operator x.

### FB Control
- FM: `FBxx`  
  xx: Feedback [00-07]

  Set the FB value.

### Volume Delay
- FM, SSG, Drum: `Mxyy`  
  x: Delay count [1-F]  
  yy: Volume [00-FF]

The volume is changed after xx counts from the start of this step or note-on.
This effect affects only the notes that are sounding.

### ML Control
- FM: `MLxy`  
  x: Operator number [1-4]
  y: Multiple [0-F]

  Set the ML value of the operator x.

### RR Control
- FM: `RRxy`  
  x: Operator number [1-4]
  y: Release rate [0-F]

  Set the RR value of the operator x.

### TL Control
- FM: `Txyy`  
  x: Operator number [1-4]
  yy: Total level [00-7F]

  Set the TL value of the operator x.

## Exclusive Effects
Some effects are executed exclusively.

- Portamento effects (`01xx`, `02xx`, `03xx`)
- Volume slide (`0A0x`, `0Ax0`)
- Note slide effects (`0Qxy`, `0Rxy`)

Other effects can be used simultaneously.

## Trigger Events of Effects
The timing for loading each effect is as follows.

| Trigger event                               | Effect                                                                                                                                                                                                 |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Note on or 0G note on<br>If not, begin step | `00xy`, `01xx`, `02xx`, `03xx`, `04xy`, `07xy`, `08xx`, `0Axy`, `0Hxy`, `0Ixx`, `0Jxx`, `0Pxx`, `0Qxy`, `0Rxy`, `0Sxx`, `0Txy`, `0Vxx`, `0Wxx`, `Axyy`, `Dxyy`, `FBxx`, `Mxyy`, `MLxy`, `RRxy`, `Txyy` |
| Begin step                                  | `0Fxx`, `0Gxx`, `0Oxx`                                                                                                                                                                                 |
| End step                                    | `0Bxx`, `0Cxx`, `0Dxx`                                                                                                                                                                                 |
