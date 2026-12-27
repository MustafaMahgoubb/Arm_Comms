---
tags: [embedded, embedded/toolchain, build-process, preprocessor, compiler, linker, elf, testing]
aliases: [Build Process, Preprocessor, Compiler, Assembler, Linker, ELF, Intel Hex, Test Bench, White Box, Black Box]
course: "06 - Communication Protocols & DMA"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 4, Topics 5–6"
---

# Detailed Build Process & Test Bench

> [!TIP]
> **TL;DR**: Turning `file.c` into a flashable firmware image passes through four stages: **Preprocessor** (encoding, EOL, comments, maximal-munch tokenization, directives) → **Compiler** (front-end AST, middle-end optimization, back-end assembly) → **Assembler** (`.o` object files) → **Linker** (symbol resolution, physical addresses, `.elf` + `.map`). On the verification side, embedded firmware is validated using **White-Box** (debugger + internal code) and **Black-Box** (external FPGA/MCU test bench injecting signals) testing.

| Stage | Input → Output | Key Job |
|---|---|---|
| **Preprocessor** | `.c` → `.i` | Encoding, EOL, comments, tokenization, `#include`/`#define`/`#if` |
| **Compiler** | `.i` → `.s` | Front-end (AST), Middle-end (optimize), Back-end (target assembly) |
| **Assembler** | `.s` → `.o` | Assembles instructions into relocatable object files |
| **Linker** | `.o` + libs + `.ld` → `.elf` + `.map` | Resolves undefined symbols, assigns physical memory addresses |

**Contents**
1. Software Testing & Hardware Test Benches (White Box vs. Black Box)
2. The Build Pipeline Overview
3. Stage 1: The Preprocessor
4. Stage 2: The Compiler & Assembler
5. Stage 3: The Linker & Static vs. Dynamic Libraries
6. Inside an ELF File & Intel Hex

---

## Part 1: Software Testing & Hardware Test Benches (White Box vs. Black Box)

Embedded software testing splits into two complementary approaches:

| Approach | Visibility & Method |
|---|---|
| **White-Box Testing** | Full visibility into source code + MCU + debugger; inputs and state are injected directly from the inside. |
| **Black-Box Testing** | Treats the ECU/MCU as an opaque box; external voltages and electrical signals are injected onto pins without relying on internal source code. |

### Hardware Test Bench Architecture

```
  ┌─────────────┐   USB-to-TTL (TX/RX)   ┌────────────────────┐   DIO / PWM / Analog   ┌─────────────────┐
  │   Laptop    │◄──────────────────────►│    Test Bench      │◄──────────────────────►│   Target MCU    │
  │ (Test Host) │  (gRPC / RPC /         │   (MCU or FPGA)    │  PA1, PB3, PB1, ...    │ (Device Under   │
  └─────────────┘   protobuf commands)   └────────────────────┘                        │  Test / DUT)    │
                                                                                       └─────────────────┘
```

- A **Test Bench** (built around a second MCU or an FPGA) wires its `DIO`, `PWM`, and analog input/output channels to the target MCU's pins (`PA1`, `PB3`, `PB1`, …).
- The test bench communicates with a host **Laptop** over `TX`/`RX` (`USB-to-TTL`) to receive test commands and report measured pin responses.
- **Further research topics for test-bench automation**: **RPC (Remote Procedure Call)**, **gRPC**, and **Protocol Buffers (`protobuf`)** for structured command/telemetry exchange between host PC and test harness.

---

## Part 2: The Build Pipeline Overview

```
  ┌────────┐   ┌──────────────┐   ┌──────────────┐   ┌───────────┐   ┌──────────┐   ┌──────┐
  │ file.c │──►│ Preprocessor │──►│   Compiler   │──►│ Assembler │──►│  Linker  │──►│ .elf │
  │ source │   │ #include     │   │ front → AST  │   │ .o object │   │ + .ld    │   │ exec │
  └────────┘   │ #define, #if │   │ mid (opt)    │   └───────────┘   │ + libs   │   └──────┘
               │ comments     │   │ back → asm   │                   └──────────┘
               └──────────────┘   └──────────────┘
```

---

## Part 3: Stage 1 — The Preprocessor

The C preprocessor transforms raw source text through **5 ordered phases**:

