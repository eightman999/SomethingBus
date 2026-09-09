# SomethingBus

[日本語](README.md) | **English**

**Open FPGA Hardware-in-the-Loop platform for bringing legacy expansion hardware back under Linux control.**

> Status: concept / pre-hardware PoC  
> First target: an AGP graphics card, initially a PowerColor Radeon 9600-class board (`R96LE-C3` candidate). Exact board/GPU details and any PCI-compatible strap behavior must be verified from primary documentation and measurements before hardware modification.

## What is SomethingBus?

SomethingBus is an open hardware/software experiment platform for controlling and bringing up old PC expansion hardware from a modern Linux host.

The idea is to separate the system into reusable layers:

```text
Local LLM / developer workstation
              |
        network / Git
              |
         Linux test node
     (Raspberry Pi 3 is OK)
              |
          USB / JTAG
              |
      FPGA Dev Platform
              |
      Something Connector
              |
       Personality Board
       (AGP / PCI / ...)
              |
        Legacy hardware
```

The FPGA handles timing-critical bus behavior and trace capture. Linux handles test orchestration, firmware/bitstream deployment, logging, and higher-level drivers.

A local LLM may be used as an **optional development agent** that iterates on RTL/firmware/driver code from deterministic hardware test results.

## Why?

Old expansion cards are normally usable only inside the PCs they were designed for. SomethingBus explores whether their interfaces can be preserved as executable open hardware/software rather than only as documentation.

Possible value:

- preservation of PCI/AGP-era hardware knowledge;
- reusable examples of MMIO, configuration space, DMA/GART-class concepts, option ROMs, and GPU bring-up;
- a practical FPGA/Linux hardware-in-the-loop teaching platform;
- a common host for retro-computing and homebrew CPU projects;
- reproducible compatibility data for otherwise undocumented legacy hardware;
- experimentation with automated hardware bring-up.

The goal is **not** to make a Radeon 9600 competitive with a modern GPU.

## Design principles

1. **Linux first**  
   Host-side tooling must run on standard Linux. Raspberry Pi OS / Debian ARM64 and Ubuntu x86-64 are intended targets.

2. **FPGA for timing, Linux for control**  
   Timing-critical buses are implemented in FPGA logic. A Raspberry Pi is a controller/test node, not a replacement for the FPGA.

3. **Open interfaces**  
   Hardware schematics, PCB files, RTL, firmware, test protocols, drivers, and compatibility results should be publishable.

4. **Deterministic tests before autonomous iteration**  
   The LLM proposes changes; deterministic tooling decides PASS/FAIL.

5. **Physical safety is not delegated to the LLM**  
   Voltage limits, power cut-off, bus isolation, watchdog behavior, and over-current protection must exist outside generated RTL/software.

6. **Generalize only after the first card works**  
   Initial development should target one known board. A second independently supported device is the first meaningful proof of generality.

## Planned hardware

### SomethingBus Core

The reusable FPGA side.

Responsibilities:

- USB/JTAG-facing control;
- bus transaction engine;
- programmable clocks;
- trace capture;
- test sequencer;
- watchdog;
- standardized interface to Personality Boards.

An off-the-shelf FPGA development board should be used for the first PoC. A custom core board is explicitly **not required** for the first milestone.

### Something Connector

A reusable mezzanine-style interface between the FPGA platform and bus-specific hardware.

It should expose enough FPGA I/O, grounds, clocks, management lines, and protected power/control signals to support multiple future Personality Boards.

The connector specification is **not frozen yet**.

### Personality Boards

Bus/device-specific physical interfaces.

Planned examples:

```text
Something Connector
    |-- AGP Personality Board
    |-- PCI Personality Board
    `-- future legacy buses
```

The first board is expected to be AGP-oriented.

## Linux software model

Initial development should stay in userspace:

```text
CLI / Python / C API
        |
 libsomethingbus
        |
       USB
        |
      FPGA
```

Possible later stages:

```text
Linux kernel
    |
somethingbus driver
    |
