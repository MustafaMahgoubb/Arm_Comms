---
tags: [embedded, embedded/drivers, stm32, rcc, pll, algorithms]
aliases: [RCC API, RCC_SetSysClk, RCC_PLLConfig, Error Handling, Timeout]
course: "04 - Driver Development & RCC Driver"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 4, Topics 32–34"
---

# RCC API & Clock Algorithms

> [!TIP]
> **TL;DR**: A robust RCC driver returns an explicit **`RCC_enuErrorStatus_t`** from every API, guards every hardware-ready wait with a **bounded timeout**, switches system clocks safely in **`RCC_SetSysClk`** without shutting off a source still needed by the PLL, and validates all VCO/divider bounds + hops temporarily to **HSI** in **`RCC_PLLConfig`** before touching `RCC_PLLCFGR`.

**Contents**
1. RCC Public Interface (`rcc.h`) & Error Handling
2. Timeout-Protected Clock Enable (`RCC_EnableHSI` / `RCC_WaitFlag`)
3. `RCC_SetSysClk` Algorithm & Implementation
4. `RCC_PLLConfig` Algorithm, Transition Table & Implementation
5. Putting It All Together in `main.c`

---

## Part 1: RCC Public Interface (`rcc.h`) & Error Handling

### Public Functions Exposed to the User

| Function | Responsibility | Config Type |
|---|---|---|
| `RCC_Init(void)` | Applies settings from `rcc_cfg.h` | Pre-build |
| `RCC_SetCfg(const RCC_Cfg_t *)` | Applies a full configuration `struct` | Link-time / runtime |
| `RCC_SetSysClk(RCC_SysClk_t)` | Selects `HSI` / `HSE` / `PLL` as `SYSCLK` | Runtime |
| `RCC_CtrlClk(clk, state)` | Enables or disables a clock source | Runtime |
| `RCC_PLLConfig(const RCC_PLLCfg_t *)` | Configures PLL (`src`, `M`, `N`, `P`, `Q`) | Runtime |
| `RCC_EnablePeripheralClk(per)` | Enables a peripheral's clock | Runtime |
| `RCC_DisablePeripheralClk(per)` | Disables a peripheral's clock | Runtime |
| `RCC_ResetPeripheral(per)` | Resets a peripheral | Runtime |

### Error Status Enum

Every function returns a status code so the caller knows what happened instead of hanging silently:

```c
typedef enum {
    RCC_enuOk = 0,         /* "No error" */
    RCC_enuNotOk,
    RCC_enuTimeout,        /* clock never became ready (crystal missing?) */
    RCC_enuWrongClk,
    RCC_enuWrongPLL_M,
    RCC_enuWrongPLL_N,
    RCC_enuWrongPLL_P,
    RCC_enuWrongPLL_Q,
    RCC_enuNullPtr
} RCC_enuErrorStatus_t;
```

---

## Part 2: Timeout-Protected Clock Enable

```c
#define RCC_CR_HSIRDY   (1u << 1)
#define RCC_TIMEOUT     50000u   /* loop counts - not exact clock cycles */

RCC_enuErrorStatus_t RCC_EnableHSI(void)
{
    uint32_t timeout = RCC_TIMEOUT;
    RCC->CR |= RCC_CR_HSION;                          /* turn it on */
    while (!(RCC->CR & RCC_CR_HSIRDY) && --timeout);  /* wait READY or give up */
    return (timeout == 0u) ? RCC_enuTimeout : RCC_enuOk;
}

void RCC_DisableHSI(void)
{
    RCC->CR &= ~RCC_CR_HSION;   /* disable = &= ~mask */
}

/* Generic helper (rcc.c, static): wait for any flag in CR */
static RCC_enuErrorStatus_t RCC_WaitFlag(uint32_t flag)
{
    uint32_t t = RCC_TIMEOUT;
    while (!(RCC->CR & flag) && --t);
    return (t == 0u) ? RCC_enuTimeout : RCC_enuOk;
}
```

> [!IMPORTANT]
> **Correction to original lecture notes**:
> The original lecture notes wrote `while (isReady && timeOut--);`, which has an **inverted condition** — we must wait while the clock is **NOT** ready: `while (!isReady && --timeout);`. Also note that the timeout is critical (without it, a missing HSE crystal hangs the MCU forever) and is measured in **loop iterations**, not exact CPU clock cycles.

