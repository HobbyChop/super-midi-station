# Super MIDI Station

A MIDI cartridge for the Super Nintendo. This page is the short manual. The complete reference is the [owner's manual](docs/OWNERS-MANUAL.md).

## Overview

Super MIDI Station is a cartridge that turns a Super Nintendo into a MIDI instrument. The sound comes from the console's own sound chip, through the console's audio output. The cartridge is made for the North American Super Nintendo, the PAL Super Nintendo and the Super Famicom.

The cartridge has a microSD card slot, a MIDI IN jack, a MIDI OUT jack and two LEDs. It has no battery: programs, sounds, songs and everything you save are files on the SD card. It does not run games. The included 16 GB microSD card holds three programs and a settings page:

| Program | Description |
| --- | --- |
| SUPER SOUND LAB | Synthesizer played from MIDI IN: 16 MIDI channels, 8 voices. Also plays MIDI files and SPC game-music files, and loads user samples. |
| SUPER DRUM & BASS III | Loop instrument with four tracks: two loop players, a step-sequenced synth and an atmosphere track. |
| MIDI TOOLBOX | MIDI monitor, cable test, controller-to-MIDI keyboard and a burn-in test. |
| SETTINGS | The cartridge's own settings. |

## What you need

- A console, connected to a TV or monitor and to an audio system.
- A controller in port 1.
- For MIDI, one cable for each jack in use. The jacks are 3.5 mm TRS, wired as MIDI Type A. Gear with 5-pin DIN jacks needs a 3.5 mm TRS Type A to 5-pin DIN cable or adapter; a Type B adapter does not work.

## Quick start

1. With the console off, insert the microSD card into the slot on the cartridge's top edge, contacts first, until it catches. Insert the cartridge into the console like a game.
2. Connect the MIDI OUT of a keyboard or sequencer to the cartridge's MIDI IN. The jacks are on the top edge, above the markings OUT and IN.
3. Turn the console on. The status LED on the back of the cartridge goes white, then blue, then cycles slowly through colors, and the TV shows the menu. If the TV stays black and the status LED blinks red, press RESET on the console.
4. Move the cursor to SUPER SOUND LAB with D-pad up/down and press A.
5. Play on MIDI channel 1. By default it is an electric piano; channel 10 is the drum kit.
6. Without a MIDI keyboard, open `PAD KEYS` from SUPER SOUND LAB's main menu and play notes with the controller.
7. Press START to return to the menu (on `PAD KEYS`, hold START). Turn the console off before removing the SD card.

## Status LED and troubleshooting

### Black screen at power-on

If the TV stays black after the console is turned on and the status LED blinks red in groups of six, press RESET on the console. The menu then starts normally. Nothing on the SD card is affected.

This happens when the console starts before the cartridge is ready. It has been seen at the first power-on after the cartridge was inserted, and when the console is turned off and on several times in a row. Leave the console off for a few seconds before turning it back on.

### Status LED

Both LEDs are on the back of the cartridge, facing away from the player. The status LED is the multicolor one.

| Status LED | Meaning |
| --- | --- |
| White, steady | The cartridge is starting. |
| Blue, steady | The cartridge is checking itself. |
| Slow color cycle, never dark | All checks passed and the menu is running. |
| Purple, steady | A program started from the menu is running. |
| Colors following the music, over the purple | SUPER SOUND LAB is sounding. Each voice shows its note's color, brighter at higher level. |
| Color flashes over the purple or the color cycle | MIDI is arriving at MIDI IN. Each note flashes in its own color, brighter at higher velocity. MIDI clock gives a short pale blink on every beat. |
| Green, steady | All checks passed, but the menu is not running at this moment. Normal briefly while a program loads and during an update. If it stays green and the picture is frozen, press RESET on the console. |
| Red, blinking in groups | A check failed. Count the blinks in one group and see the table below. |
| Cyan, steady | The cartridge has power but did not find a running console. Turn the console off and on. |

The second LED is steady while the console is reading the cartridge. It blinks about once a second when the cartridge has power and the console is not reading it. Fast blinking is normal during a firmware update and for a few seconds after; if it continues at any other time, turn the console off and on.

### Red blink codes

| Blinks | Failed check | Action |
| --- | --- | --- |
| 1 | The cartridge's two processors are not communicating. | Turn the console off and on. If the code stays, the cartridge has a fault. |
| 2 | The part of the cartridge that answers the console is not running. | Same as 1. |
| 3 | The SD card is not inserted, not seated, not readable, or not formatted in a way the cartridge reads. | Turn off, remove the SD card and reinsert it. If that does not help, check the card in a computer and format it FAT32. |
| 6 | The console is not running the cartridge's menu. | Press RESET on the console (see Black screen at power-on). If the code returns after a RESET, turn off, remove the cartridge, reinsert it firmly, and turn on. |
| 7 | The menu runs, but its answers do not get back to the cartridge. | Same as 6. |

Four and five blinks are not used.

### Common problems

| Symptom | Action |
| --- | --- |
| Black screen at power-on, status LED blinking red six times | Press RESET on the console. |
| `NO SD CARD`, `SD` indicator red | As for three red blinks. |
| A program is on the SD card but not in the menu | It must be in the folder `roms`, with a name ending in `.sfc`, and 32 KB or less. |
| Nothing arrives at MIDI IN | Watch `MIDI IN` on the menu while playing. If no indicator comes on, check the cable, its direction (the keyboard's OUT to the cartridge's IN) and the adapter. |
| SUPER SOUND LAB: only the built-in sounds are available | The SD card was not read (check the `SD` indicator in the menu), or the sounds are still loading (`LOADING SOUNDS`). |
| SUPER SOUND LAB: `NO ROOM` messages, or a `*` after a channel's sound | Sample memory is full. Unload an unused sample on `MY SOUNDS` (X). |
| The screen goes black while a program is running | The console has shut the cartridge out. Press RESET on the console. If it happens again, send a fault report (below). |
| SUPER SOUND LAB: a note does not stop, or one channel plays nothing | A note that does not stop: `VOICES` page, X. A channel that plays nothing: its mode is `OFF`; `CHANNELS` page, X. |

### Sending a fault report

1. In the menu, select `SETTINGS` and set `DEBUG FILE` to `ON`.
2. Use the cartridge until the fault has occurred again. If a program stops responding, leave the console on for ten seconds before turning it off, so the cartridge can record it.
3. Turn the console off, put the SD card in a computer, and send the file `DEBUG.TXT` from its root folder with the report, along with the `CONSOLE` line from the `SETTINGS` page.

If the cartridge does not reach the menu, create a plain text file named `cart.cfg` in the SD card's root folder on a computer, with the one line `DEBUG FILE = ON`. The cartridge then keeps the log from its next start. Setting the line to `OFF`, or deleting the file, turns the log off.

The log has no dates, because the cartridge has no clock. Each line carries the seconds since power-on, and the starts are numbered.

From firmware release 37, the log also records which program was running, and adds a line when a running program stops responding or the cartridge itself stalls for ten seconds or more.

## The menu

The menu appears when the console is turned on. It lists the programs in `/roms` on the SD card, 16 at most, each by its file name; MIDI TOOLBOX appears there as `MIDI-TOOLBOX`. The top of the screen shows the firmware versions (for example `Z26 A9`) and the indicators `LINK` and `SD`: green with `OK`, or red with `--`. The `MIDI IN` area shows sixteen channel indicators and the last message received.

| Button | Function |
| --- | --- |
| D-pad up/down | Move the cursor. |
| A, B or START | Start the program under the cursor. |
| SELECT | No function in the menu. |

To return to the menu from MIDI TOOLBOX or SETTINGS, press START. From SUPER SOUND LAB, go to its main menu (SELECT) and press START twice. From SUPER DRUM & BASS III, open the `SET` tab, go to `CART MENU`, and hold A for one second. Turning the console off and on always brings up the menu. The console's RESET button restarts the running program; it does not return to the menu.

## SUPER SOUND LAB

SUPER SOUND LAB is a synthesizer played from MIDI IN. It is multitimbral: it receives on all 16 MIDI channels at once, and each channel has its own sound, volume, pan, echo switch and mode. Polyphony is 8 voices across all channels. When all are in use, a new note takes the voice of a drum that is ringing out, if there is one, and otherwise the voice holding the oldest note.

Its sounds come from four sources: eight built-in sounds (`SQUARE`, `SAW`, `TRIANGLE`, `SINE`, `PWM`, `SWEEP`, `SYNPAD`, `RESO`), factory sounds written to `/samples` at first start, user samples, and a General MIDI (GM) set in `/gm` that is loaded when a channel or a MIDI file calls for it. By default each channel has a different sound, with the drum kit on channel 10; this setup is also the preset `FACTORY`. On the drum kit's channel every drum plays to its end regardless of the note's length; toms, cymbals and the open hi-hat ring for up to 3 seconds, each on its own voice, and a closed hi-hat stops an open one. All loaded samples share 49.8K of sample memory. When memory is full the screen reports `NO ROOM`: unload a sample on the `MY SOUNDS` page (X).

### Pages

SUPER SOUND LAB starts at its `MAIN MENU`, which lists eleven pages. Move the cursor with the D-pad and press A to open a page; SELECT returns to the main menu from any page. A help line at the bottom of each page names that page's button functions. (Before release 30 the pages were a ring that SELECT stepped through.)

| Page | Function |
| --- | --- |
| `CHANNELS` | One line per MIDI channel: sound, volume, echo switch and mode. |
| `PRESETS` | One hundred slots for complete setups (twenty before release 30). |
| `MY SOUNDS` | The samples in `/samples`: audition, load, unload, edit and delete. |
| `GAME SOUNDS` | Takes samples from an SPC file or a SoundFont, one at a time or a whole SPC file's set as a preset. |
| `SONGS` | The player for MIDI files and SPC files. |
| `PAD KEYS` | The controller as an eight-note keyboard. |
| `VOICES` | Shows what each of the eight voices is playing. X stops every sounding note. |
| `VISUALS` | Graphics that move with the music. |
| `MIDI CC` | A reference list of every MIDI CC the program responds to, by number. |
| `FX` | The echo, and which channels send to it. |
| `OPTIONS` | `MASTER LEVEL`, `TUNING`, `MIDI THRU`, `LEVELS AHEAD` and `VELOCITY CURVE`. |

**`VELOCITY CURVE`.** On the `OPTIONS` page, `VELOCITY CURVE` sets the velocity response for a keyboard or controller connected to MIDI IN. `NORMAL` is the default. `SOFT 1` and `SOFT 2` make light playing louder, `HARD` requires harder playing for the same level, and `FIXED 100` plays every note at velocity 100. The setting is saved with the program's setup and applies to every preset. MIDI files on the SD card play at their written velocities, and MIDI THRU passes velocity unchanged. Requires firmware release 36. (Release 35 had this setting on the cartridge's `SETTINGS` page.)

