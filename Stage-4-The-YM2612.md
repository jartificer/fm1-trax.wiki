How a Yamaha YM2612 turns register writes into samples: operators, phase, the log-sine trick, envelopes, algorithms, feedback, the LFO, and the 9-bit output; then how the emulator is made fast without changing a single sample. Files: `firmware/src/dsp/opn2.h` (all of it), `firmware/src/dsp/opn2.c` (all of it, ~760 lines), and `tests/host/engine_test.c` (`run_ours`, `run_nuked`, `match`, `compare`).

This is the hardest stage. Take it in three sittings: sections 1–5 (one operator), 6–9 (a channel and the chip), 10–12 (making it fast and proving it right).

By the end you should understand FM synthesis the way the chip does it, in integers and logarithms, and know how to optimise an emulator against a bit-exact reference.

## 1. FM synthesis in five minutes

An **operator** is a sine oscillator with its own envelope. The trick of FM (strictly, phase modulation) is that one operator's output can be added to another's **phase**:

```
out = sin(phase_carrier + k × sin(phase_modulator))
```

If the modulator runs at the same frequency as the carrier, the result is still periodic at that frequency, but no longer a sine: it's richer, with harmonics whose strength grows with `k` (the modulator's level). Change the modulator's frequency ratio and you get different harmonic series (whole-number ratios sound like instruments, odd ones like bells). Change the modulator's envelope and the timbre changes over time: bright attack, mellow decay, the essence of an electric piano or a slap bass.

The YM2612 has **6 channels × 4 operators**. Each channel picks one of 8 **algorithms**: which operators modulate which, and which are heard (the **carriers**). Operator 1 can also modulate itself (**feedback**), which turns a sine towards a sawtooth or noise.

Each operator has: a frequency **multiple** (MUL) and **detune** (DT) relative to the channel's pitch; a **total level** (TL, its attenuation); and an envelope: **attack rate** (AR), **decay rate** (D1R), **sustain level** (SL, where decay stops), **sustain rate** (D2R, a slower second decay), **release rate** (RR), and **key scaling** (RS: higher notes get faster envelopes). These are exactly the fields of `fm_op_t` in Stage 2.

## 2. The structure of `opn2.c`

