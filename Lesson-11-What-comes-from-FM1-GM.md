# Lesson 11: What comes from FM1-GM

FM1-TRAX was not written from an empty folder. It is FM1-GM's platform with a new application on top: the platform layer, the boot code, USB, the update loader and the installers came over almost unchanged, and the sound engine, the song model, the UI, the storage and the web editor are new or rewritten. This lesson is a map of that split, so you know which parts the [FM1-GM wiki](https://github.com/jartificer/fm1-gm/wiki) already teaches and where FM1-TRAX departs from it.

By the end you should know which FM1-GM lessons to read for the inherited parts, and why each change was needed.

## 1. How this was measured

Every file present in both repositories was compared with `diff` (FM1-TRAX at commit `bea3146`). The counts below are changed lines (`<` plus `>` lines), so a renamed string counts as 2.

## 2. Identical: read the FM1-GM wiki for these

These files are byte for byte the same in both repositories:

| Area | Files | Where it is taught |
|---|---|---|
| The HAL (header-only drivers) | `firmware/hal/*.h` and `*.S`, except `fm1_flash.h` | FM1-GM [Stage 1](https://github.com/jartificer/fm1-gm/wiki/Stage-1-The-skeleton) |
| Start-up | `firmware/crt0.S`, `firmware/src/libc.c` | FM1-GM Stage 1 |
| LCD and panel | `firmware/src/lcd.c`, `firmware/src/app/panel.c` | FM1-GM [Stage 5](https://github.com/jartificer/fm1-gm/wiki/Stage-5-The-UI) |
| DIN MIDI | `firmware/src/midi_uart.c` | FM1-GM Stage 1 / Stage 3 |
| Firmware updates on the device | `firmware/src/ota.c`, the update loader `firmware/loader/*` | FM1-GM [Lesson 9](https://github.com/jartificer/fm1-gm/wiki/Lesson-9-The-firmware-installer) |
| Packaging and rescue tools | `tools/fm1pkg_make.py`, `fm1_rescue.py`, `fm1_rescue.sh`, `fm1_debug.py`, `lz4blk.py`, `get_toolchain.sh` | FM1-GM Lesson 9 |
| The browser installer | `web/fm1ota.js` | FM1-GM Lesson 9, [Lesson 10](https://github.com/jartificer/fm1-gm/wiki/Lesson-10-The-web-pages) |
| Audio worklet | `web/worklet.js` | Lesson 10 here, and FM1-GM Lesson 10 |
| Tests | `tests/ldr_test.c`, `tests/ota_test.c` | FM1-GM Lesson 9 |

## 3. Nearly identical: small, deliberate changes

| File | Lines | What changed, and why |
|---|---|---|
| `firmware/src/usb.c` | 4 | The USB product string is now "FM1-TRAX". The installers find the port by a pattern (`fm-?1`), so they still work. Everything else in the USB stack is FM1-GM [Lesson 8](https://github.com/jartificer/fm1-gm/wiki/Lesson-8-The-USB-stack). |
| `firmware/app.ld` | 4 | `.ram_text` gets a second part from `_rt_hot`: the sound's inner loops (`.ram_hot`, `dsp_hot.h`) are copied to RAM after the flash driver (Stage 1, Stage 4). FM1-GM's engine did not need it. |
| `firmware/hal/fm1_flash.h` | 8 | Programming now copies the source into a 256-byte RAM bounce buffer first. `fl_prog_ram` runs with the flash out of XIP mode, so a source that lives in flash (a `const`, a string) would stall the CPU until the watchdog fires. FM1-GM only ever wrote from RAM; the chunk store (Stage 8) writes headers and data from many places, so the fix moved into the driver. |
| `firmware/src/main.c` | 12 | Comments, the package identity `FM-1_601` (FM1-GM is `FM-1_600`), and two additions to the unity build: `lz4.c`, and the global `song` placed in `.pool`. The `link_rx`/`link_tx` adapters to the OTA frame were already there for FM1-GM's own link. |
| `tools/fm1_install.py` | 11 | A clear error when the computer's MIDI system cannot be opened (Linux ALSA permissions). |
| `web/emu.js` | 6 | Comments and names. The IndexedDB name `"fm1drive-emulator"` is kept so saved emulator flash survives. |
| `build.sh`, `.gitignore`, `tools/gen_font.py`, `web/build.txt` | 2–4 | Names. |

## 4. Changed in shape: the same idea, a new application

| File | Lines | What changed |
|---|---|---|
| `firmware/src/gfx.c` | 26 | One 240×144 canvas became **two 240×80 canvases used in turn**, so one band is drawn while the other is still being sent to the LCD (Stage 7). Text outside the band being drawn only advances the pen. A host hook (`HOST_TEXT_CLIPPED`) lets the UI fuzzer catch text that runs off the screen. |
| `firmware/src/app/main_fm1.c` | 62 | The audio callback calls `player_render` on a zeroed buffer, then applies MASTER and clips to 24 bits, instead of FM1-GM's `seq_render`. FM1-GM's voice shedding (`gm_shed()` when a block runs late) is gone: a Mega Drive has a fixed ten channels, so the work per block is bounded and the cost tests (Stage 6) keep it under budget instead. A peak CPU meter was added. Boot calls `presets_bank_init()` and `player_init(FS)` instead of `seq_init()`. The splash says "Mega Drive tracker". |
| `firmware/src/app/plat.h` | 43 | The song store interface (`plat_song_*`, 64 slots of 4 KiB sectors) is replaced by the **chunk store** interface (`plat_obj_*`, 512 numbered objects of any size, streamed in and committed on close). Plus `plat_battery_adc` and `plat_cpu_peak_pct`. |
| `firmware/src/app/plat_fm1.c`, `plat_store.c` | 40, 36 | The device side of the new `plat.h`. |
| `firmware/src/app/app.h` | 63 | The app's shared declarations, now for the tracker. |
| `tools/build.py` | 51 | The `-O2` units are now `dsp/opn2.c`, `dsp/psg.c`, `dsp/mdsnd.c` and the `trk/` files; the generated header is the DAC kit (`gen_drums.py`) instead of the GM wavetable; outputs are `fm1trax.*`. The check that RAM code makes no calls into flash now applies only to the flash driver (code before `_rt_hot`), since the hot sound code in RAM runs at normal times and may call anything. |
| `web/fm1link.js` | 64 | Same protocol and code shape (Lesson 9); the header is `7D 46 44` instead of `7D 46 47`, slots go to 256 with 2-byte numbers, and library banks are new objects. |
| `host/build_web.sh`, `host/build_host.sh` | 27, 14 | The new unit list. |

## 5. Rewritten or new

| Area | FM1-GM | FM1-TRAX | Lesson |
|---|---|---|---|
| Sound engine | `dsp/gm.c`: a GM wavetable synth with voice allocation | `dsp/opn2.c` (YM2612), `dsp/psg.c` (SN76489), `dsp/mdsnd.c` (mixer, resampler, filters) | Stages 4, 5 |
| Music logic | `dsp/seq.c`: a bar/event sequencer | `trk/song.c`, `trk/player.c`, presets | Stages 2, 3 |
| Storage | `storage.c`: a sector-per-song store | `storage.c` (575 changed lines): the chunk store with versions and wear levelling; `lz4.c` | Stage 8 |
| Settings | `settings.c` | `settings.c` (294 changed lines): the song containers `FDS1`/`FDL1`, the library | Stage 8 |
| UI | `ui.c` | `ui.c` (2,231 changed lines) and `ui_views.c` | Stage 7 |
| SysEx link | `link.c` | `link.c` (304 changed lines): objects, streaming reads, scratch writes | Lesson 9 |
| VGM | none | `trk/vgm.c`, `web/vgmimport.js`, `tools/vgm2fm1d.mjs` | Lessons 9, 10 |
| Web editor | a song page | `web/editor.js` (1,886 changed lines), `editor.html` | Lesson 10 |
| Tests | GM-specific | engine, tracker, fuzz, golden (with Nuked-OPN2 correlation), cost, storage, scenarios, web | Stage 6 |

## 6. Why reuse worked so well

Look at what made it possible to keep the bottom half unchanged:

- **The platform interface (`plat.h`).** The app never touches the hardware. Swapping the whole application meant changing `plat.h` only where the app's needs changed (storage), not where the hardware is.
- **The HAL is header-only and stateless.** It has no idea what the product is.
- **The update path is separate.** The loader and `ota.c` know only about packages. A new product with a new package identity (`FM-1_601`) installs through the same code and the same tools.
- **Protocol shapes were reused, not shared.** `link.c` and `fm1link.js` were copied and reworked rather than made generic. Two products with different objects would have made a shared library full of options; a copy kept each one simple. That is a reasonable trade-off when the code is small and the two products evolve separately.

And the places where reuse stopped are just as instructive: the flash driver's bounce buffer and the linker's `_rt_hot` region were needed because FM1-TRAX uses the platform harder (more writers to flash, more code that must run from RAM). When you build on a platform, the bugs you find are often latent ones that the first product never triggered.

## 7. What to take away

- Before you write a new product on existing code, diff it. Know exactly what you inherit.
- Keep the hardware, the update path and the app separate, and a new app is a new app, not a fork of everything.
- Copy and rework a small module when the needs diverge; share it when they do not.
- Fixes found by the new product (the bounce buffer) belong in the shared layer, and should go back to the old product too.

## 8. Exercises

1. Run `diff -r` between the two `firmware/hal` folders. Then read `fm1_flash.h`'s change and explain, in your own words, why writing from a `const` array would hang the device.
2. FM1-GM's audio callback could shed a voice when a block ran late; FM1-TRAX's cannot. Find what FM1-TRAX does instead to make sure a block is never late (hint: Stage 6's cost check and the safety net in `player_render`).
3. Suppose you were to write a third product on this platform, say a drum machine. List the files you would keep unchanged, the ones you would edit, and the ones you would write from scratch.
4. The installers find the device by its USB name with `fm-?1`. What would happen if FM1-TRAX's product string were "TRAX"? Where would you have to change things?

---

← [[Lesson 10: The web pages|Lesson-10-The-web-pages]] · [[Contents|Home]]
