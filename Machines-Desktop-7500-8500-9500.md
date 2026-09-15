# Desktop 7500/8500/9500

> **This page owns:** what would differ on a desktop TNT Power Macintosh.
>
> **Status: nothing has been tried.** This page is analysis, not experience.

The Power Macintosh 7500, 8500 and 9500 use the same chipset as the Apple Network Server —
[TNT](Machines-PowerMac-TNT-family): Hammerhead, Bandit, Grand Central, Cuda. The ANS is a 9500
logic board with server changes, so the family resemblance is not approximate.

That makes a desktop TNT the obvious second target. It is also harder than it looks, for one
reason that has nothing to do with the HAL.

---

## The blocker: no ARC firmware

The Network Server runs **Open Firmware 2.26NT**, a version Apple built with NT in mind, and
Microsoft's **veneer** runs on top of it to present an ARC firmware.

A desktop 7500/8500/9500 has neither. So booting NT on one needs **a loader as well as a HAL** —
something to do the veneer's job of turning Open Firmware into ARC.

The good news is that such a thing exists.
[`maciNTosh-bandit`](https://github.com/MCJack123/maciNTosh-bandit) by MCJack123 is an ARC
firmware ported to Bandit-class machines, and it is already the source this project read for its
Cuda code. Pairing it with a HAL built from these sources is the plausible route.

---

## What is expected to be the same

Most of the HAL, which is the encouraging part:

- Bandit configuration space, IDSEL encoding, bus address translation
- Grand Central's interrupt controller registers and the dispatch built on them
- the decrementer clock, IRQL masking, cache operations
- the Cuda transport and the ADB entry points
- the ESCC console
- the partition table, drive letters and the ARC environment
- **everything about little-endian mode**, including the compiler traps

---

## What is expected to differ

| | |
|---|---|
| **Interrupt routing** | the largest difference. The ANS re-purposes Grand Central's eleven external lines; a desktop does not, so the routing table is wrong and every device would be found but never interrupt |
| **How many Bandits** | the ANS has two; desktop models vary |
| **Storage** | desktops have **MESH**, which the ANS does not, and no pair of 53C825As. NT ships no MESH driver — this may be the second real blocker |
| **Video** | in a slot rather than on board, and not necessarily a Cirrus. The HAL's own console assumes one |
| **Timebase** | different clock |
| **Firmware version** | an earlier Open Firmware, without whatever 2.26NT changed for NT |

The first two are a short edit to
[`include/ans.h`](https://github.com/pappadf/powermac-nt-hal/blob/main/include/ans.h) and
`HalpPciInterruptLine`. **Storage and video are real work.**

---

## Measured, 15 September 2026: what the NT ROM actually adds

The Network Server's `2.26NT` firmware is an *NT-enabling* ROM. Comparing its Open Firmware
package list against a plain ANS ROM (`1.1.22`) settles what a machine without one is missing:

| package | `2.26NT` | plain `1.1.22` |
|---|---|---|
| `deblocker`, `disk-label`, `obp-tftp`, `mac-files`, `mac-parts`, `aix-boot` | yes | yes |
| `fat-files`, `iso-9660-files`, `xcoff-loader`, `terminal-emulator` | yes | yes |
| **`pe-loader`** | **yes** | **no** |

`pe-loader` is the *only* difference. And `little-endian?` is a settable variable on **both**.

Two consequences, and they point in opposite directions:

* **The bad news.** `pe-loader` is what relocates a PE/COFF client program to `0x50000` and gives
  it a runnable state — it is how `VENEER.EXE` is started. A 7500/8500 has no reason to carry it,
  so Microsoft's veneer cannot be loaded there at all. Every patch in the
  [veneer patch catalogue](Reference-Veneer-patch-catalogue) is therefore **structurally
  ANS-only**: the file travels on the CD, but nothing on a desktop can start it.
* **The good news.** The CPU-mode switch — the part that sounds hardest — is **not** NT-specific.
  `little-endian?` is ordinary Apple Open Firmware on this generation. And `xcoff-loader` is
  present everywhere, so a plain ROM *can* start a client program of your own; it just has to be
  XCOFF rather than PE.

That is the argument for a **replacement ARC firmware** rather than a patched veneer:
maciNTosh's `arcbandit` is already that shape and already targets this chipset. It is the only
route that reaches a desktop TNT, and it retires the veneer patches instead of porting them.

Caveat on the evidence: `1.1.22` is an *ANS* ROM, not a 7500/8500 one — same vendor and firmware
generation, but this is an inference across machines. A real desktop ROM would settle it, and
nobody has one in the tree.

---

## What would have to be established first

In order, because each blocks the next:

1. **Can a desktop TNT reach an ARC prompt at all**, with `maciNTosh-bandit`'s loader?
   *(Partly answered above: `pe-loader` is absent, so Microsoft's veneer is not the route —
   but `xcoff-loader` and `little-endian?` are present, so your own loader is.)*
2. **Does the emulator model one well enough** to try — or does this start on metal?
3. **What does the ARC tree look like**, and does it name devices NT recognises?
4. **Storage**: is there a supported controller in the machine, or does MESH need a driver?
5. Only then: the interrupt routing and the video console.

Steps 1 and 3 are cheap and would tell you most of what you need. Nobody has done them.

---

## A note on scope

This project's claim is deliberately about the Network Server only. The door to a desktop sibling
is left open — the machine-specific code is isolated exactly so that a second HAL could be built
from the same sources — but nothing here should be read as a suggestion that it works.

---

## Next

- [The PowerMac TNT family](Machines-PowerMac-TNT-family)
- [Apple Network Server 500/700](Machines-Apple-Network-Server-500-700) — what the differences
  are differences from.
- [Real hardware: what is known and unknown](Hardware-What-is-known-and-unknown)
