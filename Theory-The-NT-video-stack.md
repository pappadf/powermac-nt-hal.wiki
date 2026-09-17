# The NT video stack

> **This page owns:** how NT's video drivers fit together, the resource conflict that is still
> worked around, and how the stack was finally brought up.
>
> **Status: running, on a workaround.** Graphics-mode Setup draws on the Cirrus at 640x480
> (14 September 2026). The `0xA0000` conflict in §4 is **not solved** — it is defeated, and that
> is [ledger](Project-Ledger-of-workarounds) row 6. §6 is how the stack was started once the
> conflict was out of the way.

---

## 1. The three layers

NT 4.0 splits video into three pieces, and knowing which is which makes the failures legible.

```
   ┌────────────────────────────────────────────┐
   │  display driver     cirrus.dll / framebuf.dll   drawing: lines, text, blits
   ├────────────────────────────────────────────┤
   │  videoprt.sys       the video port driver       resources, registry, arbitration
   ├────────────────────────────────────────────┤
   │  miniport           cirrus.sys                  this chip: detect it, set modes
   └────────────────────────────────────────────┘
                     the hardware
```

**The miniport** knows one family of chips. It detects the part, reports what resources it needs,
and sets video modes. It does no drawing.

**`videoprt.sys`** is the generic half: it loads miniports, arbitrates their resource claims with
the rest of the system, creates `\Device\VideoN`, and provides the services a miniport calls.

**The display driver** is the user-mode-facing half that actually draws, loaded by `win32k.sys`.
`framebuf.dll` is the generic one for any card with a linear framebuffer; `cirrus.dll` is the
accelerated one.

On this machine the parts present are `cirrus.sys`, `videoprt.sys`, `cirrus.dll` and
`framebuf.dll` — the full stack, all of it shipped by Microsoft.

### What the HAL does, and does not

The HAL is **not** in that diagram. Its involvement is limited to:

- `HalAssignSlotResources` — telling the driver what the card's PCI BARs say,
- `HalTranslateBusAddress` — turning bus addresses into something mappable,
- and, separately and unrelatedly, **its own framebuffer console**.

That last one confuses people, so: the HAL programs the Cirrus directly to print the kernel
banner and blue screens, long before any driver exists. That console and `cirrus.sys` are
independent implementations of the same hardware that happen to coexist.
→ [The HAL contract](Theory-The-HAL-contract)

---

## 2. How a miniport gets started

1. `videoprt.sys` loads and reads the registry to find which miniports to try.
2. For each, it calls the miniport's `HwFindAdapter`.
3. The miniport probes for its chip and, if found, **declares the resources it needs** — I/O
   ports and memory ranges.
4. `videoprt` passes those to `VideoPortVerifyAccessRanges`, which reports them to the system and
   checks for conflicts.
5. If they are accepted, `\Device\Video0` is created and the adapter is live.
6. Setup, or `win32k.sys`, opens `\Device\Video0` and gets a display.

Failures at step 3 and step 4 produce **the same message**, which is why they were two separate
walls here:

> Setup has encountered a fatal error while initializing your computer's video.
> (0, 0xC0000034)

`0xC0000034` is `STATUS_OBJECT_NAME_NOT_FOUND` — `\Device\Video0` does not exist. It says nothing
about *why*.

---

## 3. Wall 24 — making the chip findable *(solved)*

The first failure was at step 3: `HwFindAdapter` could not find a Cirrus, because the emulated
card answered four registers as though they were plain memory. A real part does not.

| Register | Required behaviour | Why the driver cares |
|---|---|---|
| `SR06` | write `$12` unlocks and reads back `$12`; anything else locks and reads back `$0F` | the round trip **is** the presence test |
| `CR27` | read-only `$A0` — CL-GD5430, agreeing with the `$00A0` PCI device id | the chip id; must fall in a valid range |
| `SR15` bits 3:0 | `2`, meaning 1 MB of fitted DRAM | the driver **sizes its mode list from this** — zero meant zero modes |
| `$3CC` | reads back what `$3C2` was given | says whether the CRTC is at `$3D4` or `$3B4` |

The lesson generalises past this chip: **firmware that already knows what the hardware is will
never exercise the identification path.** Open Firmware and AIX arrive knowing; a driver that has
to *find* the part needs considerably more fidelity than one that is merely told.

Fixed on the emulator side, and `cirrus.sys` now initialises.

---

## 4. Wall 25 — the legacy VGA aperture *(still worked around)*

The second failure is at step 4, and it is still here.

