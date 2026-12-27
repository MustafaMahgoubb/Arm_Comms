---
tags: [embedded, embedded/rcc, stm32, clock, clock-tree]
aliases: [Clock Tree, Clock Sources, HSI, HSE, PLL, LSI, LSE, CSS, RCC]
course: "03 - RCC & Clock System"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 3, Topics 22–23"
---

# Clock Tree & Clock Sources

> [!TIP]
> **TL;DR**: **RCC (Reset & Clock Control)** distributes a single clock source across the MCU through a **clock tree** of PLLs, prescalers, and **AND-gate clock enables** so unused peripherals consume zero dynamic power. On STM32F401, `SYSCLK` can come from **HSI (16 MHz)**, **HSE (4–26 MHz)**, or **PLL (up to 84 MHz)**, while `AHB` and `APB2` max out at **84 MHz** and `APB1` maxes out at **42 MHz**.

**Contents**
1. Why Do We Need RCC? (Clock Tree Concept)
2. The Complete STM32F401 Clock Tree
3. System Clock Sources (HSI, HSE, PLL)
4. STM32F401 Buses and Frequency Limits
5. Inside the Main PLL & PLLI2S
6. Low-Speed Clocks (LSI, LSE) & Clock Security System (CSS)

---

## Part 1: Why Do We Need RCC? (Clock Tree Concept)

**RCC** stands for **Reset and Clock Control**. It solves a fundamental hardware and power-management problem:

- Every peripheral requires a **clock signal** to drive its internal hardware logic (otherwise its flip-flops and state machines never advance).
- If an MCU had 1,000 active peripherals all receiving 1,000 running clock signals simultaneously, power consumption would be huge — **every clock toggle consumes dynamic power** even when a peripheral is completely idle.

**The solution is a Clock Tree:** one oscillator source feeds a **PLL** and **prescalers** (frequency dividers), which feed the **buses** (`AHB`, `APB`), and every peripheral sits behind an **AND gate** controlled by an enable bit:

```
  bus_clock  ───┐
                ├──[ AND ]───► peripheral_clock
  Enable_bit ───┘

  peripheral_clock = bus_clock AND Enable_bit
```

When `Enable_bit = 0`, the clock never reaches the peripheral → **zero switching power**. By contrast, simpler architectures like **AVR** route the clock to all peripherals continuously by default.

### What RCC Is Responsible For

| Responsibility | What It Does |
|---|---|
| **Reset** | Resets the entire system or an individual peripheral |
| **System clock (`SYSCLK`)** | Selects the primary clock source driving the Cortex-M4 core |
| **Bus clocks** | Controls the **PLL (Phase Locked Loop)** and the **prescaler** for every bus |
| **Peripheral clocks** | Enables or disables the clock gate for each individual peripheral |

---

## Part 2: The Complete STM32F401 Clock Tree

```
  ┌─────────────────────────┐
  │  HSI  16 MHz            │──────────────────────────────────────────┐
  │  internal RC            │                                          │
  └─────────────────────────┘                                          ▼
                                                                   ┌───────┐
  ┌─────────────────────────┐                                      │       │
  │  HSE  4–26 MHz          │─────────────────────────────────────►│  SW   │──► SYSCLK
  │  external crystal       │                                      │  Mux  │       │
  └─────────────────────────┘                                      │       │       ▼
               │                                                   └───▲───┘  ┌─────────────┐
               ▼                                                       │      │ AHB         │
          ┌─────────┐    ┌────┐    ┌─────────┐    ┌────┐               │      │ prescaler   │
  HSI ───►│   src   │───►│ /M │───►│ VCO × N │───►│ /P │─── PLLCLK ────┘      │ /1,/2../512 │
  HSE ───►│  (mux)  │    └────┘    └────┬────┘    └────┘                      └──────┬──────┘
          └─────────┘    main PLL       │                                            │
                                        │   ┌────┐                                   ▼
                                        └──►│ /Q │──► USB OTG FS / SDIO = 48 MHz   HCLK (max 84 MHz)
                                            └────┘                                   │
                                                                 ┌───────────────────┼────────────────────┐
                                                                 │                   │                    │
                                                                 ▼                   ▼                    ▼
                                                       ┌──────────────────┐  ┌───────────────┐   ┌───────────────┐
                                                       │ Cortex-M4 core,  │  │ APB1          │   │ APB2          │
                                                       │ memory, DMA      │  │ /1,2,4,8,16   │   │ /1,2,4,8,16   │
                                                       │ (max 84 MHz)     │  │ max 42 MHz    │   │ max 84 MHz    │
                                                       │                  │  │ TIM2-5,       │   │ TIM1,         │
                                                       │ /8 → SysTick     │  │ USART2,       │   │ USART1/6,     │
                                                       │ AHB1/AHB2 periph │  │ I2C, SPI2/3   │   │ SPI1, ADC     │
                                                       │ (GPIO, USB...)   │  └───────────────┘   └───────────────┘
                                                       └──────────────────┘

  Low-speed clocks (32 kHz):
    • LSI ≈ 32 kHz internal     → IWDG, RTC (always on)
    • LSE   32.768 kHz crystal  → RTC (optional)
  PLLI2S (2nd PLL)              → I2S audio clock
  CSS (Clock Security System)   → if HSE fails → switch automatically to HSI
```

