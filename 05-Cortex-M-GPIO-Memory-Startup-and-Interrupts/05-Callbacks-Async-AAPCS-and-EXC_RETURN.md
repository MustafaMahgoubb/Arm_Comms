---
tags: [embedded, embedded/cortex-m, callbacks, async, aapcs, exc-return, registers]
aliases: [Callback Functions, Asynchronous Functions, AAPCS, EXC_RETURN, Caller-Saved vs Callee-Saved]
course: "05 - Cortex-M: GPIO, Memory, Startup & Interrupts"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 3, Topics 8–9"
---

# Callbacks, Async, AAPCS & EXC_RETURN

> [!TIP]
> **TL;DR**: **Callbacks** (via function pointers) let a lower layer (HAL) notify a higher layer (APP) asynchronously when background work finishes — with zero upward compile-time dependency. At the CPU level, **AAPCS** defines register conventions (`R0–R3` for args, `R0`/`R0–R1` for return, `R0–R3, R12, LR, PC, xPSR` caller-saved / auto-stacked on exceptions, `R4–R11` callee-saved), and **`EXC_RETURN`** (`0xFFFFFFF1`/`F9`/`FD`) tells Cortex-M hardware how to unstack and which mode/stack to return to when exiting an ISR.

**Contents**
1. Function Pointers in C
2. Synchronous vs. Asynchronous Functions & Callback Registration
3. AAPCS (ARM Architecture Procedure Call Standard)
4. `EXC_RETURN` Values & ISR Unstacking

---

## Part 1: Function Pointers in C

A function pointer stores the **address of the first instruction** of a function in `.text`:

```c
typedef void (*Func_t)(void);
typedef u32  (*Func_cbf_t)(u32);

Func_cbf_t func2 = INC;   /* Address of the first instruction of INC */
u32 r = func2(5);         /* Indirect call through the function pointer */
```

---

## Part 2: Synchronous vs. Asynchronous Functions & Callbacks

| Property | Synchronous | Asynchronous |
|---|---|---|
| **When it returns** | Only **after** the work finishes (**blocking**) | **Immediately**; the work continues in the background (e.g., ISR / DMA / runnable) |
| **How result is delivered** | Through the function's **return value** | Notifies the caller via a **callback function** when complete |

### HAL-to-APP Callback Registration Pattern

```
  ┌─────────────────────────┐
  │          APP            │
  │  1. LED_registerNotify( │──── registers function pointer ────┐
  │       App_OnDone);      │                                    │
  │                         │                                    ▼
  │  3. App_OnDone() runs ◄─┼──── 2. HAL invokes Notify() ────┌───────────────────┐
  └─────────────────────────┘         when job finishes       │        HAL        │
                                                              │ static Notify ptr │
                                                              └───────────────────┘
```

```c
/* Inside HAL */
static Func_t Notify = NULL;

void LED_registerNotify(Func_t func) {
    Notify = func;            /* APP passes its callback pointer down to HAL */
}

/* Later, when the background job finishes: */
if (Notify != NULL) {
    Notify();                 /* HAL calls back up into APP without #including APP */
}
```

> [!TIP]
> **Key Takeaway**: A **callback** allows a lower layer (**HAL**) to invoke a function in a higher layer (**APP**) **without creating a compile-time dependency** on the upper layer.

---

## Part 3: AAPCS (ARM Architecture Procedure Call Standard)

**AAPCS** is the ABI contract governing how C functions and ISRs pass arguments, return values, and preserve CPU registers on ARM:

| Category | AAPCS Rule |
|---|---|
| **Arguments** | First 4 arguments go in **`R0–R3`**; any additional arguments are passed on the **stack**. |
| **Return value** | 32-bit (`u32`) → **`R0`**; 64-bit (`u64`) → **`R0, R1`**; larger structs → **stack** (hidden pointer). |
| **Caller-saved (scratch)** | **`R0–R3, R12, LR, PC`** (and **`xPSR`**) — the caller must save them if needed across a call. During an **exception**, Cortex-M hardware stacks all 8 registers automatically. |
| **Callee-saved** | **`R4–R11`** — if the called function uses any of these, it must save them on entry and restore them before returning. |

- Only registers **actually used** by a function need to be saved/restored.
- `PC` is saved so execution resumes at the exact interrupted instruction when the exception finishes.

> [!NOTE]
> **Hardware Stacking Speed**: On Cortex-M4, automatic exception stacking pushes all 8 caller-saved words (`R0–R3, R12, LR, PC, xPSR` = 32 bytes) completely in hardware with zero software prologue (allowing ISRs to be written as plain C functions). Note that pushing 8 words over the bus takes ~12 clock cycles (not literally 1 bus cycle), reduced further by tail-chaining and late-arrival optimizations.

---

## Part 4: `EXC_RETURN` Values & ISR Unstacking

When an interrupt/exception fires, Cortex-M hardware saves the caller-saved frame onto the active stack and loads a special magic sentinel value called **`EXC_RETURN`** into **`LR`**. When the ISR finishes and executes `BX LR` (or `POP {..., PC}`), the CPU recognizes the `EXC_RETURN` value in `PC` and triggers **hardware unstacking**, restoring the exact processor mode and stack pointer:

| `LR` (`EXC_RETURN`) Value | Return Mode | Stack Used for Unstacking | With FPU Extended Frame |
|---|---|---|---|
| `0xFFFFFFF1` | **Handler mode** (returning to a preempted ISR) | **MSP** | `0xFFFFFFE1` |
| `0xFFFFFFF9` | **Thread mode** (returning to normal app code) | **MSP** | `0xFFFFFFE9` |
| `0xFFFFFFFD` | **Thread mode** (returning to an RTOS task) | **PSP** | `0xFFFFFFED` |

