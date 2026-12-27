---
tags: [embedded, reference, cheat-sheet, stm32, cortex-m, rtos, freertos, can, lin, flexray, tricore]
aliases: [Cheat Sheets, Must-Memorize Numbers, Quick Reference Numbers]
course: "12 - Reference Appendices"
source: "ARM_Cortex-M4_STM32_Notes.pdf (Appendix B) & Embedded_Systems_OS_FreeRTOS_ARM.pdf (Appendix B)"
---

# Cheat Sheets — Must-Memorize Numbers & Facts

[← Section 12: Reference Appendices](README.md)

> [!TIP]
> Every address, register offset, clock limit, priority rule, and protocol constant from **Appendix B** of both course PDFs, grouped for rapid pre-interview and lab lookup.

---

## 1. ARM Cortex-M4 & STM32F401 (Memory, Clocks, Core & Board)

*Source: `ARM_Cortex-M4_STM32_Notes.pdf` — Appendix B*

| Item | Value |
|---|---|
| **Address space** | 32-bit → `4 GB` |
| **Flash / SRAM (STM32F401CC)** | `256 KB @ 0x0800_0000` / `64 KB @ 0x2000_0000` |
| **Peripherals base** | `0x4000_0000` (APB1) / `0x4001_0000` (APB2) / `0x4002_0000` (AHB1) |
| **RCC base & offsets** | `0x4002_3800` — `CR 0x00`, `PLLCFGR 0x04`, `CFGR 0x08`, `AHB1ENR 0x30`, `APB1ENR 0x40`, `APB2ENR 0x44` |
| **Core peripherals (PPB)** | `SysTick 0xE000_E010`, `NVIC 0xE000_E100`, `SCB 0xE000_ED00`, `MPU 0xE000_ED90` |
| **Bit-band regions** | SRAM `0x2000_0000` → alias `0x2200_0000` \| Peripherals `0x4000_0000` → alias `0x4200_0000` |
| **Bit-band formula** | `alias = base + offset × 32 + bit × 4` |
| **Clock sources** | `HSI 16 MHz`, `HSE 4–26 MHz` (Black Pill `25 MHz`), `LSI 32 kHz`, `LSE 32.768 kHz` |
| **Max frequencies** | `SYSCLK / AHB 84 MHz`, `APB1 42 MHz`, `APB2 84 MHz`, `USB 48 MHz` |
| **PLL constraints & formula** | `f_in / M = 1–2 MHz`, `VCO = 192–432 MHz`, `SYSCLK = f_in × N / (M × P)` |
| **84 MHz from HSI** | `M = 8`, `N = 168`, `P = 4`, `Q = 7` |
| **Flash latency @ 84 MHz** | `2 wait states` (`FLASH_ACR = 0x4002_3C00`) |
| **SW / SWS (`RCC_CFGR`)** | `00` = HSI, `01` = HSE, `10` = PLL |
| **Core & FPU registers** | `R0–R12` GPR, `R13` SP, `R14` LR, `R15` PC, `S0–S31` FPU |
| **CONTROL register** | `bit 0` = `nPRIV`, `bit 1` = `SPSEL`, `bit 2` = `FPCA` |
| **Interrupt stacking** | `R0–R3, R12, LR, PC, xPSR` (8 words) |
| **Endianness** | Little-endian (LSB at lowest address) |
| **SWD pins** | `SWDIO = PA13`, `SWCLK = PA14`, `SWO = PB3` |
| **Black Pill LED** | `PC13` (active low) |

---

## 2. Cortex-M Context Switching, NVIC & FreeRTOS

*Source: `Embedded_Systems_OS_FreeRTOS_ARM.pdf` — Appendix B*

| Item | Value |
|---|---|
| **Cortex-M auto-stacked regs** | `R0–R3, R12, LR, PC, xPSR` |
| **OS saves manually** | `R4–R11` |
| **`EXC_RETURN`** | `0xFFFFFFF1` / `0xFFFFFFF9` / `0xFFFFFFFD` |
| **Vector table** | `[0] MSP`, `[1] Reset`; handler address = `VTOR + 4n` |
| **Interrupts** | `240 IRQ + 16 system = 256` |
| **STM32 priority bits** | `4 bits` (`16 levels`), **lower number = higher priority** |
| **FreeRTOS priority** | **Higher number = higher priority** |

---

## 3. Serial Peripherals, Automotive Networks & TriCore

*Source: `Embedded_Systems_OS_FreeRTOS_ARM.pdf` — Appendix B*

| Item | Value |
|---|---|
| **LIN** | `≤ 20 kbit/s`, `≤ 8 B`, `IDs 0–63`, `0x3C / 0x3D` diagnostic, sync `0x55` |
| **CAN classic** | `1 Mbit/s`, `8 B`, `11 / 29-bit ID`, `CRC15` |
| **CAN FD** | `64 B`, `CRC 17 / 21`, `~5–8 Mbit/s` data phase |
| **CAN FD DLC mapping** | `9→12`, `10→16`, `11→20`, `12→24`, `13→32`, `14→48`, `15→64` |
| **ISO-TP** | `SF` type `0`, `FF` type `1` (max `4095`), `CF` type `2`, `FC` type `3` |
| **J1939 TP** | `0xEC00` CM (Connection Management), `0xEB00` DT (Data Transfer) |
| **FlexRay** | `10 Mbit/s` per channel, `64` static slots, payload `≤ 254 B`, header `5 B` + `CRC24` |
| **SPI modes** | `CPOL / CPHA`: `00`, `01`, `10`, `11` |
| **I2C** | `7-bit` address (`128`), `Start / Stop`, `ACK = 0`, `≈ 40 cm` typical bus length |
| **UART BRR** | `(mantissa << 4) \| fraction` (`OVER8 = 0`: `×16` oversampling) |
| **TriCore** | `16 A + 16 D` registers, `A10 = SP`, `A11 = RA`, `CSA = 64 B` |

---

[← Section 12: Reference Appendices](README.md) | [Next: Glossaries →](02-Glossaries.md)
