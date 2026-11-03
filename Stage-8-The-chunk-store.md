How 256 songs and a library of 384 instruments live in about 258 KB of NOR flash: a log-structured chunk store that survives power cuts and spreads wear, LZ4 compression on top, and the containers the app puts in it. Files: `firmware/src/storage.c` (the A/B half briefly, the chunk store half in full), `firmware/src/lz4.c`, `firmware/src/app/settings.c`, `firmware/src/app/plat_store.c`, and `tests/storage_test.c`, `tests/host/lz4_test.c`.

By the end you should be able to write a power-safe flash store with versioning and garbage collection, and a bounds-checked decompressor.

## 1. NOR flash rules

Everything here follows from how the FM-1's SPI NOR flash behaves:

- **Erase** works on 4 KiB sectors and sets every bit to 1. It's slow (tens of milliseconds) and, on this device, keeps interrupts off (Stage 1 explains why `st_erase` silences the audio first).
- **Program** works on 256-byte pages and can only turn 1s into 0s. You can program a page once after an erase, or program it again only if every change is 1 → 0.
- **Wear.** Each sector survives a limited number of erases (typically 100,000). Erase the same sector for every save and it dies first.
- **Power can go at any moment**, in the middle of an erase or a program.

FM1-GM gave each song a fixed area and wrote new versions into free sectors. FM1-TRAX has variable-size songs (a few hundred bytes to tens of KB compressed), 256 of them, plus 24 library banks. Fixed areas would waste most of the flash. So it uses a different design.

## 2. The settings: A/B copies (inherited)

The top half of `storage.c` is FM1-GM's store for small fixed objects (the settings and the panel calibration). Each object has two sectors. A save erases the copy that isn't current, writes the payload, then writes a 32-byte header **last**:

```c
typedef struct {
    uint32_t magic;
    uint16_t type, slot;
    uint32_t seq, len, crc, rsv[2];
    uint32_t hcrc;
} st_hdr_t;
```

The header is the **commit record**: until it's written, the new copy doesn't exist as far as the loader is concerned. On load, the valid copy with the higher `seq` wins. A power cut at any point leaves either the old copy (header not yet written) or the new one. After writing, `st_save` reads the copy back and returns -7 if it doesn't verify, so a failing or write-protected chip can't report SAVED. The FM1-GM wiki's Stage 6 walks through it in detail; read it there if this is new to you.

## 3. The chunk store: the idea

Every sector of the data area that isn't the panel's (71 sectors: 0x97000–0xDBFFF and two at 0xDE000) is cut into **chunks** of 256 bytes, one flash page each. So 71 × 16 = 1,136 chunks.

```c
#define CS_HDR 20u
#define CS_PAY (256u - CS_HDR)     /* 236 bytes a chunk */

typedef struct {
    uint16_t magic, obj;
    uint32_t gen;                  /* the version: a global number, each save the next */
    uint16_t part, nparts;         /* nparts: in the last part; 0 in the others */
    uint16_t len, rsv;             /* this part's bytes */
    uint32_t crc;                  /* of the header before it and the payload */
} cs_hdr_t;
```

