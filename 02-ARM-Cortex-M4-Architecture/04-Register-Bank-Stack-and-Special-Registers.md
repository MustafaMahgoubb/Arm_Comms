---
tags: [embedded, arm, cortex-m4, registers, stack, assembly, xpsr, control, interrupts]
aliases: [Register Bank, MSP vs PSP, Link Register, Hardware Stacking, xPSR, CONTROL Register]
course: "02 - ARM Cortex-M4 Architecture"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 2, Topics 14–16"
---

# Register Bank, Stack & Special Registers

> [!TIP]
> **TL;DR**: Cortex-M4 provides **13 GPRs (`R0–R12`)**, a banked **Stack Pointer (`R13`: `MSP` or `PSP`)**, **Link Register (`R14`/`LR`)**, **Program Counter (`R15`/`PC`)**, and **32 FPU registers (`S0–S31`)**. On an interrupt, hardware automatically stacks **8 caller-saved registers** and places `EXC_RETURN` in `LR` so ISRs can be plain C functions. Core status and configuration live in **`xPSR`** (`APSR` + `IPSR` + `EPSR`) and **`CONTROL`** (`nPRIV`, `SPSEL`, `FPCA`), accessed via `MRS`/`MSR`.

| Register | Name | Purpose |
|---|---|---|
| `R0–R12` | General Purpose Registers | Working data (`R0–R3` = function arguments / return value) |
| `S0–S31` | FPU Registers (Cortex-M4F) | Single-precision floats (also viewable as 16 × 64-bit `D0–D15`) |
| `R13` (`SP`) | Stack Pointer (`MSP` / `PSP`) | Top of stack — decrements on push (stack grows downward) |
| `R14` (`LR`) | Link Register | Return address for function calls (`BL`), or `EXC_RETURN` in ISRs |
| `R15` (`PC`) | Program Counter | Address of next instruction to fetch |

**Contents**
1. The Cortex-M4 Register Bank & Basic Assembly
2. `PUSH` and `POP` Stack Operations
3. Dual Stack Pointers: `MSP` vs. `PSP`
4. Link Register (`LR`) & Function Calls
5. What Happens Hardware-Side During an Interrupt
6. Special Registers: `xPSR`, `MRS`/`MSR`, and `CONTROL`

---

## Part 1: The Register Bank & Basic Assembly

> [!IMPORTANT]
> **Correction on original notes**: The original notes listed FPU registers as `S0–S12`. In **Cortex-M4F**, there are **32** single-precision 32-bit FPU registers (**`S0–S31`**), which can also be accessed as 16 double-word 64-bit pairs (**`D0–D15`**).

### Example: Add Two 32-bit Numbers from Memory and Store the Result

```asm
MOV  r0, #0x00          ; r0 = 0x00 (destination, #immediate) — r0 acts as a pointer
LDR  r1, [r0]           ; r1 = *(0x00) — load + dereference
MOV  r0, #0x04
LDR  r2, [r0]           ; r2 = *(0x04)
ADD  r3, r1, r2         ; r3 = r1 + r2  (result, operand1, operand2)
MOV  r0, #0x08
STR  r3, [r0]           ; *(0x08) = r3  (source register, [destination address])
```

Equivalent single line of C:

```c
*(uint32_t *)0x08 = *(uint32_t *)0x00 + *(uint32_t *)0x04;
```

> [!IMPORTANT]
> **Correction on original notes**: The original notes wrote `STR [r0], r3`. In ARM assembly syntax, the correct order is **`STR r3, [r0]`** — the **source register** comes first and the bracketed **destination address** comes second (the reverse of `MOV`/`LDR`, where the destination comes first).

---

## Part 2: `PUSH` and `POP`

| Operation | What It Does | Approximate Cost |
|---|---|---|
| **`PUSH`** | `DEC SP` (by 4 per register) + `STR` value into RAM at new `SP` | ~2 clock cycles |
| **`POP`** | `LDR` value from RAM at `SP` + `INC SP` (by 4 per register) | ~2 clock cycles |

```asm
PUSH {r4, lr}   ; SP -= 8 ; store r4 and lr on the stack
; ... body of the function ...
POP  {r4, pc}   ; restore r4 and load saved lr directly into pc (= return)
```

---

## Part 3: Dual Stack Pointers — `MSP` vs. `PSP`

Cortex-M4 has **two physical stack pointer registers** inside the core, but only **one `R13`** is visible at any time:

