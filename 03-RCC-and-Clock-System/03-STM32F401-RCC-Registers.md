---
tags: [embedded, embedded/rcc, stm32, registers, rm0368]
aliases: [RCC Registers, RCC_CR, RCC_PLLCFGR, RCC_CFGR, AHB1ENR, APB1ENR, APB2ENR]
course: "03 - RCC & Clock System"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 3, Topic 26"
---

# STM32F401 RCC Registers

> [!TIP]
> **TL;DR**: The STM32F401 RCC peripheral lives at base address **`0x4002_3800`** (RM0368). Three control registers — **`RCC_CR`** (`0x00`), **`RCC_PLLCFGR`** (`0x04`), and **`RCC_CFGR`** (`0x08`) — govern oscillator enable/ready status, PLL multipliers/dividers, and bus prescalers, while **`AHB1ENR`** (`0x30`), **`AHB2ENR`** (`0x34`), **`APB1ENR`** (`0x40`), and **`APB2ENR`** (`0x44`) gate individual peripheral clocks.

**Contents**
1. `RCC_CR` — Clock Control Register (`0x00`)
2. `RCC_PLLCFGR` — PLL Configuration Register (`0x04`)
3. `RCC_CFGR` — Clock Configuration Register (`0x08`)
4. Peripheral Clock Enable Registers (`AHB1ENR`, `AHB2ENR`, `APB1ENR`, `APB2ENR`)

---

## Part 1: `RCC_CR` — Clock Control Register (offset `0x00`)

**RCC Base Address**: `0x4002_3800` (from **RM0368** — STM32F401 Reference Manual).

| Bit | Name | Meaning |
|---|---|---|
| `0` | **`HSION`** | `1` = enable HSI |
| `1` | **`HSIRDY`** | `1` = HSI ready *(read-only)* |
| `16` | **`HSEON`** | `1` = enable HSE |
| `17` | **`HSERDY`** | `1` = HSE ready *(read-only)* |
| `18` | **`HSEBYP`** | `1` = external clock bypass instead of crystal |
| `19` | **`CSSON`** | `1` = enable Clock Security System |
| `24` | **`PLLON`** | `1` = enable main PLL |
| `25` | **`PLLRDY`** | `1` = main PLL locked and ready *(read-only)* |
| `26` / `27` | **`PLLI2SON` / `PLLI2SRDY`** | Same ON / RDY pair for `PLLI2S` |

> [!NOTE]
> **Handy Trick**: Every `RDY` bit sits **immediately above** its corresponding `ON` bit:
> - `HSION = 0` / `HSIRDY = 1`
> - `HSEON = 16` / `HSERDY = 17`
> - `PLLON = 24` / `PLLRDY = 25`
> - `PLLI2SON = 26` / `PLLI2SRDY = 27`
>
> That means **`RDY_mask = ON_mask << 1`**, which makes generic clock-enable driver code much cleaner.

---

## Part 2: `RCC_PLLCFGR` — PLL Configuration Register (offset `0x04`)

```
  31   28 27    24 23  22  21   18 17  16  15  14         6  5       0
 ┌───────┬────────┬───┬───┬───────┬───────┬───┬─────────────┬─────────┐
 │  res  │  PLLQ  │res│SRC│  res  │ PLLP  │res│    PLLN     │  PLLM   │
 └───────┴────────┴───┴───┴───────┴───────┴───┴─────────────┴─────────┘
```

| Bits | Name | Meaning |
|---|---|---|
| `5:0` | **`PLLM`** | Division factor `2 ... 63` |
| `14:6` | **`PLLN`** | VCO multiplier (VCO output must be **192–432 MHz**) |
| `17:16` | **`PLLP`** | `00` = `/2`, `01` = `/4`, `10` = `/6`, `11` = `/8` → **register value = `P / 2 - 1`** |
| `22` | **`PLLSRC`** | `0` = `HSI`, `1` = `HSE` |
| `27:24` | **`PLLQ`** | Division factor `2 ... 15` (for 48 MHz USB OTG FS / SDIO) |

