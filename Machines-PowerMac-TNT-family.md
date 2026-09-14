# The PowerMac TNT family

> **This page owns:** the chipset generation this work targets, described for someone writing
> firmware or low-level code for it.

**TNT** is Apple's internal name for the chipset behind the Power Macintosh 7500, 8500 and 9500 —
and the Apple Network Server, which is a 9500 logic board with server changes. If you are writing
a HAL for any of them, most of what you need to know is about TNT rather than about the
individual model.

Apple documented it in the *Power Macintosh 7500/8500/9500 Developer Notes*; the Network Server's
own notes describe only the delta. This page describes the parts a HAL touches. **Apple's
documentation is referenced by section, never reproduced.**

---

## The blocks

```
              ┌──────────┐
   604 CPU ───┤Hammerhead├─── DRAM
              └────┬─────┘
                   │
        ┌──────────┴──────────┐
   ┌────┴────┐           ┌────┴────┐
   │ Bandit 1│           │ Bandit 2│     two PCI host bridges
   └────┬────┘           └────┬────┘
        │                     │
   ┌────┴─────┐          slots 3-6
   │Grand     │  + SCSI, video, slots 1-2
   │Central   │
   └────┬─────┘
        │  DBDMA channels
   serial, floppy, ethernet, sound, VIA ── Cuda ── ADB, RTC, PRAM, reset
```

### Hammerhead — the memory controller

Sizes and configures DRAM. **A HAL does nothing with it at boot**: the firmware has already
configured memory, and the memory map arrives in the loader's descriptors.

### Bandit — the PCI host bridge

The piece a HAL interacts with most. Each Bandit roots its own PCI bus.

Two things make it unusual:

**Configuration space is IDSEL-encoded.** Rather than a numeric device index, the configuration
address encodes which IDSEL line to assert — so the address you write is a bit position, not a
device number. Devices below a certain number simply do not exist on the bus.

**It has an endian bit.** In the bridge's mode-select register, a bit reverses the byte lanes so
that a little-endian CPU sees PCI correctly. Without it, everything a driver reads from
configuration space comes back byte-swapped — and, subtly, **the bridge's own configuration ports
reverse along with the data lanes**, which is a separate thing to get right.
→ [Little-endian PowerPC](Theory-Little-endian-PowerPC)

### Grand Central — I/O and interrupts

For HAL purposes, Grand Central *is* **the interrupt controller**. It exposes an events register,
a mask, a clear and a levels register, and the HAL's entire interrupt implementation is built on
those four.

It also carries the serial controller (ESCC), floppy (SWIM3), Ethernet (MACE), sound (AWACS), and
the VIA that Cuda hangs off — most of them driven through **DBDMA**, Apple's descriptor-based DMA
engine.

### Cuda — the housekeeping microcontroller

Reached over a VIA in Grand Central. Owns **ADB** (keyboard and mouse), the real-time clock, PRAM,
and system reset. Talking to it is a shift-register handshake, not a register interface.

NT has no ADB driver, so on this family a keyboard is a project of its own — the HAL provides a
Cuda transport and three entry points, and a driver above it does the rest.

---

## What varies across the family

The machine-specific part of a HAL for this family is short:

| | |
|---|---|
| How many Bandits, and what hangs off each | |
| Interrupt routing — which external line is which device | the largest difference |
| Which SCSI controllers, and where | |
| Video | on-board or in a slot |
| Timebase frequency | |

Everything else — configuration space access, the interrupt controller's register semantics, the
Cuda handshake, DBDMA — is common.

That is why this project's ANS-specific code is one small header plus one routing function, and
why a sibling HAL for a desktop TNT is a plausible thing to build.
→ [Desktop 7500/8500/9500](Machines-Desktop-7500-8500-9500)

---

## Next

- [Apple Network Server 500/700](Machines-Apple-Network-Server-500-700) — the delta, in detail.
- [Reference: address and interrupt map](Reference-Address-and-interrupt-map)
- [The HAL contract](Theory-The-HAL-contract)
