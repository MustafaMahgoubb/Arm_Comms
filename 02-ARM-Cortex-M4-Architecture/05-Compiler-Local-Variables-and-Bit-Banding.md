---
tags: [embedded, arm, cortex-m4, compiler, stack-frame, bit-banding, atomic]
aliases: [Compiler Local Variables, Stack Frame, Bit-Banding, Bit Alias, Atomic Access]
course: "02 - ARM Cortex-M4 Architecture"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 2, Topics 17–18"
---

# Compiler Local Variables & Bit-Banding

> [!TIP]
> **TL;DR**: Because a function can be called from anywhere (or recursively), the compiler maps **local variables to `SP`-relative offsets** (`SUB sp` on entry, `ADD sp` on exit) rather than fixed RAM addresses. For race-free single-bit manipulation, Cortex-M4 **bit-banding** maps each bit in a 1 MB SRAM or Peripheral region to a 32-bit word in a 32 MB alias region (`alias_base + (byte_offset * 32) + (bit * 4)`), turning a 3-instruction Read-Modify-Write into **one atomic store**.

| Region | Bit-Band Region (1 MB) | Alias Region (32 MB) | Alias Base |
|---|---|---|---|
| **SRAM** | `0x2000_0000` – `0x200F_FFFF` | `0x2200_0000` – `0x23FF_FFFF` | `0x2200_0000` |
| **Peripheral** | `0x4000_0000` – `0x400F_FFFF` | `0x4200_0000` – `0x43FF_FFFF` | `0x4200_0000` |

**Contents**
1. How the Compiler Allocates Local Variables (`SP`-Relative)
2. The Problem Bit-Banding Solves (Read-Modify-Write Race Condition)
3. How Bit-Banding Works & The Alias Address Formula
4. Bit-Banding in C (Macros & Examples)
5. Portability & STM32 `BSRR` Alternative

---

## Part 1: How the Compiler Allocates Local Variables

When the compiler stores **local variables**, it cannot assign them fixed RAM addresses — a function may be called from different call sites, at different depths, or even recursively. Instead, the compiler maps every local variable relative to the **Stack Pointer (`SP`)**:

| Local Variable | Stack Offset |
|---|---|
| `x` | `SP + 0` |
| `y` | `SP + 4` |
| `z` | `SP + 8` |

- All compiler-generated assembly accesses locals via **`SP`-relative addressing** *(shown conceptually as `SP-1`, `SP-2` in the lecture notes)*.
- Because offsets are relative to `SP`, the function can execute at any point during runtime: each call reserves space on the stack (decrementing `SP`) and frees it on return (incrementing `SP`).
- This is the exact mechanism that makes **recursion** possible and explains why local variables *"die"* as soon as the function returns.

```c
void f(void) {
    uint32_t x, y, z;   // compiler: SUB sp, sp, #12   (reserve 12 bytes)
    x = 5;              // compiler: MOV r0, #5 ; STR r0, [sp, #0]
    // ...
}                       // compiler: ADD sp, sp, #12   (free 12 bytes)
```

> [!WARNING]
> **Watch Out — Stack Overflow**: Declaring a large local array (e.g., `uint8_t buf[8000];`) inside a function can silently overflow the stack and overwrite adjacent `.bss`/`.data` or heap memory **without any compiler or runtime error**. Configuring the **MPU** as a stack guard can catch this immediately.

---

## Part 2: The Problem Bit-Banding Solves

In ordinary C, setting a single bit (`x |= 1;`) compiles into **3 instructions** (~3 clock cycles):

1. **Read** the word from memory into a register (`LDR`)
2. **Modify** the bit (`ORR`)
3. **Write** the word back to memory (`STR`)

If an **interrupt** fires between the Read and the Write and modifies another bit of the same variable, the interrupted code's final Write **overwrites and destroys the ISR's update** — a classic **race condition**.

What we want is **atomic access**: setting or clearing a single bit in **1 instruction / 1 clock cycle**. That is what ARM **Bit Alias (Bit-Banding)** provides.

---

## Part 3: How Bit-Banding Works & The Formula

ARM maps every single **bit** inside a **1 MB bit-band region** to its own dedicated **32-bit word** inside a **32 MB alias region**. Writing `0` or `1` to that alias word makes the hardware atomically clear or set **only that single original bit** in one store instruction.

