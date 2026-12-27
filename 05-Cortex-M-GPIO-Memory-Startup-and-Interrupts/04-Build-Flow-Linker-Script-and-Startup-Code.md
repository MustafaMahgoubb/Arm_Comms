---
tags: [embedded, embedded/cortex-m, build-flow, linker-script, elf, startup-code, reset-handler]
aliases: [Build Flow, Linker Script, ELF Format, Startup Code, Reset_Handler, Vector Table]
course: "05 - Cortex-M: GPIO, Memory, Startup & Interrupts"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 3, Topics 6–7"
---

# Build Flow, Linker Script & Startup Code

> [!TIP]
> **TL;DR**: Turning C source into a runnable STM32 binary follows **Preprocessor → Compiler → Assembler (`.o`) → Linker (+ `.ld` script + libraries) → `.elf` + `.map`**. On reset, the Cortex-M fetches the initial **MSP** from entry `[0]` and **`Reset_Handler`** from entry `[1]` of the vector table (at `0x0000_0000`, mirrored to Flash `0x0800_0000`). `Reset_Handler` initializes SP, zeroes `.bss`, copies `.data` from Flash to RAM, initializes clocks/VTOR, and calls `main()`.

**Contents**
1. The C Build Pipeline
2. Inside an ELF Executable File
3. ARM GCC Linker Script Anatomy & Custom Sections
4. What Happens After Reset? (Boot Sequence)
5. `Reset_Handler` Steps & Assembly Directives (`.weak`, `.thumb_func`)

---

## Part 1: The C Build Pipeline

```
  ┌────────┐   ┌──────────────┐   ┌────────────────────┐   ┌───────────┐   ┌──────────────────┐   ┌──────┐
  │ file.c │──►│ Preprocessor │──►│      Compiler      │──►│ Assembler │──►│      Linker      │──►│ .elf │
  │ source │   │ #include     │   │ front-end → AST    │   │ .o object │   │ + linker script  │   │ exec │
  └────────┘   │ #define, #if │   │ middle (optimize)  │   └───────────┘   │ + libraries      │   │+.map │
               │ comments     │   │ back-end → asm     │                   └──────────────────┘   └──────┘
               └──────────────┘   └────────────────────┘
```

The end-to-end multi-file flow:
1. **Preprocessor**: Expands `#include`, `#define`, `#if`, and strips comments across `startup.c`, `f1.c`, `f2.c`, and headers.
2. **Compiler**: Front-end parses source into an **AST** → middle-end optimizes → back-end emits target assembly.
3. **Assembler**: Converts assembly into relocatable **`.o` object files**.
4. **Linker**: Combines all `.o` files and static libraries using the **Linker Script (`.ld`)** to resolve symbols and assign physical addresses, producing:
   - **`.elf`** executable (and optionally `.hex`/`.bin` for flashing)
   - **`.map` file** (lists final physical addresses and sizes of every section, function, and symbol)

---

## Part 2: Inside an ELF Executable File

```
  ┌─────────────────────────────────────────────────────────────────────┐
  │                         ELF File Structure                          │
  ├──────────────────────────────────┬──────────────────────────────────┤
  │ ELF Header                       │ 32/64-bit · endianness · target  │
  ├──────────────────────────────────┼──────────────────────────────────┤
  │ Section Headers (.text/.data/..) │ Entry point · section offsets    │
  ├──────────────────────────────────┼──────────────────────────────────┤
  │ Program Headers (optional)       │ Used by the debugger / flasher   │
  ├──────────────────────────────────┼──────────────────────────────────┤
  │ Segment Headers (optional)       │ Describes how to write to memory │
  ├──────────────────────────────────┼──────────────────────────────────┤
  │ Symbol Table + Debug Info        │ Resolved final symbol addresses  │
  ├──────────────────────────────────┼──────────────────────────────────┤
  │ Data (Binary)                    │ → HEX: address · data · checksum │
  └──────────────────────────────────┴──────────────────────────────────┘
                           Inspect with: readelf -a file.elf
```

---

## Part 3: ARM GCC Linker Script Anatomy & Custom Sections

| Directive | Meaning |
|---|---|
| `MEMORY` | Declares physical memory regions: name, `ORIGIN`, `LENGTH`, and access flags (`rx`, `rwx`). |
| `ENTRY(Reset_Handler)` | Sets the entry-point symbol (first function executed from startup). |
| `SECTIONS` | Maps input sections (`.isr_vector`, `.text*`, `.rodata*`, `.data*`, `.bss*`) into target `MEMORY` regions. |
| `DISCARD` | Drops unwanted sections/data from the final output. |
| `ALIGN(4)` | Pads the location counter `.` to a 4-byte boundary. |
| `FILL(0xAA)` | Fills unused padding bytes with a specific pattern (e.g., `0xAA`). |
| `LOADADDR(.data)` | Returns the Flash load address (**LMA**) of `.data`'s initial values (exported as `_sidata`). |

