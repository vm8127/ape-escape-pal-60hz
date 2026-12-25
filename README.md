# Ape Escape (Europe) 60Hz patch for DuckStation

Runs the European version of Ape Escape (PS1, **SCES-01564**) at 60Hz, at the same speed as the US version, without speeding up the music.

The PAL version runs about 17% slower than the US one because most of the main game was never retuned for 50Hz. Simply forcing 60Hz fixes the speed but plays the music 20% too fast and breaks the timers. This patch fixes those too.

## What it changes

- Forces 60Hz timing and keeps the full PAL picture
- Keeps the music at its normal tempo
- Corrects the level timer, a 3-minute countdown and one timed sequence

See [CHANGES.md](CHANGES.md) for exactly what was changed and why.

## How to use it

1. Copy `SCES-01564.cht` into DuckStation's `patches` folder. On Windows that is usually `%LOCALAPPDATA%\DuckStation\patches`. Keep the filename.
2. Right-click the game, open **Properties > Patches** and tick **60 Hz**.
3. Leave **Frame Rate** on its default setting.
4. Start the game fresh, not from a save state.

Made with DuckStation 0.1.13282. Older versions may not support it.

## Saves

Memory card saves are 100% compatible with the unpatched game, in both directions. The patch doesn't touch the save system or the save format. Only best times look different, see below.

Save states are different: start the game fresh and load from the memory card instead of using a save state from before the patch.

## Known limits

- **Turn it off for the skiing and boxing minigames**, then reset the game. Those were properly retuned for 50Hz and run about 20% too fast with the patch on.
- Turning the patch on or off takes effect after the game is restarted or reset.
- Best times set at 50Hz look about 17% faster than they really were at 60Hz. Use a separate memory card if you care about old records.
- RetroAchievements hardcore mode blocks the patch.
- It has been played from the start through Cryptic Relics with no problems, but not over a full playthrough yet.
- It is only for SCES-01564, not the French, German, Italian or Spanish releases.

No game files are included. You need your own copy of the game and a PS1 BIOS.

## License

Free to use, share and change under the [MIT License](LICENSE). Please keep the credit and link back to https://github.com/vm8127/ape-escape-pal-60hz
