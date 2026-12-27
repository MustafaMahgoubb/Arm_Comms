---
tags: [embedded, embedded/rcc, stm32, clock, moc]
aliases: [Section 3, RCC and Clock System, STM32F401 Clock Tree]
course: "03 - RCC & Clock System"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 3 (Topics 22–26)"
---

# 03 · RCC & Clock System

How the **Reset and Clock Control (RCC)** peripheral powers, scales, and distributes clocks across the STM32F401: why clock gating saves power, how HSI, HSE, PLL, LSI, LSE, and CSS fit into the clock tree, how to calculate valid PLL multipliers/dividers without violating VCO or bus limits, how to switch system clocks safely without halting the CPU, and the exact STM32F401 RCC register map.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Clock Tree & Clock Sources](01-Clock-Tree-and-Clock-Sources.md) | Why RCC exists, clock gating, STM32F401 clock tree, HSI/HSE/PLL/LSI/LSE, bus limits, CSS |
| 02 | [PLL Calculation & Clock Switching](02-PLL-Calculation-and-Clock-Switching.md) | PLL formulas & VCO constraints, Flash wait states, APB1 prescaler, 4 safe switching sequences |
| 03 | [STM32F401 RCC Registers](03-STM32F401-RCC-Registers.md) | `RCC_CR`, `RCC_PLLCFGR`, `RCC_CFGR`, and `AHB1/2` + `APB1/2` peripheral enable registers |

**Suggested order:** 01 → 02 → 03. Each note builds directly on the previous one.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 3) | Note |
|---|---|
| 22. Why Do We Need RCC? (Clock Tree Concept) | [01 - Clock Tree & Clock Sources](01-Clock-Tree-and-Clock-Sources.md) |
| 23. Clock Sources & Complete Clock Tree | [01 - Clock Tree & Clock Sources](01-Clock-Tree-and-Clock-Sources.md) |
| 24. PLL Calculation | [02 - PLL Calculation & Clock Switching](02-PLL-Calculation-and-Clock-Switching.md) |
| 25. Clock Switching Sequences | [02 - PLL Calculation & Clock Switching](02-PLL-Calculation-and-Clock-Switching.md) |
| 26. STM32F401 RCC Registers in Detail | [03 - STM32F401 RCC Registers](03-STM32F401-RCC-Registers.md) |

</details>

## STM32F401 clock tree

```
  HSI (16 MHz internal RC) ───────────────────────────────┐
                                                          ├──► [ SW Mux ] ──► SYSCLK
  HSE (4–26 MHz crystal / bypass) ────────────────────────┤                   (max 84 MHz)
           │                                              │                        │
           ▼                                              │                        ▼
      [ PLLSRC ] ──► /M (1–2 MHz) ──► VCO ×N (192–432) ───┤               [ AHB Prescaler ]
                                           │              │               (/1, /2 ... /512)
                                           ├─► /P ────────┘                        │
                                           │  (2,4,6,8)                            ▼
                                           └─► /Q ──► USB OTG FS / SDIO          HCLK (max 84 MHz)
                                              (2..15)  (48 MHz exact)              │
                                                                 ┌─────────────────┼─────────────────┐
  Low-speed clocks (32 kHz):                                     ▼                 ▼                 ▼
  • LSI (~32 kHz RC, always on) ──► IWDG, RTC, Sleep        Core / Memory     APB1 Prescaler    APB2 Prescaler
  • LSE (32.768 kHz crystal)    ──► RTC (accurate)          DMA / AHB1,2     (/1,/2,/4,/8,/16) (/1,/2,/4,/8,/16)
                                                            SysTick (/8,/1)   max 42 MHz        max 84 MHz
  CSS: monitors HSE ──► on failure, auto-switches to HSI + NMI
  PLLI2S (2nd PLL)  ──► dedicated audio clock for I2S
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **RCC (Reset & Clock Control)** manages **4 jobs**: Reset (system or individual peripheral), **SYSCLK** source selection, **Bus clocks** (PLL + prescalers), and **Peripheral clock gating** (`peripheral_clock = bus_clock AND Enable_bit` to save power).
- **3 SYSCLK sources**: **HSI** (16 MHz internal RC, default after reset, ~1% temp drift), **HSE** (4–26 MHz external crystal, 25 MHz on Black Pill; supports `HSEBYP` for external clock input and `MCO` for clock output), and **PLL** (up to **84 MHz** on STM32F401).
- **Bus limits on STM32F401**: `AHB` (`HCLK`) ≤ **84 MHz**, `APB1` ≤ **42 MHz**, `APB2` ≤ **84 MHz**, `USB OTG FS / SDIO` = **48 MHz** exact.
- **PLL formulas & ranges**:
  - `f_ref = f_in / M` must be **1–2 MHz** (2 MHz preferred for lower jitter, `M = 2..63`).
  - `f_VCO = f_ref × N` must be **192–432 MHz**.
  - `SYSCLK = f_VCO / P` must be **≤ 84 MHz** (`P ∈ {2, 4, 6, 8}`, encoded as `P/2 - 1`).
  - `USB = f_VCO / Q` must be **48 MHz** (`Q = 2..15`).
- **Before raising SYSCLK to 84 MHz**: (1) set **Flash wait states** in `FLASH_ACR` (`0x40023C00`) to **2 WS** (at 3.3 V: ≤30 MHz → 0 WS, ≤64 MHz → 1 WS, ≤84 MHz → 2 WS) + enable prefetch/caches, and (2) set **APB1 prescaler = `/2`** (`PPRE1 = 0b100`).
- **Golden rule of clock switching**: never disable the clock currently driving the CPU. Always **Enable new → Wait `RDY` → Switch `SW` → Verify `SWS` → Disable old**. To reconfigure the PLL while it drives `SYSCLK`, hop to **HSI** first, disable PLL, reconfigure `PLLCFGR`, re-enable PLL, then switch back.
- **Key RCC registers** (base `0x4002_3800`): `CR` (`0x00`, `RDY_mask = ON_mask << 1`), `PLLCFGR` (`0x04`), `CFGR` (`0x08`), `AHB1ENR` (`0x30`), `AHB2ENR` (`0x34`), `APB1ENR` (`0x40`), `APB2ENR` (`0x44`).

</details>
