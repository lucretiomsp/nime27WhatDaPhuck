# What da PhucK? — Implementation section (draft)

> Draft of the technical core of the paper: the C shim (libphuck), its Pharo
> binding, and the PhuckLang DSL. Target length: ~2 pages in the NIME template.
> `[TODO]` marks facts or numbers to confirm before submission.

---

## 3. Implementation

Phuck embeds the ChucK virtual machine in a running Pharo image. It has three
layers (Figure 1):

1. **libphuck**, a small C shim that wraps the ChucK core, together with its
   compiler, unit generators (UGens) and realtime audio driver, in one
   shared library;
2. **PhuckFFI**, the uFFI binding to that library and a thin object-oriented
   facade (`PhuckVM`, `PhuckShred`);
3. **PhuckLang**, a Pharo DSL that turns a graph of Pharo objects into ChucK
   source code.

```
 Pharo image                                              libphuck (C ABI)
 ┌───────────────────────────────┐                       ┌──────────────────────────┐
 │ PhuckLang  (CkSinOsc => CkDac) │ ─ asPhuck ─▶ ChucK src │                          │
 │        │                      │                       │  ChucK VM + compiler     │
 │ PhuckVM / PhuckShred          │ ── compile / set ───▶ │  UGens, STK, chugins     │
 │        │                      │ ◀── poll (req, events,│                          │
 │ LibPhuck (uFFI, generated)    │      console, scope)  │  RtAudio ─▶ audio thread │
 └───────────────────────────────┘                       └──────────────────────────┘
        Figure 1 – Phuck layers. Arrows from right to left are polled, never called back.
```

### 3.1 libphuck: a C shim over ChucK

ChucK is written in C++ and exposes no stable C interface, so a Pharo FFI
cannot call it directly. libphuck (`phuck.h`/`phuck.cpp`, under 300 lines of
C++) follows two existing ChucK hosts: the command-line host
(`chuck_main.cpp`), for how a `ChucK` instance, the `ChuckAudio` RtAudio
wrapper and the audio callback that calls `ChucK::run()` fit together; and the
WebChucK host (`chuck_emscripten.cpp`), for an `extern "C"` API over the
globals. The resulting API has 37 functions and follows two rules, both
written in the header:

- **Only C types cross the boundary**: an opaque `phuck_t*` (one VM plus shim
  state), `int64_t`, `double`, `float*` and `const char*`. That makes it easy
  to bind from any FFI. We generate the Pharo binding automatically with
  pharo-cig.
- **Nothing ever calls back into Pharo.** ChucK delivers all asynchronous
  results on its audio thread: global reads, event broadcasts, console output.
  The shim stores them in C-side slots and queues, and Pharo *polls* them. The
  realtime thread therefore never enters the image's interpreter, garbage
  collector or process scheduler, and a busy or paused image cannot cause an
  audio dropout. This is the shim's most important design decision.

**Lifecycle and parameters.** `phuck_new` creates the VM. The
`phuck_set_param_*` calls (sample rate, channel counts, `VM_HALT`) must come
before `phuck_init`/`phuck_start`. Pharo keeps the VM alive with no shreds
(`VM_HALT = 0`), so it behaves like a server that is always listening.

**Code.** `phuck_compile_code` and `phuck_compile_file` compile and spork in
one step and return the new shred id, or 0 on error.
`phuck_remove_shred` queues a `CK_MSG_REMOVE` VM message, the same way the
web host does, so the removal is applied on the audio thread.

**Two audio modes.** With `phuck_audio_start`, the shim opens the default
device through ChucK's own RtAudio wrapper, and the device callback calls
`ChucK::run`. With `phuck_run(in, out, frames)`, the caller pulls interleaved
blocks itself. We use this second mode for offline rendering and for unit
tests, which need no sound card. `ChuckAudio` is a process-wide singleton, so
the shim records which VM owns the device and lets a new VM take it over from
one that was never released. This happens often during live coding, when a
VM handle is lost on an image restart.