DRM/KMS or other subsystem integration
```

A normal Linux GPU device (`/dev/dri/...`) is a long-term goal, not a PoC requirement.

## Automated hardware experiment loop

A remote/local development server may iterate against a Raspberry Pi test node:

```text
1. Read previous RTL/firmware/driver + test result
2. Make one bounded change
3. Lint / simulate / optionally formally check
4. Build FPGA bitstream or software
5. Deploy to Linux test node
6. Program FPGA
7. Power-cycle target through fixed safety hardware
8. Run deterministic test
9. Capture counters / traces / measurements
10. Produce machine-readable result
11. Commit successful progress
12. Repeat
```

Example result:

```json
{
  "test": "config_read",
  "result": "fail",
  "expected_vendor": "0x1002",
  "observed_vendor": "0xffff",
  "target_response_seen": false,
  "bus_contention": false,
  "current_limit_trip": false
}
```

Raw traces should be retained when useful, while the development agent normally consumes compact summaries.

## First target

Current candidate hardware:

- PowerColor Radeon 9600-class AGP card
- board marking reported as `R96LE-C3`
- 128 MB class card

**Important:** exact ASIC revision, electrical requirements, bus-mode strapping, and board schematic correspondence are still research items. No modification should be based only on assumptions in this README.

The first target is useful because success can be measured incrementally without needing to render a desktop.

## Milestones

### M0 — Documentation and electrical mapping

- identify the exact board and GPU;
- obtain primary bus/GPU documentation where legally available;
- map power rails and relevant AGP signals;
- define safe electrical limits;
- choose FPGA development hardware.

### M1 — Linux ↔ FPGA automation

From a Raspberry Pi 3 or other Linux machine:

- program the FPGA;
- run a test;
- retrieve trace/counters;
- power-cycle the target safely;
- produce a machine-readable result.

No GPU communication is required yet.

### M2 — Something Connector Rev.0

- establish the temporary FPGA-to-Personality-Board interface;
- clock generation;
- level/interface protection;
- current/voltage monitoring;
- watchdog and hard power cut-off.

### M3 — First device response

Read a stable device/configuration identifier or equivalent first-stage response.

Success means repeated deterministic reads, not a one-off observation.

### M4 — Option ROM / identification data

Read and checksum stable device ROM/data where applicable.

### M5 — MMIO and memory access

- discover/map device resources;
- stable register access;
- test memory read/write if supported.

### M6 — Video output

For the first GPU:

- initialize a basic display path;
- render a known test pattern;
- optionally verify output using a USB capture device.

### M7 — Generalization test

Bring up a **second device/card** without redesigning the FPGA Core.

This milestone determines whether SomethingBus is a platform rather than a one-card hack.

## Safety model

Autonomous experimentation is allowed only behind fixed hardware limits.

At minimum, later hardware should consider:

- protected/controlled target power;
- over-current shutdown;
- known-safe startup state;
- bus isolation or output-enable control;
- voltage compatibility checks;
- clock-rate limits;
- FPGA watchdog;
- manual emergency power removal;
- measurement/test points.

Generated RTL must not be able to disable the fundamental protection path.

Initial electrical bring-up should be supervised manually with measurements before unattended runs are enabled.

## Non-goals for the first version

- modern GPGPU / CUDA / AI acceleration;
- universal AGP 1x/2x/4x/8x support on day one;
- direct AGP control from Raspberry Pi GPIO;
- automatic support for every ATI/NVIDIA/Matrox/SiS device;
- replacing proper electrical validation with LLM trial-and-error;
- designing a custom FPGA board before an off-the-shelf board proves the concept.

## Repository plan

For now this repository intentionally starts small:

```text
README.md
README_EN.md
```

Expected future structure:

```text
docs/
hardware/
rtl/
firmware/
host/
drivers/
tests/
compat/
```

Those directories should be added only when implementation begins.

## Project state

No hardware design is frozen and no compatibility claim has been proven yet.

The immediate question is deliberately narrow:

> Can a standard Linux machine, through an FPGA-based open test platform, reproducibly bring up one legacy AGP GPU and turn the resulting process into a reusable platform?

If yes, expand carefully from there.

## License

TBD before accepting external contributions. Hardware, HDL, host software, and documentation may use different compatible open-source/open-hardware licenses.
