---
tags: [embedded, arm, cortex-m4, moc]
aliases: [Section 2, ARM Cortex-M4 Architecture, Cortex-M4]
course: "02 - ARM Cortex-M4 Architecture"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 2 (Topics 9–21)"
---

# 02 · ARM Cortex-M4 Architecture

Inside the ARM Cortex-M4 core that powers the STM32F401CC: ARM's licensing model and Cortex profiles, internal core blocks and fixed PPB addresses, the mandatory 4 GB memory map, alignment and endianness, processor states/modes and Thumb-2, the register bank, dual stack pointers (`MSP`/`PSP`), hardware interrupt stacking, `xPSR`/`CONTROL`, compiler stack frames, atomic bit-banding, SWD/JTAG debugging, and the three STM32 reference documents.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [ARM History, Profiles & Cortex-M4 Internals](01-ARM-History-Profiles-and-Cortex-M4-Internals.md) | ARM licensing model, Cortex-A/R/M profiles, FPU/MPU/NVIC/SysTick/Debug/Bus Matrix, fixed PPB addresses |
| 02 | [ARM Memory Map, Alignment & Endianness](02-ARM-Memory-Map-Alignment-and-Endianness.md) | 4 GB fixed map, STM32F401CC boot & regions, word alignment, struct padding, little- vs big-endian |
| 03 | [Processor States, Modes & Instruction Sets](03-Processor-States-Modes-and-Instruction-Sets.md) | Thumb vs Debug state, Thread vs Handler mode, Privileged vs Unprivileged (`SVC`), ARM vs Thumb vs Thumb-2 |
| 04 | [Register Bank, Stack & Special Registers](04-Register-Bank-Stack-and-Special-Registers.md) | `R0–R15`, `S0–S31`, `LDR`/`STR`/`PUSH`/`POP`, `MSP`/`PSP`, `LR`, hardware stacking, `xPSR`, `CONTROL`, `MRS`/`MSR` |
| 05 | [Compiler Local Variables & Bit-Banding](05-Compiler-Local-Variables-and-Bit-Banding.md) | SP-relative local stack frames, stack overflow risks, atomic bit-banding formula, macros, `BSRR` alternative |
| 06 | [Debugging & STM32F401CC Documents](06-Debugging-and-STM32F401CC-Documents.md) | JTAG/cJTAG/SWD, pinout (`PA13`/`PA14`/`PB3`), debugger features, SWO/parallel trace, Datasheet/RM0368/PM0214 |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 2) | Note |
|---|---|
| 9. ARM: History & Profiles | [01 - ARM History, Profiles & Cortex-M4 Internals](01-ARM-History-Profiles-and-Cortex-M4-Internals.md) |
| 10. Inside the Cortex-M4 | [01 - ARM History, Profiles & Cortex-M4 Internals](01-ARM-History-Profiles-and-Cortex-M4-Internals.md) |
| 11. The ARM Memory Map | [02 - ARM Memory Map, Alignment & Endianness](02-ARM-Memory-Map-Alignment-and-Endianness.md) |
| 12. Processor States & Modes | [03 - Processor States, Modes & Instruction Sets](03-Processor-States-Modes-and-Instruction-Sets.md) |
| 13. Instruction Set States & Memory Alignment | [03 - Processor States, Modes & Instruction Sets](03-Processor-States-Modes-and-Instruction-Sets.md) & [02 - ARM Memory Map, Alignment & Endianness](02-ARM-Memory-Map-Alignment-and-Endianness.md) |
| 14. Register Bank & Basic Assembly | [04 - Register Bank, Stack & Special Registers](04-Register-Bank-Stack-and-Special-Registers.md) |
| 15. Stack (`MSP`/`PSP`), `LR` & Interrupts | [04 - Register Bank, Stack & Special Registers](04-Register-Bank-Stack-and-Special-Registers.md) |
| 16. Special Registers: `xPSR` & `CONTROL` | [04 - Register Bank, Stack & Special Registers](04-Register-Bank-Stack-and-Special-Registers.md) |
| 17. Compiler & Local Variables | [05 - Compiler Local Variables & Bit-Banding](05-Compiler-Local-Variables-and-Bit-Banding.md) |
| 18. Bit Alias (Bit-Banding) | [05 - Compiler Local Variables & Bit-Banding](05-Compiler-Local-Variables-and-Bit-Banding.md) |
| 19. Endianness | [02 - ARM Memory Map, Alignment & Endianness](02-ARM-Memory-Map-Alignment-and-Endianness.md) |
| 20. Debugging | [06 - Debugging & STM32F401CC Documents](06-Debugging-and-STM32F401CC-Documents.md) |
| 21. STM32F401CC (Black Pill) — Documents | [06 - Debugging & STM32F401CC Documents](06-Debugging-and-STM32F401CC-Documents.md) |

</details>

## Architecture overview

