How the whole firmware runs on a computer from a script, and the layers of tests that keep a chip emulator, a tracker, a flash store and a UI correct. Files: `host/drive_host.c`, `host/build_host.sh`, `host/ro_mem.h`, one scenario (`tests/scenarios/edit.fd` and `store.fd`), `tests/run_tests.sh`, and in `tests/host/`: `trk_test.c`, `fuzz_test.c`, `golden_test.c`, `cost_test.c` with `tests/cost_check.sh`. Skim `tests/ui_fuzz_test.mjs`.

Do this stage **with a terminal open**. From now on every stage is easier if you can run the app, change a line and see what happens.

By the end you should know how to make embedded code testable on a PC, and how to choose between unit tests, scenario tests, reference tests, golden tests, fuzzing and cost tests.

## 1. Run it

On Linux or macOS with a C compiler and Python 3 (Node and clang make more of the suite run):

```sh
git clone https://github.com/jartificer/fm1-trax && cd fm1-trax
tests/run_tests.sh
```

It fetches Nuked-OPN2 at a fixed commit into `build/ref/` (skip that with `NO_NUKED=1`), builds and runs everything, and prints one line per test:

```
  ok   engine
  ok   tracker
  ok   fuzz
  ok   golden
  ok   cost
  ok   storage
  ...
  ok   scenario-edit
  ...
  ok   scenario-edit-asan
  ...
  ok   web-editor
  ok   ui-fuzz
all tests passed
```

Then look in `build/scenarios/edit/`: the PNG screenshots the scenario took. And run one scenario yourself:

```sh
sh host/build_host.sh
build/host/drive_host tests/scenarios/demo.fd build/scenarios/demo
```

It ends with a line like `host: 10580 ms simulated, 660 blits, render 1.3% of real time (host CPU)`: ten seconds of the device in a fraction of a second.

## 2. The simulator: the same app, a fake world

`host/drive_host.c` is one file that does three things.

**It provides what the unity build would.** At the top:

```c
#define OM_HOST 1
#include <stdio.h> ...
#define __attribute__(x)          /* the device's section attributes mean nothing here */
```

then fake versions of the LCD functions over a 240×240 array (`fb`), the helpers `main.c` would define, and then the same includes as `main.c`: `gfx.c`, `lz4.c`, `plat.h`, `storage.c`, `plat_store.c`, `app.h`, `settings.c`, `ui.c`, `link.c`. The chips and the tracker are linked as separate units, exactly as on the device.

**It implements `plat.h`.** Buttons, keys and encoders are variables the script sets; `plat_enc()` returns and clears an accumulator; `plat_midi_in()` reads a queue the script fills; `plat_leds()` records what's lit.

**It simulates the flash under the real `storage.c`:**

```c
static uint8_t nor[0x100000];
static int st_read(uint32_t off, void *dst, uint32_t n) { memcpy(dst, nor + off, n); return 0; }
static int st_erase(uint32_t off) { memset(nor + off, 0xFF, 4096); store_writes++; return 0; }
static int st_prog(uint32_t off, const void *src, uint32_t n)
{
    if ((off & 0xFFu) + n > 256u) { fprintf(stderr, "flash: a program crosses a page at %#x\n", off); exit(1); }
    if (ro_mem(src)) { fprintf(stderr, "flash: a program ... from read-only memory\n"); exit(1); }
    for (i = 0; i < n; i++)
        nor[off + i] &= p[i];          /* programming can only clear bits */
    return 0;
}
```

This is a **faithful fake**, not a convenient one. Real NOR flash erases to 0xFF and programming can only turn 1s into 0s (`&=`), so a program over unerased data corrupts it on the device and must corrupt it here too. A program that crosses a 256-byte page wraps around on the real chip, so the fake refuses it. And `ro_mem()` (in `ro_mem.h`) checks `/proc/self/maps` to make sure the source isn't in read-only memory: on the FM-1 a `const` lives in the XIP flash, which can't be read while the flash is being programmed, and the CPU freezes until the watchdog reboots it. That exact bug happened once (see the comment in `cs_delete()`, Stage 8); now the simulator catches it. **Make your fakes fail in the same ways the real thing does.**

## 3. Time

The simulator owns the clock, so it decides how time passes:

```c
static void run_ms(uint32_t ms)
{
    for (i = 0; i < ms; i++) {
        now_ms++;
        while (audio_due_ms <= (double)now_ms) {      /* 256-frame blocks, as the device renders them */
            memset(blk, 0, sizeof blk);
            player_render(blk, 256);
            /* the master, as main_fm1.c does; WAV out; peak */
            audio_due_ms += 256.0 * 1000.0 / 44100.0;
        }
        link_service();
        if (now_ms >= ui_due) { ui_due = now_ms + 16; ui_frame(); }
        else ui_input_only();
    }
}
```

