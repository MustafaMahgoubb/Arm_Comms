---
tags: [embedded, embedded/automotive, flexray, tricore, aurix, infineon, moc]
aliases: [Section 8, FlexRay and Infineon TriCore, FlexRay, TriCore AURIX]
course: "08 - FlexRay & Infineon TriCore (AURIX)"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 6 (Topics 1–2)"
---

# 08 · FlexRay & Infineon TriCore (AURIX)

Deterministic, safety-critical automotive architecture at both the network and silicon levels: **FlexRay** (dual-channel 10–20 Mbit/s time-triggered bus) and **Infineon TriCore AURIX** (ASIL-D multi-core automotive MCU combining RISC, DSP, ECC memory, and hardware CSA context switching).

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [FlexRay Protocol](01-FlexRay-Protocol.md) | TDMA static/dynamic segments, dual channels A/B (10/20 Mbit/s), differential voltages (`2.5 V` idle), microtick/macrotick sync, cold start, Bus Guardian, 5 B header + 254 B payload + 24-bit CRC |
| 02 | [Infineon TriCore (AURIX)](02-Infineon-TriCore-AURIX.md) | RISC + DSP + internal peripherals, 32 GPRs (`A0–A15` / `D0–D15`), I/D-Cache + SPRAM + PMU + LMU with ECC, 16 × 256 MB segments, hardware CSA context switch (`PCXI`/`FCX`/`LCX`), privilege modes & ISR nesting |

**Suggested order:** 01 → 02. Note 01 covers the deterministic network layer; Note 02 covers the deterministic safety-critical ECU processor architecture.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 6) | Note |
|---|---|
| 1. FlexRay | [01 - FlexRay Protocol](01-FlexRay-Protocol.md) |
| 2. Infineon TriCore (AURIX) | [02 - Infineon TriCore (AURIX)](02-Infineon-TriCore-AURIX.md) |

</details>

## FlexRay & TriCore overview

```
  ┌─────────────────────────────────────────┐       ┌─────────────────────────────────────────┐
  │        FlexRay Communication Cycle      │       │      Infineon TriCore (AURIX) Core      │
  ├──────────────────┬────────────┬────┬────┤       ├─────────────────────────────────────────┤
  │ Static (TDMA)    │  Dynamic   │Sym │NIT │       │  CPU: A0–A15 (Addr) · D0–D15 (Data)     │
  │ Slots 0..63      │ Mini-slots │Win │    │       │  RISC + HW DSP (MAC) + Internal Periph  │
  │ Fixed schedule   │ Low ID prio│    │    │       ├────────────────────┬────────────────────┤
  ├──────────────────┴────────────┴────┴────┤       │ I-Cache 32KB+SPRAM │ D-Cache 128KB+SPRAM│
  │ Channel A (BP/BM) + Channel B (BP/BM)   │◄─────►│ PMU0/1 (P/DFlash)  │ LMU (Shared RAM)   │
  │ 10 Mbit/s each (redundancy or 20 Mbit/s)│       ├────────────────────┴────────────────────┤
  │ Header 5B · Payload ≤254B · CRC 24-bit  │       │ HW Context Switch: 64B CSA linked list  │
  │ Microtick/Macrotick sync · Bus Guardian │       │ Upper (auto) / Lower (1 instr) · ECC    │
  └─────────────────────────────────────────┘       └─────────────────────────────────────────┘
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **FlexRay**: Solves CAN's arbitration jitter, lack of redundancy, and 8 B payload limit, and LIN's single point of failure, delivering **10 Mbit/s per channel** (expensive; later succeeded by Automotive Ethernet).
- **TDMA schedule**: Every ECU holds the same slot table (`0..63`, configured via `FIBEX / XML / .arxml`). If one ECU fails, others simply miss its slot and keep running.
- **Dual channels (A & B, each `BP`/`BM`)**: Duplicate data for **redundancy**, split data for **20 Mbit/s**, or run 1 channel to save power. Voltages: Idle (low power) `0 V / 0 V`, Idle `2.5 V / 2.5 V` (`Diff = 0 V`), Logic `1` `3.5 V / 1.5 V` (`+2 V`), Logic `0` `1.5 V / 3.5 V` (`−2 V`).
- **Sync & Segments**: **Microticks** (local clock, e.g., 80 MHz = `12.5 ns`) build shared **Macroticks** (e.g., `1 ms = 80,000` ticks) corrected for time/frequency offset. **Cold start frame** wakes/syncs the cluster once at startup. Optional **Bus Guardian** blocks babbling nodes outside their slot. Cycle = **Static segment** (fixed TDMA slots `0..63`, Null frame if idle) + **Dynamic segment** (event/diagnostic mini-slots prioritized by lowest Frame ID) + **Symbol Window** + **NIT**.
- **FlexRay Frame**: **Header 5 B (40 bits)** = 5 status bits (`reserved`, `payload preamble`, `null`, `sync`, `startup`) + Frame ID (11) + Payload length (7, in 2-byte words) + Header CRC (11) + Cycle count (6); **Payload ≤ 254 B**; **Trailer 24-bit CRC**.
- **Infineon TriCore (AURIX, e.g., TC397x)**: Automotive **ASIL-B to ASIL-D** 32-bit MCU uniting **RISC + hardware DSP + internal peripherals** for deterministic execution. **32 GPRs**: `A0–A15` (address, `A10=SP`, `A11=RA`, `A0/A1/A8/A9` global small-data bases, `A15` implicit) and `D0–D15` (data, `D15` implicit), plus `PC`, `ISP`, `PSW`, `PCXI`.
- **TriCore Memory**: `32 KB` I-Cache + `16 KB` code SPRAM, `128 KB` D-Cache + `16 KB` data SPRAM, `PMU0/PMU1` (`PFlash`/`DFlash`/`BootROM`), `LMU` shared inter-core RAM — **ECC on every memory path**. 4 GB = `16 × 256 MB` segments: `0x8`/`0x9` cached, `0xA`/`0xB` non-cached mirrors, `0xF` peripherals. First `16 KB` of any segment = 1-cycle deterministic Near access.
- **Hardware Context Switch (CSA)**: 64-byte aligned (`(Segment << 28) | (offset << 6)`) linked list managed by `FCX` (free head), `PCXI` (last saved), `LCX` (limit trap/fail). **Upper context** (`A10–A15`, `D8–D15`, `PCXI`, `PSW`) saved **automatically** by hardware; **Lower context** (`A2–A7`, `D0–D7`, `PCXI`, `PSW`) saved in 1 instruction on demand.
- **Privilege & ISRs**: `User-0`, `User-1`, `Supervisor`. Interrupts auto-save Upper context and **disable global IRQs**; for nesting, clear the interrupt flag first, then re-enable global IRQs.

</details>
