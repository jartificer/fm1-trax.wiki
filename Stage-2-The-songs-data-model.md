How a song is held in memory, how patterns are allocated from a pool of rows, what an instrument is, and how a song becomes a byte stream and comes back. Files: `firmware/src/trk/song.h` and `firmware/src/trk/ins.h` (all of them), `firmware/src/trk/song.c`, `firmware/src/trk/presets.c` (`presets_default_song`), `firmware/src/trk/demo_song.h`, and the first test in `tests/host/trk_test.c` (`test_song`).

By the end you should be able to design a tracker's data model, write a pool allocator with compaction, and write a compact byte format whose reader never trusts its input.

## 1. The vocabulary

Read the header comment of `song.h` and section 3 of `docs/DESIGN.md` first. A tracker song is a grid, and the words are the tracker world's:

- **Channels.** One per chip voice: FM1–FM6 (the YM2612's six channels), SQ1–SQ3 (the PSG's square waves), NOI (the PSG's noise). That's 10. With the song setting **FM3 extended**, the YM2612's channel 3 splits into its four operators, each with its own pitch, so three more channels appear (`CH_OP2`..`CH_OP4`): 13 in all, `NCH`.
- **Rows** are the grid's time steps. A song has a **speed**: how many ticks a row lasts. A **tick** is one frame of the console's video, 1/60 s (NTSC) or 1/50 s (PAL). That's how Mega Drive sound drivers count time, and why "speed 6" means 10 rows a second.
- **Patterns.** A pattern is `song->rows` rows (1–128, the same for every pattern of the song) of one channel. Each channel has its own patterns, numbered 0–255.
- **The order list** is the arrangement: up to 256 positions, and each position names a pattern **for each channel**. Position 3 might play FM1's pattern 2, FM2's pattern 7, and so on. That's Deflemask's model, and it lets a bass line repeat while the drums change.
- **A cell** is the intersection of a row and a channel: note, instrument, volume, two effects.
- **The loop point**: the position the song goes back to after its last one.

```c
enum {
    CH_FM1, CH_FM2, CH_FM3, CH_FM4, CH_FM5, CH_FM6,
    CH_SQ1, CH_SQ2, CH_SQ3, CH_NOI,
    CH_OP2, CH_OP3, CH_OP4,                /* FM3 extended: its operators 2-4 */
    NCH
};
static inline int ch_is_fm(int ch) { return ch < CH_SQ1 || ch >= CH_OP2; }
static inline int ch_is_psg(int ch) { return ch >= CH_SQ1 && ch <= CH_NOI; }
```

Notice the extended channels come *last* in the enum even though the screen shows them right after FM3. The enum is the storage order; `ch_at()` in `ui.c` is the display order. Putting the optional channels at the end means a song without FM3 extended simply uses indexes 0–9, and the arrays are the same shape either way.

## 2. The cell

```c
#define NOTE_NONE 0
#define NOTE_OFF 0xFE      /* === key off: the envelopes' release */
#define NOTE_CUT 0xFD      /* ^^^ silence at once */
#define NOTE_MAX 96        /* notes 1..96: C-0 .. B-7 */
#define VAL_NONE 0xFF      /* no instrument / volume */
typedef struct {
    uint8_t note, ins, vol;
    uint8_t fx[2], fxv[2];   /* effect 0 = none: commands are stored + 1 (FX_*) */
} cell_t;                    /* 7 bytes */
```

Every field needs a value that means "empty", because a tracker cell distinguishes "no instrument written here" (keep the channel's instrument) from "instrument 00". The choices:

- **Note 0 is empty**, notes are 1–96, and two special values near the top of the byte are key-off and cut. Starting real notes at 1 is what makes `0` free.
- **Instrument and volume use 0xFF**, because 0 is a real instrument and a real volume.
- **Effects are stored plus one.** Deflemask's effect `00xy` (arpeggio) is a real command, so the code can't use 0 for "none". The `FX_*` enum is the Deflemask code + 1: `FX_ARP = 0x01` means `00xy`, `FX_PAN = 0x09` means `08xy`, `FX_SPEED = 0x10` means `0Fxx`. The screen prints `fx - 1`. It looks odd at first, and it is cheaper than an extra "present" bit for every effect column.

The effects enum doubles as the list of supported effects. `song.c` keeps a table of names next to it:

```c
static const struct { uint8_t fx; const char *name, *brief; } FX_NAMES[] = {
    {FX_ARP, "ARPEGGIO", "ARPEGGIO"},
    {FX_PORTA_UP, "PORTA UP", "PORTA UP"},
    {FX_TONE_PORTA, "TONE PORTA", "TONE PORT"},
    ...
};
```

`fx_name()` gives the full name for messages, `fx_brief()` a name of at most 9 characters for a knob's quarter of the footer, and `fx_next()` walks the table for the knob that selects an effect, with "none" between the ends. A test (`test_fx_names`) checks every brief name fits. **Keep data that must stay in sync in one table, and test the constraint the UI depends on.**

## 3. The song struct

```c
typedef struct {
    char title[24], author[24];
    uint8_t region;          /* MD_NTSC / MD_PAL */
    uint8_t chip;            /* OPN2_YM2612 / OPN2_YM3438 */
    uint8_t filter;          /* MD_FILTER_* */
    uint8_t ext3;            /* FM3 extended */
    uint16_t tick_hz;        /* 0: the region's frame rate; else ticks a second x 10 */
    uint8_t speed[2];        /* ticks per row, alternating (swing) */
    uint8_t rows;            /* rows per pattern, 1..MAX_ROWS */
    uint8_t hl[2];           /* row highlights: beat, bar */
    uint8_t lfo;             /* register 0x22 at the start */
    uint16_t nord;           /* positions in the order list */
    uint16_t loop;
    uint8_t order[MAX_ORD][NCH];     /* pattern numbers */
    uint16_t pat[NCH][MAX_PAT];      /* each pattern's first row in pool[], PAT_NONE: empty */
    uint16_t pool_used;              /* rows of pool[] in use */
    ins_t ins[MAX_INS];
    cell_t pool[POOL_ROWS];
} song_t;
```

Measure it (compile a two-line program with `sizeof`, a good habit):

| Part | Size |
| --- | --- |
| `order` 256 × 13 | 3,328 bytes |
| `pat` 13 × 256 × 2 | 6,656 bytes |
| `ins` 256 × 204 | 52,224 bytes |
| `pool` 16,384 × 7 | 114,688 bytes |
| whole `song_t` | 176,962 bytes |

That's why `song` is declared in `.pool` in `main.c`. Only one song is ever in RAM.

**`speed[2]` is swing.** Mega Drive drivers often alternate two speeds (6, 5, 6, 5…) to make a shuffle. With equal values there's no swing. The player toggles between them every row.

**`tick_hz`** stores ticks per second × 10 in an integer, so 59.9 Hz is 599. A fixed-point number disguised as an integer: no float in the format.

### The two-level indirection

Here's the heart of the model. To find the cell at row `r` of channel `ch` at order position `o`:

```c
int pat = song.order[o][ch];           /* which pattern this channel plays here */
uint16_t start = song.pat[ch][pat];    /* where that pattern's rows begin in the pool */
cell_t *c = &song.pool[start + r];
```

`song_cell_ro()` does exactly that, plus bounds checks, and returns `NULL` when the pattern has never been allocated (`PAT_NONE`):

```c
const cell_t *song_cell_ro(const song_t *s, int ch, int pat, int row)
{
    if (ch < 0 || ch >= NCH || pat < 0 || pat >= MAX_PAT || row < 0 || row >= s->rows ||
        s->pat[ch][pat] == PAT_NONE)
        return 0;
    return &s->pool[s->pat[ch][pat] + (uint32_t)row];
}
```

Why not simply `cell_t patterns[NCH][MAX_PAT][MAX_ROWS]`? Because that's 13 × 256 × 128 × 7 = **2.9 MB**, eight times the whole pool region. Most of those patterns would be empty. With a pool, the 16,384 rows go wherever they're used: 256 patterns of 64 rows, or 128 of 128, or any mix across channels. Same idea as FM1-GM's shared note array: **a fixed budget, shared, allocated on demand**.

## 4. The row pool: allocate, compact, resize

### Allocating on first write

Reading uses `song_cell_ro`, which never allocates. Writing uses `song_cell_w`:

```c
cell_t *song_cell_w(song_t *s, int ch, int pat, int row)
{
    if (/* out of range */) return 0;
    if (s->pat[ch][pat] == PAT_NONE) {
        if (s->pool_used + s->rows > POOL_ROWS)
            song_compact(s);
        if (s->pool_used + s->rows > POOL_ROWS)
            return 0;                         /* the song is full */
        s->pat[ch][pat] = s->pool_used;
        cells_clear(&s->pool[s->pool_used], s->rows);
        s->pool_used = (uint16_t)(s->pool_used + s->rows);
    }
    return &s->pool[s->pat[ch][pat] + (uint32_t)row];
}
```

It's a **bump allocator**: new patterns go at `pool_used`, which only grows. Nothing is ever freed individually. A pattern that becomes empty again (every cell cleared) keeps its rows until the pool runs out; then `song_compact()` runs once and the write is retried.

Note `cells_clear` on allocation. `song_init()` zeroes everything *except* the pool (`mem0(s, sizeof(*s) - sizeof(s->pool))`): clearing 112 KB that nobody will read would be wasted time. A pattern's cells are made empty only when the pattern is handed out. **Initialise memory when you give it out, not when you reserve it.**

### Compaction

```c
void song_compact(song_t *s)
{
    uint32_t used = 0;
    for (;;) {
        /* find the allocated pattern with the lowest start >= used */
        ...
        if (bc < 0) break;
        if (song_pat_empty(s, bc, bp)) {
            s->pat[bc][bp] = PAT_NONE;          /* freed */
            continue;
        }
        if (best != used) {                     /* slide it down */
            for (r = 0; r < s->rows; r++)
                s->pool[used + r] = s->pool[best + r];
            s->pat[bc][bp] = (uint16_t)used;
        }
        used += s->rows;
    }
    s->pool_used = (uint16_t)used;
}
```

This is a **sliding compactor**, the simplest garbage collector there is: walk the live blocks in address order and move each one down to the first free address. Because blocks only ever move *down* and are taken in address order, a move never overwrites a block not yet moved. It's O(patterns²) because it searches for the next-lowest start each time, which is fine for a few hundred patterns and keeps the code free of any sorting.

Empty patterns are freed during the same walk. So "empty" is defined by content (`song_pat_empty`: every cell has nothing in it), not by an explicit delete. The UI never frees patterns; it clears cells, and the next compaction reclaims them.

**Compaction moves memory the audio interrupt may be reading.** That's why the UI calls `song_cell_w` with `player.lock` set (`edit_cell()` in `ui.c`, Stage 7).

### Changing the number of rows

`song_set_rows()` is a nice puzzle. After `song_compact()`, the `n` patterns sit at `0, old, 2·old, …`. They must move to `0, rows, 2·rows, …`, keeping the first `min(old, rows)` rows of each:

```c
/* front to back when they shrink, back to front when they grow
 * (so a move never lands on one not yet moved) */
for (k = rows < old ? 0 : n - 1; k >= 0 && k < n; k += rows < old ? 1 : -1) {
    ...
}
```

When patterns shrink, every destination is below its source, so go front to back (like `memmove` with a lower destination). When they grow, every destination is above, so go back to front. It's the same reasoning as `memmove`'s direction choice, applied to blocks. A small `at[]` table remembers which pattern sits at each slot `k`, so the `pat[][]` starts can be rewritten.

## 5. Instruments

Read `ins.h`:

```c
enum { INS_EMPTY, INS_FM, INS_PSG, INS_DAC };
enum { MAC_VOL, MAC_ARP, MAC_PITCH, MAC_NOISE, NMAC };
#define MACRO_LEN 32
#define MACRO_NONE 0xFF

typedef struct {
    uint8_t len;                 /* 0: the macro is off */
    uint8_t loop, rel;           /* MACRO_NONE: none */
    int8_t v[MACRO_LEN];
} macro_t;

typedef struct {
    uint8_t ar, d1r, d2r, rr;    /* 0-31, 0-31, 0-31, 0-15 */
    uint8_t sl, tl;              /* 0-15, 0-127 */
    uint8_t ks, mul, dt;         /* 0-3, 0-15, 0-7 (4-7: negative) */
    uint8_t am, ssg;
} fm_op_t;

typedef struct {
    uint8_t alg, fb, ams, pms;
    fm_op_t op[4];               /* OP1..OP4 (the algorithm's numbering, not the registers') */
} fm_patch_t;

typedef struct {
    uint8_t type;
    char name[15];
    union { fm_patch_t fm; dac_ins_t dac; } u;
    macro_t mac[NMAC];
} ins_t;
```

**An FM instrument is the chip's registers, field by field.** Algorithm, feedback, LFO sensitivities, and for each operator its envelope (attack, decay 1, decay 2, release, sustain level), total level, key scaling, multiple, detune, AM enable and SSG-EG. The ranges in the comments are the bit widths of the registers. Nothing is abstracted: a patch from a Mega Drive game, a `.tfi` file or Deflemask maps onto it one to one. Stage 4 explains what each one does to the sound.

**A PSG instrument is only macros.** The SN76489 has no timbre controls: a square wave at a pitch and a volume. Everything that makes a PSG sound interesting (a pluck, a hi-hat, an arpeggio) is the driver changing volume and pitch once per tick. A **macro** is that list of per-tick values.

**A DAC instrument** names a sample from the bank, its root note, whether it loops, and whether notes change its rate.

**The union** shares the bytes of the FM patch and the DAC settings, since an instrument is never both. The `type` field is the **tag** that says which member is valid. A tagged union is C's version of a sum type: always switch on the tag before touching the union.

### Macros: loop and release

A macro plays one value per tick from step 0. Two optional markers change that:

- **loop**: when the end is reached while the note is held, go back to `loop`.
- **rel** (release point): while the note is held, the macro stops at `rel` (or loops before it). When the note is released, it jumps past `rel` and plays the rest.

So a volume macro `15 12 10 8 8 | 6 4 2 0` with the release after the fifth step is an ADSR envelope drawn by hand: attack and decay, hold at 8 while the key is down, release when it's let go. Stage 3 shows the code that steps it. One more rule from `DESIGN.md`: a PSG note whose volume macro *loops* after its release point is cut off after `PSG_REL_MAX` ticks (4 s), so no note can sound forever with its key up.

### Defaults and the "which channel" rule

`ins_init()` builds a usable default for each type (a 2-operator-ish FM patch on algorithm 4, a DAC instrument rooted at C-4). `song_init()` then calls `presets_default_song()`, which fills instruments 0–15 with 8 FM presets, 4 PSG and 4 drums, so a new song makes sound at once.

`song_ins_ch()` answers a question the device's views, the library and the web editor all ask: "the user played instrument `ins` with the cursor on channel `ch`; which channel can actually play it?"

```c
int song_ins_ch(const song_t *s, const ins_t *in, int ins, int ch)
{
    switch (in->type) {
    case INS_DAC: return CH_FM6;                       /* drums only on FM6 */
    case INS_PSG:
        if (song_ins_noise(s, in, ins))
            return CH_NOI;
        return ch >= CH_SQ1 && ch < CH_NOI ? ch : CH_SQ1;
    case INS_FM: return ch_is_fm(ch) ? ch : CH_FM1;
    default: return ch;
    }
}
```

**One rule, in one place, used by three front ends.** The web editor calls it through the WebAssembly export `web_ins_ch`, so the desktop editor can't drift from the device.

## 6. The byte stream: from struct to file

A song is saved, sent over USB and written to `.fm1d` files as a **byte stream** made by `song_write()`. In RAM the demo song uses 5,952 rows, 41 KB of cells; as a stream it's 8,400 bytes; compressed (Stage 8) 4.6 KB.

### The writer is a callback

```c
typedef struct {
    void (*put)(void *, const uint8_t *, uint32_t);
    void *ctx;
    uint32_t n;
} wr_t;

uint32_t song_write(const song_t *s, void (*put)(void *ctx, const uint8_t *b, uint32_t n), void *ctx);
```

`song_write` doesn't know where the bytes go. The caller passes a `put` function and a context pointer. The flash saver passes a function that feeds the LZ4 packer, the link passes one that counts bytes up to an offset, the web build passes one that fills a buffer, the tests pass one that appends to an array. The return value is the length, so a `put` that does nothing measures the size. Same with `song_read` and its `get` callback, which returns the next byte or -1.

**Write serialisers against a byte sink and a byte source, never against a file or a buffer.** That one decision is why the same function serves flash, USB, files, the browser and tests.

### The format

```
"FM1D", format (1)
title (24), author (24)
region, chip, filter, ext3, tick_hz (2), speed[0], speed[1], rows, hl[0], hl[1], lfo
nord (2), loop (2), NCH
instruments: count (2), then for each non-empty one: its index, then the instrument
orders: nord × NCH pattern numbers
patterns, for each channel:
    count of non-empty patterns (2)
    for each: its number, then its rows:
        an empty run of k rows        0x80 | (k - 1)
        a row with something in it    mask, then the fields the mask names:
                                        bit 0 note, 1 ins, 2 vol, 3 fx1 (2 bytes), 4 fx2 (2 bytes)
        end of the pattern            0x40
0xEE (the end)
```

Multi-byte numbers are little-endian (`w16`: low byte first).

The row encoding is the clever part. A typical cell has a note and an instrument but no volume and no effects: with the mask it costs 3 bytes instead of 7. A row with nothing in it costs nothing on its own; a run of up to 128 empty rows costs one byte; empty rows at the end of a pattern cost nothing at all because the `0x40` marker ends it. The three marker values can't be confused with each other: masks only use bits 0–4 (values up to 31), `0x40` is bit 6, runs have bit 7.

It's also a **presence bitmap**, the same idea as Protocol Buffers' optional fields or a database's null bitmap: say which fields follow, then write only those.

Instruments and patterns are also written sparsely: only non-empty instruments, each preceded by its index, and only non-empty patterns, each preceded by its number. Writing `NCH` into the header lets a future version with more channels still read older files, which have fewer.

## 7. Reading it back without trusting it

`song_read()` reads with the same sticky-error trick as FM1-GM:

```c
static uint32_t r8(rd_t *r)
{
    int v = r->get(r->ctx);
    if (v < 0) {
        r->bad = 1;           /* sticky: every later read returns 0 */
        return 0;
    }
    return (uint32_t)v;
}
```

so the code can read a whole block of fields and check `r.bad` once.

The validation has two levels, and the distinction is worth learning.

**Values are forced into range.** Fields whose every value is meaningful once masked are simply masked:

```c
s->region = r8(&r) & 1u;
s->filter = (uint8_t)(r8(&r) % 3u);
f->alg = r8(r) & 7u;
o->tl = r8(r) & 127u;
```

A damaged byte there gives a strange sound, never a crash.

**Structure is checked and refused.** Anything that sizes or indexes memory is checked, and the whole song is refused if it's wrong:

```c
if (r.bad || s->rows < 1u || s->rows > MAX_ROWS || s->nord < 1u || s->nord > MAX_ORD ||
    nch < 1 || nch > NCH) { song_init(s); return -2; }
...
if (mc->len > MACRO_LEN) { r->bad = 1; mc->len = 0; }       /* a macro longer than its array */
...
if (row >= s->rows || (m & ~31u)) { r.bad = 1; break; }     /* a row past the end, an unknown mask bit */
...
if (!song_cell_w(s, ch, p, 0)) { r.bad = 2; break; }        /* the pool is full */
...
if (!r.bad && r8(&r) != 0xEEu) r.bad = 1;                   /* the end marker must be there */
```

Indexes that are a single byte (`k` for an instrument, `p` for a pattern) need no check: a byte can't exceed 255, and both arrays have 256 entries. That's **choosing types so that a check isn't needed**, the best kind of validation.

On any failure the song is reset to a new one (`song_init`), so the caller never sees a half-read song. The return value says why: -1 not a song, -2 damaged, -3 too big for the pool. The instrument name gets a forced terminator (`in->name[sizeof(in->name) - 1u] = 0`) so a damaged name can't run off the end when it's drawn.

**Rule: mask what can be masked, refuse what sizes or indexes memory, terminate every string, and never leave a partial result.**

### Versioning

The magic `FM1D` and the format byte `SONG_FORMAT = 1` come first. A reader that sees