```
  SRAM bit-band region                      Alias region (1 bit → 1 word)
  byte @ 0x2000_0000
  ┌───┬───┬───┬───┬───┬───┬───┬───┐
  │ 7 │ 6 │ 5 │ 4 │ 3 │ 2 │ 1 │ 0 │────► 0x2200_0000  ← bit 0
  └───┴───┴───┴───┴───┴─┬─┴─┬─┴───┘      0x2200_0004  ← bit 1
                        │   └──────────► 0x2200_0004
                        └──────────────► 0x2200_0008  ← bit 2
                                         ...
                                         0x2200_001C  ← bit 7

  Writing 1 to word 0x2200_0008 sets bit 2 in ONE store instruction (atomic)
```

> [!NOTE]
> The alias addresses are **virtual/shadow addresses** decoded by the bus hardware — they do **not** consume 32 MB of real physical SRAM!

### Bit-Band & Alias Memory Regions

| Space | Bit-Band Region (Original) | Alias Region |
|---|---|---|
| **SRAM** | `0x2000_0000` – `0x200F_FFFF` (`1 MB`) | `0x2200_0000` – `0x23FF_FFFF` (`32 MB`) |
| **Peripheral** | `0x4000_0000` – `0x400F_FFFF` (`1 MB`) | `0x4200_0000` – `0x43FF_FFFF` (`32 MB`) |

### The Bit-Band Address Formula

$$\text{alias\_address} = \text{alias\_base} + (\text{byte\_offset} \times 32) + (\text{bit\_number} \times 4)$$

- `byte_offset` = `byte_address - bit_band_region_base`
- `× 32` because each byte has `8 bits × 4 bytes per alias word = 32 bytes`
- `× 4` because each bit occupies a 4-byte (32-bit) alias word

**Worked Example** — find the alias address for **bit 2** of the byte at `0x2000_0300`:

```
alias_address = 0x2200_0000 + (0x300 × 32) + (2 × 4)
              = 0x2200_0000 + 0x6000 + 0x8
              = 0x2200_6008
```

> [!IMPORTANT]
> **Correction on original notes**: The original notes listed the SRAM alias region as `0x2004_0000 – 0x208F_FFFF` with base `0x2004_0000`. The actual Cortex-M4 addresses are:
> - SRAM bit-band: **`0x2000_0000 – 0x200F_FFFF`** → SRAM alias: **`0x2200_0000 – 0x23FF_FFFF`** (base **`0x2200_0000`**)
> - Peripheral bit-band: **`0x4000_0000 – 0x400F_FFFF`** → Peripheral alias: **`0x4200_0000 – 0x43FF_FFFF`** (base **`0x4200_0000`**)

---

## Part 4: Bit-Banding in C

```c
#define BITBAND_SRAM(addr, bit) (*(volatile uint32_t *)(0x22000000u + \
    (((uint32_t)(addr) - 0x20000000u) * 32u) + ((uint32_t)(bit) * 4u)))

#define BITBAND_PERI(addr, bit) (*(volatile uint32_t *)(0x42000000u + \
    (((uint32_t)(addr) - 0x40000000u) * 32u) + ((uint32_t)(bit) * 4u)))

// Example 1: Atomic flag in SRAM
volatile uint32_t *ptr = &BITBAND_SRAM(&flags, 2);
*ptr = 1;   // set bit 2 of 'flags' -> ONE store instruction
*ptr = 0;   // reset bit 2

// Example 2: Atomic GPIO pin write
#define GPIOA_ODR 0x40020014u
BITBAND_PERI(GPIOA_ODR, 5) = 1;   // set PA5 high, atomically
```

### Common Use Cases

- **Bit-banging**: implementing a simple serial protocol manually by setting/resetting/toggling a GPIO pin quickly and deterministically.
- **Shared flags** between `main()` and an **ISR** without disabling interrupts.

---

## Part 5: Portability & STM32 `BSRR` Alternative

> [!WARNING]
> **Watch Out — Portability**: Bit-banding is **optional** on Cortex-M4 (left to the silicon vendor — **STM32F401 supports it**), and it was **removed completely** on **Cortex-M7** and **Cortex-M33**. For STM32 GPIO pins, ST also provides the hardware **`BSRR`** (Bit Set/Reset Register), which achieves atomic single-write set/reset across *all* STM32 families without bit-banding.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Allocating multi-kilobyte buffers as local variables on the stack | Use `static`/global buffers (in `.bss`) or keep stack buffers small; protect the stack boundary with the **MPU**. |
| Forgetting `volatile` in `BITBAND_SRAM` / `BITBAND_PERI` macros | Without `volatile`, the compiler can cache or optimize away repeated bit writes/reads. |
| Using `0x2004_0000` as the SRAM alias base | Always use **`0x2200_0000`** for SRAM and **`0x4200_0000`** for Peripherals. |
| Relying on bit-banding when porting code to Cortex-M7 or Cortex-M33 | Use STM32's **`BSRR`** for GPIO or `LDREX`/`STREX` (or brief interrupt masking) for portable atomic SRAM updates. |

