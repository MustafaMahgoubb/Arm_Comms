---
tags: [embedded, embedded/cortex-m, gpio, memory, startup, nvic, systick, scheduler, moc]
aliases: [Section 5, Cortex-M GPIO Memory Startup and Interrupts, ARM Cortex-M Drivers]
course: "05 - Cortex-M: GPIO, Memory, Startup & Interrupts"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 3 (Topics 1–16)"
---

# 05 · Cortex-M: GPIO, Memory, Startup & Interrupts

From the silicon inside a single GPIO pin all the way up to a non-blocking, cyclic-runnable architecture: GPIO hardware and driver design, layered software architecture (MCAL/HAL/AUTOSAR), memory sections and compiler optimization (`volatile`, `register`), the GCC build pipeline, linker scripts, reset-to-`main()` startup code, callbacks and AAPCS/`EXC_RETURN`, NVIC interrupts, SysTick timing, display drivers, debouncing, FSMs, and the automotive V-Model.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [GPIO Hardware & Driver Design](01-GPIO-Hardware-and-Driver-Design.md) | Pin input/output paths, PP vs OD, STM32 GPIO registers, config structs, opaque `void*` ports, SWD pin lockouts |
| 02 | [Layered Architecture: MCAL, HAL & AUTOSAR](02-Layered-Architecture-MCAL-HAL-AUTOSAR.md) | COTS layers (APP/Service/HAL/MCAL/MCU), vendor headers, optional utilities, Classic vs Adaptive AUTOSAR, DET |
| 03 | [Memory Sections, Volatile & Optimization](03-Memory-Sections-Volatile-and-Optimization.md) | `.vector`/`.text`/`.rodata`/`.data`/`.bss`/Stack/Heap, symbol table, `static` vs `extern`, `register`, `volatile`, `-O0`..`-O3` |
| 04 | [Build Flow, Linker Script & Startup Code](04-Build-Flow-Linker-Script-and-Startup-Code.md) | Preprocessor → Compiler → Assembler → Linker → ELF, `MEMORY`/`SECTIONS`/`LOADADDR`, Reset → `Reset_Handler` → `main()` |
| 05 | [Callbacks, Async, AAPCS & EXC_RETURN](05-Callbacks-Async-AAPCS-and-EXC_RETURN.md) | Function pointers, sync vs async, upward HAL→APP notifications, AAPCS caller/callee-saved rules, `EXC_RETURN` values |
| 06 | [Interrupts, NVIC & SysTick Timer](06-Interrupts-NVIC-and-SysTick-Timer.md) | 16 exceptions + 240 IRQs, preemption vs sub-priority, `AIRCR.PRIGROUP`, `SCB->SHPR`, 24-bit SysTick reload math |
| 07 | [Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md) | Character LCD/7-Seg/LED Matrix, cyclic runnables & `first_delay`, switch debouncing, non-blocking LCD FSM, V-Model & static analysis |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06 → 07. Topics 01–04 establish the hardware, memory, and boot foundation; 05–06 cover exceptions and timing; 07 ties everything together into a non-blocking bare-metal system.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 3) | Note |
|---|---|
| 1. GPIO: Hardware Internals | [01 - GPIO Hardware & Driver Design](01-GPIO-Hardware-and-Driver-Design.md) |
| 2. GPIO Driver Design | [01 - GPIO Hardware & Driver Design](01-GPIO-Hardware-and-Driver-Design.md) |
| 3. Layered Architecture: COTS / MCAL / HAL / Service / OS / AUTOSAR | [02 - Layered Architecture: MCAL, HAL & AUTOSAR](02-Layered-Architecture-MCAL-HAL-AUTOSAR.md) |
| 4. Memory Sections & Symbol Table | [03 - Memory Sections, Volatile & Optimization](03-Memory-Sections-Volatile-and-Optimization.md) |
| 5. `register`, `volatile` & Optimization Levels | [03 - Memory Sections, Volatile & Optimization](03-Memory-Sections-Volatile-and-Optimization.md) |
| 6. Build Flow & Linker Script | [04 - Build Flow, Linker Script & Startup Code](04-Build-Flow-Linker-Script-and-Startup-Code.md) |
| 7. Startup Code (What Happens After Reset?) | [04 - Build Flow, Linker Script & Startup Code](04-Build-Flow-Linker-Script-and-Startup-Code.md) |
| 8. Callback Functions & Asynchronous Functions | [05 - Callbacks, Async, AAPCS & EXC_RETURN](05-Callbacks-Async-AAPCS-and-EXC_RETURN.md) |
| 9. AAPCS, Register Saving & `EXC_RETURN` | [05 - Callbacks, Async, AAPCS & EXC_RETURN](05-Callbacks-Async-AAPCS-and-EXC_RETURN.md) |
| 10. Interrupts & NVIC | [06 - Interrupts, NVIC & SysTick Timer](06-Interrupts-NVIC-and-SysTick-Timer.md) |
| 11. SysTick Timer | [06 - Interrupts, NVIC & SysTick Timer](06-Interrupts-NVIC-and-SysTick-Timer.md) |
| 12. Character LCD, 7-Segment & LED Matrix | [07 - Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md) |
| 13. Scheduler & Runnables (Structured Super-Loop) | [07 - Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md) |
| 14. Switch Debouncing | [07 - Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md) |
| 15. Non-Blocking LCD: Finite State Machine | [07 - Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md) |
| 16. Development Lifecycle (V-Model) & Static Analysis | [07 - Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md) |

