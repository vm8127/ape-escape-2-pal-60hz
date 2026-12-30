# Ape Escape 2 (Europe) 60Hz patch for PCSX2

Runs the UK version of Ape Escape 2 (PS2, **SCES-50885**) at 60Hz, at the speed of the original Japanese version.

This game was properly converted for 50Hz: movement was made 20% faster per frame and timers shorter to match. Simply forcing 60Hz therefore makes everything about 20% too fast. This patch switches to 60Hz **and** undoes that conversion.

## What it changes

- 60Hz refresh and 60 frames per second, keeping the full PAL picture
- Movement, animations, timers and clocks run at normal speed
- Movies play at the right speed
- The jump, the Stun Club spin and the Monkey Climber time limits match the original Japanese version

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
- Jumps go about 5% higher, and running jumps about 11% further, than in the unpatched game. This is kept on purpose: it is the original Japanese (60Hz) jump.
- The Stun Club spins about 9% faster than in the unpatched game. This is also the original speed.
- The Monkey Climber clock runs 20% faster than in the unpatched game, because it now shows real seconds. Best times stay readable both ways, but times from the unpatched game were made with that slower clock.
- It is made for PCSX2 and is not expected to work on a real PS2.
- It is only for SCES-50885 (CRC 09B3AD4D), not the French, German, Italian or Spanish releases.

No game files are included. You need your own copy of the game and a PS2 BIOS.

## License

Free to use, share and change under the [MIT License](LICENSE). Please keep the credit and link back to https://github.com/vm8127/ape-escape-2-pal-60hz
