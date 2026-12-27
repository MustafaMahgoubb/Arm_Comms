---
tags: [embedded, interview, c, memory, startup, cortex-m, interrupts, nvic]
aliases: [Embedded C Interview Questions, ARM Cortex-M Interview Questions]
course: "11 - Interview Questions"
source: "Embedded_Systems_OS_FreeRTOS_ARM.pdf — Parts 7 & 8 (Q48–Q68)"
---

# Embedded C, Memory & ARM Cortex-M Questions

[← Section 11: Interview Questions](README.md)

> [!TIP]
> Answer each question out loud before opening `<details>` to verify your understanding.

---

## Embedded C / Memory / Startup (Q48–Q58)

### Q48. Where are global, static, local and const variables stored?

<details>
<summary>Show answer</summary>

- **Initialized global** → `.data` (in RAM, with initial values stored in Flash and copied at startup)
- **Uninitialized global** → `.bss` (zero-initialized RAM)
- **Global `const`** → `.rodata` (in Flash)
- **Local variable** → **stack**
- **`static` local** → `.data` (if initialized) or `.bss` (if uninitialized)
- **Dynamic allocation** → **heap**

</details>

### Q49. What does the startup code do?

<details>
<summary>Show answer</summary>

1. Initializes `SP` (loaded automatically from entry `[0]` of the vector table) and enters `Reset_Handler`.
2. Zeroes the `.bss` section.
3. Copies `.data` initial values from Flash to RAM.
4. Initializes the system clock and `VTOR`.
5. Calls `main()`.

</details>

### Q50. What does `volatile` do?

<details>
<summary>Show answer</summary>

It prevents the compiler from caching a variable in a CPU register or optimizing away reads/writes to it. It is essential for **hardware registers**, **flags modified in ISRs**, and **memory shared between threads**.

</details>

### Q51. What does `static` mean in C?

<details>
<summary>Show answer</summary>

- On a **global variable or function**: restricts visibility to the current translation unit (**internal linkage** — file-private).
- On a **local variable**: preserves its value across function calls (**program lifetime** instead of automatic stack lifetime).

</details>

### Q52. What does `const` do and where does a `const` global live?

<details>
<summary>Show answer</summary>

`const` prevents modification at **compile time**. A `const` global variable is placed in `.rodata` (**Flash**), so attempting to write to it through a cast pointer triggers a **Hard Fault**.

</details>

### Q53. What is a linker script?

<details>
<summary>Show answer</summary>

A file that defines the target's **memory regions** (origin and length), specifies where each section (`.text`, `.rodata`, `.data`, `.bss`, etc.) is placed, sets alignment and the **entry point**, and exports symbols such as `_sidata`, `_sdata`, and `_ebss` for the startup code.

</details>

### Q54. What is the difference between compile, assemble and link?

<details>
<summary>Show answer</summary>

1. **Preprocess**: Expands macros and `#include` directives.
2. **Compile**: Translates C source into assembly.
3. **Assemble**: Translates assembly into relocatable object files (`.o`).
4. **Link**: Combines object files and libraries, resolves symbols, and assigns final memory addresses → produces `.elf` → converted to `.hex` / `.bin`.

</details>

### Q55. What is a function pointer / callback and why is it used?

<details>
<summary>Show answer</summary>

A **function pointer** is a variable storing the address of a function. A **callback** lets a lower layer invoke/notify a higher layer without creating a direct compile-time dependency on it — forming the foundation of **asynchronous APIs**.

</details>

### Q56. Synchronous vs asynchronous function?

<details>
<summary>Show answer</summary>

- **Synchronous**: **Blocks** and returns only after the operation has completed.
- **Asynchronous**: Returns **immediately** while the work continues in the background, notifying completion via a **callback** or **flag**.

</details>

### Q57. What causes a Hard Fault and how to debug it?

<details>
<summary>Show answer</summary>

- **Common causes**: Invalid memory access, unaligned access (if trapped), divide-by-zero (if enabled), bad function pointer / invalid instruction, or stack corruption.
- **How to debug**: Inspect the **stacked registers** (`PC`, `LR`) and the fault status/address registers (`CFSR`, `HFSR`, `MMFAR`, `BFAR`) in the debugger to pinpoint the faulting instruction and address.