An **object** (a song slot 0–255, a library bank 256–279, the link's scratch object 511) is a sequence of bytes of any length. Saving it writes a **new version** into free chunks: part 0, part 1, …, each with the object number, the version number (`gen`) and its part number, and the last part also carries the number of parts. Each chunk is written **whole in one page program**: header, payload and CRC together. Nothing is ever overwritten in place.

At boot, the store reads every chunk header and decides, for each object, which version is current: **the newest version whose parts are all present and valid**. A save cut by a power failure leaves an incomplete version (its last part, the one carrying `nparts`, was never written), which is ignored, so the previous version stays current.

This is a **log-structured** store: writes only append, and a version becomes current by being complete. Log-structured file systems (JFFS2, F2FS), databases' write-ahead logs and SSD firmware all use the same idea, because it fits flash: append is cheap and safe, overwrite isn't.

Old versions, torn saves and anything another firmware left behind are **dead** chunks. When free chunks run out, a sector full of dead ones is erased: **garbage collection**.

## 4. The index in RAM

Reading 1,136 headers on every lookup would be slow, so `cs_scan()` builds an index once, at boot:

```c
static uint16_t cs_obj[CS_N];    /* each chunk: its object, or CS_FREE (erased) / CS_DEAD */
static uint16_t cs_part[CS_N];   /* its part, bit 15: it's the last */
static uint32_t cs_gen[CS_N];    /* its version */
static uint32_t cs_cur[CS_NOBJ]; /* each object's current version, 0: none */
static uint32_t cs_size[CS_NOBJ];
```

About 9 KB for the chunks and 4 KB for the objects, in `.pool`. The scan:

```c
for (c = 0; c < CS_N; c++) {
    if (cs_load(c, &h, &e)) {                 /* not a valid chunk */
        cs_obj[c] = e ? CS_FREE : CS_DEAD;    /* all 0xFF: free; anything else: dead */
        continue;
    }
    cs_obj[c] = h.obj; cs_part[c] = h.part | (h.nparts ? 0x8000u : 0u); cs_gen[c] = h.gen;
    if (h.gen > cs_top) cs_top = h.gen;
}
for (c = 0; c < CS_N; c++) {                  /* each object: its newest complete version */
    o = cs_obj[c];
    if (o >= CS_NOBJ || !(cs_part[c] & 0x8000u) || cs_gen[c] <= cs_cur[o]) continue;
    if (cs_complete(o, cs_gen[c], &b)) { cs_cur[o] = cs_gen[c]; cs_size[o] = b; }
}
```

`cs_load` checks the magic, the ranges and the CRC; a chunk that fails is either erased (all 0xFF, so free) or dead. Only a "last part" can start a version, and `cs_complete` checks that every part from 0 to `nparts - 1` exists. `cs_top`, the highest version seen, makes the next save's version number larger than any on the flash: a **monotonic counter recovered from the data itself**, so nothing else needs to store it.

A chunk is "live" if it belongs to its object's current version, or to the version being written right now:

```c
static int cs_live(uint32_t c)
{
    uint32_t o = cs_obj[c];
    if (o >= CS_NOBJ) return 0;
    return cs_gen[c] == cs_cur[o] || (cs_w.open && o == cs_w.obj && cs_gen[c] == cs_w.gen);
}
```

Everything else that isn't free is dead. Note there's no list of dead chunks to maintain: **liveness is derived** from `cs_cur`. Saving a new version makes the old one dead just by changing one number.

## 5. Writing: stream in, commit at the end

The API is a stream, so the app never needs the whole object in RAM:

```c
int cs_wopen(uint32_t o);                     /* a new version: gen = ++cs_top */
int cs_write(const void *src, uint32_t n);    /* fills a 236-byte buffer; each full one is a chunk */
int cs_wclose(void);                          /* the last part, with nparts: then it's current */
void cs_wabort(void);
```

`cs_write` flushes a chunk whenever the buffer is full **and more bytes follow**: the last part is always written by `cs_wclose`, because only then is it known to be the last. `cs_flush` writes one chunk:

```c
static int cs_flush(int last)
{
    while (cs_free_n() <= CS_RESERVE)                 /* keep a sector's worth free */
        if ((rc = cs_reclaim()) != 0) return rc;
    c = cs_take();                                    /* a free chunk from the cursor */
    /* header + payload + CRC into cs_pg, 0xFF elsewhere */
    cs_obj[c] = CS_DEAD;                              /* until it reads back right */
    if ((rc = st_prog(cs_addr(c), cs_pg, 256u)) != 0) return rc;
    if (cs_load(c, &chk, &e) || chk.gen != h.gen || chk.part != h.part) return -7;
    cs_obj[c] = h.obj; cs_part[c] = ...; cs_gen[c] = h.gen;
    ...
}
```

Two habits worth copying:

- **Mark before you act.** The chunk is marked dead in the index *before* programming, and only becomes the object's after it reads back correctly. If anything fails in between, the index never claims a chunk that isn't right.
- **Verify every write.** Read it back, check the CRC and the identity.

`cs_wclose` then sets `cs_cur[obj] = gen` in RAM. On the flash, the commit already happened: it was writing the last part.

## 6. Garbage collection and wear levelling

When free chunks run low, `cs_reclaim()` picks a sector to erase:

```c
/* the sector with the most dead chunks (then the fewest live ones; then the one the cursor wrote
 * longest ago) is erased, its live chunks copied out first */
for (k = 1; k <= CS_NSEC; k++) {
    s = (cs_next / CS_PER + k) % CS_NSEC;              /* starting after the cursor */
    count live and dead chunks in s;
    if (dead > best_dead || (dead && dead == best_dead && live < best_live)) best = s;
}
```

Then it **compacts** that sector: each live chunk is copied to a free chunk elsewhere (the same 256 bytes, byte for byte), and the sector is erased. Notice:

- **The free chunks of the victim are marked dead first**, so `cs_take()` can't pick them as copy targets: they're about to be erased.
- **A copy is the same chunk.** Same object, version and part. If power fails after the copy but before the erase, there are two identical chunks; `cs_complete` and `cs_fetch` don't mind duplicates (`cs_fetch` even tries the next copy if one is bad). So compaction is power-safe without any extra bookkeeping. **Make the intermediate states of an operation valid states**, and you don't need a journal.
- **`CS_RESERVE = 16`** free chunks (one sector) are always kept, so there's always room to move a victim's live chunks. Without the reserve, a full store could deadlock: no free chunk to copy into, so no sector can be erased, so no free chunk.

**Wear levelling** comes from two simple choices. Allocation (`cs_take`) walks forward from a **cursor** (`cs_next`) round the whole store, so new chunks spread over every sector instead of refilling the first free one. And the victim search starts just after the cursor, so among equally good sectors, the one written longest ago is erased first. The test writes 40 × 1,136 saves and counts erases per sector: 79 to 80. **Simple rules, measured by a test**, beat a clever algorithm nobody measures.

## 7. Reading and deleting

`cs_open(obj)` / `cs_read(dst, n)` stream the current version back, part by part. `cs_fetch()` finds the next part by scanning the index (O(chunks) per part, fine for 1,136 chunks) and checks its CRC again on the way. `cs_r_epoch` increments on every open, so a reader interrupted by another (the link and the UI share the one reader) can tell its position is gone and start again.

Deleting can't erase, because the sector holds other objects' chunks. Instead it uses the one write NOR allows on programmed data, **clearing bits**: it programs the chunks' 2-byte magic to 0x0000, which makes them invalid. And it does it in a careful order:

```c
for (pass = 0; pass < 2u; pass++)           /* the older versions, then the object */
    for (c = 0; c < CS_N; c++)
        if (cs_obj[c] == o && (pass == 1u) == (cs_gen[c] == cs_cur[o])) {
            st_prog(cs_addr(c), zero, 2u);
            cs_obj[c] = CS_DEAD;
        }
```

Older versions first, the current one last. If power failed after killing the current version but before the older ones, the next boot would find an older complete version and **resurrect a song the user deleted**. In this order, a cut delete leaves either the current version (as if not deleted yet) or nothing. The test "... stays deleted (no older version comes back)" checks it.

And there's a war story in a comment:

```c
/* in RAM, never const: a const is in the XIP flash, which cannot be read while it is being
 * programmed (on the FM-1 that froze the CPU until the watchdog rebooted it) */
static uint8_t zero[2];
```

A `static const uint8_t zero[2]` would be in flash, and the flash driver would try to read it while programming the flash. The host simulator now catches that whole class of bug (`ro_mem()`, Stage 6).

## 8. LZ4 compression

On top of the store, `settings.c` compresses songs with LZ4 (`lz4.c`). LZ4 is an LZ77-family compressor designed for speed: a stream of **sequences**, each "copy `L` literal bytes, then copy `M` bytes from `offset` bytes back in the output".

```
token:   high nibble = literal length (15 = more bytes follow), low nibble = match length - 4
[more literal length bytes: 255, 255, ..., <255]
literals
offset:  2 bytes, little-endian
[more match length bytes]
```

### The compressor

```c
while (n >= 13u && i < n - 12u) {
    uint32_t h = lz4_hash(lz4_rd32(src + i)), cand = lz4_table[h];
    lz4_table[h] = (uint16_t)i;
    if (cand == 0xFFFFu || lz4_rd32(src + cand) != lz4_rd32(src + i)) { i++; continue; }
    /* a match: extend it, emit the literals since the last match and the match */
    ...
}
```

Hash the next 4 bytes, look up where those 4 bytes were last seen, and if they really match (hashes collide), extend the match as far as it goes. It's **greedy** (takes the first match found) and uses a 4,096-entry table of positions. `lz4_hash` is Knuth's multiplicative hash: multiply by 2654435761 (close to 2³² / φ) and keep the top 12 bits, which spreads similar inputs across the table. The format's end rules (the last 5 bytes are always literals, no match starts in the last 12) are respected.

Why does it work so well on songs? The `.fm1d` stream is full of repetition: patterns with similar rows, instruments with similar parameters. The demo song's 8,400-byte stream compresses to about 4.6 KB.

### The decompressor checks everything

```c
if (lit > n - i || lit > cap - o) return -1;      /* literals: inside both buffers */
...
if (n - i < 2u) return -1;                         /* the offset is there */
...
if (!off || off > o || m > cap - o) return -1;     /* the match: inside what's been written, and fits */
for (k = 0; k < m; k++, o++)
    dst[o] = dst[o - off];                          /* byte by byte: overlapping copies repeat */
```

Every length is checked against the space left in **both** buffers, written as subtractions on the trusted side so they can't overflow (the same rule as FM1-GM's song parser). An offset of 0 or one reaching before the start of the output is refused. The match copy is byte by byte on purpose: with `off < m` the source overlaps the destination, and that's how LZ4 encodes runs ("copy 100 bytes from 1 back" repeats one byte 100 times). `memcpy` would be wrong there.