```
  RAM (SRAM)
  ┌──────────────────────────┐ ◄── high address
  │  OS / main stack         │
  │  (MSP area)        │     │ ◄── MSP ◄── OS / kernel (Handler mode)
  │                    ▼     │
  ├──────────────────────────┤
  │  Task 1 stack      │     │
  │                    ▼     │ ◄── PSP ◄── Application tasks (Thread mode)
  ├──────────────────────────┤
  │  Task 2 stack      │     │
  │                    ▼     │
  ├──────────────────────────┤
  │  free / heap / .data / .bss
  └──────────────────────────┘ ◄── low address

  CONTROL.SPSEL: 0 → MSP,  1 → PSP   (only ONE R13 visible at a time; stack grows down)
```

- **MSP (Main Stack Pointer)**: the default after reset; **always** used by the OS kernel and all exception/interrupt **handlers**.
- **PSP (Process Stack Pointer)**: used by application tasks in an RTOS — each task gets its own separate stack region in RAM.
- Both `MSP` and `PSP` are stored in internal core registers, and **`CONTROL.SPSEL`** selects which one `R13` aliases in Thread mode (`0 → MSP`, `1 → PSP`).
- In a **bare-metal** system (no OS), only **`MSP`** is used for everything.

---

## Part 4: Link Register (`LR`) & Function Calls

When `Func1` calls `Func2`, **`LR` (`R14`)** saves the **return address** (the `PC` value right after the call) so `Func2` knows where to return:

```
  Reset_Handler ──BL──► main() ──BL──► f1() ──BL──► f2()
                        ▲              ▲            │
                        └─── BX LR ────┴── BX LR ───┘

  BL saves the return address in LR (R14) and jumps; BX LR jumps back.
  A non-leaf function that calls another function MUST push LR first (BL overwrites LR).
```

```asm
f2:                     ; leaf function (calls no other function)
    ; ...
    BX   LR             ; return using LR directly (fast, zero stack access)

f1:                     ; non-leaf function
    PUSH {LR}           ; save my return address (BL below will overwrite LR)
    BL   f2             ; LR = address of next instruction, jump to f2
    POP  {PC}           ; pop saved return address directly into PC (= return)

main:
    BL   f1             ; Reset_Handler -> main -> f1 -> f2
```

- Notice why ARM uses `LR` instead of pushing `PC` onto the stack on every call: **leaf functions** (`f2`) return directly via a register (`BX LR`) with **no RAM access** (much faster), and avoid the fragile stack dependency where a mismatched `POP` corrupts the return address.

---

## Part 5: What Happens When an Interrupt Fires?

1. **Finish current instruction**: the hardware completes (or safely interrupts) the currently executing instruction.
2. **Automatic Hardware Stacking**: the hardware automatically pushes **8 registers** onto the active stack:
   - **`R0, R1, R2, R3, R12, LR, PC, xPSR`**
   - *(If the FPU context is active, hardware also stacks `S0–S15` and `FPSCR`.)*
3. **Load `EXC_RETURN`**: hardware writes a special magic value called **`EXC_RETURN`** (e.g., `0xFFFFFFF9`) into `LR` instead of a normal code address.
4. **Vector Fetch & Handler Execution**: hardware reads the ISR address from the **Vector Table**, switches to **Handler mode** (Privileged, `MSP`), and runs the ISR (which is a normal C function).
5. **Interrupt Exit (Unstacking)**: when the ISR finishes and executes `BX LR`, hardware recognizes the **`EXC_RETURN`** magic value, automatically **unstacks (`POP`s)** the 8 saved registers, and resumes interrupted code seamlessly.

> [!IMPORTANT]
> **Correction on original notes**: The original notes stated *"Store all GPR in the RAM"* and *"branch with link (`BL`)"*. More precisely:
> - Hardware saves only the **8 caller-saved registers** (`R0–R3, R12, LR, PC, xPSR`), **not** all GPRs; if the ISR uses `R4–R11`, the C compiler pushes/pops them itself.
> - Entry is **not** a normal `BL` instruction — hardware performs the branch and loads `EXC_RETURN` into `LR`. This hardware stacking/unstacking mechanism is exactly why **Cortex-M ISRs can be written as plain C functions with zero assembly**.

---

## Part 6: Special Registers — `xPSR` & `CONTROL`

### Program Status Register (`xPSR`)

`xPSR` is a single 32-bit register composed of three overlaid views (called `ASFR`, `ISFR`, `ESFR` in the lecture notes; their official ARM names are **`APSR`**, **`IPSR`**, **`EPSR`**):

