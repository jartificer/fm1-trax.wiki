The SN76489 PSG (square waves and noise, rendered without aliasing by a box filter), then `mdsnd.c`, which turns the YM2612's 53,267 Hz and the PSG into one 44.1 kHz stereo stream, plays samples on the DAC, filters like a real console and feeds the scopes. Files: `firmware/src/dsp/psg.h`, `firmware/src/dsp/psg.c`, `firmware/src/dsp/mdsnd.h`, `firmware/src/dsp/mdsnd.c`.

By the end you should be able to render band-limited square waves cheaply, resample between two unrelated clocks, and write one-pole filters and a DC blocker in fixed point.

## 1. The SN76489 in one paragraph

The PSG has three square-wave channels and one noise channel. Each tone channel is a 10-bit down-counter: it counts down at clock/16 (223.7 kHz on an NTSC console), and every time it reaches zero it reloads the period and flips its output. So the frequency is `clock / (32 × period)`. Each channel has a 4-bit attenuation in 2 dB steps (15 = off). The noise channel shifts a 16-bit LFSR at one of three fixed rates or at tone channel 3's rate, as white noise (two taps) or "periodic" noise (one tap, a buzzy pitched tone). That's the whole chip.

## 2. Writing it: latch and data bytes

The chip has one 8-bit port. A byte with bit 7 set is a **latch** byte: it selects one of 8 registers (bits 4–6) and carries 4 bits of data. A byte with bit 7 clear is a **data** byte for whichever register was latched last: the high 6 bits of a period.

```c
void psg_write(psg_t *p, uint8_t v)
{
    if (v & 0x80u) {                                 /* latch + data */
        p->latch = (v >> 4) & 7u;
        r = p->latch;
        if (r & 1u)            p->vol[r >> 1] = v & 15u;                     /* odd registers: volumes */
        else if (r == 6u)    { p->noise = v & 7u; p->lfsr = 0x8000; }        /* noise control */
        else                   p->period[r >> 1] = (p->period[r >> 1] & 0x3F0u) | (v & 15u);  /* low 4 bits */
        return;
    }
    /* data byte: the latched register */
    ...
        p->period[r >> 1] = (p->period[r >> 1] & 15u) | ((v & 0x3Fu) << 4);  /* high 6 bits */
}
```

That's why the driver in Stage 3 writes a pitch as two bytes (`0x80 | n << 5 | (per & 15)`, then `per >> 4`) and a volume as one. Writing the noise control resets the LFSR, as on the real chip, which is why a new note on NOI rewrites the noise mode: it restarts the noise pattern so drums sound the same every hit.

## 3. The aliasing problem

The chip's counters change state 223,722 times a second. We need 44,100 samples a second. The naive approach takes the chip's output at each output sample's moment. That's **point sampling**, and for a square wave it's terrible: a square wave's edges carry harmonics far above 22 kHz, and point sampling folds them back down as **aliasing**, inharmonic whistles that move the wrong way when the pitch slides. High notes sound out of tune and dirty.

The right answer is to **low-pass filter before sampling**. The simplest low-pass filter is a box: each output sample is the *average* of the signal over its whole duration. For a signal that only takes the values +1 and −1, that average is exact and cheap: add up how long it was +1 and how long −1.

## 4. The reference: step the chip, average

`render_steps()` does exactly that, one chip step at a time:

```c
static void render_steps(psg_t *p, int32_t *out, uint32_t n)
{
    for (s = 0; s < n; s++) {
        uint32_t need = p->step;              /* chip steps per output sample, Q16 (about 5.07) */
        ...
        while (need) {
            uint32_t left = (1u << 16) - p->frac, take = need < left ? need : left;
            for (i = 0; i < PSG_NCH; i++)
                acc[i] += p->out[i] * (int32_t)(take >> 4);     /* level x time at that level */
            den += (int32_t)(take >> 4);
            p->frac += take; need -= take;
            if (p->frac >= (1u << 16)) { p->frac = 0; tick(p); }   /* a whole chip step: advance it */
        }
        for (i = 0; i < PSG_NCH; i++) {
            int32_t v = acc[i] * VOL[p->vol[i]] / den;           /* the average, times the volume */
            ...
        }
    }
}
```

`p->step` is the number of chip steps per output sample in Q16 (223,722 / 44,100 ≈ 5.07). `p->frac` is how far into the current chip step we are. The loop takes time in pieces up to the next chip step, adds `level × duration` to each channel's accumulator, and steps the chip at each boundary. Partial steps at both ends of an output sample are weighted by how much of them fall inside it. The result is the **exact** box-filtered value.

The Q16 step is computed by long division in `psg_reset()`, a bit at a time, because the FM-1's compiler has no 64-bit division helper. `q16_div()` in `mdsnd.c` does the same. Watch for this pattern: on small CPUs, `(a << 16) / b` overflows 32 bits, and 64-bit arithmetic may not exist.

## 5. The fast path: work from the edges