`tests/host/lz4_test.c` round-trips random and structured data and feeds damaged blocks to the decoder. `tools/lz4blk.py` and the web editor have the same compressor, so songs packed anywhere unpack anywhere.

## 9. The containers: songs and library banks

Read the header of `settings.c`:

```
A song in flash: "FDS1", its title (24 bytes, for the song list), then its byte stream
(song_write) in LZ4 blocks of up to 4096 bytes: [raw length u16][packed length u16][bytes],
a packed length equal to the raw one meaning stored as is; a raw length of 0 ends it.
A library bank: "FDL1", then its 16 instruments as the song stream has them (ins_write).
```

**The title is stored uncompressed, up front**, so the song list can show 256 titles by reading 28 bytes of each object (`slot_read_info`) without unpacking anything. Put what you list by at the front, outside the compression.

**Packing streams.** `song_packed()` passes `pk_put` as `song_write`'s sink. `pk_put` fills a 4 KiB buffer; each time it's full, `pk_block()` compresses it and emits `[raw][packed][bytes]`, or the raw bytes if compression didn't help. So the whole song never has to exist uncompressed in one buffer: Stage 2's callback design pays off again. `song_save_slot()` connects it to the store:

```c
static void sv_put(void *ctx, const uint8_t *b, uint32_t n)
{
    if (!sv_err)
        sv_err = plat_obj_write(b, n);       /* the first error sticks; later writes are skipped */
}
int song_save_slot(int slot)
{
    if ((rc = plat_obj_wopen(OBJ_SONG(slot))) != 0) return rc;
    sv_err = 0;
    song_packed(&song, sv_put, 0);
    if (sv_err) { plat_obj_wabort(); rc = sv_err; }
    else rc = plat_obj_wclose();
    slot_read_info(slot);
    return rc;
}
```

