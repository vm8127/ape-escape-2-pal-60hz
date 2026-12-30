# What this patch changes, and why

The changes were found by comparing the program on the UK disc (SCES-50885) with the US disc (SLUS-20685), function by function. Each section below has a matching heading in the patch file.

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
| Other timing | 14 | Animation events, "every 5th frame" effects and the scanline budget |
| Durations read from game data | 99 | `x * 50 / 60` becomes `x * 50 / 50`, which is exactly x |
| Durations in code | about 570 | Set to the US values |
| Speeds and rates | about 370 | Set to the US values, or × 1.2 becomes × 1 |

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
| Jump, time in the air | 0.62 s | 0.61 s |
| Jump, height (game units) | 13.9 | 14.6 |
| Music tempo in the first level | 1.000 | 1.000 |
| Logo movie (25 fps) | 17.4 s | 17.4 s |
| First story movie (30 fps) | 42.8 s | 42.7 s |

All 78 player movement settings match the US version. Not tested yet: later levels, bosses, minigames, timed challenges and the ending.
