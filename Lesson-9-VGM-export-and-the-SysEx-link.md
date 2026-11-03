# Lesson 9: VGM export and the SysEx link

Files: `firmware/src/trk/vgm.c`, `trk/vgm.h`, `firmware/src/app/link.c`, `web/fm1link.js`, and the matching tests in `tests/host/trk_test.c` and `tests/web_editor_test.mjs`.

These two pieces are how a song leaves the tracker. A **VGM** is a file any Mega Drive music player can play. The **SysEx link** is how the web editor lists, reads, writes and deletes songs and instrument banks on a real FM-1 (or on the emulator in another browser tab). They look unrelated, but they share one idea: **don't build a new representation, reuse one that already exists**. The VGM is just the log of what the player already writes to the chips. The link moves songs as the same `.fm1d` byte stream a file holds.

By the end you should be able to explain why the VGM export needs no knowledge of effects or macros at all, how waits are encoded, and how a request/answer protocol over MIDI can move a 100 KB song with no buffer bigger than 512 bytes.

## 1. VGM in five minutes

A VGM file is a recording of chip register writes with timing. Its time base is fixed: **44,100 samples a second**, whatever the music's tempo. The layout (version 1.71 here):

| Where | What |
|---|---|
| `0x00` | `"Vgm "` |
| `0x04` | file length minus 4 |
| `0x08` | version, `0x171` |
| `0x0C` | SN76489 (PSG) clock: 3,579,545 (NTSC) or 3,546,893 (PAL) |
| `0x14` | offset to the GD3 tag, relative to `0x14` |
| `0x18` | total samples |
| `0x1C` / `0x20` | loop offset (relative to `0x1C`) and loop length in samples |
| `0x24` | rate: 60 or 50 |
| `0x28..0x2B` | PSG noise feedback `0x09`, shift register width 16 |
| `0x2C` | YM2612 clock: 7,670,453 or 7,600,489 |
| `0x34` | offset to the data, relative to `0x34` (here the data starts at `0x100`) |

Then a command stream:

| Command | Meaning |
|---|---|
| `52 rr vv` | YM2612 port 0 write |
| `53 rr vv` | YM2612 port 1 write |
| `50 vv` | PSG write |
| `61 lo hi` | wait n samples (up to 65,535) |
| `62` / `63` | wait 735 / 882 samples (one 60 Hz / 50 Hz frame) |
| `7n` | wait n+1 samples (1..16) |
| `67 66 00 len32 data` | a data block (the DAC samples) |
| `E0 off32` | seek the data block pointer |
| `8n` | write the next data byte to the DAC (register `0x2A`), then wait n samples |
| `66` | end |

Notice a pattern: offsets are always *relative to where the field is*. That is so a player can read the header with one rule ("field position + value") and lets the header grow over versions without breaking old files.

## 2. The trick: the log hook

`dsp/mdsnd.h` has a function pointer the player never knew it needed for playback:

```c
void (*log)(void *ctx, int kind, int port, uint8_t reg, uint8_t val);
uint32_t vgm_samples;              /* 44.1 kHz samples rendered */
const uint8_t *dac_at;             /* the sample byte the DAC was last given */
enum { MD_LOG_FM, MD_LOG_PSG, MD_LOG_DAC };
```

Every write the mixer passes to the YM2612 or the PSG also calls `log` if it is set, and every rendered output sample bumps `vgm_samples`. So `vgm_export` does almost nothing itself:

1. Reserve the 256-byte header (`put(0)` 256 times).
2. Write the data block with the DAC samples this song uses (section 4).
3. Stop the player, set `player.md.log = log_write`, zero `vgm_samples`, set `player.stop_at_end = 1` and `player.row_hook = row_hook`, then post `PC_PLAY`.
4. Loop `player_render(scratch, 256)` until the player stops or `max_s` seconds pass. The rendered audio is thrown away; only the log matters.
5. Write the end command, the GD3 tag, and fill the header in.

That is why the VGM knows nothing about effects, macros, arpeggios or vibrato. The player already turned all of those into register writes, and the file is exactly what the tracker plays. If the player gains a new effect tomorrow, the export supports it for free.

Two details in `player.c` make this work:

