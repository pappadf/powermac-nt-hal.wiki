# Reference: HAL exports

> **This page owns:** the 69 names an NT 4.0 PowerPC HAL exports, what each must do on this
> machine, and whether it is real or a stub.

The list comes from the **export tables of the shipped HALs** on the NT 4.0 PowerPC CD, read with
`tools/pe-exports.py` — names of a published interface, read and not copied.

The authoritative copy is
[`hal.exports`](https://github.com/pappadf/powermac-nt-hal/blob/main/hal.exports); this page adds
what that file cannot.

---

## How to read the status column

| | |
|---|---|
| **real** | implemented for this hardware |
| **partial** | works for what has been needed; known gaps |
| **stub** | returns honestly, does nothing |
| **empty** | present because the export must exist |

**A stub that returns success while doing nothing is the dangerous kind**, and one of them cost
this project a wall: `HalAllocateAdapterChannel` returned success without ever calling the
driver's execution routine, so a SCSI miniport was simply never asked to do anything.

---

## Initialisation and processor

| Export | Status | Notes |
|---|---|---|
| `HalInitSystem` | real | phases 0 and 1; the PRCB check, device BAT, interrupt controller, clock |
| `HalInitializeProcessor` | real | |
| `HalAllProcessorsStarted` | stub | uniprocessor |
| `HalStartNextProcessor` | stub | multiprocessor is unimplemented |
| `HalRequestIpi` | stub | same |
| `HalProcessorIdle` | real | enable interrupts and wait |
| `HalReturnToFirmware` | real | reboot via Cuda |

## IRQL and interrupts

| Export | Status | Notes |
|---|---|---|
| `KeRaiseIrql`, `KeLowerIrql` | real | **the HAL owns the IRQL**, in the PCR |
| `HalEnableSystemInterrupt`, `HalDisableSystemInterrupt` | real | Grand Central mask |
| `HalGetInterruptVector` | real | bus interrupt → vector, using the ANS routing |
| `HalStartProfileInterrupt`, `HalStopProfileInterrupt`, `HalSetProfileInterval` | stub | profiling unimplemented |

## Time

| Export | Status | Notes |
|---|---|---|
| `KeStallExecutionProcessor` | real | timebase |
| `KeQueryPerformanceCounter` | real | timebase; returns via a hidden pointer |
| `HalCalibratePerformanceCounter` | stub | |
| `HalSetTimeIncrement` | real | |
| `HalQueryRealTimeClock`, `HalSetRealTimeClock` | real | **Cuda**; seconds since 1904, converted to NT's 1601 epoch |

## Bus access

| Export | Status | Notes |
|---|---|---|
| `HalGetBusData`, `HalGetBusDataByOffset` | real | Bandit configuration space, IDSEL-encoded |
| `HalSetBusData`, `HalSetBusDataByOffset` | real | |
| `HalTranslateBusAddress` | real | refuses PCI memory below `0x80000000` — an identity translation of `0xA0000` would let a driver write over the kernel |
| `HalAssignSlotResources` | real | built from BAR sizing plus the ANS interrupt routing |
| `HalAdjustResourceList` | partial | called only from `IoAssignResources`, never from the report path |
| `HalReportResourceUsage` | **empty** | see [the video stack](Theory-The-NT-video-stack) |

## DMA

| Export | Status | Notes |
|---|---|---|
| `HalGetAdapter` | real | |
| `HalAllocateAdapterChannel` | real | was the stub that caused wall 18 |
| `IoMapTransfer` | real | out-pointer first — eight-byte returns |
| `IoFlushAdapterBuffers`, `IoFreeAdapterChannel`, `IoFreeMapRegisters` | stub | no bounce buffering needed here |
| `HalAllocateCommonBuffer`, `HalFreeCommonBuffer`, `HalFlushCommonBuffer` | partial | |
| `HalReadDmaCounter`, `HalGetDmaAlignmentRequirement`, `HalFlushIoBuffers` | stub | |

## Display

| Export | Status | Notes |
|---|---|---|
| `HalDisplayString` | real | the Cirrus framebuffer console |
| `HalQueryDisplayParameters`, `HalSetDisplayParameters` | real | so Setup lays out its UI |
| `HalAcquireDisplayOwnership` | real | |

## Firmware and environment

| Export | Status | Notes |
|---|---|---|
| `HalGetEnvironmentVariable`, `HalSetEnvironmentVariable` | real | the ARC environment. `SYSTEMPARTITION` is synthesised — ledger row 11 |
| `HalCallBios` | stub | no BIOS on this machine |
| `HalMakeBeep` | stub | |

## Disks — the ones that surprise people

| Export | Status | Notes |
|---|---|---|
| `IoReadPartitionTable` | real | MBR, over synchronous IRPs |
| `IoWritePartitionTable` | real | including the extended-chain layout convention Setup expects |
| `IoSetPartitionInformation` | real | |
| `IoAssignDriveLetters` | real | one letter per recognised partition, in NT's order |

Yes, the **partition table** is the HAL's responsibility on this architecture.
→ [The HAL contract](Theory-The-HAL-contract) §6

## Caches

| Export | Status |
|---|---|
| `HalSweepDcache`, `HalSweepDcacheRange`, `HalSweepIcache`, `HalSweepIcacheRange` | real |
| `KeFlushWriteBuffer` | real |

## Kernel debugger

| Export | Status | Notes |
|---|---|---|
| `KdPortInitialize`, `KdPortGetByte`, `KdPortPutByte`, `KdPortPollByte`, `KdPortSave`, `KdPortRestore` | partial | ESCC |
| `KdComPortInUse` | **DATA** | a variable, not a function |

## This machine's own

| Export | Status | Notes |
|---|---|---|
| `HalPxiCommandAdb`, `HalPxiAdbSetCallback`, `HalPxiAdbAutopoll` | real | the ADB contract a keyboard driver imports. Names and prototypes from maciNTosh's `halpxi.h` |

## Crash dump

| Export | Status |
|---|---|
| `HalAllocateCrashDumpRegisters` | stub |

---

## Next

- [The HAL contract](Theory-The-HAL-contract)
- [Building the HAL](Emulator-Building-the-HAL)