```
  ┌──────────────────────────────────────────────────────────────────────┐
  │                       ARM Cortex-M4 Core                             │
  │                                                                      │
  │  ┌──────────────────────┐   ┌─────────────┐   ┌──────────────────┐   │
  │  │ Processor Core + FPU │   │    NVIC     │   │  Debug (SWJ-DP)  │   │
  │  │ R0–R15, S0–S31, xPSR │   │  SysTick    │   │ FPB / DWT / ITM  │───┼──► SWD / JTAG
  │  │ CONTROL (MSP/PSP)    │   │  MPU / SCB  │   └──────────────────┘   │    (ST-Link)
  │  └──────────┬───────────┘   └──────┬──────┘                          │
  │             └──────────┬───────────┘                                 │
  │                        ▼                                             │
  │                  ┌────────────┐                                      │
  │                  │ Bus Matrix │                                      │
  │                  └─┬──┬──┬──┬─┘                                      │
  └────────────────────┼──┼──┼──┼────────────────────────────────────────┘
         I-Code (AHB) ─┘  │  │  └─ PPB (0xE000_0000 — NVIC/SysTick/MPU/SCB)
         D-Code (AHB) ────┘  └──── System (AHB-Lite → SRAM & AHB/APB Peripherals)
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **ARM** (founded Nov 1990 by Apple, Acorn, VLSI) licenses CPU cores; vendors (ST, TI, NXP) add Flash, SRAM, and peripherals. Three profiles since ARMv7: **Cortex-A** (Application/OS), **Cortex-R** (Real-time/safety), **Cortex-M** (Microcontroller). **Cortex-M4** = `ARMv7E-M` (`M3` + DSP + optional FPU).
- **Fixed Core Peripheral Addresses (PPB)**: SysTick `0xE000_E010`, NVIC `0xE000_E100`, SCB `0xE000_ED00`, MPU `0xE000_ED90`. Same across every Cortex-M4 vendor.
- **4 GB Memory Map**: Code (`0x0000_0000`), SRAM (`0x2000_0000`), Peripherals (`0x4000_0000`), External RAM (`0x6000_0000`), External Devices (`0xA000_0000`), System/PPB (`0xE000_0000`). On STM32F401CC (`BOOT0=0`), Flash (`0x0800_0000`, 256 KB) aliases to `0x0000_0000` so reset loads `MSP` from `0x0000_0000` and `Reset_Handler` from `0x0000_0004`.
- **Alignment & Endianness**: 4-byte word aligned via `addr & 0xFFFFFFFC`; SP is always word-aligned; Cortex-M4 supports unaligned `LDR`/`STR` (slower, optional trap via `SCB->CCR.UNALIGN_TRP`). STM32/Cortex-M4 is **little-endian** (LSB at lowest address); `REV` swaps byte order in 1 cycle.
- **States, Modes & ISA**: **Thumb state** (normal) vs **Debug state** (halted). Inside Thumb state: **Thread mode** (Priv or Unpriv, `MSP` or `PSP`) vs **Handler mode** (always Privileged, always `MSP`). Unpriv → Priv requires an exception (`SVC`). Cortex-M4 runs **Thumb-2 only** (16 + 32-bit); `EPSR.T` must stay `1` (odd vector addresses) or `HardFault`.
- **Registers & Stack**: `R0–R12` GPR, `R13` (`SP`: `MSP`/`PSP` via `CONTROL.SPSEL`), `R14` (`LR`), `R15` (`PC`), `S0–S31` (`D0–D15`) FPU. `STR r3, [r0]` puts source first. On interrupt, hardware stacks 8 registers (`R0–R3, R12, LR, PC, xPSR`), loads `EXC_RETURN` into `LR`, and unstacks on `BX LR`.
- **Special Registers**: `xPSR` = `APSR` + `IPSR` (read-only) + `EPSR`. `CONTROL` = `nPRIV` (bit 0), `SPSEL` (bit 1), `FPCA` (bit 2). Accessed via `MRS`/`MSR` (register operands only, no immediates) + `ISB`.
- **Locals & Bit-Banding**: Local variables live at SP-relative offsets (`SUB sp`/`ADD sp`). Bit-banding maps 1 bit in a 1 MB region (`0x2000_0000` SRAM / `0x4000_0000` Peri) to a 32-bit word in a 32 MB alias (`0x2200_0000` / `0x4200_0000`): `alias_base + (byte_offset * 32) + (bit * 4)` for atomic single-store bit writes.
- **Debugging & Docs**: **SWD** (`PA13` SWDIO, `PA14` SWCLK, optional `PB3` SWO, `nRST`) vs **JTAG** (Joint Test Action Group, 4 pins). Read **Datasheet** (hardware/pinout), **RM0368** (peripherals/registers), **PM0214** (Cortex-M4 core). Genuine Black Pill has a **25 MHz** HSE crystal.

</details>