> [!IMPORTANT]
> **Debugging Tip**: Inspecting `LR` inside an active ISR or HardFault handler immediately tells you **where the CPU came from** (`Handler` vs. `Thread` mode) and **which stack** (`MSP` vs. `PSP`) holds the stacked `PC` and registers of the faulting code.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Invoking a callback pointer without checking `if (Notify != NULL)` | Calling a `NULL` function pointer jumps to `0x0000_0000` and triggers a **UsageFault/HardFault**; always guard with a `NULL` check. |
| Running long/blocking work inside an ISR callback | Remember that if a driver invokes your callback from an ISR, the callback runs in **Handler mode**; keep it short or just set a flag/state. |
| Looking on `MSP` for a fault frame when `LR == 0xFFFFFFFD` | `0xFFFFFFFD` means the faulting thread was using **`PSP`**, so read the stacked registers from `PSP`, not `MSP`. |

---

## Summary

- **Function pointers** store the entry address of a function and enable **asynchronous callbacks**.
- **Synchronous** functions block and return a value; **asynchronous** functions return immediately and notify via callback.
- Callbacks decouple **HAL** from **APP** (no upward `#include`).
- **AAPCS**: `R0–R3` args, `R0`/`R0–R1` return, `R0–R3, R12, LR, PC, xPSR` caller-saved (auto-stacked on exceptions), `R4–R11` callee-saved.
- **`EXC_RETURN`** (`0xFFFFFFF1` Handler/MSP, `0xFFFFFFF9` Thread/MSP, `0xFFFFFFFD` Thread/PSP; `E1/E9/ED` with FPU) tells hardware how to unstack on ISR exit.

---

## Check yourself

<details>
<summary>1. Why do callbacks preserve layered architecture between HAL and APP?</summary>

Without callbacks, HAL would have to `#include` an APP header and hard-code a call to an APP function, creating a forbidden upward dependency. With a callback, APP passes a function pointer down to HAL at init time; HAL simply calls through that pointer when done, staying completely independent of APP.

</details>

<details>
<summary>2. Under AAPCS, where are the 1st through 5th arguments of a C function passed?</summary>

Arguments 1 through 4 are passed in registers **`R0`, `R1`, `R2`, `R3`**. The 5th argument (and any further arguments) is pushed onto the **stack**.

</details>

<details>
<summary>3. While debugging a HardFault, you see `LR = 0xFFFFFFFD`. What does that tell you?</summary>

Bit pattern `0xFFFFFFFD` means the fault occurred in **Thread mode** while using the **Process Stack Pointer (`PSP`)** (with no FPU extended frame). To find the faulting `PC`, inspect the 8-word exception frame at `PSP`.

</details>

---

## Interview questions

<details>
<summary>1. What does `EXC_RETURN` mean? Which registers are stacked automatically on Cortex-M?</summary>

**`EXC_RETURN`** is a special 32-bit sentinel loaded by Cortex-M hardware into `LR` upon entering an exception/ISR (`0xFFFFFFF1` = Handler/MSP, `0xFFFFFFF9` = Thread/MSP, `0xFFFFFFFD` = Thread/PSP, or `0xFFFFFFE1/E9/ED` when FPU context is saved). When the ISR returns by loading `EXC_RETURN` into `PC`, the hardware detects it and automatically unstacks the saved context and switches back to the right mode and stack pointer.

The **8 registers stacked automatically** by Cortex-M hardware on exception entry are: **`R0`, `R1`, `R2`, `R3`, `R12`, `LR`, `PC`, and `xPSR`** (matching the AAPCS caller-saved set).

</details>

<details>
<summary>2. Why can an ARM Cortex-M ISR be written as a normal C function (`void SysTick_Handler(void)`) without special `__interrupt` compiler attributes?</summary>

Because the Cortex-M hardware automatically pushes and pops the exact **AAPCS caller-saved register set** (`R0–R3, R12, LR, PC, xPSR`) on exception entry/exit, and the C compiler already preserves callee-saved registers (`R4–R11`) per AAPCS. Thus any standard `void fn(void)` C function is natively ABI-compatible with hardware interrupts.

</details>

<details>
<summary>3. Compare synchronous vs. asynchronous driver APIs in an embedded system.</summary>

A **synchronous** API blocks the CPU (busy-waiting or polling) until the hardware operation completes and returns the result directly — simple, but wastes CPU cycles and ruins real-time responsiveness. An **asynchronous** API kicks off the hardware/state-machine operation, returns immediately so the CPU can run other work, and invokes a registered **callback** once the operation finishes.

</details>

<details>
<summary>4. What happens if a C function modifies `R5` without saving it first?</summary>

`R5` is a **callee-saved** register (`R4–R11`) under AAPCS. Failing to preserve and restore it corrupts the caller's local variables or loop counters after the function returns. (The C compiler handles this automatically; hand-written assembly must explicitly `PUSH {R5}` and `POP {R5}`.)

</details>

---

## Related

- [Section 05 Index](README.md)
- [02 - Layered Architecture: MCAL, HAL & AUTOSAR](02-Layered-Architecture-MCAL-HAL-AUTOSAR.md)
- [06 - Interrupts, NVIC & SysTick Timer](06-Interrupts-NVIC-and-SysTick-Timer.md)
- [07 - Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md)