**Globals.** Setters for int, float, string and float arrays, plus
`signal`/`broadcast` for events, are fire-and-forget and take effect at the
next audio block. Getters are asynchronous in ChucK. The shim turns them into
a *request → poll → read → free* protocol: `phuck_request_float` allocates a
`phuck_req_t` and passes the pointer itself to ChucK as the callback id. The
callback, running on the audio thread, writes the value and sets an atomic
`ready` flag.

**Events from ChucK to Pharo.** `phuck_listen_event` registers a permanent
listener for a global event. On every broadcast, the listener increments an
atomic counter. Pharo reads the counter with `phuck_event_count` and can tell
from its change how many events arrived since its last read.

**Console and log.** ChucK's console callbacks carry no user data, so the
shim routes them through a one-entry registry: the most recently created VM
receives the output. It keeps two buffers, each guarded by a mutex and capped
at 1 MB: `chout`/`cherr` output, and the VM log (`<<< >>>` prints, compiler
errors, "sporking incoming shred"). Pharo empties them with
`phuck_read_output` and `phuck_read_log`. Compiler error messages reach
Pharo through the log.

**Scope.** After each `run`, the shim copies a mono mix of the output into a
lock-free ring buffer of 2¹⁶ frames, with no lock and no allocation on the
audio thread. `phuck_read_scope` copies out the most recent frames and
returns the total number of frames written so far. If that total has not
changed, no new audio has arrived. This is enough for a waveform display in
the image at almost no cost.

**Build and distribution.** A single CMake file compiles `phuck.cpp`, the
ChucK core (from a checkout of `ccrma/chuck` at any git ref), liblo and
RtAudio into one shared library. It uses ChucK's pre-generated parser, so
bison and flex are not needed. CI builds three binaries: a universal
`libphuck.dylib` for Apple Silicon and Intel, a `libphuck.so` checked to need
nothing newer than glibc 2.31 and to link both ALSA and PulseAudio (and so
PipeWire), and a `phuck.dll` with a static runtime. Each build then runs a C
test that renders a `SinOsc` offline, changes its frequency through a global
and measures the resulting pitch from zero crossings. The Metacello baseline
copies the binaries next to the image, and installing Phuck needs no C
toolchain.

### 3.2 PhuckFFI: the VM as a Pharo object

pharo-cig generates `LibPhuck` from `phuck.h`, one method per C function.
Users never call it directly. `PhuckVM`, a singleton, hides the setup order,
the polling and the buffer handling:

```smalltalk
ck := PhuckVM uniqueInstance.                 "boot VM + open sound card"
shred := ck run: 'global float freq; 320 => freq;
  TriOsc s => dac; while (true) { freq => s.freq; 10::ms => now; }'.
ck setValue: 440 parameter: 'freq'.            "live, from Pharo"
shred replace: '... SqrOsc t => dac; ...'.     "hot-swap, same object"
```

The facade adds three things for live coding:

- **Typed globals without type annotations.** Each time `PhuckVM` compiles
  code, it scans the source for `global (int|float|string) name`
  declarations. `setValue:parameter:` then picks the matching C setter, so
  passing the Integer `440` to a `float` global does the right thing. For
  globals it has not seen, it falls back to the class of the Pharo value.
- **Shreds that keep their identity.** `run:` answers a `PhuckShred`, and
  `replace:` compiles the new code *before* removing the old shred. A compile
  error raises a Pharo error, with the ChucK message taken from the log, and
  the music keeps playing. The shred object stays the same, so references to
  it held by a GUI or sequencer stay valid.
- **Image-session safety.** The C handle is tied to the Pharo session. After
  an image restart, `uniqueInstance` silently creates a fresh VM instead of
  using a dangling pointer. `PhuckVM offline` builds a VM with no sound card
  for tests and rendering.

### 3.3 PhuckLang: writing ChucK from Pharo objects

PhuckLang lets a Pharo programmer build ChucK programs with Pharo objects and
messages instead of string concatenation. It reuses ChucK's own `=>` as a
Pharo binary message, and `asPhuck` prints the ChucK source:

