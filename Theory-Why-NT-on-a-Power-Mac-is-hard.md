# Why NT on a Power Mac is hard

> **This page owns:** the shape of the problem, before any detail. Read it first if you are
> wondering why a machine with the right processor cannot simply run the operating system.

The short version: **the processor was never the problem.** Windows NT 4.0 had a real PowerPC
edition, and a Power Macintosh has a real PowerPC. What is missing is everything between the two
— firmware that behaves the way NT expects, a hardware abstraction layer that knows this machine,
and drivers for its chips.

---

## 1. NT PowerPC was built for a different kind of machine

In the early 1990s, "a PowerPC computer" was not one thing. Two standards existed, and they did
not overlap.

**PReP** — the *PowerPC Reference Platform*, from IBM and Motorola. PReP machines look, from an
operating system's point of view, a great deal like PCs: an ISA bus, an interrupt controller in a
familiar place, a real-time clock where you would expect it, and **ARC firmware** — the boot
environment that Windows NT's non-x86 ports were written against.

**Apple's Power Macs** — which use **Open Firmware**, a device tree, and a chipset of Apple's own
design. Apple later co-signed CHRP, which was meant to unify things, but CHRP arrived too late to
matter for NT 4.0.

Windows NT 4.0 for PowerPC shipped for PReP machines: IBM Power Series, Motorola PowerStack,
Powerized workstations. Its installation CD carries a handful of HALs, one per supported machine,
and nothing else. Apple's machines were never a target, and nobody at Microsoft or Apple ever
intended them to be.

So the question this project asks is not *"can a PowerPC run NT"* — obviously it can — but
**"how much of a PReP machine can you synthesise on a Power Macintosh?"**

---

## 2. The three gaps

### Gap 1: the firmware speaks a different language

NT's loader does not probe hardware. It **asks the firmware**: what devices exist, where is the
boot disk, what is the system partition, where is the operating system. On a PReP machine those
questions are answered by ARC — a configuration tree, a table of callable functions, and a set of
environment variables kept in NVRAM.

Open Firmware answers none of them. It has a device tree, but a differently shaped one; it has a
client interface, but with different functions; and it keeps its settings in its own nvram format
that ARC knows nothing about.

Something has to stand between them. On this machine that something is
**[the veneer](Theory-The-veneer)** — a Microsoft/FirmWorks program that runs on Open Firmware
and *presents* an ARC firmware to whatever it loads. It is the reason any of this is possible,
and it is also the source of a large share of the difficulties, because it was written for
firmware that behaves slightly differently from Apple's.

→ [Open Firmware](Theory-Open-Firmware), [ARC](Theory-ARC)

### Gap 2: there is no HAL for this machine

NT isolates machine-specific knowledge in a single module, `HAL.DLL`: the interrupt controller,
the timers, how to reach PCI configuration space, DMA, the clock. One kernel binary runs on many
machines because each has its own HAL.

A Power Macintosh has none, and cannot borrow one — a PReP HAL programs an interrupt controller
this machine does not have, at addresses it does not decode. **Writing that HAL is what this
project is.**

→ [The HAL contract](Theory-The-HAL-contract)

### Gap 3: the drivers

Some are free. The SCSI controllers are Symbios parts and NT ships a driver for the family, so
once the firmware reports them with an identifier NT recognises, the shipped miniport binds.

Some are not. The keyboard is **ADB**, an Apple bus NT has never heard of, so a driver has to come
from somewhere. Video works through a Cirrus miniport NT does ship — but it claims resources in a
way that makes sense on a PC and not here, which is
[the video stack](Theory-The-NT-video-stack), whose resource conflict is still worked around rather than solved.

---

## 3. Two things that make it harder than that list suggests

### Little-endian mode

NT runs PowerPC **little-endian**, and the 604 implements that by munging addresses rather than
swapping data. Every device, every DMA transfer and every debugging tool has to agree with that
view, and the ones that do not produce failures that look like anything except an endianness
problem.

→ [Little-endian PowerPC](Theory-Little-endian-PowerPC)

### The calling convention is not the one your compiler knows

NT PowerPC uses the AIX-family convention: function pointers are two-word descriptors, a register
holds a per-module table pointer, and the first bytes of a stack frame belong to the callee by
agreement. A modern cross-compiler emits the SVR4 convention, which is *almost* the same — close
enough to work for days at a time before failing somewhere unrelated.

→ [The NT PowerPC ABI](Theory-The-NT-PowerPC-ABI)

---

## 4. What "supported" would even mean

Worth being precise about the goal, because "running NT" covers a wide range.

| | |
|---|---|
| The kernel starts | **done** |
| Text-mode Setup installs the system | **done** |
| The installed system boots unaided | **partly** — it boots, but boot settings have nowhere to live, so they are injected from outside |
| Graphics-mode Setup starts | **yes** — the wizard draws on the Cirrus and copies files; it leans on the video resource bypass |
| It runs on real hardware | **never tried** |
| Every device works | a long way off — no sound, no Ethernet, no floppy |

→ [Status and roadmap](Project-Status-and-roadmap)

---

## 5. Why do it at all

Partly because it is interesting, and partly because the answers turn out to generalise. The
lessons that came out of this — about ABI seams having two directions, about workarounds being
correct only in the context that produced them, about instrumentation that lies — are not
specific to 1996 hardware.

And partly because it very nearly existed. Apple built a PowerPC server, Microsoft built a
PowerPC NT, and the gap between them is a few hundred kilobytes of firmware glue and one missing
module. Closing it is a reasonable thing to want to do.

---

## Further reading

- [Open Firmware](Theory-Open-Firmware) and [ARC](Theory-ARC) — the two firmware worlds.
- [The veneer](Theory-The-veneer) — the bridge between them.
- [PReP reference systems](Machines-PReP-reference-systems) — what NT was actually built for.
- [`STORY.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/STORY.md) — all of the above,
  as it actually happened, one wall at a time.