One millisecond at a time: audio blocks when they're due (every 5.8 ms), the link, then the UI frame every 16 ms or input in between, just like the device's main loop. Everything is deterministic: the same script gives the same pixels and the same samples every run, on every machine. That is what makes screenshots and audio comparable across runs, and bugs reproducible.

What it doesn't simulate: interrupts preempting the main loop at arbitrary points. The ISR runs "between" UI steps here. That's why the in-place cell editing race (Stage 3) can't be tested here, and why reasoning about contexts (Stage 1) still matters.

## 4. Scenario scripts

A scenario is a text file of commands. From `tests/scenarios/edit.fd`:

```
# editing: a new song, notes, a block copied and pasted ...
wait 300
tap HOME
tap GLO
expect view 6
turn SELECT 1
tap ENV
expect view 0
expect nord 1
tap REC
tapkey 0
tapkey 2
tapkey 4
tap REC
expect row 3
expect note0.0 42
expect note0.2 46
expect dirty 1
# rows 0..2 marked (SEL held, SELECT turned), copied (SEL), pasted at row 16 (SEL held)
turn SELECT -3
press SEL
turn SELECT 2
release SEL
expect blk 1
shot block.png
...
```

The commands are the panel (`press`, `release`, `tap`, `hold`, `tapkey`, `turn`, `spin`, `master`), the environment (`battery`, `midi`, `sysex`), outputs (`shot`, `wav`, `leds`) and checks (`expect WHAT VALUE`, with `<N`, `>N`, `!N` for bounds). `expect` reads the app's real state: `view`, `row`, `nord`, `dirty`, `note0.16` (a cell), `playing`, `free` (bytes in the store), `hanging` (Stage 3's hanging-note detector), `peak_db_max`… The list is in the `expect()` function; adding a new probe is one `else if`.

Two scenario tricks worth stealing:

- **`reboot`** forgets RAM and boots again from the simulated flash:

  ```c
  memset(&set, 0, sizeof set);
  memset(&song, 0xA5, sizeof song);           /* RAM is lost: everything from the flash */
  boot();
  ```

  Filling the song with `0xA5` rather than zeros means a bug that reads something it didn't load shows up as garbage rather than as a plausible empty value. `store.fd` saves a song and a library instrument, reboots, and checks they're back.

- **`linkcopy SRC DST`** drives the SysEx protocol (Lesson 9) exactly as the web editor does, then reads back and compares.

The simulator also stops on visual bugs: `gfx.c` calls `HOST_TEXT_CLIPPED` when text runs off the screen or out of a footer box, and the host defines it to print the text and exit. So a label that grew too long ("REAK TO ROW" instead of "BREAK TO ROW") fails the build instead of shipping. **Turn a visual rule into an assertion.**

A scenario test is a **system test**: it exercises the real UI code, the real tracker, the real chips and the real store together, the way a user would. One person can't hand-test 8 views × 14 buttons × 7 encoders after every change; scripts can.

## 5. The test layers

`tests/run_tests.sh` runs, in order:

| Test | Kind | What it proves |
| --- | --- | --- |
| `engine` (`engine_test.c`) | Reference | The YM2612 matches Nuked-OPN2 (correlation ≥ 0.99–0.999 per case, Stage 4); the PSG and the mixer do what the chips are documented to do. |
| `tracker` (`trk_test.c`) | Unit | The pool, compaction, rows, the stream round-trip, damaged streams refused, effect names fit, each effect does what it says, presets, VGM export. |
| `fuzz` (`fuzz_test.c`) | Fuzz | No input makes a loud noise or a hanging note; the safety net works. |
| `golden` (`golden_test.c`) | Characterisation | Every sample of the engine is what it was before the last optimisation. |
| `cost` (`cost_test.c` + `cost_check.sh`) | Performance | The engine hasn't got slower. |
| `storage`, `lz4`, `battery` | Unit | The store survives torn writes and spreads wear; LZ4 round-trips and rejects damage; the battery thresholds. |
| `ota-entry`, `update-loader`, `installer` | Integration | The update path (with a built package). |
| `scenario-*` | System | The whole app, from the panel. |
| `*-asan` | Sanitised | The same, under AddressSanitizer and UBSan. |
| `web-*`, `ui-fuzz` | System, fuzz | The WebAssembly build, the editor's link, random UI sessions. |

Each kind catches different bugs. Let's look at the ones you'll want to reuse.

### Unit tests with a tiny framework

`trk_test.c` uses a macro instead of a test library:

```c
static int fails, checks;
#define CHECK(c, ...)                                         \
    do {                                                      \
        checks++;                                             \
        if (!(c)) {                                           \
            fails++;                                          \
            printf("FAIL %s:%d: ", __FILE__, __LINE__);       \
            printf(__VA_ARGS__);                              \
            printf("\n");                                     \
        }                                                     \
    } while (0)
```

Twelve lines, file and line numbers, a formatted message, and it keeps going after a failure so one run shows every problem. You don't need a framework to write good C tests.

### Fuzzing for the failure that matters