1. **Character set decoding**: Decodes the source file encoding (`UTF-8` default, `UTF-16`, `ASCII`).
2. **EOL normalization**: Unifies platform line endings — Windows `CRLF`, Linux `LF`, and Mac `CR` — all into `\n`.
3. **Line continuation & comment removal**: Deletes `\` immediately followed by EOL (joining continued lines) and replaces every comment (`/* ... */`, `// ...`) with a **single space**.
4. **Tokenization**: Splits the stream into C tokens with lexical syntax checks using **maximal munch** (longest match):
   - Example: `Z = X +++ y;` is tokenized as `X ++ + y` (the lexer greedily grabs `++` first, then `+`).
5. **Directive execution**:
   - `#define` — macro expansion
   - `#include` — textual substitution with the included file's contents
   - `#error` / `#warning` — emit compile-time diagnostics
   - `#if` / `#ifdef` / `#elif` / `#endif` — conditional code inclusion/removal
   - `#line` — remaps line numbers so compiler errors still point to the original source lines

---

## Part 4: Stage 2 — The Compiler & Assembler

### Three-Stage Compiler Architecture

| Compiler Stage | Depends On | Responsibility |
|---|---|---|
| **Front-end** | Source language (`C`, `C++`, `Java`, …) | Syntax checking, **semantic checking** (e.g., rejecting `int x; x = "hello";`), scope & lifetime validation, generates the **AST** (Abstract Syntax Tree). |
| **Middle-end** | Neither language nor target | Language- and architecture-independent **optimizations** → optimized AST / IR. |
| **Back-end** | Target CPU architecture (ARM, x86, RISC-V, …) | Generates the **symbol table** (with virtual/logical addresses) and target **assembly code**. |

### Assembler

- Converts target assembly into binary relocatable **object files (`.o`)** (often invoked transparently inside the compiler driver).

---

## Part 5: Stage 3 — The Linker & Static vs. Dynamic Libraries

The **Linker** combines all `.o` object files, libraries, and the **linker script** (`.ld`) to produce the final firmware image:

- **Resolves undefined symbols** (matching external function/variable calls across translation units).
- **Assigns physical addresses** to all code and data sections according to the linker script.
- **Generates** the final executable (`.elf`) and the **`.map` file** (showing exact memory layout and symbol sizes).

### Static vs. Dynamic Libraries

| Library Type | Description |
|---|---|
| **Static Library (`.a` / `.lib`)** | Linked directly **into** the executable at build time — symbols get fixed addresses for the entire lifetime of the program (standard for bare-metal/RTOS MCUs). |
| **Dynamic Library (`.so` / `.dll`)** | Loaded by the **OS at runtime** — addresses can vary between runs (used on OS-hosted systems like Linux/Windows). |

---

## Part 6: Inside an ELF File & Intel Hex

### ELF (Executable and Linkable Format) Structure

| Part | Content |
|---|---|
| **ELF Header** | 32/64-bit class, target architecture, endianness, entry point address, table offsets |
| **Section Headers** | Metadata for sections: `.text`, `.data`, `.bss`, `.rodata`, … |
| **Program Headers** *(optional)* | Segment load instructions telling the **debugger/flasher** (or OS loader) how to write segments into memory |
| **Symbol Table** | Final resolved symbol names and addresses (used for **debugging**) |
| **Data** | Raw binary machine code and initialized data content |

- Inspect any ELF file from the command line using:
  ```bash
  readelf -a file.elf
  ```
- **Intel Hex (`.hex`)**: A plain-text ASCII representation of the binary image used by flash programmers, where every line encodes **`address + data + checksum`**.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Assuming comments are deleted with zero characters (concatenating adjacent tokens) | The preprocessor replaces comments with a **single space**, so `int/*comment*/x;` becomes `int x;`, not `intx;`. |
| Writing ambiguous adjacent operators like `Z = X +++ y;` | Maximal munch parses it as `(X++) + y`. Always add spaces or parentheses (`X + (++y)` or `(X++) + y`) to make intent explicit. |
| Confusing compiler errors with linker errors | Missing semicolons or type mismatches (`int x = "hi";`) are **compiler front-end** errors; `undefined reference to 'foo'` is a **linker** error (symbol declared but never defined or object file not linked). |
| Flashing raw `.elf` metadata instead of loadable segments | Flashers either parse ELF **Program Headers** to extract loadable sections or take a stripped `.hex`/`.bin` generated via `objcopy`. |

---

## Summary

