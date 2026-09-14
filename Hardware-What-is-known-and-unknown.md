# Real hardware: what is known and unknown

> **This page owns:** an honest inventory. **Nothing in this project has been tried on a real
> machine.**

Every result on this wiki comes from an emulator. That is not a disclaimer at the bottom of a
page — it is the most important thing to know before reading any of the practical guides, because
several parts of the current setup exist *only* because it is an emulator.

A page listing the unknowns is worth more than no page and much more than a confident one.

---

## Status

| | |
|---|---|
| NT booted on a real Network Server | **never attempted** |
| The HAL run on real silicon | **never** |
| The emulator validated against a real machine | partly — see below |

---

## What is likely to transfer

Reasonable confidence, because it is derived from documentation and from real firmware rather
than from the emulator's behaviour:

- **The HAL's understanding of the hardware.** Register maps, the interrupt routing and the
  address map came from Apple's developer notes and chip manuals, not from watching the emulator.
- **The ABI and compiler work.** Function descriptors, TOC handling, frame ownership and the
  little-endian compiler traps are properties of the processor and of Microsoft's binaries.
- **The boot chain's logic.** The veneer and `OSLOADER.EXE` are real Microsoft binaries executing
  real code paths, and most of what was learned about them came from reading them.
- **Open Firmware's behaviour**, since the emulator runs the **real Apple ROM** rather than a
  reimplementation. When the `:N` raw-open question was settled, it was settled by asking Apple's
  actual firmware.

That last point is the strongest single argument that this is not a house of cards: the firmware
half of the system is genuine.

---

## What is likely not to transfer

- **Timing.** The emulator runs as fast as it can. Every race the real machine has, this one does
  not, and vice versa. Interrupt latency, device settling, SCSI negotiation — all untested.
- **Device fidelity at the margins.** The emulator models what has been needed so far. Wall 24 is
  the cautionary tale: four Cirrus registers behaved as plain memory because no software had ever
  had to *identify* the part, only to drive it after being told what it was.
- **Anything unimplemented.** Sound, Ethernet, floppy and the GBUS front panel are untouched here
  and completely untested.
- **The whole test rig.** Checkpoints, deltas, memory pokes and injected boot settings have no
  counterpart on metal.

---

## What would have to be established first

In order, because each blocks the next:

1. **Can the machine be reached at all?** Serial console, firmware prompt, `little-endian? true`.
   → [Serial console](Hardware-Serial-console-setup)
2. **Does the veneer load and run** from real media?
3. **Does the ARC tree look like the emulator's?** One `dump_tree` would answer a great deal.
4. **Does SETUPLDR reach the hardware menu?**
5. Only then: does the HAL load, and does the kernel start?

Steps 1–3 are cheap and would be genuinely valuable **even if nothing further worked**, because
they would validate or refute the emulator's model of the machine.

---

## The honest summary

This project has demonstrated that the *software problem* is solvable: a HAL built from source
runs NT's kernel, installs the operating system, and boots it again. What it has not demonstrated
is that any of it works on the hardware it is written for.

Those are different claims, and this wiki tries not to blur them.

---

## How you could help

If you have a Network Server 500 or 700, a serial cable and some patience, **steps 1 to 3 above
are the single most useful contribution anyone could make** — more than any amount of further
emulator work, because they would tell us which of the assumptions on this page are wrong.

→ [Contributing](Project-Contributing)

---

## Next

- [What would have to change](Hardware-What-would-have-to-change)
- [Serial console](Hardware-Serial-console-setup)
- [Risks](Hardware-Risks)