The reference does a lot of work per output sample: five or so chip steps, each looping over four channels. `psg_render()` computes the same numbers differently: a channel's level changes only at its **edges**, so instead of stepping the chip, work out where the edges fall inside this output sample and weight the levels between them.

```c
/* The same samples as render_steps, a channel at a time: an output sample covers a few chip steps
 * (5 at 44.1 kHz), and a channel changes level only at its own events, so each channel's box-filter
 * sum is its level times the weights between its events. */
#define PRE(t) (w0 + 4096 * (int32_t)((t) - 1u))
```

For each output sample: `w0` is the weight up to the first chip step, each further whole step weighs 4096 (65536 >> 4), and `w` is the sample's total. `PRE(t)` is the weight covered by the time step `t` happens. For a tone channel whose counter `c` will run out at step `t = c`, then every `period` steps after:

```c
} else if (t > nt) {                            /* no edge in this sample: one level all the way */
    acc[i] = o * w;
    p->count[i] = (uint16_t)(c - nt);
} else {
    for (; t <= nt; t += per) {                 /* an edge at each step t */
        a += o * (PRE(t) - last);               /* the level up to the edge */
        last = PRE(t);
        o = -o;                                 /* flip */
    }
    acc[i] = a + o * (w - last);                /* the level after the last edge */
}
```

Most of the time, for most notes, there's no edge in a given output sample (a tone at 440 Hz has an edge every 50 output samples), and the whole channel costs one multiply. The noise channel works the same way, with its LFSR shifting at its counter's events. Same result as the reference, bit for bit: the golden hashes (Stage 6) were recorded from the engine before this fast path existed, and still match. When the chip is far faster than the output rate (more than 30 steps per sample, which doesn't happen at 44.1 kHz), it falls back to `render_steps`.

**The lesson is general: when a signal is piecewise constant, compute with its change points, not its steps.** Event-driven simulation, run-length encoding and "dirty rectangles" are the same idea.

### The volume table

```c
/* 2 dB a step, 8192 full scale, 15 off */
static const int16_t VOL[16] = {8192, 6507, 5168, 4105, 3261, 2590, 2057, 1634,
                                1298, 1031, 819, 650, 516, 410, 326, 0};
```

Each entry is the previous × 10^(−2/20) ≈ 0.794. A table instead of a `pow()` at run time, with the chip's own curve.

## 6. `mdsnd.c`: the console around the chips

`md_t` bundles everything the Mega Drive's sound hardware does around the two chips:

```c
typedef struct {
    opn2_t fm;
    psg_t psg;
    md_dac_t dac;                      /* the sample a driver would be feeding to register 0x2A */
    uint32_t out_hz, fm_hz;
    uint32_t fm_step;                  /* FM samples per output sample, Q16 */
    uint32_t fm_pos;                   /* Q16: how far between fm_prev and fm_next */
    int32_t fm_prev[2], fm_next[2];
    int32_t lp[2], lp_a;               /* output low-pass: state, coefficient Q14 */
    int32_t dc[2], dc_x[2];            /* DC blocker: state (x256), last input */
    int8_t scope[MD_NCH][MD_SCOPE];
    void (*log)(void *ctx, int kind, int port, uint8_t reg, uint8_t val);   /* a VGM writer (or NULL) */
    ...
} md_t;
```

and every register write from the driver goes through it:

```c
void md_fm(md_t *m, int port, uint8_t reg, uint8_t val)
{
    opn2_write(&m->fm, port, reg, val);
    if (m->log)
        m->log(m->log_ctx, MD_LOG_FM, port, reg, val);
}
```

One choke point for writes means one place to hang a **hook**: the VGM exporter (Lesson 9) and the stage view's register heat map (Stage 7) are both just functions plugged into `m->log`. This is the **observer** pattern with a single function pointer and a context pointer, C's closure.

## 7. Two clocks: resampling the FM

The YM2612 makes 53,267 samples a second, the output needs 44,100. For each output sample, `md_render` advances an FM position by `fm_step` (53,267 / 44,100 ≈ 1.208 in Q16), makes FM samples as the position crosses whole numbers, and **linearly interpolates** between the last two:

```c
m->fm_pos += m->fm_step;
while (m->fm_pos >= (1u << 16)) {           /* crossed an FM sample: shift the pair */
    m->fm_pos -= (1u << 16);
    m->fm_prev[0] = m->fm_next[0];
    m->fm_next[0] = fmb.l[f] * FM_GAIN;
    ...
}
/* 32-bit products only: the step is 17 bits at most, the position 14 */
f = m->fm_prev[c] + (((m->fm_next[c] - m->fm_prev[c]) * (int32_t)(m->fm_pos >> 2)) >> 14);
```

Linear interpolation is a crude resampler (it lets some aliasing through), but the YM2612's own output is already band-limited by the console's filter (next section), and anything better would cost far more cycles. The comment about 32-bit products matters: the difference is up to ~17 bits and the position is cut to 14 bits so the product fits in 32. **On a small CPU, budget your bits before you multiply.**

### Chunks: generate ahead, then consume

`md_render` works in chunks of up to 64 output samples. For each chunk it first counts how many FM samples the chunk will need (`nf`), runs the DAC stream for each of them, and calls `opn2_render()` once for all of them. Then it walks the output samples, consuming the precomputed FM samples. This is what lets the YM2612 use its fast block path (Stage 4): it's handed `nf` samples to make at once, with no register write in between (the driver's writes happen between `md_render` calls, at ticks).