---

## Summary

- Compilers allocate local variables at **`SP`-relative offsets** (`SUB sp` / `ADD sp`), enabling reentrancy and recursion; oversized local arrays risk silent **stack overflow**.
- Standard `x |= 1;` is a 3-instruction **Read-Modify-Write** vulnerable to ISR race conditions.
- **Bit-banding** maps each bit in a 1 MB region (`0x2000_0000` SRAM / `0x4000_0000` Peri) to a 32-bit word in a 32 MB virtual alias (`0x2200_0000` / `0x4200_0000`): `alias_base + (byte_offset * 32) + (bit * 4)`.
- Supported on **STM32F401**, absent on **Cortex-M7 / M33** (use GPIO **`BSRR`** for portable atomic pin writes).

---

## Check yourself

<details>
<summary>1. Why does the compiler reference local variables via `SP + offset` instead of fixed SRAM addresses?</summary>

Because a function can be called from different call chains or recursively — each active invocation needs its own independent stack frame. Adjusting `SP` on entry (`SUB sp`) and exit (`ADD sp`) gives every call its own isolated local storage.

</details>

<details>
<summary>2. Compute the bit-band alias address for bit 5 of `GPIOA_ODR` (`0x4002_0014`).</summary>

- `alias_base` = `0x4200_0000`
- `byte_offset` = `0x4002_0014 - 0x4000_0000` = `0x2_0014`
- `byte_offset * 32` = `0x2_0014 << 5` = `0x40_0280`
- `bit * 4` = `5 * 4` = `0x14`
- Result = `0x4200_0000 + 0x40_0280 + 0x14` = **`0x4240_0294`**.

</details>

<details>
<summary>3. Does the 32 MB SRAM bit-band alias region require 32 MB of physical RAM on the STM32F401?</summary>

No. The alias addresses are **virtual/shadow addresses** decoded by the bus hardware. Writing to an alias word simply performs an atomic hardware read-modify-write on the corresponding bit in the existing physical SRAM (64 KB on STM32F401CC).

</details>

---

## Interview questions

<details>
<summary>1. Explain how an interrupt can corrupt a shared variable during `flags |= (1 << 2);`, and list two ways to prevent it on Cortex-M4.</summary>

`flags |= (1 << 2)` executes as **Read (`LDR`) → Modify (`ORR`) → Write (`STR`)**. If an ISR preempts between `LDR` and `STR` and sets bit 3, `main()`'s subsequent `STR` writes back its stale copy, wiping out bit 3. Prevention:
1. **Bit-banding** (atomic single-store write to the bit's alias word).
2. **Disable interrupts briefly** (critical section via `CPSID I` / `CPSIE I`) or use **`LDREX`/`STREX`** exclusive access instructions.

</details>

<details>
<summary>2. Why can a large local array cause a silent bug on an MCU, and how do you detect or prevent it?</summary>

Because MCU stacks have no virtual memory / OS guard page by default, decrementing `SP` past the stack boundary silently overwrites `.bss`, `.data`, or heap variables. Prevent/detect it by avoiding large stack allocations (`static`/global instead), sizing the stack in the linker script, using stack-painting watermarks, or placing a **no-access MPU guard region** at the bottom of the stack.

</details>

<details>
<summary>3. Why did ARM drop bit-banding in Cortex-M7 and Cortex-M33?</summary>

Bit-banding complicates cache coherency (Cortex-M7 introduces L1 data cache, where aliasing the same physical bit at two addresses creates cache-aliasing hazards) and TrustZone security boundaries (Cortex-M33). Modern STM32 peripherals provide hardware atomic registers (like GPIO `BSRR`), and `LDREX`/`STREX` handle atomic SRAM operations cleanly.

</details>

<details>
<summary>4. What is the difference between bit-banding and bit-banging?</summary>

- **Bit-banding** is a **hardware memory-mapping feature** in Cortex-M3/M4 that maps single bits to 32-bit alias words for atomic access.
- **Bit-banging** is a **software technique** that emulates a communication protocol (like UART, SPI, or I2C) by toggling GPIO pins directly in code instead of using a dedicated hardware peripheral. Bit-banding can be used *to make* bit-banging faster and race-free.

</details>

---

## Related

- [Section 02 Index](README.md)
- [02 - ARM Memory Map, Alignment & Endianness](02-ARM-Memory-Map-Alignment-and-Endianness.md)
- [04 - Register Bank, Stack & Special Registers](04-Register-Bank-Stack-and-Special-Registers.md)
- [01 - ARM History, Profiles & Cortex-M4 Internals](01-ARM-History-Profiles-and-Cortex-M4-Internals.md)
