---
tags: [embedded, embedded/cortex-m, architecture, mcal, hal, autosar, cots]
aliases: [Layered Architecture, MCAL, HAL, COTS, AUTOSAR, Classic vs Adaptive AUTOSAR, DET]
course: "05 - Cortex-M: GPIO, Memory, Startup & Interrupts"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 3, Topic 3"
---

# Layered Architecture: MCAL, HAL & AUTOSAR

> [!TIP]
> **TL;DR**: Embedded firmware is organized into reusable **COTS** (Component On The Shelf) layers — **APP → Service/OS → HAL → MCAL → MCU** — so swapping an MCU or external peripheral only affects one layer. **AUTOSAR** standardizes this for automotive ECUs with formal **SWS** specs, re-entrancy rules, **DET** error tracing, and two platforms: **Classic** (real-time ECUs) and **Adaptive** (infotainment/ADAS).

**Contents**
1. COTS & The 5-Layer Embedded Stack
2. MCAL & Vendor Headers
3. The Optional (Common/Utility) Layer
4. AUTOSAR Essentials: SWS, Re-Entrancy, DET & Classic vs. Adaptive

---

## Part 1: COTS & The 5-Layer Embedded Stack

**COTS (Component On The Shelf)** is the practice of building every software module as a self-contained, reusable component placed in a well-defined architectural layer:

```
  ┌──────────────────────────────────────────────────────┐   ┌──────────────┐
  │  APP          Application logic (Ignition, Door)     │   │              │
  ├──────────────────────────────────────────────────────┤   │   Optional   │
  │  Service / OS Scheduler, Comm stacks (UDS), OS       │   │    Layer     │
  ├──────────────────────────────────────────────────────┤   │ (accessible  │
  │  HAL          External devices (LED, Buzzer, LCD)    │◄─►│  by ANY      │
  ├──────────────────────────────────────────────────────┤   │  layer: e.g. │
  │  MCAL         MCU peripherals (RCC, GPIO, NVIC, ADC) │   │  Std_Types,  │
  ├──────────────────────────────────────────────────────┤   │  Bit_Util)   │
  │  MCU          Physical silicon hardware              │   │              │
  └──────────────────────────────────────────────────────┘   └──────────────┘
```

| Layer | Responsibility / Content | Examples |
|---|---|---|
| **APP** | High-level application business logic | Ignition system, Door-open warning |
| **Service / OS** | System services, scheduling, communication stacks, diagnostics | OS / Scheduler, UDS diagnostics |
| **HAL** | Hardware Abstraction Layer for **external** board-level devices | LED, Buzzer, Motor, Switch, LCD |
| **MCAL** | **Micro-Controller Abstraction Layer** — HAL for the **MCU's own internal peripherals** | RCC, GPIO, NVIC, UART, ADC, Timers |
| **MCU** | The physical microcontroller hardware | STM32F401 (Cortex-M4 + silicon peripherals) |

**Why layer firmware this way?**
- Changing the microcontroller (e.g., STM32 → NXP) only requires rewriting **MCAL**; **HAL**, **Service**, and **APP** remain unchanged.
- Changing an external board component (e.g., switching from one LCD controller to another) only affects **HAL**.

---

## Part 2: MCAL & Vendor Headers

- **MCAL** owns direct register access to internal MCU peripherals. For example, an `Mcu_Init()` function configures the **RCC** (clocks) and **GPIO** before upper layers run.
- Silicon vendors (such as STMicroelectronics) provide a device header file — e.g., `stm32f401xc.h` — containing `typedef` definitions for every peripheral's **register struct** and its **memory-mapped base address**.

---

## Part 3: The Optional Layer

- An **Optional (Common / Library) layer** sits alongside the stack and **can be accessed by any layer** (APP, Service, HAL, or MCAL).
- Typical examples include standard integer typedefs (`u8`, `u32`), bit-manipulation utilities (`Bit_Util`), and error-code definitions.

---

## Part 4: AUTOSAR Essentials

**AUTOSAR** (AUTomotive Open System ARchitecture) is the industry-standard layered architecture for automotive ECUs. Key concepts:

- **SWS (Software Specification)**: Formal specification document defining every module's exact APIs, types, configuration parameters, and expected behavior.
- **Re-entrant vs. Non-reentrant functions**: Every AUTOSAR API explicitly specifies whether it is **re-entrant** (safe to be called concurrently from multiple tasks or interrupted and re-entered safely) or **non-reentrant** (cannot be safely re-entered while already executing).
- **DET (Default Error Tracer)**: Development-time error-reporting module. When a driver detects an invalid parameter or bad state (e.g., `NULL` pointer or uninitialized module), it reports the error to DET, which catches it and can halt in `while (1)` during debugging so the developer immediately sees the fault.

### Classic AUTOSAR vs. Adaptive AUTOSAR