### Controls

The buttons have the same functions on every page except `PAD KEYS`, where every button is a note.

| Button | Function |
| --- | --- |
| SELECT | Return to the main menu. On the main menu, return to the last page. |
| START | On the main menu: leave for the cartridge's menu. It asks first (`EXIT? START:YES  B:NO`); START again confirms, and the setup is saved. On every other page START does nothing. |
| D-pad up/down | Move the cursor. |
| D-pad left/right | Change the item under the cursor, or move through a list one screen at a time. |
| A | Act on the item under the cursor: audition, play, open or use it. |
| B | Back: out of a folder, file or list, and from a page's top level to the main menu. B never changes anything. |
| X | The page's second action, named on the help line. |
| Y | A switch (for example the echo), or delete. Delete asks for confirmation. |
| L, R | The page's other setting, named on the help line. |

### Page notes

**`CHANNELS`.** D-pad up/down selects a channel, and A opens the list of every sound. L and R set the channel volume, and Y switches the channel's echo. X steps through three modes: polyphonic on the shared voices (the default), monophonic on a voice reserved for the channel, and off.

**`MY SOUNDS`.** The page lists every sample in `/samples`, up to 1,024; 40 can be loaded at once. D-pad right auditions a sample, X loads or unloads it, Y deletes it from the SD card, and L and R move through the list a page at a time. A opens a loaded sample's settings: `PROGRAM` (its MIDI program number in bank 1, saved with a preset), `LEVEL`, `TUNE`, `ATTACK`, `DECAY`, `HOLDS AT`, `FADES IN` and `RELEASE`. To add your own samples:

- Copy WAV files (plain PCM, 8, 16 or 24 bits, mono or stereo) into `/samples`. The program converts them the next time it starts.
- Put the root note at the end of the file name (`PIANO_C4.WAV`). Without it, the note stored in the WAV file is used, or middle C (C4).
- A loop point stored in the WAV file is used; without one, the sample plays as a one-shot. The maximum length is 16,000 samples.

**`GAME SOUNDS`.** The page lists the SPC files in `/spc` and the SoundFonts in `/sf2`. A opens a file; in it, A auditions a sample and X saves it to `/samples`, to be loaded on `MY SOUNDS`. In an SPC file, Y then A sets up the whole file at once (release 30 or later): its samples are saved and loaded, one is put on each MIDI channel, and the result is kept as a preset named after the game's folder and the file. The sounds that were loaded before are unloaded; the preset `FACTORY` brings the factory setup back. If more of the file's samples would fit without the memory kept for the drum kit, Y offers a choice (`A:34+DRUMS  X:39 NO DRUMS`); after X, channel 10 is silent, and Y then A sets the file up again with room for the drums.

**`SONGS`.** The page lists the MIDI files in `/midi`, then the SPC files in `/spc`. A plays the file under the cursor, X stops, and L and R select the previous or next song. A MIDI file plays on the program's own sounds. An SPC file takes over the sound chip completely: nothing else sounds until X ends it.