- **White-box testing** uses internal code + debugger; **Black-box testing** uses an external MCU/FPGA test bench wired to target pins and controlled from a PC via `USB-to-TTL` (e.g., RPC/gRPC/protobuf).
- **Preprocessor**: encoding → EOL normalization → line continuation & comments → maximal-munch tokenization → directives.
- **Compiler**: Front-end (language → AST) → Middle-end (optimize) → Back-end (target → assembly + logical symbol table) → **Assembler** (`.o`).
- **Linker**: resolves undefined symbols, assigns physical addresses using the linker script, links static/dynamic libraries, outputs `.elf` + `.map`.
- **ELF** contains ELF header, section headers, program headers, symbol table, and binary data (`readelf -a`); **Intel Hex** stores `address + data + checksum` per line.

---

## Check yourself

<details>
<summary>1. How does the C preprocessor tokenize `Z = X +++ y;`, and what rule governs this?</summary>

It tokenizes it as `Z = X ++ + y;` using the **maximal munch** (longest-match) rule: the lexer greedily consumes the longest valid token (`++`) before moving on to the remaining `+`.

</details>

<details>
<summary>2. Which compiler stage catches `int x; x = "hello";`, and which stage depends on whether you target ARM vs. x86?</summary>

The **front-end** catches type/semantic errors like `x = "hello";` (language-dependent). The **back-end** is the stage that depends on the target architecture (ARM vs. x86) to emit target assembly.

</details>

<details>
<summary>3. What is the difference between Section Headers and Program Headers in an ELF file?</summary>

**Section Headers** describe link-time sections (`.text`, `.data`, `.bss`, symbol tables) used by the linker and debugger. **Program Headers** describe load-time segments, telling a debugger, flasher, or OS loader how to map and write the binary into physical memory.

</details>

---

## Interview questions

<details>
<summary>1. Walk through every stage of the C build process from `main.c` to `firmware.elf`.</summary>

1. **Preprocessor**: Decodes character set, normalizes EOLs, strips `\`-continuations and replaces comments with spaces, tokenizes (maximal munch), and expands directives (`#include`, `#define`, `#if`, `#line`, `#error`).
2. **Compiler**: Front-end performs syntax/semantic checks and builds an AST; middle-end optimizes the AST/IR; back-end generates target assembly and a logical symbol table.
3. **Assembler**: Translates assembly into relocatable machine code (`.o` object files).
4. **Linker**: Combines `.o` files and libraries using the linker script, resolves undefined symbols, assigns final physical Flash/RAM addresses, and outputs `.elf` and `.map`.

</details>

<details>
<summary>2. What is the difference between static and dynamic libraries, and which is used in bare-metal STM32 firmware?</summary>

A **static library** is copied directly into the executable at link time so all functions have fixed addresses for the program's lifetime. A **dynamic library** is loaded into memory by an OS loader at runtime (addresses can change). Bare-metal and RTOS MCUs (like STM32) use **static libraries** because there is no OS dynamic loader and code executes directly from Flash.

</details>

<details>
<summary>3. Explain the difference between White-Box and Black-Box testing in embedded systems.</summary>

**White-box testing** inspects and exercises internal code paths using the source code and a hardware debugger (e.g., injecting variables, stepping through branches, checking code coverage). **Black-box testing** treats the MCU as a sealed unit and verifies external requirements by injecting real electrical signals (`DIO`, `PWM`, analog voltages) onto its pins from an external MCU/FPGA test bench and measuring the outputs.

</details>

<details>
<summary>4. What information is inside an ELF file, and how does it differ from an Intel Hex file?</summary>

An **ELF** file is a rich binary container holding the ELF header (architecture, endianness, entry point), section headers (`.text`, `.data`, `.bss`), optional program headers (flash/load layout), debug symbol table, and binary data — inspectable with `readelf -a`. An **Intel Hex (`.hex`)** file is a lightweight ASCII text format containing only records of `address + raw data + checksum` for flashing onto the MCU.

</details>

---

## Related

- [Section 06 Index](README.md)
- [01 - Communication Fundamentals & UART](01-Communication-Fundamentals-and-UART.md)
- [02 - DMA & HSerial Abstraction](02-DMA-and-HSerial-Abstraction.md)
- [03 - SPI & Watchdog Timer](03-SPI-and-Watchdog-Timer.md)
- [04 - I²C & EEPROM Driver Design](04-I2C-and-EEPROM-Driver-Design.md)