```
 Bit:  31  30  29  28  27  26..25  24  23..20  19..16  15..10   9   8..0
     ┌───┬───┬───┬───┬───┬───────┬───┬───────┬───────┬───────┬───┬──────────────────┐
     │ N │ Z │ C │ V │ Q │ICI/IT │ T │  res  │  GE   │ICI/IT │res│ Exception number │
     └───┴───┴───┴───┴───┴───────┴───┴───────┴───────┴───────┴───┴──────────────────┘
     ◄──────── APSR ────►         ▲          ◄─APSR─►             ◄────── IPSR ────►
                                 EPSR
```

| Register | Full Name | Contents |
|---|---|---|
| **APSR** | Application PSR | ALU flags: `N` (negative), `Z` (zero), `C` (carry), `V` (overflow), `Q` (saturation), `GE` (DSP). Written by instructions like `CMP`, read by conditional branches (`BEQ`, `BNE`, …). |
| **IPSR** | Interrupt PSR | Current active ISR **Exception number** (`0` in Thread mode). **Read-only** (written by hardware only). |
| **EPSR** | Execution PSR | **`T` bit** (must stay `1` = Thumb state) and `ICI/IT` block state. |

You must be **Privileged** to modify special registers (other than `APSR` flags).

### Accessing Special Registers from C (`MRS` / `MSR`)

Special registers have **no memory address** — you cannot access them via pointers. Instead, ARM provides two dedicated instructions:

- **`MSR <special>, <Rn>`** — *Move to Special Register* (write)
- **`MRS <Rd>, <special>`** — *Move from Special Register* (read: destination first, source second)

```c
uint32_t ctrl;
__asm volatile ("MRS %0, CONTROL" : "=r"(ctrl));   // read CONTROL into ctrl
ctrl |= 1u;                                        // nPRIV = 1 -> unprivileged
__asm volatile ("MSR CONTROL, %0" : : "r"(ctrl));  // write ctrl into CONTROL
__asm volatile ("ISB");                            // flush pipeline so change takes effect

// Cleaner equivalent using CMSIS intrinsics:
__set_CONTROL(__get_CONTROL() | 1u);
```

> [!IMPORTANT]
> **Correction on original notes**: The original notes wrote `MSR ISFR, #0`. Two issues:
> 1. **`MSR` does not accept immediate values** — the value must be loaded into a register first (`MOV r0, #0` followed by `MSR CONTROL, r0`).
> 2. **`IPSR` (`ISFR`) is read-only** — only the CPU hardware writes the active exception number.

### The `CONTROL` Register

```
 Bits:  31 ...................... 3     2        1        0
      ┌─────────────────────────────┬────────┬────────┬────────┐
      │          reserved           │  FPCA  │ SPSEL  │ nPRIV  │
      └─────────────────────────────┴────────┴────────┴────────┘
                                     FPU ctx   0=MSP   0=priv
                                     active    1=PSP   1=unpriv
```

| Bit | Name | Meaning |
|---|---|---|
| **Bit 0** | `nPRIV` | Thread mode privilege: `0` = Privileged, `1` = Unprivileged |
| **Bit 1** | `SPSEL` | Thread mode stack pointer: `0` = `MSP`, `1` = `PSP` |
| **Bit 2** | `FPCA` | Set automatically by hardware when an FPU context is active (so interrupts know to save `S0–S15`/`FPSCR`) |

> [!IMPORTANT]
> **Correction on original notes**: The original notes listed *"Align / Unalign"* as part of `CONTROL`. In reality, `CONTROL` contains **only** `nPRIV`, `SPSEL`, and `FPCA`. The unaligned access trap bit (**`UNALIGN_TRP`**) lives in **`SCB->CCR`** (Configuration and Control Register).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `STR [r0], r3` in ARM assembly | ARM store syntax is **`STR r3, [r0]`** (source first, `[address]` second). |
| Forgetting to `PUSH {LR}` in a non-leaf assembly function | Calling another function with `BL` overwrites `LR`; save `LR` on entry and restore into `PC` on exit (`POP {PC}`). |
| Passing an immediate to `MSR` (e.g., `MSR CONTROL, #1`) | `MSR` only accepts a register operand; load into a GPR first (`MOV r0, #1; MSR CONTROL, r0`), then execute `ISB`. |
| Looking for `UNALIGN_TRP` in `CONTROL` | `CONTROL` only holds `nPRIV`, `SPSEL`, `FPCA`; `UNALIGN_TRP` is in **`SCB->CCR`**. |

---

## Summary