---

## Part 3: System Clock Sources (HSI, HSE, PLL)

| Source | Type | Frequency | Notes |
|---|---|---|---|
| **HSI** (High Speed Internal) | Internal RC oscillator inside the MCU | **16 MHz** | Default after reset; requires no external components, but lower accuracy (~1% drift with temperature) |
| **HSE** (High Speed External) | External crystal (or external clock signal) | **4–26 MHz** (Black Pill: **25 MHz**) | Much higher accuracy (essential for **USB** and high-speed **UART**); also used for clock sharing / synchronization with other MCUs |
| **PLL** (Phase Locked Loop) | Multiplies `HSI` or `HSE` | Up to **84 MHz** | Used to reach the MCU's maximum operating frequency |

### Clock Sharing: `HSEBYP` and `MCO`

- **HSE Bypass (`HSEBYP`)**: If you already have a ready-made clock signal from an external source (not a bare crystal), enable `HSEBYP` and feed the clock directly into the **`OSC_IN`** pin — allowing one MCU to receive its clock directly from another MCU.
- **Microcontroller Clock Output (`MCO`)**: Conversely, the MCU can output its internal clock onto a dedicated **`MCO`** pin to feed a second MCU so both stay **synchronized**.

---

## Part 4: STM32F401 Buses and Frequency Limits

| Bus | Prescaler | Max Frequency | Connected Peripherals / Blocks |
|---|---|---|---|
| **AHB (`HCLK`)** | `/1, /2, /4, ... /512` | **84 MHz** | Cortex-M4 core, Flash/SRAM memory, DMA, GPIO (`AHB1`), USB (`AHB2`) |
| **SysTick** | `HCLK / 8` or `/1` | — | Core `SysTick` timer |
| **APB1** | `/1, /2, /4, /8, /16` | **42 MHz** | Slower peripherals: `TIM2–5`, `USART2`, `I2C1–3`, `SPI2/3` |
| **APB2** | `/1, /2, /4, /8, /16` | **84 MHz** | Faster peripherals: `TIM1`, `USART1/6`, `SPI1/4`, `ADC1` |

- The **ARM Cortex-M4** core itself can run at **200+ MHz**, but **ST** caps the **STM32F401** at **84 MHz** due to Flash access speed, power consumption, and peripheral timing design.
- These maximum frequencies are **fixed constants for each specific MCU** — always consult the datasheet when moving to another chip.

---

## Part 5: Inside the Main PLL & PLLI2S

| Stage | Function | Limits (STM32F401) |
|---|---|---|
| **PLL source (`mux`)** | Selects `HSI` or `HSE` as the PLL input | — |
| **`/M`** | Divides the input so it enters the VCO in the valid range | Output must be **1–2 MHz** (**2 MHz** preferred to minimize jitter); `M = 2 ... 63` |
| **`VCO × N`** | **Voltage Controlled Oscillator** — multiplies by `N` | VCO output must be **192–432 MHz** |
| **`/P`** | Feeds the processor (**`SYSCLK`**) | `P = 2, 4, 6, 8`; output **≤ 84 MHz** |
| **`/Q`** | Feeds **`USB OTG FS`** and **`SDIO`** | Must equal **48 MHz** exact for USB; `Q = 2 ... 15` |
| **`/R`** | Additional output divider | Present on other chips (e.g., STM32F446); **not present on STM32F401** |

- The STM32F401 also includes a second PLL (**`PLLI2S`**) built on the same principle, dedicated to **audio peripherals (`I2S`)** which require a different precise sampling frequency.

---

## Part 6: Low-Speed Clocks (LSI, LSE) & Clock Security System (CSS)

### Low-Speed Clocks (~32 kHz)

| Source | Type | Used For |
|---|---|---|
| **LSI** (Low Speed Internal) | Internal RC oscillator (~**32 kHz**), always running | **IWDG / WDT** (Independent Watchdog), **RTC**, sleep / low-power modes |
| **LSE** (Low Speed External) | External **32.768 kHz** crystal — optional | **RTC only** — high accuracy for real-time timekeeping |

### Clock Security System (CSS)

- **CSS** continuously monitors the **HSE** clock.
- If the external crystal fails or stops oscillating, the hardware **automatically switches `SYSCLK` to `HSI`** and fires a **Non-Maskable Interrupt (NMI)** so firmware can handle the fault safely.

