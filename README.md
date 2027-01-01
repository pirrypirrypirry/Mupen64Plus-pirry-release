# Mupen64Plus-pirry — Nintendo 64 for the R36S

A Nintendo 64 core for RetroArch, built and tuned for R36S-class handhelds
(RK3326: Cortex-A35 CPU, Mali-G31 GPU).

After the Saturn build I moved on to the N64. Same idea: don't just play with
settings, go into the emulator, find out on the device where the time goes,
and fix it there.

The N64 is a different kind of problem than the Saturn. One CPU, but a
graphics chip that does a lot of work per frame, and many games that already
struggled on the real console. On a Cortex-A35 at 1.5 GHz you have almost no
headroom, so every millisecond counts.

## The short version

- Graphics run through **GLideN64 on Vulkan** at **640×480**
- Every game has its own **CPU timing step**, measured on the device and built into the core
- Shader lists for more than 220 games, so there is much less stutter the first time a scene shows up
- Built with profile-guided optimisation from real gameplay
- One installer for the Tools menu, back to EmulationStation when it's done

## Why 640×480

The core this is based on draws at the N64's own resolution, mostly 320×240,
and scales it up without filtering. It is fast, but on the R36S screen it looks
blocky. I wanted 640 and I wanted it fast, so I didn't go back to 320 or 480
to buy speed, not even for the heavy games. All the speed had to come from the
emulation itself.

That was the hard part. At the start, 640 on Vulkan was slower than the old
320 renderer. Measured fairly at the same resolution, Vulkan was already ahead
(Star Wars Episode I: Battle for Naboo +37 % new frames, Pilotwings +14 %,
Banjo-Tooie +10 %), and from there it was a lot of small fixes until 640 was
playable across the board.

The picture fills the screen (RetroArch aspect "Full", GLideN64 stretch).

## The timing step ("CountPerOp")

This is the thing that took most of the time, so it gets its own section.

Mupen64Plus doesn't count the real cycles of the N64 CPU. It assumes that
every instruction takes a fixed number of cycles (the CountPerOp setting, I
call it the timing step). The next screen refresh comes after that count, so
the step decides how much game code runs per frame. It is the biggest single
knob for speed, and there is no value that works for every game:

- **Step too high:** the game gets less code per frame than on the real
  console. Less work for the handheld, but the game doesn't finish its picture
  in time and runs in slow motion inside, with fewer new frames than it could.
  Starshot at 2.0 draws 29.9 new frames per second, at 1.75 it draws 42.2.
- **Step too low:** the game gets more code per frame than the handheld can
  run in time. Speed and sound break down. Quake II at 1.0: speed drops to
  84 % and 8.5 % of the sound is missing. At 1.5: 100 % speed, 0.1 % missing.

Every game sits somewhere else. Banjo-Tooie and Vigilante 8 want around 1.0,
Conker, Gauntlet Legends and Perfect Dark around 2.0, GoldenEye wants more.

### First try: switching the step automatically while you play

My first idea was the obvious one: let the core watch the speed and change
the step on the fly. Go up when the game gets too slow, go back down when
there is room again. I spent a lot of time on that, and in the end it didn't
work, for three reasons:

- **It always switched too late.** To know that the game is too slow, it had
  to measure for a while (it looked at 3-second windows). By the time it
  switched, the hitch had already happened. In Battle for Naboo the hitches of
  100, 103 and 101 ms all came right *before* it switched up.
- **Switching often didn't help at all.** Many hitches don't come from the
  game code but from the emulator translating new code or uploading textures.
  The step can't do anything about that. Speed sometimes even got worse after
  switching up (65 % → 58 %).
- **It kept swinging back and forth.** Up, down, up again. Every change shows,
  in the picture and in the sound. In Banjo, Conker and Perfect Dark it
  was worse than just using a good fixed step.

So I threw the regulator out and went the slow way: one fixed step per game,
measured on the device. And I put the time into the real causes of the
hitches instead.

### What is left of the idea: two small turbos

Two things from that work did survive, because they only kick in where they
really help and switch back on their own:

- **Micro turbo:** when a game is busy computing but doesn't draw anything
  (typically while loading), the step is lowered until it draws again. That
  makes those pauses shorter: the loading gap in Armorines went from 877 ms
  to 485 ms.
- **Drop turbo:** when a game suddenly drops in the middle of play, the step
  is lowered for a moment and put back afterwards, after 10 seconds at the
  latest. Destruction Derby 64 gains 9 new frames per second; without it
  Perfect Dark loses 12 %.

Both are part of the release, there is nothing to switch on.