- Cortex-M4 registers: `R0–R12` (GPR), `S0–S31`/`D0–D15` (FPU), `R13` (`SP`: `MSP`/`PSP`), `R14` (`LR`), `R15` (`PC`).
- `MSP` serves the OS and all Handler mode ISRs; `PSP` serves RTOS application tasks (`CONTROL.SPSEL` selects in Thread mode).
- `BL` saves the return address in `LR`; leaf functions return with `BX LR`, non-leaf functions `PUSH {LR}` / `POP {PC}`.
- On an interrupt, hardware stacks 8 registers (`R0–R3, R12, LR, PC, xPSR`), writes `EXC_RETURN` to `LR`, runs the C ISR, and unstacks on `BX LR`.
- `xPSR` combines `APSR`, `IPSR` (read-only), and `EPSR`; `CONTROL` holds `nPRIV`, `SPSEL`, and `FPCA`. Both are accessed via `MRS`/`MSR` (or CMSIS helpers) + `ISB`.

---

## Check yourself

<details>
<summary>1. Which registers are automatically stacked by Cortex-M4 hardware on interrupt entry, and what about `R4–R11`?</summary>

Hardware automatically stacks **8 registers**: `R0, R1, R2, R3, R12, LR, PC, xPSR` (plus `S0–S15` and `FPSCR` if `CONTROL.FPCA = 1`). `R4–R11` are **callee-saved** — the C compiler pushes and pops them only if the ISR actually uses them.

</details>

<details>
<summary>2. Why can a Cortex-M4 ISR be written as an ordinary C `void` function without `__attribute__((interrupt))` or assembly wrappers?</summary>

Because the Cortex-M4 hardware stacks all AAPCS caller-saved registers (`R0–R3, R12, LR, PC, xPSR`) on entry and writes the special **`EXC_RETURN`** value into `LR`. When the C function finishes with a normal `BX LR`, hardware detects `EXC_RETURN` and automatically unstacks those registers.

</details>

<details>
<summary>3. Why should you execute an `ISB` instruction right after `MSR CONTROL, r0`?</summary>

`ISB` (Instruction Synchronization Barrier) flushes the processor pipeline so that subsequent instructions are fetched and executed under the **new** `CONTROL` setting (e.g., new privilege level or stack pointer).

</details>

---

## Interview questions

<details>
<summary>1. Why does Cortex-M4 provide two stack pointers (`MSP` and `PSP`), and how does an RTOS use them?</summary>

Separating **`MSP`** (used by the kernel and all ISRs in Handler mode) from **`PSP`** (used by application tasks in Thread mode) prevents a task's stack overflow from corrupting the kernel/interrupt stack, simplifies context switching (the scheduler only swaps `PSP` between tasks), and avoids reserving ISR stack headroom inside every single task's stack.

</details>

<details>
<summary>2. Explain what `EXC_RETURN` is and why it is placed in `LR` upon exception entry.</summary>

`EXC_RETURN` is a special `0xFFFF_FFFx` pattern (not a valid code address) placed in `LR` by hardware on exception entry. It encodes whether to return to Thread or Handler mode, whether to restore `MSP` or `PSP`, and whether an FPU frame was stacked. When the ISR executes `BX LR`, hardware intercepts `EXC_RETURN` and performs automatic unstacking and mode restoration.

</details>

<details>
<summary>3. What is the difference between a leaf function and a non-leaf function in ARM assembly?</summary>

A **leaf function** calls no other functions, so `LR` is never overwritten — it can return directly with `BX LR` without touching RAM. A **non-leaf function** calls another function with `BL` (which overwrites `LR`), so it must `PUSH {LR}` in its prologue and restore it via `POP {PC}` in its epilogue.

</details>

<details>
<summary>4. How do `APSR`, `IPSR`, and `EPSR` relate to `xPSR`, and which one can unprivileged code modify?</summary>

All three are bit-field views of the single 32-bit **`xPSR`** register: `APSR` holds ALU condition flags (`N, Z, C, V, Q, GE`), `IPSR` holds the active exception number (read-only), and `EPSR` holds execution state (`T` bit, `IT` state). Unprivileged code can modify **`APSR`** flags (implicitly via ALU instructions or explicitly), but cannot modify `IPSR` or `EPSR`.

</details>

---

## Related

- [Section 02 Index](README.md)
- [03 - Processor States, Modes & Instruction Sets](03-Processor-States-Modes-and-Instruction-Sets.md)
- [05 - Compiler Local Variables & Bit-Banding](05-Compiler-Local-Variables-and-Bit-Banding.md)
- [06 - Debugging & STM32F401CC Documents](06-Debugging-and-STM32F401CC-Documents.md)
