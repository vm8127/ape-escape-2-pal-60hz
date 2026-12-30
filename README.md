# Ape Escape 2 (Europe) 60Hz patch for PCSX2

Runs the UK version of Ape Escape 2 (PS2, **SCES-50885**) at 60Hz, at normal speed.

This game was properly converted for 50Hz: movement was made 20% faster per frame and timers shorter to match. Simply forcing 60Hz therefore makes everything about 20% too fast. This patch switches to 60Hz **and** undoes that conversion.

## What it changes

- 60Hz refresh and 60 frames per second, keeping the full PAL picture
- Movement, animations, timers and clocks run at normal speed
- Movies play at the right speed

The UK version's difficulty is kept. The US version was also rebalanced (for example, its monkeys see further), and that is not copied.

See [CHANGES.md](CHANGES.md) for what was changed and why.

## How to use it

1. Copy `SCES-50885_09B3AD4D.pnach` into PCSX2's `patches` folder. Keep the filename.
2. Right-click the game, open **Properties > Patches** and tick **60 Hz**.
3. Start the game fresh, not from a save state.

It can be used together with PCSX2's own widescreen patch.

## Known limits

- It has only been tested for a short time: the menus, the opening movies and the start of the first level. It has not been played through.
- Restart the game after turning it on or off. Don't use save states made without the patch.
- Jumps match the unpatched game closely but not exactly: a full jump is the same height, a short tap goes about 1% higher, and time in the air is within 0.03 seconds.
- Best times in Monkey Climber are saved in the same form as in the unpatched game, so they can be mixed. Best times saved with the first version of this patch were stored 20% too long; playing the level again replaces them.
- It is made for PCSX2 and is not expected to work on a real PS2.
- It is only for SCES-50885 (CRC 09B3AD4D), not the French, German, Italian or Spanish releases.

No game files are included. You need your own copy of the game and a PS2 BIOS.

## License

Free to use, share and change under the [MIT License](LICENSE). Please keep the credit and link back to https://github.com/vm8127/ape-escape-2-pal-60hz
