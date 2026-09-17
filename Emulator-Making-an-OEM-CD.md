# Making an OEM CD


> ### ⚠ Superseded
>
> **This route is retired.** Since 15 September 2026 nothing is written to the distribution CD,
> in a delta or otherwise: everything the project adds travels on a floppy that Setup reads as
> an ordinary manufacturer-supplied support disk. See **[The boot floppy](Emulator-The-boot-floppy)**
> and [Running text-mode Setup](Emulator-Running-text-mode-Setup).
>
> This page is kept because the patch sites it documents are still the record of *what* has to
> change in a distribution, and because ledger rows 8 and 10 — both retired by the floppy — are
> only legible against it.

> **This page owns:** giving the HAL a computer type and a filename of its own inside your copy
> of the NT CD, so Setup offers it, loads it, and installs it correctly.

```bash
python3 tools/mkoem.py tmp/nt-hal.iso build/hal.dll --out-dir tmp/hal
```

```
tmp/hal/oem-ppc-dir.bin  -> LBA 209     (\PPC directory block: HALEAGLE.DLL renamed to
                                          HALSHINR.DLL, length 209440 -> 45056)
tmp/hal/oem-txtsetup.sif -> LBA 114501  (TXTSETUP.SIF, unchanged size; menu entry
                                          "Apple Network Server 500/700" loading halshinr.dll)
```

The tool does not modify your ISO. It emits two **patch files** and the block each belongs at,
to be applied to the CD's copy-on-write layer at run time.

---

## 1. The problem it solves

NT's Setup picks a HAL by matching the firmware's machine identifier against a table in
`TXTSETUP.SIF`. Ours matches nothing, so Setup falls back to asking — and the menu only offers
the machines Microsoft shipped for. → [How Setup chooses a HAL](Theory-How-Setup-chooses-a-HAL)

The obvious hack is to impersonate one: write your HAL over a shipped one and pick that machine
from the menu. This project did exactly that for a while, overwriting `HALEAGLE.DLL` and choosing
*MOTOROLA PowerStack*.

**It boots, and then it fails to install**, in a way worth understanding because it explains both
patches.

Setup copies the selected HAL to the target and then checksums the copy. But it copies **the
length the CD's ISO directory record claims** — 209,440 bytes for `HALEAGLE.DLL` — not the length
of the file you wrote. So it copied our 45 KB HAL followed by 164 KB of Microsoft's leftovers,
checksummed the result, and reported:

> The file haleagle.dll was not copied correctly.

The fix is not to pad our HAL to someone else's size. It is to stop impersonating.

---

## 2. What the two patches do

### `TXTSETUP.SIF` — a computer type of our own

The `bigbend_up` entry (MOTOROLA Big Bend, which also used `haleagle.dll`) becomes `shiner_up`,
described as **"Apple Network Server 500/700"**, loading and installing `halshinr.dll`.

The constraint that shapes this: the file must stay **exactly the size its ISO directory record
claims**, or the record would have to move and the ISO would need rebuilding. So the
substitutions are chosen to net to zero bytes — the longer menu description is paid for by
trimming alignment spaces elsewhere. `mkoem.py` asserts this rather than trusting it.

### The `\PPC` directory block — a filename of our own

`HALEAGLE.DLL`'s directory record is renamed in place to `HALSHINR.DLL` — both are twelve
characters, so no record moves — and its **length field is set to the real size of our HAL**.

That length is what makes Setup's post-copy checksum agree, and it is why this step is coupled to
the build.

---

## 3. Re-run it whenever the HAL changes size

**This is the failure mode most likely to catch you.** The directory record carries the HAL's
length. Build a HAL of a different size without regenerating the patch, and Setup will copy the
wrong number of bytes and reject the result — with a message about a file not being copied
correctly, which sounds like a media problem and is not.

```bash
make && python3 tools/mkoem.py tmp/nt-hal.iso build/hal.dll --out-dir tmp/hal
```

Making that a habit costs nothing. → [Building the HAL](Emulator-Building-the-HAL)

---

## 4. Applying the patches

The patches go into the CD's copy-on-write delta, not into your ISO:

```
--delta-patch build/hal.dll                  (defaults to the HAL's extent)
--delta-patch tmp/hal/oem-ppc-dir.bin@209
--delta-patch tmp/hal/oem-txtsetup.sif@114501
```

### The timing trap

**`TXTSETUP.SIF` must be patched before `go`.**

`SETUPLDR` reads it once, at startup. A checkpoint taken later — at Setup's hardware menu, say —
already has it parsed, and a patch applied there **appears to do absolutely nothing**: no error,
no warning, just a menu that still offers Motorola machines. Hours have gone into this.

So the `TXTSETUP.SIF` patch belongs in the checkpoint itself, applied at the Open Firmware prompt
before the veneer is started. The directory-record patch is read later, during the file copy, and
can safely be applied when a menu checkpoint is loaded.

The general rule, which applies well beyond this page: **anything the firmware or the loader reads
once, at startup, must be patched before `go`.**
→ [Running text-mode Setup](Emulator-Running-text-mode-Setup)

---

## 5. Why this is still a workaround

It edits proprietary media. Even though the edits land only in a copy-on-write layer and your ISO
is untouched, the mechanism is imitating something that has a proper form: a **real OEM driver
disk**, `winnt.sif` plus `txtsetup.oem`, which is exactly how a hardware vendor would have shipped
support for a machine Microsoft did not know about.

That is [ledger](Project-Ledger-of-workarounds) row 8, and building a real OEM disk is what would
retire it. Row 7 — the impersonation this page replaced — is one of the few rows that has been
retired, and it is the model for how the others should go.

---

## Next

- [Preparing disks](Emulator-Preparing-disks)
- [Running text-mode Setup](Emulator-Running-text-mode-Setup)
- [How Setup chooses a HAL](Theory-How-Setup-chooses-a-HAL) — the mechanism this exploits
