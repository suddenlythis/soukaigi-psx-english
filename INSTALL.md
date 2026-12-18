# Installing the Soukaigi English translation (v1.0)

The download contains only the changes to the game's disc images, not the game. You need your own
disc images of Soukaigi (Japan), all three discs, the Redump version.

## What you need

- The Redump version of **Soukaigi (Japan)** (product codes SLPS-01291, SLPS-01292 and SLPS-01293).
  Each disc is one `.cue` and one `.bin` file (a single data track).
- The files that get patched must be exactly:

  | Disc | File | Size | SHA-1 |
  |---|---|---|---|
  | 1 | `Soukaigi (Japan) (Disc 1).bin` | 679,408,128 bytes | `a91e843af29e08ed19ecfce26efd6c86f2c22e4e` |
  | 2 | `Soukaigi (Japan) (Disc 2).bin` | 666,627,360 bytes | `6d9a404eeaf29ca7fa034c39b8d214c19374c64b` |
  | 3 | `Soukaigi (Japan) (Disc 3).bin` | 653,684,304 bytes | `a0bc724808cab5a404f4fee4356f43aa42b9ce52` |

  Your files may have other names. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator, such as DuckStation.

## What is in the zip

| File | What it is |
|---|---|
| `Soukaigi-EN-v1.0-Disc1.xdelta` | The patch for disc 1 |
| `Soukaigi-EN-v1.0-Disc2.xdelta` | The patch for disc 2 |
| `Soukaigi-EN-v1.0-Disc3.xdelta` | The patch for disc 3 |
| `Soukaigi (English) (Disc 1).cue` | The cue sheet for the patched disc 1 |
| `Soukaigi (English) (Disc 2).cue` | The cue sheet for the patched disc 2 |
| `Soukaigi (English) (Disc 3).cue` | The cue sheet for the patched disc 3 |
| `Soukaigi (English).m3u` | The playlist of the three discs, for changing discs |
| `README.txt` | The release notes, with these steps |

## How to apply

Do this once for each disc.

### With Delta Patcher

1. Original file = your Japanese disc 1 `.bin`
2. XDelta patch = `Soukaigi-EN-v1.0-Disc1.xdelta`
3. Tick Backup original file in the settings, then Apply patch.
4. Rename the patched file to `Soukaigi (English) (Disc 1).bin`.
5. The same for disc 2 with `Soukaigi-EN-v1.0-Disc2.xdelta`, renamed to `Soukaigi (English) (Disc 2).bin`.
6. The same for disc 3 with `Soukaigi-EN-v1.0-Disc3.xdelta`, renamed to `Soukaigi (English) (Disc 3).bin`.

Put the three `.bin` files, the three `.cue` files and the `.m3u` from the zip in the same folder.

### With the command line

```
xdelta3 -d -s "Soukaigi (Japan) (Disc 1).bin" Soukaigi-EN-v1.0-Disc1.xdelta "Soukaigi (English) (Disc 1).bin"
xdelta3 -d -s "Soukaigi (Japan) (Disc 2).bin" Soukaigi-EN-v1.0-Disc2.xdelta "Soukaigi (English) (Disc 2).bin"
xdelta3 -d -s "Soukaigi (Japan) (Disc 3).bin" Soukaigi-EN-v1.0-Disc3.xdelta "Soukaigi (English) (Disc 3).bin"
```

Then put the three `.cue` files and the `.m3u` from the zip next to the results.

Open `Soukaigi (English).m3u` in your emulator.

### Check the result

| File | Size | SHA-1 after patching |
|---|---|---|
| `Soukaigi (English) (Disc 1).bin` | 679,408,128 bytes | `78d3ecc02f94ac3f4963b843119ef968b4212fbc` |
| `Soukaigi (English) (Disc 2).bin` | 666,627,360 bytes | `02154fd2a9498ff1da59ac897128300b4e3b7ef0` |
| `Soukaigi (English) (Disc 3).bin` | 653,684,304 bytes | `71e76f74e27082cf83d8d864dc5213278971d3d2` |

## After patching

Start a new game from disc 1. An emulator save state made on the Japanese game keeps the old program
and text in memory, so boot the game fresh instead. Saves on a memory card work, including those
made with the Japanese game, which keep their Japanese title until you save again.

**Changing discs.** The game asks for disc 2 and later for disc 3 as the story goes on. Open the
`.m3u`, and when the game shows the picture asking for the next disc, use your emulator's
change-disc command (in DuckStation, Switch to Next Disc). To carry on from a save later, start
from the disc it was made on and choose Continue.

**Controls.** Circle confirms and Cross cancels, as in the Japanese game. SELECT skips a movie.