---

## Part 3: `RCC_CFGR` — Clock Configuration Register (offset `0x08`)

| Bits | Name | Meaning |
|---|---|---|
| `1:0` | **`SW`** | System clock switch *(write)*: `00` = HSI, `01` = HSE, `10` = PLL |
| `3:2` | **`SWS`** | System clock status *(read)*: reports which clock is actually active right now |
| `7:4` | **`HPRE`** | AHB prescaler (`0xxx` = `/1`, `1000` = `/2` ... `1111` = `/512`) |
| `12:10` | **`PPRE1`** | APB1 prescaler (`0xx` = `/1`, `100` = `/2`, `101` = `/4`, `110` = `/8`, `111` = `/16`) |
| `15:13` | **`PPRE2`** | APB2 prescaler (`0xx` = `/1`, `100` = `/2`, `101` = `/4`, `110` = `/8`, `111` = `/16`) |
| `22:21` / `31:30` | **`MCO1` / `MCO2`** | Selects which clock signal is routed to the `MCO1` / `MCO2` output pins |

---

## Part 4: Peripheral Clock Enable Registers

| Register | Offset | Example Bits (STM32F401) |
|---|---|---|
| **`AHB1ENR`** | `0x30` | `GPIOAEN = 0` ... `GPIOEEN = 4`, `GPIOHEN = 7`, `CRCEN = 12`, `DMA1EN = 21`, `DMA2EN = 22` |
| **`AHB2ENR`** | `0x34` | `OTGFSEN = 7` |
| **`APB1ENR`** | `0x40` | `TIM2EN = 0` ... `TIM5EN = 3`, `WWDGEN = 11`, `SPI2EN = 14`, `SPI3EN = 15`, `USART2EN = 17`, `I2C1EN = 21`, `I2C2EN = 22`, `I2C3EN = 23`, `PWREN = 28` |
| **`APB2ENR`** | `0x44` | `TIM1EN = 0`, `USART1EN = 4`, `USART6EN = 5`, `ADC1EN = 8`, `SDIOEN = 11`, `SPI1EN = 12`, `SPI4EN = 13`, `SYSCFGEN = 14`, `TIM9EN = 16`, `TIM10EN = 17`, `TIM11EN = 18` |

> [!WARNING]
> **Always verify against the Reference Manual**:
> Never rely on memory alone for bit positions in production code — double-check every register offset and bit field in **RM0368** before writing your driver. This is the single most important engineering habit: **Read the Reference Manual first**.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `4` directly into `PLLP` (bits `17:16`) to get `/4` | `PLLP` is a 2-bit encoded field (`P / 2 - 1`): `/2` → `0`, `/4` → `1`, `/6` → `2`, `/8` → `3`. Writing `4` overflows the 2-bit field! |
| Overwriting reserved bits in `RCC_PLLCFGR` with `0` | Read-modify-write only the defined fields (`PLLM`, `PLLN`, `PLLP`, `PLLSRC`, `PLLQ`) so reserved bits retain their reset values (RM0368 requires reserved bits to be kept at reset value). |
| Reading `SW` instead of `SWS` to check the active clock | `SW` only holds what software *requested*; `SWS` (bits `3:2`) reflects what the hardware actually switched to. |
| Enabling a peripheral on the wrong bus (e.g., looking for `USART1` in `APB1ENR`) | `USART1` and `USART6` are on **`APB2ENR`**, while `USART2` is on **`APB1ENR`**. Check the bus map in RM0368. |

---

## Summary

