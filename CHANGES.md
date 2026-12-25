# What this patch changes, and why

This explains every change in `SCES-01564.cht`. The changes were found by comparing the code on the European disc (SCES-01564) with the US disc (SCUS-94423).

## The problem

The main game counts time in screen refreshes. It draws one game frame every two refreshes, on both versions:

| | Refreshes per second | Game frames per second |
|---|---|---|
| US | 60 | 30 |
| Europe | 50 | 25 |

Movement and animation are tied to those frames, and no gameplay speeds were found to have been adjusted for Europe. So the European version plays about 17% slower.

Forcing 60Hz fixes the speed. But a few things **were** adjusted for 50Hz, and those go wrong at 60Hz. The patch sets them right.

## Summary

| # | What | Before | After |
|---|---|---|---|
| 1 | Screen refresh | 50Hz | 60Hz |
| 2 | Music driver | Expects 50 ticks per second | Expects 60 |
| 3 | Level timer display | 50 ticks = 1 second | 60 ticks = 1 second |
| 4 | Level timer limit | 299,999 ticks | 359,999 ticks |
| 5 | 3-minute countdown | 9,000 ticks | 10,800 ticks |
| 6 | One timed sequence | 620 ticks per step | 744 ticks per step |

## The changes in detail

All code addresses are in PS1 memory. "Before" and "After" are 32-bit instruction words unless noted.

### 1. Screen refresh: 50Hz to 60Hz

`OverrideVideoTiming = NTSC`

This is a DuckStation setting, not a change to the game. The game still believes it is in PAL mode, so it keeps drawing its full 256-line picture. Switching the game itself to NTSC mode would cut off part of the picture.

### 2. Music tempo

```
D0086118 88E0
800F76BE 003C
```

The music driver moves forward once per refresh. The European version tells it to expect 50 per second, so at 60Hz the music would play 20% too fast. This keeps the value at 60 (`3C` in hex).

The first line is a safety check that the main game is loaded. Voices and cutscene audio are streamed from the disc at a fixed rate, so they need no change.

### 3. Level timer display

The timer is stored as a number of ticks. The European code divides by 50 to get seconds and by 3,000 to get minutes. At 60Hz those have to be 60 and 3,600, or the clock runs 20% fast.

The PS1 is slow at dividing, so the game multiplies by a special number instead. That is why the new values look odd.

| Address | Before | After | Purpose |
|---|---|---|---|
| `8005F9C4` | `3C050576` | `3C05048D` | Minutes: divide by 3,600, first half |
| `8005F9C8` | `34A519F1` | `34A5159F` | Minutes: second half |
| `8005F9D4` | `3C0251EB` | `3C024444` | Seconds: divide by 60, first half |
| `8005F9D8` | `3442851F` | `34424445` | Seconds: second half |
| `8005FA50` | `000E1040` | `000E1100` | Seconds x 60 instead of x 50 |
| `8005FA54` | `004E1021` | `004E1023` | Same calculation |
| `8005FA58` | `000210C0` | `00021080` | Same calculation |
| `8005FA5C` | `004E1021` | `00000000` | No longer needed |
| `8005FA60` | `00021040` | `00000000` | No longer needed |
| `8005FAEC` | `00162040` | `0800A06C` | Jump to the new hundredths code |

**Hundredths of a second.** At 50Hz the game only had to double the leftover ticks. At 60Hz it takes a longer calculation, which doesn't fit in the same space. The new code goes over two small library functions that nothing in the game was found to use:

| Address | Before | After |
|---|---|---|
| `800281B0` | `3C02800A` | `3C02AEEE` |
| `800281B4` | `8C4271F0` | `3442EEEF` |
| `800281B8` | `3C01800A` | `02C20019` |
| `800281BC` | `03E00008` | `00002010` |
| `800281C0` | `AC2471F0` | `08017EBC` |
| `800281C4` | `3C02800A` | `00962021` |

It works out `ticks + ticks x 41 / 60`, which gives the same result as the US version, then jumps back.

### 4. Level timer limit

The timer stops just under 100 minutes. That is 299,999 ticks at 50Hz but 359,999 at 60Hz. Without this it would stop at about 83 minutes.

| Address | Before | After |
|---|---|---|
| `8005CF70` | `3C040004` | `3C040005` |
| `8005CF88` | `348493DF` | `34847E3F` |

### 5. 3-minute countdown

One of the game's separately loaded sections has a 3-minute countdown. Without this change it would run out after 2 minutes 30 seconds. The first line sets the length, and the others correct the display in the same way as the level timer.

| Address | Before | After | Purpose |
|---|---|---|---|
| `8013758C` | `24022328` | `24022A30` | 9,000 to 10,800 ticks |
| `8013CC74` | `3C020576` | `3C02048D` | Minutes, first half |
| `8013CC78` | `344219F1` | `3442159F` | Minutes, second half |
| `8013CCF4` | `3C0251EB` | `3C024444` | Seconds, first half |
| `8013CCF8` | `3442851F` | `34424445` | Seconds, second half |

### 6. Timed sequence

Another separately loaded section moves through a series of steps on a fixed timer. Each step lasted 12.4 seconds at 50Hz. This keeps it at 12.4 seconds at 60Hz. The US version uses a different length (824 ticks, about 13.7 seconds), so the European timing was kept instead of copying it.

| Address | Before | After |
|---|---|---|
| `80136914` | `2402026C` | `240202E8` |

## The restart setting

`RequiresRestart = true` is another DuckStation setting. It makes DuckStation wait for a restart or reset before turning the patch on or off, so the game never switches speed halfway through.

## Safety checks

Lines starting with `AA` compare the game's memory with the original values first, and write nothing if they don't match. A few lines in the patch file have the same value on both sides. Those change nothing and only make that check stricter.

Your disc image is never modified. The changes only exist in the emulator's memory while the game runs.

## What was tested

- The new level timer code was run in a CPU emulator against the US version's code. All 19,210 test values gave the same digits.
- The countdown maths was checked for every value from 0 to 10,800.
- Each original value was checked against the European disc, and each matches in one place only.
- The patch has been played from the start through Cryptic Relics with no problems. The rest of the game has not been played with it yet. The countdown and the timed sequence have not been checked in the game yet.

## What is not changed

- **Skiing and boxing minigames.** These were properly retuned for 50Hz, with dozens of adjusted values, so they run about 20% too fast with the patch on. Turn it off for them.
- **One section with timed screens.** Its display times are not adjusted, so those screens should pass about 17% sooner.
