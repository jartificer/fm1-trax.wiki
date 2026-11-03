How the tracker plays a song: time in ticks, commands from the main loop, rows and effects, instruments and macros, and how all of it ends up as register writes to two sound chips. Files: `firmware/src/trk/player.h` (all of it) and `firmware/src/trk/player.c` (all of it, ~970 lines). Keep `docs/DESIGN.md` section 3 (the effects table) open.

By the end you should be able to write a tick-based tracker player that drives a sound chip by registers, with effects, instruments and per-tick macros, safely fed from another thread.

## 1. What a sound driver is

On a real Mega Drive, the music is played by a small program on the Z80 (or the 68000) called the **sound driver**. Sixty times a second, on the video's vertical blank, it wakes up, reads the next bit of song data, updates slides and envelopes, and writes the chips' registers. Between those wake-ups the chips just keep sounding on their own.

`player.c` is that driver. Read the header comment of `player.h`:

> It plays the song (song.h) on the Mega Drive's chips (mdsnd.h) as a Z80 / 68000 driver would: once a tick (the frame: 60 Hz NTSC, 50 Hz PAL, or the song's rate) it reads the rows, runs the effects and the instruments' macros, and writes the chips' registers.

The output of the driver isn't audio. **It's register writes.** The chips (Stages 4 and 5) turn those into audio. Keep that boundary in mind for the whole stage: everything here is "what would a 1990s sound programmer write to the YM2612 at this tick".

## 2. The state

```c
typedef struct {
    md_t md;                     /* the chips */
    volatile uint8_t lock;       /* set by the main loop: the render leaves the song alone */
    uint8_t playing, loop_pat;
    uint16_t ord, row;           /* the row playing */
    uint8_t tick, speed_i;
    uint32_t tick_left;          /* output samples to the next tick, Q16 */
    uint32_t tick_len;           /* Q16 */
    int16_t jump, brk;           /* 0Bxx / 0Dxx pending: -1 none */
    uint8_t speed[2];
    uint8_t ext3, dac, lfo;      /* chip state the driver keeps */
    uint32_t mute;
    ...
    chan_t ch[NCH];
} player_t;
```

and one `chan_t` per channel with everything the effects need between ticks: the note and instrument, the current `pitch`, slide and portamento state, vibrato position, arpeggio position, volume slide, pending delay/cut/retrigger, macro positions, pan, and for the screen, a `level`.

Inside `player.c` there's more state, deliberately kept out of the header:

```c
static fm_patch_t cur[NCH];            /* each FM channel's patch as the effects have changed it */
static uint8_t cur_ins[NCH];           /* the instrument cur[] was loaded from (0xFF: none) */
static uint8_t ext_keys;               /* FM3 extended: its operators' keys */
static uint32_t keyon_mask;            /* channels to key on after the next sample */
static uint8_t last_tl[NCH][4];
static uint16_t last_freq[NCH];
static uint8_t last_att[NCH];
```

`cur[]` is a **working copy** of each channel's patch. Effects like `11xx` (feedback) or `12xx` (operator 1's level) change the copy, never the song's instrument, so the song stays as written and the next note loading the instrument starts clean. `last_*` are **register caches** (section 8).

## 3. Time: ticks inside a stream of samples

The audio interrupt asks for 256 frames. Ticks happen 60 times a second, every 735 samples at 44.1 kHz. So a tick can fall anywhere inside a block, and it must happen at the right sample, or the rhythm would jitter by up to 5.8 ms.

`tick_rate()` turns the tick rate into a length in samples, in **Q16 fixed point** (16 bits of fraction):

```c
static void tick_rate(void)
{
    static const float FRAME_HZ[2] = {59.922743f, 49.701459f};   /* NTSC, PAL video */
    float hz = song.tick_hz ? (float)song.tick_hz * 0.1f : FRAME_HZ[song.region & 1u];
    player.tick_len = (uint32_t)((float)player.md.out_hz * 65536.0f / hz);
}
```

44100 / 59.922743 = 735.947… samples. In Q16 that's 48,231,063 (float rounding aside), and the fractional part isn't lost: it accumulates, so over a minute the ticks land exactly where they should. The render loop then interleaves ticks and rendering:

```c
static void render(int32_t *out, uint32_t n)
{
    if (player.lock) {                  /* the song is being loaded or saved: only the chips run */
        md_render_far(&player.md, out, n);
        return;
    }
    player_run_commands();
    while (n) {
        uint32_t k;
        if (keyon_mask) {               /* key on a sample after the key off, so that it retriggers */
            md_render_far(&player.md, out, 1);
            keyons();
            out += 2; n--;
            continue;
        }
        if (player.tick_left < (1u << 16)) {      /* less than one sample to go: tick now */
            tick();
            player.tick_left += player.tick_len;
            if (player.stop_at_end && !player.playing)
                return;                 /* an export: it ends exactly at the loop */
            continue;
        }
        k = player.tick_left >> 16;     /* whole samples until the next tick */
        if (k > n) k = n;
        md_render_far(&player.md, out, k);
        player.tick_left -= k << 16;
        out += 2u * k; n -= k;
    }
}
```

This loop is the core pattern of every software sequencer driving a synth: **render up to the next event, process the event, repeat.** The block size is irrelevant to the timing; the host could ask for 1 sample or 10,000 and the ticks would land on the same samples. (The golden test in Stage 6 relies on that.)

### The one-sample key-on

When a note follows another on the same FM channel, `note_on()` writes key-off, loads the patch, and sets a bit in `keyon_mask` instead of writing key-on at once. The loop then renders **one sample** before calling `keyons()`. Why? The YM2612 only notices a key-off → key-on *transition* when it processes a sample. A key-off and a key-on written between the same two samples look to the chip like "still on": the envelope wouldn't restart and the note wouldn't re-attack. Real drivers have the same problem and solve it the same way, by waiting a little between the two writes. **Emulating hardware means respecting its timing rules, even in the code that drives it.**

## 4. Commands from the main loop

The main loop never calls the driver directly. It posts commands:

```c
enum {
    PC_PLAY,        /* a: order, b: row, c: 1 = loop that order position */
    PC_STOP,
    PC_JAM_ON,      /* a: channel, b: note, c: instrument */
    PC_JAM_OFF,     /* a: channel */
    PC_MUTE,        /* a | b << 8 | c << 16: the mask */
    PC_RESET,       /* the song changed: chips to its settings */
    PC_INS,         /* a: an instrument that was edited (its next note loads it again) */
};
```

The ring:

```c
#define RING 64u
static struct { uint8_t cmd, b, c; uint16_t a; } ring[RING];
static volatile uint32_t r_head, r_tail;

int player_post(uint8_t cmd, uint16_t a, uint8_t b, uint8_t c)
{
    uint32_t h = r_head;
    if (h - r_tail >= RING)
        return -1;                          /* full */
    ring[h % RING].cmd = cmd;
    ring[h % RING].a = a;
    ring[h % RING].b = b;
    ring[h % RING].c = c;
    __asm__ volatile("" ::: "memory");      /* the slot is written before the head moves */
    r_head = h + 1u;
    return 0;
}

void player_run_commands(void)
{
    while (r_tail != r_head) {
        uint32_t t = r_tail % RING;
        do_cmd(ring[t].cmd, ring[t].a, ring[t].b, ring[t].c);
        r_tail++;
    }
}
```

Three properties make it correct without a lock:

1. **One writer per index.** Only the main loop writes `r_head`; only the audio ISR writes `r_tail`.
2. **Free-running indices.** They count up forever (wrapping at 2³²); `h - r_tail` is the number of entries even after wrap-around, because unsigned subtraction is modular. `% RING` picks the slot; with a power-of-two ring the modulo is a mask. No "is it empty or full when head == tail" ambiguity.
3. **Ordering.** The compiler barrier stops the compiler from moving the slot writes after the head write. On this single-core CPU that's enough; on a multi-core one you'd need a real memory barrier (C11 `atomic_store_explicit(..., memory_order_release)`).

`do_cmd()` is a `switch` (the command pattern again). The interesting cases:

- **`PC_PLAY`** resets the chips (`player_reset_chips`), sets the position, the speeds, clears every channel's `jam` flag, and starts.
- **`PC_STOP`** stops and resets the chips, so every effect, volume change and pending delay ends with the song: "the keys play clean afterwards".
- **`PC_JAM_ON`** (a key from the panel or MIDI) builds a one-off cell and calls `apply_cell()`, the very function song rows go through, and marks the channel `jam` so the song doesn't overwrite it while the key is held. **One code path for notes, whatever their source**, so a key sounds exactly like the same note in the song.
- **`PC_INS`** forgets which instrument each channel has loaded (`cur_ins = 0xFF`), so an edit in the instrument editor is heard from the next note.

### The exception: cells edited in place

The header says it plainly: "It edits the song's cells directly (a cell is read once a row); anything that moves patterns or instruments around waits for `player.lock`."

So the UI writes a cell's note while the audio ISR may be reading it. Why is that acceptable? A cell is 7 bytes, read once at the start of a row. The worst case is that the ISR reads a cell half-updated (the new note with the old instrument) and plays that once. Nothing indexes memory with those values without a check, so nothing can crash; the next pass plays the full edit. Compare with allocation: `song_cell_w` may call `song_compact`, which **moves** patterns. Reading a pattern while it moves could read rows from the wrong pattern, so that is done under `player.lock`. **Know which races are cosmetic and which are structural, and lock only the structural ones.**

## 5. A row: from cell to channel state

On the first tick of each row, `tick()` reads every channel's cell:

```c
if (player.playing && player.tick == 0) {
    if (player.row_hook) player.row_hook();
    for (ch = 0; ch < NCH; ch++) {
        if (!chan_on(ch) || player.ch[ch].jam) continue;
        cl = song_cell_ro(&song, ch, song.order[player.ord][ch], player.row);
        if (!cl) continue;                       /* an empty pattern */
        /* EDxx: keep the cell for later */
        ...
        apply_cell(ch, cl);
    }
}
for (ch = 0; ch < NCH; ch++)
    if (chan_on(ch)) chan_tick(ch);
```

`EDxx` (note delay) is handled by copying the whole cell into `chan_t.delayed` (with the delay effect removed) and applying it later in `chan_tick()` when the tick count reaches `xx`. Storing a copy is simpler than re-reading the pattern later, and correct even if the user edits the cell meanwhile.

`apply_cell()` applies a cell in a fixed order, and the order is the specification:

```c
static void apply_cell(int ch, const cell_t *cl)
{
    /* 1. tone portamento in this row? (changes what a note means) */
    for (k = 0; k < 2; k++) if (cl->fx[k] == FX_TONE_PORTA) porta = 1;
    /* 2. instrument: a different one is reloaded at the next note */
    if (cl->ins != VAL_NONE && song.ins[cl->ins].type != INS_EMPTY) {
        if (cl->ins != c->ins) cur_ins[ch] = 0xFF;
        c->ins = cl->ins;
    }
    /* 3. volume, clamped to the channel's range */
    if (cl->vol != VAL_NONE)
        c->vol = ch_is_psg(ch) ? (cl->vol > 15u ? 15u : cl->vol) : (cl->vol > 127u ? 127u : cl->vol);
    /* 4. retrigger and cut last only for their row */
    c->retrig = c->cut = 0;
    /* 5. effects */
    for (k = 0; k < 2; k++) if (cl->fx[k]) cell_fx(ch, cl->fx[k], cl->fxv[k], 1);
    /* 6. the note */
    if (cl->note == NOTE_OFF) note_off(ch);
    else if (cl->note == NOTE_CUT) note_cut(ch);
    else if (cl->note >= 1u && cl->note <= NOTE_MAX) {
        if (porta && c->key && c->note) {        /* glide to it instead of striking it */
            c->target = (int32_t)(cl->note - 1u) * 64;
            c->note = cl->note;
        } else
            note_on(ch, cl->note);
    }
}
```

Effects come before the note so that, for example, a pan or feedback change applies to the note on the same row. With `03xx`, a note doesn't restart the envelope: it becomes the portamento's target. Note the check for an *empty* instrument in step 2: a cell naming an instrument that doesn't exist is ignored rather than leaving the channel with nothing to play.