`cirrus.sys` claims four ranges. Three are uncontroversial. The fourth is **memory
`0xA0000 + 0x20000`** — the legacy VGA aperture, the 128 KB window that has meant "the video
card" on PC-architecture machines since 1987.

`IoReportResourceUsage` succeeds but flags a **conflict**, and `VideoPortVerifyAccessRanges`
returns `ERROR_INVALID_PARAMETER`.

### What it collides with

Narrowed down by moving the range and watching:

| Range | Conflicts? |
|---|---|
| `0xA0000` | yes |
| `0x03000000` — still inside the machine's 64 MB | yes |
| `0x70000000` — outside it | **no** |

The collision is with **the machine's physical memory**. `\Registry\Machine\Hardware\ResourceMap\System Resources\Physical Memory`
is built by the kernel from the loader's memory descriptors, and the conflict scan works on that
**raw, untranslated** list.

### Why it happens here and not on a PC

A PCI VGA part genuinely does decode `0xA0000` **on the bus**. On a PC, the chipset routes CPU
accesses to that address out to the bus, so the claim describes something real and the address is
not RAM.

On this machine the Bandit bridge does **not** forward CPU accesses there, and the address is
ordinary system memory. The claim describes something that cannot happen — but `cirrus.sys` is a
PC-architecture driver and makes it anyway.

So NT is right to refuse, the driver is not unreasonable, and the machine is simply not the one
either was written for.

### What has been ruled out

**`HalReportResourceUsage`** — empty in this HAL, so nothing it reports can be the cause.

**`HalAdjustResourceList`** — the one place a HAL is invited to edit a resource list — is called
only from `IoAssignResources`, not from the report path. It never sees this claim.

**Carving the aperture out of the memory map.** The most promising idea: the HAL sees the loader's
memory descriptors in phase 0, *before* `MmInitSystem` turns them into NT's physical-memory
picture, so it could mark those 32 pages as not-RAM and remove the conflict at its source.
Implemented and tested — and the answer was no:

```
HAL: VGA aperture sits in a type-9 descriptor, not free - left alone
```

Type 9 is `LoaderSystemCode`. The pages are **in use**, so they cannot be quietly reserved. That
does not kill the idea outright — a descriptor list is arrangeable earlier, and the loader's own
layout decisions are not fixed by nature — but the simple version does not work.

### What is in the loop today

A diagnostic poke that makes `VideoPortVerifyAccessRanges` return success.

This is [ledger](Project-Ledger-of-workarounds) row 6, and it is **the one workaround in this
project that is not defensible as a fix**: every other row is inelegant, this one makes a correct
check lie. Every video result on the project has been measured with it in place.

Its addresses are load-address dependent and must be recomputed whenever the HAL changes size,
which is its own small trap. → [Running text-mode Setup](Emulator-Running-text-mode-Setup)

### What would actually fix it

In rough order of attractiveness:

1. **A video driver that does not claim the aperture.** A miniport for a card without legacy VGA
   decode, or a build of one that omits the range.
2. **Making the aperture genuinely not-RAM** — the descriptor idea above, done earlier or
   differently.
3. **`framebuf.dll` with a minimal miniport of our own**, claiming only the linear framebuffer.
   The most work, and the most likely to be correct.

Option 3 is interesting because the HAL already drives this chip for its own console, so the
hardware knowledge exists in the project — it is packaging, not research.

---

## 5. Why it still matters

Without `\Device\Video0` there is no display for the graphical half of Setup to run on. That is
why this conflict, and not anything in the drawing path, was what stood between "text-mode Setup
installs a system that boots" and a completed installation.

It is currently defeated rather than fixed: a one-word patch to `VIDEOPRT.SYS` on the installed
image turns the `li r3,0x57` (`ERROR_INVALID_PARAMETER`) that
`VideoPortVerifyAccessRanges` returns on the conflict path into `li r3,0`. Patching the file
rather than poking memory avoids needing to know where `videoprt.sys` lands, which on an
installed system is not fixed — but it is the same defeat, and NT verifies driver PE checksums,
so the checksum has to be recomputed or the driver is rejected with `STATUS_IMAGE_CHECKSUM_MISMATCH`.

**Two routes to a real fix are now closed by measurement.** The HAL cannot reserve the aperture
out of the loader's memory descriptor list: it sits *inside a loaded image* under both loaders —
type 9 `LoaderSystemCode` under SETUPLDR, type 11 `LoaderBootDriver` under OSLOADER — because
both allocate from low memory. And no registry value asks the miniport to stop claiming it;
`cirrus.sys` contains no `VgaCompatible` string at all.

