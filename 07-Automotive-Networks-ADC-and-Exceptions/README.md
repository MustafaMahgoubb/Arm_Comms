---
tags: [embedded, embedded/automotive, lin, can, can-fd, iso-tp, uds, j1939, xcp, adc, cortex-m, exceptions, moc]
aliases: [Section 7, Automotive Networks ADC and Exceptions, Automotive Protocols, CAN LIN J1939 XCP]
course: "07 - Automotive Networks, ADC & Exceptions"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 5 (Topics 1–8)"
---

# 07 · Automotive Networks, ADC & Exceptions

The automotive communication stack from low-cost single-wire sub-networks to high-speed deterministic buses, diagnostics, and live calibration — plus analog-to-digital conversion and ARM Cortex-M exception handling.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [LIN Protocol](01-LIN-Protocol.md) | Single-wire open-drain sub-network, Break/Sync/PID header, Classic vs Enhanced checksum, schedule tables, LDF, UDS over LIN (`0x3C`/`0x3D`) |
| 02 | [CAN & CAN FD](02-CAN-and-CAN-FD.md) | Differential twisted pair, wired-AND arbitration, 11-bit/29-bit frames, bit stuffing, TEC/REC error states, Classic CAN speed limits, CAN FD BRS & 64-byte payload |
| 03 | [CAN TP (ISO-TP) & UDS on CAN](03-CAN-TP-ISO-TP-and-UDS.md) | ISO 15765-2 transport segmentation (SF, FF, CF, FC), PCI bytes, Block Size (`BS`), `STmin`, padding, CAN FD TP, multi-frame transfer walkthrough |
| 04 | [J1939 & XCP / CCP Calibration](04-J1939-and-XCP-CCP-Calibration.md) | Heavy-duty 29-bit PGN/SPN, dynamic Address Claim (64-bit NAME), TP.CM/TP.DT (`0xEC00`/`0xEB00`), BAM, XCP/CCP live ECU calibration, A2L files, DAQ |
| 05 | [ADC (Analog-to-Digital Converter)](05-ADC-Analog-to-Digital-Converter.md) | Resolution & quantization formula, RAMP vs SAR vs FLASH architectures, STM32 single-ended/differential/DMA/groups, measuring very low/high/drifting voltages |
| 06 | [ARM Cortex-M Exceptions](06-Cortex-M-Exceptions.md) | Exceptions vs interrupts, Reset/NMI/HardFault/MemManage/BusFault/UsageFault, OS trio (`SVCall`, `PendSV`, `SysTick`), mask registers (`PRIMASK`, `FAULTMASK`, `BASEPRI`) |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06. Notes 01–04 climb the automotive networking stack; Notes 05–06 cover essential MCU hardware (ADC) and core fault/OS exception mechanisms.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 5) | Note |
|---|---|
| 1. LIN (Local Interconnect Network) | [01 - LIN Protocol](01-LIN-Protocol.md) |
| 2. CAN (Controller Area Network) | [02 - CAN & CAN FD](02-CAN-and-CAN-FD.md) |
| 3. Classic CAN Limitations & CAN FD | [02 - CAN & CAN FD](02-CAN-and-CAN-FD.md) |
| 4. CAN TP (ISO-TP) & UDS on CAN | [03 - CAN TP (ISO-TP) & UDS on CAN](03-CAN-TP-ISO-TP-and-UDS.md) |
| 5. J1939 (Heavy-Duty CAN) | [04 - J1939 & XCP / CCP Calibration](04-J1939-and-XCP-CCP-Calibration.md) |
| 6. XCP / CCP (Calibration) | [04 - J1939 & XCP / CCP Calibration](04-J1939-and-XCP-CCP-Calibration.md) |
| 7. ADC (Analog-to-Digital Converter) | [05 - ADC (Analog-to-Digital Converter)](05-ADC-Analog-to-Digital-Converter.md) |
| 8. Cortex-M Exceptions | [06 - ARM Cortex-M Exceptions](06-Cortex-M-Exceptions.md) |

</details>

## Automotive network stack overview