</details>

## Boot-to-scheduler overview

```
  Build Time                          Boot Time (Reset)                    Runtime (Layered + Interrupt-Driven)
  ──────────────────────────          ──────────────────────────           ─────────────────────────────────────
  file.c                              PC ← 0x0000_0000 (Flash)             ┌───────────────────────────────────┐
    │ Preprocessor                    [0] Initial MSP                      │ APP (Ignition, Door Warning)      │
    ▼                                 [1] Reset_Handler                    ├───────────────────────────────────┤
  Compiler → Assembler (.o)             │ 1. Init SP                       │ Service / Scheduler (Runnables)   │
    │ + Linker Script (.ld)             │ 2. Zero .bss                     ├───────────────────────────────────┤
    ▼                                   │ 3. Copy .data Flash→RAM          │ HAL (LED, Switch, LCD FSM, 7-Seg) │
  Linker → .elf / .hex / .map           │ 4. SystemInit (Clock, VTOR)      ├───────────────────────────────────┤
                                        ▼                                  │ MCAL (GPIO, RCC, NVIC, SysTick)   │
                                      main() ──► sched_start()             └───────────────▲───────────────────┘
                                                                                           │ IRQ / SysTick
                                                                           ┌───────────────┴───────────────────┐
                                                                           │ Cortex-M4 Hardware + NVIC + Pins  │
                                                                           └───────────────────────────────────┘
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **GPIO**: Input passes through PU/PD → Schmitt trigger → `IDR` (Analog bypasses Schmitt trigger directly to ADC). Output flows `BSRR` → `ODR` → AF/DIO mux → PMOS/NMOS driver. **Push-Pull** drives 0 and 1; **Open-Drain** drives only 0 (needs pull-up for 1, e.g., I2C). Use `BSRR` for atomic bit set/reset. Never reconfigure `PA13`/`PA14`/`PA15` without expecting to lose SWD/JTAG.
- **Layered Architecture (COTS)**: `APP → Service/OS → HAL → MCAL → MCU`. Pass ports as opaque `void*` to hide register structs. **AUTOSAR** defines SWS, re-entrant APIs, DET, and splits into **Classic** (time-critical ECUs) and **Adaptive** (infotainment/ADAS).
- **Memory Sections**: Flash holds `.vector`, `.text`, `.rodata` (writing via pointer → HardFault), and `.data` LMA. RAM holds `.data` VMA, `.bss`, Heap (grows up), and Stack (grows down). Locals do not appear in the symbol table (SP-relative).
- **Keywords & Optimization**: `volatile` forces actual memory access every time (ISR flags, MMIO registers). `register` is a hint locally, and requires `__asm("r7")` globally. `-O0` = debug, `-O3` = aggressive.
- **Build & Startup**: `Preprocessor → Compiler → Assembler (.o) → Linker (.ld + libs) → .elf/.map`. On reset, CPU loads MSP from `[0]` and `Reset_Handler` from `[1]`. `Reset_Handler` initializes SP, zeroes `.bss`, copies `.data`, runs `SystemInit()` (clock + VTOR), and calls `main()`. `.weak` allows handler overrides; `.thumb_func` marks Thumb code.
- **Callbacks, AAPCS & `EXC_RETURN`**: Callbacks let HAL notify APP asynchronously without an upward compile-time dependency. AAPCS: args in `R0–R3`, return in `R0` (or `R0,R1`), caller-saved `R0–R3, R12, LR, PC, xPSR` (auto-stacked on exceptions), callee-saved `R4–R11`. `EXC_RETURN` in `LR`: `0xFFFFFFF1` (Handler/MSP), `0xFFFFFFF9` (Thread/MSP), `0xFFFFFFFD` (Thread/PSP).
- **NVIC & SysTick**: 16 system exceptions + 240 peripheral IRQs = 256 vectors. STM32 implements top 4 priority bits (`0bXXXX_0000`, lower = higher priority), split by `AIRCR.PRIGROUP` into **Group** (preemption) and **Sub-priority** (pending tie-breaker). System exception priorities live in `SCB->SHPR`, not `NVIC->IPR`. SysTick is a 24-bit core down-counter: $\text{reload} = (f \times t) - 1$.
- **Displays, Scheduler, Debouncing, FSM & V-Model**: Character LCD uses `DDRAM`/`CGROM`/`CGRAM` and `En` falling edge; 8×8 LED Matrix uses 16 pins + POV scanning. Cyclic **Runnables** use `first_delay` to flatten CPU load spikes. Debounce switches by requiring $N$ consecutive identical samples. Convert blocking drivers (like LCD) into non-blocking **FSMs** inside a runnable + callback. Automotive projects follow the **V-Model** (Customer → ASIL/QM → SRS/HRS → HSI → SW Arch/CDD) and verify code with **Static Analysis** (Klocwork, CPPCheck, MISRA).

</details>