---

## Part 3: `RCC_SetSysClk` Algorithm & Implementation

### Flowchart

```
                            ┌─────────────────────────┐
                            │   RCC_SetSysClk(src)    │
                            └────────────┬────────────┘
                                         ▼
                            ┌─────────────────────────┐
                            │  src == current SYSCLK? │
                            └─────┬─────────────┬─────┘
                             yes  │             │  no
                                  ▼             │
                       ┌───────────────────┐    │
                       │ return: already   │    │
                       │ set (RCC_enuOk)   │    │
                       └───────────────────┘    │
                    ┌───────────────────────────┼───────────────────────────┐
                    ▼                           ▼                           ▼
             ┌─────────────┐             ┌─────────────┐             ┌─────────────┐
             │    → HSI    │             │    → HSE    │             │    → PLL    │
             ├─────────────┤             ├─────────────┤             ├─────────────┤
             │ 1. HSION=1  │             │ 1. HSEON=1  │             │ 0. Set Flash│
             │ 2. wait     │             │ 2. wait     │             │    latency +│
             │    HSIRDY   │             │    HSERDY   │             │    APB1     │
             │ 3. SW = 00  │             │ 3. SW = 01  │             │    presc.!  │
             │ 4. wait     │             │ 4. wait     │             │ 1. PLLON=1  │
             │    SWS==00  │             │    SWS==01  │             │ 2. wait     │
             │ 5. old==HSE │             │ 5. old==PLL │             │    PLLRDY   │
             │   → HSE off │             │   → PLL off │             │ 3. SW = 10  │
             │ 6. old==PLL │             │ 6. #ifdef   │             │ 4. wait     │
             │   → PLL off │             │ DISABLE_HSI │             │    SWS==10  │
             └─────────────┘             │ old==HSI →  │             │ 5. turn off │
                                         │   HSI off   │             │ old source  │
                                         └─────────────┘             │ if PLL does │
                                                                     │ not use it  │
                                                                     └─────────────┘
```

The core idea: read the current (`old`) clock from `SWS`. If `src == old`, return immediately (*"clock already set"*). Otherwise: **enable new + wait `RDY` → write `SW` → verify `SWS` → disable `old` if nothing still needs it**.

### C Implementation

```c
typedef enum {
    RCC_SYSCLK_HSI = 0,
    RCC_SYSCLK_HSE = 1,
    RCC_SYSCLK_PLL = 2
} RCC_SysClk_t;

#define RCC_CFGR_SW_MASK      (0x3u << 0)
#define RCC_CFGR_SWS_MASK     (0x3u << 2)
#define RCC_PLLCFGR_SRC_HSE   (1u << 22)

static RCC_SysClk_t RCC_GetSysClk(void)
{
    return (RCC_SysClk_t)((RCC->CFGR & RCC_CFGR_SWS_MASK) >> 2);
}

RCC_enuErrorStatus_t RCC_SetSysClk(RCC_SysClk_t src)
{
    if (src > RCC_SYSCLK_PLL) return RCC_enuWrongClk;

    RCC_SysClk_t old = RCC_GetSysClk();
    if (src == old) return RCC_enuOk;   /* "clock already set" */

    /* 1) turn the new source ON and wait READY (RDY bit = ON bit << 1) */
    uint32_t on = (src == RCC_SYSCLK_HSI) ? RCC_CR_HSION :
                  (src == RCC_SYSCLK_HSE) ? RCC_CR_HSEON : RCC_CR_PLLON;
    RCC->CR |= on;
    if (RCC_WaitFlag(on << 1) != RCC_enuOk) return RCC_enuTimeout;

    /* 2) switch (SW) and 3) wait until the hardware confirms (SWS) */
    RCC->CFGR = (RCC->CFGR & ~RCC_CFGR_SW_MASK) | (uint32_t)src;
    uint32_t t = RCC_TIMEOUT;
    while ((RCC_GetSysClk() != src) && --t);
    if (t == 0u) return RCC_enuTimeout;

    /* 4) turn OFF what we left, unless the PLL still needs it */
    uint32_t pllUsesHSE = (RCC->PLLCFGR & RCC_PLLCFGR_SRC_HSE);
    if (old == RCC_SYSCLK_PLL) {
        RCC->CR &= ~RCC_CR_PLLON;
    }
    if (old == RCC_SYSCLK_HSE && !(src == RCC_SYSCLK_PLL && pllUsesHSE)) {
        RCC->CR &= ~RCC_CR_HSEON;
    }
#ifdef RCC_DISABLE_UNUSED_HSI
    if (old == RCC_SYSCLK_HSI && !(src == RCC_SYSCLK_PLL && !pllUsesHSE)) {
        RCC->CR &= ~RCC_CR_HSION;
    }
#endif
    return RCC_enuOk;
}
```

