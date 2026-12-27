---
tags: [embedded, embedded/cortex-m, memory-sections, symbol-table, volatile, optimization, compiler]
aliases: [Memory Sections, Symbol Table, Volatile, Register Keyword, Optimization Levels, .bss, .data, .rodata]
course: "05 - Cortex-M: GPIO, Memory, Startup & Interrupts"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 3, Topics 4–5"
---

# Memory Sections, Volatile & Optimization

> [!TIP]
> **TL;DR**: In an embedded MCU, **Flash** stores `.vector`, `.text`, `.rodata`, and `.data` initial values (LMA); **RAM** holds `.data` (VMA), `.bss`, Heap, and Stack. Before `main()` runs, startup code copies `.data` from Flash to RAM and zeroes `.bss`. At compile time, **`volatile`** prevents the optimizer from caching hardware registers or ISR-modified flags in CPU registers.

**Contents**
1. Flash vs. RAM Memory Sections
2. Variable Placement by Storage Class
3. The Symbol Table & `static` vs. `extern` Linker Errors
4. The `register` Keyword
5. The `volatile` Keyword
6. Compiler Optimization Levels (`-O0` to `-O3`) & Exception Register Dumping

---

## Part 1: Flash vs. RAM Memory Sections

```
        Flash (Non-Volatile)                         RAM (Volatile)
  ┌──────────────────────────────┐             ┌──────────────────────────────┐
  │ .vector  (vector table)      │             │ .data  (copied from Flash)   │◄───┐
  ├──────────────────────────────┤             ├──────────────────────────────┤    │
  │ .text    (instructions/code) │             │ .bss   (zeroed at startup)   │    │
  ├──────────────────────────────┤             ├──────────────────────────────┤    │ startup
  │ .rodata  (global const,      │             │ Heap   ↓  (grows toward high)│    │ copy
  │           string literals)   │             │                              │    │
  ├──────────────────────────────┤             │         (free RAM)           │    │
  │ .data    (initial values,    │─────────────┘                              │    │
  │           LMA in Flash)      │             │ Stack  ↑  (grows down)       │    │
  └──────────────────────────────┘             └──────────────────────────────┘
```

**Startup sequence overview**: `① Init SP` → `② Zero .bss` → `③ Copy .data (Flash → RAM)` → `④ Init clock / VTOR` → `⑤ main()`.

| Memory | Section | Content |
|---|---|---|
| **Flash** | `.vector` | Vector table (Initial MSP + exception/IRQ handler addresses) |
| **Flash** | `.text` | Executable machine instructions (code) |
| **Flash** | `.rodata` | Global `const` variables and string literals |
| **Flash** | `.data` (**LMA**) | Initial values of `.data` variables (Load Memory Address, copied to RAM at startup) |
| **RAM** | `.data` (**VMA**) | Runtime initialized global and `static` variables (Virtual Memory Address) |
| **RAM** | `.bss` | Zero-initialized / uninitialized global and `static` variables |
| **RAM** | **Stack** | Local variables, return addresses, saved registers / exception context |
| **RAM** | **Heap** | Dynamic allocations (`malloc` / `free`) |

> [!TIP]
> **Key Takeaway**: All initial values for `.data` variables are permanently stored in **Flash**. Before `main()` begins, the **startup code** copies `.data` from Flash into RAM and fills `.bss` with zeroes.

---

## Part 2: Variable Placement by Storage Class

```c
u32 X;                  /* Global uninitialized  → .bss (RAM)                             */
static u32 Y = 10;      /* Static global init    → .data (RAM; init value 10 in Flash)    */
const u32 Z = 20;       /* Global const          → .rodata (Flash); write via ptr → HardFault */
u8 M, N = 100;          /* M → .bss , N → .data                                           */

void Func(void) {
    u32 a;              /* Local uninitialized   → Stack                                  */
    u32 b = 10;         /* Local initialized     → Stack (constant 10 baked into .text)   */
    static u32 C = 30;  /* Local static init     → .data (program lifetime, func scope)   */
    static u32 D;       /* Local static uninit   → .bss  (program lifetime, func scope)   */
    const u16 E = 100;  /* Local const           → Stack or immediate operand in code     */
}
```