`song_write` → `pk_put` → `pk_block` → `sv_put` → `cs_write` → `cs_flush` → `st_prog`: a pipeline of sinks, each with a small buffer, none holding the whole thing.

**Unpacking pulls.** `song_load_slot()` gives `song_read` the getter `up_get`, which pulls the next block from the store when its buffer runs out, decompresses it, and returns bytes one at a time. Damage anywhere (a bad block header, a decompression error, a short read) sets `up.bad`, and the load fails as a whole: the song becomes a new one.

**Library banks** are 16 instruments each, so storing one instrument rewrites its bank (16 × ~60 bytes). `lib_cache` keeps the last bank read in RAM so browsing the library doesn't hit the flash for every entry, and is invalidated (`lib_forget`) when the link changes a bank behind its back.

**Boot.** `song_boot_load()` scans the store, picks the slot in the settings (or the first used one if it was deleted), and loads it, or the demo song on a brand-new device.

## 10. Testing a store: torn writes and wear

`tests/storage_test.c` runs `storage.c` over a simulated NOR (erase to 0xFF, program with `&=`, no page wrap, no read-only source) with one more feature: **fault injection**.

```c
static int fail_after = -1;            /* torn-write injection: stop after N programs */
static int st_prog(uint32_t off, const void *src, uint32_t n)
{
    if (fail_after == 0) return -9;    /* the power is gone */
    if (fail_after > 0) fail_after--;
    ...
}
```