An SPC file loops indefinitely and cannot be paused. Y sets `AUTO`, which moves to the next song after 1, 2, 3 or 5 minutes. A few SPC files cannot be ended by the cartridge; the screen then says to reset the console.

**`FX` and `OPTIONS`.** (One page, `ECHO+OPTIONS`, before release 30.) The console's sound chip has a single echo (delay) shared by all eight voices; each channel has a switch that sends its notes to it. `FX` sets the echo's delay time (`ECHO DELAY`), level (`ECHO AMOUNT`) and feedback (`ECHO REPEATS`). `OPTIONS` sets the program's output level (`MASTER LEVEL`, `60%` by default; at `100%` a dense arrangement can distort) and the master tuning (`TUNING`). With `MIDI THRU` on, what arrives at MIDI IN is also sent from MIDI OUT while the program is running; do not connect MIDI OUT back to MIDI IN with it on. The owner's manual describes the remaining settings.

**`PAD KEYS`.** The controller plays one octave of a scale at a fixed velocity of 100, and the notes are also sent from MIDI OUT. X, D-pad down, D-pad up, Y, A, D-pad right, D-pad left and B play the 1st through 8th notes of the scale. Holding L raises every note a half step; holding R lowers every note a half step. With L and R both held, the D-pad sets the key and the octave, X and Y the scale, and A and B the MIDI channel.

**`PRESETS`.** A preset is a complete named setup: each channel's sound, volume, pan, echo switch and mode, the echo settings, and which samples are loaded. A loads a preset, X saves the current setup to the slot, and Y deletes the preset. The cartridge supplies five: `FACTORY`, `GENERAL MIDI` (the GM piano on every channel), `CHIP TUNES`, `DARK SIGNAL` and `ORCHESTRA`.

**`VISUALS`.** L and R change the view.

## SUPER DRUM & BASS III

SUPER DRUM & BASS III is a loop-based instrument with four tracks that share one clock.

| Track | Description |
| --- | --- |
| `A`, `B` | Two loop players. Each plays a two-measure loop from the SD card and can chop, stutter and shape it. |
| `SYN` | A synthesizer that plays a note pattern drawn on a step grid. |
| `ATM` | An atmosphere: a slow drone or chord that follows a progression. |

Changing the tempo also changes the pitch: a loop plays faster or slower, and `SYN` and `ATM` shift with it so that all tracks stay in tune.

### Controls on every track

| Button | Function |
| --- | --- |
| R, L (press and release) | Select the next or previous track: `A`, `B`, `SYN`, `ATM`. |
| START | Stop all tracks, or start them all if nothing is playing. |
| Y + START | Start or stop only the selected track. |
| Y + D-pad up/down | Level of the selected track, 0 to 127. |
| SELECT + D-pad up/down | Tempo, 61 to 250 BPM. |
| SELECT (press and release) | Open or close the selected track's menu. |

### Playing a loop

When the program starts, track `A` is selected with its menu open on the `LOOPS` tab, which lists the folders in `/loops`. Press A on a folder, then A on a loop: the loop loads and starts. If the track is already playing, the new loop takes over at the next loop start.

