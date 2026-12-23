# Omarchy Pixel Cursors (Blood port)

Experimental port of the cursor art generator, palette engine, and PNG/theme builder to [Blood](https://github.com/anomalyco/blood) (`v0.0.19`).

Kept on the `blood` branch while Blood is pre-alpha; `main` remains Python so users do not need a Blood toolchain or prebuilt binaries.

## Build and test

```sh
cd blood
blood check
blood test
blood build omarchy_pixel_cursors_blood.main --release -o ./omarchy-pixel-cursors-blood
```

## Usage

```sh
./omarchy-pixel-cursors-blood --out /tmp/Omarchy-Cursor
./omarchy-pixel-cursors-blood --theme tokyo-night --style accent --size 24 --out /tmp/Omarchy-Cursor
./omarchy-pixel-cursors-blood --render-only --out /tmp/opc-render
```

## Verification and benchmark

Tested on Blood `0.0.19` (x86_64 Linux, Clang 23, release build) against Python 3 on the same active Omarchy theme (40 cursors, 79 frames, 1,817 generated PNGs):

- **Pixel verification:** 0 mismatches across all 1,817 PNGs (decoded RGBA) and all 40 `meta.hl` files.
- **Binary size:** `1.0 MB` single native executable, zero external dependencies (`std.compress.deflate` and `std.hash.crc32` are built into Blood `std`).
- **Art generation:** Python `13.7 ms` vs Blood `< 1 ms`
- **Render + PNG encode + write (1,817 files):** Python `272.8 ms` vs Blood `90.4 ms` median (5 runs, **3.0x faster**)
- **Full theme build (with `xcursorgen` + `hyprcursor-util`):** Python `556.2 ms` vs Blood `234.8 ms` median (5 runs, **2.4x faster**, running `xcursorgen` concurrently via `std.sys.run_batch`)