```
  ┌───────────────────────────────────────────────────────────────────────────┐
  │                        Application / Diagnostic Layer                     │
  │   UDS (ISO 14229)      J1939 PGN / SPN      XCP / CCP (+ A2L, DAQ)        │
  ├──────────────────────┬────────────────────┬───────────────────────────────┤
  │    Transport Layer   │  ISO-TP (15765-2)  │  J1939-21 (TP.CM / TP.DT)     │
  │   (Segmentation &    │  SF / FF / CF / FC │  RTS / CTS / ACK / BAM / Abort│
  │    Flow Control)     │  LIN TP (0x3C/3D)  │                               │
  ├──────────────────────┴────────────────────┴───────────────────────────────┤
  │                        Data Link & Physical Layer                         │
  │  ┌─────────────────────┐   ┌───────────────────────────┐   ┌───────────┐  │
  │  │  LIN (≤20 kbit/s)   │   │  CAN (1 Mbit/s, 8 B)      │   │  MCU Core │  │
  │  │  1-wire open-drain  │◄─►│  CAN FD (5–8 Mbit/s, 64B) │◄─►│  ADC      │  │
  │  │  Single master      │   │  Twisted pair + 120 Ω     │   │  Cortex-M │  │
  │  │  Schedule table     │   │  Wired-AND arbitration    │   │  Exceptions│ │
  │  └─────────────────────┘   └───────────────────────────┘   └───────────┘  │
  └───────────────────────────────────────────────────────────────────────────┘
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **LIN**: Cheap, slow (≤20 kbit/s, typically 19,200 bit/s) single-wire open-drain sub-network under a CAN gateway. Single master + multi-slave, broadcast, half-duplex. **Header** (master only: Break >13 low bits + 1–3 high Delimiter + Sync `0x55` + 8-bit PID = 6-bit ID + `P0`/`P1` parity) + **Response** (Data 1–8 B + Checksum). **Classic checksum** (data only: LIN 1.x & always diagnostic frames `0x3C`/`0x3D`); **Enhanced checksum** (data + PID: LIN 2.0+). Governed by a **Schedule Table** and described in an **LDF** file.
- **CAN**: Differential twisted pair (`CAN-H − CAN-L`) with `120 Ω` termination at both ends. Broadcast, multi-master, message-oriented. **Non-destructive wired-AND arbitration**: dominant `0` beats recessive `1`, so the **lowest ID wins**. Standard 11-bit ID vs Extended 29-bit ID (`IDE=1`). **Bit stuffing**: insert 1 opposite bit after 5 identical bits (sync + short-circuit detection). **Error states** driven by `TEC`/`REC`: Error Active → Error Passive (`≥128`) → Bus-Off (`TEC > 255`).
- **Classic CAN vs CAN FD**: Classic CAN is capped at `1 Mbit/s` (arbitration propagation delay `T_bit ≥ 2 × propagation delay` and ACK slot round-trip) and `8 B` payload. **CAN FD** adds `FDF`, `BRS` (switches to 5–8+ Mbit/s during the data phase), `ESI`, non-linear DLC up to **64 bytes**, a 3-bit modulo-8 stuff count + parity, and 17-bit (`≤16 B`) or 21-bit (`>16 B`) CRC with fixed stuff bits every 4 bits in the CRC field.
- **CAN TP (ISO-TP, ISO 15765-2)**: Segments UDS messages up to 4095 bytes over CAN using Request/Response CAN IDs (no NAD). 4 PCI frame types: **SF** (`0|len`, ≤7 B), **FF** (`1|12-bit len`, 6 B), **CF** (`2|SN 0..15`, 7 B), **FC** (`3|FS`, `BS`, `STmin`). **FC is always sent by the receiver** (`FS`: `0` = CTS, `1` = Wait, `2` = Overflow/Abort).
- **J1939**: Heavy-duty SAE standard over 29-bit CAN (`Priority 3 | PGN 18 (EDP|DP|PF|PS) | SA 8`). `PF 0–239` = peer-to-peer (`PS` = Destination Address); `PF 240–255` = broadcast (`PS` = Group Extension). **SPN** identifies each signal. **Address Claim** resolves conflicts via 64-bit `NAME` (lowest wins). Transport uses `TP.CM` (`0xEC00`: `RTS=0x10`, `CTS=0x11`, `EndOfMsgACK=0x13`, `BAM=0x20`, `Abort=0xFF`) and `TP.DT` (`0xEB00`).
- **XCP / CCP**: Live ECU calibration and measurement over CAN (CCP) or any transport (XCP). Uses an **A2L** file (variable name, address, type, size, conversion formula) as the contract between PC master and ECU slave. Supports **Upload** (read), **Download** (write), **Polling**, and real-time **DAQ** (event-based periodic timestamped streams).
- **ADC**: Converts analog `Vin` to digital `Vin / Vref × (2^n − 1)`. Architectures: **RAMP** (slow, value-dependent), **SAR** (binary search in `n` steps — most common in MCUs), **FLASH** (parallel comparators — fastest, largest). STM32 supports single-ended/differential inputs, SW/Timer triggers, single/continuous modes, DMA, and regular/injected groups. Low voltages → lower `Vref`; high voltages → resistor divider + RC filter; drifting `Vref` → read internal `Vref` (~1.2 V) or external reference channel.
- **Cortex-M Exceptions**: Internal core events vs external peripheral IRQs. Core faults: `Reset`, `NMI`, `HardFault` (fixed priority, un-disableable), `MemManage`, `BusFault`, `UsageFault`. OS trio: `SVCall` (synchronous OS service request), `PendSV` (lowest priority, context switch), `SysTick` (OS tick). Masking: `PRIMASK` (all configurable IRQs), `FAULTMASK` (all except NMI), `BASEPRI` (blocks priority `≥ N`).

</details>
