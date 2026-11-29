# Installing the White Diamond English translation (v1.0)

The download contains only the changes to the game's disc image, not the game. You need your
own disc image of White Diamond (Japan), the Redump version.

## What you need

- The [Redump](http://redump.org/disc/45918/) version of **White Diamond (Japan)** (product code SLPS-02352): one `.cue`
  and one `.bin`. The disc has a single data track.
- The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `White Diamond (Japan).bin` | 624,935,808 bytes | `b0534c64eb3b23496bc2591d0ed5b3ce31777095` |

  With any other file the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator. Tested in PCSX-Redux and DuckStation. Not tested on real hardware.

## What is in the zip

| File | What it is |
|---|---|
| `WhiteDiamond-EN-v1.0.xdelta` | The patch |
| `White Diamond (English).cue` | Optional cue sheet, only for the side-by-side alternative below. Most people do not need it |
| `README.txt` | The release notes |

## How to apply

Patch the `.bin` with the `.xdelta`. Keep the file name, and open your usual `.cue`. That is all.

### With Delta Patcher

1. Original file = your `White Diamond (Japan).bin`
2. XDelta patch = `WhiteDiamond-EN-v1.0.xdelta`
3. Tick Backup original file in the settings, then Apply patch.

### With the command line

xdelta3 writes a new file, so rename the original first:

```
ren "White Diamond (Japan).bin" "original.bin"
xdelta3 -d -s "original.bin" WhiteDiamond-EN-v1.0.xdelta "White Diamond (Japan).bin"
```

### Check the result

The patched file is 624,935,808 bytes with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| Patched `.bin` | `f0933fa0ec6e4ef7b508b7ee47882b2134e4febf` |

## Alternative: keep the Japanese and English discs side by side

Leave your file alone, save the patched file as `White Diamond (English).bin` in the same
folder, and open `White Diamond (English).cue` from the zip.

## After patching

Start a new game, or load an in-game save from your memory card. A save state made on the
Japanese game keeps the old program and text in memory, so load the game normally instead.

Controls: Circle confirms and talks, Cross cancels, Triangle opens the status menu, Square
dashes. In a fight Circle swings the sword and Cross casts the equipped gem's spell.