</details>

### Q58. What is a bootloader?

<details>
<summary>Show answer</summary>

A small program that runs first on reset, verifies the main application image, optionally updates it over a communication interface (`UART`, `CAN`, etc.), and then sets `VTOR` and `SP` before jumping to the application.

</details>

---

## ARM Cortex-M / Interrupts (Q59–Q68)

### Q59. Which registers are automatically stacked on interrupt entry?

<details>
<summary>Show answer</summary>

Hardware automatically stacks **8 words**: `R0–R3, R12, LR, PC, xPSR`. Saving `R4–R11` is the responsibility of the callee or the OS.

</details>

### Q60. What is `EXC_RETURN`?

<details>
<summary>Show answer</summary>

A special magic value placed in `LR` on exception entry (e.g., `0xFFFFFFF1`, `0xFFFFFFF9`, `0xFFFFFFFD`) that encodes the **mode** and **stack pointer** (`MSP` vs `PSP`) to return to. Loading `EXC_RETURN` into `PC` triggers hardware **unstacking** and exception return.

</details>

### Q61. Explain NVIC priority grouping.

<details>
<summary>Show answer</summary>

The NVIC priority byte is split into **preempt priority** (determines whether an interrupt can preempt another active ISR) and **sub-priority** (determines ordering among pending interrupts with the same preempt priority). STM32 implements **4 bits** (16 levels); a **lower number means higher priority**.

</details>

### Q62. What is interrupt latency and how do you reduce it?

<details>
<summary>Show answer</summary>

**Interrupt latency** is the time from the hardware event occurring until the first instruction of the ISR executes.

**How to reduce it**: Keep ISRs short, avoid disabling interrupts for long periods, configure NVIC priorities properly, avoid heavy processing inside ISRs, and leverage hardware **tail-chaining**.

</details>

### Q63. What are tail-chaining and late arrival?

<details>
<summary>Show answer</summary>

- **Tail-chaining**: If another interrupt is pending when the current ISR finishes, the hardware skips unstacking and re-stacking and jumps directly to the next ISR (much faster).
- **Late arrival**: If a higher-priority interrupt arrives while the CPU is still stacking context for a lower-priority interrupt, the higher-priority ISR executes first.

</details>

### Q64. Difference between an interrupt and an exception?

<details>
<summary>Show answer</summary>

- **Exception**: Originates **inside the core** (faults, `SVC`, `SysTick`) — typically synchronous.
- **Interrupt**: Originates from an **external peripheral** — asynchronous.

</details>

### Q65. What is the vector table?

<details>
<summary>Show answer</summary>

An array of 32-bit addresses in memory: entry `[0]` holds the **initial `MSP`**, entry `[1]` holds the **Reset handler**, followed by core exceptions and peripheral IRQs (up to 256 total). On exception/IRQ `n`, the processor fetches the handler address from `VTOR + 4 * n` and branches to it.

</details>

### Q66. Privileged vs unprivileged mode and Handler vs Thread mode?

<details>
<summary>Show answer</summary>

- **Handler mode**: Used when executing exceptions/ISRs (**always privileged**).
- **Thread mode**: Used for normal execution (can be **privileged** or **unprivileged** depending on `CONTROL.nPRIV`).
- An OS runs user tasks in **unprivileged Thread mode** and transitions back to privileged mode via **`SVC`**.

</details>

### Q67. What is SysTick?

<details>
<summary>Show answer</summary>

A **24-bit down-counter** integrated inside the Cortex-M core, used to generate periodic ticks for an OS.

$$\text{reload} = f \times t - 1$$

</details>

### Q68. What is AAPCS?

<details>
<summary>Show answer</summary>

The **ARM Architecture Procedure Call Standard** — the function calling convention:
- Arguments passed in `R0–R3`
- Return value in `R0` (and `R1` for 64-bit)
- `R4–R11` are **callee-saved**
- The stack must be **8-byte aligned** at public interfaces

</details>

---

[← Previous: FreeRTOS & Zephyr Questions](02-FreeRTOS-and-Zephyr-Questions.md) | [Next: Peripherals, Automotive & Design Questions →](04-Peripherals-Automotive-and-Design-Questions.md)
