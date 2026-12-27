---
tags: [embedded, embedded/rcc, stm32, pll, clock-switching]
aliases: [PLL Calculation, Clock Switching, Flash Latency, Wait States, Switching Sequences]
course: "03 - RCC & Clock System"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 3, Topics 24–25"
---

# PLL Calculation & Clock Switching

> [!TIP]
> **TL;DR**: Configuring the STM32F401 PLL requires satisfying three strict hardware ranges (`f_in / M ∈ [1, 2] MHz`, `VCO ∈ [192, 432] MHz`, `SYSCLK ≤ 84 MHz`), plus **setting Flash wait states (`FLASH_ACR`) and the APB1 prescaler (`/2`) before switching**. When changing clock sources, follow the golden rule: **enable new → wait `RDY` → switch `SW` → verify `SWS` → disable old**.

**Contents**
1. PLL Formulas, Worked Examples & Range Constraints
2. Two Mandatory Steps Before Raising SYSCLK
3. Clock Switching: The Golden Rule
4. The Four Clock Switching Sequences
5. RCC Registers Involved in Switching

---

## Part 1: PLL Formulas, Worked Examples & Range Constraints

```
                                                                 ┌───────────────────┐
  ┌───────────┐    ┌────────┐    ┌─────────┐    ┌────────┐      │  SYSCLK = 84 MHz  │
  │ HSI       │───►│ /M = 8 │───►│ ×N =168 │───►│ /P = 4 │─────►└───────────────────┘
  │ 16 MHz    │    └────────┘    └────┬────┘    └────────┘
  └───────────┘      2 MHz        336 MHz
                 (VCO in:        (VCO out:      ┌────────┐      ┌───────────────────┐
                  1–2 MHz)        192–432 MHz)  │ /Q = 7 │─────►│ 48 MHz (USB)      │
                                      └────────►└────────┘      └───────────────────┘
```

### Core PLL Equations

$$\text{VCO} = f_{\text{in}} \times \frac{N}{M}$$

$$\text{SYSCLK} = \frac{\text{VCO}}{P} = \frac{f_{\text{in}} \times N}{M \times P}$$

$$\text{USB} = \frac{\text{VCO}}{Q} \qquad\qquad \text{I2S} = \frac{\text{VCO}_{\text{I2S}}}{R}$$

> [!IMPORTANT]
> **Clarification on original lecture notes**:
> In the original notes' PLL calculation, the formula is written as `SRC = VCO / P` and `SRC = CLK × N / (M·P)`. Here `SRC` means **`SYSCLK`**, and the equation is mathematically correct.

### Worked Configuration Table (STM32F401)

| Target | $f_{\text{in}}$ | `M` | `N` | `P` | `Q` | Calculation |
|---|---|---|---|---|---|---|
| **84 MHz from HSI** | 16 MHz | `8` | `168` | `4` | `7` | `16 / 8 = 2` → `× 168 = 336` → `/ 4 = 84 MHz`, `USB = 336 / 7 = 48 MHz` |
| **84 MHz from HSE (Black Pill)** | 25 MHz | `25` | `336` | `4` | `7` | `25 / 25 = 1` → `× 336 = 336` → `/ 4 = 84 MHz`, `USB = 48 MHz` |
| **84 MHz from HSE (24 MHz, as in notes)** | 24 MHz | `12` | `168` | `4` | `7` | `24 / 12 = 2` → `× 168 = 336` → `/ 4 = 84 MHz` |
| **48 MHz from HSI** | 16 MHz | `8` | `192` | `8` | `8` | `16 / 8 = 2` → `× 192 = 384` → `/ 8 = 48 MHz`, `USB = 384 / 8 = 48 MHz` |

> [!WARNING]
> **Verify all ranges every time you pick PLL numbers**:
> 1. $f_{\text{in}} / M$ must be between **1 MHz and 2 MHz** (2 MHz preferred for lower jitter).
> 2. $\text{VCO}$ output must be between **192 MHz and 432 MHz**.
> 3. $\text{SYSCLK} \le \mathbf{84\text{ MHz}}$ (and $\text{USB} = \mathbf{48\text{ MHz}}$ exact if using USB OTG FS).

---

## Part 2: Two Mandatory Steps Before Raising SYSCLK

Before switching `SYSCLK` up to 84 MHz, **two hardware settings must be configured first**:

1. **Flash latency (wait states)**: Internal Flash memory is slower than the CPU at 84 MHz. You must increase the wait states in `FLASH_ACR` **before** switching to the PLL, or the CPU will fetch corrupted instructions and trigger a **`HardFault`**.
   - At **3.3 V** supply voltage on STM32F401:
     - Up to **30 MHz** → **0 WS**
     - Up to **64 MHz** → **1 WS**
     - Up to **84 MHz** → **2 WS**