While a loop plays, holding the D-pad chops it (its slices play in a different order), holding A pumps the level in time, holding B stutters the start of the slice, and holding X sends the loop into the echo. Combinations with Y and SELECT add half time, double time, reverse and mute. The help lines on the screen show them, and the owner's manual lists them all.

### Recording a pattern

A pattern is a recording of the chops, stutter and envelope over one pass of the loop (two measures).

1. With the loop playing, press SELECT + A. The track shows `WAIT` until the next loop start, then `REC` for one pass.
2. During `REC`, play the D-pad, A and B.
3. The loop continues with the recorded pattern, and the panel shows `UNSAVED`. SELECT + B clears it.
4. To save the pattern, press SELECT to open the menu, move to the `PATTERNS` tab with D-pad left/right, and press A on an empty slot.

### The SYN and ATM tracks

`SYN` plays a pattern drawn on a grid: one measure of sixteen steps across, the eight notes of the scale up the side. The D-pad moves the cursor, A places or removes a note, and B erases the note under the cursor. SELECT + Y generates a random pattern. The track's menu (SELECT) holds 32 patterns, 8 songs, fourteen sounds, and the key, scale and pattern length.

`ATM` follows a progression of sixteen steps, each a beat, a half measure or a measure long. On its grid, A places the cursor's note on a step and B makes a step silent. Y + START starts or stops the track; START starts it with the other tracks only after it has been started this way. The track's menu sets the type: `DRONE`, `PAD`, `CHOIR`, `WIND` or `SHIMMER`.

### Tempo and MIDI clock sync

The clock source is the `CLOCK` line on the `SET` tab of a loop track's menu. To change it, stop all tracks, hold A and press D-pad left or right.

- `CLK.OUT` (the default): the program runs at its own tempo and sends MIDI clock, Start and Stop from MIDI OUT.
- `CLK.IN`: the program follows the MIDI clock arriving at MIDI IN. Start and Stop from the sender start and stop all tracks; Continue is treated as Start.
- `OFF`: the program runs at its own tempo and sends nothing.

With `NOTES OUT` set to `ON` on the same tab, the `SYN` track's notes are sent from MIDI OUT on channel 3. The tracks can also be played from MIDI IN: channel 1 is loop `A`, 2 is loop `B`, 3 is `SYN`, 4 is `ATM`, and 5 is both loops. The note and CC maps are in the [owner's manual](docs/OWNERS-MANUAL.md), section 7, "MIDI".

### Adding your own loops

1. On a computer, copy WAV files into a folder inside `/loops`: an existing folder, or a new one with a name of up to eight letters and digits.
2. In the program, open that folder on the `LOOPS` tab, stop all tracks with START, put the cursor on the WAV file and press A.
3. Conversion takes about ten seconds. The cartridge writes a `.LP` file beside the WAV file, and the loop loads.

The file must be exactly two measures long and 8 seconds at most, mono or stereo, 8, 16 or 24 bits. The first eight characters of its name become the loop's name. A loop's pitch follows the tempo: a file that lasts 2.76 seconds plays at its own speed at 174 BPM.

## MIDI TOOLBOX

Three pages for checking a MIDI setup, and a fourth that tests the cartridge. SELECT goes to the next page and START returns to the menu.

- `MIDI MONITOR` shows what arrives at MIDI IN: the last twelve messages as bytes and in words, and the tempo of an incoming MIDI clock.
- `CABLE TEST` sends the scale of C from MIDI OUT. With one cable from the cartridge's MIDI OUT to its MIDI IN, `OK  IN HEARS OUT` confirms both jacks and the cable.
- `PAD TO MIDI` plays an instrument connected to MIDI OUT from the controller, with the button layout of `PAD KEYS`.
- `BURN-IN TEST` keeps every part of the cartridge busy for as long as it is left running and counts faults. A starts and ends a run.

## SETTINGS

`SETTINGS` in the menu's list is the cartridge's own settings page. It has one setting, `DEBUG FILE`, which is `OFF` by default; A changes it. The page requires firmware release 26 or later. Set to `ON`, the cartridge keeps a log in the file `DEBUG.TXT` on the SD card: a few lines at every start, and a line whenever a fault occurs. See "Sending a fault report".

