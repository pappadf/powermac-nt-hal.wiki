# The HAL contract

> **This page owns:** what the NT kernel requires of a HAL — the order, the ownership and the
> invariants the DDK does not state.

A HAL is the module that knows what the machine actually *is*: where the interrupt controller
lives, how to reach PCI configuration space, how to read the clock. NT's kernel is written against
its interface, which is how one kernel binary runs on machines with nothing in common.

The DDK gives you the function names and almost nothing else. What follows is the part that is not
written down anywhere — established here by reading a HAL that works, and by finding out the hard
way when that was not enough.

**A debt worth stating first.** Most of this page exists because
[`entii-for-workcubes`](https://github.com/Wack0/entii-for-workcubes) by Wack0 (Rairii) is a
working PowerPC HAL with published source. Reading it is where the shape of everything below came
from. → [Provenance and credits](Project-Provenance-and-credits)

---

## 1. What a HAL is responsible for

| Area | What the kernel expects |
|---|---|
| **Initialisation** | two phases, in a fixed order, with the second able to allocate |
| **IRQL** | raise, lower, and the current value — **the HAL owns this**, not the kernel |
| **Interrupts** | dispatch, enable/disable, and mapping a bus interrupt to a vector |
| **Time** | a periodic clock interrupt, a stall loop, a performance counter |
| **Bus access** | configuration space, address translation, resource assignment |
| **DMA** | adapter objects, channel allocation, mapping transfers |
| **Display** | enough to print a string before any driver exists |
| **Firmware** | the ARC environment, and rebooting the machine |
| **Disks** | the MBR partition table, and drive letters — see §6, this surprises people |

About 2,900 lines of C and assembly, in this project's case, for 69 exported functions.

---

## 2. Initialisation, in order

`HalInitSystem(Phase, LoaderBlock)` is called twice, and the division between them is strict.

### Phase 0 — before the memory manager

Called from `KiInitializeKernel`, before `MmInitSystem`. There is **no pool, no `MmMapIoSpace`,
no ability to allocate**. Anything the HAL needs here must come from static storage or from a
BAT-mapped window it establishes itself.

What has to happen:

- check the PRCB version — the kernel and HAL must agree on structure layouts,
- establish a mapping for device space (on this machine a 256 MB BAT, because there are only four
  data BATs and the devices span that much),
- take over the interrupt controller and install dispatch routines in the PCR,
- set up IRQL and the interrupt masks,
- start the clock,
- read what is needed out of the loader block.

**Phase 0 is also the HAL's one chance to influence the memory map**, because the loader block's
memory descriptors are still untouched and `MmInitSystem` has not yet turned them into NT's
physical-memory picture. That is not a theoretical point: it is the most promising lever for the
video-aperture conflict that is currently the project's open wall.
→ [The NT video stack](Theory-The-NT-video-stack)

### Phase 1 — once the system exists

Pool allocation and `MmMapIoSpace` are available. Anything needing mapped memory belongs here —
on this machine, the framebuffer console, which cannot be mapped in phase 0.

---

## 3. IRQL: the surprising ownership

On x86 the kernel manages IRQL. **On PowerPC the HAL owns it**, and stores it in the PCR. The
kernel calls `KeRaiseIrql`/`KeLowerIrql`, which land in the HAL, and the HAL is responsible for
translating an IRQL into a hardware interrupt mask.

The model is a table: IRQL *n* corresponds to a mask permitting only sources above it. Raising is
"write the mask for the new level"; lowering is the same plus "now check whether anything became
deliverable".

Getting this wrong produces failures that are hard to attribute — a device that never interrupts,
or a bugcheck complaining that code ran at the wrong IRQL, a long way from the HAL.

---

## 4. Interrupts: dispatch through the PCR

The PCR carries a table, `InterruptRoutine[]`, indexed by vector. The kernel's exception handler
uses it to dispatch, and **the HAL fills it in**:

```c
PCR->InterruptRoutine[EXTERNAL_INTERRUPT_VECTOR] = DESC(HalpExternalInterrupt);
PCR->InterruptRoutine[DECREMENT_VECTOR]          = DESC(HalpDecrementerInterrupt);
PCR->InterruptRoutine[MACHINE_CHECK_VECTOR]      = DESC(HalpMachineCheck);
```

Note `DESC(...)`: these are **function descriptors**, not code addresses, and — because the kernel
calls them directly — each must point at a thunk rather than at a C function.
→ [The NT PowerPC ABI](Theory-The-NT-PowerPC-ABI)

The HAL's external-interrupt routine reads the interrupt controller, works out which device
asserted, and dispatches to the driver routine registered for that vector.

**A machine-check handler is worth having early.** Stray PCI probes are normal during driver
initialisation — a driver reads a device that is not there, the bridge reports a master abort, and
without a handler the machine stops. Returning all-ones and continuing is the right behaviour and
saves a great deal of confusion.

---

## 5. Which routines may be stubs

This is the single most valuable piece of knowledge on this page, and the one that is nowhere in
the documentation: **many HAL exports may be stubs, and a few absolutely may not.** The difference
is between a HAL that boots and a HAL that stops with no diagnostic at all.

Broadly:

| | |
|---|---|
| **Must be real before anything works** | IRQL, interrupt dispatch and masking, the clock, the PRCB check, device-space mapping |
| **Must be real before storage works** | bus configuration access, address translation, resource assignment, DMA adapters |
| **Must be real before Setup works** | the ARC environment, the partition table, drive letters, display parameters |
| **May be stubs for a long time** | profiling, power management, several bus types, anything multiprocessor |

A stub that returns "not supported" honestly is fine. A stub that returns *success* while doing
nothing is how you get a bug that surfaces four subsystems away — this project's
`HalAllocateAdapterChannel` returned success without ever calling the driver's execution routine,
and the result was a SCSI miniport that was simply never asked to do anything.

---

## 6. The exports NT puts on the HAL side that you would not expect

If you are used to thinking of a HAL as "interrupts and timers", these are the surprises. All of
them are `Io*` or `Hal*` functions that live in the HAL rather than the kernel on this
architecture:

| | |
|---|---|
| `IoReadPartitionTable`, `IoWritePartitionTable`, `IoSetPartitionInformation` | the **MBR partition table** — parsing it, writing it, and knowing the layout conventions NT expects |
| `IoAssignDriveLetters` | which volume becomes `C:` |
| `HalGetEnvironmentVariable`, `HalSetEnvironmentVariable` | the **ARC environment** — Setup writes the installed system's boot configuration through these |
| `HalQueryRealTimeClock`, `HalSetRealTimeClock` | the clock, so installed files are dated correctly |
| `HalQueryDisplayParameters`, `HalDisplayString` | enough display for the kernel to print, before any video driver |

The partition-table group is genuinely startling the first time: the HAL is expected to understand
extended partition chains, including a layout convention that is not documented anywhere and had
to be recovered by watching what Setup did with the results.

---

## 7. How to learn the contract

Three methods, in increasing order of desperation.

**Read a HAL that works.** `halartx` in `entii-for-workcubes` is the reference. It answers the
questions the DDK does not: who owns IRQL, what phase 0 must do before phase 1 exists, that
dispatch goes through the PCR's table, and which routines may be stubs.

**Read the shipped HALs.** The NT 4.0 PowerPC CD carries several, for IBM and Motorola machines.
They cannot be used here, but they are working examples, and
[`tools/pe-exports.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/pe-exports.py)
will list what a real one exports.

**Read the caller.** When a signature or a structure layout is genuinely ambiguous, the kernel's
own code settles it. Twice on this project the *caller* answered a question no header could:
`SCSIPORT.SYS` proved that eight-byte returns come back through a hidden pointer, and
`MmGetPhysicalAddress`'s first instruction proved where its argument arrives.
→ [Reading NT binaries](Debugging-Reading-NT-binaries)

---

## 8. Before you write any of it

Two pages are prerequisites rather than further reading, because getting them wrong invalidates
everything above:

- [The NT PowerPC ABI](Theory-The-NT-PowerPC-ABI) — descriptors, the TOC, and stack-frame
  ownership.
- [Little-endian PowerPC](Theory-Little-endian-PowerPC) — if your machine runs little-endian, as
  this one does.

---

## Further reading

- [Reference: HAL exports](Reference-HAL-exports-and-status) — the full list, with what each does
  here and whether it is real.
- [The NT boot chain](Theory-The-NT-boot-chain) — what has already happened by the time phase 0
  runs.
- [`STORY.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/STORY.md) — the contract being
  learned one bugcheck at a time.
