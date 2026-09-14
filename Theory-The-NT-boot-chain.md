# The NT boot chain

> **This page owns:** what happens between the firmware handing over and the kernel's first
> instruction, and what each stage demands.

```
Open Firmware  →  VENEER.EXE  →  OSLOADER.EXE  →  NTOSKRNL.EXE + HAL.DLL
   the ROM        the ARC shim     NT's loader        the operating system
```

Four programs, each handing to the next, each with its own idea of what the machine is. Most
failures on this project have been a disagreement at one of those three arrows.

---

## 1. The chain, in words

**Open Firmware** brings the machine up, reads `VENEER.EXE` off a disk and starts it.
→ [Open Firmware](Theory-Open-Firmware)

**The veneer** converts the device tree into an ARC configuration tree, implements the ARC
firmware vector over Open Firmware's client interface, assembles an argument list, and starts
`OSLOADER.EXE`. → [The veneer](Theory-The-veneer)

**`OSLOADER.EXE`** is NT's loader — the ARC equivalent of `NTLDR`. It reads its parameters, opens
the boot partition, loads the registry, loads the boot drivers, loads the kernel and the HAL, and
jumps.

**`NTOSKRNL.EXE`** starts, calls the HAL, initialises I/O, and eventually starts user mode.

The installer's path is the same with `SETUPLDR` in place of `OSLOADER.EXE`.

---

## 2. `OSLOADER.EXE`, step by step

This is the stage worth knowing in detail, because it is where a broken firmware shows up.