- `player_reset_chips()` keeps `log`, `log_ctx` and `vgm_samples` across the `md_init` it does, with the comment "a VGM being written goes on through the reset". `PC_PLAY` resets the chips, so the reset's writes become the file's first writes, at time 0. Without this the file would start with chips in an unknown state.
- With `stop_at_end` set, the render loop returns as soon as the song wraps past its last order (`player.playing = 0` in the row advance, then `return` right after the `tick()` that did it). The export ends **exactly** at the loop point, not up to a block later.

## 3. Waits: turning time into bytes

`log_write` first calls `wait_to(player.md.vgm_samples)`. It compares "now" with the time of the last write (`v.last`) and emits the shortest encoding of the difference:

```c
if (d == 735u)        put(0x62);
else if (d == 882u)   put(0x63);
else if (d <= 16u)    put(0x70u + d - 1u);
else { k = min(d, 65535); put(0x61); put(k); put(k >> 8); d -= k; }   /* loops for longer gaps */
```

Since writes within one tick come out in the same sample, most of them have no wait between them. The waits between ticks are around 735 samples at 60 Hz, but the tracker's tick rate is set by `song.tick_hz`, so the usual case is `61 lo hi`.

There is one more optimisation for drums. A DAC stream writes one byte per sample period of the drum, so a 1–16 sample wait after a DAC write is very common. `v.dac_cmd` remembers where the last `80` byte is (+1). If the wait comes straight after it and is 1..15 samples, `wait_to` rewrites that byte to `0x80 + d` in place instead of adding a separate `7n`. A drum then costs one byte per sample instead of two.

## 4. The DAC: a data block, not 0x2A writes

A drum could be exported as thousands of `52 2A vv` writes (3 bytes each). VGM has a better way: put the samples in a data block once, and play them with one-byte `8n` commands.

At the start, `vgm_export` walks the song's instruments. Each `INS_DAC` instrument's sample (from `bank[]`, the built-in kit) gets an offset in the block, `v.off[sample]`, the first time it is seen. Then `67 66 00 size32` and the sample bytes are written.

When the mixer logs an `MD_LOG_DAC` write, `player.md.dac_at` says *which byte of which bank sample* was just given to the DAC. `log_write` finds the sample whose range contains that pointer and computes the block offset `o`. If `o` is not where the block's read pointer already is (`v.dac_next`), it emits a seek `E0 o32` first, then `80`. A drum playing straight through only seeks once, at its start. A DAC write that is not from a bank sample falls back to a plain `52 2A vv`.

At the loop point `row_hook` sets `v.dac_next = 0xFFFFFFFF`: after a player jumps back to the loop, its data pointer is wherever the end of the song left it, so the first DAC write after the loop must seek.

## 5. The loop point and the tag

`row_hook` is called by the player's `tick()` as each row starts. The first time it sees `player.ord == song.loop && player.row == 0` it records the file offset (`loop_off`) and the time (`loop_t`). The header later gets `0x1C = loop_off - 0x1C` and `0x20 = end_samples - loop_t`. If the loop is never reached before the end, the fields stay zero: a song that plays once.

The GD3 tag is `"Gd3 "`, version `0x100`, a 32-bit length, then eleven strings in UTF-16LE, each ending in a 16-bit zero (`gd3_str` puts each ASCII byte followed by a 0). The order is fixed by the format: track name, track name (Japanese), game, game (Japanese), system, system (Japanese), author, author (Japanese), date, converted by, notes. FM1-TRAX fills title, system, author, "FM1-TRAX" and a note.

The header is filled last with `put32_at`, which writes little-endian at a fixed place without moving `v.len`. Everything that can run out of room (`put`, the data block) sets `v.over`, and the function returns 0 for "did not fit" rather than a damaged file.

Where it runs: VGM export is built into the **host and web builds** (`host/build_host.sh`, `host/build_web.sh`, `tests/run_tests.sh` list `trk/vgm.c`), not into the device firmware. The editor's **Export VGM** button calls `web_vgm(900)` (15 minutes at most) into the 1 MiB `io` buffer.