### Example STM32F401 Linker Script
```ld
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 256K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 64K
}

ENTRY(Reset_Handler)

SECTIONS
{
    .vector : {
        KEEP(*(.isr_vector))
    } > FLASH

    .text : {
        *(.text*)
        *(.rodata*)
        . = ALIGN(4);
        _etext = .;
    } > FLASH

    _sidata = LOADADDR(.data);

    .data : {
        _sdata = .;
        *(.data*)
        . = ALIGN(4);
        _edata = .;
    } > RAM AT> FLASH

    .bss : {
        _sbss = .;
        *(.bss*)
        *(COMMON)
        _ebss = .;
    } > RAM
}
```

### Placing a Variable in a Custom Section
You can route a specific variable into a user-defined linker section with a GCC attribute:

```c
__attribute__((section(".led_cfg_section")))
unsigned int led_cfg = 100;
```

In **PlatformIO**, point the build system to a custom linker script via:
```ini
board_build.ldscript = path/to/custom.ld
```

> [!WARNING]
> **Memory Overlap Error**: If you define a memory region whose address range overlaps another region and data collides across them, the linker immediately aborts with an **overlap error**.

---

## Part 4: What Happens After Reset? (Boot Sequence)

```
  ┌───────────┐     ┌──────────────────┐     ┌───────────────┐     ┌────────────┐     ┌────────┐
  │   Reset   │────►│   Vector Table   │────►│ Reset_Handler │────►│ SystemInit │────►│ main() │
  │ PC ← 0x00 │     │ [0] Initial SP   │     │ startup code: │     │ clock      │     │  your  │
  │ (mirror of│     │ [1] Reset_Handler│     │ .bss / .data  │     │ VTOR       │     │  app   │
  │ 0x08000000│     └──────────────────┘     └───────────────┘     └────────────┘     └────────┘
  └───────────┘
```

On STM32, address `0x0000_0000` is hardware-mirrored (aliased) to internal Flash at `0x0800_0000` (when booting from Main Flash). Immediately after reset, the Cortex-M core reads the first two 32-bit words of the vector table:

| Vector Table Entry | Offset | Content |
|---|---|---|
| **0** | `0x00` | Initial **Stack Pointer (`MSP`)** value |
| **1** | `0x04` | Address of **`Reset_Handler`** (loaded into `PC`) |

---

## Part 5: `Reset_Handler` Steps & Assembly Directives

Inside `Reset_Handler`, the startup code executes four steps in strict order:

1. **Initialize SP** *(mandatory first step — required before any stack push or function call)*.
2. **Zero-fill `.bss`** (loop from `_sbss` to `_ebss` writing `0`).
3. **Copy `.data` from Flash to RAM** (loop copying from `_sidata` in Flash to `_sdata .. _edata` in RAM).
4. **Initialize system (`SystemInit`)**: configure system clocks and **`VTOR`** (Vector Table Offset Register), then call **`main()`**.

### Key Startup Assembly Directives & Debugger Behavior
- **`.weak`**: Marks default interrupt/exception handlers as weak symbols so user code in any other `.c` file can override them simply by defining a function with the same name (e.g., `SysTick_Handler`).
- **`.thumb_func`**: Marks a symbol as a Thumb instruction function (ensures the linker sets bit 0 of its address to `1` for Cortex-M Thumb execution).
- **Debugger memory access**: An attached SWD/JTAG debugger can read and write both **Flash** and **RAM** even while the CPU is halted.

> [!WARNING]
> **Broken or Missing `Reset_Handler`**:
> If `Reset_Handler` is missing or invalid, the MCU takes a fault/exception, tries to `PUSH` context onto the stack, faults again, and gets stuck in an endless **reset loop**.
> **Recovery**: Hold **NRST** while initiating flashing (Connect Under Reset), or boot into the built-in **UART bootloader** via the `BOOT0` pin.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Omitting `KEEP(*(.isr_vector))` in the linker script when `--gc-sections` is enabled | Without `KEEP()`, the linker sees no C code calling the vector table and garbage-collects it, bricking boot. |
| Forgetting `AT> FLASH` on `.data` | Without `AT> FLASH`, `.data` has no LMA in Flash, so initial values are lost across power cycles. |
| Writing a C handler with a slightly misspelled name (e.g., `Systick_Handler` instead of `SysTick_Handler`) | Because the startup symbol is `.weak`, there is **no linker error** — the CPU silently runs the infinite-loop default handler instead of yours! |

