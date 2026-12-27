---
tags: [embedded, reference, glossary, terminology, arm, stm32, rtos, zephyr, automotive]
aliases: [Glossaries, Technical Glossary, Embedded Terminology]
course: "12 - Reference Appendices"
source: "ARM_Cortex-M4_STM32_Notes.pdf (Appendix A) & Embedded_Systems_OS_FreeRTOS_ARM.pdf (Appendix A)"
---

# Glossaries — Complete Technical Terminology

[← Section 12: Reference Appendices](README.md)

Complete English technical glossaries translated from **Appendix A** of both course PDFs.

---

## Part 1: ARM Cortex-M4 & STM32F401 Glossary (A–Z)

*Source: `ARM_Cortex-M4_STM32_Notes.pdf` — Appendix A (55 terms)*

| Term | Meaning |
|---|---|
| **ALU** | Arithmetic Logic Unit — performs arithmetic and logical operations |
| **AHB / APB** | Advanced High-performance Bus / Advanced Peripheral Bus — fast and slow buses from AMBA |
| **AMBA** | Advanced Microcontroller Bus Architecture — ARM's on-chip bus standard |
| **AXI** | Advanced eXtensible Interface — high-performance bus (FPGA / Cortex-A) |
| **Atomic access** | An operation completed in a single indivisible step that cannot be interrupted mid-way |
| **Bit-banding / Bit alias** | Hardware feature mapping every individual bit to a full 32-bit word in an alias region so it can be modified in a single instruction |
| **Bit-banging** | Implementing a communication protocol in software by manually toggling GPIO pins |
| **Bootloader** | Small program that runs first on reset and can load/update the main application |
| **Bus Matrix / Interconnect** | Switch/arbitration fabric connecting bus masters to slaves and resolving conflicts |
| **CCR** | Configuration and Control Register (in `SCB`) — contains `UNALIGN_TRP` and related bits |
| **CI/CD** | Continuous Integration / Continuous Delivery |
| **CMSIS** | Cortex Microcontroller Software Interface Standard — standardized headers and functions from ARM |
| **CONTROL** | Special register containing `nPRIV`, `SPSEL`, and `FPCA` |
| **CSS** | Clock Security System — monitors `HSE` and automatically switches to `HSI` if `HSE` fails |
| **CU** | Control Unit — directs instruction execution and contains the instruction decoder |
| **DDR** | Double Data Rate — transfers data on both clock edges |
| **DMA** | Direct Memory Access — transfers data without CPU intervention |
| **DRAM / SRAM** | Dynamic RAM (capacitor, requires refresh) / Static RAM (transistors, faster) |
| **DWT / FPB / ITM / ETM** | Core debug units: watchpoints / hardware breakpoints / software trace / instruction trace |
| **EEPROM** | Electrically Erasable Programmable ROM — erasable byte by byte |
| **Endianness** | Byte ordering in memory (little-endian: LSB stored at the lowest address) |
| **EXC_RETURN** | Special value placed in `LR` on interrupt entry that tells hardware how to unstack and return |
| **Flash latency (wait states)** | Extra wait cycles inserted when reading Flash at high clock frequencies |
| **FPGA** | Field Programmable Gate Array — reconfigurable hardware programmed in VHDL/Verilog |
| **FPU** | Floating Point Unit |
| **GPR** | General Purpose Registers (`R0–R12`) |
| **Handler / Thread mode** | Execution mode for ISRs/exceptions (`Handler`) vs normal program execution (`Thread`) |
| **Harvard / Von Neumann** | Separate buses for instructions and data (`Harvard`) vs a single shared bus (`Von Neumann`) |
| **HCLK / PCLK** | Clock for the AHB bus (`HCLK`) / clock for the APB bus (`PCLK`) |
| **HSI / HSE / LSI / LSE** | Clock sources: Internal/External × High-speed/Low-speed |
| **IR** | Instruction Register |
| **ISR** | Interrupt Service Routine — function executed when an interrupt occurs |
| **IWDG / WWDG** | Independent / Window Watchdog — resets the MCU if the program hangs |
| **JTAG / cJTAG / SWD** | Debugging protocols (4 pins / compact 2-pin / 2 pins) |
| **LR** | Link Register (`R14`) — stores return address |
| **MCO** | Microcontroller Clock Output — pin that outputs an internal clock signal |
| **Memory-mapped I/O** | Peripherals are assigned addresses in the same address space as memory |
| **MPU** | Memory Protection Unit |
| **MRS / MSR** | Instructions to read (`MRS`) / write (`MSR`) special registers |
| **MSP / PSP** | Main Stack Pointer / Process Stack Pointer |
| **NVIC** | Nested Vectored Interrupt Controller |
| **OpenOCD** | PC-side host software that communicates with a hardware debugger (e.g., ST-Link) |
| **Opcode** | Portion of an instruction specifying the operation to perform |
| **PC** | Program Counter (`R15`) |
| **Pipeline** | Overlapping Fetch / Decode / Execute stages for different instructions |
| **PLL** | Phase Locked Loop — frequency multiplier (`M, N, P, Q` dividers/multipliers) |
| **PPB** | Private Peripheral Bus — internal bus for `NVIC`, `SysTick`, and `MPU` |
| **Prescaler** | Clock frequency divider |
| **Privileged / Unprivileged** | Full hardware access (OS) vs restricted access (application tasks) |
| **RCC** | Reset and Clock Control |
| **Reference Manual** | Vendor document detailing all peripheral registers and hardware logic |
| **RISC / CISC** | Reduced / Complex Instruction Set Computer |
| **RTC** | Real-Time Clock |
| **SCB** | System Control Block — core control and fault registers |
| **Shadow register** | Single register address backed by multiple physical registers (e.g., `UART_DR` → TX / RX) |
| **ST-Link** | STMicroelectronics' debugger/programmer probe |
| **SVC** | Supervisor Call — instruction that raises an exception to request an OS service |
| **SW / SWS** | System clock Switch / Switch Status fields in `RCC_CFGR` |
| **SysTick** | 24-bit timer inside the Cortex-M core used for the OS tick |
| **Thumb / Thumb-2** | Cortex-M instruction sets (`16-bit` / mixed `16+32-bit`) |
| **UDS / XCP / CCP** | Automotive diagnostics and calibration protocols |
| **Vector table** | Table at the start of memory holding the initial `MSP` and exception/IRQ handler addresses |
| **`volatile`** | C keyword preventing the compiler from optimizing away reads/writes (essential for registers) |
| **xPSR** | Program Status Register (`APSR` + `IPSR` + `EPSR`) |