How a step gets picked:

1. Play the game once and record the inputs, together with a save state
2. Play that recording back at the current step and one step lower, twice each, in the same session
3. The lower step only wins if
   - the speed stays at 90 % or more (below that, the sound starts to drop out),
   - the sound is not worse,
   - the picture is **as smooth or smoother** in both pairs, not just more frames
     (more frames with more hitches is not better, I learned that the hard way
     with Perfect Dark and GoldenEye),
   - and it is actually better in both pairs, not just once

Steps go in quarters from 0.25 to 3.0. Most games end up at 1.5, quite a few
at 2.0. About 470 games have their own value.

The values are built into the core, so a fresh handheld gets them right away.
They are also written to `mupen64plus-pirry.ini` (see below), so you can
change one yourself if a game runs better for you on another step.

## What's in this build

**More than 250 games measured on the R36S, with recorded inputs and save states.**

- **Speed**
  - per-game timing step (see above)
  - micro turbo and drop turbo (see above): shorter loading pauses, fewer drops
    in busy scenes
  - less waiting between the emulation and the graphics thread (Quake II:
    28 → 49 new frames per second, longest hitch 615 → 54 ms)
  - many smaller Vulkan fixes: copies of frames that are never shown are
    skipped, fewer state changes, less GPU time per frame
  - profile-guided build trained on 74 games
- **Smooth from the first second**
  - shader lists for 226 games: shaders are built while the game loads, not
    in the middle of a level
  - the very first start after install is much better: Lode Runner 3-D went
    from 71 % to 99 % speed, and GoldenEye's worst hitch on a cold start went
    from almost 2 seconds to 142 ms
- **Graphics fixes**
  - Waialae Country Club: black screen fixed
  - Gauntlet Legends and Mario Golf: missing bars and textures after loading a save state fixed
  - Blast Corps (Europe): black screen on cold start fixed
  - no more crash when quitting a game
- **Controls**
  - left stick moves, right stick looks for Turok 1, 2 and 3, Turok: Rage
    Wars, Quake II, Armorines, Forsaken, Daikatana and Paper Mario
  - Chameleon Twist 1 and 2: no more hang at "Rumble Pak is malfunctioning"
- **No hidden settings**: everything is built in, no environment variables, the
  release build has no debug code in it

## Requirements

- R36S or another RK3326 handheld (R35S, K36 and similar clones)
- **RetroArch with the Vulkan video driver** (Settings → Drivers → Video =
  vulkan). Without Vulkan the core won't start and tells you so.
- Tested by me on **DavOS** (11152026). **dArkOSen** needs the 5.10 kernel and a
  RetroArch that was built with Vulkan; the kernel package alone is not enough.
  ArkOS is not tested yet. The installer checks this first and changes nothing
  if Vulkan is missing.
- **arkos4clone:** since 1.5.1 the installer also handles its SD card modes
  (see below). Not tested by me on a real arkos4clone device yet.

## New in 1.5.2

- **Drop turbo reworked:** smaller steps, and it learns how much CPU time each step costs.
  Games with heavy drops gain the most, for example Destruction Derby 64.
- **Mario Tennis:** smooth in the USA version too, about 90 % fewer picture copies
- **Zelda - Ocarina of Time:** no more white flicker or wrong colors in the pause menu
- **Vigilante 8** with two players: no more constant gaps in the sound
- **1080 Snowboarding:** no more thin vertical lines in the logos and on the title screen
- **RK3566 with dArkOS:** the system volume works now
- Save states from other N64 cores don't crash the game any more, they are ignored
- The installer checks first if Vulkan works, and removes old per-game core settings
- Faster build: 1.4 to 1.5.1 were compiled without the profile data by mistake
- **New uninstall script** for the Tools menu (added on January 2, the core is the same)

## How to install

**1. Download** [`Mupen64Plus-pirry-1.5.2.zip`](Mupen64Plus-pirry-1.5.2.zip)
from this repo.

**2. Unzip it into `roms/tools/`** on the card with your games. You get four files:

- `install_mupen64plus_pirry.sh`
- `mupen64plus-pirry-1.5.2.tgz` (the core and all settings, keep it next to the script)
- `uninstall_mupen64plus_pirry.sh`
- `mupen64plus-pirry-1.5.2-README.txt`

**3. Run it** on the handheld: **Tools → install_mupen64plus_pirry**.
Or from a terminal: `bash /roms/tools/install_mupen64plus_pirry.sh`

You see every step on the screen. When it's done, it goes back to
EmulationStation by itself. If something goes wrong, the error stays on
screen until you press **Start + Select**. A log is written next to the script
(`install_mupen64plus_pirry.log`).

