# Apple Network Server 500/700

> **This page owns:** the first machine this project targets — what it is, and the delta from a
> desktop TNT that a HAL has to know.

Apple's only server that did not run the Mac OS. The Network Server 500 and 700 shipped in
1996 running **AIX**, in a large tower with hot-swap SCSI bays, redundant power and a front-panel
LCD. Apple's internal codename for the logic board is **Shiner**, which is where this project's
`HALSHINR.DLL` gets its name.

Underneath, it is a **Power Macintosh 9500 logic board with server changes** — so most of what a
HAL needs to know is on [The PowerMac TNT family](Machines-PowerMac-TNT-family), and Apple's own
framing agrees: the TNT documentation applies unless the Network Server notes say otherwise.

This page is that delta. **Apple's documentation is cited by section and never reproduced.**

---

## What a HAL sees

| Block | What is fitted | What the HAL does with it |
|---|---|---|
| **CPU** | PowerPC 604 at 132 MHz (500) or 604e at 150/200 MHz (700), on a card; multiprocessor possible | decrementer clock, timebase, BATs, cache ops, **little-endian mode** |
| **Memory** | Hammerhead at `0xF8000000` | nothing at boot — the firmware sized it; the map arrives in the loader's descriptors |
| **PCI** | **two** Bandits: `0xF2000000` (slots 1–2, both SCSI controllers, Grand Central, the video) and `0xF4000000` (slots 3–6) | configuration space, bus address translation, resource assignment |
| **I/O** | Grand Central at Bandit 1, IDSEL 16 | **the interrupt controller**, and DBDMA for its devices |
| **SCSI** | **two Symbios 53C825A** at IDSEL 17 and 18, plus Grand Central's 53C94 external bus. **No MESH** | not the HAL's job — the shipped miniport binds, once the firmware reports a model string NT recognises |
| **Video** | Cirrus 54M30 PCI, VGA-class, little-endian framebuffer window, no interrupt | the HAL's own console; the video driver stack is separate |
| **Serial** | ESCC (Z8530) in Grand Central; **ttya is the firmware console** | the kernel debugger port, and where nearly every trace on this project came from |
| **Cuda/VIA** | ADB keyboard and mouse, RTC, PRAM, system reset | the real-time clock, reboot, and the ADB transport |
| **Board** | GBUS: keyswitch, front-panel LCD, board registers, MP doorbell | optional — LCD progress codes would be a nice touch, unimplemented |
| **Other** | SWIM3 floppy, AWACS sound, MACE Ethernet (AAUI only) | nothing yet |

---

## The delta that matters most: interrupt routing

Grand Central's *internal* interrupt sources are unchanged from a 9500. **The eleven external
lines are re-purposed**, and that routing is the single most machine-specific thing in the HAL:

| Line | Device |
|---|---|
| EXT1 | both Bandits' error interrupt |
| EXT2 | the first 53C825A |
| EXT6 | the second 53C825A |
| EXT3–9 | PCI slots 1–6 |

Get this wrong and devices are found, configured, and never interrupt — which presents as a
machine that hangs waiting for I/O with no error at all.

→ [Reference: address and interrupt map](Reference-Address-and-interrupt-map)

---

## The firmware

**Open Firmware 2.26NT** — a version Apple built with Windows NT in mind, which is the reason this
machine is a plausible target at all where a desktop TNT is a harder one.

On top of it runs Microsoft's **veneer**, presenting an ARC firmware to NT.
→ [The veneer](Theory-The-veneer)

What the veneer reports, and therefore what NT believes the machine is:

```
device-tree                       ← the ARC root identifier; matches nothing in NT's table
  PowerPC-604 + caches
  memory
  multi(0)                        ← Bandit 1
    scsi(0) → cdrom(0) → fdisk(0)
    scsi(1) → disk(0)  → rdisk(0)
    net(0), serial(0), serial(1), key, point, video
  multi(1..3)                     ← Bandit 2 and two further nodes
```

That root identifier is why Setup has to be told which HAL to use.
→ [How Setup chooses a HAL](Theory-How-Setup-chooses-a-HAL)

---

## Two facts about the environment NT runs in

**Everything runs little-endian.** `MSR = 0x1B071` at the Open Firmware prompt once
`little-endian? true` is set. The 604 munges addresses, and Bandit's endian bit makes PCI DMA and
MMIO agree with that view. A HAL author must think in this model for **every** device access.
→ [Little-endian PowerPC](Theory-Little-endian-PowerPC)

**There is no ARC NVRAM.** Open Firmware's own nvram is a different format with a different owner,
so NT's boot configuration has nowhere to live and does not survive a reboot. This shapes more of
the project than any hardware detail. → [ARC](Theory-ARC) §6

---

## Where the machine-specific code lives

Small, and deliberately enumerable:

- [`include/ans.h`](https://github.com/pappadf/powermac-nt-hal/blob/main/include/ans.h) — the
  addresses and interrupt numbers above,
- `HalpPciInterruptLine` in
  [`src/pci.c`](https://github.com/pappadf/powermac-nt-hal/blob/main/src/pci.c) — the routing
  table,
- and the timebase frequency.

Everything else in the HAL is TNT-general.

---

## Next

- [The PowerMac TNT family](Machines-PowerMac-TNT-family) — the chipset underneath.
- [Reference: address and interrupt map](Reference-Address-and-interrupt-map)
- [Real hardware: what is known and unknown](Hardware-What-is-known-and-unknown)
