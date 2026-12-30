# What this patch changes, and why

The changes were found by comparing the program on the UK disc (SCES-50885) with the US disc (SLUS-20685), function by function. The results were then checked against the original Japanese disc (SCPS-15025). Each section below has a matching heading in the patch file.

## The problem

The game was written for 60 frames per second. For Europe, the code was changed to suit 50:

| | Original (60Hz) | UK code (50Hz) |
|---|---|---|
| Speeds per frame | x | x × 1.2 |
| Durations in frames | x | x × 50 / 60 |

At 60Hz both have to go back to x.

## The changes

| Section in the patch | Words | What it does |
|---|---|---|
| Video | 19 | Asks for the NTSC refresh rate, then sets the GS `SMODE1` register back to PAL so PCSX2 keeps showing all 512 lines |
| Movies: no extra frame step | 1 | The UK code stepped one kind of movie an extra time every 5th refresh |
| Movies: 60Hz frame pacing | 10 | 30 fps movies use the normal pacing. The 25 fps logo and attract movies are held for one refresh in 12 |
| Clocks | 8 | 60 frames per second and 3,600 per minute, instead of 50 and 3,000 |
| Monkey Climber | 9 | Time limits, see below |
| Other timing | 14 | Animation events, "every 5th frame" effects and the scanline budget |
| Durations read from game data | 99 | `x * 50 / 60` becomes `x * 50 / 50`, which is exactly x |
| Durations in code | about 570 | Set back to the 60Hz values |
| Speeds and rates | about 370 | Set back to the 60Hz values, or × 1.2 becomes × 1 |

### How a value was chosen

1. If Japan and the US agree and only the UK differs, the UK value is treated as a side effect of the 50Hz conversion and the Japanese value is used.
2. If the UK and Japan agree, that value stays. Changes that only the US version has are left out.

665 of the values taken from the US program were compared with the Japanese one and are identical there. The few that differ, mostly display times changed for both Western versions, follow the UK version converted to 60Hz.

### Jump

The UK jump is about 5% lower than the one in the Japanese and US versions. The patch uses the original jump.

### Stun Club spin

Rotating the right stick with the Stun Club makes the player spin. Only the UK version multiplies the turning angle by an extra 1.1, probably as a partial 50Hz correction. Left in, the spin would be 10% too fast at 60Hz.

| Address | UK | Patched | Japan and US |
|---|---|---|---|
| `005326F8` | 1.1 | 1.0 | no extra factor |

### Monkey Climber time limits

Nine levels have a shorter time limit in the UK version, while the Japanese and US versions agree with each other. They are set to the Japanese values.

| Address | UK | Japan and US |
|---|---|---|
| `0048EC14` | 9,700 | 10,200 |
| `0048EC34` | 8,700 | 9,000 |
| `0048EC54` | 8,200 | 8,400 |
| `0048EC74` | 600 | 720 |
| `0048EC94` | 2,000 | 2,400 |
| `0048ECD4` | 5,100 | 5,400 |
| `0048ECF4` | 8,700 | 9,000 |
| `0048ED74` | 8,700 | 9,000 |
| `0048EDB4` | 12,300 | 12,600 |

The game divides these by 60 to show seconds, in every version.

### New code

New code is placed over a library function that nothing in the game was found to use (`0036E2D8`).

## What is not changed

- **Difficulty.** Many US settings differ for balance, not speed. In those cases the UK value stays, and Japan has the same one where it was checked.
- **Music.** Its tempo does not depend on the refresh rate.
- **The disc image.** The changes only exist in the emulator's memory.

## What was tested

Patched and unpatched copies were run side by side in PCSX2:

| Test | Original | Patched |
|---|---|---|
| Frames per second | 50 | 60 |
| Running speed (game units per second) | 78.0 | 78.0 |
| Long jump: height, time in the air | 13.94, 0.66 s | 14.63, 0.62 s |
| Short jump: height, time in the air | 10.75, 0.58 s | 11.76, 0.57 s |
| Running jump: distance | 37.4 | 41.7 |
| Stun Club spin, top turning speed | 27.5° per frame, 1,375° per second | 25° per frame, 1,500° per second |
| Monkey Climber, level with the 600 / 720 limit: clock at time up | 10.00 | 12.00 |
| Music tempo in the first level | 1.000 | 1.000 |
| Logo movie (25 fps) | 17.4 s | 17.4 s |
| First story movie (30 fps) | 42.8 s | 42.7 s |

The player movement settings match the Japanese and US versions. The Stun Club was given to the player with a memory tool. Its patched speed is what the Japanese code works out to at 60Hz. The Monkey Climber test was started with a memory tool, and only that one changed limit was played out. Not tested yet: later levels, bosses, minigames, timed challenges and the ending.
