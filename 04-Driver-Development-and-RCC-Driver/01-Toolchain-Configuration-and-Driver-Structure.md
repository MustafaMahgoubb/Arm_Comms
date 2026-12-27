---
tags: [embedded, embedded/drivers, toolchain, configuration, architecture]
aliases: [Toolchain, PlatformIO, OpenOCD, CI/CD, Pre-build, Link-time, Post-build, Driver Structure]
course: "04 - Driver Development & RCC Driver"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 4, Topics 27–29"
---

# Toolchain, Configuration & Driver Structure

> [!TIP]
> **TL;DR**: A clean embedded workflow connects **VS Code + PlatformIO + OpenOCD + ST-Link** (with **CLI-driven CI/CD** and **Unity** unit tests), separates hardware configuration into **Pre-build**, **Link-time**, or **Post-build** layers (AUTOSAR style), and isolates every driver into public (`*.h`), configuration (`*_cfg.h`/`*_cfg.c`), private (`*_prv.h`), and implementation (`*.c`) files.

**Contents**
1. Toolchain & Development Environment
2. From Laptop to MCU & CI/CD Testing
3. Configuration Types (Pre-build, Link-time, Post-build)
4. How to Write a Driver — Workflow & File Structure

---

## Part 1: Toolchain & Development Environment

**VS Code** serves as the core editor, surrounded by:

- **Extensions** (including AI assistants)
- **CMake** — build system
- **Online IDEs**
- **PlatformIO** — an extension that bundles everything together:

| PlatformIO Feature | Description |
|---|---|
| **USB drivers** | Drivers for the hardware debugger / programmer |
| **Libraries** | STM32Cube (HAL), CMSIS, Arduino |
| **Debug / Upload** | Flashing firmware and live debugging inside VS Code (build shortcut: `Ctrl + Alt + B`) |
| **Static analysis tool** | Analyzes code without running it: variables, functions, RAM and ROM usage, memory sections |
| **Unit test** | Write `test_code` to test each function in isolation and generate a pass/fail report |

### Unit Testing Example (Unity Framework — Built into PlatformIO)

```c
// test/test_main.c (Unity framework - built into PlatformIO)
#include <unity.h>

void test_add(void)
{
    int ret = add(4, 6);
    TEST_ASSERT_EQUAL(10, ret);   // "ASSERT(ret, 10)" -> pass / fail in the report
}

int main(void)
{
    UNITY_BEGIN();
    RUN_TEST(test_add);
    return UNITY_END();
}
```

---

## Part 2: From Laptop to MCU & CI/CD Testing

### Flashing & Debugging Chain

```
  ┌─────────────┐     ┌───────────┐     ┌────────────────┐     ┌──────────────┐     ┌─────────┐
  │  Laptop/PC  │────►│  OpenOCD  │────►│ ST-Link driver │────►│   ST-Link    │────►│   MCU   │
  │  (VS Code)  │     │ (app.exe) │     │   (USB)        │     │ (HW debugger)│     │ (STM32) │
  └─────────────┘     └───────────┘     └────────────────┘     └──────────────┘     └─────────┘
                                                                      JTAG / SWD / cJTAG
```

- On the PC, **OpenOCD (Open On-Chip Debugger)** communicates with the **ST-Link** hardware debugger through the **ST-Link USB driver**, and the ST-Link talks to the MCU over **JTAG / SWD / cJTAG**.
- Every tool comes in two forms: **GUI** (Graphical User Interface) or **CLI** (Command Line Interface). **CLI is what enables automation.**

### CI/CD and Testing Levels

- **CI — Continuous Integration**: On every daily code update, automatically run **build + static analysis + unit tests**.
- **CD — Continuous Delivery / Deployment**: Automatically deliver/deploy the new version once all tests pass.
- **Integration testing**: Inject values inside software to verify that multiple modules behave correctly together.
- **Validation test (HIL — Hardware-in-the-Loop)**: Inject real physical voltages into the system to simulate real sensor inputs.

> [!IMPORTANT]
> **Correction to original lecture notes**:
> The original lecture notes wrote `CD = Continuous Development`. The correct industry term is **Continuous Delivery** (or **Continuous Deployment**).

---

## Part 3: Configuration Types (Pre-build, Link-time, Post-build)

Any well-designed driver must be configurable **without forcing the user to edit the core driver source code**. There are **3 moments** when configuration can be bound (terminology borrowed from **AUTOSAR**: *Pre-compile / Link-time / Post-build*):

### ① Pre-build (Pre-compile) Configuration

Settings are `#define` macros in `*_cfg.h`, and the C preprocessor selects the right code before compilation.

```c
/* LED_cfg.h — the user edits this */
#define LED_PORT   GPIO_PORTA
#define LED_PIN    5

/* LED.c */
#include "LED_cfg.h"

void LED_Init(void)
{
#if defined(LED_PORT) && defined(LED_PIN)
    GPIO_Init(LED_PORT, LED_PIN);
#else
    #error "Please configure LED_PORT and LED_PIN in LED_cfg.h"
#endif
}
```