Then, for n = 1, 2, 3, … programs, it starts a 6-chunk save, cuts it after n programs, "reboots" (`cs_scan`), and checks that the object is the old version, or the new one only once all its chunks were written: never neither, never the new one too early. Other checks: 256 songs and the 24 banks fit; 3,000 resaves in a nearly full store and every object loads after a reboot; an object too big is refused and leaves the store as it was; a foreign store (another firmware's leftovers) is reclaimed; deletes stay deleted; and the wear test. **A store is only as power-safe as the cut points you've tested.** Systematically cutting after every single write is how you test them all.

## 11. What to take away

- Design for the medium: erase big, program small, bits only clear, wear out, lose power any time.
- Append new versions; a version is current when it's complete; the newest complete version wins.
- Write each record whole with its own header and CRC; recover counters and indexes from the data at boot.
- Derive liveness from "current version" instead of tracking dead records.
- Mark before acting, verify after writing.
- Keep a reserve so garbage collection can always make progress; make compaction's intermediate states valid.
- A moving cursor for allocation and victim choice spreads wear; measure it.
- Delete in the order that can't resurrect old data; clear bits instead of erasing.
- Never program from a source the flash itself holds.
- Compress in blocks with a stored fallback; check every length in the decoder against both buffers.
- Put list metadata in front, uncompressed. Stream through a pipeline of small buffers.
- Test power safety by cutting after every write.

## 12. Exercises

1. How many chunks does an 8,400-byte stream take uncompressed? The 4.6 KB compressed song? What's the overhead of the 20-byte headers in each case?
2. A save of a 5-chunk object is cut after the third chunk. List what's on the flash and what `cs_scan` decides. Then the same, cut after the fifth.
3. Why must `cs_write` not flush a full buffer when no more bytes follow? What would go wrong for an object of exactly 236 bytes?
4. Remove `CS_RESERVE` on paper. Construct a sequence of saves that leaves the store unable to reclaim anything.
5. In `cs_delete`, swap the two passes. Describe the power cut that resurrects a deleted song.
6. Decode this LZ4 block by han