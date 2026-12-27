---
tags: [embedded, embedded/drivers, stm32, rcc, peripherals]
aliases: [Peripheral Clock Encoding, RCC_EnablePeripheralClk, RCC_Peripheral_t]
course: "04 - Driver Development & RCC Driver"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 4, Topic 35"
---

# Peripheral Clock Encoding

> [!TIP]
> **TL;DR**: To enable or disable any STM32F401 peripheral with **one single function** (`RCC_EnablePeripheralClk(per)`), encode both the **bus register index** (`0..3`) and **bit position** (`0..31`) into one compact enum value (`bus_index * 32 + bit_number`), then decode at runtime with **`bus = per / 32`** and **`bit = per % 32`** — cleaner and half the size of a 64-bit bitmask.

**Contents**
1. The Design Problem: One Function for Four Bus Registers
2. Method 1 — 64-Bit Bitmask Encoding
3. Method 2 — Single Enum with `/` and `%` Encoding (Cleaner)
4. Full STM32F401 `RCC_Peripheral_t` & Driver Implementation

---

## Part 1: The Design Problem — One Function for Four Bus Registers

We want a single, clean API: `RCC_EnablePeripheralClk(peripheral)` (and matching `Disable` / `Reset` functions). Internally, however, that function needs **two pieces of information**:

1. **Which bus** (which register): `AHB1ENR` (`0`), `AHB2ENR` (`1`), `APB1ENR` (`2`), or `APB2ENR` (`3`).
2. **Which bit** inside that 32-bit register (`0..31`).

There are two ways to pack both into a single parameter:

---

## Part 2: Method 1 — 64-Bit Bitmask Encoding

Store the **one-hot bit mask** in bits `31:0` and the **bus index** in bits `33:32`. Because 34 bits exceed a 32-bit integer, the parameter type must become **`uint64_t`**:

```c
/* bits 31:0  -> the bit position inside the ENR register (one-hot)
 * bits 33:32 -> which bus
 * -> does not fit in 32 bits, so the type becomes uint64_t (u64) */

#define RCC_GPIOA_CLK    ( ((uint64_t)0u << 32) | (1u << 0)  )   /* AHB1, bit 0  */
#define RCC_USART2_CLK   ( ((uint64_t)2u << 32) | (1u << 17) )   /* APB1, bit 17 */
```

- **Pros**: Directly gives the bitmask (`(uint32_t)clk`) and bus (`clk >> 32`).
- **Cons**: Requires 64-bit arguments (`uint64_t`) on a 32-bit Cortex-M4 (uses two registers per call) and relies on macros rather than a strongly typed `enum`.

---

## Part 3: Method 2 — Single Enum with `/` and `%` Encoding (Cleaner)

Number every peripheral sequentially across 32-slot buckets so that:

$$\text{value} = \text{bus\_index} \times 32 + \text{bit\_number}$$

Then decode both components in two fast power-of-2 operations (the compiler turns `/ 32` into `>> 5` and `% 32` into `& 31`):

```
  bus_index  = value / 32     (0 = AHB1, 1 = AHB2, 2 = APB1, 3 = APB2)
  bit_number = value % 32     (0..31 inside the selected ENR register)
```

For example: `USB_OTG = 33` → `33 / 32 = 1` (bus index 1 = `AHB2`) and `33 % 32 = 1` (bit 1 in that register).

> [!IMPORTANT]
> **Correction to original lecture notes**:
> In the original notes' illustrative example, `SPI = 63` was labeled with `index 2`. Dividing by 32 gives **`63 / 32 = 1`**, not `2` — **`index 2` starts at `64`** (`2 * 32 = 64`). Also note that the example numbers (`USB_OTG = 33`, `SPI = 63`) were illustrative; the real STM32F401 bit positions are shown in the `enum` below.

---

## Part 4: Full STM32F401 `RCC_Peripheral_t` & Driver Implementation