The test (`trk_test.c`, `test_vgm`) is worth reading: it exports the demo song, checks the header, checks that the length is 2224 rows of 3.5 ticks average at 60 Hz (129.7 s) and the loop starts at row 128, and then **walks every command** to confirm each one is a command the format knows and that the waits add up to the header's total. Testing a file format by parsing it back is a habit worth copying.

## 6. The SysEx link: why SysEx

The FM-1 is a USB-MIDI device. MIDI has one message type that carries arbitrary data: **System Exclusive**, `F0 ... F7`, where every byte in between must have its top bit clear (0..127). Web MIDI in the browser can send and receive it with no driver. So the link is a small request/answer protocol over SysEx.

The header is `F0 7D 46 44 cmd`. `7D` is MIDI's manufacturer ID reserved for non-commercial use; `46 44` is "FD". An answer is `F0 7D 46 44 cmd|40 status ...`, so the host can match an answer to its request by the low 6 bits.

The commands (from the header comment in `link.c`):

| Request | Answer | |
|---|---|---|
| `01` HELLO | `41 0` | protocol, song format, slots, store KiB, KiB free, slot in use, unsaved?, version |
| `02` LIST first | `42 0` | up to 8 slots: used, bytes in flash, 24-char title |
| `03` READ obj offset | `43 st` | obj, offset, total, then up to 512 bytes, packed |
| `04` WRITE obj bytes | `44 st` | start a write of that many bytes |
| `05` DATA offset packed | `45 st` | bytes received so far |
| | `47 st` | sent on its own when a written song has been loaded (or why not) |
| `06` DELETE obj | `46 st` | |

Status: 0 done, 1 bad request (or empty slot), 2 not a song, 3 no room, 4 flash error, 5 busy.

Objects are numbered so one set of commands covers everything: `0..255` a song slot, `256` the song in memory, `512 + n` library bank n (16 FM banks, then 8 PSG banks).

### Fitting 8-bit data into 7-bit bytes

Two encodings, both "low bits first":

- **Numbers** go 7 bits per byte. `lk_put(o, v, k)` writes k bytes of `v & 127`, shifting right by 7 each time; `lk_num(p, k)` reads them back. Three bytes hold up to 2,097,151, plenty for a byte count.
- **Data** is packed 8 bits into 7 with a bit accumulator. `lk_pack` adds each input byte into `acc` at bit position `nb`, then while at least 7 bits are waiting it emits `acc & 127` and shifts. `lk_unpack` is the reverse. 512 bytes become 586 (512 × 8 / 7 rounded up), which with the header fits the 640-byte frame `usb.c` keeps. That is where `LK_CHUNK 512` comes from.

The same packing is used by `ota.c` for firmware updates, so the device and `fm1ota.js` already had it.

## 7. Nothing held in RAM

The device has no room for a 100 KB buffer. `link.c` is written so that it never needs one.

**READ** asks for 512 bytes at an offset. For a song in a flash slot, the object is a `FDS1` container with LZ4 blocks (Stage 8). `lk_open` opens it and starts the settings unpacker; `lk_byte` returns the next decompressed byte. `lk_read` keeps the stream open between requests (`lk.r_obj`, `lk.r_pos`), so consecutive reads just continue. If the host asks for an earlier offset, or the store changed under it (`plat_obj_epoch()` moved), it reopens and skips forward from 0. For the song **in memory** there is no stream to keep, so `lk_read` runs `song_write` again with a callback (`lk_win_put`) that discards every byte outside the window `[from, from+n)`. Encoding the whole song to keep 512 bytes sounds wasteful, but it costs a few milliseconds and no memory at all.

The total length on the first read (offset 0) comes from `lk_length`, which simply reads the whole stream once and counts (for the song in memory, it is what `song_write` returns).

**WRITE** goes straight to flash. `04` opens a chunk store write (`plat_obj_wopen`) into `OBJ_SCRATCH` (the last object number, reserved for "a song coming in"), or directly into the library bank. Each `05` DATA appends its unpacked bytes with `plat_obj_write`. When `have == total`, `plat_obj_wclose` commits. Because the chunk store only switches to the new version on close (Stage 8), a bank stays as it was until the last byte arrives, and a cancelled transfer (`plat_obj_wabort`) leaves nothing behind.