> [!IMPORTANT]
> **Correction to original lecture notes**:
> The original lecture notes wrote `HSE = 24 MHz` and `HSI = 1 MHz` in the mux diagram. On the STM32F401, **`HSI` is always `16 MHz`** (which the notes themselves used in the PLL calculation). On the **Black Pill** board, the **`HSE` crystal is typically `25 MHz`** — always check the markings on your physical board. Additionally, **`CSS` monitors `HSE`**, not `LSI`.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Trying to configure a peripheral register before enabling its RCC clock | Always enable the peripheral's bit in `AHB1ENR`/`AHB2ENR`/`APB1ENR`/`APB2ENR` first; writes to a clock-gated peripheral are ignored. |
| Assuming `HSE = 24 MHz` or `8 MHz` on a Black Pill board | Most STM32F401 Black Pill boards carry a **25 MHz** crystal — read the crystal label before calculating `M` and `N`. |
| Leaving `APB1` prescaler at `/1` when running `HCLK` at 84 MHz | `APB1` is capped at **42 MHz**; set `PPRE1 = /2` before switching `SYSCLK` above 42 MHz. |
| Relying on `HSI` for USB OTG FS | `HSI` (~1% RC drift) is not accurate enough for USB timing; use an external `HSE` crystal. |

---

## Summary

- **RCC** handles resets, `SYSCLK` selection, PLL/bus prescalers, and per-peripheral AND-gate clock enabling.
- **High-speed sources**: `HSI` (16 MHz internal RC, default), `HSE` (4–26 MHz external crystal / bypass), `PLL` (up to 84 MHz).
- **Bus limits (F401)**: `AHB` ≤ 84 MHz, `APB1` ≤ 42 MHz, `APB2` ≤ 84 MHz, `USB` = 48 MHz.
- **PLL stages**: `PLLSRC` → `/M` (1–2 MHz) → `VCO × N` (192–432 MHz) → `/P` (`SYSCLK` ≤ 84 MHz) & `/Q` (`USB` = 48 MHz).
- **Low-speed & safety**: `LSI` (~32 kHz for IWDG/RTC), `LSE` (32.768 kHz accurate RTC), `CSS` (monitors HSE → auto-fallback to HSI + NMI).

---

## Check yourself

<details>
<summary>1. Why does STM32 disable all peripheral clocks by default after reset, unlike AVR?</summary>

Every clock toggle consumes dynamic power even when a peripheral is idle. By placing an AND gate (`peripheral_clock = bus_clock AND Enable_bit`) on each peripheral and defaulting `Enable_bit = 0`, STM32 eliminates wasted switching power for unused peripherals.

</details>

<details>
<summary>2. What are the maximum allowed frequencies for AHB, APB1, and APB2 on the STM32F401?</summary>

- **AHB (`HCLK`)**: 84 MHz
- **APB1**: 42 MHz
- **APB2**: 84 MHz

</details>

<details>
<summary>3. What does the Clock Security System (CSS) monitor, and what happens when it triggers?</summary>

**CSS** monitors the **HSE** external oscillator. If HSE fails, the hardware automatically switches `SYSCLK` over to **HSI** and raises an **NMI** (Non-Maskable Interrupt) so software can react to the clock failure.

</details>

---

## Interview questions

<details>
<summary>1. Why would you choose HSE over HSI in a real product?</summary>

**HSI** is an internal RC oscillator (~1% accuracy) that drifts with temperature and voltage. **HSE** uses an external quartz crystal (ppm-level accuracy), which is required for timing-sensitive protocols like **USB**, high-baud-rate **UART**, and **CAN**, as well as synchronizing multiple MCUs.

</details>

<details>
<summary>2. What is the difference between HSE crystal mode and HSE bypass mode (`HSEBYP`), and how does `MCO` relate to them?</summary>

In normal HSE mode, the MCU's internal oscillator circuit drives an external crystal connected across `OSC_IN` and `OSC_OUT`. In **bypass mode (`HSEBYP = 1`)**, the internal oscillator is bypassed and an already-generated external square-wave clock is fed directly into `OSC_IN`. Combined with **`MCO` (Microcontroller Clock Output)** on a master MCU, one MCU can export its clock to drive another MCU's `OSC_IN` so both run in lockstep.

</details>

<details>
<summary>3. Why is the STM32F401 limited to 84 MHz even though the ARM Cortex-M4 core can exceed 200 MHz?</summary>

The maximum frequency is set by the MCU vendor (ST) based on the silicon process, embedded Flash access speed, power/thermal budget, and peripheral timing margins. Each STM32 family member has its own datasheet-defined maximums (e.g., 84 MHz on F401, 168 MHz on F407, 180 MHz on F446).

</details>

<details>
<summary>4. What is the purpose of LSI vs. LSE, and why is LSE specifically 32.768 kHz?</summary>

**LSI** (~32 kHz internal RC) is always available without external parts and clocks the **IWDG** watchdog and low-power/RTC fallback. **LSE** (32.768 kHz external crystal) is optional and provides accurate timekeeping for the **RTC**. The frequency $32{,}768 = 2^{15}$ Hz divides cleanly by a 15-bit binary counter to produce an exact 1 Hz (1-second) tick.

</details>

---

## Related

- [Section 03 Index](README.md)
- [02 - PLL Calculation & Clock Switching](02-PLL-Calculation-and-Clock-Switching.md)
- [03 - STM32F401 RCC Registers](03-STM32F401-RCC-Registers.md)
- [04 - Memory, Peripherals & Memory vs Port Map](../01-Embedded-Systems-Fundamentals/04-Memory-Peripherals-and-Memory-vs-Port-Map.md)
