# Super MIDI Station: Owner's Manual

Words printed `LIKE THIS` are what the TV shows, letter for letter.

## Contents

1. [What you have](#1-what-you-have)
2. [Getting started](#2-getting-started)
3. [The SD card](#3-the-sd-card)
4. [The menu](#4-the-menu)
5. [The lights](#5-the-lights)
6. [SUPER SOUND LAB](#6-super-sound-lab)
7. [SUPER DRUM & BASS III](#7-super-drum--bass-iii)
8. [MIDI TOOLBOX](#8-midi-toolbox)
9. [Saving: what is kept, where and when](#9-saving-what-is-kept-where-and-when)
10. [Updating the firmware](#10-updating-the-firmware)
11. [Connecting MIDI gear](#11-connecting-midi-gear)
12. [Limits worth knowing](#12-limits-worth-knowing)
13. [Troubleshooting](#13-troubleshooting)

Every MIDI message SUPER SOUND LAB understands is listed in a separate document,
"Super MIDI Station: MIDI Implementation" (`MIDI-IMPLEMENTATION.md`).

---

## 1. What you have

Super MIDI Station is a cartridge that turns a Super Nintendo into a MIDI
instrument. The sound is made by the console's own sound chip and comes out
of the console's audio output, the same way a game's sound does.

It is made for all three kinds of the console: the Super Nintendo sold in
North America, the PAL Super Nintendo, and the Super Famicom.

In the box:

- the **cartridge**;
- a **16 GB microSD card** with the programs and their files on it.

On the cartridge:

- a **microSD card slot**. Programs, sounds, songs and everything you save
  are files on the card.
- a **MIDI IN** jack and a **MIDI OUT** jack (3.5 mm TRS, Type A).
- **two lights** on the back: a colored one that shows the cartridge's
  state, and a plain one (section 5).
- **no battery**. The cartridge keeps nothing itself. What it remembers is on
  the card.

The card holds three programs: **SUPER SOUND LAB**, **SUPER DRUM & BASS III** and
**MIDI TOOLBOX**, and a page for the cartridge's own settings, **SETTINGS**.
The cartridge runs small programs made for it (32 KB at most). It does not
run games.

You need:

- a console, connected to a TV or monitor and to something you can hear it
  through;
- a controller in **port 1** (every program reads controller 1);
- for MIDI, a cable for each jack you use (section 11).

The buttons are named as on the controller: the Control Pad (**Up, Down,
Left, Right**), **A, B, X, Y**, the shoulder buttons **L** and **R**,
**START** and **SELECT**. "Hold" means keep the button down. "A + Left"
means hold A and press Left.

### The outside

Hold the cartridge the way it goes into the console: the open end down and
the face with the lettering toward you. That face is the front.

- **Front.** The name, SUPER MIDI STATION, and FOR SNES are pressed into the
  plastic. Near the top are three markings: **SD** a little left of the
  middle, and at the right **OUT** and **IN** with **MIDI** under the pair.
  Each stands just below the opening it names.
- **Top edge.** All three openings are here. Above **SD** is the card slot, a
  narrow slot in a shallow hollow. Above **OUT** and **IN** are two round
  sockets: MIDI OUT, and to the right of it MIDI IN, the one nearest the
  corner.
- **Back** (turn the cartridge round). Two small grilles of three slits
  each. The colored light is behind the one a little left of the middle,
  about a quarter of the way down. The plain light is behind the other,
  higher up and to the right. The back also has openings over three of the
  chips; there is nothing to connect or adjust there.

**The card** goes in from above, the end with the contacts first. Push it all
the way in; its end is then about level with the top edge. To take it out,
pull it straight out.

**In the console** the cartridge sits like a game, with the lettering toward
the front of the console. The card slot and the jacks stay within reach on
top. The lights are on the side that faces away from you.

## 2. Getting started

1. With the console switched off, put the card in the cartridge and the
   cartridge in the console.
2. Switch the console on. The colored light on the back goes white, then
   blue, then starts changing color in a slow rhythm. The TV shows the menu
   with the list of programs on the card.
3. Move the cursor with Up and Down. Press A to start a program.
4. To come back to the menu, press START (in SUPER SOUND LAB: on its main
   menu, START and START again; in SUPER DRUM & BASS III: open the `SET`
   tab, go to `CART MENU` and hold A for a second).
5. Switch the console off before you take the card out.

## 3. The SD card

### Preparing a card

The microSD card that comes with the cartridge is ready to use. If you
prepare another card, format it as **FAT32 with a single partition** and
copy the folders to it. (The cartridge also reads FAT16 and exFAT.)

- **Switch the console off before you put a card in or take it out.** A card
  put in while the menu is showing is found within half a minute. A card
  taken out and put back with the console on is not read again until the
  console has been switched off and on.
- The screen shows capital letters, digits and common punctuation only.
  **Use only plain letters (A to Z), digits, spaces and hyphens in file
  names.** A file whose name has an accented letter, or letters of another
  alphabet, is listed with `?` where those letters are and may not open.

### Folders

The folders are in the card's top folder. Folder and file names may be in
capitals or small letters.

| Folder | What goes in it | File types | Limits |
| --- | --- | --- | --- |
| `/roms` | The programs the menu lists | `.sfc` | 32 KB (32,768 bytes) at most, or that plus a 512-byte header. The first 16 are listed. Hidden files and names beginning with a dot are left out. The menu shows the first 24 characters of a name. |
| `/midi` | Songs for SUPER SOUND LAB's `SONGS` page | `.mid` | Standard MIDI files, format 0 or 1, 100 KB at most. The first 24 tracks are played. Files timed in SMPTE frames are not played. Names up to 60 characters. |
| `/spc` | Game music files for SUPER SOUND LAB. May hold folders, one level deep | `.spc` | Names up to 60 characters, folder names up to 12. |
| `/sf2` | Sound fonts, for taking single sounds from on SUPER SOUND LAB's `GAME SOUNDS` page | `.sf2` | Names up to 60 characters. |
| `/samples` | Your own sounds for SUPER SOUND LAB. You copy WAV files here; the cartridge adds a `.SMS` file for each sound | `.wav`, `.sms` | Names up to 23 characters. Up to 1,024 sounds are listed (96 before release 33); 40 can be loaded at once. See "Your own WAV files" in section 6. |
| `/gm` | The General MIDI sound set (`000.SMS` to `127.SMS`), the drum sounds, and the set's license, `LICENSE.TXT` | `.sms` | Comes on the card. Leave it as it is. |
| `/loops` | Folders of loops for SUPER DRUM & BASS III, and WAV files to make loops of (section 7, "Adding your own loops") | `.lp`, `.wav`, inside a folder | 8 folders, names up to 8 characters. 255 loops in a folder, 900 in all. Loop names up to 12 characters. |
| `/presets` | SUPER SOUND LAB's presets: the cartridge's own five, and yours. Written by the cartridge | `P01.SMP` to `P100.SMP` | 100 (20 before release 30) |
| `/views` | More views for SUPER SOUND LAB's `VISUALS` page | `.vw` | Made for one version of SUPER SOUND LAB. Up to 10; a file made for another version is left out. |
| `/sprites` | Savestates of games, for the characters on SUPER SOUND LAB's `VISUALS` page | `.zst`, `.zs1` to `.zs9`, `.z10` to `.z99` | Savestates made by the emulator ZSNES only. The first 24 are listed. Names up to 40 characters with the ending. See "Characters from a game" in section 6. |
| top folder | Firmware update files | `.upd` | See section 10. |

One list on SUPER SOUND LAB holds 100 entries. On the `SONGS` page the MIDI files
come first, then the game music files and folders. If `/midi` alone holds
100 files, the game music does not appear.

### Files the cartridge writes

| File | Written by | Holds |
| --- | --- | --- |
| `/synth.cfg` | SUPER SOUND LAB | Your setup (section 9) |
| `/presets/P01.SMP` ... `P100.SMP` | SUPER SOUND LAB | The presets: the cartridge's own five, and yours. `/presets/FACTORY.OK` marks that the cartridge's own have been written. |
| `/visuals.cfg` | SUPER SOUND LAB | What the `VISUALS` page shows: the view, which views have the figures, the savestate and the character |
| `/samples/NAME.SMS` | SUPER SOUND LAB | A sound in the form the sound chip plays: the factory sounds, sounds converted from your WAV files, sounds saved from a game music file or a sound font. `/samples/FACTORY.OK` marks that the factory sounds have been written. |
| `/breaks.sav` | SUPER DRUM & BASS III | Loop patterns and loop songs |
| `/breaks.syn` | SUPER DRUM & BASS III | The `SYN` track's patterns and songs, and the `ATM` track |
| `/clock.dat`, `/playing.dat` | SUPER SOUND LAB | Small working files. Leave them alone. |

To back up your work, copy these files to a computer.

## 4. The menu

The menu is what the cartridge shows when the console is switched on.

### The screen, from the top

- The title, and under it `SNES MIDI INTERFACE`. At the right end of that
  line are the firmware's version numbers, for example `Z14 A7`
  (section 10).
- `LINK`, `SD` and `ROMS`. `LINK` and `SD` each have a lamp: green with `OK`,
  or red with `--`. `SD` is the card. `ROMS` is the number of programs
  found.
- A status line: a figure ending in `RD/S` (how busy the cartridge is with
  the console), `UP` and the time since the cartridge started, and the size
  of the card (for example `14G`) or `NO SD`.
- The `ROMS` list, nine rows at a time, with a counter such as `03/12` (the
  cursor is on the third of twelve).
- `MIDI IN`: sixteen lamps, one for each MIDI channel, lit while that
  channel has traffic. Under them the last message that came in, for example
  `90 3C 64  CH1  ON  C4  V100`, or `WAITING FOR MIDI`. Under that a
  keyboard on which held notes light up.
- A reminder line: an up-and-down arrow with `SELECT`, and `A LAUNCH`. Here
  `SELECT` means "choose with Up and Down"; the SELECT button does nothing
  in the menu.

### Buttons

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor. The list scrolls when the cursor leaves the nine rows. |
| A, B or START | Start the program under the cursor. `LOADING...` shows while it loads. |

### What is listed

Files in `/roms` whose names end in `.sfc`, in the order the card holds them
(not sorted by name), with these left out: folders, hidden files, files
whose names begin with a dot, and files larger than 32 KB. At most 16 are
listed.

### Messages

| On the screen | Meaning |
| --- | --- |
| `LOADING...` | The program is being loaded. |
| `LOAD FAILED` | The program did not load, and the menu has come back. See section 13. |
| `NO SD CARD` | No card was found. |
| `NO .SFC FILES IN /ROMS` | The card was read, and `/roms` holds nothing the menu can list. The same line shows while a firmware update is being installed. |
| `I/O BOARD NOT RESPONDING` | The part of the cartridge that reads the card and MIDI is not answering. See section 13. |
| `UPDATING - KEEP THE POWER ON` and other lines beginning `UPDATE` | See section 10. |

### SETTINGS

`SETTINGS` in the menu's list is the cartridge's own settings page. A (or
left or right) changes the chosen line, up and down choose when there is
more than one, and START goes back to the menu. Under the list the page
says what the change came to: `KEPT ON THE CARD`, or that the card did not
take it.

| Setting | What it does |
| --- | --- |
| `DEBUG FILE` | `OFF` as the cartridge comes. `ON`: the cartridge keeps a record on its card, in the file `DEBUG.TXT`: a few lines at every start, and a line whenever something happens that should not. It is there for a fault report: see section 13. |

Under `CONSOLE` the page shows what the console reports about itself: the
version of its CPU (`CPU V1` or `CPU V2`), the versions of its two picture
chips (`PPU V1/V3`, for example), and `NTSC 60HZ` or `PAL 50HZ`. This line
works on any firmware. Include it with a fault report.

The page needs firmware release 26 or later (the menu shows `Z26`). On older
firmware it says `THE CART'S FIRMWARE IS OLDER THAN THIS PAGE: UPDATE IT`.

### Coming back to the menu

- SUPER SOUND LAB: on its main menu (SELECT takes you there), press START,
  and START again to its question.
- MIDI TOOLBOX and SETTINGS: press START.
- SUPER DRUM & BASS III: `SET` tab, `CART MENU`, hold A for a second.
- Switching the console off and on always brings the menu.
- The console's RESET button starts the running program again. It does not
  bring the menu.

## 5. The lights

The cartridge has two lights. Both are on its back, each behind a small
grille (section 1).

### The colored light

| Light | Meaning |
| --- | --- |
| White, steady | The cartridge is starting. |
| Blue, steady | The cartridge is checking itself. |
| Colors changing in a slow rhythm, never dark | All checks passed and the menu is running. The cartridge is ready. |
| Purple, steady | A program started from the menu is running. |
| Colors that move with the music, on top of the purple | SUPER SOUND LAB is sounding: notes you play, a MIDI file or a game song. Every voice lights in its note's color (C is red, E green, G sharp blue, the others in between), brighter the louder it is; a drum is a short pale flash. The light is as bright as the loudest voice, so it beats with the music. |
| A flash of color on top of the purple or of the changing colors | MIDI is arriving at MIDI IN. Each note flashes in its own color (C is red, E green, G sharp blue, the others in between), brighter the harder it is played, and glows while a key is held. A MIDI clock gives a short pale blink on every beat. |
| Green, steady | All checks passed, but the menu is not running at this moment. Normal for a moment while a program loads and during an update. If it stays green and the picture stands still, press RESET on the console. |
| Red, blinking in groups | A check failed. Count the blinks in a group (a longer pause separates the groups) and see "The red light" in section 13. |
| Cyan (blue-green), steady | The cartridge has power but did not find a running console when it checked. Switch the console off and on. |

### The plain light

| Light | Meaning |
| --- | --- |
| Steady | The console is reading the cartridge. This is how it looks while the menu or a program runs. |
| Blinking slowly, about once a second | The cartridge has power, and the console is not reading it. |
| Blinking fast | The cartridge is not taking in everything the console sends it. Normal while an update is installed and for a few seconds after. If it goes on blinking fast at any other time, switch the console off and on. |

## 6. SUPER SOUND LAB

A synthesizer played over MIDI IN: sixteen MIDI channels, eight notes at a
time. It also plays MIDI files and game music files from the card, and it
loads your own sounds.

A new cartridge starts with a different sound on every channel: an electric
piano on channel 1, a bass on 2, strings on 3, and so on, with the drum kit
on channel 10. That setup is also the first preset, `FACTORY`, so you can
always come back to it (see `PRESETS`).

### The screen

- The title, in big letters: `SUPER SOUND LAB`. Under it: `8-VOICE SYNTH`,
  and at the right-hand end of that line the release this program belongs
  to, for example `V25`. It should be the number the menu shows after `Z`.
  If it is lower, copy the newer `SUPER SOUND LAB.SFC` onto the card.
- `LINK` and `SOUND`, each with a lamp. `SOUND` shows `OK` while SUPER SOUND LAB's
  sound engine is running in the console.
- A status line. While sounds are being sent to the console's sound memory
  it reads `LOADING SOUNDS` with a percentage. The built-in sounds can be
  played during that time.
- The name of the page: `MAIN MENU`, or the page you opened from it.
- Eight lines of text for the page, and `MIDI IN` with lamps, the last
  message and the keyboard, as in the menu.
- A line that says what the buttons do on this page. A message from
SUPER SOUND LAB takes its place until you press the next button. The manual calls
  it the bottom line.
- Under it, a line that says what SELECT and START do:
  `SELECT:MAIN MENU` on a page, `SELECT:BACK       START:EXIT` on the main
  menu.

### The main menu and the pages

SUPER SOUND LAB starts at its main menu, which lists its eleven pages in
two columns.

| On the main menu | |
| --- | --- |
| Up, Down, Left, Right | Move the cursor |
| A | Open the page: bottom line `A:OPEN IT` |
| SELECT | Back to the page you came from |
| START | Leave SUPER SOUND LAB for the cartridge's menu. It asks first: `EXIT? START:YES  B:NO`. START again leaves, and your setup is saved first; B or any other button does not. |

| Page | What it is for |
| --- | --- |
| `CHANNELS` | A sound, volume and echo for each of the 16 MIDI channels |
| `PRESETS` | Whole setups, saved under a name and brought back |
| `MY SOUNDS` | The sounds on the card: load them, hear them, adjust them |
| `GAME SOUNDS` | Take the sounds out of game music files and sound fonts |
| `SONGS` | Play MIDI files and game music from the card |
| `PAD KEYS` | Play notes with the controller's buttons |
| `VOICES` | What each of the eight voices is playing now |
| `VISUALS` | Pictures that move with the music |
| `MIDI CC` | A list of the MIDI controllers SUPER SOUND LAB answers, by number |
| `FX` | The echo: how late, how loud, and which channels have it |
| `OPTIONS` | The level, the tuning, MIDI THRU, a game song's bars, the velocity curve |

| On every page | |
| --- | --- |
| SELECT | Back to the main menu, with the cursor on the page you left |
| B | The same, when the page is not inside something (a folder, a file, a list, a sound's settings): there B leaves that first. Not on `PAD KEYS`, where B is a note, nor on `VISUALS`. |
| START | Nothing, but the bottom line says where the way out is: `EXIT IS ON THE MAIN MENU`. |

Every button does its work as you press it.

SUPER SOUND LAB is left from its main menu only, and only after START has
been pressed twice, so that a stray press in the middle of playing does not
end the session. From a page that is SELECT, START, START.

Before release 30 the pages were a ring: SELECT was the next page, SELECT
with L the page before, and START left from any page at once. A cartridge on release 30 or later with an older
`SUPER SOUND LAB.SFC` on its card works as described here, but the line
under the bottom line still reads `SELECT:NEXT PAGE`: copy the newer file
to the card.

While a game music file is playing, only the `SONGS` page is there
(see `SONGS`).

### The buttons

The buttons mean the same on every page.

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor. In a list, Up on the first line goes to the last line and Down on the last line to the first. A direction you keep held repeats, and stops at the end of the list. |
| Left, Right | Change what the cursor is on, or move a page of a list at a time |
| A | The thing the cursor is on: hear it, play it, open it, use it |
| B | Back, out of whatever you went into. B never changes anything. |
| X | The page's second action, named on the bottom line |
| Y | A switch (the echo, `AUTO`), or delete |
| L, R | The page's other setting, named on the bottom line: a volume, the song before or after. They act as you let go of them. |

**Delete always asks first**, on the bottom line: `DELETE BASS? A:YES B:NO`.
Only A deletes. B, or any other button, leaves everything as it was. Saving
over a preset asks in the same way.

`PAD KEYS` is the one page where the buttons are something else: there
every button is a note.

### VOICES

Shows what each of the eight voices is playing: voice number, channel, note,
sound and velocity, for example `1 CH01 C4   SQUARE   V100`. A free voice
shows `--`. At the end of a line `PED` means the note is held by the sustain
pedal, `SOS` by the sostenuto pedal, and `REL` that it is fading out.

When SUPER SOUND LAB has just started and no note has been played yet, the page
shows how to begin instead: which sound channel 1 plays
(`READY. CHANNEL 1 IS E.PIANO`), and what SELECT and START do. The voices
take its place with the first note.

Bottom line: `X:QUIET  B:MAIN MENU`

| Button | What it does |
| --- | --- |
| X | Stop every note that is sounding: `ALL NOTES OFF` |

### CHANNELS

One line for each MIDI channel, eight at a time (1 to 8, then 9 to 16): the
channel, its sound, its volume, `OWN` or `OFF` if it is not sharing the
voices, and `ECHO` if its notes go through the echo. Channel 10 starts as
the drum kit and shows `DRUM KIT`.

On the drum kit's channel every drum plays to its end, however short the
note is: a pad or a sequencer that sends note off at once does not cut it.
Toms, cymbals, the open hi-hat and other ringing percussion die away over
as much as 3 seconds, each on a voice of its own, so several can ring at
once. A closed hi-hat (key 42) or pedal hi-hat (key 44) stops an open
hi-hat (key 46). This needs firmware release 29 or later and the drum
files of that release in `/gm`.

A `*` after a sound's name (`CELESTA *`) means that sound is not in sound
memory: it is still being fetched from the card, or there is no room for it
(below). Until it is in, another sound plays in its place.

Bottom line: `A:SOUND LR:VOL Y:ECHO X:MODE`

| Button | What it does |
| --- | --- |
| Up, Down | Choose the channel |
| A | Open the list of every sound, to choose the channel's from (below) |
| Left, Right | The sound before, the next sound in that list, without opening it |
| L, R | Volume down, up (in steps of 8, 0 to 127) |
| Y | Echo on or off for the channel: `CH01: ECHO ON`, `CH01: ECHO OFF` |
| X | The channel's mode (below) |

**The list of sounds.** A shows every sound a channel can have, seven at a
time. First the sounds that are loaded: the eight built-in ones, the factory
sounds and your own. Then the 128 General MIDI sounds in `/gm`, in their
sixteen families, from `PIANO` to `SOUND FX`. The first line shows the
channel, the group the cursor is in and its place in the list, for example
`CH01 GM PIANO       20/147`. A General MIDI sound's line has its number
and its name (`001 GRAND PIANO`), and then:

| At the end of the line | Meaning |
| --- | --- |
| `LOADED` | It is in sound memory |
| nothing | It is on the card, and comes into memory when a channel has it |
| `NO ROOM` | It is on the card, and sound memory is too full for it |
| `NO FILE` | The card has no file for it in `/gm` |

On the `CHANNELS` page itself there is room for eight letters, so the same
sounds have short names there: `GRAND PIANO` is `GRANDPNO`.

The channel has the sound the cursor is on, as you move: what you play on
your keyboard is what the cursor shows. A General MIDI sound is fetched from
the card when the cursor comes to it, which takes a moment; until it is in,
another sound stands in for it.

**When sound memory is full.** With all the factory sounds loaded there is
room for about eight General MIDI sounds at once. One more, and the bottom
line says `NO ROOM FOR` with its name and `UNLOAD`: its line in the list
ends in `NO ROOM`, and its channel shows the `*`. To make room, unload a
sound you are not using on the `MY SOUNDS` page (X). General MIDI sounds
that no channel has any more leave memory by themselves.

Bottom line: `A:HEAR Y:UNDO B:DONE LR:JUMP`

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor |
| Left, Right | Seven lines at a time |
| L, R | The group before, the next group |
| A | Play a test note |
| Y | Put back the sound the channel had when you opened the list: `AS IT WAS` |
| B | Done |

The drum kit's channel has no list: `CH10 IS THE DRUM KIT`.

**Modes.** Each press of X moves to the next of three:

| Message | Mode |
| --- | --- |
| `CH01: SHARES THE VOICES` | How every channel starts. Any number of notes, on whichever of the eight voices are free. When none is free a drum that is ringing out makes way, and if there is none, the oldest note. |
| `CH01: OWN VOICE (NUMBER 1)` | One note at a time, on a voice that only this channel uses. Nothing else can take that voice. Up to eight channels can have their own voice. |
| `CH01: OFF, MIDI IN IGNORED` | Notes from MIDI IN on this channel are not played. |

### SONGS

The player. It lists the MIDI files in `/midi`, then the game music files
and folders in `/spc`. Each line ends in `MIDI`, `GAME`, `FOLDER` or `BACK`.
`<<` marks the song that is playing. A name longer than its line moves along
while the cursor is on it.

The page's name shows where the cursor is in the list: `SONGS 3/45`.

The first line says what is on: `PLAYING`, `PAUSED`, `LOADING` or `ENDING`
with the name and `MIDI` or `GAME`, or `NOTHING PLAYING`. The second line
shows the time. For a MIDI file it is a bar between the time played and the
length. For a game music file it is the time played and when the next song
will start (`NEXT SONG AT 2:00`) or `PLAYS UNTIL STOPPED`. On this page the
bottom of the screen shows `LEVELS`, bars that follow the music.

The bottom line says what the buttons do just now:

| What is on | Bottom line |
| --- | --- |
| Nothing | `A:PLAY <>PAGE LR:SKIP Y:AUTO` |
| A MIDI file | `A:PAUSE X:STOP <>10S LR:SKIP` (`A:PLAY` while it is paused) |
| A game music file | `A:PLAY X:STOP LR:SKIP Y:AUTO` |
| A game music file that holds several tunes | `A:PLAY X:STOP <>:TUNE` |

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor |
| A | Play the file under the cursor. On a folder: open it. On the song that is playing: pause, and carry on (MIDI files only) |
| X | Stop |
| L, R | The song before, the song after the one playing. With nothing playing, either plays the song under the cursor. |
| Left, Right | With nothing playing: six lines up, six lines down the list. In a MIDI file: ten seconds back, ten seconds on. In a game music file that holds several tunes: the tune before, the next tune. |
| Y | `AUTO` for game music (below) |
| B | Leave a folder (the `BACK` line does the same) |

**MIDI files.** A MIDI file plays on SUPER SOUND LAB's own sounds. The General
MIDI sounds it asks for are fetched from `/gm` before it starts. To make
room, sounds you have loaded may be set aside while it plays (`AFTER SONG`
on the `MY SOUNDS` page); they come back when it is over, and so do your
channel settings. When a MIDI file ends, the next MIDI file in the list
starts.

**Game music files.** A game music file takes over the console's sound chip
completely. While it plays, SUPER SOUND LAB cannot sound a note, only the `SONGS`
page is shown, and SELECT answers `X ENDS THE SONG FIRST`. X ends the song;
SUPER SOUND LAB then starts again and loads its sounds. A game music file cannot
be paused (`A GAME SONG CANNOT PAUSE`).

Game music loops forever. **AUTO** makes the player move on by itself: each
press of Y steps through `GAME SONGS: NEXT AFTER 1 MIN`, 2, 3 and 5 minutes
and `GAME SONGS: PLAY UNTIL STOP`. After the set time the song is faded out
(`FADING OUT`) if the file allows it, and the next tune of the file or the
next game music file in the list starts.

A few game music files cannot be ended by the cartridge. The player then
says `RESET THE CONSOLE TO END IT`, `RESET CONSOLE TO CHANGE SONG` or
`STILL PLAYING: RESET CONSOLE`. Press RESET on the console; SUPER SOUND LAB starts
again.

### GAME SOUNDS

For taking sounds out of a game music file or a sound font and keeping
them as sounds of your own: one at a time, or a game music file's whole set
at once, as a preset.

The page lists the files in `/spc` (and its folders) and the sound fonts in
`/sf2`, marked `FONT`, under the line `GAME FILES AND FONTS` with the
cursor's place in the list. While the card has neither, the page says so
and what to copy where.

Bottom line: `A:OPEN IT  B:OUT OF A FOLDER`

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor |
| Left, Right | Seven lines at a time |
| A | Open the file (`READING THE FILE`), or the folder |
| B | Leave a folder |

Inside a file the page lists its sounds. The first line shows the file's
name, the sound memory still free (`12.4K FREE`) and the cursor's place in
the list. A game file's sound shows its size and `LOOP` or `ONCE`; a font's
sound shows its length in milliseconds. `SAVED` marks one that is already on
the card.

Bottom line: `A:HEAR X:SAVE Y:ALL B:BACK` in a game music file,
`A:HEAR X:SAVE <>PAGE B:BACK` in a sound font.

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor |
| Left, Right | Move seven lines at a time |
| A | Hear the sound. `MEASURING ITS PITCH` or `CONVERTING IT` may show first. `LONG: THIS IS ITS FIRST PART` means only the beginning fits for hearing. |
| X | Save the sound to `/samples`: `SAVED TO THE CARD: MY SOUNDS` |
| Y | In a game music file: set up the synthesizer from the whole file (see below). It asks first: `SET UP FROM IT? A:YES B:NO`, or offers a choice: `A:34+DRUMS  X:39 NO DRUMS` |
| B | Back to the list of files |

**The whole file at once (Y, then A).** Release 30 or later. The file's
sounds are saved to `/samples` and loaded, the sounds that were loaded
before are unloaded, and the file's sounds are put on the MIDI channels:
the first on channel 1, the second on channel 2 and so on, starting again
from the first if the file has fewer than sixteen. Every channel is set to
share the voices and keeps its volume, pan and echo switch. The setup is
also saved as a preset in the first free place on `PRESETS`, named after
the game's folder and the file (`F-ZERO 01 OPENIN`). `SOUND 3 OF 20` shows
while it works; it takes a few seconds.

- The order is: the sounds the file's eight voices were set to when the
  file was made, then the rest as the file lists them. A sound past the
  sixteenth is loaded too: choose it on `CHANNELS`, or with a program
  change after bank select 1 (its number is on `MY SOUNDS`).
- `NOW USING:` and the preset's name means all of the file's sounds are in.
  `IN USE: 34 OF ITS 47 SOUNDS` means the rest did not fit: sound memory
  holds about 44K of a game's sounds and 34 sounds. The rest of it, about
  6K and five sounds, is kept for the drum kit on channel 10: the
  cartridge's own `KICK`, `SNARE` and `HAT` stay loaded, which between them
  play every key of the kit, and two of the General MIDI drums find room
  as you play them.
- **Room for the drums, or more of the game's sounds.** When more of the
  file's sounds would fit if nothing were kept for the drum kit, Y offers
  the choice in place of its question, with the two counts:
  `A:34+DRUMS  X:39 NO DRUMS`. A keeps the room for the drums. X uses it
  for the game's sounds too (up to 50K and 39 sounds); channel 10 then
  plays nothing, and the bottom line says `NO ROOM FOR` and the drum's
  name. B does neither.
- **To bring the drums back after X:** the bottom line says it,
  `FOR DRUMS AGAIN: Y, THEN A`. Y and then A sets the file up again with
  the room kept; the preset is made again under the same name. Using
  another preset, or unloading a sound on `MY SOUNDS` (X), also makes room:
  a drum is fetched again the next time its key is played.
- Each sound is tuned by measurement so that middle C plays a C. A sound
  with no clear pitch (most drums) plays at its recorded pitch on middle C.
  A sound that is off can be tuned on `MY SOUNDS` (Right on the sound).
- Channel 10 stays the drum kit. A key of the kit never plays anything
  but a drum: if no drum for it is in memory, it is silent.
- A sound is named after the game's folder and its number in the file
  (`FZERO20`), or after the file if it is not in a folder. Two songs of a
  game that share their sounds share the saved sounds too; nothing is
  saved twice.
- To go back: `PRESETS`, `FACTORY`. The game's preset stays in the list.
- `NO FREE PRESET: DELETE ONE`: all 100 presets are in use.
  (Before release 33, `MY SOUNDS LIST IS FULL` meant `/samples` held 96
  sounds, the most that could be listed.)

A saved sound is on the card only. Load it on the `MY SOUNDS` page.
`SAVED: LOADS WHEN YOU LEAVE` means it took the place of a loaded sound of
the same name and is loaded when you leave the page. `ALREADY ON THE CARD`
means there is nothing to do.

Opening a game music file here stops a MIDI file that is playing.

### Where game music files and sound fonts come from

The cartridge comes with no game music files and no sound fonts. You supply
your own. A game's music belongs to its publisher: use files you have the
right to use. Each sound font has its own license: read it. The General MIDI
set on the card is made from the sound font MuseScore_General, which is
under the MIT license; that license is the file `LICENSE.TXT` in `/gm`.

### MY SOUNDS

Everything in `/samples`, in the order the files are on the card. The first
line shows how much sound memory the loaded sounds use and the cursor's
place in the list, for example `LOADED 42.3K OF 49.8K  3/14` (with 100
sounds or more: `LOADED 42.3K/49.8K 120/150`). The list is read from the
card a page at a time, so the card can hold far more sounds than fit in
memory; 40 can be loaded at once. Each line has the sound's name, its size
in bytes and its state:

| State | Meaning |
| --- | --- |
| `LOADED P16` | Loaded and playable. `P16` is its program number (see "Sounds and program numbers"). |
| `ON CARD` | On the card, not loaded |
| `NO ROOM` | Meant to be loaded, but the sound memory is full |
| `AFTER SONG` | Set aside while a MIDI file plays; it comes back afterwards |
| `BAD` | Not a file SUPER SOUND LAB can use |
| `GM 12`, `DRUM 36` | A General MIDI sound or drum that was fetched from `/gm` because a channel or a song asked for it |

Bottom line: `>:HEAR X:LOAD Y:DEL LR:PAGE`, and on a loaded sound
`A:SET >:HEAR X:UNLOAD Y:DEL`. (Until release 33 it was the other way
about on this page: A played the sound and Right opened its settings.)

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor |
| L, R | A page (seven sounds) back, a page on |
| Right | Hear the sound, loaded or not |
| A | Open the settings of a loaded sound (`LOAD IT FIRST (X), THEN A` if it is not loaded) |
| X | Load it, or take it out of memory again (`LOADED`, `UNLOADED: STILL ON THE CARD`). It stays on the card either way. |
| Y | Delete the sound from the card. It asks first: `DELETE BASS? A:YES B:NO`. A deletes it, and the WAV file it was made from. |

After the last sound comes the line `FACTORY SOUNDS: PUT BACK` (Up from the
first sound goes straight to it). A on that line asks
`PUT THEM BACK? A:YES B:NO`; A again writes back every factory sound that
has been deleted from the card: `FACTORY SOUNDS ARE BACK`. Sounds that are
still there are left as they are.

`WAIT: SOUNDS ARE LOADING` means the button will work once the status line
has stopped saying `LOADING SOUNDS`. `NO ROOM: UNLOAD ONE FIRST` means the
sound memory is full.

**A sound's settings.** A on a loaded sound shows its settings in place of
the list.

Bottom line: `<>SET A:HEAR Y:UNDO B:DONE`

| Line | What it sets |
| --- | --- |
| `PROGRAM`, on the top line after the sound's name | The sound's program number, 9 to 127 (see "Sounds and program numbers"). The page opens with the cursor on this line. |
| `LEVEL` | How loud the sound is beside the others, 0 to 127 |
| `TUNE` | Its pitch in cents, up to two octaves either way |
| `ATTACK` | How long a note takes to reach full level |
| `DECAY` | How long it then takes to fall to the level it holds at |
| `HOLDS AT` | That level, in eighths |
| `FADES IN` | How long a held note takes to die away, or `FADES    NEVER` |
| `RELEASE` | How long a note takes to stop after the key is let go |

| Button | What it does |
| --- | --- |
| Up, Down | Choose the line |
| Left, Right | Change it by one step |
| L, R | Down, up by ten on `PROGRAM`, `LEVEL` and `RELEASE`, by 100 cents on `TUNE`, by one step on the others |
| A | Hear a note of the sound as it is now |
| Y | Put everything back as it was when the page was opened, the program number too: `AS IT WAS` |
| B | Done. The changes are written into the sound's file: `KEPT WITH THE SOUND` |

Leaving the page with SELECT keeps the changes too, and so does going back
to the menu with START. A program number is kept the moment it is changed.
If another loaded sound has the number you move to, the two sounds exchange
numbers.

**Your own WAV files.** Copy WAV files into `/samples`. The next time
SUPER SOUND LAB starts it converts each new file (the status line says `CONVERTING`
and the name; about a second each) and keeps the result beside it as
`NAME.SMS`.

- The file must be plain PCM, 8, 16 or 24 bits, mono or stereo.
- Put the note the recording plays at the end of the name: `PIANO_C4.WAV`,
  `BASS_A#1.WAV`. Without it, the note stored in the WAV file is used; if
  there is none, the recording is taken to be middle C (C4).
- A loop point stored in the WAV file is kept. Without one the sound plays
  once.
- A sound holds 16,000 samples at most. A recording of up to half a second
  is kept at full quality (32 kHz). A longer one is stored at a lower rate,
  down to about 8 kHz; what still does not fit is left out. Short recordings
  work best.
- All loaded sounds together have 49.8K of sound memory, the amount shown on
  the first line of the page. A new WAV file is converted only while a full
  sound's worth of room (9,000 bytes) is free: `NOT CONVERTED YET: NO ROOM`.
  Unload a sound to make room.

### MIDI CC

A list of every MIDI controller SUPER SOUND LAB answers, by number, for
looking one up at the console. Nothing is set on this page.

Bottom line: `<>PAGE LR:PART B:MAIN MENU`

| Button | What it does |
| --- | --- |
| Up, Down | One line up or down |
| Left, Right | Seven lines up or down |
| L, R | To the part before, to the next part |
| B | Back to the main menu |

A `^` at the end of the top line, or a `V` at the end of the bottom line,
means the list goes on in that direction.

The list has four parts:

| Part | What is in it |
| --- | --- |
| The first, with no heading | The controllers, in order of their numbers: `  7 VOLUME`, ` 78 VIBRATO DELAY` and so on. `(83 ON)` after a name means the controller is used while controller 83 is on; `(WAVES)` means it acts on the sounds `PWM`, `SWEEP`, `SYNPAD` and `RESO` only. |
| `- RPN (100, 101, THEN 6) -` | The registered parameters, by their numbers: choose one with controllers 100 and 101, then set it with controller 6 |
| `- NRPN (98, 99, THEN 6) -` | The non-registered parameters, the same way with controllers 98 and 99 |
| `- THE CHIP'S REGISTERS -` | The controllers that write to the sound chip directly. Do not send these unless you mean to. |

The page says what each controller is. Its range, and what the values mean,
are in the separate document "Super MIDI Station: MIDI Implementation"
(`MIDI-IMPLEMENTATION.md`).

### FX

The echo. (Until release 30 this page and `OPTIONS` were one,
`ECHO+OPTIONS`.) The sound chip has one echo for all eight voices. Each
channel chooses only whether its notes go through it.

Bottom line: `<>SET A:HEAR LR:CH Y:ON/OFF`

| Line | What it sets |
| --- | --- |
| `ECHO DELAY` | How late the repeat comes: 16, 32, 48, 64 or 80 ms |
| `ECHO AMOUNT` | How loud the echo is beside the note, 0 to 10 |
| `ECHO REPEATS` | How much of each repeat goes round again: 0 is a single repeat, 10 a long tail |
| `ECHO TONE` | The color of the repeats: `BRIGHT`, `WARM`, `DARK`, or one of eight frequency bands, shown as the range that is kept (for example `1.5-6.7 KHZ`) |
| `ECHO WIDTH` | For a band: `NARROW`, `MEDIUM` or `WIDE` |

Under these, the last line shows a channel's number, its sound, `ECHO ON` or
`ECHO OFF`, and how many of the sixteen channels use the echo, for example
`01 E.PIANO  ECHO OFF  7/16`.

| Button | What it does |
| --- | --- |
| Up, Down | Choose the line |
| Left, Right | Change it |
| L, R | Choose the channel shown |
| Y | Echo on or off for that channel |
| A | Play a test note on that channel (`THIS CHANNEL'S ECHO IS OFF` reminds you if it is) |

### OPTIONS

Five settings for all of SUPER SOUND LAB.

Bottom line: `<>SET  B:MAIN MENU`

| Line | What it sets |
| --- | --- |
| `MASTER LEVEL` | How loud all of SUPER SOUND LAB is, `0%` to `100%` in steps of five. A new cartridge has `60%` |
| `TUNING` | All of SUPER SOUND LAB sharp or flat, up to 99 cents either way. The line also shows the pitch of A, for example `A=440.0` |
| `MIDI THRU` | `OFF`, or `ON (IN TO OUT)`. When it is on, what arrives at MIDI IN is also sent out of MIDI OUT, so gear connected after the cartridge hears the same keyboard or sequencer |
| `LEVELS AHEAD` | How far ahead of the sound the level bars of a game song are drawn, `0` to `120 MS` in steps of ten. A new cartridge has `100 MS` |
| `VELOCITY CURVE` | How hard a keyboard connected to MIDI IN has to be played: `SOFT 2`, `SOFT 1`, `NORMAL`, `HARD` or `FIXED 100`. A new cartridge has `NORMAL`. Needs firmware release 36 |

About `MASTER LEVEL`:

- It sets how loud everything SUPER SOUND LAB plays comes out of the console:
  the notes of every channel and the echo together, the songs on the
  `SONGS` page that are MIDI files included. The balance between sounds
  does not change.
- At `100%` a full arrangement can be louder than the sound chip can
  give, and the loudest moments distort. If a song sounds harsh when many
  notes play at once, turn it down. If SUPER SOUND LAB is quiet beside your
  other gear and you play few notes at a time, turn it up.
- Game songs have their own level, as their games set it. `MASTER LEVEL`
  does not change them.
- If a keyboard or a MIDI file has turned SUPER SOUND LAB down with a MIDI
  master volume message, the line ends in `+MIDI`. That lasts until the
  file ends or SUPER SOUND LAB is started again.
- The setting is kept on the card with your setup. Presets do not change
  it.

About `MIDI THRU`:

- It works while SUPER SOUND LAB is running. In the menu and in the other programs
  nothing is passed on.
- Notes, controllers, program changes, pitch bend, the MIDI clock with start
  and stop, and system exclusive messages of up to 560 bytes are passed on.
  Longer system exclusive messages, song position and song select are not.
- Notes you play on the `PAD KEYS` page go out of MIDI OUT as before, mixed
  with what is passed on.
- Do not connect MIDI OUT back to MIDI IN with `MIDI THRU` on: every message
  would go round for ever.
- The setting is kept with your setup. It is off on a new cartridge.

About `LEVELS AHEAD`:

- A TV shows its picture a little after its sound, some TVs more than
  others. So that the level bars of a game song rise with a note and not
  after it, the cartridge works out what the song is about to play and
  draws it early: by 100 ms on a new cartridge, which suits a flat TV.
- If the bars look late on your TV, raise it. If they jump before the
  note, lower it. A TV in its game mode needs less, and an old picture
  tube TV about 30.
- A change counts from the next game song you start. If one is playing,
  the bottom line says `FROM THE NEXT GAME SONG ON`.
- It is for game songs. The bars of a MIDI file and of notes you play are
  not drawn early.
- The light on the back of the cartridge is not moved by it: it stays
  with the sound.
- The setting is kept on the card with your setup. Presets do not change
  it.

About `VELOCITY CURVE`:

- It is for the keyboard or controller you play. `SOFT 1` and `SOFT 2`
  make light playing louder, `SOFT 2` the more so. `HARD` takes harder
  playing for the same loudness. `FIXED 100` plays every note at velocity
  100, however it is struck. `NORMAL` is the response of every release
  before.
- Right and left step through the five; they stop at `SOFT 2` and at
  `FIXED 100`.
- It acts on notes arriving at MIDI IN. MIDI files on the card play at the
  velocities written in them, `PAD KEYS` always plays at 100, and MIDI THRU
  passes notes on with the velocity they arrived with.
- Drums follow it like every other sound.
- The setting is kept on the card with your setup. Presets do not change
  it. It is SUPER SOUND LAB's own: the cartridge's other programs do not
  use it.
- Release 35 had this setting on the cartridge's `SETTINGS` page instead.
  From release 36 it is here only.

| Button | What it does |
| --- | --- |
| Up, Down | Choose the line |
| Left, Right | Change it |
| X | Undo a tuning that came in over MIDI: `EQUAL TUNING AGAIN` |

### PAD KEYS

The controller becomes a keyboard of eight notes: one octave of a scale. The
notes play on SUPER SOUND LAB and are also sent out of MIDI OUT, so the controller
can play other gear.

The page draws the controller as key caps, each with the note it plays. A
cap lights while its button is held. In the middle are the channel the pad
plays (`CH01`) and that channel's sound; the last line shows `KEY`, the
scale and `OCT`.

Bottom line: `L:SHARP R:FLAT  L+R:SET UP`

| Button | Note of the scale |
| --- | --- |
| X | 1st |
| Down | 2nd |
| Up | 3rd |
| Y | 4th |
| A | 5th |
| Right | 6th |
| Left | 7th |
| B | 8th (the octave) |
| L held | Every note a half step higher |
| R held | Every note a half step lower |

With **L and R both held** the buttons set the keyboard up instead, and the
caps show what each one does:

| Button with L + R held | What it does |
| --- | --- |
| Right, Left | Key up, down (`KY+`, `KY-`) |
| Up, Down | Octave up, down, 1 to 7 (`OC+`, `OC-`) |
| X, Y | Next scale, the scale before (`SC+`, `SC-`) |
| A, B | MIDI channel up, down (`CH+`, `CH-`) |

The scales are `MAJOR`, `MINOR`, `DORIAN`, `MIXOLYDIAN`, `HARMONIC MINOR`,
`PENTATONIC`, `PENTA MINOR`, `BLUES`, `WHOLE TONE` and `CHROMATIC`.

SELECT works as on every page: it is the way back to the main menu, and
the only one here, since B is a note. The A that opens the page from the
main menu plays nothing; the buttons are notes once you have let go.
START does nothing here, as on every page: the way out of SUPER SOUND LAB
is on the main menu.

### PRESETS

One hundred slots under the line `YOUR SETUPS:`, which also shows the
cursor's place (`3/100`). (Twenty before release 30.) A preset is a whole setup with a name: each channel's sound,
volume, pan, echo switch and mode, the echo's settings, and which sounds are
loaded.

The cartridge comes with five setups of its own, in the first five slots:

| Preset | What it is |
| --- | --- |
| `FACTORY` | One of each of the cartridge's sounds, a different one on every channel. What a new cartridge starts with. |
| `GENERAL MIDI` | The General MIDI piano on every channel, for a keyboard, sequencer or computer that chooses the sounds itself with program changes |
| `CHIP TUNES` | The plain waves: `SQUARE`, `PWM`, `TRIANGLE`, `SAW`, `SINE` |
| `DARK SIGNAL` | The sounds of the song `DARKSIGNAL` on the card, to play along with it |
| `ORCHESTRA` | Four General MIDI sounds that hold a note for as long as the key: strings on channel 1, French horn on 2, flute on 3, trumpet on 4. Factory sounds on the rest |

They are presets like your own: you can save over them and delete them. They
are written to a card once, the first time SUPER SOUND LAB starts with it, each
into the first slot that is free; one you delete stays deleted.

`<<` after a name marks the preset your setup is right now. The mark goes as
soon as you change anything, a volume for instance, and comes back when you
save the setup or use a preset again.

Bottom line: `A:USE X:SAVE Y:DELETE <>PAGE`

| Button | What it does |
| --- | --- |
| Up, Down | Choose the slot |
| Left, Right | Move seven lines at a time |
| A | Use the preset: `NOW USING:` and its name. Of the sounds in `/samples`, the ones the preset was saved with are loaded and the others are taken out of memory (they stay on the card). `IN USE, BUT NO ROOM FOR 2` means two of its sounds did not fit in sound memory; their channels keep what they had. |
| X | Save the setup as it is now in this slot. If the slot is in use it asks first: `SAVE OVER NO. 03? A:YES B:NO`. Then type the name. |
| Y | Delete the preset. It asks first: `DELETE PRESET 03? A:YES B:NO` |

**Typing the name** (`A NAME FOR PRESET 03:`, bottom line
`LETTER:UP/DOWN A:SAVE B:NO`):

| Button | What it does |
| --- | --- |
| Up, Down | Change the letter (letters, digits, a space and a dash) |
| Left, Right | Move along the name, up to 16 characters |
| Y | Rub out the letter and step back |
| A | Save: `SAVED:` and the name. With no name typed it is called `PRESET 03`. |
| B | Do not save |

While a MIDI file is playing, the channels belong to the song. X answers
`STOP THE SONG TO SAVE`. A stops the song and answers
`SONG STOPPED: A USES IT NOW`; a second A uses the preset.

### VISUALS

A picture in place of the text, moving with the music. Every note that is
being played has a figure in it: a ball, or a character from a game. The
picture does not hold up the sound.

There is no bottom line on this page. When you come to it, and whenever you
change something, a line of text shows near the top of the screen for three
seconds and then goes away. At first it reads
`LR:VIEW X:SPRITES +:PICK ONE`; B brings it back.

| Button | What it does |
| --- | --- |
| R, L | The next view, the view before. The line of text names it: `VIEW 2/9: BARS`. A is the next view too. |
| B | Bring the line of text back: what the buttons do, and with B again which view this is |
| X | The figures on or off in this view: `SPRITES: ON IN THIS VIEW`, `SPRITES: OFF IN THIS VIEW`. Each view remembers its own. |
| Up, Down | Where the figures come from: each savestate in `/sprites` in turn, then the ball again (`SPRITES: BUILT IN`). This also switches the figures on. |
| Left, Right | The next character found in that savestate, the one before. `DEMO 2/3` is the second of three found in `DEMO`. |

A character you have just chosen is shown once in the middle of the picture
for a moment, so that you see it without playing a note.

**The views**

| View | What you see |
| --- | --- |
| `FLOOR` | A checkered floor that comes toward you under an evening sky. The notes are across the screen, low notes on the left. The ball bobs in the sky; a character stands on the floor. |
| `BARS` | A bar of light across the screen for each note, low notes at the bottom, in the note's color: the colors of the cartridge's light (C red, E green, G sharp blue). Stars drift behind. A character stands on its note's bar. |
| `FLIGHT` | A flight over a sea with islands, weaving left and right, toward a hazy horizon. The pitch wheel steers. |
| `ROLL` | What you play, written down as you play it: every note draws a line that travels up the screen, at its place from low on the left to high on the right, in its note's color. A faint line marks every C. |
| `LEVELS` | Fourteen level meters across the screen, the low notes' at the bottom, as on the `SONGS` page. |
| `BLOOM` | A pond of light, seen from its near edge. Every note is a drop: a ring in the note's color spreads from where it fell, low notes on the left, and reaches further the harder you play. Rings do not pass through each other: they put each other out where they meet, and a ring torn open curls into a spiral. A held note drops again every half second. A bass drum sends a line of light in from the near edge, a snare from the far edge. When nothing is played for three seconds, it rains. From the card. |
| `CRYSTAL` | A cube tumbling in front of the sky, lit from where you stand. Every note gives it a push, harder for a harder note, and the face turned toward you takes the note's color. A drum makes it swell for a moment. The notes go round it on a ring. From the card. |
| `ROOTS` | A plain at night that you fly low over. Every note is a seed: shoots of light grow out from it, winding and forking, white at the tip and the note's color behind, and fade after about five seconds. A shoot stops where it runs into another. While you hold the note its shoots keep growing. A drum makes every shoot fork. When nothing is played for three seconds, it seeds itself. From the card. |
| `SPIN` | A pattern that fills the screen, turns, and breathes in and out. Each new note pulls it closer for a moment. The notes stand on a ring. From the card. |

The views answer what is played. Everything moves faster the more notes are
held. Each new note gives a push: `SPIN` is pulled closer, the floor lurches
forward, the stars behind `BARS` rush. A bass drum or snare on MIDI channel
10 makes the picture a little lighter for a moment (in `FLIGHT`, `ROOTS`
and `CRYSTAL` it does something else, or nothing).

`BLOOM`, `CRYSTAL` and `ROOTS` are never the same twice. Where a drop or a
seed falls, and which way the cube is pushed, is decided by chance, and the
chance is stirred by the exact moment each note arrives. The same song
played again draws another picture.

Not every view has the figures to begin with: `FLOOR` and `SPIN` do; the
others are pictures without them. X changes that for the view you are in.

**More views from the card.** A view can also be a file in the `/views`
folder of the card; `BLOOM`, `CRYSTAL`, `ROOTS` and `SPIN` are such files.
Those come after SUPER SOUND LAB's own five when you press A, in the order of
their file names. The screen goes dark for a second or two while one is
fetched. A view file is
made for one version of SUPER SOUND LAB: if SUPER SOUND LAB on your card is newer or
older than a view file, that view is not listed, and the line of text says
`VIEW FILE NOT FOR THIS ROM` when you come to the page.

**Characters from a game**

The cartridge cannot take a character out of a game's ROM file. It takes it
from a savestate: the file an emulator writes when you save your place in a
game. A savestate holds the game as it stood at that moment, with everything
that was on the screen.

1. On a computer, run a game you own in the emulator **ZSNES**.
2. Play until the character you want is on the screen, standing clear of
   other things. Save the state (in ZSNES the F2 key, unless you have changed
   it). ZSNES writes a file whose name ends in `.zst`; further states of the
   same game end in `.zs1` to `.zs9`.
3. Copy that file to the `/sprites` folder on the card. A short name of
   plain letters and digits is best. Keep the ending.

On the `VISUALS` page, Up and Down then find it. Everything the game was
drawing as a sprite at that moment is offered. Sprites that touch each other
count as one character, and the largest comes first: the first is usually
the hero or a large enemy; further along there may be a row of score digits
or a single coin. Left and Right go through them.

- Only savestates from ZSNES are read. One from another emulator is answered
  `NOT A ZSNES SAVESTATE`.
- Only sprites are taken. Something the game draws as part of its background
  (many large bosses are) is not found.
- A character is 16 sprites at most; of a larger one the first 16 are shown.
- The console draws only so many sprites on one line of the TV picture. With
  a wide character and many notes at once, parts of some figures are left
  out for as long as the chord lasts.
- As many notes have a figure as the console's 128 sprites allow, 32 at
  most. `BARS` shows bars for 16 notes, with the figures or without.

| Message | Meaning |
| --- | --- |
| `NO SAVESTATES IN /SPRITES` | Up or Down was pressed and the folder is empty or not there |
| `UP/DOWN PICKS A SAVESTATE` | Left or Right was pressed while the ball is showing |
| `NOT A ZSNES SAVESTATE` | The file is something else. The ball is shown. |
| `THE FILE IS CUT SHORT` | The file is not whole. Copy it to the card again. |
| `NO SPRITES ON ITS SCREEN` | The game was drawing no sprite when the state was saved |
| `CANNOT BE OPENED`, `THE CARD DID NOT GIVE IT` | The card could not be read. Check the card. |
| `THE VIEW FILE IS DAMAGED`, `THE VIEW DID NOT COME UP` | A view from the card could not be shown. `FLOOR` is shown instead. Copy the file to the card again. |

### Sounds and program numbers

- **Built in.** `SQUARE`, `SAW`, `TRIANGLE`, `SINE`, `PWM`, `SWEEP`,
  `SYNPAD` and `RESO` are part of SUPER SOUND LAB and are there even without a
  card.
- **Factory sounds.** The first time SUPER SOUND LAB starts with a card, it writes
  its factory sounds to `/samples`. They are loaded and unloaded like your
  own.
- **Your sounds.** WAV files you copied to `/samples`, and sounds saved on
  the `GAME SOUNDS` page.
- **General MIDI.** A sound for each of the 128 General MIDI programs, and
  for the drum kit's keys, is in `/gm`. One is fetched into sound memory
  when a channel or a MIDI file asks for it and shows on `MY SOUNDS` as
  `GM` or `DRUM` with a number. Until it has arrived, and if there is no
  room for it, the nearest built-in or factory sound plays in its place.

**Program numbers of your sounds.** Every loaded sound of your own has a
program number from 9 to 127, shown on `MY SOUNDS` (`LOADED P16`). No two
loaded sounds have the same number.

- A sound keeps its number in its file: unloaded and loaded again, it has
  the same number, unless a loaded sound has taken it meanwhile. Then it
  gets the lowest number that is free.
- To change a number, open the sound's settings on `MY SOUNDS` (A): the
  cursor is on `PROGRAM`. Left and Right change it.
- A preset keeps the numbers of its sounds. Using the preset gives each
  sound the number it had when the preset was saved.

(Before release 33 a sound's number was its own for as long as the sound
was on the card, loaded or not, and a card could hold only as many sounds
as there were numbers.)

How a program change picks a sound:

| Bank select (controller 0) | Program change picks |
| --- | --- |
| 0 | The General MIDI program of that number |
| 1 | SUPER SOUND LAB's own list: 1 to 8 are `SQUARE`, `SAW`, `TRIANGLE`, `SINE`, `PWM`, `SWEEP`, `SYNPAD`, `RESO`; a loaded sound has the number shown on `MY SOUNDS` (`LOADED P16` is program 16). Numbers count from 1, as most gear shows them. |

A channel whose sound is one of your own (not a built-in, factory or
General MIDI sound) starts in bank 1. Every other channel starts in bank 0.

Channel 10 is the drum kit: each key plays its own drum.

### MIDI SUPER SOUND LAB understands

The usual messages:

| Message | What it does |
| --- | --- |
| Note on, note off, velocity | Play notes: eight at a time; a ringing drum makes way first, then the oldest note. Velocity sets the level, by the `VELOCITY CURVE` chosen on the `OPTIONS` page |
| Program change | Chooses the channel's sound (above) |
| Bank select (controller 0) | 0: General MIDI numbers. 1: SUPER SOUND LAB's own list |
| Pitch bend | Bends the channel's notes. The range starts at 2 semitones and is set with RPN 0 |
| Controller 1 (modulation) | Vibrato depth |
| Controller 7 (volume), 11 (expression) | The channel's level |
| Controller 10 (pan) | Left to right |
| Controller 64 (sustain pedal), 66 (sostenuto) | Hold notes |
| Controller 65, 5 (portamento on, time) | Glide between notes |
| Controller 72 (release time) | How long notes take to stop |
| Controller 2, 79 | Tremolo: its depth, and its rate |
| Controller 4 | Auto-pan depth: the channel's notes move left and right, at the rate of controller 79 |
| Controller 78, 77 | Vibrato delay and fade-in: the vibrato begins a moment into the note and grows |
| Controller 73, 75 | Swell time and fall time: a note that rises slowly, and one that dies away by itself |
| Controller 69 | Pitch modulation: the note is modulated by the voice below it |
| Controller 70 | Sample start: where in its sample a note begins (sounds from the card) |
| Controller 92, 94, 95 | The echo's amount, repeats and tone, until the MIDI file ends, you set the echo on the `FX` page, or controller 121 arrives |
| Controller 102 | The channel's echo switch: 64 and above on, below 64 off |
| Controller 120, 123 | All sound off, all notes off |
| Controller 121 | Reset the channel's controllers: also ends tremolo, auto-pan and pitch modulation, and returns the echo to the `FX` page's settings |
| Controller 126, 127 | Mono (one note, with its own voice if one is free), poly |

SUPER SOUND LAB understands many more: envelope, noise, pitch envelope, tuning,
channel modes and system exclusive messages. Every controller is listed by
number on the `MIDI CC` page, and every message, with its range, in the
separate document "Super MIDI Station: MIDI Implementation"
(`MIDI-IMPLEMENTATION.md`).

Controllers 9, 14 to 31, 41, 46 to 63 and 104 to 119 write to the sound
chip's registers directly. Do not send them unless you mean to. That
document says what each one writes.

SUPER SOUND LAB sends the notes of the `PAD KEYS` page from MIDI OUT. What arrives
at MIDI IN is passed on to MIDI OUT only if you switch `MIDI THRU` on
(`OPTIONS` page).

## 7. SUPER DRUM & BASS III

A loop instrument with four tracks that play in step with one clock:

| Track | What it is |
| --- | --- |
| `A`, `B` | Two loop players. Each plays a two-bar loop from the card and can chop, stutter and shape it while it plays. |
| `SYN` | A synthesizer that plays a pattern of notes you draw on a grid |
| `ATM` | An atmosphere: a slow drone or chord that follows a progression |

Changing the tempo changes the pitch as well: a loop is played faster or
slower, and `SYN` and `ATM` move with it so that everything stays in tune
together.

### The screen

- Top left: `SUPER DRUM & BASS III`. Top right: the tempo in large figures,
  with `BPM`. The figures turn pale when you have changed the tempo by hand
  while playing; patterns you load then keep your tempo instead of bringing
  their own, until everything is next started.
- Under the title: the four tracks, `A`, `B`, `SYN` and `ATM`. A mark stands
  before the one that has the controller ("the track in front"). The others
  are white while they play and gray when they do not. Beside them, while
  the clock runs, the bar and the beat.
- Two panels. With `A` or `B` in front: `A` above and `B` below. With `SYN`
  or `ATM` in front: a loop above and that track below. The track in front
  is drawn in its colors, the others in gray.
- Two lines near the bottom say what the buttons do just now. They change
  while you hold SELECT, Y or X. A message takes the second line's place for
  a few seconds.
- The last line shows the `SYN` track in short while a loop is in front.

When the program starts, track `A` is in front with its menu open on the
`LOOPS` tab.

### Buttons that work on every track

| Button | What it does |
| --- | --- |
| R (press and let go) | The next track in front: `A`, `B`, `SYN`, `ATM`, and round again |
| L (press and let go) | The track before |
| START | Everything stops. With nothing playing: everything starts together (each loop that is loaded, the `SYN` pattern, and `ATM` if you last started it on its own panel) |
| Y + START | Only the track in front starts or stops. Holding L or R with START does the same. |
| Y + Up, Down | The level of the track in front, 0 to 127 |
| SELECT + Up, Down | The tempo, 61 to 250 BPM |
| SELECT (press and let go) | The menu of the track in front, and out of it again |

In a loop's menu START and Up/Down work a little differently; see "The
loop menu".

### Tracks A and B: playing a loop

The first line of a panel shows the track's letter, the loop's number and
name, the level and what the track is doing: `PLAY`, `STOP`, `MUTE`, `WAIT`
or `REC`. Under it are level bars, a picture of the loop with a mark where
it has got to, and a ruler of the pattern's 32 steps. Beside the ruler:

| Shown | Meaning |
| --- | --- |
| `PLAIN` | The loop as it is, no pattern |
| `UNSAVED` | You have recorded a pattern that is in no slot yet |
| `PAT 003` | The pattern from slot 3 is playing |
| `PAT 003*` | The pattern from slot 3, changed since it was loaded or saved (you recorded over it, or its slot was cleared). Save it to keep the change. |
| `S01 02/05` | Song 1 is playing, part 2 of 5 |
| `NEXT 012`, `NEXT P003` (blinking) | Loop 12, or pattern 3, takes over when the loop next comes round |
| `STUT 1/16`, `ENVELOP 1`, `ECHO`, `RISER`, `FREEZE`, `DROP`, `RUSH`, `HALF TIME`, `DBL TIME`, `REVERSE` | The effect a button is holding just now |

**While the loop plays** (bottom lines `A:ENV B:STUT PAD:CHOP SEL:MENU` and
`Y:LEVEL,TIME X:ECHO L,R:SLOT`):

| Button | What it does |
| --- | --- |
| Control Pad (hold) | Chop: the loop's slices are played in another order for as long as you hold. Up, Down, Left, Right, and Up + Right, Up + Left, Down + Left each give a different cut. |
| A (hold) | Envelope: the level pumps in time |
| A + Left, Right | Envelope slower, faster (`ENVELOP 0` to `3`) |
| B (hold) | Stutter: the start of the slice is repeated |
| B + Up, Down | Stutter longer, shorter: `1/64`, `1/32`, `1/16`, `1/8`, `1/4` |
| L + R (hold both) | The Control Pad, A, B, Y and X act on both loops at once (`BOTH LOOPS: PAD, A, B, Y, X`) |

The envelope's speed and the stutter's length stay as you set them.

**With X held** (the echo; lines `X: UP/DN:FEEDBACK  </>:TONE` and
`+A:RISER  +B:FREEZE  +Y:DROP`):

| Button | What it does |
| --- | --- |
| X (hold) | The loop goes into the echo for as long as you hold |
| X + Up, Down | Echo feedback up, down: `ECHO FEEDBACK` and a figure |
| X + Left, Right | Echo tone: `DARK`, `WARM`, `FLAT`, `BRIGHT`, `THIN` |
| X + A | `RISER`: a rising noise for as long as both are held |
| X + B | `FREEZE`: the echo holds what it has and the loop itself is silent |
| X + Y | `DROP`: the loop is silent and the echo rings on |

**With Y held** (lines `Y: UP/DOWN:LEVEL  <:HALF >:DBL` and
`+B:RUSH +A:REVERSE +START:THIS`):

| Button | What it does |
| --- | --- |
| Y + Up, Down | The track's level |
| Y + Left | `HALF TIME` for as long as held |
| Y + Right | `DBL TIME` (double time) for as long as held |
| Y + B | `RUSH`: the stutter, climbing in pitch |
| Y + A | `REVERSE`: the bar's steps played backwards |
| Y + START | This track alone starts or stops |

**With SELECT held** (lines `UP/DOWN:BPM  LEFT/RIGHT:NEXT` and
`A:RECORD  B:CLEAR  START:MUTE`):

| Button | What it does |
| --- | --- |
| SELECT + Up, Down | Tempo |
| SELECT + Left, Right | Choose the loop that is to play next, from the same folder. `NEXT` and its number show. It takes over when the loop next comes round after you let SELECT go. |
| SELECT + A | Record a pattern (below) |
| SELECT + B | The loop plain again: the pattern is cleared from the track (a saved slot is not touched) |
| SELECT + START | Mute for as long as both are held |

### Recording a loop pattern

A pattern is what you did to a loop over one turn of it (two bars): the
chops, the stutter and the envelope, step by step. The effects of X and Y
are not recorded.

1. With the loop playing, press SELECT + A. The track says `WAIT` until the
   loop next comes round, then `REC` for one turn.
2. During `REC`, play the Control Pad, A and B.
3. The loop goes on playing what you recorded. The panel says `UNSAVED`, or
   the pattern's number with `*`.
4. Recording again adds to what is there. SELECT + B clears it.
5. To keep it, save it: open the menu, go to `PATTERNS`, and press A on an
   empty slot or hold A for a second on any slot.

### The loop menu

SELECT, pressed and let go, opens the menu of the loop track in front. It
has four tabs: `LOOPS`, `PATTERNS`, `SONGS`, `SET`. If the loop is playing
it goes on playing while the menu is open (`LIVE   A:QUEUE   B:BACK`), and
what you choose takes over when the loop next comes round.

In the lists `*` marks what the track is playing and `+` what is waiting to
take over.

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor (it goes round at the ends) |
| Left, Right | The tab before, the next tab. In an open folder, Left goes back to the folders. On the list of folders, with the loop playing, Left goes back to the loop. |
| A (press and let go) | Choose what is under the cursor (see each tab) |
| A (hold one second) | `PATTERNS`: save here. `SONGS`: open the song's parts. `SET`, `CART MENU`: leave the program. A bar fills while you hold. |
| START (press and let go) | If anything is playing: everything stops. If nothing is playing: the chosen song starts, or else this track's loop. |
| START (hold one second) | `PATTERNS`: clear the slot (`SLOT CLEARED`). `SONGS`: clear the song (`SONG CLEARED`). In a song's parts: delete the part (`PART DELETED`). |
| B | Back to the loop. In a song's parts: back to `SONGS`. While the loop plays, holding B for a second starts a recording instead. |
| SELECT | Back to the loop |

B and SELECT go back only when the track has a loop.

**LOOPS.** The tab lists the folders in `/loops` with the number of loops in
each. The folders that come with the cartridge show under their full names:
`DRUM & BASS III`, `BOOM BAP`, `SYNTH & BASS I`, `SYNTH & BASS II`,
`VOX & CHOIR`.

| Button | What it does |
| --- | --- |
| A on a folder | Open it |
| A on `..  ALL FOLDERS`, or Left | Back to the folders |
| A + Left, Right (in a folder) | The folder before, the next folder |
| A on a loop | Play it. If the track is stopped the loop is loaded (`LOADING`) and starts; if you stopped the track yourself, it is loaded and waits for START. If the track is playing, the loop is queued and takes over when the playing loop next comes round. |

A loop of the larger kind uses the memory of both loop tracks. It plays on
`A` only, and only while `B` has no loop (`TOO BIG FOR B: USE A`,
`TOO BIG WHILE B HAS A LOOP`, `NO ROOM: A'S LOOP TAKES IT`).

**PATTERNS.** 255 slots, shared by `A` and `B`. Slot `000 PLAIN` is the loop
with no pattern. An empty slot shows `--------`. A saved pattern is named
after its loop and its slot, for example `AMEN-003`, and keeps its loop, the
tempo, the steps and their effects, and the stutter's length and the
envelope's speed.

| Button | What it does |
| --- | --- |
| A on `000 PLAIN` | The loop plain |
| A on an empty slot | Save the track's pattern here (`EMPTY. A SAVES HERE`, then `SAVED` with the slot and name) |
| A on a saved pattern | Play it, with its loop and its tempo |
| A (hold) on any slot | Save here, over what the slot holds |
| START (hold) | Clear the slot |

**SONGS.** 64 songs. A song is a row of up to 32 parts; a part is a saved
pattern and the number of times it plays. A song plays on the track you
start it on and goes round until you end it.

| Button | What it does |
| --- | --- |
| A on a song | Play it from its first part |
| A on `--  NO SONG` | The song ends here; what is playing goes on |
| A (hold) on a song | Open its parts (`HOLD A FOR THE PARTS`) |
| START (hold) on a song | Clear it |

In a song's parts (`PARTS OF` and the song's number;
`A+<>:PATTERN A+UP/DN:TURNS`):

| Button | What it does |
| --- | --- |
| A on the last line, `END OF SONG`: `A ADDS` | Add a part: the first saved pattern, once. `SAVE A PATTERN FIRST` if there is none. |
| A + Left, Right | The part's pattern: the saved pattern before, the next. Past the first or last it becomes `SILENCE`, a part in which the loop is silent. |
| A + Up, Down | How many times the part plays, 1 to 16 (shown as `X02`) |
| A (press and let go) on a part | Play the song from this part |
| START (hold) | Delete the part |
| B | Back to `SONGS` |

Choosing a loop or a pattern by hand ends the song.

**SET.** Hold A and press Left or Right to change a line
(`A + LEFT/RIGHT CHANGES IT`).

| Line | What it sets |
| --- | --- |
| `BPM` | The tempo, 61 to 250 |
| `CLOCK` | Whose clock the program runs on. `CLK.OUT`: its own, sent out of MIDI OUT. `CLK.IN`: the clock that comes in at MIDI IN. `OFF`: its own, not sent. It can be changed only while everything is stopped (`STOP EVERYTHING FIRST`). Tap A on this line to test the clock through a cable (see "MIDI" below) |
| `NOTES OUT` | `ON`: the notes of the `SYN` track are sent out of MIDI OUT on channel 3, so another instrument can play along. `OFF` on a new cartridge. Changed only while everything is stopped |
| `LEVEL` | This track's level, 0 to 127 |
| `ECHO` | `ON`: this track always feeds the echo. `OFF`: only while X is held. `B` starts `ON`, `A` starts `OFF`. |
| `ECHO VOL` | How loud the echo is, 0 to 127 |
| `FEEDBACK` | How much of the echo goes round again, 0 to 127 |
| `CART MENU` | `HOLD A`: hold A alone for a second to go back to the cartridge's menu (`BACK TO THE CART'S MENU`). What has not been saved yet is saved first. |

### Adding your own loops

SUPER DRUM & BASS III makes a loop out of a WAV file by itself.

1. On a computer, copy your WAV files into a folder inside `/loops` on the
   card. Use one of the folders that are there, or make one of your own with
   a name of up to eight letters and digits, for example `/loops/MINE`.
2. In SUPER DRUM & BASS III, open that folder on the `LOOPS` tab. A WAV file
   is listed with the loops, in grey, with `WAV:A CONVERTS` after its name.
3. Stop everything with START, put the cursor on the file and press A.
4. `CONVERTING THE WAV` shows, with a count up to 32. It takes about ten
   seconds, and the pad does nothing meanwhile except B, which gives it up.
5. `CONVERTED: IT IS A LOOP NOW` shows and the loop loads, as when you
   press A on any loop.

The cartridge has written a file ending in `.LP` beside your WAV file. That
is the loop: from now on it is listed as a loop and loads at once. The WAV
file is not needed again and may be deleted.

What makes a good file:

- **Two bars, cut exactly.** The whole file is taken as the loop, two bars
  long, and goes round from its end to its beginning. A file that is not
  cut on the bar will not stay in time.
- **Mono or stereo, 8, 16 or 24 bits, any usual sample rate.** Stereo is
  mixed to mono.
- **Up to 8 seconds.** A longer file is refused. A file shorter than 1.92
  seconds is taken as one bar and played twice to make the two; shorter
  than 0.96 seconds, as half a bar played four times.
- **A name that is its own in its first eight characters.** Those eight are
  the loop's name. Of two files that begin alike, only one is listed.

Good to know:

- Like the loops that come with the cartridge, yours plays at whatever
  tempo is set, and its pitch goes up and down with the tempo. A file that
  lasts 2.76 seconds plays at its own speed at 174 BPM.
- The shorter the file, the brighter the loop: a file of 2.76 seconds is
  kept at about 16,000 samples a second, a file of 5.5 seconds at about
  8,000.
- Every loop is brought to the same loudness as the others.
- To make the loop again after changing the WAV file, delete its `.LP`
  file on a computer first.

| On the screen | Meaning |
| --- | --- |
| `STOP ALL (START) TO CONVERT` | Something is playing. Stop it with START, then press A on the file again. |
| `WAIT: A LOOP IS LOADING` | Press A again when the loop that is loading is in. |
| `NOT A WAV WE CAN READ` | The file is not a plain (uncompressed) WAV file. |
| `TOO LONG: A LOOP IS 2 BARS` | The file lasts more than 8 seconds. |
| `TOO SHORT FOR A LOOP` | The file lasts less than a quarter of a second. |
| `THAT WAV IS SILENT` | There is no sound in the file. |
| `ITS RATE IS TOO HIGH FOR US` | The file's sample rate is too high for its length. Save it at 48 kHz or lower. |
| `NOT CONVERTED` | You pressed B. Nothing was written. |
| `NOT CONVERTED: THE CLOCK RAN` | Something started playing meanwhile. Nothing was written. |
| `THE CARD WOULD NOT TAKE IT` | The loop could not be written to the card. Is the card full? |
| `NO MEMORY TO CONVERT IT` | Go back to the cartridge's menu, start the program again and try once more. |
| `A WAV: A ON IT IN ITS FOLDER` | You reached a WAV file another way. Put the cursor on it in its folder and press A. |

### The SYN track

The first line of its panel shows `S`, the sound, the key and scale, the
octave for new notes (`O+0`), the level, and `PLAY`, `STOP` or `NEW` (`NEW`:
the pattern is empty).

Under it is the grid: one bar of sixteen steps across, the eight notes of
the scale up the side. A note's color shows its octave. Beside the grid:
the pattern's number (`P01`, with `*` while it has changes that are not on
the card yet), the bar shown and the pattern's length in bars (`01/04`),
`NEW` or `VARIED` if the pattern was made by chance, `GATE`, `ROLL` or
`ECHO` while a button holds one of them, and the song and its part if a
song plays.

**On the grid** (lines `PAD:MOVE  A:NOTE  A+</>:LENGTH` and
`B:ERASE  X:ECHO  SELECT:MENU`):

| Button | What it does |
| --- | --- |
| Left, Right | Move along the steps, through every bar of the pattern and round |
| Up, Down | Move to a higher or lower note of the scale |
| A | Put a note under the cursor; you hear it. On a note that is already there, A takes it away. |
| A + Right, Left | The note under the cursor one step longer, shorter |
| B | Erase the note under the cursor |
| X (hold) | What plays goes into the echo |
| Y + Up, Down | The track's level |
| Y + Left, Right | The octave for new notes down, up (`O-1` to `O+2`). With the cursor on a note, that note moves to the octave. |
| Y + START | The `SYN` track alone starts or stops |

**With SELECT held** (lines `A:GATE B:ROLL Y:NEW X:VARY` and
`X HELD:UNDO UP/DN:BPM </>:PAT.`):

| Button | What it does |
| --- | --- |
| SELECT + A | `GATE`: the note falls away and comes back every sixteenth, for as long as held |
| SELECT + B | `ROLL`: the note is started again every thirty-second, for as long as held |
| SELECT + Left, Right | The pattern before, the next pattern (1 to 32) |
| SELECT + Up, Down | Tempo |
| SELECT + Y | A new pattern made by chance, in the key and scale: `A NEW PATTERN BY CHANCE`. Again for another. |
| SELECT + X | A variation made from the pattern's own notes: `PATTERN VARIED BY CHANCE`. Again for another. Keep X held a little longer to get the pattern back as it was drawn: `PATTERN AS IT WAS DRAWN`. |

If you change a pattern made by chance on the grid, what you hear becomes
the pattern.

**The SYN menu.** SELECT, pressed and let go, opens it; SELECT again or B
goes back to the grid. It has four pages: `PATTERNS`, `SONGS`, `SOUND`,
`SET`. `*` at the left marks the pattern, song or sound in use.

| Button | What it does |
| --- | --- |
| Up, Down | Move the cursor |
| Left, Right | The page before, the next page |
| A (press and let go) | Choose (see each page) |
| B, or SELECT | Back to the grid. In a song's parts, B goes back to the songs. |

`PATTERNS` (32). A line shows the number, the sound, the length, `RND` if it
was made by chance, and `*` at its end while it has changes that are not on
the card yet.

| Button | What it does |
| --- | --- |
| A | Choose this pattern. A song that is playing ends. |
| A (hold one second) | Copy the pattern in use to this slot: `PATTERN 01 COPIED TO 05` |
| START (hold one second) | Empty the pattern: `SYNTH PATTERN EMPTIED` |

`SONGS` (8). A song is up to 16 parts; a part is a pattern and the number of
times it plays.

| Button | What it does |
| --- | --- |
| A on a song | Play it (`EMPTY: HOLD A FOR ITS PARTS` if it has none) |
| A on `--  NO SONG` | The song ends; the pattern goes on |
| A (hold) on a song | Open its parts |
| START (hold) on a song | Empty it: `SONG EMPTIED` |

In a song's parts (`A+</>:PATTERN  A+UP/DN:TIMES`):

| Button | What it does |
| --- | --- |
| A on the last line, `END OF SONG`: `A ADDS` | Add a part: the pattern in use, once |
| A + Left, Right | The part's pattern |
| A + Up, Down | How many times it plays, 1 to 16 |
| A (press and let go) on a part | Play the song from this part |
| START (hold) | Take the part out: `PART TAKEN OUT` |

`SOUND`. Fourteen sounds: `SUB`, `REESE`, `ACID`, `WOBBLE`, `LEAD`, `PLUCK`,
`PULSE`, `PWM`, `ORGAN`, `BELL`, `CHOIR`, `STAB`, `HOOVER`, `DROP`. A picks
one, and the pattern in use keeps it.

`SET`. Hold A and press Left or Right to change a line.

| Line | What it sets |
| --- | --- |
| `LEVEL` | The track's level, 0 to 127 |
| `KEY` | The key, `A` to `G#`. `ATM` uses it too. |
| `SCALE` | `MINOR`, `MAJOR` or `PENTA` (pentatonic). `ATM` uses it too. |
| `BARS` | The length of the pattern in use, and of new ones: 1, 2, 4, 8 or 16 bars |
| `GRID` | `1/8`, `1/16`, `1/32` or `OFF`. It does not change the grid you draw on. |
| `TRACK` | `PLAYING` or `STOPPED`. A switches it. |

Notes are kept as steps of the scale, so changing `KEY` or `SCALE` changes
how every pattern sounds.

### The ATM track

The first line of its panel shows `ATM`, the kind of atmosphere, the key and
scale, the level, and `PLAY` or `STOP`.

Its pattern is a progression: sixteen steps, each a beat, half a bar or a
bar long. A step says which note of the scale the atmosphere moves to. It
stays there until the next step that has a note. You can change the
pattern while it plays: a change to the step that is sounding, or to the
note it is still holding from an earlier step, is heard right away; a note
put on a step further on is heard when the pattern gets there. Beside the grid:
`A STEP:` with its length, the step that is sounding (`05/16`), and `*`
while there are changes that are not on the card yet.

**On the grid** (lines `PAD:MOVE  A:NOTE  B:SILENCE` and
`SELECT:MENU  Y+START:ON/OFF`):

| Button | What it does |
| --- | --- |
| Left, Right | Move along the steps |
| Up, Down | Move to a higher or lower note of the scale |
| A | Put the cursor's note on this step. A again takes it off. |
| B | Make this step a silence. B again undoes it. |
| Y + Up, Down | The track's level |
| Y + START | The atmosphere starts or stops |
| SELECT + Y | `A NEW PROGRESSION BY CHANCE` |
| SELECT + X | `A NEW ATMOSPHERE BY CHANCE`: another kind, movement, depth and noise |
| SELECT + Up, Down | Tempo |

START starts the atmosphere along with everything else only after you have
started it here with Y + START (or `TRACK` in its menu) and not stopped it
here since.

**The ATM menu.** SELECT, pressed and let go, opens it; SELECT again or B
goes back to the grid (lines `UP/DOWN:ROW  LEFT/RIGHT:VALUE` and
`SELECT OR B:ITS PATTERN`). Up and Down choose the line, Left and Right
change it.

| Line | What it sets (Left, Right) |
| --- | --- |
| `TYPE` | `DRONE` (the note with its fifth and octave, low), `PAD` (a soft minor seventh chord), `CHOIR` (vowels, one into the next), `WIND` (noise whose pitch wanders), `SHIMMER` (single high bell notes) |
| `MOVEMENT` | How fast it drifts, 0 to 7 |
| `DEPTH` | How far it drifts, 0 to 7 |
| `NOISE` | How much noise lies under it, 0 to 7 |
| `LEVEL` | 0 to 127 |
| `A STEP IS` | `BEAT`, `HALF BAR` or `BAR` |
| `TRACK` | `PLAYING` or `STOPPED`. A switches it too. |

### MIDI

**The clock** is chosen on the `SET` tab, line `CLOCK`:

- `CLK.OUT` (as a new cartridge has it): the program runs on its own tempo
  and sends MIDI clock, with Start when the clock starts and Stop when it
  stops. Other gear set to follow a clock plays in time with it.
- `CLK.IN`: the program follows the clock that arrives at MIDI IN. Start and
  Stop from the sender start and stop everything, as START does, and the
  tempo on screen is the sender's. `BPM` cannot be set by hand
  (`THE TEMPO IS THE CLOCK'S`). START on the controller still works: what
  you start begins on the sender's next clock. A Continue message is taken
  as Start.
- `OFF`: its own tempo, and nothing is sent.

**The clock test.** Connect a cable from MIDI OUT to MIDI IN, stop
everything, go to `CLOCK` on the `SET` tab and tap A. For five seconds the
cartridge sends a clock and follows it itself (`TESTING: CLOCK OUT TO IN`),
then says how even both were, in microseconds (millionths of a second):
`CLOCK LOOP: OUT 6 US IN 2 US`. Single figures are normal. `NO CABLE FROM
MIDI OUT TO IN` means nothing came back: check the cable and both jacks.

**Channels.** Each track listens on its own MIDI channel:

| Channel | Track |
| --- | --- |
| 1 | Loop `A` |
| 2 | Loop `B` |
| 3 | `SYN` |
| 4 | `ATM` |
| 5 | Loops `A` and `B` together |
| 6 to 16 | Whichever of `A` and `B` was last in front |

**Notes on a loop's channel (1, 2, 5 and 6 to 16):**

- C2 to G4 (note numbers 36 to 67) play the 32 slices of the loop. While a
  key is held the loop runs on from that slice; when it is let go the loop
  is back in its place at the next step.
- The notes below C2 are the effects. Each one lasts for as long as its key
  is held, like holding the button:

| Note number | Effect |
| --- | --- |
| 12, 13, 14, 15 | Chop: Right, Left, Up, Down, as the Control Pad |
| 16 | Rush: the stutter climbs in pitch |
| 17 | The bar backwards |
| 18, 19 | Half time, double time |
| 20 | Freeze: the echo holds what it has and the loop is shut |
| 21 | Drop: the loop is shut and the echo rings on |
| 24 to 28 | Stutter, at each of its five sizes |
| 29 to 32 | Envelope, at each of its four speeds |
| 33 | Mute |
| 34 | Into the echo, as X |
| 35 | The riser |

  Stutter, envelope and mute played this way are recorded into a loop
  pattern when the recorder is running, as the buttons are. The others are
  not.

**Notes on channel 3 (`SYN`):** from note 24 up they play the track's sound.
A note that is not in the track's scale is moved to the nearest one that
is. While a key is held the pattern is silent, as when you play the pad.
Note 12 held is the gate, 13 held the roll, 14 a variation of the pattern,
15 a new pattern.

**Notes on channel 4 (`ATM`):** a note moves the atmosphere to that note of
the scale.

**Program change:**

| Channel | What it chooses |
| --- | --- |
| 1, 2, 5, 6 to 16 | The loop pattern in that slot (1 to 127); 0 is the plain loop with no pattern. `NO PATTERN IN THAT SLOT` if the slot is empty |
| 3 | The `SYN` pattern (0 to 31 for patterns 1 to 32) |
| 4 | The `ATM` sound (0 to 4) |

To choose **the loop itself**, send a bank select first and then the program
change: controller 0 = the folder (0 for the first, in the order of the
`LOOPS` tab), controller 32 = 0 for loops 1 to 128 of that folder and 1 for
129 to 256, then the program change = the loop. It is loaded and comes in at
the loop's next start, as when you pick it with the pad.

**Controllers:**

| Controller | On a loop's channel | On channel 3 | On channel 4 |
| --- | --- | --- | --- |
| 1 | The stutter's size (five steps over 0 to 127) | | |
| 7 | The track's level | The track's level | The track's level |
| 74 | The envelope's speed (four steps over 0 to 127) | | |
| 80 | The track on (64 and up) or off | The same | The same |
| 91 | Always into the echo (64 and up), or only while asked | The same | |
| 12, 13 | The echo's volume and its feedback, on any channel | | |
| 120, 123 | Lets go of everything MIDI is holding, on any channel | | |

**MIDI OUT** carries the clock (with `CLOCK` on `CLK.OUT`) and, with
`NOTES OUT` on, the notes of the `SYN` track on channel 3.

### Messages

| On the screen | Meaning |
| --- | --- |
| `NO FOLDERS OF LOOPS IN /LOOPS`, `NO CARD` | There is nothing to play. Check the card. |
| `LOADING` | The loop is on its way into sound memory. |
| `WAIT: THE OTHER IS LOADING` | One loop is loaded at a time. Try again in a moment. |
| `CANNOT OPEN THE LOOP`, `NOT A LOOP FILE` | The file could not be read or is not a loop. |
| `ITS LOOP IS NOT ON THE CARD` | A pattern's loop has been removed or renamed. |
| `NO MEMORY FOR IT` | See section 13. |
| `NO LOOP TO SAVE` | Load a loop before saving a pattern. |
| `NOTHING IN IT TO PLAY`, `THE SONG IS EMPTY`, `THE SONG IS FULL` | About the song you chose. |
| `NOTHING TO VARY: SELECT+Y NEW`, `NOTHING TO COPY HERE` | The `SYN` pattern is empty. |
| `NO CARD: NOT SAVED`, `THE CARD WOULD NOT SAVE IT` | Nothing was written. What is unsaved keeps its `*`. |
| `OLD SYNTH FILE PUT ASIDE` | `/breaks.syn` could not be read. It was kept under the name `/breaks.syn.old` (or `.ol2`, `.ol3` if that name was taken) and a new, empty file begun. The cartridge never writes over a file it has put aside. |
| `SYNTH FILE NOT READ: NOT SAVING` | `/breaks.syn` could not be read and could not be put aside (all three names may be taken). The file is left as it is; `SYN` and `ATM` changes are not saved in this session. |
| `COULD NOT LEAVE: USE RESET` | The program did not go back to the menu. Switch the console off and on. |

## 8. MIDI TOOLBOX

Three pages for checking a MIDI set-up, and a fourth that tests the
cartridge itself. The program makes no sound of its own.

| Button | What it does |
| --- | --- |
| SELECT | Next page: `MIDI MONITOR`, `CABLE TEST`, `PAD TO MIDI`, `BURN-IN TEST` (the heading shows `1/4` to `4/4`) |
| L + SELECT | The page before |
| START | Back to the menu |

Leaving a page ends every note that page has sounding.

### MIDI MONITOR

Shows what comes in at MIDI IN: the sixteen channel lamps, the last twelve
messages (the newest at the bottom), the keyboard, and a line with the tempo
of an incoming MIDI clock and the number of messages, for example
`CLOCK 120.0 BPM` and `1234 MSGS`, or `NO MIDI CLOCK`.

A message is shown as its bytes and in words: `90 3C 64  CH1  ON  C4  V100`.
`ON` and `OFF` are notes, `AT` is aftertouch on one key, `CC7=100` a
controller, `PROGRAM`, `PRESSURE` and `BEND` as named. Start, Continue and
Stop each get a line. A system exclusive message gets one line with its
length. Clock and active sensing are not listed.

Bottom line: `A:HOLD  B:CLEAR`

| Button | What it does |
| --- | --- |
| A | Hold the list still (`HOLD` shows in the heading); A again lets it go |
| B | Empty the list |

### CABLE TEST

Plays the scale of C (C4 to C5), one note every half second, out of MIDI OUT
and shows whether it went and whether it came back.

- `MIDI OUT`, the channel (`CH 01`) and the message just sent. Under it
  `OK  I/O BOARD SENT IT`, or `--  I/O BOARD DID NOT SEND`.
- `MIDI IN`: lamps, the last message heard and the keyboard.
- `LOOPBACK` (`CABLE OUT TO IN`): with one cable from the cartridge's MIDI
  OUT to its MIDI IN, `OK  IN HEARS OUT` says both jacks and the cable work.
  `--  IN DOES NOT HEAR OUT` shows when there is no such cable, or something
  is wrong.

Bottom line: `<>:CHANNEL  A:PAUSE`

| Button | What it does |
| --- | --- |
| Left, Right | The MIDI channel, from the next note |
| A | Pause (`PAUSED   PRESS A TO GO ON`), and go on |

To test an instrument instead, connect it to MIDI OUT and listen.

### PAD TO MIDI

The controller plays an instrument connected to MIDI OUT. The layout is that
of SUPER SOUND LAB's `PAD KEYS` page: X, Down, Up, Y, A, Right, Left, B are the
eight notes of a scale, and a cap lights while its note sounds. The page
also shows the channel, `KEY`, `OCT`, and the last message sent under
`MIDI OUT`.

Bottom line: `L:UP HALF  R:DOWN  L+R:SETUP`

| Button | What it does |
| --- | --- |
| X, Down, Up, Y, A, Right, Left, B | The eight notes |
| L held | Every note a half step higher |
| R held | Every note a half step lower |

With **L and R both held** (`LET GO OF L AND R TO PLAY`):

| Button with L + R held | What it does |
| --- | --- |
| Right, Left | Key up, down |
| Up, Down | Octave up, down, 1 to 7 |
| X or Y | Major or minor |
| A, B | MIDI channel up, down |

### BURN-IN TEST

Tests the cartridge by keeping every part of it busy for as long as you
leave it, and counts whatever goes wrong. It is for a new or repaired
cartridge, or one you suspect: leave it running for some hours, overnight
if you can, and read the result afterwards. Nothing you have saved is
touched.

Bottom line: `A:RUN/END X:RED TEST(B ENDS)`

| Button | What it does |
| --- | --- |
| A | Start a run; A again ends it |
| X | With no run on: the red test, described at the end of this section. B ends it |
| SELECT, START | Leave the page, which also ends a run |

For the MIDI jacks to be tested too, connect one cable from the
cartridge's MIDI OUT to its MIDI IN before you press A. Without it the page
says `NO CABLE` on that line and tests the rest.

While a run is on, the top line shows `RUNNING` and how long, and the next
`NO FAULTS SO FAR` or how many. Both are green while the run is clean and
red from the first fault on. The light on the cartridge does the same: a
slow green pulse, then red.

| Line | What is tested | How often |
| --- | --- | --- |
| `CART BUS READ` | The console reads the whole program off the cartridge and checks that it adds up | About once a second |
| `ROUND TRIP` | A byte goes from the console through both of the cartridge's boards and back | About sixty times a second |
| `BOARD LINK` | The two boards' own counts of anything lost between them or on the way from the console | Every five seconds |
| `CARD READ` | One of the programs on the card is read whole and compared with its first reading | Every five seconds |
| `CARD WRITE` | The result file is written, read back and compared | Once a minute |
| `MIDI LOOP` | Seven bytes leave MIDI OUT and must arrive at MIDI IN (they are not notes: an instrument ignores them) | Four times a second |
| `I/O BOARD` | The temperature inside one of the cartridge's chips, now and at its highest. Not a test: for your information. `I/O BOARD TEMP: NO READING` means that chip gives no usable figure, which is not a fault | Every five seconds |

Each line shows how many times its test went right and `OK`, or how many
times it went wrong (`3 BAD`). `FIRST FAULT` names the first test that went
wrong and how far into the run that was.

When a run has ended the page says `PASSED: NO FAULTS` or `FAILED` with the
number of faults, and why it ended:

| On screen | Meaning |
| --- | --- |
| `STOPPED WITH A` | You ended it |
| `THE PAGE WAS LEFT` | You ended it with SELECT or START |
| `THE CONSOLE WENT QUIET` | The console stopped answering the cartridge for five seconds. Counted as a fault |
| `THE CONSOLE RESTARTED` | The console was reset, or lost the program and started it again. Counted as a fault |

The result is also kept on the card, in the file `BURNIN.TXT` at the card's
top level, as plain text you can read on a computer. It is brought up to
date once a minute and when the run ends. So if the cartridge was switched
off, lost power or stopped in the middle of a run, the file still holds the
last minute's figures, and the next time you open this page it says
`LAST RUN NOT ENDED` with the time it had reached. After a run that ended
properly it says `LAST RUN`, its length, and `PASSED` or the number of
faults.

**The red test.** With no run on, X turns the whole screen red and has the
cartridge work the console's data lines as hard as they can be worked, which
no program does in ordinary use. It checks one thing: that the console goes
on accepting the cartridge under that load. A screen that stays red is the
pass; ten minutes is a fair test. If the screen goes black, the console has
shut the cartridge out: press RESET on the console to get the MIDI TOOLBOX
back. A cartridge that goes black in this test can do so in ordinary use
too, and needs repair. B ends the test, and the MIDI TOOLBOX starts again at
its first page. Nothing is counted or kept during this test, and the light
on the cartridge says nothing about it.

What a fault means: a single one in many hours can be a passing disturbance,
and is worth a second run. The same line going wrong again, a count that
keeps climbing, or a run that will not last the night points to the part
that line names. `CARD READ` and `CARD WRITE` faults are as often the card
as the cartridge: try another card. `MIDI LOOP` faults with the rest clean:
try another cable first.

## 9. Saving: what is kept, where and when

The cartridge has no battery. Everything is kept on the card, so nothing is
saved while there is no card.

### SUPER SOUND LAB

| What | Where | When |
| --- | --- | --- |
| Your setup: each channel's sound, volume, pan, echo switch and mode; the echo's settings; the tuning; the `PAD KEYS` key, scale, octave and channel; the `AUTO` time; the `VELOCITY CURVE` | `/synth.cfg` | Two seconds after the last change. While a note is sounding SUPER SOUND LAB waits, half a minute at most. Also when you leave with START. |
| Presets | `/presets` | When you save one |
| A sound's settings | The sound's own file | When you leave its settings with B or SELECT, or SUPER SOUND LAB with START |
| Which sounds are loaded | Each sound's own file | When you load or unload it |
| A sound saved on `GAME SOUNDS` | `/samples` | When you press X |
| What the `VISUALS` page shows: the view, which views have the figures, the savestate and the character | `/visuals.cfg` | When you have left the page and no note is sounding. Also when you leave with START. |

The setup comes back the next time SUPER SOUND LAB starts. To be sure a change is
on the card, go back to the menu with START before switching off.

### SUPER DRUM & BASS III

| What | Where | When |
| --- | --- | --- |
| Loop patterns and loop songs (tracks `A` and `B`) | `/breaks.sav` | At once, when you save, change or clear one |
| `SYN` patterns and songs; the `ATM` track's kind, settings and progression | `/breaks.syn` | **Only while the clock is stopped**, and when you leave the program by `CART MENU` |
| The `SET` tab's `CLOCK` and `NOTES OUT` | `/breaks.cfg` | At once, when you change one (which you can only while everything is stopped) |

- A `*` beside a `SYN` pattern's number (`P01*` by the grid, or at the end
  of its line in `PATTERNS`), and the `*` beside the `ATM` grid, mean:
  changed, and not on the card yet. Stop everything with START; the `*` goes
  out when the change has been written.
- **Before you switch the console off, stop the clock with START**, or leave
  by `CART MENU`. What you drew while the music was running is lost if the
  power goes first.
- `PAT 003*` on a loop track is a different mark. It means the loop pattern
  from slot 3 has been changed and the change is in no slot yet. Save it on
  the `PATTERNS` tab.
- Not kept: the tempo (except the tempo stored with each loop pattern), the
  levels of `A`, `B` and `SYN`, the echo's settings, and the `SYN` track's
  key and scale. After the console has been switched off they are back at
  174 BPM, level 100 for the loops and 65 for `SYN`, and `A` `MINOR`.

### MIDI TOOLBOX

| What | Where | When |
| --- | --- | --- |
| The result of a burn-in run | `/BURNIN.TXT`, plain text | When a run starts, once a minute while it is on, after a fault, and when it ends |

Its other three pages save nothing.

### SETTINGS

| What | Where | When |
| --- | --- | --- |
| `DEBUG FILE`, on or off | `/cart.cfg`, plain text | When you change it on the page |
| The cartridge's record, while `DEBUG FILE` is `ON` | `/DEBUG.TXT`, plain text, always 64 KB | A second and a half after every start, and after anything that should not happen |

With `DEBUG FILE` off, neither file is written, and a card that has never had
it on has neither.

## 10. Updating the firmware

New firmware comes as one file whose name ends in `.UPD`.

1. Copy the file to the **top folder** of the card (not into a folder).
2. Put the card in and switch the console on. Leave the menu on the screen.
3. The cartridge finds the file by itself and installs it. The line under
   `LINK`, `SD` and `ROMS` says `UPDATING - KEEP THE POWER ON`, and the list
   of programs is empty meanwhile. The cartridge restarts itself once or
   twice; the colored light goes through white and blue again, and the
   picture may stand still for some seconds with
   `UPDATING - KEEP THE POWER ON` near the bottom.
4. When the list of programs is back, the update is done. The status line
   says `UPDATED: FIRMWARE NO.` or `UPDATED: BUS CHIP NO.` with the new
   number for half a minute.

**Never switch the console off, press RESET or pull the cartridge while
`UPDATING` is on the screen.**

Good to know:

- The versions are at the right end of the line under the title, for example
  `Z14 A7`. The cartridge has two processors: `Z` is the number of the main
  firmware and `A` the number of the firmware that connects the cartridge to
  the console. `A?` means the second has not answered.
- A version is only ever replaced by a higher one. An older or equal file
  does nothing. There is no way back to an earlier version from the card.
- The file may stay on the card. If the card holds several, the one with the
  highest version is used.
- The cartridge looks for an update once, when it is switched on with the
  menu showing.

| On the screen | Meaning |
| --- | --- |
| `UPDATE FILE IS DAMAGED` | The file did not pass its check. Nothing was changed. Copy the file to the card again. |
| `UPDATE NOT INSTALLED` | The update could not be installed. The cartridge keeps the version it had. Switch off and on to try once more. After two tries with the same file the cartridge stops trying by itself. |

## 11. Connecting MIDI gear

- Connect the MIDI OUT of a keyboard, sequencer or computer interface to the
  cartridge's **MIDI IN**.
- Connect the cartridge's **MIDI OUT** to the MIDI IN of an instrument.
- The jacks are 3.5 mm TRS, wired as MIDI **Type A**: tip to pin 5, ring to
  pin 4 and sleeve to pin 2 of a 5-pin MIDI plug.
- Gear that has 3.5 mm Type A MIDI jacks itself connects with a 3.5 mm
  stereo (TRS) cable.
- Gear with 5-pin MIDI sockets needs a cable or adapter from 3.5 mm TRS
  Type A to 5-pin DIN, one for each jack you use. A Type B adapter is wired
  the other way round and does not work.

To check a connection, play a note and watch `MIDI IN` on the menu: the
channel's lamp lights and the message shows. The MIDI TOOLBOX lists more
(section 8), and its `CABLE TEST` page checks both jacks with one cable.

What each program does with MIDI:

| Program | MIDI IN | MIDI OUT |
| --- | --- | --- |
| Menu | Shows what arrives | Nothing |
| SUPER SOUND LAB | Plays it, on sixteen channels | The notes of the `PAD KEYS` page, and what arrives at MIDI IN if `MIDI THRU` is on |
| SUPER DRUM & BASS III | Notes play slices and effects, each track on its own channel; controllers and program changes; can follow a MIDI clock (section 7, "MIDI") | MIDI clock, Start and Stop; the `SYN` track's notes if `NOTES OUT` is on |
| MIDI TOOLBOX | Shows it (`MIDI MONITOR`) | The test scale (`CABLE TEST`), the controller's notes (`PAD TO MIDI`) |

## 12. Limits worth knowing

- **It does not run games.** A program is 32 KB at most.
- The menu lists **16 programs**, in the card's own order.
- The console's sound chip has **eight voices**. In SUPER SOUND LAB that is eight
  notes at a time; a drum that is ringing out makes way for a new one, and
  otherwise the oldest note.
- SUPER SOUND LAB lists: 100 entries (MIDI files, game music files and folders
  together).
- MIDI files: 100 KB, 24 tracks.
- SUPER SOUND LAB sounds: 49.8K of sound memory for everything loaded, 40 sounds
  loaded at once, 16,000 samples a sound.
- SUPER SOUND LAB presets: 20.
- SUPER SOUND LAB `VISUALS`: 24 savestates, 16 characters found in one, 16 sprites to
  a character; a figure for 32 notes at most.
- SUPER DRUM & BASS III: 8 folders of loops, 255 loops a folder, 900 in all;
  255 loop patterns and 64 loop songs; 32 `SYN` patterns of up to 16 bars
  and 8 `SYN` songs; tempo 61 to 250 BPM.
- A game music file takes the whole sound chip: nothing else sounds while it
  plays.
- The screen shows capital letters only.

## 13. Troubleshooting

### The red light

The colored light blinks red in groups. Count the blinks in one group.

| Blinks | What failed | What to do |
| --- | --- | --- |
| 1 | The cartridge's two processors are not talking to each other. | Switch off and on. If it stays, the cartridge has a fault. |
| 2 | The part of the cartridge that answers the console is not running. | The same. |
| 3 | The SD card: not in, not seated, not readable, or not formatted in a way the cartridge reads. | Switch off, take the card out and put it back. If that does not help, check the card in a computer and format it FAT32. The cartridge goes on trying while the menu shows; when it finds the card the list appears and the colored light goes back to normal. |
| 6 | The console is not running the cartridge's menu. | Press RESET on the console: the console can start before the cartridge is ready, at the first power-on after the cartridge went in or when it is switched off and on several times in a row. If the code comes back after a reset, switch off, take the cartridge out and put it back firmly, switch on. |
| 7 | The menu runs, but its answers do not get back to the cartridge. | The same. |

Four and five blinks are not used.

### The menu

| You see | What to do |
| --- | --- |
| `NO SD CARD`, `SD` lamp red | As for three red blinks. |
| `NO .SFC FILES IN /ROMS` | Check that the programs are in a folder called `roms` in the card's top folder, with names ending in `.sfc`, each 32 KB or less. |
| A program is on the card but not in the list | It is larger than 32 KB, hidden, its name begins with a dot, or there are already 16. |
| `LOAD FAILED` | The file could not be read or sent to the console. Try again. If it happens with one program only, copy that file to the card again. |
| `I/O BOARD NOT RESPONDING`, `LINK` lamp red | Switch off and on. If it stays, see one red blink. |
| The picture stands still and the colored light is green | Press RESET on the console. |

### SUPER SOUND LAB

| You see or hear | What to do |
| --- | --- |
| No sound, `SOUND` lamp red | Press START to go back to the menu and start SUPER SOUND LAB again, or press RESET. |
| Only the built-in sounds are there | The card was not read (menu: `SD` lamp), or the sounds are still loading (`LOADING SOUNDS`). |
| A note that does not stop | `VOICES` page, X. |
| A channel plays nothing from the keyboard | Its mode is `OFF`: `CHANNELS` page, X. |
| The channels are not what you want any more | `PRESETS` page: `FACTORY` is the setup a new cartridge starts with. A uses it. |
| `COULD NOT PLAY THAT FILE` | The file is not a MIDI or game music file the player can use, or a MIDI file is over 100 KB. |
| `NOT AN SPC FILE`, `NO SAMPLES FOUND IN IT`, `NOT A SOUND FONT WE CAN READ` | The file on `GAME SOUNDS` is not what its name says, or holds nothing usable. |
| `NOT ENOUGH MEMORY`, `NO MEMORY FREE FOR IT`, `NO MEMORY FREE TO PLAY IT` | The cartridge's working memory is short. Stop a song that is playing, or go back to the menu with START and start SUPER SOUND LAB again. |
| `NO ROOM: UNLOAD ONE FIRST`, `NO ROOM FOR` a name, `NO ROOM`, `NOT CONVERTED YET: NO ROOM`, a `*` after a channel's sound | The sound memory is full. Unload a sound you are not using on `MY SOUNDS` (X). |
| `CANNOT WRITE TO THE CARD`, `THE CARD DID NOT TAKE IT`, `CARD ERROR: ONLY UNTIL RESET` | The card refused a write. Check that it is not full or write-protected. |
| `NAMES OVER 60 LONG LEFT OUT` | Some files have names too long to list. Shorten them on a computer. |
| `RESET THE CONSOLE TO END IT` and the like | This game music file cannot be ended by the cartridge. Press RESET on the console. |

### SUPER DRUM & BASS III

| You see | What to do |
| --- | --- |
| `NO MEMORY FOR IT` | Switch the console off and on, and start the program first. |
| `NO CARD: NOT SAVED`, `THE CARD WOULD NOT SAVE IT` | Check the card. What is marked `*` is still unsaved. |
| `COULD NOT LEAVE: USE RESET` | Switch the console off and on to reach the menu. |
| A pattern says `ITS LOOP IS NOT ON THE CARD` | Put the loop back in its folder under its old name. |

### MIDI

| Problem | What to do |
| --- | --- |
| Nothing arrives at MIDI IN | Watch `MIDI IN` on the menu while you play. If no lamp lights: check the cable, its direction (the keyboard's OUT to the cartridge's IN) and the adapter. |
| Nothing leaves MIDI OUT | Run the MIDI TOOLBOX's `CABLE TEST` page. `OK  I/O BOARD SENT IT` with silence at the instrument points to the cable, the adapter or the instrument's channel. |
| Both jacks in doubt | Connect MIDI OUT to MIDI IN with one cable and read `LOOPBACK` on `CABLE TEST`. |


### Sending a fault report: the debug file

If you are asked for a fault report, or something keeps going wrong:

1. In the menu choose `SETTINGS` and set `DEBUG FILE` to `ON`.
2. Use the cartridge until the fault has happened again. If a program stops
   responding, leave the console on for ten seconds before you switch off:
   the cartridge needs that long to notice and write it down.
3. Switch off, put the card in a computer and send the file `DEBUG.TXT` from
   the card's top folder with your report.

From release 37 the file also says which program was running (a line when a
program starts, and when you leave it for the menu), and has a line when a
running program stops answering the cartridge or the cartridge itself stands
still for ten seconds or more.

If the cartridge does not get as far as the menu, the page cannot be reached.
Put the card in a computer and make a plain text file named `cart.cfg` in its
top folder, with the one line `DEBUG FILE = ON`. The cartridge then keeps the
record from its next start. Setting the line to `OFF`, or deleting the file,
switches it off again.

The file has no dates: the cartridge has no clock. Its lines carry the
seconds since power-on, and the starts are numbered.