> [!WARNING]
> **Writing to `.rodata` triggers a HardFault**: Because global `const` data (`Z`) is placed in Flash (`.rodata`), casting away `const` and writing to `&Z` through a pointer attempts a raw write to Flash memory and triggers a **HardFault** (or BusFault).

---

## Part 3: The Symbol Table & `static` vs. `extern` Linker Errors

The **Symbol Table** records only **globals**, **statics**, and **functions** (their name, segment, and address). **Local variables** (`a`, `b`, `E`) do **not** appear in the symbol table — the compiler replaces them with **SP-relative offsets** (e.g., `a → SP`, `b → SP + 4`, …).

| Symbol | Segment |
|---|---|
| `X` | `.bss` |
| `F.y_10` (file-scoped `static Y`) | `.data` |
| `Z` | `.rodata` |
| `M` | `.bss` |
| `N_100` | `.data` |
| `F.func.C_30` (function-scoped `static C`) | `.data` |
| `F.func.D` (function-scoped `static D`) | `.bss` |
| `Func` | `.text` |

### Linker Error Example: `static` vs. `extern`

```c
/* --- Case 1: Missing extern (compile error) --- */
/* F1.c */  u32 X = 10;
/* F2.c */  void Func(void) { X++; }          /* Compile error: X undeclared → add: extern u32 X; */

/* --- Case 2: static hides symbol from linker --- */
/* F1.c */  static u32 X = 10;                /* static = private to F1.c (internal linkage) */
/* F2.c */  extern u32 X;
            void Func(void) { X++; }          /* LINKER ERROR: undefined reference to X */
```

---

## Part 4: The `register` Keyword

| Declaration | Result |
|---|---|
| Global: `register u32 y;` | **Compile error** — a global register variable must specify an exact CPU register name. |
| Global: `register u32 y __asm("r7");` | **OK** (GCC extension) — reserves `R7` exclusively for `y` (cannot be given an initial value). |
| Local: `register u32 x;` | Merely a **hint** to the compiler (modern compilers make their own register-allocation decisions). |

---

## Part 5: The `volatile` Keyword

If the compiler sees a variable read repeatedly inside a loop without any visible modification in that loop, it may optimize by caching the value in a CPU register and **never re-reading RAM**.

**`volatile`** forces the compiler to perform an **actual memory read/write every single time** the variable is accessed. It is mandatory for:
1. **Hardware / memory-mapped I/O (MMIO) registers** (values change autonomously due to hardware).
2. **Global flags shared with ISRs** (or shared between threads/DMA).

```c
volatile u8 flag = 0;   /* Set asynchronously inside an ISR */

void ISR(void) {
    flag = 1;
}

int main(void) {
    while (!flag);      /* Without volatile, the compiler may optimize this into an infinite loop! */
}
```

---

## Part 6: Compiler Optimization Levels & Exception Register Dumping

### GCC Optimization Levels

| Level | Meaning |
|---|---|
| `-O0` | **No optimization** — direct 1:1 mapping to source lines; **best for debugging**. |
| `-O1` | **Basic** — simple size and speed improvements without major restructuring. |
| `-O2` | **Standard production** — improves code size and simplifies control/data logic. |
| `-O3` | **Aggressive** — heavy loop unrolling/inlining; may significantly transform code logic. |

### Exception → Register Dumping
When an exception (such as a HardFault) occurs, the Cortex-M hardware automatically saves (**dumps**) `PC`, general-purpose registers (`R0–R3`, `R12`), `LR`, `xPSR`, and preserves `SP` before jumping to the exception handler. Reading this register dump in a debugger reveals the exact instruction address (`PC`) where the fault occurred.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Omitting `volatile` on ISR flags or MMIO register pointers, causing code to work at `-O0` and hang at `-O2` | Mark every hardware register struct pointer and every ISR-shared variable `volatile`. |
| Assuming `const` variables inside a function always live in Flash | Global `const` goes to `.rodata` (Flash); local `const` typically lives on the **Stack** or is folded into an immediate instruction operand unless also marked `static`. |
| Using `extern` to access a `static` global in another `.c` file | `static` restricts linkage to the defining translation unit; remove `static` or expose a getter/setter function. |