The remaining lever is the **veneer**, which is where the memory descriptors are born. Firmware
declaring `0xA0000..0xBFFFF` a hole is exactly what a PC BIOS does for that aperture, and it
would make the conflict scan pass *on its merits* rather than be defeated.
→ [Status and roadmap](Project-Status-and-roadmap)

---

## 5a. Wall 28 — the BitBLT engine *(solved)*

With the driver loading and the palette right, GUI-mode Setup still drew almost nothing: one
grey button in the right place, and then a driver spinning for ever. `cirrus.dll` does not draw
its fills on the CPU. It hands them to the **GD5430's BitBLT engine**, reaching it through
memory-mapped registers in the legacy VGA window at `0xB8000` — and the emulated 54M30 had
neither the engine nor the window. The driver wrote a blit, set the start bit, polled the status
bit, and the status bit never cleared.

The emulator now models both (`cards/cirrus54m30.c`):

* **The window, mirrored.** The chip decodes its 128 KB VGA window at `0xA0000`, which Bandit
  will not forward — the same fact that put the miniport's access range at `0x90000000` in the
  first place. So the model exposes the same 128 KB at the top of BAR0's 16 MB aperture. That
  placement is a convention of the model, not a property of the part, and the source says so.
* **The engine**, synchronously: screen-to-screen with the decrementing direction bit, 8×8
  pattern copy with the vertical preset, colour expansion at 8 and 16 bpp with and without
  transparency, system-to-screen fed by CPU writes, `GR2F`'s left-edge clip, and all sixteen
  raster operations.

**How we know it is right.** On 14 September the same `cirrus.dll` drew the Setup wizard
*entirely on the CPU*, with no engine present, and that screenshot is in the repository. The
engine-drawn screen differs from it in **0 of 307,200 pixels** — the same driver, two completely
different code paths, the identical framebuffer. Across two runs a real driver then issued 5,402
blits with no unknown ROP, no unsupported expansion width and no write to a reserved offset.

Two things the effort taught that are worth carrying:

* **The register block arrives at the documented offsets.** A capture of the driver's registers
  taken out of video memory appeared to show every byte at `offset ^ 7`, which looked like the
  driver pre-XORing its addresses for a byte-swapping host bridge. It was not: `machine.memory.dump`
  reads bytes with no little-endian address munge, so it printed the byte at `A ^ 7` in position
  `A`. A measurement taken through an uncalibrated instrument is a measurement of the instrument
  — see [When your instrumentation lies](Debugging-When-your-instrumentation-lies).
* **The window's banking arithmetic is modelled but untested.** Nothing on this machine drives
  the window through `GR9`/`GRA`/`GRB`. Do not cite a run that never exercised it as verifying it.

This did **not** retire the aperture workaround above: ledger row 6 stands, and a linear
framebuffer miniport paired with `framebuf.dll` remains the route that would retire it.

---

## 6. Wall 51 — the display driver NT tried first *(solved)*

With the conflict out of the way and a clean install underneath, the boot reached `win32k` and
stopped:

```
STOP: c0000143 {Missing System File}
The required system file DISPLAY_DRIVER.DLL is bad or missing.
```

**There is no such file.** `DISPLAY_DRIVER.DLL` is NT's placeholder for "the display driver",
and the string appears nowhere in the hive. Nothing was missing: `VGA.DLL`, `CIRRUS.DLL` and
`FRAMEBUF.DLL` were all present, intact, and PowerPC images, and the miniport was healthy — it
logged 59 VGA-port translations through the HAL, the same count as the Setup run where video had
worked.

Reading the installed `SYSTEM` hive showed what Setup had written:

```
System\ControlSet001\Services\cirrus\Device0
    VgaCompatible            = 0x1
    InstalledDisplayDrivers  = 'vga | cirrus | vga256 | vga64K'
```

NT tries that list **in order**, so it reached for `vga.dll` first — the x86-oriented default —
and got nowhere. Reordering the value to `cirrus | framebuf | vga` started the graphical
installer: the driver matched to the miniport first, then the generic linear-framebuffer driver
RISC NT normally uses, then VGA as a last resort.

**This is the answer to "do we need a chip-specific driver?"** — the *miniport* must know the
hardware, but the *display driver* need not: `framebuf.dll` is generic and is still in the list.
What mattered was the order, and that the chip-matched driver was tried before the PC one.

---

---

## Further reading

- [The HAL contract](Theory-The-HAL-contract) — what the HAL contributes, and what it does not.
- [The ledger of workarounds](Project-Ledger-of-workarounds) — row 6 in context.
- [`STORY.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/STORY.md) walls 23–25 — the
  console, the chip identification, and this conflict as they happened.
