# blood-doom

Doom, in the Blood language.

This is a Doom engine that reads the retail **Doom II** IWAD and plays it in
the terminal. It draws the world the way Doom does, by walking the map's BSP
tree, and plays by Doom's rules: 35 tics a second, with the original's
monsters, weapons, doors, lifts, crushers, switches, teleporters, sounds and
music.

![the view from MAP01](screenshot.png)

## Running it

You need your own `doom2.wad`, from a copy of Doom II; it is not included here.
Put it in `assets/` and run the game from this folder:

```sh
blood run
```

If you keep the IWAD somewhere else, point the game at it:

```sh
DOOM2_WAD=/path/to/doom2.wad blood run
```

The game asks the terminal what it can do and uses the best of it:

- In a terminal with the kitty graphics protocol, such as kitty or Ghostty,
  it shows every pixel. Anywhere else it draws with half blocks.
- In a terminal with the kitty keyboard protocol it knows when a key is let
  go, so you can run, turn and shoot at once. Anywhere else it has to guess
  from the key repeats.

These settings go in the environment:

| Setting | What it does |
| --- | --- |
| `MAP=MAP07` | start on a map, without the title page |
| `PWAD=assets/blood.wad` | lay an add-on WAD over the game |
| `SKILL=4` | the skill, from 1 to 5 |
| `SCALE=2` | how fine the picture is, from 1 (200 rows) to 6 (1200 rows) |
| `MOUSE=1.5` | how quickly the mouse turns you; `0` leaves the mouse alone |
| `VOLUME=0.5` | how loud the sounds are, from 0 to 2 |
| `MUSIC=0.5` | how loud the music is, from 0 to 2 |
| `GAMMA=2` | how bright the picture is, from 0 to 4 |
| `DOOM_SCREEN=blocks` | half blocks, whatever the terminal can do; `direct` sends pixels without shared memory |

Three diagnostics come with it:

```sh
DEMO=1 blood run      # let the game play itself for a minute, and print how it went
KEYPROBE=1 blood run  # say what the terminal can do, and name three keys
PICTURE=1 blood run > view.ppm   # write one frame as a picture file
```

`PICTURE_X`, `PICTURE_Y` and `PICTURE_ANGLE` say where to stand and which way
to look, `PICTURE_TICS` lets the game play itself first, and `PICTURE_MAP=0.2`
shows the automap.

## Controls

| Key | What it does |
| --- | --- |
| `W` `S` | walk forward and back |
| `A` `D` | step left and right |
| Left, Right | turn |
| Up, Down | look up and down |
| `Shift` | run (hold) |
| `Space` or `Ctrl` | fire |
| `E` or `Enter` | use: open a door, push a switch |
| `1` … `7` | choose a weapon; `1` and `3` change between two |
| `Tab` | the automap; `[` and `]` zoom |
| `-` `=` | darker and brighter |
| `Z` | always run, on and off |
| `M` | all sound off and on |
| `B` | only the music off and on |
| `P` | pause |
| `R` | restart the level |
| `Esc` | quit |

The mouse works too:

| Mouse | What it does |
| --- | --- |
| move | turn, and look up and down |
| hold at the left or right edge | keep turning |
| left button | fire |
| right button | use |
| wheel | change weapon, or zoom the automap |

A terminal cannot hold on to the pointer, which is why the edges keep you
turning. Many terminals, kitty among them, keep `Shift` and a click for
selecting text, so use `Z` to run and shoot with the mouse.

## Blood on Blood

An engine written in Blood ought to play `BLOOD.WAD`, so it does:

```sh
PWAD=assets/blood.wad blood run
```

![the red canyon in BLOOD.WAD](blood-on-blood.png)