---

## Summary

- **Flash**: `.vector`, `.text`, `.rodata`, `.data` (LMA). **RAM**: `.data` (VMA), `.bss`, Heap, Stack.
- Local variables live on the Stack (SP-relative) and do not appear in the symbol table.
- `static` enforces file-private linkage; `extern` declares an external symbol resolved by the linker.
- `volatile` disables register-caching optimizations for MMIO registers and ISR-shared flags.
- `-O0` is best for debugging; `-O2`/`-O3` apply increasingly aggressive optimizations.

---

## Check yourself

<details>
<summary>1. Where do `static u32 C = 30;` and `static u32 D;` inside a function live in memory?</summary>

Both have **program lifetime** (they persist across function calls) with function-only scope. `C` (initialized to 30) lives in **`.data`** (RAM at runtime, initial value 30 in Flash). `D` (uninitialized) lives in **`.bss`** (zeroed in RAM at startup).

</details>

<details>
<summary>2. Why do local variables not appear in the Symbol Table?</summary>

The symbol table tracks symbols with fixed memory addresses (globals, statics, functions) for the linker. Local variables exist only while their function's stack frame is active, so the compiler replaces them with **SP-relative offsets** (e.g., `SP`, `SP + 4`).

</details>

<details>
<summary>3. Why does a program sometimes work under `-O0` but hang in a `while (!flag);` loop under `-O2`?</summary>

At `-O0`, the compiler re-reads `flag` from RAM on every loop iteration. At `-O2`, if `flag` is not `volatile`, the compiler sees nothing inside `main()` modifying `flag`, loads it into a register once, and turns the loop into an infinite loop — missing updates made by an ISR.

</details>

---

## Interview questions

<details>
<summary>1. What does `volatile` do? Give two examples where it is required.</summary>

`volatile` tells the compiler that a variable's value can change outside the normal sequential flow of the current code, forcing the compiler to generate an actual memory read/write on every access instead of caching it in a CPU register or optimizing the access away.
Two mandatory examples:
1. **Memory-mapped hardware registers** (e.g., `GPIO->IDR`, `UART->SR`) whose bits change due to external signals or peripheral hardware.
2. **Global flags/variables modified inside an ISR** (or DMA) and polled in `main()` (e.g., `while (!flag);`).

</details>

<details>
<summary>2. Why does `.data` have both an LMA in Flash and a VMA in RAM?</summary>

RAM is volatile and loses its contents on power-off, so the initial values of initialized globals must be stored permanently in non-volatile **Flash** (the **LMA** — Load Memory Address). Because those variables must be modifiable at runtime, they execute from **RAM** (the **VMA** — Virtual Memory Address). Startup code copies `.data` from LMA to VMA before `main()`.

</details>

<details>
<summary>3. What happens if you cast away `const` on a global `const u32 Z = 20;` and write to it via a pointer on STM32?</summary>

Because global `const` variables are placed in **`.rodata`** inside **Flash**, attempting a normal store (`STR`) through a pointer to that Flash address fails at the bus/memory controller and triggers a **HardFault** (or BusFault).

</details>

<details>
<summary>4. Explain the difference between `static` on a global variable vs. `static` on a local variable.</summary>

- On a **global variable**, `static` changes **linkage** from external to internal (private to that `.c` file), hiding it from `extern` declarations in other files.
- On a **local variable**, `static` changes **storage duration/lifetime** from automatic (Stack) to static (`.data` or `.bss`), so its value persists across function calls while keeping its scope restricted to that function.

</details>

---

## Related

- [Section 05 Index](README.md)
- [04 - Build Flow, Linker Script & Startup Code](04-Build-Flow-Linker-Script-and-Startup-Code.md)
- [05 - Callbacks, Async, AAPCS & EXC_RETURN](05-Callbacks-Async-AAPCS-and-EXC_RETURN.md)
- [06 - Interrupts, NVIC & SysTick Timer](06-Interrupts-NVIC-and-SysTick-Timer.md)