- `#ifdef RCC_DISABLE_UNUSED_HSI` is a **pre-build option** letting the user decide whether to turn off HSI when unused.
- In the original notes, the check `if old == HSE && PLLsrc != HSE -> disable HSE` was crossed out in the PLL column and moved to `PLL config`. Here it is kept cleanly inside `RCC_SetSysClk` with the explicit guard `!(src == RCC_SYSCLK_PLL && pllUsesHSE)`.
- **Remember**: Before calling `RCC_SetSysClk(RCC_SYSCLK_PLL)` at 84 MHz, configure **Flash latency** and the **APB1 prescaler** first.

> [!IMPORTANT]
> **Correction to original lecture notes**:
> In the original notes' flowchart, the **HSI** column mistakenly said `read SWS -> HSE` (a copy-paste typo). It must be **`SWS -> HSI`**.

---

## Part 4: `RCC_PLLConfig` Algorithm, Transition Table & Implementation

### Core Hardware Constraint

`RCC_PLLCFGR` **cannot be modified while the PLL is ON**, and the PLL **cannot be turned off while it is driving `SYSCLK`**. Therefore, whenever the PLL is currently `SYSCLK`, `RCC_PLLConfig` must **temporarily switch `SYSCLK` to `HSI` → turn off PLL → write `PLLCFGR` → switch back**.

### Flowchart

```
  ┌──────────────────────────────────────────────────────────┐
  │                   RCC_PLLConfig(&cfg)                    │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 1. Validate M, N, P, Q (VCO & SYSCLK ranges)             │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 2. Is PLL current SYSCLK? → yes: switch SYSCLK to HSI    │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 3. PLLON = 0 and wait until PLLRDY == 0 (unlocked)       │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 4. Turn ON the PLL input (HSI or HSE) and wait RDY       │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 5. Write PLLCFGR: PLLSRC, M, N, P, Q (in ONE write)      │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 6. Caller runs RCC_SetSysClk(PLL): PLLON, wait, SW = PLL │
  │    + optional: turn off any unused clock source          │
  └──────────────────────────────────────────────────────────┘
```

### All PLL Transition Cases

| Transition | What Happens |
|---|---|
| **`PLL_HSI → PLL_HSI`** *(new values)* | `SW → HSI`, PLL off, config, PLL on, `SW → PLL` |
| **`PLL_HSI → PLL_HSE`** | `SW → HSI`, PLL off, enable HSE + wait, config (`src = HSE`), PLL on, `SW → PLL` |
| **`PLL_HSE → PLL_HSI`** | `SW → HSI`, PLL off, HSE off *(if unneeded)*, config (`src = HSI`), PLL on, `SW → PLL` |
| **`PLL_HSE → PLL_HSE`** | `SW → HSI`, PLL off, config, PLL on, `SW → PLL` |
| **`HSI` or `HSE → PLL_xxx`** | PLL is not `SYSCLK` → enable input + wait, config, PLL on, `SW → PLL` |

### C Implementation