2. **APB1 prescaler = `/2`**: Because `APB1` has a hard maximum of **42 MHz**, divide `HCLK` (84 MHz) by 2 (`PPRE1 = 0b100`).

```c
#define FLASH_ACR   (*(volatile uint32_t *)0x40023C00UL)

FLASH_ACR  = (FLASH_ACR & ~0xFu) | 2u;                        // LATENCY = 2 wait states (84 MHz @ 3.3 V)
FLASH_ACR |= (1u << 8) | (1u << 9) | (1u << 10);              // prefetch + instruction & data cache (faster)
RCC->CFGR  = (RCC->CFGR & ~(0x7u << 10)) | (0x4u << 10);      // PPRE1 = 100 -> APB1 = HCLK / 2 = 42 MHz
```

---

## Part 3: Clock Switching — The Golden Rule

> **Golden Rule**: Never disable or cut the clock that the CPU is currently running on.

Always follow this exact 5-step pattern:

```
  ┌──────────────┐    ┌────────────┐    ┌───────────────┐    ┌──────────────┐    ┌─────────────┐
  │ 1. Enable    │───►│ 2. Wait    │───►│ 3. Switch SW  │───►│ 4. Verify    │───►│ 5. Disable  │
  │ new source   │    │ RDY == 1   │    │ to new source │    │ SWS matches  │    │ old source  │
  └──────────────┘    └────────────┘    └───────────────┘    └──────────────┘    └─────────────┘
```

---

## Part 4: The Four Clock Switching Sequences

### ① HSI → HSE

1. **Enable HSE** (`HSEON = 1`).
2. **Wait until HSE is ready** (`HSERDY = 1` in `RCC_CR`).
3. **Set system clock to HSE** (`SW = 01` in `RCC_CFGR`).
4. **Read and verify the system clock status** (`SWS == 01`).

### ② HSI → PLL (sourced by HSE)

1. **Enable HSE**.
2. **Wait until HSE is ready**.
3. **Configure PLL**: set clock source = `HSE` and write parameters (`M`, `N`, `P`, `Q` [, `R`]).
4. **Enable PLL**.
5. **Wait until PLL is ready**.
6. *(Configure **Flash latency** and **APB1 prescaler** before switching.)*
7. **Set system clock to PLL**.
8. **Read and verify `SYSCLK`** (confirm via `SWS`).
9. *(Optional)* **Disable HSI** to save power if nothing else needs it.

### ③ PLL (sourced by HSI) → HSE

1. **Enable HSE**.
2. **Wait until HSE is ready**.
3. **Select `SYSCLK = HSE`**.
4. **Read and verify `SYSCLK`** (`SWS == 01`).
5. *(Optional)* **Disable PLL** — and disable **HSI** if no longer needed.

### ④ PLL (HSE @ 48 MHz) → PLL (HSI @ 48 MHz)

The problem here is that the **PLL cannot be modified while it is enabled**, and it **cannot be disabled while it is driving the CPU**. Therefore, you must temporarily **hop onto direct HSI** first:

1. **Enable HSI**.
2. **Wait until HSI is ready**.
3. **Set `SYSCLK = HSI`** (CPU is now running directly on HSI).
4. **Verify clock** (`SWS == 00`).
5. **Disable PLL** (`PLLON = 0`).
6. **Disable HSE** (`HSEON = 0`).
7. **Configure PLL**: `src = HSI` and write `M`, `N`, `P`, `Q` (`R`).
8. **Enable PLL** *(Note: this step was missing in the original lecture notes!)*.
9. **Wait until PLL is ready**.
10. **Set `SYSCLK = PLL`**.
11. **Verify `SYSCLK`** (`SWS == 10`).

---

## Part 5: RCC Registers Involved in Switching

| Register | Name | Role |
|---|---|---|
| **`RCC_CR`** | Clock Control Register | `ON` and `RDY` bits for every clock source (`HSI`, `HSE`, `PLL`, `PLLI2S`) |
| **`RCC_PLLCFGR`** | PLL Configuration Register | `M`, `N`, `P`, `Q`, and `PLLSRC` |
| **`RCC_CFGR`** | Clock Configuration Register | `SW`, `SWS`, bus prescalers (`HPRE`, `PPRE1`, `PPRE2`), and `MCO` |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Switching to 84 MHz PLL before setting `FLASH_ACR` latency to 2 WS | Always increase Flash wait states *before* raising `SYSCLK`; decrease them only *after* lowering `SYSCLK`. |
| Trying to rewrite `RCC_PLLCFGR` while `PLLON = 1` | Hardware ignores or faults on live PLL reconfiguration. Hop `SYSCLK` to `HSI`, clear `PLLON`, wait until `PLLRDY == 0`, then write `PLLCFGR`. |
| Forgetting to re-enable `PLLON` after reconfiguring the PLL (Sequence ④) | After updating `PLLCFGR`, you must set `PLLON = 1` and wait for `PLLRDY == 1` before setting `SW = PLL`. |
| Disabling `HSI` or `HSE` while it is still feeding the active PLL | Only turn off an oscillator after verifying that neither `SYSCLK` nor the active PLL uses it. |