A song then has one more step, `LK_LOAD`: it can only replace `song` once the player has stopped. `link_service` calls `ui_stop()`, and on later main loop passes `lk_load()` waits for `player.playing` to clear (giving up with status 5 after 3 s), then sets `player.lock`, runs `song_read` from the scratch object, saves it to the slot if one was named, deletes the scratch object, tells the UI (`ui_song_replaced`), and sends the `47` answer. `player.lock` is the same flag Stage 3 described: the audio interrupt renders silence while the song is half replaced.

**Resends are safe.** The host waits for each answer and retries when none comes. A DATA whose offset is behind `lk.have` is a resend of data already written: `link.c` does not write it again, it just answers with the current count. A host that lost an answer can always ask again.

## 8. Sharing the USB port with the installer

On the device, `main.c` wires the link to the same SysEx frame the OTA updater uses:

```c
static int link_rx(const uint8_t **p, uint32_t *n) { return ota_frame_get(p, n); }
static void link_rx_done(void) { ota_frame_done(); }
static int link_tx(const uint8_t *p, uint32_t n) { return ota_wire_send(p, n); }
```

`main_fm1.c` calls `link_service()` and then `ota_service()` every pass. `link_service` returns **without** calling `link_rx_done()` when the header is not `7D 46 44`, so the frame is still there for `ota_service` to look at. This is a small, clean way for two protocols to share one input without either knowing about the other.

`link.c` itself never mentions USB. It needs three functions from its includer (`link_rx`, `link_rx_done`, `link_tx`), and three includers supply them: `main.c` (USB), `host/drive_host.c` (the simulator's scenarios), and `host/drive_web.c` (a buffer the page fills). That is the ports-and-adapters pattern from Stage 1 again.

## 9. The host side: fm1link.js

`web/fm1link.js` is the other end. `SongLink` takes a *transport* with `send`, `read(ms)`, `drain` and `close`. There are two:

- **Web MIDI** to a real FM-1 (`findDevice`, using `fm1ota.js`'s port matching).
- **`ChannelTransport`**, a `BroadcastChannel("fm1trax-link")` to the emulator in another tab. `app.js`'s `bridge()` forwards those messages to `emu.sysex()` and posts the emulator's answers back.

`ask(cmd, args, {ms, tries, accept})` sends, waits for an answer to that command (keeping others in `box`), checks it with `accept`, and retries up to 3 times. `list` asks for slots 8 at a time and accepts only an answer whose `first` matches. Reading and writing a song are loops of `ask` over 512-byte chunks. The JavaScript is a thin mirror of `link.c`: if you understand one, you can read the other.

## 10. What to take away

- An export does not need to understand the music. Hook the lowest layer that already sees everything (the chip writes), run the real player, and record.
- Make the player able to stop exactly at a song boundary (`stop_at_end`, `row_hook`). Exporters, WAV renderers and tests all need it.
- Variable-length encodings: always use the shortest form, and look for the common case (`8n` merging DAC writes with their waits).
- A protocol over a narrow pipe: small fixed-size chunks, request/answer with retries, idempotent writes (a resend is harmless), and streaming on both ends so neither side holds the whole object.
- Write into a scratch object and commit at the end. A transfer that dies halfway changes nothing.

## 11. Exercises

1. Export the demo song with the host build (or the editor) and dump the first 64 bytes after `0x100` with `xxd`. Find the reset writes at time 0 and the first wait. Which command did `wait_to` pick, and why?
2. A song at `tick_hz` 60 with speed 3 has 2205 samples between rows. Write out by hand the bytes `wait_to` emits for that gap.
3. Why does `row_hook` check `!v.loop_set`? What would go wrong in a song whose loop order is 0, without it?
4. Work out `lk_pack` on the bytes `FF 00 FF` by hand. How many 7-bit bytes come out, and what are they? Check against `lk_unpack`.
5. A host sends DATA at offset 0, the answer is lost, and it sends the same DATA again. Trace `case 5:` in `link_service` for both messages. What is written to flash, and what does each answer say?
6. Why must `lk_load` wait for the player to stop, when `player.lock` alone would already make the audio interrupt silent?

---

← [[Stage 8: The chunk store|Stage-8-The-chunk-store]] · [[Contents|Home]] · [[Lesson 10: The web pages|Lesson-10-The-web-pages]] →
