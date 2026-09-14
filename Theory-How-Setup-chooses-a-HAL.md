# How Setup chooses a HAL

> **This page owns:** the mechanism by which NT's installer decides which `HAL.DLL` to load and
> install — and the three ways to make it choose one it has never heard of.

NT ships one kernel and many HALs. Setup has to pick the right one before it can do anything
else, and it does so from a table on the CD keyed on **what the firmware calls the machine**.

Understanding this is what turns "our HAL cannot be installed" into a solved problem.

---

## 1. The matching, in one step

`TXTSETUP.SIF` on the installation CD carries two sections that work as a pair:

```ini
[Computer]                                             ; the menu, and what each entry loads
sandal_up      = "IBM Power Series 6015",files.none
wood_up        = "IBM Power Series 6020,40,42",…
carolina_up    = "…6050,6070 and RS/6000 Model 7248"
victory_up     = "IBM RS/6000 Model E20/E30/F30"
powerstack_up  = "MOTOROLA PowerStack"
powerstack2_up = "MOTOROLA PowerStack2"
bigbend_up     = "MOTOROLA Big Bend"
powerized_up   = "Powerized ES, MX, LX, TX …"

[Map.Computer]                                         ; firmware identifier -> menu key
sandal_up      = IBM-6015
powerstack_up  = PowerStack
bigbend_up     = "MOTOROLA-Big Bend"
…
```

Setup asks the firmware for the **ARC configuration tree root's `Identifier`** string, looks it
up in `[Map.Computer]`, and uses the matching `[Computer]` entry to decide which HAL to load and
install.

If the identifier matches nothing, Setup cannot choose — so it shows the hardware menu and asks
the user, offering exactly the machines in `[Computer]` and nothing else.

**On this machine the identifier is `device-tree`** — Open Firmware's root node `name`,
faithfully converted by the veneer — and it matches nothing. Hence the menu.
→ [ARC](Theory-ARC) §2

---

## 2. The related sections

Four sections between them decide what happens to the HAL file:

| Section | What it says |
|---|---|
| `[Computer]` | the menu text, per machine |
| `[Map.Computer]` | firmware identifier → machine key |
| `[Hal.Load]` | which HAL file to **load now**, for the installer to run on |
| `[hal]` | which file to **install**, and — third field — what to call it on the target |
| `[SourceDisksFiles.ppc]` | where the file is on the media |

The `[hal]` entry's third field is why the installed system ends up with `HAL.DLL` regardless of
what the file was called on the CD.

---

## 3. Three ways in

### Route 1 — a patched CD *(what this project does)*

Add a `[Computer]` entry of your own, map an identifier to it, and point `[Hal.Load]` and `[hal]`
at your file. Setup then offers **"Apple Network Server 500/700"** in its menu and installs
`HALSHINR.DLL` as the system's `hal.dll`.

Two constraints shape the implementation, and both are more interesting than they sound.

**The file must not change size.** `TXTSETUP.SIF` lives in an ISO 9660 image whose directory
record states its length. Change the length and the record must move, which means rebuilding the
ISO. So the edits are chosen to **net to zero bytes** — the longer menu description is paid for
by trimming alignment spaces elsewhere.

**The HAL's length is recorded separately.** Setup copies the HAL using the length the CD's
*directory record* claims, then checksums the copy. This is the trap the next section is about.

[`tools/mkoem.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkoem.py) generates
both patches. → [Making an OEM CD](Emulator-Making-an-OEM-CD)

### Route 2 — an OEM hardware-support disk

The proper mechanism: pick *"Other"* at the menu and supply a floppy carrying `TXTSETUP.OEM`,
which is exactly how a hardware vendor would ship support for a machine Microsoft never knew
about.

It does not work here — Setup asks for drive A: and cannot open it, because the veneer's
configuration tree has no floppy peripheral for it to find. Fixing that is what would retire
[ledger](Project-Ledger-of-workarounds) rows 8 and 10.

### Route 3 — preinstall

`\PPC\winnt.sif` with `[unattended] OemPreinstall = yes` and `computertype = "<name>", OEM` makes
the loader take the named HAL without asking. Useful for unattended runs; it does not remove the
need for the file to be on the media with the right name and length.

---

## 4. The trap: impersonation breaks at install time

Worth understanding even if you never do it, because it explains why route 1 is built the way it
is.

The obvious shortcut is to **impersonate a supported machine**: write your HAL over a shipped one
and pick that machine from the menu. This project did exactly that for weeks — overwriting
`HALEAGLE.DLL` and selecting *MOTOROLA PowerStack*.

It boots fine. Then Setup tries to install it, and:

> The file haleagle.dll was not copied correctly.

Setup copies **the length the ISO directory record claims** — 209,440 bytes for `HALEAGLE.DLL` —
not the length of the file you actually wrote. So it copied a 45 KB HAL followed by 164 KB of
Microsoft's leftovers and checksummed the result.

The fix is not to pad. It is to give the HAL a directory record of its own, with the real length —
which is what makes the checksum agree, and which couples the CD patch to the HAL build.

**Consequence to remember:** whenever the HAL changes size, regenerate the CD patch.

---

## 5. A better answer that nobody has built

The right long-term solution is to make the identifier match in the first place: patch the
veneer's tree conversion so the ARC root reports something like `AAPL,ShinerESB` — the Open
Firmware root's `compatible` property — and ship a `TXTSETUP.OEM` that maps it.

Then Setup never asks, nothing impersonates anything, and the user's CD is untouched. That is
what [ledger](Project-Ledger-of-workarounds) row 8 is waiting for.

---

## Further reading

- [Making an OEM CD](Emulator-Making-an-OEM-CD) — the practical side.
- [ARC](Theory-ARC) — where the identifier comes from.
- [PReP reference systems](Machines-PReP-reference-systems) — the machines in that `[Computer]`
  table, and why reading their HALs is useful.