| Platform | Target Workloads | Examples |
|---|---|---|
| **Classic AUTOSAR** | Hard real-time, **time-sensitive**, deterministic control on standard microcontrollers | Engine ECU, Braking (ABS), Body Control Module (BCM) |
| **Adaptive AUTOSAR** | **Information-heavy**, high-compute, dynamically updatable POSIX/microprocessor systems | Infotainment, ADAS, Autonomous driving |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Letting APP or HAL directly include MCU register addresses | Route all hardware access through MCAL APIs so upper layers stay portable across MCUs. |
| Calling a non-reentrant driver function simultaneously from an ISR and `main()` | Check the module's re-entrancy spec; guard shared state with critical sections or avoid concurrent calls. |
| Leaving DET's `while (1)` trap enabled in production builds without recovery | DET traps are for development/debugging; production builds use DEM (Diagnostic Event Manager) or safe recovery paths. |

---

## Summary

- **COTS** packages firmware into independent, reusable layers: **APP → Service/OS → HAL → MCAL → MCU**.
- **MCAL** abstracts the MCU's internal peripherals (using vendor headers like `stm32f401xc.h`); **HAL** abstracts external components (LED, LCD, Motor, Switch).
- An **Optional layer** can be accessed by any layer in the stack.
- **AUTOSAR** defines **SWS** contracts, **re-entrancy** guarantees, **DET** for development error catching, and separates **Classic** (time-sensitive ECUs) from **Adaptive** (infotainment/ADAS).

---

## Check yourself

<details>
<summary>1. What is the difference between MCAL and HAL?</summary>

**MCAL** (Micro-Controller Abstraction Layer) abstracts the peripherals **inside the MCU** (RCC, GPIO, NVIC, UART, ADC). **HAL** (Hardware Abstraction Layer) abstracts **external devices** connected to the MCU on the PCB (LEDs, switches, buzzers, motors, LCDs) and is built on top of MCAL.

</details>

<details>
<summary>2. What is the purpose of DET in AUTOSAR?</summary>

**DET (Default Error Tracer)** catches development-time API errors (such as passing a `NULL` pointer or calling a driver before initialization) and halts (e.g., in a `while (1)` loop) during debugging so engineers can immediately inspect the call stack and fix the bug.

</details>

<details>
<summary>3. When do you use Classic AUTOSAR vs. Adaptive AUTOSAR?</summary>

Use **Classic AUTOSAR** for deterministic, time-sensitive control ECUs running on microcontrollers (e.g., powertrain, braking, door control). Use **Adaptive AUTOSAR** for information-heavy, high-bandwidth applications running on microprocessors (e.g., infotainment, ADAS).

</details>

---

## Interview questions

<details>
<summary>1. Explain the COTS layered architecture and how it improves portability.</summary>

Firmware is split into **MCU → MCAL → HAL → Service/OS → APP** (plus an Optional utility layer accessible by all). Each layer only calls APIs from the layer directly below it (or the Optional layer). If the project migrates from STM32 to another MCU, only **MCAL** needs to be rewritten — HAL, Service, and APP compile and run unchanged.

</details>

<details>
<summary>2. What is a re-entrant function, and why does AUTOSAR SWS explicitly classify every API as re-entrant or non-reentrant?</summary>

A **re-entrant** function can be interrupted mid-execution and safely called again (by an ISR or another task) before the first invocation finishes, without corrupting shared data. It avoids unsynchronized global/static mutable state. AUTOSAR SWS documents this so integrators know which APIs can be safely called concurrently from multiple runnables or ISRs and which require external locking.

</details>

<details>
<summary>3. Why is the Scheduler placed in the Service/OS layer above HAL rather than inside MCAL?</summary>

The Scheduler orchestrates periodic runnables belonging to **HAL** (e.g., switch debouncing, non-blocking LCD) and **APP** (application state machines). Placing it in the Service layer lets HAL and APP register runnables with it while keeping MCAL purely low-level and hardware-focused (MCAL should not depend on the Scheduler).

</details>

<details>
<summary>4. What does a silicon vendor header file like `stm32f401xc.h` provide to the MCAL layer?</summary>

It provides standardized C `struct` typedefs matching each peripheral's exact register layout (with `volatile` qualifiers and reserved padding) along with `#define` macros for each peripheral's base address and bit masks, so MCAL drivers don't hand-code raw hex addresses.

</details>

---

## Related

- [Section 05 Index](README.md)
- [01 - GPIO Hardware & Driver Design](01-GPIO-Hardware-and-Driver-Design.md)
- [05 - Callbacks, Async, AAPCS & EXC_RETURN](05-Callbacks-Async-AAPCS-and-EXC_RETURN.md)
- [07 - Displays, Scheduler, Debouncing, FSM & V-Model](07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md)