```c
typedef struct {
    uint8_t  src;   /* 0 = HSI, 1 = HSE */
    uint8_t  M;     /* 2..63  -> f_in / M in 1..2 MHz */
    uint16_t N;     /*        -> VCO in 192..432 MHz  */
    uint8_t  P;     /* 2, 4, 6, 8 -> SYSCLK <= 84 MHz */
    uint8_t  Q;     /* 2..15  -> 48 MHz for USB       */
} RCC_PLLCfg_t;

#define HSI_VALUE   16000000u
#define HSE_VALUE   25000000u   /* Black Pill crystal - check your board! */

RCC_enuErrorStatus_t RCC_PLLConfig(const RCC_PLLCfg_t *cfg)
{
    if (cfg == NULL) return RCC_enuNullPtr;

    /* --- validate (catch mistakes before touching the hardware) --- */
    uint32_t fin = (cfg->src == 0u) ? HSI_VALUE : HSE_VALUE;
    if (cfg->M < 2u || cfg->M > 63u) return RCC_enuWrongPLL_M;

    uint32_t fref = fin / cfg->M;
    if (fref < 1000000u || fref > 2000000u) return RCC_enuWrongPLL_M;

    uint32_t fvco = fref * cfg->N;
    if (fvco < 192000000u || fvco > 432000000u) return RCC_enuWrongPLL_N;

    if ((cfg->P & 1u) || cfg->P < 2u || cfg->P > 8u || (fvco / cfg->P) > 84000000u)
        return RCC_enuWrongPLL_P;

    if (cfg->Q < 2u || cfg->Q > 15u) return RCC_enuWrongPLL_Q;

    /* 1) PLL must be OFF to be configured -> leave it first if it is SYSCLK */
    if (RCC_GetSysClk() == RCC_SYSCLK_PLL) {
        if (RCC_SetSysClk(RCC_SYSCLK_HSI) != RCC_enuOk) return RCC_enuNotOk; /* also turns PLL off */
    }
    RCC->CR &= ~RCC_CR_PLLON;
    uint32_t t = RCC_TIMEOUT;
    while ((RCC->CR & RCC_CR_PLLRDY) && --t);   /* wait until really unlocked */

    /* 2) the PLL input must be running */
    uint32_t on = (cfg->src == 0u) ? RCC_CR_HSION : RCC_CR_HSEON;
    RCC->CR |= on;
    if (RCC_WaitFlag(on << 1) != RCC_enuOk) return RCC_enuTimeout;

    /* 3) write every field in ONE write */
    uint32_t r = RCC->PLLCFGR;
    r &= ~((0x3Fu << 0) | (0x1FFu << 6) | (0x3u << 16) | (1u << 22) | (0xFu << 24));
    r |=  ((uint32_t)cfg->M << 0)
        | ((uint32_t)cfg->N << 6)
        | ((uint32_t)(cfg->P / 2u - 1u) << 16)   /* 2->00, 4->01, 6->10, 8->11 */
        | ((uint32_t)cfg->src << 22)
        | ((uint32_t)cfg->Q << 24);
    RCC->PLLCFGR = r;

    return RCC_enuOk;
    /* next: RCC_SetSysClk(RCC_SYSCLK_PLL) -> PLLON, wait PLLRDY, SW = PLL */
}
```

---

## Part 5: Putting It All Together in `main.c`