`cell_fx()` is one `switch` over the effect. Most effects just store a value in `chan_t` for `chan_tick()` to use (`c->slide`, `c->vib_speed`, `c->arp`…). A few act at once: pan, LFO, feedback, total levels, multiple, attack rates, DAC on/off and FM3 extended write registers (or change `cur[]`), and jumps and breaks set `player.jump` / `player.brk` for the end of the row.

## 6. Notes on, off and cut

```c
static void note_on(int ch, uint8_t note)
{
    chan_t *c = &player.ch[ch];
    const ins_t *in = &song.ins[c->ins];
    c->note = note;
    c->pitch = c->target = (int32_t)(note - 1u) * 64;
    c->nslide_n = 0; c->vib_pos = 0; c->arp_pos = 0;
    macros_start(c);
    if (ch == CH_FM6 && in->type == INS_DAC) {
        /* a sample on the DAC, at its own rate or pitched from its root note */
        ...
        dac_enable(1);
        md_dac_play(&player.md, s->data, s->len, in->u.dac.loop ? 0u : 0xFFFFFFFFu, rate);
        c->key = 1; c->level = 15;
        return;
    }
    if (ch_is_fm(ch)) {
        if (ch == CH_FM6) dac_enable(0);
        if (c->key) fm_key(ch, 0);               /* key off first */
        if (in->type != INS_FM) {                /* nothing an FM channel can play: stay silent */
            keyon_mask &= ~(1u << ch);
            c->key = 0;
            return;
        }
        if (cur_ins[ch] != c->ins) fm_load(ch, c->ins);   /* the patch, only if it changed */
        keyon_mask |= 1u << ch;                  /* key on after the next sample */
    } else if (ch == CH_NOI && in->mac[MAC_NOISE].len == 0) {
        noise_mode(c->noise);                    /* restart the noise LFSR, as a driver would */
    }
    c->key = 1;
}
```