---

## Part 2: OS, RTOS, Zephyr, Peripherals & Automotive Glossary

*Source: `Embedded_Systems_OS_FreeRTOS_ARM.pdf` — Appendix A (48 terms)*

| Term | Meaning |
|---|---|
| **RTOS** | Real-Time Operating System — deterministic, deadline-driven |
| **Task / Thread** | Independent infinite function with its own stack |
| **TCB** | Task Control Block — per-task metadata (`SP`, priority, state) |
| **Context switch** | Saving one task's CPU state and restoring another's |
| **Scheduler** | Chooses which Ready task runs next |
| **Preemption** | Higher-priority task interrupts the currently running task |
| **Round-Robin** | Time-sliced CPU sharing between same-priority tasks |
| **Tick** | Periodic timer interrupt that drives OS time |
| **Idle task** | Lowest-priority task; runs when nothing else is ready |
| **Semaphore** | Counter/flag for signaling or resource counting |
| **Mutex** | Semaphore with ownership (and usually priority inheritance) |
| **Mailbox / Queue** | Inter-task data passing (single latest value / multi-item FIFO) |
| **Priority inversion** | High-priority task blocked by a low-priority task holding a resource while a medium-priority task runs |
| **Priority inheritance / ceiling** | Raising the resource holder's priority to prevent priority inversion |
| **Deadlock** | Tasks waiting on each other forever |
| **Starvation** | Low-priority task never gets CPU time |
| **Re-entrant** | Safe to call concurrently from multiple execution contexts |
| **Critical section** | Code region that must not be interrupted |
| **PendSV** | Lowest-priority exception used for context switching |
| **SVC** | Supervisor Call — enters OS services |
| **Kconfig** | Zephyr/Linux feature configuration system |
| **Devicetree** | Hardware description format used by Zephyr |
| **Overlay** | Application-specific Devicetree additions or overrides |
| **Binding (yaml)** | Schema describing a Devicetree node and its properties |
| **MCAL / HAL** | Microcontroller / Hardware Abstraction Layers |
| **AUTOSAR** | Automotive Open System Architecture software standard |
| **Runnable** | Periodic function scheduled by a simple scheduler |
| **Callback** | Function pointer passed to be invoked later |
| **`volatile`** | Tells the compiler not to optimize away memory accesses |
| **`.data` / `.bss` / `.rodata` / `.text`** | Initialized RAM / zeroed RAM / const in Flash / executable code |
| **Linker script** | Describes the memory layout and section placement for the linker |
| **NVIC** | Nested Vectored Interrupt Controller |
| **`EXC_RETURN`** | `LR` magic value triggering exception return |
| **SysTick** | 24-bit core timer |
| **UART / SPI / I2C** | Serial communication protocols |
| **DMA** | Direct Memory Access |
| **Watchdog** | Timer that resets the MCU if not periodically refreshed |
| **LIN / CAN / CAN FD / FlexRay** | Automotive communication networks |
| **PID (LIN)** | Protected Identifier = 6-bit ID + 2 parity bits |
| **LDF** | LIN Description File |
| **UDS** | Unified Diagnostic Services (ISO 14229) |
| **ISO-TP** | Transport protocol for multi-frame CAN diagnostics |
| **J1939** | Heavy-duty vehicle protocol over CAN (`PGN` / `SPN`) |
| **XCP / CCP / A2L** | Measurement/calibration protocols and description file |
| **ADC / SAR** | Analog-to-Digital Converter / Successive Approximation Register |
| **CSA** | TriCore Context Save Area |
| **ASIL** | Automotive Safety Integrity Level (`QM`, `A–D`) |
| **HIL** | Hardware-in-the-Loop testing |

---

[← Previous: Cheat Sheets](01-Cheat-Sheets.md) | [Next: Notes Corrections Log →](03-Notes-Corrections-Log.md)