```c
int main(void)
{
    const RCC_PLLCfg_t pll = { .src = 0, .M = 8, .N = 168, .P = 4, .Q = 7 }; /* HSI -> 84 MHz */

    if (RCC_PLLConfig(&pll) != RCC_enuOk) {
        while (1) { }
    }

    FLASH_ACR = (FLASH_ACR & ~0xFu) | 2u;                         /* 2 wait states first!    */
    RCC->CFGR = (RCC->CFGR & ~(0x7u << 10)) | (0x4u << 10);       /* APB1 = /2 (42 MHz max)  */
    RCC_SetSysClk(RCC_SYSCLK_PLL);                                /* CPU now at 84 MHz       */
    RCC_EnablePeripheralClk(RCC_GPIOA);                           /* next driver: GPIO       */

    while (1) { }
}
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Inverting the polling condition (`while (isReady && timeout--)`) | Always wait while **NOT** ready: `while (!(RCC->CR & flag) && --timeout);`. |
| Polling `RDY` flags with no timeout (`while (!(RCC->CR & HSERDY));`) | If the external crystal is absent or damaged, the MCU hangs forever. Always bound every wait loop with `RCC_TIMEOUT` and return `RCC_enuTimeout`. |
| Writing `RCC_PLLCFGR` immediately after clearing `PLLON` without waiting for `PLLRDY == 0` | Wait until `(RCC->CR & RCC_CR_PLLRDY) == 0` so the PLL is fully unlocked before modifying `PLLCFGR`. |
| Disabling `HSE` in `RCC_SetSysClk` when switching from `HSE` to `PLL` sourced by `HSE` | Guard the disable check with `!(src == RCC_SYSCLK_PLL && pllUsesHSE)` so you never kill the PLL's input clock. |

---

## Summary

- **Error handling**: Every RCC API returns `RCC_enuErrorStatus_t` (`Ok`, `NotOk`, `Timeout`, `WrongClk`, `WrongPLL_*`, `NullPtr`).
- **Timeouts**: Always poll hardware flags with `while (!(RCC->CR & flag) && --t)` and return `RCC_enuTimeout` on expiry.
- **`RCC_SetSysClk`**: Early-exit if `src == old`, enable + wait `RDY` (`on << 1`), write `SW`, poll `SWS`, then turn off `old` only if the active PLL does not depend on it.
- **`RCC_PLLConfig`**: Validate `M/N/P/Q` and `fref`/`fvco`/`SYSCLK` up front, hop to `HSI` if PLL is active, clear `PLLON` and wait for `PLLRDY == 0`, enable input source, and update `PLLCFGR` in a single write.

---

## Check yourself

<details>
<summary>1. Why does `RCC_PLLConfig` check `(cfg->P & 1u)` during parameter validation?</summary>

Valid `PLLP` values on STM32F401 are strictly even numbers `{2, 4, 6, 8}`. Checking `(cfg->P & 1u)` rejects any odd number (`3, 5, 7`) before computing `cfg->P / 2u - 1u`.

</details>

<details>
<summary>2. In `RCC_SetSysClk`, why do we check `!(src == RCC_SYSCLK_PLL && pllUsesHSE)` before turning off `HSEON`?</summary>

If the CPU is switching *from* `HSE` *to* `PLL`, and the PLL's input clock (`PLLSRC`) is `HSE`, turning off `HSE` would immediately kill the PLL's reference clock and crash the CPU.

</details>

<details>
<summary>3. Why does `RCC_PLLConfig` wait for `(RCC->CR & RCC_CR_PLLRDY)` to become `0` after clearing `PLLON`?</summary>

Clearing `PLLON` requests the PLL to shut down, and `PLLRDY == 0` confirms the hardware has actually unlocked and disabled the PLL so `RCC_PLLCFGR` is safe to modify.

</details>

---

## Interview questions

<details>
<summary>1. Why should hardware polling loops always include a timeout in embedded drivers?</summary>

Hardware can fail — a crystal may be missing, unpopulated, or physically damaged, or a peripheral may be stuck. An unbounded `while (!(REG & FLAG));` freezes the entire MCU permanently with no recovery path. A bounded timeout lets the driver return `RCC_enuTimeout` so the application can fall back to `HSI`, log a fault, or enter a safe state.

</details>

<details>
<summary>2. Why does `RCC_PLLConfig` validate `M`, `N`, `P`, `Q`, `fref`, and `fvco` *before* touching any register?</summary>

If validation ran after switching `SYSCLK` to `HSI` and disabling the PLL, an invalid argument would leave the MCU stuck in a degraded half-changed clock state. Upfront validation guarantees atomic failure: invalid parameters return an error immediately without disturbing the running hardware.

</details>

<details>
<summary>3. What is the difference between `RCC_TIMEOUT` in loop iterations vs. a hardware-timer-based timeout?</summary>

A loop-count timeout (`50000u`) is simple and works before any timer/SysTick is configured (such as early clock startup), but its real duration varies with CPU frequency and compiler optimization level. Once a timer or SysTick is running, time-based timeouts (in milliseconds) are deterministic across clock speeds.

</details>

<details>
<summary>4. Why is `RCC->PLLCFGR` updated via a local variable `r` in one write instead of five separate `|=` / `&=` operations?</summary>

Each `volatile` write hits the hardware register directly. Combining all five fields (`PLLM`, `PLLN`, `PLLP`, `PLLSRC`, `PLLQ`) into a local variable `r` and writing `RCC->PLLCFGR = r` once is faster, preserves reserved bits, and guarantees the register never holds a half-updated state.

</details>

---

## Related

- [Section 04 Index](README.md)
- [02 - Base Addressing & Bit Masking](02-Base-Addressing-and-Bit-Masking.md)
- [04 - Peripheral Clock Encoding](04-Peripheral-Clock-Encoding.md)
- [02 - PLL Calculation & Clock Switching](../03-RCC-and-Clock-System/02-PLL-Calculation-and-Clock-Switching.md)
