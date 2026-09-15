# The veneer

> **The ARC tree is built from what `/chosen bootpath` names.** Measured 15 September: with
> `bootpath` on the hard disk the tree holds one `FloppyDiskPeripheral`, and it is the `fdisk(0)`
> tail of the **CD-ROM** path, not a floppy drive. Point `bootpath` at `/bandit/gc/swim3` and a
> second `DiskController` and `FloppyDiskPeripheral` appear — but the veneer has no SWIM3 case, so
> it derives `multi(0)other(0)other(0)`, and `VrOpen` on that returns `EIO`. The device is found;
> the I/O is what fails, even though Open Firmware reads the same drive with `read-blocks`.

> **This page owns:** `VENEER.EXE` — the program that makes Open Firmware look like ARC, and
> without which none of this would boot.

Windows NT's PowerPC edition expects [ARC](Theory-ARC) firmware. A Power Macintosh has
[Open Firmware](Theory-Open-Firmware). Those are not similar systems with different names; they
disagree about almost everything — how the machine is described, how you open a device, where
boot settings live.

The veneer is the bridge. It is a program that runs *on top of* Open Firmware and *presents* an
ARC firmware to whatever it loads next. Understanding it is unavoidable, because on this machine
it sits between NT and every single thing NT wants from the hardware.

---

## 1. What it is, and where it came from

`VENEER.EXE` was written by **FirmWorks** for Microsoft in 1996, and it is the reason a
PowerPC NT could be made to boot on Open Firmware machines at all. It reports itself as
`VENEERVERSION=FirmWorks,ENG,3.0,…`.

Mechanically it is:

- a **raw COFF image** — not a PE, no MZ stub, the file begins with the COFF header,
- loaded and started by Open Firmware like any other client program,
- and, helpfully for anyone trying to understand it, **shipped with its symbol table intact** —
  1,512 symbols, including a named symbol for every string constant.

That last point is why this page can be specific. Function names like `VrOpen`, `NodeToPath`,
`choose_args` and `FindInLocalEnv` are the veneer's own.

It is a Microsoft/FirmWorks binary. This project reads it and patches it in memory; it has never
been modified on disk or redistributed, and it is not in the repository.

---

## 2. What it has to do

Four jobs, and each has bitten this project at least once.

```
        Open Firmware                          the veneer                         NT
  ┌──────────────────────┐            ┌─────────────────────────┐        ┌────────────────┐
  │ device tree          │  ────────► │ ARC configuration tree  │ ─────► │ the loader's   │
  │ /bandit/53c825/sd    │            │ multi(0)scsi(1)disk(0)  │        │ view of the    │
  │                      │            │                         │        │ machine        │
  │ client interface     │  ◄───────  │ ARC firmware vector     │ ◄───── │ Open/Read/Seek │
  │ open/read/seek/…     │            │ table (Open, Read, …)   │        │                │
  │                      │            │                         │        │                │
  │ nvram, /chosen       │  ────────► │ ARC environment         │ ─────► │ OSLOADER=…     │
  └──────────────────────┘            │                         │        │ SYSTEMPARTITION│
                                      │ argv for the loader     │ ─────► │ OsLoader=…     │
                                      └─────────────────────────┘        └────────────────┘
```

1. **Convert the device tree into a configuration tree.** Open Firmware describes a SCSI disk as
   `/bandit@F2000000/53c825@12/sd@0,0`; ARC wants
   `multi(0)scsi(1)disk(0)rdisk(0)`. The veneer walks the tree and builds the ARC one.
2. **Implement the ARC firmware vector** — `Open`, `Close`, `Read`, `Seek`, `Write`,
   `GetEnvironmentVariable`, `GetMemoryDescriptor` and the rest — on top of Open Firmware's client
   interface.
3. **Serve an environment**, since the loader needs `OSLOADER`, `SYSTEMPARTITION` and friends.
4. **Build the loader's argv** and start it.

---

## 3. The tree it produces

On this machine the configuration tree the veneer builds looks like this (abridged):

```
device-tree                          ← the ARC root; its Identifier is what Setup matches on
  PowerPC-604  + caches
  memory
  multi(0)                           ← the first Bandit's PCI bus
    scsi(0) → cdrom(0) → fdisk(0)
    scsi(1) → disk(0)  → rdisk(0)
    net(0), serial(0), serial(1), other (floppy), key, point, video
  multi(1..3)                        ← the second Bandit and two further nodes
```