- **Pros**: Smallest code size and fastest execution (the compiler strips out unused branches).
- **Cons**: Any configuration change requires recompiling, and you **must deliver the source code (`rcc.c`)** to the customer so they can recompile with their settings.

### ② Link-time Configuration

Settings live in a `const struct` (or array of structs) inside `*_cfg.c`, and the driver accesses them via `extern`. The driver itself can be delivered **pre-compiled (`.o` / `.a`)** while the customer only edits `*_cfg.c` and re-links.

```c
/* LED_cfg.h */
typedef struct {
    uint8_t port;
    uint8_t pin;
} LED_Cfg_t;

typedef enum {
    LED_GREEN,
    LED_RED,
    LED_COUNT
} LED_Id_t;

extern const LED_Cfg_t LED_Cfg[LED_COUNT];

/* LED_cfg.c — the user edits only this file */
const LED_Cfg_t LED_Cfg[LED_COUNT] = {
    [LED_GREEN] = { .port = GPIO_PORTA, .pin = 5 },
    [LED_RED]   = { .port = GPIO_PORTB, .pin = 0 },
};

/* LED.c — can be delivered pre-compiled */
void LED_Init(void)
{
    for (uint32_t i = 0; i < LED_COUNT; i++) {
        GPIO_Init(LED_Cfg[i].port, LED_Cfg[i].pin);
    }
}

/* Variant: pass the struct at runtime */
void LED_InitCfg(const LED_Cfg_t *cfg);   /* main(): LED_InitCfg(&myCfg); */
```

- **Pros**: Flexible, supports runtime reconfiguration (if passed as a pointer parameter), and does **not** require delivering driver source code.
- **Cons**: Larger code size (driver must support all possible options) and slightly slower.

### ③ Post-build Configuration

Fixed memory addresses are reserved for configuration parameters, and the firmware reads them at runtime. Even **after the build — and even after the product is sold in the field** — values can be updated without recompiling via:

- **Debugger** (*write on the fly*)
- **Automotive calibration protocols**: **CCP / XCP**
- **Diagnostics**: **UDS (Unified Diagnostic Services)** in a service workshop

```c
/* Reserve a fixed place in Flash for the calibration block (needs a linker-script section) */
__attribute__((section(".calib"))) const LED_Cfg_t LED_PostCfg = { GPIO_PORTA, 5 };
```

### Comparison Summary

| Dimension | Pre-build | Link-time | Post-build |
|---|---|---|---|
| **When decided** | Before compilation | At link time | After build (even in the field) |
| **Mechanism** | `#define` / `#if` | `const struct` + `extern` | Fixed addresses in memory |
| **Code size** | **Smallest** | Larger | Larger |
| **Flexibility** | Lowest | Medium (runtime if passed as param) | **Highest** |
| **Must deliver source?** | **Yes** | No | No |

---

## Part 4: How to Write a Driver — Workflow & File Structure

### 5-Step Driver Development Workflow

1. **Read the Reference Manual** — especially the target peripheral's registers and hardware logic.
2. **Test the registers by hand in the debugger** — write directly to registers via debugger commands and observe the hardware reaction before writing C code.
3. **Create the driver file structure** (shown below).
4. **Extract the Base Address and register offsets** from the Reference Manual.
5. **Design the User API (Interface)** from the requirements — decide what functions the user needs.

### Driver File Architecture

```
                            ┌─────────────────────────────┐
                            │          main.c             │
                            │    (user / application)     │
                            └──────────────┬──────────────┘
                                           │ #include
                                           ▼
                            ┌─────────────────────────────┐
             ┌──────────────│      rcc.h — Interface      │◄──────────────┐
             │ #include     │   API prototypes + types    │     #include  │
             ▼              └──────────────▲──────────────┘               │
  ┌─────────────────────┐                  │                   ┌──────────┴──────────┐
  │      rcc_cfg.h      │                  │ #include          │      rcc_cfg.c      │
  │  pre-build options  │                  │                   │  link-time config   │
  └─────────────────────┘                  │                   └─────────────────────┘
                                           │
                            ┌──────────────┴──────────────┐
                            │           rcc.c             │
                            │     implements the API      │
                            └──────────────┬──────────────┘
                                           │ #include
                                           ▼
                            ┌─────────────────────────────┐
                            │     rcc_prv.h — private     │
                            │  base address, register map │
                            └─────────────────────────────┘

  Arrows = #include (the user sees only rcc.h + the cfg files)
```

| File | Contents |
|---|---|
| **`rcc.h`** | Public user interface: API prototypes, `enums`, `types` — well commented (the only driver header the user includes) |
| **`rcc_cfg.h`** | Pre-build configurations (`#define`) |
| **`rcc_prv.h`** | Private information: base address, register map/addresses, bit masks, private helper declarations |
| **`rcc.c`** | Implements the public API |
| **`rcc_prv.c`** | Implements private helper code *(optional)* |
| **`rcc_cfg.c`** | Implements link-time configuration (`const` structs) |
| **`main.c`** | User application: includes **only `rcc.h`** |

