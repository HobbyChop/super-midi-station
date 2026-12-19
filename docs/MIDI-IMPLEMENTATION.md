# Super MIDI Station: MIDI Implementation

What SUPER SOUND LAB understands at MIDI IN and what it sends from MIDI OUT. It
goes with the Owner's Manual, which explains SUPER SOUND LAB's pages.

In this document channels count from 1 to 16 and program numbers from 1 to
128, as most gear shows them. Controller numbers and values are 0 to 127.
Bytes of a message are in hexadecimal. A MIDI file played on the `SONGS`
page is treated exactly like the same messages arriving at MIDI IN.

## Contents

1. [Implementation chart](#1-implementation-chart)
2. [Channels, voices and modes](#2-channels-voices-and-modes)
3. [Notes, velocity and pitch bend](#3-notes-velocity-and-pitch-bend)
4. [Program change and bank select](#4-program-change-and-bank-select)
5. [Controllers](#5-controllers)
6. [Registered and non-registered parameters](#6-registered-and-non-registered-parameters)
7. [System exclusive](#7-system-exclusive)
8. [The drum kit](#8-the-drum-kit)
9. [Controllers that write to the sound chip](#9-controllers-that-write-to-the-sound-chip)
10. [What is ignored](#10-what-is-ignored)
11. [What is sent](#11-what-is-sent)

---

## 1. Implementation chart

O: yes. X: no.

| Function | | Transmitted | Recognized | Remarks |
| --- | --- | --- | --- | --- |
| Basic channel | Default | 1 | 1 to 16 | Transmitted: the channel of the `PAD KEYS` page, kept with your setup. Recognized: all sixteen at once, each with its own sound. |
| | Changed | 1 to 16 | 1 to 16 | Each channel can be switched off (section 2). |
| Mode | Default | X | Poly on every channel | Each channel's mode is kept with your setup. |
| | Messages | X | Omni off, omni on, mono, poly | With the meanings given in section 2 |
| | Altered | X | X | |
| Note number | | 23 to 125 | 0 to 127 | Transmitted: the eight notes of the `PAD KEYS` scale |
| | True voice | | 0 to 127 | The highest notes are limited by the sound chip's top pitch. |
| Velocity | Note on | O (always 100) | O (1 to 127) | Received velocity follows the `VELOCITY CURVE` setting (section 3). |
| | Note off | X | X | A note on with velocity 0 is a note off. |
| Aftertouch | Key's | X | X | |
| | Channel's | X | X | |
| Pitch bend | | X | O | 14 bits. Range 2 semitones at the start, set by RPN 0. |
| Control change | | X | O | Section 5 lists every controller. |
| Program change | | X | O (1 to 128) | |
| | True number | | Bank 0: General MIDI 1 to 128. Bank 1: SUPER SOUND LAB's own list. | Section 4 |
| System exclusive | | X | O | Universal messages only (section 7) |
| System common | Song position | X | X | |
| | Song select | X | X | |
| | Tune request | X | X | |
| System real time | Clock | X | X | |
| | Start, continue, stop | X | X | |
| Other messages | All sound off (120) | X | O | |
| | Reset all controllers (121) | X | O | |
| | Local on/off (122) | X | X | |
| | All notes off (123) | X | O | |
| | Active sensing | X | X | |
| | System reset | X | X | |

Notes: with `MIDI THRU` set to `ON` on the `OPTIONS` page, what arrives
at MIDI IN is also sent from MIDI OUT while SUPER SOUND LAB is running: channel
messages (each with its status byte written out), real-time messages, and
system exclusive messages of up to 560 bytes. Song position, song select,
tune request, MIDI time code and longer system exclusive messages are not
passed on. With it `OFF`, as a new cartridge has it, nothing is. Running
status is understood.

## 2. Channels, voices and modes

SUPER SOUND LAB listens on all sixteen channels at once. Each channel has its own
sound, volume, pan, echo switch and controllers. The console's sound chip
has eight voices, so eight notes can sound at a time over all channels
together.

**How notes get voices.** A new note takes a free voice, the one that has
been idle longest. When none is free it takes a voice whose note is already
fading out; failing that, the voice of a drum (or any sound that plays
once) that is past its first 120 ms; and failing that, the voice with the
oldest note.

**Channel modes.** Each channel is in one of three modes. They are set with
X on the `CHANNELS` page, or by the mode messages below, and are kept with
your setup.

| Mode | What it means |
| --- | --- |
| Shares the voices | How every channel starts. Any number of notes, on whichever voices are free. |
| Own voice | One note at a time, on a voice that only this channel uses. No other channel can take that voice. A new note while one sounds moves its pitch without starting it again; when the newer key is let go the note falls back to a key still held. Up to eight channels can have their own voice: they get voice 1, 2 and so on in channel order. |
| Off | Nothing arriving at MIDI IN on this channel is acted on: no notes, no controllers, no program changes. |

Whenever a channel's mode changes, every note that is sounding stops.

**Mode messages.**

| Message | What it does |
| --- | --- |
| Controller 124 (omni off) | Every channel except the one it arrives on is switched off. That channel becomes the basic channel for controller 126 below. |
| Controller 125 (omni on) | Every channel that was off shares the voices again. |
| Controller 126 (mono) | The channel gets a voice of its own if one of the eight is still to be had. If all eight are taken it stays on the shared voices but still plays one note at a time. |
| Controller 126 with value M, on the channel that last received controller 124 | M channels, counting up from this one, each get a voice of their own and listen; a value of 0, or 8 and above, means eight. Other channels that had their own voice are switched off. |
| Controller 127 (poly) | The channel shares the voices again. On the basic channel after the message above: the other channels of the group are switched off and this one shares the voices. |

A channel that is off does not hear controllers 124 and 125 either. Send
controller 125 on a channel that is still listening.

## 3. Notes, velocity and pitch bend

| Message | What it does |
| --- | --- |
| Note on, `9n kk vv` | Plays note kk on channel n at velocity vv (1 to 127). Velocity 0 is a note off. Notes that arrive together start together. |
| Note off, `8n kk vv` | Ends the note. The release velocity is ignored. A sound that plays once (a drum, for example) plays to its end whatever the note off. |
| Pitch bend, `En ll mm` | Bends every note of the channel. The full range is 2 semitones up and down at the start; RPN 0 changes it. |
| Polyphonic pressure, `An`; channel pressure, `Dn` | Ignored |

**Loudness.** Velocity, volume (controller 7) and expression (controller 11)
are multiplied together and then squared: halving any one of them gives a
quarter of the level. Pan (controller 10) keeps the same overall loudness
from left to right. From release 35 every note sounds, at the sound chip's
lowest volume step at least, unless volume or expression is 0. Through
release 34, notes below about velocity 17 at volume 100 were silent.

**Velocity curve.** The `VELOCITY CURVE` setting on SUPER SOUND LAB's `OPTIONS`
page (release 36; release 35 had it on the cartridge's `SETTINGS` page)
replaces the velocity of each note received at MIDI IN before the loudness
calculation above. It is saved with the program's setup, not with a preset.

| Setting | Velocity used, for received velocity v | 32 becomes | 64 becomes | 96 becomes |
| --- | --- | --- | --- | --- |
| `SOFT 2` | 127 x (v / 127) ^ 0.5 | 64 | 90 | 110 |
| `SOFT 1` | 127 x (v / 127) ^ 0.71 | 48 | 78 | 104 |
| `NORMAL` (default) | v | 32 | 64 | 96 |
| `HARD` | 127 x (v / 127) ^ 1.41 | 18 | 48 | 85 |
| `FIXED 100` | 100 | 100 | 100 | 100 |

The result is never below 1, and 127 stays 127 except with `FIXED 100`. The
curve is not applied to MIDI files played from the SD card, to the notes of
`PAD KEYS`, or to what MIDI THRU sends to MIDI OUT. The voice list on
`VOICES` shows the velocity after the curve.

**Pitch.** Bend, vibrato, glides and the pitch envelope are worked out 200
times a second.

## 4. Program change and bank select

Bank select is controller 0. Controller 32 is ignored. The bank chosen
applies to the program changes that follow on that channel.

| Bank (controller 0) | A program change picks |
| --- | --- |
| 0 | The General MIDI program of that number, 1 to 128. Its sound is fetched from the card's `/gm` folder; this takes a moment the first time. Until it has arrived, and if there is no room for it in sound memory, the nearest built-in or factory sound plays in its place. |
| 1 and above | SUPER SOUND LAB's own list. Programs 1 to 8 are the built-in sounds: `SQUARE`, `SAW`, `TRIANGLE`, `SINE`, `PWM`, `SWEEP`, `SYNPAD`, `RESO`. A sound you have loaded has the number shown beside it on the `MY SOUNDS` page (`LOADED P16` is program 16), from 9 to 127. The number is set on the sound's settings page (`PROGRAM`) and saved with a preset; no two loaded sounds have the same one. A number that belongs to no loaded sound changes nothing. |

On a drum-kit channel (section 8) a program change does not fetch a sound.
It only sets the sound that plays for a key that has no drum.

## 5. Controllers

"On" means a value of 64 or above, "off" a value below 64.

| Controller | Name | What it does | Range, and value at the start |
| --- | --- | --- | --- |
| 0 | Bank select | Chooses what program changes mean (section 4) | 0: General MIDI. 1 and above: SUPER SOUND LAB's list. A channel whose sound is one of your own (not a built-in, factory or General MIDI sound) starts at 1, every other channel at 0 |
| 1 | Modulation | Vibrato depth | 0 to 127: none to 50 cents either way. Starts at 0 |
| 2 | Tremolo depth | The level of each note dips and returns, at the rate set with controller 79, starting when the note starts | 0 to 127: none, to all the way down to silence. 64 dips to half. Starts at 0 |
| 4 | Auto-pan depth | The channel's notes move left and right around its pan position, at the rate set with controller 79. Not used while controller 89 is on | 0 to 127: none, to all the way from left to right. Starts at 0 |
| 5 | Portamento time | How long a glide takes. Controller 37 adds fine steps | 0 to 127: none to about 5 seconds. The low values are very short: 64 is about 1.25 seconds. Starts at 0 |
| 6 | Data entry | Sets the parameter chosen with controllers 98 to 101 (section 6) | |
| 7 | Volume | The channel's level | 0 to 127. Starts at 100 |
| 10 | Pan | Left to right | 0 left, 64 middle, 127 right. Starts at 64 |
| 11 | Expression | A second level control, multiplied with volume | 0 to 127. Starts at 127 |
| 12 | Left level | The left side's level as a signed value, used while controller 89 is on | 64 is silent, 127 full, below 64 the same with the phase turned over. Starts at 127 |
| 13 | Right level | The same for the right side | Starts at 127 |
| 37 | Portamento time, fine | The fine half of controller 5 | 0 to 127 |
| 38 | Data entry, fine | The fine half of controller 6 (section 6) | |
| 44 | Left level, half step | On: adds half a step to controller 12 | On or off. Starts off |
| 45 | Right level, half step | On: adds half a step to controller 13 | On or off. Starts off |
| 64 | Sustain pedal | On: notes let go keep sounding until the pedal comes up | On or off |
| 65 | Portamento | On: each new note glides from the note before it on the channel | On or off |
| 66 | Sostenuto | On: holds the notes that are down at that moment, and only those | On or off |
| 68 | Legato | On: a new note while another of the channel sounds moves its pitch without starting it again | On or off |
| 69 | Pitch modulation | On: the pitch of the channel's notes is modulated by the output of the next lower voice (the sound chip's pitch modulation). See the notes below the table | On or off. Starts off |
| 70 | Sample start | Where in its sample a note begins. Only for a sound made of one sample that came from the card; built-in sounds and drums always start at the beginning | 0 to 127: from the beginning to 127/128 of the way through, to the nearest 16 samples. Starts at 0 |
| 71 | Resonance | The resonance of the sounds `PWM`, `SWEEP`, `SYNPAD` and `RESO`. No effect on other sounds | 64 leaves the sound as it is; 0 is a quarter, 127 nearly four times. Starts at 64 |
| 72 | Release time | How long a note takes to die away after note off | 0: the sound's own release. 1 to 127: from 40 ms to about 4 seconds. Starts at 0 |
| 73 | Swell time | A note rises to its level over this time: quickly for the first three quarters of the rise, slowly for the rest | 0: off. 1 to 127: from 4 ms to about 7 seconds, in 31 steps. Starts at 0 |
| 74 | Brightness | The filter cutoff of the same four sounds. No effect on other sounds | 64 leaves the sound as it is; 0 is four octaves lower, 127 nearly four higher. Starts at 64 |
| 75 | Fall time | Once a note is at its level (after the swell, if there is one) it falls in a straight line to silence over this time, whether or not the key is held | 0: off. 1 to 127: from 2 ms to about 4 seconds, in 31 steps. Starts at 0 |
| 76 | Vibrato rate | How fast the vibrato is | 0 to 127: 1 to 15 times a second. Starts at 81, about 5.6 a second |
| 77 | Vibrato fade-in | How long the vibrato takes to reach its depth once it begins | 0 to 127, in steps of 16 ms: none to about 2 seconds. Starts at 0 |
| 78 | Vibrato delay | How long a note sounds before its vibrato begins | 0 to 127, in steps of 16 ms: none to about 2 seconds. Starts at 0 |
| 79 | Tremolo and auto-pan rate | How fast the tremolo and the auto-pan are | 0 to 127: 1 to 15 times a second. Starts at 64, about 3.9 a second |
| 81 | Attack | The channel's own envelope: how fast a note comes up. Used while controller 83 is on | 0 fastest, 127 slowest, in 16 steps. Starts at 0 |
| 82 | Decay | How fast it then falls to the sustain level | 0 fastest, 127 slowest, in 8 steps. Starts at 0 |
| 83 | Own envelope | On: controllers 81, 82, 85 and 86 take the place of the sound's own envelope | On or off. Starts off |
| 84 | Portamento control | The next note of the channel glides from this note number, whether or not controller 65 is on | A note number, 0 to 127. Used once |
| 85 | Sustain time | How long a held note takes to die away | 127 never, 0 fastest, in 32 steps. Starts at 127 |
| 86 | Sustain level | The level the decay falls to | 0 to 127: one eighth to full, in 8 steps. Starts at 127 |
| 87 | Noise pitch | The pitch of the noise (one setting for all channels) | 0 to 127, in 32 steps |
| 89 | Use left and right levels | On: controllers 12 and 13 set the two sides, and pan is not used | On or off. Starts off |
| 90 | Echo delay | Sets the echo's delay at once. The echo is silent for a third of a second while it changes | Value divided by 8, in steps of 16 ms; sound memory limits it to 80 ms (values 40 and above). Values 0 to 7 switch the echo off |
| 92 | Echo amount | Sets `ECHO AMOUNT` for the time being (see the notes below the table) | 0 to 127: 0 to 10 |
| 94 | Echo repeats | Sets `ECHO REPEATS` for the time being | 0 to 127: 0 to 10 |
| 95 | Echo tone | Sets `ECHO TONE` for the time being | 0 to 127 in eleven steps, in the page's order: `BRIGHT`, `WARM`, `DARK`, then the eight bands |
| 98, 99 | NRPN, low and high | Choose a non-registered parameter (section 6) | |
| 100, 101 | RPN, low and high | Choose a registered parameter (section 6) | |
| 102 | Echo | On: the channel's notes go through the echo | On or off. Kept with your setup |
| 103 | Noise | On: the channel's notes are noise instead of their sound | On or off. Starts off |
| 120 | All sound off | Stops the channel's notes at once | Any value |
| 121 | Reset all controllers | Pitch bend to the middle, modulation to 0, expression to 127; tremolo and auto-pan depth to 0; sustain, sostenuto, legato, portamento and pitch modulation off; no parameter chosen. On any channel, it also returns the echo to the `FX` page's settings (see the notes below the table) | Any value |
| 123 | All notes off | Stops the channel's notes at once | Any value |
| 124, 125, 126, 127 | Omni off, omni on, mono, poly | Channel modes (section 2) | |

Controller 90 does not change the `DELAY` setting of the `FX`
page, which is the one kept on the card.

**The echo's amount, repeats and tone (92, 94, 95).** The sound chip has
one echo for all channels, so these act on all of them, whatever channel
they arrive on. They take the place of the `FX` page's settings without
changing them, and last until the MIDI file that sent them ends, until a
setting is changed on the `FX` page, until controller 121 (reset all
controllers) arrives on any channel, or until SUPER SOUND LAB is left. They
are heard once a channel has its echo on (controller 102). Controllers 91
and 93, where reverb and chorus levels are usually sent, are ignored on
purpose: most MIDI files set them on every channel, and each would have
set the one echo.

**Swell and fall (73, 75).** While either is not 0 it takes the place of
the sound's own envelope, and of the envelope of controllers 81 to 86. The
release after note off is not changed. Both act on notes that start after
the controller arrives.

**Pitch modulation (69).** The sound chip modulates a voice by its lower
neighbor: voice 2 by voice 1, voice 3 by voice 2, and so on. Voice 1 is
never modulated. To choose the pair, give two channels a voice of their own
(controller 126, or X on the `CHANNELS` page): they get voices in channel
order, so the higher of two neighboring channels is modulated by the lower
one. On a channel that shares the voices, the note is modulated by
whatever the voice below it is playing. The `VOICES` page shows which voice
a note is on. Controller 14 (section 9) sets the same switches by voice.

**Tremolo, auto-pan, vibrato delay and fade-in (2, 4, 79, 78, 77)** are
worked out by the cartridge, not the sound chip, so they need no voice of
their own and work with every sound.

None of the controllers in these four notes is kept with your setup: each
starts at the value given every time SUPER SOUND LAB starts. What a MIDI
file sets is taken back when the file ends.

The `MIDI CC` page of SUPER SOUND LAB lists every controller in this
document by number.

The controllers in section 9 write to the sound chip. Every controller not
named here or there is ignored (section 10).

## 6. Registered and non-registered parameters

Choose a parameter with controllers 101 and 100 (registered, RPN) or 99 and
98 (non-registered, NRPN), then send its value with controller 6 and, for
fine values, controller 38. Controller 6 sets the fine half to 0, so send
controller 6 first and controller 38 after it. The high number (controller
101 or 99) must be 0.

| Parameter | What it sets | Value |
| --- | --- | --- |
| RPN 0 | Pitch bend range of the channel | Controller 6: semitones. Controller 38: cents. Starts at 2 semitones |
| RPN 1 | Fine tuning of the channel | 14 bits, middle 8192 (controller 6 at 64): up to a semitone down or up |
| RPN 2 | Coarse tuning of the channel | Controller 6: 64 is no change, each step a semitone |
| NRPN 0 | Drum-kit mode of the channel (section 8) | Controller 6 at 64 or above: on. Below: off |
| NRPN 1 | Pitch envelope, attack time | 14 bits. 0: none. Otherwise from a twentieth of a second to 12 seconds |
| NRPN 2 | Pitch envelope, decay time | 14 bits: from a twentieth of a second to 12 seconds |
| NRPN 3 | Pitch envelope, amount | 14 bits, middle 8192 (controller 6 at 64) is none; each step of controller 6 is half a semitone, down to 32 semitones below and up to nearly 32 above |
| NRPN 4 | Voices that shared notes must not use, for all of SUPER SOUND LAB | Eight switches, one a voice: controller 38 carries voices 1 to 7 (values 1, 2, 4 ... 64 added together), the lowest step of controller 6 carries voice 8 |

**The pitch envelope.** With an attack time, a note starts at its own pitch,
moves to the amount over the attack time and comes back over the decay time.
With no attack time it starts at the amount and comes back over the decay
time.

## 7. System exclusive

Only universal messages are understood. The device number (dd) is not
looked at. A message may be up to 560 bytes long between `F0` and `F7`;
longer ones are ignored. Where a message is given with `7F`, `7E` is
accepted as well, and the other way round.

| Message | Bytes | What it does |
| --- | --- | --- |
| General MIDI system on | `F0 7E dd 09 01 F7` (also `09 03`) | Every note stops. Every channel goes back to its starting values (section 5) with the General MIDI piano as its sound; channel 10 is the drum kit. Tunings made over MIDI are undone and the master volume is full. Each channel's echo switch and mode stay as they are. |
| Master volume | `F0 7F dd 04 01 ll mm F7` | The level of all of SUPER SOUND LAB, from mm (0 to 127), on the same curve as volume |
| Master fine tuning | `F0 7F dd 04 03 ll mm F7` | 14 bits, middle `00 40`: up to a semitone down or up |
| Master coarse tuning | `F0 7F dd 04 04 ll mm F7` | mm: `40` is no change, each step a semitone |
| Single note tuning change (MIDI Tuning Standard) | `F0 7F dd 08 02 tt ll [kk xx yy zz] ... F7` | Retunes each key kk named: to semitone xx plus the fraction yy zz. `7F 7F 7F` leaves a key as it is. The tuning program number tt is not looked at. |
| Scale/octave tuning, one byte a note | `F0 7E dd 08 08 ff gg hh [ss] x 12 F7` | One offset for each note of the octave, C first, in cents: `40` is none |
| Scale/octave tuning, two bytes a note | `F0 7E dd 08 09 ff gg hh [ss tt] x 12 F7` | The same with 14 bits a note, middle `40 00`: up to a semitone down or up |

A tuning applies to all of SUPER SOUND LAB, whatever channels the message names,
and is heard at once on notes already sounding. Drum-kit channels are left
alone. X on the `OPTIONS` page undoes every tuning that came in over
MIDI.

Every other system exclusive message is ignored.

## 8. The drum kit

Channel 10 starts as the drum kit. NRPN 0 makes any channel a drum kit, or
an ordinary channel again.

On a drum-kit channel the key chooses the drum, and each drum plays at its
own pitch.

- **Keys 0 to 95** can each have a drum of their own. The sounds are in the
  card's `/gm` folder, in files numbered 128 plus the key (key 36 is
  `164.SMS`). A drum is fetched when its key is first played and stays in
  memory while it is played at least every two minutes, or while a MIDI file
  that uses it is playing.
- **Until a drum has arrived**, or if the card has none for the key, the
  usual kit keys play one of the three factory drums (kick, snare, hi-hat)
  in its place, if those are loaded. Otherwise the key plays the channel's
  own sound.
- A closed hi-hat (key 42) or pedal hi-hat (key 44) stops an open hi-hat
  (key 46) that is still ringing on the same channel.
- Every drum plays to its end; note off does not cut it. Toms, cymbals,
  the open hi-hat and other ringing percussion die away over as much as
  3 seconds, each on its own voice. (Release 29 or later with that
  release's drum files in `/gm`. Before that, note off faded most drums out.)
- Tuning messages and the `TUNING` setting do not move the drums.

The names SUPER SOUND LAB shows for the General MIDI drum keys:

| Key | Name | Key | Name | Key | Name | Key | Name |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 35 | `KICK2` | 47 | `MIDTOM1` | 59 | `RIDE2` | 71 | `SHWHISTL` |
| 36 | `KICK1` | 48 | `HITOM2` | 60 | `HIBONGO` | 72 | `LGWHISTL` |
| 37 | `STICK` | 49 | `CRASH1` | 61 | `LOBONGO` | 73 | `SHGUIRO` |
| 38 | `SNARE1` | 50 | `HITOM1` | 62 | `MUCONGA` | 74 | `LGGUIRO` |
| 39 | `CLAP` | 51 | `RIDE1` | 63 | `HICONGA` | 75 | `CLAVES` |
| 40 | `SNARE2` | 52 | `CHINA` | 64 | `LOCONGA` | 76 | `HIWBLOCK` |
| 41 | `LOWTOM2` | 53 | `RIDEBELL` | 65 | `HITIMBAL` | 77 | `LOWBLOCK` |
| 42 | `CL.HAT` | 54 | `TAMBRINE` | 66 | `LOTIMBAL` | 78 | `MUCUICA` |
| 43 | `LOWTOM1` | 55 | `SPLASH` | 67 | `HIAGOGO` | 79 | `OPCUICA` |
| 44 | `PD.HAT` | 56 | `COWBELL` | 68 | `LOAGOGO` | 80 | `MUTRIANG` |
| 45 | `MIDTOM2` | 57 | `CRASH2` | 69 | `CABASA` | 81 | `OPTRIANG` |
| 46 | `OP.HAT` | 58 | `VIBSLAP` | 70 | `MARACAS` | | |

On the `MY SOUNDS` page a drum that is in memory shows as `DRUM` with its
key number.

## 9. Controllers that write to the sound chip

**These are for people who know the Super Nintendo's sound chip and want to
set its registers by hand. Ordinary playing never needs them. A wrong value
can silence or distort SUPER SOUND LAB until it is started again.**

Each register has two controllers. The first writes twice its value (an even
number), the second twice its value plus one (an odd number), so that all
256 values of a register can be reached. To write the value V, send V
divided by 2 on the first controller if V is even, or on the second if V is
odd.

SUPER SOUND LAB writes the same registers itself whenever it plays a note or
changes a level, so what you write stays only until then.

**One voice.** The MIDI channel chooses the voice: channels 1 to 8 are
voices 1 to 8. On channels 9 to 16 these controllers do nothing.

| Register of the voice | Even values | Odd values |
| --- | --- | --- |
| Volume, left | 16 | 48 |
| Volume, right | 17 | 49 |
| Pitch, low byte | 18 | 50 |
| Pitch, high byte | 19 | 51 |
| Sample number | 20 | 52 |
| Envelope (ADSR), first byte | 21 | 53 |
| Envelope (ADSR), second byte | 22 | 54 |
| Gain | 23 | 55 |

**The whole chip.** Any channel.

| Register | Even values | Odd values | Remarks |
| --- | --- | --- | --- |
| Main volume, left | 24 | 56 | |
| Main volume, right | 25 | 57 | |
| Echo volume, left | 26 | 58 | |
| Echo volume, right | 27 | 59 | |
| Key on | 28 | 60 | One switch a voice |
| Key off | 29 | 61 | One switch a voice |
| Flags | 30 | 62 | Only the noise pitch (the register's lowest five bits) is written. The rest of the register stays as it is. |
| Pitch modulation | 14 | 46 | One switch a voice |
| Noise on | 15 | 47 | One switch a voice |
| Echo on | 31 | 63 | One switch a voice |
| Echo feedback | 9 | 41 | |
| Echo filter, taps 1 to 8 | 104 to 111 | 112 to 119 | |
| Sample directory | 80 | 88 | These two controllers do nothing. |
| Echo buffer address | 3 | 35 | These two controllers do nothing. |

## 10. What is ignored

- Polyphonic pressure and channel pressure.
- Controllers 8, 32, 33, 34, 36, 39, 40, 42, 43, 67, 91, 93, 96, 97 and
  122. Controllers 3, 35, 80 and 88 do nothing (section 9).
- Program changes to a number in SUPER SOUND LAB's own list that no sound has.
- System exclusive messages other than those in section 7, and any longer
  than 560 bytes.
- MIDI time code, song position, song select and tune request.
- MIDI clock, start, continue and stop, active sensing and system reset.
  SUPER SOUND LAB does not follow a clock.
- Everything on a channel whose mode is off.

## 11. What is sent

SUPER SOUND LAB sends only what the `PAD KEYS` page plays: a note on at velocity
100 when a button goes down and a note off (`8n`, velocity 0) when it comes
up, on the page's channel. Nothing else is sent, and nothing that arrives at
MIDI IN is passed on.

The other programs' MIDI is described in the Owner's Manual: SUPER DRUM &
BASS III plays loop slices from notes 36 to 67 and sends MIDI clock with
start and stop; MIDI TOOLBOX shows what arrives and sends test notes.