Two consequences follow immediately, and both cost walls:

- **The ARC root identifier is `device-tree`**, the Open Firmware root's `name`. NT's Setup picks
  a HAL by matching that identifier against a table in `TXTSETUP.SIF`, and `device-tree` matches
  nothing — which is why Setup drops into its hardware menu and asks.
  → [How Setup chooses a HAL](Theory-How-Setup-chooses-a-HAL)
- **Device identifier strings matter.** The SCSI controllers were reported with a model string NT
  did not recognise, so no miniport bound to them, and the machine had no disk. Eleven bytes of
  patched string fixed it.

---

## 4. Opening things: the fault line

This is where most of the veneer's trouble lives, so it is worth understanding properly.

An ARC path can name either a **whole device** or a **file on it**:

| ARC path | meaning |
|---|---|
| `multi(0)scsi(1)disk(0)rdisk(0)partition(1)` | partition 1, as raw sectors |
| `multi(0)scsi(1)disk(0)rdisk(0)partition(1)\os\winnt40\osloader.exe` | a file in that partition |

The veneer translates both into a single Open Firmware path with arguments:

```
/bandit@F2000000/53c825@12/sd@0,0 : 1 , \os\winnt40\osloader.exe
                                    │   └── the file, if there is one
                                    └────── the partition number
```

The ARC path is parsed, the device part resolved to an Open Firmware node, and the partition
number and file path appended as arguments. Open Firmware then does the rest — it parses the
partition map and reads the filesystem.

**Why NT needs the raw form to work too.** NT's loader has its own FAT, NTFS, HPFS and CDFS
readers. Before it can open a file it opens the *partition* and reads sector 0 to work out which
filesystem it is. If a raw open silently returns the whole disk instead of the partition, the
loader reads the MBR where it expected a BIOS parameter block, no filesystem is recognised, and
you get an error about disk partition tables that has nothing to do with partition tables.

Both of this project's longest firmware detours were this:

- On **CD**, Apple's Open Firmware answers a `:N` argument on an ISO by handing back the root
  *directory* as a file. Asking for sector 0 gave a directory record instead, a checksum failed,
  and NT declared the boot device inaccessible.
- On **hard disk**, the workaround for that CD behaviour — which forces every raw open down the
  whole-device route — is exactly wrong, because for an MBR disk `:N` is the *only* thing that
  gives partition-relative sectors.

The general lesson is on [the ledger](Project-Ledger-of-workarounds): a firmware workaround is
correct only for the media that produced it.

---

## 5. The environment, and one off-by-one

The veneer keeps a local table of environment variables and serves
`GetEnvironmentVariable` from it. Two details matter if you ever have to put values into it.

`VrGetEnvironmentVariable` returns `entry + strlen(name)`, and the lookup in `FindInLocalEnv`
compares `strlen(name) - 1` characters. Taken together, entries must be stored as the **name and
value concatenated with no separator between them**:

```
SYSTEMPARTITIONmulti(0)scsi(1)disk(0)rdisk(0)partition(1)
^^^^^^^^^^^^^^^ name    ^ value starts here, with no '='
```

Store them the obvious way — `NAME=value` — and every value comes back with a leading `=`, which
produces boot paths like `=multi(0)scsi(1)…` and a set of failures that look nothing like a
string bug.

**There is nowhere to keep them.** A real ARC machine has NVRAM; this one does not. Open
Firmware's own nvram is a different format with a different owner, so the ARC environment lives
only in RAM and a reboot loses it. That is why booting an installed system on this machine
currently requires injecting the environment from outside — see
[Booting the installed system](Emulator-Booting-the-installed-system) — and it is one of the
larger outstanding problems.

---

## 6. The loader's argv

The veneer hands `OSLOADER.EXE` a conventional ARC argv: the program path, then `Name=value`
pairs built from the environment.

```
Argv[0]: multi(0)scsi(1)disk(0)rdisk(0)partition(1)\os\winnt40\osloader.exe
Argv[1]: OsLoader=multi(0)scsi(1)disk(0)rdisk(0)partition(1)\os\winnt40\osloader.exe
Argv[2]: SystemPartition=multi(0)scsi(1)disk(0)rdisk(0)partition(1)
Argv[3]: OSLoadFilename=\WINNT
Argv[4]: OSLoadPartition=multi(0)scsi(1)disk(0)rdisk(0)partition(2)
Argv[5]: OSLoadOptions=NODEBUG
Argv[6]: LoadIdentifier=Windows NT Workstation Version 4.00
Argv[7]: ConsoleIn=multi(0)serial(0)line(0)
Argv[8]: ConsoleOut=multi(0)serial(0)line(0)
```