Under `CONSOLE`, the page shows what the console reports about itself: the version of its CPU (`CPU V1` or `CPU V2`), the versions of its two picture chips (`PPU V1/V3`, for example), and whether it is an NTSC (`NTSC 60HZ`) or PAL (`PAL 50HZ`) console. Include this line with a fault report.

## MIDI reference

The jacks are 3.5 mm TRS, wired as MIDI Type A: tip to pin 5, ring to pin 4 and sleeve to pin 2 of a 5-pin DIN plug. Connect the MIDI OUT of a keyboard, sequencer or computer interface to the cartridge's MIDI IN, and the cartridge's MIDI OUT to the MIDI IN of an instrument.

SUPER SOUND LAB receives the following on all sixteen channels. For on/off controllers, a value of 64 or above is on.

| Message | Function |
| --- | --- |
| Note on, note off | Notes 0 to 127, velocity 1 to 127. Velocity from MIDI IN follows the `VELOCITY CURVE` setting on the `OPTIONS` page. Release velocity is ignored. |
| Pitch bend | 2 semitones up or down by default; the range is set with RPN 0. |
| Program change, CC 0 (bank select) | Selects the channel's sound. Bank 0: GM programs 1 to 128. Bank 1: the program's own list, where 1 to 8 are the built-in sounds and a loaded sample has the number shown on `MY SOUNDS`. |
| CC 1 (mod wheel) | Vibrato depth. |
| CC 7 (volume), CC 11 (expression), CC 10 (pan) | Channel level, and pan (64 is center). |
| CC 64 (sustain pedal), CC 66 (sostenuto) | Hold notes. |
| CC 2, CC 4, CC 79 | Tremolo depth, auto-pan depth, and the LFO rate for both. |
| CC 78, CC 77 | Vibrato delay and vibrato fade-in. |
| CC 73, CC 75 | Swell time (a slow attack) and fall time (a linear decay to silence while the key is held). |
| CC 69 | Pitch modulation of the note by the next lower voice. |
| CC 70 | Sample start offset, for samples loaded from the card. |
| CC 92, CC 94, CC 95 | Echo level, feedback and tone, until the MIDI file ends or the echo is set on `FX`. CC 91 and CC 93 are ignored. |
| CC 102 | The channel's echo switch. |
| CC 120, CC 123, CC 121 | All sound off, all notes off, reset all controllers. |
| Aftertouch; MIDI clock, Start, Continue, Stop | Not recognized. SUPER SOUND LAB does not sync to MIDI clock. |

SUPER SOUND LAB sends only the notes of its `PAD KEYS` page and, with `MIDI THRU` on, what arrives at MIDI IN. CCs 9, 14 to 31, 41, 46 to 63 and 104 to 119 write directly to the sound chip's registers; do not send them unless you intend to. The `MIDI CC` page lists every CC by number on screen. The full chart, with ranges, mode messages, RPN, NRPN and system exclusive, is in [docs/MIDI-IMPLEMENTATION.md](docs/MIDI-IMPLEMENTATION.md).

## The SD card

The included microSD card is ready to use. To prepare another card, format it as FAT32 with a single partition and copy the folders to it; the cartridge also reads FAT16 and exFAT. Turn the console off before inserting or removing the SD card: a card removed and reinserted while the console is on is not read again until the console is turned off and on. Use only the letters A to Z, digits, spaces and hyphens in file names.

| Folder | Contents |
| --- | --- |
| `/roms` | The programs the menu lists (`.sfc`), 32 KB maximum each. |
| `/midi` | Standard MIDI files (`.mid`) for the `SONGS` page. |
| `/spc`, `/sf2` | SPC files (`.spc`) and SoundFonts (`.sf2`). None are included. |
| `/samples` | User samples: copy `.wav` files here. The factory sounds are written here at first start. |
| `/gm` | The GM sound set and its license. Leave it as it is. |
| `/loops` | Folders of loops for SUPER DRUM & BASS III, and `.wav` files to convert. 793 loops in five folders are included. |
| `/presets` | SUPER SOUND LAB's presets, written by the cartridge. |
| root folder | Firmware update files (`.upd`), and most of the files the cartridge writes (see Saving). |

To back up your work, copy the files the cartridge writes to a computer.

## Saving