```c
typedef enum {
    /* AHB1ENR (index 0 -> 0..31) */
    RCC_GPIOA = 0,  RCC_GPIOB = 1,  RCC_GPIOC = 2,  RCC_GPIOD = 3,
    RCC_GPIOE = 4,  RCC_GPIOH = 7,  RCC_CRC   = 12, RCC_DMA1  = 21,
    RCC_DMA2  = 22,

    /* AHB2ENR (index 1 -> 32..63) */
    RCC_OTGFS = 32 + 7,

    /* APB1ENR (index 2 -> 64..95) */
    RCC_TIM2   = 64 + 0,  RCC_TIM3   = 64 + 1,  RCC_TIM4   = 64 + 2,
    RCC_TIM5   = 64 + 3,  RCC_WWDG   = 64 + 11, RCC_SPI2   = 64 + 14,
    RCC_SPI3   = 64 + 15, RCC_USART2 = 64 + 17, RCC_I2C1   = 64 + 21,
    RCC_I2C2   = 64 + 22, RCC_I2C3   = 64 + 23, RCC_PWR    = 64 + 28,

    /* APB2ENR (index 3 -> 96..127) */
    RCC_TIM1   = 96 + 0,  RCC_USART1 = 96 + 4,  RCC_USART6 = 96 + 5,
    RCC_ADC1   = 96 + 8,  RCC_SDIO   = 96 + 11, RCC_SPI1   = 96 + 12,
    RCC_SPI4   = 96 + 13, RCC_SYSCFG = 96 + 14, RCC_TIM9   = 96 + 16,
    RCC_TIM10  = 96 + 17, RCC_TIM11  = 96 + 18
} RCC_Peripheral_t;

RCC_enuErrorStatus_t RCC_EnablePeripheralClk(RCC_Peripheral_t per)
{
    uint32_t bus = (uint32_t)per / 32u;   /* which ENR register */
    uint32_t bit = (uint32_t)per % 32u;   /* which bit inside it */

    volatile uint32_t *enr[4] = {
        &RCC->AHB1ENR,
        &RCC->AHB2ENR,
        &RCC->APB1ENR,
        &RCC->APB2ENR
    };

    if (bus > 3u) return RCC_enuNotOk;
    *enr[bus] |= (1u << bit);
    return RCC_enuOk;
}

/* Disable is identical except: *enr[bus] &= ~(1u << bit); */
```

> [!TIP]
> **Milestone Complete**:
> You now have a complete **RCC driver** capable of selecting any clock source, configuring the PLL to **84 MHz**, and enabling/disabling any peripheral clock. The natural next step is writing the **GPIO driver** (`Enable GPIO clock → MODER → ODR / BSRR`) to blink the onboard LED on **`PC13`** of the Black Pill!

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Off-by-one bus boundary (putting `63` in bus index `2`) | Bus buckets are `[0..31]`, `[32..63]`, `[64..95]`, `[96..127]`. Write `64 + bit` explicitly instead of hardcoding magic sums. |
| Making `enr[]` a `uint32_t *` instead of `volatile uint32_t *` | Dropping `volatile` discards the qualifier on `RCC->AHB1ENR` (compiler warning + potential optimization bug). Always keep `volatile uint32_t *enr[4]`. |
| Forgetting to bounds-check `bus > 3u` | An out-of-range enum value would index past `enr[3]` and dereference garbage on the stack. Always validate `bus <= 3u`. |
| Forgetting that `RCC_ResetPeripheral` requires setting AND clearing the `RSTR` bit | In `AHB1RSTR`/`APB1RSTR`, setting a bit holds the peripheral in reset; you must set it (`|=`) and then clear it (`&= ~`) to release reset. |

---

## Summary

- **Goal**: Drive all 4 enable registers (`AHB1ENR`, `AHB2ENR`, `APB1ENR`, `APB2ENR`) through one clean API `RCC_EnablePeripheralClk(per)`.
- **Method 1 (64-bit mask)**: `((uint64_t)bus << 32) | (1u << bit)` — works, but costs 64-bit parameters on a 32-bit MCU.
- **Method 2 (`enum` + `/` & `%`)**: Encode as `bus * 32 + bit`; decode as `bus = per / 32`, `bit = per % 32` into a 4-element `volatile uint32_t *enr[4]` lookup table.