A convenient fact: `OSLOADER.EXE` is a **raw COFF image shipped with its symbol table intact** —
2,135 symbols — so every function name below is the loader's own, readable with
[`tools/coffsyms.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/coffsyms.py).

### 2.1 Read the arguments

The loader looks up its parameters **by name** in the argv the firmware handed it —
case-insensitively, scanning backwards, requiring a literal `name=` prefix:

```
osloader          where the loader itself is (it needs this to find its own directory)
systempartition   the FAT partition holding the loader and the HAL
osloadpartition   where the operating system lives
osloadfilename    the directory, e.g. \WINNT
osloadoptions     e.g. NODEBUG
```

If `osloader` is missing you get *"The 'osloader' parameter does not point to a valid file."*
This project met that message when a patch overran a buffer and erased the string `OsLoader` from
the veneer's argv table — the value was present, its *name* was not, and the lookup is by name.

### 2.2 `BlInitResources` — the loader opens itself

Before anything else, the loader opens **its own file** and reads its resource section, which is
where its message table lives.

That ordering has a consequence worth knowing: if this step fails, every subsequent error is
printed as a **bare hexadecimal message id** instead of a sentence, because there is no message
table to resolve it against:

```
0000232e
00002333
00002350
```

Decoded, those are *"could not start because of a computer disk hardware configuration problem"*,
*"Could not access disk partition tables"*, and the usual advice. Seeing raw numbers is a
diagnostic in itself: it means the **first** failure was `BlInitResources`, and the messages that
follow are downstream of it.

### 2.3 `BlOpen` and the filesystem recognisers

The loader has its own filesystem readers and no help from NT. To open anything it first works
out what filesystem a partition holds, by opening it **raw** and trying four recognisers in turn:

| Recogniser | What it reads |
|---|---|
| `IsFatFileStructure` | 62 bytes at offset 0 — the BIOS parameter block |
| `IsHpfsFileStructure` | 512 bytes at `0x2000` and `0x2200` |
| `IsNtfsFileStructure` | 528 bytes at offset 0 |
| `IsCdfsFileStructure` | 2048 bytes at `0x8000` — the ISO primary volume descriptor |

FAT's very first test is that byte 0 is `0xEB` or `0xE9` — a jump instruction. All four failing,
with every *read* succeeding, is the signature of **raw opens returning the wrong thing**: the
loader was handed the MBR, whose boot code is zeroed, where it expected a boot sector.

That is exactly what a firmware workaround written for CD media did to a hard disk.
→ [The veneer](Theory-The-veneer) §4

### 2.4 Load the registry

`\WINNT\SYSTEM32\CONFIG\SYSTEM` — the `SYSTEM` hive — is loaded and validated before anything
else, because it is what lists the boot drivers.

`BlLoadSystemHive` opens it, sizes it, allocates memory, seeks and reads. Then
`BlInitializeHive` validates it, and *that* is where a bad hive is caught. Worth knowing when
diagnosing: a hive can pass every header check — signature, sequence numbers, checksum — and still
be rejected, because the structural walk finds fewer allocation bins than the header's length
claims. That is what a file damaged *after* it was written looks like — on this project it was a
HAL DMA bug overwriting NT's cached FAT page, not anything wrong with the hive itself.
→ [Capturing the installed image](Emulator-Capturing-the-installed-image)

If the `SYSTEM` hive fails, the loader falls back to `system.alt`, and — only if a repair is
pending — `system.sav`.

### 2.5 Load the kernel, the HAL and the boot drivers

From the hive's `ServiceGroupOrder` and the services listed under it, the loader loads every
driver marked as boot-start, plus `NTOSKRNL.EXE` and `HAL.DLL`.

Two details a HAL author should know:

- **The HAL comes from the loader's own directory**, not from `\WINNT\SYSTEM32`. On this machine
  that is `\OS\WINNT40\HAL.DLL` on the system partition.
- The loader prints a dot per file. A row of dots and then a message is the normal shape of a
  failure here.

### 2.6 Hand off

The loader builds the **loader block** — the structure describing every loaded module, the memory
map, the configuration tree and the boot device — and jumps to the kernel.

That structure is the HAL's first sight of the machine. → [The HAL contract](Theory-The-HAL-contract)

---

## 3. What each failure looks like

A rough field guide, in the order the stages run:

| What you see | Where it is |
|---|---|
| Firmware prompt returns, *"Program complete"* | the veneer or the loader exited; nothing NT-level ran |
| Bare hex numbers after `OS Loader V4.00` | `BlInitResources` failed — §2.2 |
| *"The 'osloader' parameter does not point to a valid file"* | argv is missing a named entry — §2.1 |
| *"could not access disk partition tables"* | a `BlOpen` failed; usually raw opens are wrong — §2.3 |
| *"…\system32\ntoskrnl.exe is missing or corrupt"* | a load failed; often the same cause as above |
| *"\WINNT\SYSTEM32\CONFIG\SYSTEM is missing or corrupt"* | the hive failed validation — §2.4 |
| A blue screen with a bugcheck code | you are past the loader; the kernel is running |

The last row is the good news, even when it is a bugcheck: it means the whole chain above
succeeded. → [Decoding a bugcheck](Debugging-Decoding-a-bugcheck)

---

## 4. After the handoff

The kernel's early sequence, from the HAL's point of view:

1. `HalInitSystem(0, LoaderBlock)` — phase 0. The HAL sets up the interrupt controller, the
   clock, IRQL, and reads what it needs out of the loader block.
2. The memory manager initialises, using the loader's memory descriptors.
3. The kernel prints its banner.
4. `HalInitSystem(1, …)` — phase 1, once pool allocation and mapping exist.
5. I/O initialisation: drivers start, buses are enumerated, resources are assigned.
6. The boot device is mounted, and user mode begins.

On this machine the observable milestones are the HAL's own banner, then NT's, then
`1 System Processor [64 MB Memory]`, then the SCSI controllers coming up.

---

## Further reading

- [The veneer](Theory-The-veneer) — the stage before this one.
- [The HAL contract](Theory-The-HAL-contract) — the stage after.
- [Decoding a bugcheck](Debugging-Decoding-a-bugcheck) — including how to read the loader's own
  message table.
- [`docs/2026-09-07-booting-the-installed-disk.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/docs/2026-09-07-booting-the-installed-disk.md)
  — the investigation that established most of this page.
