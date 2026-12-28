---
tags: [embedded, embedded/cortex-m, interrupts, nvic, systick, exceptions, vector-table]
aliases: [NVIC, SysTick Timer, Preemption vs Sub-Priority, PRIGROUP, Vector Table, SHPR]
course: "05 - Cortex-M: GPIO, Memory, Startup & Interrupts"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 3, Topics 10–11"
---

# Interrupts, NVIC & SysTick Timer

> [!TIP]
> **TL;DR**: The Cortex-M4 **NVIC** manages up to **256 vectors** (16 system exceptions + 240 peripheral IRQs) with hardware nesting. Lower numeric priority = higher urgency. STM32 implements the top **4 priority bits** (`0bXXXX_0000`), split by `AIRCR.PRIGROUP` into **Group (preemption)** and **Sub-priority (tie-breaking only)**. **SysTick** is a built-in 24-bit core down-counter used as the periodic OS/scheduler tick with $\text{reload} = (f \times t) - 1$.

**Contents**
1. NVIC Overview, Capabilities & Exception vs. Interrupt
2. IRQ States & Nested Interrupt Timing
3. Vector Table Layout & Priority Grouping (`AIRCR.PRIGROUP`)
4. Interrupt Execution Sequence & NVIC Driver Design
5. SysTick Timer Internals, Reload Formula & APIs

---

## Part 1: NVIC Overview, Capabilities & Exception vs. Interrupt

Peripherals (`UART`, `Timer`, `RCC`, …) assert **IRQ** lines to the **NVIC (Nested Vectored Interrupt Controller)**, which arbitrates priorities and notifies the Cortex-M processor. A Watchdog Timer (`WDT`) is often wired to **NMI (Non-Maskable Interrupt)** at the highest mask-immune priority (wiring varies by MCU).