```smalltalk
osc := (CkSqrOsc new label: 'myOsc') freq: 220.
osc gain: CkSlider new.
vm run: (osc => CkDac new) asPhuck.
vm setValue: 0.3 parameter: 'myOscGain'.
```
```chuck
global float myOscGain;
SqrOsc myOsc => dac;
220 => myOsc.freq;
while (1) { myOscGain => myOsc.gain; 1::ms => now; }
```

**Structure.** A program is a *Composite* of parts: a `CkChain` is one line
of connected UGens, a `CkShred` is a sequence in time, and a `CkProgram`
groups parts and is built with `,`. A *Builder* (`CkGraphWriter`) visits the
parts through double dispatch and assembles the output in fixed sections:
globals, classes, body, inits, sporked shreds, and a main loop that keeps the
program and its shreds alive. Each writer owns the variable names of its
program (`sin1`, `lpf2`, or a user label checked against ChucK keywords).
The same Pharo UGen can therefore appear in several programs, and a UGen
already declared is printed by name. This gives feedback paths and shared
modulators for free.

**The value decides when a parameter is evaluated.** A setter only stores
its value. When the program is printed, the value itself decides which
section its line goes into:

| Value in Pharo | Generated ChucK | When it runs |
|---|---|---|
| `Number` | `0.5 => sqr1.gain;` | once, at init |
| `CkExpr` (`440 + (lfo last * 200)`) | the same expression | every loop period |
| `CkSlider` | `global float …` + copy in loop | every period, set from Pharo |
| `CkSequence` (`#(10 5 20) ckEvery: 1 second`) | a sporked shred over a ChucK array | in ChucK, independent of Pharo |

Pharo arithmetic on getters (`lfo last`) builds an expression tree, using the
*Interpreter* pattern. A UGen that is only read is attached to `blackhole`,
so it keeps computing samples even though nothing hears it. The loop period
is 1 ms unless the user sets another with `every:`.

**Shreds by recording.** A `CkShred loop: [:t | …]` block is not translated.
Pharo *runs* it once, while a recorder is bound in a dynamic variable. Every
UGen setter ends in a single `param:put:` that hands the value to the current
recorder. Outside a shred this is a Null Object, which simply stores the
value. Inside the block it is a recorder, which stores the setter call as a
statement instead. `t wait:` records `… => now`. As a result, Pharo control
flow (`do:`, `timesRepeat:`, random choices) is *unrolled* into a fixed ChucK
sequence: the full Pharo language acts as a pattern generator, while timing
stays sample-accurate in ChucK. A `loop:` that never waits is rejected before
it can lock up the VM.

**Extending the UGen set.** `CkChugen tick: [:in | in * in * in]` generates
a `class … extends Chugen` with a per-sample `tick` function. Subclassing
`CkChugraph` and implementing the template method `buildFrom:to:` produces
one reusable `extends Chugraph` class per Pharo class. Inside such classes a
`CkClassBodyWriter` subclass of the writer refuses, by polymorphism, what a
ChucK class cannot contain: sliders, the main loop, and references to UGens
outside the class. `CkChugraphRef ugenClass: 'NRev'` gives access to any
ChucK built-in, chugin or user `.ck` class that PhuckLang does not model.

**Testing.** About 100 SUnit tests cover the shim, the facade and the DSL
`[TODO: confirm count]`. For PhuckLang, `CkChainTest` checks the generated
text, and `CkChainRunTest` compiles that text in a real `PhuckVM offline`.
Every example in the documentation is therefore known to be valid ChucK.

### 3.4 Current limitations

- Shred status is not observable: a shred that ends by itself inside ChucK is
  not reported to Pharo.
- Console output goes to the most recently created VM only.
- Shreds have no ChucK-side control flow (`if`, `for`), because Pharo loops
  are unrolled.
- Chugen ticks keep no state between samples and cannot call `Math.*`.
- Sliders are always `float` and start at 0.
- Many STK UGens still lack typed setters, so they must be reached through
  `param:put:`.