---

## Summary

- Build pipeline: **Preprocessor → Compiler → Assembler (`.o`) → Linker (+ `.ld`, libs) → `.elf` + `.map`**.
- `readelf -a file.elf` inspects ELF headers, sections, program/segment headers, and resolved symbols.
- Linker scripts define `MEMORY`, `ENTRY`, `SECTIONS`, `ALIGN`, `FILL`, `DISCARD`, and `LOADADDR(.data)`.
- On reset, Cortex-M loads `MSP` from `[0]` and `Reset_Handler` from `[1]` of the vector table (`0x0000_0000` mirrored to `0x0800_0000`).
- `Reset_Handler`: **① Init SP → ② Zero `.bss` → ③ Copy `.data` → ④ Clock/VTOR → ⑤ `main()`**.

---

## Check yourself

<details>
<summary>1. What is the difference between `.elf` and `.map` files produced by the linker?</summary>

The **`.elf`** file is the binary executable containing machine code, section/program headers, symbol table, and debug info used by the debugger/flasher. The **`.map`** file is a human-readable text report showing the final physical memory addresses and sizes of every section, object file, and symbol.

</details>

<details>
<summary>2. What do `_sidata`, `_sdata`, `_edata`, `_sbss`, and `_ebss` represent in the linker script?</summary>

- `_sidata`: start address of `.data` initial values in **Flash** (LMA, obtained via `LOADADDR(.data)`).
- `_sdata` .. `_edata`: start and end addresses of `.data` in **RAM** (VMA).
- `_sbss` .. `_ebss`: start and end addresses of `.bss` in **RAM** to be zero-filled at startup.

</details>

<details>
<summary>3. Why are default ISR handlers declared `.weak` in startup code?</summary>

`.weak` lets the startup file provide a fallback default handler for every interrupt so the vector table links cleanly out of the box, while allowing application code in another file to override any specific handler (such as `SysTick_Handler` or `USART1_IRQHandler`) without causing a duplicate-symbol linker error.

</details>

---

## Interview questions

<details>
<summary>1. Walk through everything that happens on an STM32 Cortex-M4 from power-on/reset until the first line of `main()` executes.</summary>

1. The hardware aliases `0x0000_0000` to Main Flash (`0x0800_0000`).
2. Cortex-M reads vector table entry `[0]` into `MSP` (initial Stack Pointer) and entry `[1]` into `PC` (`Reset_Handler`).
3. `Reset_Handler` ensures SP is initialized, loops over `_sbss.._ebss` writing `0`, and copies `_sdata.._edata` from `_sidata` (Flash) to RAM.
4. `SystemInit()` configures clocks (and `VTOR` if relocating the vector table).
5. `Reset_Handler` branches to `main()`.

</details>

<details>
<summary>2. Explain the four stages of the C build process and what each stage outputs.</summary>

1. **Preprocessor**: expands `#include`/`#define`/`#if` and strips comments → preprocessed `.i` file.
2. **Compiler**: builds AST, optimizes, generates target assembly → `.s` file.
3. **Assembler**: encodes assembly into machine code with unresolved external references → `.o` relocatable object file.
4. **Linker**: merges all `.o` files and libraries according to the `.ld` linker script, resolves all symbols, assigns physical addresses → `.elf` executable and `.map` file.

</details>

<details>
<summary>3. What does `> RAM AT> FLASH` mean for `.data` in a GCC linker script?</summary>

`> RAM` sets the **VMA** (Virtual/Runtime Memory Address) so all instructions reference `.data` variables in RAM. `AT> FLASH` sets the **LMA** (Load Memory Address) so the flasher stores the initial values permanently in Flash, ready for `Reset_Handler` to copy into RAM at boot.

</details>

<details>
<summary>4. How would you place a specific configuration variable at a fixed custom section in Flash, and what must you verify?</summary>

Annotate the variable with `__attribute__((section(".my_section")))` in C, define `.my_section` in the `.ld` linker script inside the `FLASH` region, and ensure no memory ranges overlap (otherwise the linker emits an overlap error) and that `KEEP()` is used if `--gc-sections` might strip unreferenced data.

</details>

---

## Related

- [Section 05 Index](README.md)
- [03 - Memory Sections, Volatile & Optimization](03-Memory-Sections-Volatile-and-Optimization.md)
- [05 - Callbacks, Async, AAPCS & EXC_RETURN](05-Callbacks-Async-AAPCS-and-EXC_RETURN.md)
- [06 - Interrupts, NVIC & SysTick Timer](06-Interrupts-NVIC-and-SysTick-Timer.md)