---

## Summary

- **PLL equations**: `VCO = f_in × N / M` (`192–432 MHz`), `SYSCLK = VCO / P` (`≤ 84 MHz`), `USB = VCO / Q` (`= 48 MHz`), with `f_in / M ∈ [1, 2] MHz`.
- **Pre-switch requirements for 84 MHz**: `FLASH_ACR` latency = **2 WS** (+ prefetch/I-cache/D-cache) and `PPRE1 = /2` (APB1 = 42 MHz).
- **Safe switching rule**: Enable new → Wait `RDY` → Switch `SW` → Verify `SWS` → Disable old.
- **PLL-to-PLL reconfiguration** always requires a temporary detour to **direct HSI**.

---

## Check yourself

<details>
<summary>1. On a Black Pill with a 25 MHz HSE crystal, what values of M, N, P, Q produce 84 MHz SYSCLK and 48 MHz USB?</summary>

`M = 25`, `N = 336`, `P = 4`, `Q = 7`:
- `f_ref = 25 / 25 = 1 MHz` (within 1–2 MHz)
- `VCO = 1 × 336 = 336 MHz` (within 192–432 MHz)
- `SYSCLK = 336 / 4 = 84 MHz` (≤ 84 MHz)
- `USB = 336 / 7 = 48 MHz` (exact)

</details>

<details>
<summary>2. What happens if you switch SYSCLK to 84 MHz while FLASH_ACR latency is still 0 wait states?</summary>

Internal Flash cannot return instructions fast enough at 84 MHz with 0 wait states, so the CPU fetches corrupted instruction words and immediately crashes (typically a `HardFault`).

</details>

<details>
<summary>3. Why can't you switch directly from PLL (HSE) to PLL (HSI) in a single register write?</summary>

`RCC_PLLCFGR` cannot be modified while the PLL is enabled (`PLLON = 1`), and you cannot turn off the PLL while it is the active `SYSCLK` without halting the CPU. You must switch `SYSCLK` to `HSI` first, disable the PLL, update `PLLCFGR`, re-enable the PLL, wait for `PLLRDY`, and switch back to `PLL`.

</details>

---

## Interview questions

<details>
<summary>1. Why is 2 MHz preferred over 1 MHz for the PLL VCO input frequency (f_in / M)?</summary>

A higher phase-detector reference frequency (2 MHz vs. 1 MHz) lets the PLL feedback loop correct phase errors twice as often, reducing output **clock jitter** and improving lock stability — which is why ST's reference manual recommends targeting 2 MHz whenever `f_in` divides evenly to 2 MHz.

</details>

<details>
<summary>2. Walk through the exact order of operations to boost an STM32F401 from reset (16 MHz HSI) to 84 MHz using an external 25 MHz HSE crystal.</summary>

1. Enable `HSE` (`HSEON = 1`) and wait for `HSERDY == 1`.
2. Configure `RCC_PLLCFGR`: `PLLSRC = HSE`, `M = 25`, `N = 336`, `P = 4` (`01`), `Q = 7`.
3. Enable `PLL` (`PLLON = 1`) and wait for `PLLRDY == 1`.
4. Set `FLASH_ACR` latency to **2 wait states** (and enable prefetch + I/D caches).
5. Set `APB1` prescaler (`PPRE1`) to `/2` so APB1 stays at 42 MHz.
6. Set `SW = 10` (PLL) in `RCC_CFGR` and wait until `SWS == 10`.
7. Optionally disable `HSI` (`HSION = 0`) to save power.

</details>

<details>
<summary>3. If you are stepping the clock DOWN from 84 MHz back to 16 MHz HSI, when should you reduce the Flash wait states?</summary>

**After** switching `SYSCLK` to 16 MHz HSI and verifying `SWS == 00`. Reducing wait states *before* lowering the clock would violate Flash timing at 84 MHz and cause a `HardFault`.

</details>

<details>
<summary>4. Why do we check SWS after writing SW instead of assuming the clock switched immediately?</summary>

Clock switching is synchronized to clock edges in hardware to prevent glitches (glitch-free mux). Writing `SW` requests the switch, and the hardware updates the read-only `SWS` field only once the transition is actually complete. Polling `SWS` guarantees the CPU is running on the new clock before you disable the old one.

</details>

---

## Related

- [Section 03 Index](README.md)
- [01 - Clock Tree & Clock Sources](01-Clock-Tree-and-Clock-Sources.md)
- [03 - STM32F401 RCC Registers](03-STM32F401-RCC-Registers.md)
- [03 - RCC API & Clock Algorithms](../04-Driver-Development-and-RCC-Driver/03-RCC-API-and-Clock-Algorithms.md)