The emulator is a C port of the OPN2 part of **ymfm** (Aaron Giles's emulator, BSD-3-Clause, its licence is at the top of the file), whose model is checked against **Nuked-OPN2**, a transistor-level emulation of the real chip. So the tables and formulas are the chip's own; the structure is new.

```c
typedef struct {
    uint8_t reg[0x200];        /* the registers as written: port 0 at 0x000, port 1 at 0x100 */
    opn2_ch_t ch[6];
    uint32_t env_counter, lfo_counter;
    uint8_t lfo_am; int8_t lfo_pm;
    uint8_t dirty;             /* channels whose registers changed */
    uint8_t keys_dirty;        /* a key request may have changed */
    uint8_t chip;              /* YM2612 or YM3438 */
    uint16_t dac;              /* 9 bits */
    ...
    int16_t out[6];            /* each channel's last output, for scopes */
} opn2_t;
```

The public API is four functions:

```c
void opn2_reset(opn2_t *c, int chip);
void opn2_write(opn2_t *c, int port, uint8_t reg, uint8_t val);
void opn2_clock(opn2_t *c, int32_t *l, int32_t *r);           /* one sample at the chip's rate */
void opn2_render(opn2_t *c, uint32_t n, ..., int32_t *l, int32_t *r, ...);   /* n samples, faster */
```

One `opn2_clock` call is one of the chip's own samples: its master clock / 144, which is 53,267 Hz on an NTSC Mega Drive. The chip doesn't know about 44.1 kHz; Stage 5 resamples.

## 3. Writing a register: store, mark, compute later

```c
void opn2_write(opn2_t *c, int port, uint8_t reg, uint8_t val)
{
    uint32_t idx = ((uint32_t)port & 1u) << 8 | reg;
    if (!port) {
        if (reg == 0x2A) { c->dac = (c->dac & 1u) | ((val ^ 0x80u) << 1); return; }   /* DAC sample */
        if (reg == 0x2B) { c->dac_en = val >> 7; return; }                            /* DAC enable */
        ...
    }
    if ((reg & 0xF0u) == 0xA0u) {          /* frequencies: the high byte latches */
        latch = 0xB8u | ((reg >> 3) & 1u);
        if (reg & 4u)
            c->reg[latch] = val & 0x3Fu;   /* A4-A6: held in a latch */
        else {
            c->reg[idx] = val;             /* A0-A2: written, and the latch with it */
            c->reg[idx | 4u] = c->reg[latch];
        }
        c->dirty |= (the channel's bit);
        return;
    }
    c->reg[idx] = val;
    if (reg >= 0x30u && (reg & 3u) != 3u)
        c->dirty |= 1u << ((reg & 3u) + 3u * port);    /* an operator or channel register */
    if (idx == 0x28u) { /* key on/off: set the operators' key requests, keys_dirty = 1 */ }
    ...
}
```

A write does almost nothing: it stores the byte and sets a **dirty bit** for the channel. The expensive part, working out phase steps, envelope rates and so on from the raw bits, happens at the start of the next sample, in `begin()` → `prepare_ch()`, once per channel however many registers were written. A driver loading a patch writes 26 registers in a row; with this design the derived values are computed once, not 26 times. **Lazy recomputation with a dirty flag**: you'll see it in every emulator and every game engine.

The frequency latch is the chip's real behaviour: A4 (block and high bits) is held until A0 (low bits) is written, so the pitch changes atomically. The emulator copies the latch into `reg[idx | 4]` when A0 arrives. Without it, a driver writing A4 then A0 would produce one sample at a wrong pitch.

## 4. One operator, part 1: the phase

`prepare_ch()` caches each operator's **phase step**:

```c
static uint32_t phase_step(const opn2_t *c, uint32_t ch, const opn2_op_t *o, int32_t pm)
{
    uint32_t fnum = (o->block_freq & 0x7FFu) << 1, block, s;
    /* ... LFO pitch modulation adjusts fnum here (section 9) ... */
    block = (o->block_freq >> 11) & 7u;
    s = (fnum << block) >> 2;               /* F-number scaled by the octave */
    s = (uint32_t)((int32_t)s + o->detune) & 0x1FFFFu;
    return (s * o->mul2) >> 1;               /* times the multiple; mul2 = 2 x MUL, or 1 for MUL 0 (x 1/2) */
}
```

Every sample, `phase += step`. The phase is a 20-bit number in 10.10 fixed point: the top 10 bits are the position in the sine wave (1,024 steps per cycle), the bottom 10 accumulate fractions. That's a **numerically controlled oscillator** (NCO), the same thing as a DDS chip or a wavetable synth's phase accumulator. The frequency is `step × 53,267 / 2^20` Hz.

`mul2` stores the multiple doubled so that MUL = 0, which means ×½ on the chip, is the integer 1: **scale a fraction away so the arithmetic stays in integers**.

**Detune** is a small signed offset added to the step, from a table indexed by the **key code** (the block and the top bits of the F-number). Higher notes get a bigger detune, so the beating between operators stays musical across the keyboard. The key code also drives key scaling of envelope rates.

## 5. One operator, part 2: the log-sine trick

A real sine and a real multiplication per operator per sample would have been far too expensive for a 1988 chip. Yamaha did it with two small ROMs and an adder.

The output of an operator is `sin(phase) × envelope_gain`. Take logarithms: `log(sin) + log(gain)`. Multiplication becomes addition. The chip stores **attenuations** (negative logs) everywhere: the envelope is an attenuation, TL is an attenuation, and a ROM gives the attenuation of the sine:

```c
/* the chip's quarter log-sine ROM: -log2(sin) as 4.8 fixed point */
static const uint16_t SIN_ATT[256] DSP_HOT_DATA = { 0x859, 0x6c3, 0x607, ... 0x000 };
/* the exponent ROM: 10-bit mantissas, implicit 0x400, shifted up by 2 */
static const uint16_t POWER[256] DSP_HOT_DATA = { X(0x3fa), X(0x3f5), ... X(0x000) };
```

Then:

```c
static int32_t op_out(const opn2_op_t *o, uint32_t phase, uint32_t am)
{
    uint32_t s, idx, v;
    if (o->env > EG_QUIET) return 0;               /* too quiet to matter */
    idx = phase & 0x3FFu;                           /* 10 bits: one cycle */
    s = SIN_ATT[((idx & 0x100u) ? ~idx : idx) & 0xFFu];     /* quarter wave, mirrored */
    v = s + (env_att(o, am) << 2);                  /* log(sin) + log(gain): add */
    v = (uint32_t)POWER[v & 0xFFu] >> (v >> 8);     /* back from logs: 2^-(v/256) */
    return (idx & 0x200u) ? -(int32_t)v : (int32_t)v;        /* second half: negative */
}
```

Walk through it:

1. **Symmetry shrinks the ROM.** A sine cycle is four copies of a quarter. Bit 8 of the index says "second or fourth quarter": read the table backwards (`~idx`). Bit 9 says "second half": negate at the end. So 256 entries cover 1,024 positions.
2. **Add in the log domain.** `SIN_ATT` is in units of 1/256 of a factor of 2 (about 0.0235 dB). The envelope attenuation is 10 bits in units four times bigger, hence `<< 2`. One integer addition multiplies the sine by the envelope.
3. **Exponentiate with a table and a shift.** `2^-(v/256)` splits into the fractional part (`v & 0xFF`, a table of 256 mantissas) and the integer part (`v >> 8`, a right shift, since each whole unit halves the value). The result is a 13-bit magnitude; with the sign, the operator's output is 14 bits.

This is the most transferable idea in the chip: **when multiplication is expensive and you have logs, add**. Log-domain arithmetic is how the chip got 24 operators out of 1980s silicon, and it's the same reason audio meters, decibels and floating point exist.

Because these tables are the real chip's ROMs (read from die photos by the people behind Nuked-OPN2 and ymfm), the operator's quantisation and rounding are the chip's too. That's what "sample-accurate" buys: not just the right timbre, the right *grit*.

## 6. The envelope generator

Each operator's envelope is a 10-bit attenuation, `env`: 0 is full volume, 0x3FF silence. It moves through four states:

```c
enum { EG_ATTACK, EG_DECAY, EG_SUSTAIN, EG_RELEASE };
```

**Rates.** Each state has a rate 0–63, worked out in `prepare_ch()` from the register (5 or 4 bits) doubled, plus a key-scaling bonus:

```c
ks = kc >> ((c->reg[0x50u + r] >> 6) ^ 3u);                     /* RS 0..3: how much the note speeds it up */
o->rate[EG_ATTACK]  = eff_rate((reg 0x50 & 31) * 2, ks);
o->rate[EG_DECAY]   = eff_rate((reg 0x60 & 31) * 2, ks);
o->rate[EG_SUSTAIN] = eff_rate((reg 0x70 & 31) * 2, ks);
o->rate[EG_RELEASE] = eff_rate((reg 0x80 & 15) * 4 + 2, ks);   /* RR has 4 bits: x4 + 2 */
```

**The clock.** The envelope doesn't step every sample. A global counter runs, and an operator with rate `r` steps when the counter's low bits line up with its rate's shift (`shift = rate >> 2`): high rates step on most counts, low rates once in thousands. Then the amount comes from a table of 8-step patterns, `EG_INC[rate]`, picked by more counter bits, so that rates between powers of two get an uneven but averaged step. The chip also clocks the envelope only on two samples out of three (`env_counter` skips a value every third increment), which `clock_rest()` reproduces:

```c
if (((++c->env_counter) & 3u) == 3u)
    c->env_counter++;
envclk = (c->env_counter & 3u) == 0;
```

These are odd-looking details, and they are exactly the ones that make envelope timing match the hardware.

**Attack is exponential, decay is linear (in dB).**

```c
if (o->state == EG_ATTACK) {
    if (rate < 62u)
        o->env = (uint16_t)(o->env + (((uint32_t)~o->env * inc) >> 4));   /* moves by a fraction of what's left */
} else {
    e = o->env + inc;                                                     /* a fixed number of dB */
    ...
}
```

In attack, each step removes a fraction of the remaining attenuation (`~env` is `-env - 1`, so the step is negative and proportional to the distance to 0), so the attenuation falls quickly then slowly. In decay and release, attenuation rises by a constant amount: constant dB per step, which in linear amplitude is an exponential fade, how natural sounds die away. Rates 62–63 make attack instant (`start_attack` sets `env = 0`).

**Transitions** happen at the next clock: attack ends at `env == 0`, decay ends at the sustain level (`SL` converted: 0–14 in 3 dB steps, 15 means "the bottom": `sl |= (sl + 1) & 0x10` turns 15 into 31), then the sustain state decays at D2R until a key-off starts release.

**Key on/off** only flips a request bit (`keyon`). At the start of the next sample, `begin()` compares the request with the operator's current `key` and starts attack or release on a change. That's why the driver needs its one-sample gap between key-off and key-on (Stage 3).

**SSG-EG** (`clock_ssg`) is a mode borrowed from the AY-3-8910's envelope: when the attenuation crosses 0x200, the envelope repeats, holds, or flips direction, making looping "wah" shapes. It has quirks (4× decay speed, inversion) that `clock_env` and `env_att` reproduce. Read it last.

## 7. A channel: algorithms and feedback

Now four operators, connected. The 8 algorithms are encoded in a compact bit field:

```c
/* each algorithm: bit 0 OP2's input (0 none, 1 OP1), bits 1-3 OP3's, 4-6 OP4's
 * (0 none, 1 OP1, 2 OP2, 5 OP1+OP2, 6 OP1+OP3, 7 OP2+OP3), 7-9 OP1, OP2, OP3 sound too */
#define ALG(o2, o3, o4, c1, c2, c3) ((o2) | ((o3) << 1) | ((o4) << 4) | ((c1) << 7) | ((c2) << 8) | ((c3) << 9))
static const uint16_t ALGS[8] = {
    ALG(1, 2, 3, 0, 0, 0),   /* 0: 1 -> 2 -> 3 -> 4, a stack */
    ALG(0, 5, 3, 0, 0, 0),   /* 1: (1 + 2) -> 3 -> 4 */
    ...
    ALG(0, 0, 0, 1, 1, 1)};  /* 7: four sines added */
```

and evaluated with a beautiful indexing trick in `clock_rest()`:

```c
out[0] = 0;                                           /* "no input" */
out[1] = op_out(&op[0], phase0 + mod_from_feedback);  /* OP1 */
out[2] = op_out(&op[1], phase1 + (out[alg & 1] >> 1));        /* OP2, modulated by out[0] or out[1] */
out[5] = out[1] + out[2];
out[3] = op_out(&op[2], phase2 + (out[(alg >> 1) & 7] >> 1)); /* OP3, by 0, 1, 2 or 1+2 */
out[6] = out[1] + out[3];
out[7] = out[2] + out[3];
res = op_out(&op[3], phase3 + (out[(alg >> 4) & 7] >> 1)) >> 5;   /* OP4, by any of them */
if (alg & 0x080u) res = clampi(res + (out[1] >> 5), -257, 256);   /* OP1 heard too */
if (alg & 0x100u) res = clampi(res + (out[2] >> 5), -257, 256);
if (alg & 0x200u) res = clampi(res + (out[3] >> 5), -257, 256);
```

The `out[]` array holds every possible modulation input: nothing, each operator, and the three sums of two that the algorithms use. Each operator's input is then just `out[some bits of alg]`. **No `switch` over eight algorithms, no branches: the algorithm is data that selects array elements.** The operators are evaluated in order 1, 2, 3, 4, which works because in every algorithm an operator only takes input from lower-numbered ones.

The modulation input is halved (`>> 1`) before it's added to the phase: the chip's modulation depth. Carriers are reduced from 14 bits to 9 (`>> 5`) and summed with clamping to the chip's 9-bit range.

**Feedback** uses the average of OP1's last two outputs, scaled by the feedback setting:

```c
h->fb[0] = h->fb[1];
h->fb[1] = h->fb_in;                                   /* OP1's output, one and two samples ago */
mod = fbk ? (h->fb[0] + h->fb[1]) >> (10u - fbk) : 0;
```

Averaging two samples is the chip's own: it stabilises the feedback loop, which would otherwise oscillate at high settings.

## 8. The output: pan, the DAC, and the ladder effect

```c
if (ch == 5u && c->dac_en)
    res = (int32_t)(int16_t)(c->dac << 7) >> 7;        /* the DAC replaces channel 6 */
if (c->mute & (1u << ch)) res = 0;
c->out[ch] = (int16_t)res;
if (c->chip == OPN2_YM2612) {
    sl += ladder((h->pan & 0x80u) ? res : 0);
    sr += ladder((h->pan & 0x40u) ? res : 0);
} else { ... }                                          /* YM3438: no ladder */
```

- **The DAC.** When register 0x2B's top bit is set, channel 6's FM output is replaced by the 8-bit value last written to 0x2A (shifted to 9 bits). That's how Mega Drive games play drum samples: the Z80 writes 0x2A thousands of times a second. `(int16_t)(x << 7) >> 7` is a **sign extension** of a 9-bit value: shift its sign bit up to bit 15, then arithmetic-shift back.
- **Pan** is just two enable bits per channel. No balance, no volume: left, right, both or neither.
- **The ladder effect.** The YM2612's 9-bit DAC has a defect: there's an offset step around zero, as if every non-negative value were 4 higher and every negative one 3 lower. Quiet sounds get a distortion this way, the gritty sound of a Model 1 Mega Drive. `ladder()` models it in one line. The YM3438 (the chip in later consoles) fixed it; the song's chip setting picks which. A channel with its pan bit off still adds `ladder(0) = 4`: the offset is there even in silence (the DC blocker in Stage 5 removes it).

## 9. The LFO

One LFO for the whole chip (register 0x22: on/off and one of 8 rates):

```c
static int32_t lfo_clock(opn2_t *c)
{
    if (!(c->reg[0x22] & 8u)) { c->lfo_counter = 0; c->lfo_am = 0x3F; return 0; }
    sub = c->lfo_counter++ & 0xFFu;
    if (sub >= LFO_MAX[c->reg[0x22] & 7u])
        c->lfo_counter += 0x101u - sub;            /* the rate: skip the rest of a 256-step lap */
    c->lfo_am = (c->lfo_counter >> 8) & 0x3F;       /* a triangle for AM */
    if (!((c->lfo_counter >> 14) & 1u)) c->lfo_am ^= 0x3Fu;
    pm = (c->lfo_counter >> 10) & 7u;                /* 8 steps for PM, mirrored and signed */
    ...
}
```

Each channel picks how much of it to take: AMS (amplitude, added as attenuation to operators with AM enabled) and PMS (pitch). The pitch modulation isn't a multiplication: `PM_SHIFTS` gives, for each depth and step, two right shifts of the F-number's top 7 bits whose sum is added to the F-number. **Shifts and adds instead of multiplies**, again.

The phase step with PM depends on the LFO's current step, so `clock_rest()` caches it per operator (`pm_at`, `pm_step`) and recomputes only when the LFO moves to a new step, which is rare compared to the sample rate.

## 10. Making it fast: `opn2_render`

`opn2_clock()` computes one sample for the whole chip: for each channel, for each operator, update envelope and phase, then evaluate the algorithm. It's correct and readable, and too slow for the FM-1 when six channels play. `opn2_render()` computes the same samples a block at a time (up to 160), in a different order:

1. **The chip-wide things first, for the whole block.** For each sample `k`: the timers, the envelope clock (`blk.go[k]`, `blk.cnt[k]`) and the LFO (`blk.pm[k]`, `blk.am[k]`). These don't depend on the operators, so they can be computed in a tight loop of their own.
2. **Then one operator at a time, through the whole block** (`op_block`). Its envelope and phase don't depend on the other operators, only on the chip-wide values just recorded. It writes two arrays: the phase index and the attenuation at each sample.
3. **Then the channel's algorithm, sample by sample**, from those arrays (`op_rec` is `op_out` reading the precomputed attenuation).

Why is this faster on the same CPU?

- **Locality.** One operator's state (phase, step, envelope, rates) stays in CPU registers for 160 iterations instead of being loaded and stored every sample.
- **Idle operators are skipped.** An operator released and fully attenuated can't be heard until a key-on, and a key-on never happens inside a block (it's a register write, which ends the block). `op_idle()` detects it and `op_block` fills its attenuation with `SILENT` at once. Most of the time most operators are idle.
- **Work only when something changes.** `op_block` recomputes the attenuation only when the envelope or SSG-EG moved it (`moved`), which at low rates is rarely; otherwise it reuses `base`.
- **A whole channel idle is skipped**: `live` is the longest any operator runs; after it, the channel outputs 0 without evaluating anything.

There are cases where the block method would be wrong: **CSM** (timer A keying channel 3 on at an arbitrary sample) and the sample right after a CS