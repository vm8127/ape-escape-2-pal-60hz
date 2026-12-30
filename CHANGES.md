# What this patch changes, and why

The changes were found by comparing the program on the UK disc (SCES-50885) with the US disc (SLUS-20685), function by function. Each section below has a matching heading in the patch file.

## The problem

The game was written for 60 frames per second. For Europe, the code was changed to suit 50:

| | Original (60Hz) | UK code (50Hz) |
|---|---|---|
| Speeds per frame | x | x × 1.2 |
| Durations in frames | x | x × 50 / 60 |

At 60Hz both have to go back to x.

Two things need more than that to match the UK version in real time: the player's jump and the Monkey Climber clock. They are explained below.

## The changes

| Section in the patch | Words | What it does |
|---|---|---|
| Video | 19 | Asks for the NTSC refresh rate, then sets the GS `SMODE1` register back to PAL so PCSX2 keeps showing all 512 lines |
| Movies: no extra frame step | 1 | The UK code stepped one kind of movie an extra time every 5th refresh |
| Movies: 60Hz frame pacing | 10 | 30 fps movies use the normal pacing. The 25 fps logo and attract movies are held for one refresh in 12 |
| Clocks | 8 | 60 frames per second and 3,600 per minute, instead of 50 and 3,000 |
| Monkey Climber | 35 | See below |
| Player jump and fall | 16 | See below |
| Other timing | 14 | Animation events, "every 5th frame" effects and the scanline budget |
| Durations read from game data | 99 | `x * 50 / 60` becomes `x * 50 / 50`, which is exactly x |
| Durations in code | about 570 | Set to the US values |
| Speeds and rates | about 370 | Set to the US values, or × 1.2 becomes × 1 |

### Player jump and fall

The US values jump 5% higher and, when running, 12% further than the UK version. So these are worked out from the UK values: speeds are divided by 1.2 and gravity by 1.44 (1.2 × 1.2). The start speeds and the "let go early" range were then fitted, because 60 small steps per second give a slightly different curve than 50 larger ones.

### Monkey Climber

This minigame counts frames and shows the count divided by 60, even in the UK version, which only runs 50 per second. A shown 2:00 therefore lasts 2:24 there. The patch keeps that: the time limit is multiplied by 1.2 while playing, and the clock, the clear time and the saved best time are converted back to UK counts. The table of time limits and the memory card format are not changed.

New code is placed over a library function that nothing in the game was found to use (`0036E2D8`).

## What is not changed

- **Difficulty.** Many US settings differ for balance, not speed. In those cases the UK value stays.
- **Music.** Its tempo does not depend on the refresh rate.
- **The disc image.** The changes only exist in the emulator's memory.

## What was tested

Patched and unpatched copies were run side by side in PCSX2:

| Test | Original | Patched |
|---|---|---|
| Frames per second | 50 | 60 |
| Running speed (game units per second) | 78.0 | 78.0 |
| Long jump: height, time in the air | 13.94, 0.66 s | 13.94, 0.65 s |
| Short jump: height, time in the air | 10.75, 0.58 s | 10.89, 0.58 s |
| Double jump: height, time in the air | 25.9, 1.38 s | 26.2, 1.35 s |
| Running jump: distance | 37.4 | 38.1 |
| Falling 56 units | 0.56 s | 0.55 s |
| Monkey Climber: warning, from 180 counts before it | 3.59 s | 3.59 s |
| Monkey Climber: time up, from 60 counts before it | 1.20 s | 1.20 s |
| Monkey Climber: clear time shown and best time saved | 00'38"7, 2324 | 00'38"7, 2324 |
| Music tempo in the first level | 1.000 | 1.000 |
| Logo movie (25 fps) | 17.4 s | 17.4 s |
| First story movie (30 fps) | 42.8 s | 42.7 s |

For the Monkey Climber tests the counter was moved close to the limit, and the level was finished by moving the bananas, using a memory tool. One level was tested. Double jump height varies by about 1 unit with the moment of the second press.

Not tested yet: later levels, bosses, minigames, timed challenges and the ending.