`fuzz_test.c` doesn't check that songs sound *right*. It checks one property that must hold for **every** input: the output never leaves the range the device can scale without wrapping, a stop goes quiet within 200 ms, and once every key is up nothing keeps sounding. It generates random instruments (every field, every macro shape), random songs (every effect with any value), random live commands between blocks (play, stop, notes, mute, reset, editing an instrument while it plays), and damaged byte streams through `song_read`. Seeds make every failure reproducible: `fuzz_test SEEDS FIRST` runs SEEDS seeds starting at FIRST, so `fuzz_test 1 137` replays seed 137 alone.

It also tests the safety net directly: `player_test_poison()` (compiled only with `OM_HOST`) puts an absurd value in the DC blocker's state, and the test checks the net trips once, goes silent, and the keys play again.

**Property-based fuzzing finds what you didn't think of.** You state an invariant ("never louder than X", "never a hanging note"), and the machine searches for a counter-example.

### Golden tests: proving an optimisation changed nothing

Covered in Stage 4: random register logs, the mixer and random songs, every sample hashed with FNV-1a, compared against `golden.txt`. `golden_test write FILE` records new hashes, which you do only when you *mean* to change the sound.

### Cost tests: performance as a test

No host test can measure the FM-1's time. But a proxy can catch regressions: `cost_check.sh` runs `cost_test` under valgrind's callgrind, counts instructions for 400 blocks of a stress case and of the demo song, and fails if a block costs more than a limit set about 10 % above today's cost:

```sh
for c in "stress 1130000" "demo 690000"; do
    ...
    per=$(( (total - base) / 400 ))
    [ "$per" -gt "$2" ] && echo "FAIL $1: $per instructions a block (limit $2)"
done
```

Measuring with 0 blocks and with 400 and subtracting removes the start-up cost. Instruction counts are deterministic (unlike wall time), so the test never flakes. It's built with clang because the FM-1's compiler is LLVM-based and gcc counts differently. **If performance is a requirement, make it a test.**

### Sanitisers

The whole app and the fuzzer run a second time compiled with `-fsanitize=address,undefined`. A one-byte write past a UI buffer is silent on the device and in a normal build; AddressSanitizer stops at the exact line. UBSan catches signed overflow and misaligned access. It costs nothing but CPU time, and it's the best value of all the layers.

## 6. One rule for the host build: same arithmetic

Both `build_host.sh` and `run_tests.sh` pass `-ffp-contract=off`:

```sh
# the FM-1 has no fused multiply-add; the host build must compute the same samples
CFLAGS="-O2 -Wall -Wextra -Wdouble-promotion -ffp-contract=off"
```

A PC compiler may fuse `a * b + c` into one FMA instruction, which rounds once instead of twice and gives a slightly different float. The FM-1 can't, so its floats differ in the last bit, and a pitch or a filter coefficient computed on the host would differ from the device's. Turning contraction off makes host and device compute the same bits. `-Wdouble-promotion` warns when a `float` silently becomes a `double` (the FM-1's FPU is single precision, so a stray `1.0` instead of `1.0f` would pull in a slow software double routine). **When the host is your test bench, make it compute like the target.**

## 7. What to take away

- Hide hardware behind an interface; implement it once for the device and once as a scriptable fake.
- Make fakes faithful: flash that only clears bits, page limits, read-only sources.
- Own the clock in the simulator; run deterministically and faster than real time.
- Script the UI like a user; check real state; take screenshots; turn visual rules into assertions.
- Poison memory on a simulated reboot.
- Use each kind of test for what it's good at: unit, reference, golden, fuzz, cost, system, sanitised.
- A twelve-line `CHECK` macro is enough of a framework.
- Make the host's arithmetic match the target's.

## 8. Exercises

1. Run `tests/run_tests.sh`. Open three screenshots from `build/scenarios/` and find the script lines that took them.
2. Write a scenario of your own: start a new song, enter a four-note pattern on SQ1 with instrument 8, play it, take a screenshot while it plays, check `playing 1`, stop, check `hanging 0`.
3. Add an `expect` probe to `drive_host.c` (locally, don't commit) that returns the current instrument's type, and use it in your scenario.
4. Break something on purpose: in `song_read`, remove the `if (row >= s->rows ...)` check. Which tests catch it? Run the fuzz test under ASan and read the report.
5. Why does `reboot` fill `song` with 0xA5 instead of zeros? Think of a bug that zeros would hide.
6. `cost_check.sh` subtracts a 0-block run from a 400-block run. What would go wrong with only the 400-block run if you made start-up slower?
7. Design a simulator for a device of your own choosing: what's in your `plat.h`, what does your fake flash refuse, and how does your script language look?

Next stage: the user interface, which you can now drive from scripts.

---

← [[Stage 5: The PSG and the mixer|Stage-5-The-PSG-and-the-mixer]] · [[Contents|Home]] · [[Stage 7: The UI|Stage-7-The-UI]] →