**4. Play.** N64 games now start with Mupen64Plus-pirry. You don't have to pick it.

**Updating from an older version?** Just install over it, no uninstall needed.

**What the installer changes**

- copies the core to `~/.config/retroarch/cores/mupen64plus_pirry_libretro.so`
  (plus `.info`) and checks it after copying
- puts the settings into `~/.config/retroarch/config/Mupen64Plus-pirry/`
  (core config, per-game values, stick swap files)
- copies the shader lists (only those you don't have yet)
- turns on RetroArch core overrides (`auto_overrides_enable`), otherwise the
  Vulkan setting from the core config is ignored
- adds the core to the N64 entry in `es_systems.cfg` as the first emulator.
  On arkos4clone it also does that in `es_systems.cfg.sd1`, `.sd2` and
  `.dual`, because its EmulationStation copies one of those over
  `es_systems.cfg` on every start. 1.5 missed that, so the core was gone again
  right after the install.
- sets N64 to this core and to the `performance` governor in EmulationStation

Before it changes anything, everything is backed up to
`/home/ark/pirry-sicherung-<date>/`. Running the installer again is harmless.
An update replaces `mupen64plus-pirry.ini`. If you changed values yourself, your
old file is in that backup folder as `mupen64plus-pirry.ini.alt`.

**Uninstall:** run **Tools → uninstall_mupen64plus_pirry**. It removes the core and
its settings and brings back the N64 settings from before the first install.
ROMs, saves and all other settings stay as they are.

To undo only the last install or update, use the script in its backup folder:

```bash
bash /home/ark/pirry-sicherung-<date>/rueckbau.sh /home/ark/pirry-sicherung-<date>
```

## Per-game values

`~/.config/retroarch/config/Mupen64Plus-pirry/mupen64plus-pirry.ini` holds the
timing step of every tuned game. It is read at every start and wins over the
built-in table. The core never writes to it.

- change a value, restart the game
- delete a line to go back to the built-in value
- `Pow2CpoViertel` is the step in quarters: `4` = 1.0, `6` = 1.5, `8` = 2.0

## Core options

In the Quick Menu under Core Options:

| Option | Default | What it does |
|---|---|---|
| **Frame Display** | Off | Small status line with new frames per second, frame gap and speed. This is what I measure with. |
| **Diagnostic Log** | Off | Game settings and one line per second in the RetroArch log, for bug reports. Also turn on Settings → Logging → Logging Verbosity and Log to File. |

> **About RetroArch's FPS counter:** it counts how often the screen is
> updated, not how many new pictures the game draws. With this core it shows
> 30–40 even when the game runs at full speed. Use **Frame Display** if you
> want real numbers.

## Test setup

All testing was done in **performance mode**: CPU at 1512 MHz, GPU at 600 MHz.

What I look at for every game:

- **new frames per second**: pictures the game really draws (a 30 fps game tops out at 30, many N64 games run at 20 or 25)
- **frame gap**: the longest pause between two new pictures, and how many seconds have a pause over 100 ms
- **speed**: how close to real N64 speed the game runs, measured in short windows so loading screens don't count
- **sound**: how much of the sound is missing

Every comparison is done twice in the same session, because the handheld
getting warmer changes the result by up to 4 %, which is more than most fixes
bring.

When the handheld gets really hot (around 80 °C), it lowers its own clock and
games get slower. Some handhelds run warmer than others.

## Known limitations

- **Perfect Dark** and **GoldenEye** run, but still drop a bit in busy scenes. I'm
  still working on them.
- **Beetle Adventure Racing** (USA) can drop for a moment, with a short gap in
  the sound. **Madden NFL 2002** has a few short hitches. Both are on my list.
- Some hitches are in the game itself and were there on the real console too
  (Brunswick Bowling).
- ISS 64 draws shadows as squares.
- Not every game has been tested. If one gives you trouble, open an issue with
  the game name, the region and what happens.

## Still in progress

I'm still at it: more speed, the heavy Rare games, more games tested. New
builds will follow. Feedback and game reports are welcome.

## Source code

The source code of the core, with build instructions:
https://github.com/pirrypirrypirry/Mupen64Plus-pirry

## License and credits

Mupen64Plus-pirry is licensed under the **GNU General Public License v2**.

It is based on:

- **mupen64plus-pow2** by beebono, and the Mupen64Plus team before that
- **GLideN64** by gonetz and contributors
- the Vulkan layer from **parallel-n64** (libretro)

All credit for the original emulator and plugins goes to them.