Everything is saved to the SD card, so nothing is saved while no card is inserted.

| Program | Data | File | Written |
| --- | --- | --- | --- |
| SUPER SOUND LAB | The current setup, including the echo settings, `MASTER LEVEL`, `TUNING` and `MIDI THRU` | `/synth.cfg` | Two seconds after the last change, and on exit with START |
| | Presets | `/presets` | When a preset is saved |
| SUPER DRUM & BASS III | Loop patterns and loop songs | `/breaks.sav` | Immediately |
| | `SYN` patterns and songs; the `ATM` track | `/breaks.syn` | Only while the clock is stopped, and on exit by `CART MENU` |

- SUPER SOUND LAB: to be sure a change is on the SD card, return to the menu with START before turning the console off.
- SUPER DRUM & BASS III: before turning the console off, stop the clock with START or exit by `CART MENU`. `SYN` and `ATM` edits made while the clock was running are lost if the power goes first.
- SUPER DRUM & BASS III does not save the tempo (except with each loop pattern), the levels of `A`, `B` and `SYN`, the echo settings, or the `SYN` key and scale.

## Firmware updates

New firmware is a single file whose name ends in `.UPD`. The file for release 26 is `SMS-Z26A9.UPD`. It is in the release archive on this repository's Releases page.

1. Copy the file to the root folder of the SD card, not into a subfolder.
2. Insert the SD card and turn the console on. Leave the menu on the screen.
3. The cartridge finds the file and installs it. The screen shows `UPDATING - KEEP THE POWER ON`, and the cartridge restarts itself once or twice.
4. When the program list is back, the update is complete.

**Do not turn the console off, press RESET or remove the cartridge while `UPDATING` is on the screen.**

The menu shows the installed versions, for example `Z26 A9`: `Z` is the main firmware, and `A` is the firmware that connects the cartridge to the console. A version is only ever replaced by a higher one; there is no way back to an earlier version from the SD card. SUPER SOUND LAB shows the release it belongs to under its title (for example `V26`), which should be the number the menu shows after `Z`. If it is lower, copy the newer `SUPER SOUND LAB.SFC` to the SD card.

## Specifications and limits

| Item | Value |
| --- | --- |
| MIDI jacks | MIDI IN and MIDI OUT, 3.5 mm TRS, Type A |
| SD card | microSD, FAT32 (FAT16 and exFAT are also read) |
| Polyphony | 8 voices |
| MIDI channels | 16 |
| Sample memory | 49.8K for everything loaded; 40 samples loaded at once; 16,000 samples per sound |
| Presets | 20 |
| MIDI files | Format 0 or 1; 100 KB maximum; the first 24 tracks are played |
| Loops | Two measures each; 8 folders, 255 loops per folder, 900 in all |
| Loop patterns and songs | 255 patterns and 64 songs for the loop tracks; 32 patterns and 8 songs for `SYN` |
| Tempo | 61 to 250 BPM |

## Further reading

- [Owner's manual](docs/OWNERS-MANUAL.md): the complete reference.
- [MIDI implementation](docs/MIDI-IMPLEMENTATION.md): every MIDI message SUPER SOUND LAB recognizes.

## Credits

Super MIDI Station builds on these open projects and community resources.

| Source | Used for | Link |
| --- | --- | --- |
| SuperCIC key, from the sd2snes project (ikari_01, borti4938) | The program in the cartridge's lockout key chip, under the GNU GPL. Its source is included in each release archive (`supercic-key.asm`) and is available on request. | https://github.com/mrehkopf/sd2snes |
| SNES-LoROM-Cartridge-wo-Save (pdaehne) | Cartridge edge connector and board outline footprints. | https://github.com/pdaehne/SNES-LoROM-Cartridge-wo-Save |
| SNES Development Wiki, SPC700 reference | The sound processor's instruction set. | https://wiki.superfamicom.org/spc700-reference |
| snes_spc, as carried in the Snes9x source | Sound chip interpolation and envelope tables, used in the development tools. | https://github.com/snes9xgit/snes9x |
| fullsnes (nocash) | SNES hardware: cartridge bus, registers, sound chip, lockout chip. | https://problemkaputt.de/fullsnes.htm |
| anomie's SNES documents | CPU and PPU register behavior and timing. | https://www.romhacking.net/community/548/ |