### NVIC Capabilities
- **Enable / Disable** any maskable interrupt.
- **Software priority** (configurable by your firmware) + **Hardware priority** (fixed by the vendor's vector position — acts as the tie-breaker if two pending IRQs have identical software priority).
- **NMI** cannot be disabled and its priority cannot be changed. **Reset** and **HardFault** also have fixed priorities.
- **Nested interrupts**: A higher-priority interrupt immediately preempts a currently running lower-priority ISR.

### Exception vs. Interrupt

| Property | Exception | Interrupt (IRQ) |
|---|---|---|
| **Source** | Internal to the MCU core (e.g., HardFault, SVCall, SysTick) | External to the core (peripheral: UART, Timer, GPIO EXTI…) |
| **Timing** | **Synchronous** (typically tied to instruction execution / core events) | **Asynchronous** (arrives at any time from hardware peripherals) |

---

## Part 2: IRQ States & Nested Interrupt Timing

Every interrupt progresses through three states tracked by dedicated hardware **pending** and **active** flags (mapped into NVIC registers — not accessed as raw flip-flops directly):

$$\text{IRQ signal asserted} \longrightarrow \textbf{Pending}\ (\text{latched in NVIC}) \longrightarrow \textbf{Active}\ (\text{CPU executing ISR})$$

```
  Nested Interrupt Timeline (IRQ #0 has higher priority / lower number than IRQ #1)
  ──────────────────────────────────────────────────────────────────────────────────
  IRQ #1 (low) :  [pend]──[======= active (preempted, then resumes) =======]
  IRQ #0 (high):                       [pend]──[=== active ===]
  Processor    :  ──► stack ─► ISR1 ──► stack ─► ISR0 ─► unstk ─► ISR1 ─► unstk ──►
                                                                             time ──►
```

- **Higher priority arrives (`IRQ0` while `IRQ1` is active)**: `IRQ1` is preempted → hardware stacks `IRQ1`'s context → executes `IRQ0` → unstacks back to `IRQ1` → `IRQ1` finishes → final unstacking returns to Thread mode.
- **Same priority arrives (`IRQ2` while `IRQ1` is active)**: **No nesting** — `IRQ2` stays **Pending** until `IRQ1` finishes.

---

## Part 3: Vector Table Layout & Priority Grouping

Cortex-M4 supports **256 total vectors**: **16 system exceptions** (`0–15`) + **240 peripheral IRQs** (`IRQ0–IRQ239`, entries `16–255`).

```
  Vector Table (Array of 32-bit Addresses)         Priority Register (8 bits / IRQ)
  ┌─────────┬──────────────────────────────┐       ┌───┬───┬───┬───┬───┬───┬───┬───┐
  │ Index   │ Entry                        │       │ x │ x │ x │ x │ 0 │ 0 │ 0 │ 0 │
  ├─────────┼──────────────────────────────┤       └───┴───┴───┴───┴───┴───┴───┴───┘
  │ 0       │ Initial MSP                  │       ◄─ implemented ─►◄── always 0 ──►
  │ 1       │ Reset                        │          (STM32: 4 bits → 16 levels)
  │ 2       │ NMI                          │
  │ 3       │ HardFault                    │       Split by AIRCR.PRIGROUP into:
  │ 4–6     │ MemManage / Bus / UsageFault │        • Group priority (preemption)
  │ 11      │ SVCall                       │        • Sub-priority (order only)
  │ 14      │ PendSV                       │
  │ 15      │ SysTick                      │       Lower number = HIGHER priority!
  │ 16..255 │ IRQ0 … IRQ239 (peripherals)  │       Same group → NO nesting;
  └─────────┴──────────────────────────────┘       sub-priority only picks which
                                                   pending IRQ runs first.
```

### Priority Register Details
- Architecturally, each IRQ has an **8-bit** priority byte, but **STM32 implements only the upper 4 bits** (`0bXXXX_0000` → **16 priority levels**; the lower 4 bits read as `0`).
- **Lower numeric value = higher priority** (`0` is highest).
- **Priority Grouping (`AIRCR.PRIGROUP`)**: Splits the implemented bits into:
  - **Group (Preemption) Priority**: Determines whether an incoming IRQ can preempt a currently running ISR.
  - **Sub-Priority**: **No preemption** — only decides which pending IRQ executes first if multiple IRQs in the same group are pending simultaneously.
- **Portability issue**: Writing a raw byte like `0xF0` means "lowest priority" on a 4-bit STM32, but on another MCU implementing a different number of priority bits, `0xF0` can represent a different relative priority level.

### Priority Grouping Deep Dive (`SCB->AIRCR` & `NVIC->IPR`)

The **binary point** that splits each IRQ's 8-bit priority byte (`NVIC->IPR[irq]`) into **Group (Preemption)** and **Sub-priority** is controlled globally by the 3-bit `PRIGROUP` field inside **`SCB->AIRCR`** (`0xE000_ED0C`):

```
  SCB->AIRCR (0xE000_ED0C) — Application Interrupt and Reset Control Register
  ┌─────────────────────────┬───────────────┬──────────┬─────────────────┐
  │ 31                   16 │ 15         11 │ 10     8 │ 7             0 │
  ├─────────────────────────┼───────────────┼──────────┼─────────────────┤
  │     VECTKEY = 0x05FA    │   Reserved    │ PRIGROUP │  Endian / Reset │
  └─────────────────────────┴───────────────┴──────────┴─────────────────┘
        ▲ must be 0x05FA on every write           ▲ 3-bit split selector
          or the hardware ignores the write!

  How PRIGROUP splits STM32F401's 8-bit NVIC->IPR[irq] (top 4 bits implemented):
  ┌──────────┬─────────────────────────────┬───────────────┬──────────────────┐
  │ PRIGROUP │ NVIC->IPR[irq] bit layout   │ Group bits    │ Sub-priority bits│
  ├──────────┼─────────────────────────────┼───────────────┼──────────────────┤
  │ 0b011 (3)│ [ G3 G2 G1 G0 . 0  0  0  0 ]│ 4 (16 levels) │ 0 (none)         │
  │ 0b100 (4)│ [ G2 G1 G0 . S0 0  0  0  0 ]│ 3 (8 levels)  │ 1 (2 levels)     │
  │ 0b101 (5)│ [ G1 G0 . S1 S0 0  0  0  0 ]│ 2 (4 levels)  │ 2 (4 levels)     │
  │ 0b110 (6)│ [ G0 . S2 S1 S0 0  0  0  0 ]│ 1 (2 levels)  │ 3 (8 levels)     │
  │ 0b111 (7)│ [ . S3 S2 S1 S0 0  0  0  0 ]│ 0 (no nesting)│ 4 (16 levels)    │
  └──────────┴─────────────────────────────┴───────────────┴──────────────────┘
                 ▲ binary point (.) separates Group (left) from Sub (right)
```

> [!NOTE]
> **FreeRTOS tip**: FreeRTOS on STM32 requires **`PRIGROUP = 0b011` (`3`)** (4 Group bits, 0 Sub-priority bits — `NVIC_PRIORITYGROUP_4` in HAL) so every priority level is purely preemptive and matches `BASEPRI` masking cleanly.

#### Example 1 — `PRIGROUP = 0b101` (2 Group bits + 2 Sub-priority bits)

1. **Configure `SCB->AIRCR`**:
   - `VECTKEY` = `0x05FA` in bits `[31:16]`
   - `PRIGROUP` = `0b101` (`5`) in bits `[10:8]` → `5 << 8 = 0x0500`
   - Register value written: **`SCB->AIRCR = 0x05FA_0500`**

2. **How `NVIC->IPR[irq]` bits are interpreted**:
   ```
     Bit:    7    6  │  5    4  │  3    2    1    0
           ┌────┬────┼────┬────┼────┬────┬────┬────┐
     IPR : │ G1 │ G0 │ S1 │ S0 │  0 │  0 │  0 │  0 │
           └────┴────┴────┴────┴────┴────┴────┴────┘
            ◄ Group ► ◄─ Sub ─► ◄── unimplemented ─►
   ```

3. **Concrete IRQ register values**:

| Peripheral (IRQ #) | `NVIC->IPR[irq]` (Hex) | Binary (`[7:0]`) | Group (`[7:6]`) | Sub (`[5:4]`) |
|---|---|---|---|---|
| `EXTI0` (`IRQ6`) | `0x20` | `00 10 0000` | `0b00` (**0**) | `0b10` (**2**) |
| `USART1` (`IRQ37`) | `0x40` | `01 00 0000` | `0b01` (**1**) | `0b00` (**0**) |
| `TIM2` (`IRQ28`) | `0x50` | `01 01 0000` | `0b01` (**1**) | `0b01` (**1**) |

4. **Runtime behavior**:
   - `USART1` (`0x40`) arrives while `TIM2` (`0x50`) is active → **NO preemption** (both are **Group 1**); `USART1` waits until `TIM2` finishes.
   - `USART1` (`0x40`) and `TIM2` (`0x50`) become pending at the **same time** → `USART1` runs first (same Group 1, lower Sub: `0 < 1`).
   - `EXTI0` (`0x20`) arrives while `TIM2` (`0x50`) is active → **`EXTI0` immediately preempts `TIM2`** (Group `0 < 1`), even though `EXTI0`'s Sub (`2`) is worse than `TIM2`'s Sub (`1`).

#### Example 2 — `PRIGROUP = 0b100` (3 Group bits + 1 Sub-priority bit)

1. **Configure `SCB->AIRCR`**:
   - `VECTKEY` = `0x05FA` in bits `[31:16]`
   - `PRIGROUP` = `0b100` (`4`) in bits `[10:8]` → `4 << 8 = 0x0400`
   - Register value written: **`SCB->AIRCR = 0x05FA_0400`**

2. **How `NVIC->IPR[irq]` bits are interpreted**:
   ```
     Bit:    7    6    5  │  4  │  3    2    1    0
           ┌────┬────┬────┼────┼────┬────┬────┬────┐
     IPR : │ G2 │ G1 │ G0 │ S0 │  0 │  0 │  0 │  0 │
           └────┴────┴────┴────┴────┴────┴────┴────┘
            ◄── Group ───► ◄Sub► ◄─ unimplemented ─►
   ```

3. **Concrete IRQ register values**:

| Peripheral (IRQ #) | `NVIC->IPR[irq]` (Hex) | Binary (`[7:0]`) | Group (`[7:5]`) | Sub (`[4]`) |
|---|---|---|---|---|
| `EXTI0` (`IRQ6`) | `0x40` | `010 0 0000` | `0b010` (**2**) | `0b0` (**0**) |
| `TIM2` (`IRQ28`) | `0x50` | `010 1 0000` | `0b010` (**2**) | `0b1` (**1**) |
| `USART1` (`IRQ37`) | `0x60` | `011 0 0000` | `0b011` (**3**) | `0b0` (**0**) |

4. **Runtime behavior**:
   - `EXTI0` (`0x40`) vs. `TIM2` (`0x50`): both are now **Group 2** → **NO preemption** between them; if pending simultaneously, `EXTI0` runs first (Sub `0 < 1`).
   - `TIM2` (`0x50`) arrives while `USART1` (`0x60`) is active → **`TIM2` preempts `USART1`** (Group `2 < 3`), even though `USART1` has Sub `0` and `TIM2` has Sub `1` — **Group priority always decides preemption**.

```c
/* Example 1 in C: PRIGROUP = 5 (2 group bits, 2 sub bits) */
SCB->AIRCR     = 0x05FA0500U;   /* VECTKEY = 0x05FA, PRIGROUP = 0b101 */
NVIC->IPR[6]   = 0x20U;         /* EXTI0 : Group 0, Sub 2 */
NVIC->IPR[37]  = 0x40U;         /* USART1: Group 1, Sub 0 */
NVIC->IPR[28]  = 0x50U;         /* TIM2  : Group 1, Sub 1 */

/* Example 2 in C: PRIGROUP = 4 (3 group bits, 1 sub bit) */
SCB->AIRCR     = 0x05FA0400U;   /* VECTKEY = 0x05FA, PRIGROUP = 0b100 */
NVIC->IPR[6]   = 0x40U;         /* EXTI0 : Group 2, Sub 0 */
NVIC->IPR[28]  = 0x50U;         /* TIM2  : Group 2, Sub 1 */
NVIC->IPR[37]  = 0x60U;         /* USART1: Group 3, Sub 0 */
```

---

## Part 4: Interrupt Execution Sequence & NVIC Driver Design

### 7 Steps of Interrupt Execution
1. A peripheral generates an interrupt request (and the peripheral's own interrupt enable bit is set).
2. The NVIC verifies the IRQ is enabled in `ISER`.
3. The NVIC signals the processor.
4. The processor performs **hardware stacking** (`R0–R3, R12, LR, PC, xPSR`).
5. The processor fetches the interrupt's **index** from the NVIC.
6. The processor loads `PC` from `vector_table + index * 4`.
7. The processor executes the first instruction of the **ISR**.

### What an NVIC Driver Must Provide
- Enable / disable interrupts (`ISER` / `ICER`)
- Set / get IRQ priority (`IPR`)
- Configure group / sub-priority split (`AIRCR.PRIGROUP`)
- Read active / pending flags (`IABR`, `ISPR`)
- Set / clear pending flags in software (`ISPR` / `ICPR`)
- Software-generated interrupt (`NVIC_STIR`) and system reset (`NVIC_SystemReset`)

```c
typedef struct {
    volatile u32 ISER[8];
    /* ... reserved ... */
    volatile u32 ICER[8];
    /* ... ISPR / ICPR / IABR ... */
    volatile u8  IPR[240];   /* 1 byte per IRQ (60 registers × 4 bytes) */
} NVIC_reg_t;

void NVIC_SetPriority(u8 irq, u8 prio) {
    if (irq < 240) {
        NVIC->IPR[irq] = prio;
    }
}
```

> [!WARNING]
> **System Exception Priorities Are NOT in `NVIC->IPR`**:
> Priorities for configurable **system exceptions (`0–15`, such as SysTick, PendSV, SVCall)** live in **`SCB->SHPR`** (accessed via negative indices in CMSIS), **not** in `NVIC->IPR`.

---

## Part 5: SysTick Timer

**SysTick** is a **24-bit down-counter** built directly into the Cortex-M core (so it is identical across every Cortex-M vendor). It consists of a **clock selector** (`AHB` or `AHB/8`), a **Reload register (`STK_LOAD`)**, and a **Down-counter (`STK_VAL`)**.

```
  ┌─────────────┐     ┌───────────────────────┐     ┌────────────────────┐     ┌───────────────────┐
  │    Clock    │────►│  RELOAD value (N - 1) │────►│    Down-Counter    │────►│ SysTick_Handler() │
  │ (f or f/8)  │     │  e.g. 999 for 1 ms    │     │      N - 1 → 0     │     │                   │
  └─────────────┘     │       @ 1 MHz         │     │  auto-reload at 0  │     └───────────────────┘
                      └───────────────────────┘     └────────────────────┘
                                                       │
                             ┌─────────────────────────┴──────────────────────────┐
                             ▼                                                    ▼
                     Systick_wait_ms(t)                                  Callback in Handler
                  BLOCKING (busy-waits)                               NON-BLOCKING (interrupt)
```

- Counting down from `RELOAD` to `0` triggers `SysTick_Handler()` and automatically reloads `STK_LOAD` on the next tick.
- Example: At `1 MHz`, setting `reload = 999` fires an interrupt every **1 ms**.

> [!NOTE]
> **SysTick Reload Formula**:
> $$\text{reload} = (f_{\text{SysTick}} \times t) - 1$$
> Example: For $t = 1\text{ ms}$ at $f = 16\text{ MHz}$: $\text{reload} = (16{,}000{,}000 \times 0.001) - 1 = 15{,}999$ (loaded into `STK_LOAD`).

### Typical SysTick Driver APIs
```c
void Init_Systick(u32 CLK, u32 prescaler);    /* AHB/8 or AHB/1 */
void Configure_cbf(cbf_t func);               /* Register tick callback */
void Set_Systick_Value(u32 count);            /* count = f * time - 1 */
void Start_Systick(void);
void Stop_Systick(void);
void Systick_wait_ms(u32 t);                  /* Blocking delay */

void SysTick_Handler(void) {                  /* Linker resolves it by name (overrides .weak) */
    Counter++;
    if (cbf) {
        cbf();
    }
}
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Thinking a higher priority number (e.g., `15`) means higher priority | On Cortex-M NVIC, **lower number = higher priority** (`0` is highest). |
| Writing to `NVIC->IPR` to change `SysTick` or `PendSV` priority | System exceptions (`0–15`) use **`SCB->SHPR`**, not `NVIC->IPR`. |
| Forgetting the `- 1` in the SysTick reload formula | The counter counts `N - 1` down to `0` ($N$ total ticks), so always load `(Freq * time) - 1` (and ensure it fits in 24 bits: $\le 0xFFFFFF$). |
| Assuming sub-priority allows preemption | Only **Group priority** preempts; sub-priority only orders simultaneously pending IRQs. |

---

## Summary

- **NVIC** handles 16 system exceptions + 240 peripheral IRQs = **256 vectors**; supports enable/disable, SW+HW priority, and nested preemption.
- IRQ lifecycle: **Signal → Pending → Active**.
- STM32 implements the top **4 bits** of each 8-bit priority register (`0bXXXX_0000`), split via `AIRCR.PRIGROUP` into **Group (preemption)** and **Sub-priority (ordering only)**.
- System exception priorities are in `SCB->SHPR`, not `NVIC->IPR`.
- **SysTick** is a 24-bit core down-counter with $\text{reload} = (f \times t) - 1$, supporting both blocking delays and non-blocking interrupt callbacks.

---

## Check yourself

<details>
<summary>1. What happens when two IRQs with the exact same software priority are both pending at the same time?</summary>

The NVIC breaks the tie using **hardware priority** — the IRQ with the **lower vector table index** (fixed by the silicon vendor) executes first. Neither preempts the other once active.

</details>

<details>
<summary>2. What is the difference between an Exception and an Interrupt?</summary>

An **Exception** originates internally from the MCU core (e.g., HardFault, SVCall, SysTick) and is typically synchronous. An **Interrupt (IRQ)** originates externally from a peripheral (e.g., UART, Timer, GPIO) and arrives asynchronously.

</details>

<details>
<summary>3. Calculate the `STK_LOAD` value for a 1 ms tick when SysTick runs at 16 MHz (AHB/1) vs. 2 MHz (AHB/8).</summary>

- At 16 MHz: $(16{,}000{,}000 \times 0.001) - 1 = 15{,}999$.
- At 2 MHz: $(2{,}000{,}000 \times 0.001) - 1 = 1{,}999$.

</details>

---

## Interview questions

<details>
<summary>1. Explain preemption vs. sub-priority and how many interrupts Cortex-M4 supports.</summary>

Cortex-M4 supports up to **256 vectors**: **16 system exceptions** (`0–15`) plus **240 external peripheral IRQs** (`IRQ0–IRQ239`).

Each IRQ has an 8-bit priority register (STM32 implements the top 4 bits = 16 levels; lower number = higher priority), split by `AIRCR.PRIGROUP` into:
- **Group (Preemption) Priority**: An incoming IRQ with a strictly higher group priority (lower number) **preempts** an active ISR, causing nested execution.
- **Sub-Priority**: **Never causes preemption**. If two IRQs in the same preemption group are pending at the same time, the one with the higher sub-priority (lower number) runs first.

</details>

<details>
<summary>2. Walk through the 7 steps that occur from the moment a peripheral triggers an IRQ until the first line of its ISR executes.</summary>

1. Peripheral asserts its IRQ line (peripheral interrupt enable is set).
2. NVIC checks that the IRQ is enabled (`ISER`).
3. NVIC signals the Cortex-M core.
4. Core automatically stacks `R0–R3, R12, LR, PC, xPSR` and loads `EXC_RETURN` into `LR`.
5. Core reads the IRQ index from the NVIC.
6. Core loads `PC` from `vector_table + index * 4`.
7. Core fetches and executes the first instruction of the ISR.

</details>

<details>
<summary>3. Why is writing a hardcoded priority value like `0xF0` a portability hazard across different Cortex-M MCUs?</summary>

ARM allows vendors to implement between 3 and 8 upper priority bits (STM32 implements 4 bits: `0bXXXX_0000`). On a 4-bit MCU, `0xF0` is the lowest possible priority (`15`), whereas on an 8-bit MCU `0xF0` is priority 240 out of 255 (not the lowest), and on a 3-bit MCU bit 4 is ignored. Always shift by `(8 - __NVIC_PRIO_BITS)` or use CMSIS `NVIC_SetPriority()`.

</details>

<details>
<summary>4. Why is SysTick preferred over a vendor-specific peripheral timer for an RTOS or bare-metal scheduler tick?</summary>

SysTick is built directly into the **ARM Cortex-M core**, so its registers, behavior, and `SysTick_Handler` vector are identical across all Cortex-M silicon vendors (ST, NXP, TI, Nordic). That makes the scheduler/RTOS tick code portable and leaves vendor timers free for PWM, input capture, and motor control.

</details>

---

## Related

- [Section 05 Index](README.md)
- [04 - Build Flow, Linker Script & Startup Code](04-Build-Flow-Linker-Script-and-Startup-Code.md)
- [05 - Callbacks, Async, AAPCS & EXC_RETURN](05-Callbacks-Async-AAPCS-and-EXC_RETURN.md)
- [07 - Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md)