---

## Check yourself

<details>
<summary>1. Using Method 2 (`bus * 32 + bit`), what are `bus` and `bit` for `RCC_USART2` (`64 + 17 = 81`)?</summary>

- `bus = 81 / 32 = 2` → **`RCC->APB1ENR`**
- `bit = 81 % 32 = 17` → **`USART2EN`** (bit 17)

</details>

<details>
<summary>2. Why does dividing and taking modulo by `32` (`per / 32u`, `per % 32u`) have zero division-instruction overhead on Cortex-M4?</summary>

Because `32` is a power of 2 ($2^5$) and `per` is cast to an **unsigned** `uint32_t`, the compiler automatically compiles `/ 32u` into a single-cycle right shift (`LSR #5`) and `% 32u` into a single-cycle bitwise AND (`AND #31`).

</details>

<details>
<summary>3. Why did Method 1 require `uint64_t` instead of `uint32_t`?</summary>

Because the one-hot bit mask already occupies all 32 bits (`31:0`), leaving no room inside a `uint32_t` to store the 2-bit bus index (`33:32`).

</details>

---

## Interview questions

<details>
<summary>1. Compare the 64-bit bitmask encoding vs. the `bus * 32 + bit` enum encoding for peripheral clock control.</summary>

- **64-bit bitmask**: Uses `uint64_t` (two 32-bit registers per call on Cortex-M4) and `#define` macros; allows enabling multiple peripherals on the *same* bus in one call if bitmasks are ORed, but cannot cleanly combine peripherals across different buses.
- **`bus * 32 + bit` enum**: Fits in a single byte (`uint8_t` / `enum`), gives strong type safety, compiles `/ 32` and `% 32` to single-cycle shift/mask instructions, and scales identically to `RCC_DisablePeripheralClk` and `RCC_ResetPeripheral` using the same enum.

</details>

<details>
<summary>2. How would you implement `RCC_ResetPeripheral(RCC_Peripheral_t per)` reusing the exact same `RCC_Peripheral_t` enum?</summary>

Use the exact same `bus = (uint32_t)per / 32u` and `bit = (uint32_t)per % 32u` decoding against a 4-element table of reset registers `{ &RCC->AHB1RSTR, &RCC->AHB2RSTR, &RCC->APB1RSTR, &RCC->APB2RSTR }`, then pulse the bit:
```c
*rstr[bus] |=  (1u << bit);   /* assert reset */
*rstr[bus] &= ~(1u << bit);   /* release reset */
```

</details>

<details>
<summary>3. Can you also declare `enr` as `static volatile uint32_t * const enr[4]`? What is the benefit?</summary>

Yes! Marking the pointer table `static volatile uint32_t * const enr[4]` places the 16-byte lookup table in **Flash (`.rodata`)** instead of reconstructing 4 pointers on the stack every time `RCC_EnablePeripheralClk` is called.

</details>

<details>
<summary>4. What is the difference between `RCC_DisablePeripheralClk` and `RCC_ResetPeripheral`?</summary>

**Disabling the clock (`ENR = 0`)** freezes the peripheral's clock gate to save power while keeping its register state intact (in most cases). **Resetting the peripheral (`RSTR = 1` then `0`)** forces all of the peripheral's internal registers and hardware state machines back to their power-on reset defaults.

</details>

---

## Related

- [Section 04 Index](README.md)
- [03 - RCC API & Clock Algorithms](03-RCC-API-and-Clock-Algorithms.md)
- [03 - STM32F401 RCC Registers](../03-RCC-and-Clock-System/03-STM32F401-RCC-Registers.md)
- [01 - Clock Tree & Clock Sources](../03-RCC-and-Clock-System/01-Clock-Tree-and-Clock-Sources.md)