### The DAC stream

On a real console, the Z80 feeds samples to register 0x2A in a timed loop. `md_dac_play()` sets up that loop's state: the sample data, its length, a loop point, and a Q16 step (the sample's rate / the FM rate). `dac_step()` advances it once per FM sample and writes the byte into the chip's DAC register when the position reaches a new byte. Because the DAC is advanced per FM sample, it's in step with the chip exactly as the hardware would be, and the VGM log can record each DAC write at its precise time.

## 8. Mixing and the console's filters

For each output sample:

```c
int32_t ps = psg[s] * 2 / 5;                        /* the PSG at the console's measured level */
int32_t v = f + ps;                                  /* FM (interpolated) + PSG */
m->lp[c] += ((v - m->lp[c]) * m->lp_a) >> 14;        /* one-pole low-pass */
m->dc[c] += (m->lp[c] - m->dc_x[c]) * 256 - m->dc[c] / 2048;   /* DC blocker */
m->dc_x[c] = m->lp[c];
y = m->dc[c] / 256;
```

### The low-pass: the Model 1 sound

`y += (x − y) × a` is a **one-pole low-pass filter** (an exponential moving average, an RC circuit in software). `a` near 1 lets everything through; small `a` smooths heavily. The coefficient comes from the cutoff frequency:

```c
/* one pole: Model 1 (VA0-VA6) about 3.4 kHz, Model 2 about 8 kHz, as measured on consoles */
m->lp_a = (int32_t)((1.0f - exp_neg(6.2831853f * FC[filter] / (float)m->out_hz)) * 16384.0f);
```

`a = 1 − e^(−2π·fc/fs)` is the standard formula for matching an RC filter's cutoff. It's computed once, in float, then used as a Q14 integer in the loop. The original Mega Drive's output stage rolls off around 3.4 kHz, which is a big part of its warm, dull sound; the later Model 2 is brighter; "none" is a clean emulator sound. The song chooses.

### The DC blocker

`y[n] = x[n] − x[n−1] + R·y[n−1]` with R = 1 − 1/2048 is a **DC blocker**: a high-pass filter with a cutoff of a few hertz. It removes the constant offset (the ladder effect adds +4 per channel even in silence, Stage 4), just as the real console's output capacitors do. Without it the output would sit off-centre, and starting or stopping would click.

The state is kept ×256 (`dc` in 1/256ths). With R so close to 1, the term `dc / 2048` would round to zero for small values if the state were kept in plain units, and the filter would never settle back to exactly 0. **When a filter's coefficient is close to 1, keep its state with extra fractional bits.**

## 9. Scopes and meters

While mixing, `md_render` keeps the last 128 samples of each channel (every second sample, `scope_div`) in `scope[][]`, and a per-channel peak in `peak[]`. The UI draws them (the channel headers' scopes, the stage view) without ever touching the audio path: it just reads the arrays. They're written by the ISR and read by the UI with no lock; the worst case is a scope drawn with one stale sample.

## 10. What to take away

- Point-sampling a square wave aliases; box-filter it by integrating level × time over each output sample.
- For piecewise-constant signals, compute from the change points.
- Keep the slow, obvious reference implementation; prove the fast one matches it.
- Long division in Q16 when the CPU has no 64-bit divide; budget bits before multiplying.
- Route every write through one function so hooks (logging, export, visualisation) are free.
- Resample between clocks with a fractional position; generate a chunk of source samples ahead, then consume.
- One-pole low-pass `y += (x − y)·a` with `a = 1 − e^(−2πfc/fs)`; DC blocker `y = x − x' + R·y'` with extra fractional bits in the state.

## 11. Exercises

1. Compute the PSG period for A4 (440 Hz) on NTSC. What's the lowest note the PSG can play? Check against `psg_period()` in `player.c`.
2. A tone with period 2 flips every 2 chip steps. Is it audible? What does the box filter make of it at 44.1 kHz? (Drivers use period 0 or 1 to play samples through the volume register: why does that work?)
3. In `psg_render`, why is a whole chip step worth 4096 and not 65536?
4. Compute `lp_a` for the Model 1 filter at 44.1 kHz. Then the gain of that filter at 1 kHz, 3.4 kHz and 10 kHz.
5. Replace the DC blocker's ×256 state with plain units on paper. Starting from `dc = 10`, `x` constant, what does `dc` do over time?
6. Write a box-filtered square wave oscillator of your own (float is fine) and compare it by ear with a point-sampled one at 4 kHz, sliding up.

Next stage: how all of this is run and tested on a computer.

---

← [[Stage 4: The YM2612|Stage-4-The-YM2612]] · [[Contents|Home]] · [[Stage 6: The simulator and tests|Stage-6-The-simulator-and-tests]] →