- **RCC base address**: `0x4002_3800` (RM0368).
- **`RCC_CR` (`0x00`)**: oscillator `ON`/`RDY` pairs (`RDY = ON << 1`), `HSEBYP` (bit 18), `CSSON` (bit 19).
- **`RCC_PLLCFGR` (`0x04`)**: `PLLM` (`5:0`), `PLLN` (`14:6`), `PLLP` (`17:16`, value = `P/2 - 1`), `PLLSRC` (`22`), `PLLQ` (`27:24`).
- **`RCC_CFGR` (`0x08`)**: `SW` (`1:0`), `SWS` (`3:2`), `HPRE` (`7:4`), `PPRE1` (`12:10`), `PPRE2` (`15:13`), `MCO1`/`MCO2`.
- **Peripheral enable registers**: `AHB1ENR` (`0x30`), `AHB2ENR` (`0x34`), `APB1ENR` (`0x40`), `APB2ENR` (`0x44`).

---

## Check yourself

<details>
<summary>1. What 2-bit value must you write to RCC_PLLCFGR[17:16] (PLLP) to select a divider of /6?</summary>

Using `value = P / 2 - 1`: `6 / 2 - 1 = 2` (`0b10`).

</details>

<details>
<summary>2. How can you derive the RDY bit mask from any clock source's ON bit mask in RCC_CR?</summary>

Every `RDY` bit in `RCC_CR` sits at `ON_bit + 1` (`HSION=0/HSIRDY=1`, `HSEON=16/HSERDY=17`, `PLLON=24/PLLRDY=25`, `PLLI2SON=26/PLLI2SRDY=27`), so **`RDY_mask = ON_mask << 1`**.

</details>

<details>
<summary>3. Which RCC register and bit enable the clock for GPIOA? What about USART2?</summary>

- **GPIOA**: `RCC_AHB1ENR` (offset `0x30`), bit **0** (`GPIOAEN`).
- **USART2**: `RCC_APB1ENR` (offset `0x40`), bit **17** (`USART2EN`).

</details>

---

## Interview questions

<details>
<summary>1. Why does RCC_CFGR have separate SW (write) and SWS (read) bit fields?</summary>

`SW` is the software request register, while `SWS` is the hardware status feedback register. Because switching between asynchronous clocks must happen cleanly on clock edges (glitch-free), the transition takes a few clock cycles; polling `SWS` lets software confirm the switch completed before touching the old clock source.

</details>

<details>
<summary>2. Why are there gaps between register offsets in the RCC register map (e.g., 0x18–0x1C, 0x28–0x2C, 0x38–0x3C)?</summary>

Those addresses are reserved by ST for compatibility across the STM32F4 family (higher-end F4 chips have `AHB3RSTR`/`AHB3ENR` for FSMC/FMC at `0x18`/`0x38`, which the F401 lacks). When mapping RCC to a C `struct`, you must insert `RESERVED` dummy words for every gap so subsequent members land at the exact hardware offsets.

</details>

<details>
<summary>3. Why should you keep reserved bits at their reset value when writing RCC_PLLCFGR?</summary>

RM0368 explicitly defines non-zero reset values for certain reserved bits in `RCC_PLLCFGR` (e.g., reset value `0x2400_3010`). Performing a read-modify-write that only clears and sets the documented fields avoids corrupting undocumented internal hardware bits.

</details>

<details>
<summary>4. What happens if you enable a peripheral clock in AHB1ENR and immediately write to the peripheral's register on the very next CPU instruction?</summary>

On Cortex-M4 with pipelining and bus bridges, there can be a 1–2 cycle delay before the peripheral clock gate opens. Reading back the `ENR` register (a dummy read) or inserting a `__DSB()` barrier guarantees the peripheral clock is active before the first peripheral register access.

</details>

---

## Related

- [Section 03 Index](README.md)
- [01 - Clock Tree & Clock Sources](01-Clock-Tree-and-Clock-Sources.md)
- [02 - PLL Calculation & Clock Switching](02-PLL-Calculation-and-Clock-Switching.md)
- [02 - Base Addressing & Bit Masking](../04-Driver-Development-and-RCC-Driver/02-Base-Addressing-and-Bit-Masking.md)
- [04 - Peripheral Clock Encoding](../04-Driver-Development-and-RCC-Driver/04-Peripheral-Clock-Encoding.md)
