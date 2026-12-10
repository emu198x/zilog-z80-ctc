# zilog-z80-ctc

The Zilog Z80 CTC (Z8430) counter/timer circuit, as a Rust crate you can use
on its own.

| Crate | Registry |
|---|---|
| [`emu198x-zilog-z80-ctc`](https://github.com/emu198x/zilog-z80-ctc/tree/main/crates/emu198x-zilog-z80-ctc) | [crates.io](https://crates.io/crates/emu198x-zilog-z80-ctc) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Memotech MTX and Sord M5 use it.

## What it models

The crate models the four counter/timer channels and their interrupt
daisy chain:

- **Timer mode:** a prescaler divides the system clock by 16 or 256. A timer
  can start at once or wait for an external edge.
- **Counter mode:** the prescaler is bypassed and the down-counter decrements
  on each active edge of the channel's `CLK/TRG` input.
- **Registers:** the control word, the time constant, the interrupt vector
  and a read of the live down-counter.
- **Outputs:** the `ZC/TO` pulse, and the `INT` output with the vectored,
  daisy-chained interrupt priority between the four channels.
- **State:** saving and loading.

The caller steps it once per system-clock cycle, which is the Z80 T-state on
these machines. The crate owns no bus and makes no callbacks. The host
decodes the port base, passes the channel number, wires `INT` to the Z80, and
calls `acknowledge` and `reti` itself. The Z80 exports no RETI signal, so
detecting `RETI` is the host's job.

The crate models the Z8430. The source does not mention other revisions or
variants of the chip, and I have not checked whether any behaves differently.

## Using it

```rust
use emu198x_zilog_z80_ctc::Ctc;

let mut ctc = Ctc::new();
ctc.write(0, 0x00); // channel 0, D0 = 0: interrupt vector base
ctc.write(0, 0x85); // control word: interrupt on, timer, divide by 16, time constant follows
ctc.write(0, 0x04); // time constant
for _ in 0..(16 * 4) {
    ctc.tick(); // one system-clock cycle
}
if ctc.interrupt() {
    let vector = ctc.acknowledge(); // the host does this during interrupt acknowledge
    ctc.reti(); // and this when it sees RETI
    let _ = vector;
}
```

The [API documentation](https://docs.rs/emu198x-zilog-z80-ctc) is on docs.rs.

## How it is checked

The checks are unit tests in
[`src/lib.rs`](https://github.com/emu198x/zilog-z80-ctc/blob/main/crates/emu198x-zilog-z80-ctc/src/lib.rs).
The crate documentation says the crate was written from the Zilog Z8430
specification and cross-checked against the chapter on timers and counters in
*Z80 Microprocessor* (Macmillan, 1988), which reproduces the Zilog Z80 CTC
Technical Manual (1982). It says no earlier implementation existed to compare
with.

| Area | Checked against |
|---|---|
| Reset state, counter mode on `CLK/TRG` edges, vector encoding, daisy-chain priority, `ZC/TO` pulses, external-trigger timers, software reset, live counter reads, saved state | Unit tests that name no outside source |

No test here compares the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Azilog-z80-ctc),
where this chip's issues carry the `chip:zilog-z80-ctc` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **Interrupt latency.** The Memotech MTX issue records that MEMU's CTC
  passes eight count, vector and RETI observations, but that the exact delay
  from a `CLK/TRG` edge to the interrupt is still unqualified. MEMU's
  interface has no pin-level edge selection, so it cannot settle that. The
  issue is open.
  ([emu198x#267](https://github.com/emu198x/emu198x/issues/267))
- **Channels 1 and 2 on the Sord M5.** Their time constants are not yet
  qualified against observations of the machine, nor is the phase between
  the CTC and the video chip.
  ([emu198x#2541](https://github.com/emu198x/emu198x/issues/2541))
- **No outside comparison.** The crate was a fresh write. I have no
  reference implementation or recording to compare its timing with.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine, include the register sequence and
the clock, and say what real hardware does and how you know: a manual page, a
recording, or a test.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/zilog-z80-ctc/blob/main/crates/emu198x-zilog-z80-ctc/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