> [!NOTE]
> **Best Practice**: Do not expose helper functions in a header file at all — declare them **`static`** directly inside `rcc.c`. That enforces **encapsulation** (nothing outside `rcc.c` can call them) and allows the compiler to **inline** them.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Putting hardware register addresses or private bit masks inside `rcc.h` | Keep all register maps and private masks in `rcc_prv.h` so user code cannot accidentally couple to hardware internals. |
| Making users edit `rcc.c` to change clock settings | Isolate all user-editable options in `rcc_cfg.h` (pre-build) or `rcc_cfg.c` (link-time). |
| Declaring internal helper functions without `static` | Mark private helpers `static` inside `rcc.c` to prevent symbol collisions and enable compiler inlining. |
| Confusing Integration testing with Validation (HIL) testing | Integration testing injects values in *software* across modules; Validation/HIL injects *real physical voltages/signals* into the hardware. |

---

## Summary

- **Toolchain**: VS Code + PlatformIO + OpenOCD + ST-Link (`SWD`/`JTAG`); **CLI** powers **CI/CD** (Continuous Integration / Continuous Delivery or Deployment) with static analysis and **Unity** unit tests.
- **Configuration types**: **Pre-build** (`#define`, smallest, requires source), **Link-time** (`const struct` + `extern`, pre-compiled delivery), **Post-build** (fixed Flash `.calib` section, tunable via Debugger/CCP/XCP/UDS).
- **Driver workflow**: Read Reference Manual → test registers in debugger → create layered files (`rcc.h`, `rcc_cfg.h/c`, `rcc_prv.h`, `rcc.c`) → map base/offsets → design user API.

---

## Check yourself

<details>
<summary>1. Which configuration type lets a vendor ship a driver as a pre-compiled .a library while still letting the customer change pin mappings?</summary>

**Link-time configuration** (or **Post-build configuration**). The vendor ships `driver.o` / `driver.a` + `driver.h` + `driver_cfg.h`, and the customer edits `driver_cfg.c` (`const` struct) and links it with the library — no driver source code needed.

</details>

<details>
<summary>2. Why is a CLI (Command Line Interface) essential for CI/CD even when developers use a GUI IDE?</summary>

CI/CD servers run headless automated pipelines on every commit (build + static analysis + unit tests + deploy). Only CLI tools can be scripted and executed non-interactively by a build server.

</details>

<details>
<summary>3. Why is it better to place private helper functions as `static` inside `rcc.c` instead of declaring them in `rcc_prv.h`?</summary>

`static` restricts linkage to `rcc.c` (true encapsulation — external files cannot call or collide with them) and gives the compiler full visibility to **inline** them cleanly.

</details>

---

## Interview questions

<details>
<summary>1. Compare Pre-build, Link-time, and Post-build configuration in automotive/embedded drivers (AUTOSAR).</summary>

- **Pre-build (`#define` / `#if`)**: Resolved by the preprocessor. Produces the smallest and fastest code, but requires shipping source code and recompiling on every change.
- **Link-time (`extern const struct`)**: Resolved by the linker. Allows shipping pre-compiled object/archive files (IP protection) while customers modify `*_cfg.c`, at a slight code-size/speed cost.
- **Post-build (fixed Flash section `.calib`)**: Resolved after build or in the field without recompiling, using debuggers, **CCP/XCP** calibration tools, or **UDS** diagnostics. Highest flexibility, largest footprint.

</details>

<details>
<summary>2. What is the role of OpenOCD vs. ST-Link in flashing and debugging an STM32?</summary>

**OpenOCD** is host-side PC software that speaks GDB on one side and translates debug commands into USB packets via the ST-Link driver. **ST-Link** is the physical hardware debugger probe that translates those USB commands into electrical **SWD / JTAG** signals connected to the STM32's debug port.

</details>

<details>
<summary>3. Why should you test hardware registers manually in a debugger before writing C driver code?</summary>

Writing directly to registers in the debugger immediately verifies your understanding of the Reference Manual (base address, bit positions, clock gating, hardware flags) without confounding C bugs like pointer errors, wrong struct offsets, or compiler optimizations.

</details>

<details>
<summary>4. What is the difference between Unit Testing, Integration Testing, and HIL Validation Testing?</summary>

- **Unit testing** (e.g., Unity): Tests a single C function in isolation with mocked dependencies and assertions (`TEST_ASSERT_EQUAL`).
- **Integration testing**: Injects software values/events across multiple coupled modules to verify their interaction.
- **Validation / HIL (Hardware-in-the-Loop)**: Injects real physical electrical signals (voltages, PWM, CAN frames) into the real ECU hardware to validate full-system behavior.

</details>

---

## Related

- [Section 04 Index](README.md)
- [02 - Base Addressing & Bit Masking](02-Base-Addressing-and-Bit-Masking.md)
- [03 - RCC API & Clock Algorithms](03-RCC-API-and-Clock-Algorithms.md)
- [03 - STM32F401 RCC Registers](../03-RCC-and-Clock-System/03-STM32F401-RCC-Registers.md)