The loader looks these up **by name**, case-insensitively, scanning backwards. It is not
positional, and an entry whose name is empty is emitted as a bare value and is therefore
invisible to the lookup — a failure mode this project met when a patch overran a buffer and
erased the string `OsLoader` from the veneer's own argv table.

---

## 7. Its debug output

The veneer has extensive built-in tracing, controlled by a bitmask. This is not documented
anywhere else that we could find, and it is the single most useful tool for understanding what
the firmware is doing.

| Bit | What it traces |
|---|---|
| `0x0001` | `VrGetChild`, `VrGetPeer`, `VrGetParent`, `VrGetComponent`, `VrGetConfigurationData` |
| `0x0008` | the Open Firmware → ARC device-tree conversion |
| `0x0010` | memory descriptors |
| `0x0020` | `main`, `parse_args`, `find_boot_dev`, the boot file and OsLoader paths |
| `0x0040` | the `Vr*Initialize` phases, `select_boot`, `choose_args` |
| `0x0100` | `ArcPathToNode`, `NodeToPath` — how an ARC path becomes an Open Firmware path |
| `0x0200` | `VrOpen`, `VrClose`, `VrMount`, `VrGetFileInformation`, `VrGetDirectoryEntry` |
| `0x0800` | `VrLoad` |
| `0x1000` | `VrRead`, `VrWrite`, `VrSeek`, `VrGetReadStatus` |
| `0x2000` | `Argv[n]` — the argv actually handed to the loader |
| `0x4000` | `VrGetEnvironmentVariable`, `VrSetEnvironmentVariable`, `GetEnvVar`, `FindInLocalEnv` |

Two are worth knowing by heart. **`0x2000`** prints the argv above, which answers "what did the
firmware actually tell the loader?" in one line. **`0x1000`** traces every read and seek, which
answers "is it reading the partition or the whole disk?" — the question in §4.

[`tools/mkbootscript.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkbootscript.py)
sets the mask with `--vrdebug`.

---

## 8. Reading it yourself

Because the symbol table survived, the veneer is unusually approachable. This project's
[`tools/coffsyms.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/coffsyms.py) and
[`tools/coffdis.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/coffdis.py) exist
for exactly this — a PE disassembler will not open it, because there is no MZ stub to find.

```sh
python3 tools/coffsyms.py /path/to/PPC/VENEER.EXE VrOpen
python3 tools/coffdis.py  /path/to/PPC/VENEER.EXE 0x54494 0x546c0
```

Every claim on this page came out of those two tools plus the tracing in §7.
→ [Reading NT binaries](Debugging-Reading-NT-binaries)

---

## 9. The patches this project carries

The veneer has bugs, and this machine's firmware situation needs a few things it does not do. The
patches are applied **in memory at run time**, never to the file, and each is recorded on
[the ledger of workarounds](Project-Ledger-of-workarounds) with what would replace it.

| Patch | Why |
|---|---|
| `OFClose` return-value slot | Every close leaked an Open Firmware instance until the firmware ran out |
| `VrOpen`'s partition branch | **CD only.** Forces raw opens down the whole-device route, which an ISO needs and an MBR disk must not have |
| SCSI model string | So NT's miniport recognises the controllers and the machine has a disk |
| Boot-file path | Points the loader at the installed system rather than the CD's installer |
| ARC environment injection | Because there is no NVRAM to have kept it in |

A complete catalogue, with addresses, is on
[Reference: veneer patch catalogue](Reference-Veneer-patch-catalogue).

The long-term answer to all of them is a **replacement for the veneer** — either an ARC
implementation of our own or an upstreamed set of fixes — and that is an open project.

---

## Further reading

- [Open Firmware](Theory-Open-Firmware) — what is underneath it.
- [ARC](Theory-ARC) — what it is pretending to be.
- [The NT boot chain](Theory-The-NT-boot-chain) — what it hands off to.
- [`docs/2026-09-07-booting-the-installed-disk.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/docs/2026-09-07-booting-the-installed-disk.md)
  — the investigation that established most of this page.
