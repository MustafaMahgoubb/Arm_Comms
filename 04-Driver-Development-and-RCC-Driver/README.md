---
tags: [embedded, embedded/drivers, stm32, rcc, moc]
aliases: [Section 4, Driver Development and RCC Driver, STM32 RCC Driver]
course: "04 - Driver Development & RCC Driver"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 4 (Topics 27–35)"
---

# 04 · Driver Development & RCC Driver

From bare-metal toolchain setup to a complete, production-style **STM32F401 RCC driver**: how VS Code, PlatformIO, OpenOCD, ST-Link, Unity unit tests, and CI/CD fit together; AUTOSAR-inspired Pre-build / Link-time / Post-build configuration architectures; clean driver file layering; register access via `#define`, `struct`, and `union` bit-fields; safe bit-masking and verify masks; and full implementations of `RCC_SetSysClk`, `RCC_PLLConfig`, and unified peripheral clock encoding.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Toolchain, Configuration & Driver Structure](01-Toolchain-Configuration-and-Driver-Structure.md) | VS Code/PlatformIO/OpenOCD/ST-Link, CI/CD, Pre-build/Link-time/Post-build configs, driver file layout |
| 02 | [Base Addressing & Bit Masking](02-Base-Addressing-and-Bit-Masking.md) | `#define` vs `struct` vs `union` bit-fields, `volatile`, bit ops, `FIELD_SET` mask insertion, verify mask |
| 03 | [RCC API & Clock Algorithms](03-RCC-API-and-Clock-Algorithms.md) | `rcc.h` API, error status enum, timeout polling, `RCC_SetSysClk` & `RCC_PLLConfig` flowcharts + C code |
| 04 | [Peripheral Clock Encoding](04-Peripheral-Clock-Encoding.md) | Encoding bus + bit in one parameter: 64-bit mask vs. `bus = id / 32`, `bit = id % 32` enum |

**Suggested order:** 01 → 02 → 03 → 04. Each note builds directly on the previous one.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 4) | Note |
|---|---|
| 27. Toolchain & Development Environment | [01 - Toolchain, Configuration & Driver Structure](01-Toolchain-Configuration-and-Driver-Structure.md) |
| 28. Configuration Types (Pre-build / Link-time / Post-build) | [01 - Toolchain, Configuration & Driver Structure](01-Toolchain-Configuration-and-Driver-Structure.md) |
| 29. How to Write a Driver — Steps & File Structure | [01 - Toolchain, Configuration & Driver Structure](01-Toolchain-Configuration-and-Driver-Structure.md) |
| 30. Base Addressing — Accessing Registers from C | [02 - Base Addressing & Bit Masking](02-Base-Addressing-and-Bit-Masking.md) |
| 31. Bit Masking & Mask Insertion | [02 - Base Addressing & Bit Masking](02-Base-Addressing-and-Bit-Masking.md) |
| 32. RCC API Design & Error Handling | [03 - RCC API & Clock Algorithms](03-RCC-API-and-Clock-Algorithms.md) |
| 33. `RCC_SetSysClk` Algorithm | [03 - RCC API & Clock Algorithms](03-RCC-API-and-Clock-Algorithms.md) |
| 34. `RCC_PLLConfig` Algorithm | [03 - RCC API & Clock Algorithms](03-RCC-API-and-Clock-Algorithms.md) |
| 35. Enable Peripheral Clock — Encoding Bus & Bit in One Number | [04 - Peripheral Clock Encoding](04-Peripheral-Clock-Encoding.md) |

</details>

## Driver file architecture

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
                            │  (static helper functions)  │
                            └──────────────┬──────────────┘
                                           │ #include
                                           ▼
                            ┌─────────────────────────────┐
                            │     rcc_prv.h — private     │
                            │  base address, register map │
                            └─────────────────────────────┘

  Arrows = #include (the user sees only rcc.h + the cfg files)
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **Toolchain path**: VS Code + PlatformIO (`Ctrl+Alt+B`, Unity unit tests, static analysis) → **OpenOCD** → **ST-Link driver** → **ST-Link** → **SWD / JTAG / cJTAG** → MCU. **CI/CD** = Continuous Integration / Continuous Delivery (or Deployment), enabled by **CLI** tools.
- **3 Configuration Types** (from AUTOSAR):
  - **Pre-build** (`#define` / `#if` in `*_cfg.h`): smallest code size, must deliver source and recompile on change.
  - **Link-time** (`const struct` + `extern` in `*_cfg.c`, or runtime pointer): pre-compiled `.o`/`.a` deliverable, medium flexibility.
  - **Post-build** (fixed Flash section `.calib`): changeable after build/sale via Debugger, CCP/XCP, or UDS; highest flexibility.
- **Driver file separation**: `rcc.h` (public API/types), `rcc_cfg.h` (pre-build), `rcc_cfg.c` (link-time), `rcc_prv.h` (base address, register struct, masks), `rcc.c` (implementation + `static` helpers).
- **Register access**: `#define` per register, **`struct` mapped to base address** (most common, CMSIS style — keep `RESERVED` gaps and always mark **`volatile`**), or `union` + bit-fields (readable, but compiler-dependent layout).
- **Mask insertion**: `REG = (REG & ~(mask << pos)) | ((val & mask) << pos)` — read into a local variable, modify all fields, and write back once. **Verify mask**: `~(VALID_BITS)` rejects any foreign bit passed by the caller.
- **Safe clock APIs**: Always return an `RCC_enuErrorStatus_t`, poll hardware flags with **`while (!(RCC->CR & flag) && --timeout)`** (never an unbounded `while`), hop to **HSI** before turning off/reconfiguring the PLL, and set **Flash latency (2 WS)** + **APB1 prescaler (`/2`)** before switching to 84 MHz.
- **Peripheral clock encoding**: Number each peripheral as `bus_index * 32 + bit_number` (`AHB1 = 0..31`, `AHB2 = 32..63`, `APB1 = 64..95`, `APB2 = 96..127`), then decode in one function with **`bus = per / 32`** and **`bit = per % 32`**.

</details>