`BLOOD.WAD` is a Doom II level that Whillie made in 1996, from the
[idgames archive](https://mirrors.lug.mtu.edu/idgames/levels/doom2/a-c/blood.txt).
It takes the place of MAP01 and has 145 monsters on the default skill. Its
author's note is in `assets/blood.txt`, and has to go wherever the WAD goes. The
WAD also replaces 65 of Doom's sounds, many of them with film clips, and two of
its songs.

It is not Monolith's *Blood*: that game runs on the Build engine and has no WAD.

`PWAD` takes other Doom II add-ons too. They can replace maps, sounds, textures, flats
and sprites, but new flats and sprites with names Doom II does not have are not
picked up.

## Sound

The game mixes its own sound, 16 at once, each from where it happened. Blood
has no way to the speakers of its own, so the game hands the result to the
first of these that works: `pw-cat` (PipeWire), `pacat` (PulseAudio) or `aplay`
(ALSA). Without any of them it plays in silence.

Doom's songs are lists of notes, which it played on the FM chip of an AdLib or
a Sound Blaster card. The game does the same: `fm.blood` is an OPL2 chip in
software, set up for each instrument from the WAD's own `GENMIDI`. It has 18
voices, as many as a Sound Blaster 16, where the OPL2 had 9. Songs have to be in
Doom's MUS format; an add-on WAD with MIDI songs plays without them.

## Cheat codes

Type the letters; they work in either case, and any other key in between
breaks the code, exactly as in Doom.

| Code | What it does |
| --- | --- |
| `IDDQD` | god mode, on and off |
| `IDKFA` | every weapon, every key, full health and armour |
| `IDBEHOLD` | every weapon and every key |
| `IDDAVI` | every key |
| `IDAMMO` | full ammunition |
| `IDBFG` | the BFG 9000 |
| `IDCHOPPER`, `IDSPIS` | the chainsaw |
| `IDKILL` | kill every monster |
| `NOMONST` | monsters off and on |
| `NOTARGET` | monsters ignore you |
| `IDFRAME` | change the light level |
| `IDCLIP` | walk through walls |
| `IDMYPOS` | show where you are |
| `IDRAND` | full ammunition |

## The WAD

`assets/doom2.wad` is the retail Doom II IWAD, which you have to supply: the
game is still sold, so it is not in this repository. The engine was written
against version 1.9, 14,604,584 bytes, md5 `25e1459ca71d321525f84628f45ca8cd`.

## The code

| File | What is in it |
| --- | --- |
| `wad.blood` | the WAD directory: lumps, names, offsets |
| `assets.blood` | palettes, light maps, textures, flats, sprites and animations |
| `level.blood` | the map: lines, sectors, things, and the BSP tree over them |
| `render.blood` | the BSP renderer: walls, floors, skies, see-through walls, sprites |
| `view.blood` | the weapon, status bar, automap, title, intermission and melt |
| `physics.blood` | what blocks a step, a shot and a line of sight |
| `specials.blood` | doors, lifts, floors, crushers, stairs, lights, teleporters, exits |
| `things.blood` | items and decorations, and the animation scripts |
| `monsters.blood` | the monsters' and missiles' numbers |
| `ai.blood` | what monsters and missiles do |
| `weapons.blood` | what the player's weapons do |
| `game.blood` | the player, pickups and cheats, and the tic that runs it all |
| `sound.blood` | what makes a noise, and mixing the WAD's sounds |
| `music.blood` | reading the songs and playing their notes |
| `fm.blood` | the sound chip that plays the music |
| `mouse.blood` | turning, looking and shooting with the mouse |
| `term.blood` | the terminal: what it can do, its keys and its pictures |
| `demo.blood` | the player that plays by itself |
| `main.blood` | the game loop |
| `doom_tests.blood` | the tests |

## Tests

```sh
blood test
```

Most of them read `assets/doom2.wad`.

They check, among other things, that every view of every map's start fills the
screen, that every line special and thing in the 32 maps is known, that no
solid wall of MAP01 can be walked through, and that all 32 maps can be played.

## Notes and limits

There are no saved games and no demo playback. The Icon of Sin can be
killed but throws no cubes, and sight is checked against every line rather than
with the REJECT table. Positions are floating point, not Doom's fixed point, so
original demos would not stay in step.