- **The patch is loaded only when the instrument changed** (`cur_ins`). Loading writes 26 registers; skipping it for repeated notes of the same instrument is the biggest saving in the driver.
- **FM6 is two instruments in one.** With a DAC instrument it plays a sample (the DAC replaces FM6's output, register 0x2B); with an FM instrument it turns the DAC off. `note_off()` stops both whatever the instrument is now, because the instrument may have changed kind since the note started.
- **A channel given the wrong kind of instrument stays silent** rather than playing whatever patch it had before. Silence is the honest failure.

`note_off()` writes key-off (for FM) and starts the macros' release; the chip's own envelope does the rest. `note_cut()` also forgets the note and, for the PSG, sets full attenuation at once.

## 7. Every tick: `chan_tick()`

This is where the effects move. Read it in order:

```c
/* scheduled events */
if (c->delay && t == c->delay) { c->delay = 0; apply_cell(ch, &c->delayed); }
if (c->cut && t == c->cut)     { c->cut = 0; note_cut(ch); }
if (c->retrig && t && t % c->retrig == 0 && c->note) note_on(ch, c->note);

/* pitch slides: every tick, the row's first too (as Deflemask) */
if (c->slide) c->pitch += c->slide;
if (c->porta && c->target != c->pitch && c->note) { /* move toward target by porta, no overshoot */ }
if (c->nslide_n) { /* E1xy / E2xy: toward target, then stop */ }
clamp pitch to 0 .. 96 * 64;

/* the volume slide (from the second tick, as trackers do) */
if (c->vslide && t) { ... }

/* the pitch heard this tick */
p = c->pitch + c->fine + c->mpitch;
if (c->vib_depth) { p += SINE[c->vib_pos & 63u] * c->vib_depth / 16; c->vib_pos += c->vib_speed; }
if (c->arp)       { p += (0, x, or y semitones, cycling every tick) * 64; c->arp_pos++; }
if (in->mac[MAC_ARP].len) p += macro_val(c, in, MAC_ARP, 0) * 64;

/* out to the chips */
if FM:  fm_pitch(ch, p); fm_volume(ch);
else:   psg_out(ch, p, attenuation from volume x volume macro);
macros_step(c, in);
```

The important idea: **`c->pitch` is the persistent pitch, `p` is the pitch heard this tick.** Slides and portamento change `c->pitch` permanently. Vibrato, arpeggio, fine tune and macros are added on top into `p` and forgotten after the tick. If vibrato were added to `c->pitch`, it would drift; because it's an offset recomputed from `vib_pos` each tick, it oscillates around the pitch forever.

Small details that come straight from tracker conventions (and from matching imported VGMs, Lesson 10): slides act on the row's first tick too; the volume slide starts on the second tick; a volume slide keeps a fractional accumulator (`vacc`) so PSG slides can move by a quarter step per tick.

**Pitch is an integer: 64ths of a semitone above C-0.** Note `n` is `(n - 1) * 64`, an octave is 768. Every pitch effect is integer addition. Floats appear only at the very end, when a pitch becomes a chip's frequency.

## 8. From pitch to registers

### The frequency

```c
static float pitch_hz0(int32_t p, int32_t *oct)   /* the octave, and the frequency in octave 0 */
{
    *oct = p / 768;
    return C0_HZ * exp2f_frac((float)(p % 768) / 768.0f);
}
```

`exp2f_frac` computes 2^x for 0 ≤ x < 1 with a 12-term Taylor series of e^(x·ln2), because the firmware has no libm. Splitting the pitch into an octave and a fraction keeps the series' input small, where it's accurate.

The YM2612 takes a pitch as an 11-bit **F-number** and a 3-bit **block** (octave): the frequency is `fnum × fm_hz × 2^block / 2^21`. So in octave 0, `fnum = f × 2^21 / fm_hz`, and the block is the octave:

```c
static uint16_t fm_freq(int32_t p)     /* block << 11 | fnum */
{
    float f = pitch_hz0(p, &oct);
    float fn = f * 2097152.0f / (float)player.md.fm_hz;
    while (oct > 7) { fn *= 2.0f; oct--; }     /* only 8 blocks */
    n = (uint32_t)(fn + 0.5f);
    if (n > 2047u) n = 2047u;
    return (uint16_t)((uint32_t)oct << 11 | n);
}
```

The PSG takes a 10-bit **period** instead: `f = clock / (32 × period)`, so `period = clock / (32 × f)`. Low notes need big periods, and 1023 is the limit, which is why the PSG can't go below about A2 (110 Hz).

### Writing only what changed

```c
static void fm_pitch(int ch, int32_t p)
{
    uint16_t f = fm_freq(p);
    player.ch[ch].out_fnum = f;
    if (f == last_freq[ch])
        return;                         /* the chip already has it */
    last_freq[ch] = f;
    fmw(hw, 0xA4, (uint8_t)(f >> 8));   /* the high byte first: the chip latches it */
    fmw(hw, 0xA0, (uint8_t)f);
}
```

`chan_tick` calls `fm_pitch` and `fm_volume` every tick, for every playing channel, which keeps the code simple: no need to track "did anything change this tick". The cache makes it cheap: the write only happens when the value differs. That's the **dirty check at the boundary** pattern: compute the desired state freely, compare with the last state sent, send only differences. A UI framework's virtual DOM does the same.

Note the order: A4 (high byte) before A0. On the YM2612, writing A4 only latches the value; writing A0 applies both. Write them the other way and the chip would use the old high byte for one sample.

### Volume is total level on the carriers

```c
static void fm_volume(int ch)
{
    int vol = c->vol * (FM volume macro, or 127) / 127;
    for (i = 0; i < 4; i++) {
        uint32_t tl = cur[ch].op[i].tl;
        if (op >= 0 || ins_is_carrier(cur[ch].alg, i))
            tl += (uint32_t)(127 - vol);         /* attenuate the carriers only */
        if (tl > 127u) tl = 127u;
        if (tl != last_tl[ch][i]) { last_tl[ch][i] = tl; fmw_op(hw, i, 0x40, tl); }
    }
}
```

The YM2612 has no channel volume. An operator's **total level** (TL) is an attenuation, 0.75 dB a step. The operators that reach the output (the **carriers**) set the loudness; t