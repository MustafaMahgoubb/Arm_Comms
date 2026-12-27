---
tags: [embedded, arm, cortex-m4, debugging, swd, jtag, stm32f401, black-pill, datasheet]
aliases: [Debugging, SWD vs JTAG, STM32F401CC Documents, Black Pill, RM0368, PM0214]
course: "02 - ARM Cortex-M4 Architecture"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 2, Topics 20–21"
---

# Debugging & STM32F401CC Documents

> [!TIP]
> **TL;DR**: An external probe (like **ST-Link** with **OpenOCD**) translates PC IDE commands into **SWD** (2 pins + `nRST`, half-duplex, standard on STM32) or **JTAG** (4 pins + `nRST`, full-duplex) on shared pins `PA13`/`PA14`/`PB3`. To write drivers for the **STM32F401CC Black Pill** (84 MHz, 256 KB Flash, 64 KB SRAM, **25 MHz** HSE crystal), you need three documents: **Datasheet** (pinout/hardware), **Reference Manual `RM0368`** (peripherals/registers), and **Programming Manual `PM0214`** (Cortex-M4 core).

| Document | Contains | When to Open |
|---|---|---|
| **Datasheet** | Pinout, hardware connections, electrical specs, high-level features | Read **first** to learn what the chip has and what each pin does |
| **Reference Manual (`RM0368`)** | Peripheral hardware logic, register map, every address & bit-field | Your **main reference** when writing drivers (`RCC`, `GPIO`, `UART`, …) |
| **Programming Manual (`PM0214`)** | Core internals: `NVIC`, `SysTick`, `MPU`, special registers, instruction set | When working with **Cortex-M4 core** features |

**Contents**
1. The Debugging Chain & Protocols (JTAG, cJTAG, SWD)
2. SWD / JTAG Pinout & STM32 Shared Pins
3. Debugger Features, Tracing & Host Drivers
4. STM32F401CC ("Black Pill") & The Three Essential Documents

---

## Part 1: The Debugging Chain & Protocols

```
  ┌───────────────────┐    USB / ETH / PCI    ┌──────────────────┐    SWD / JTAG    ┌───────────────┐
  │    PC / Laptop    │◄─────────────────────►│     Debugger     │◄────────────────►│      MCU      │
  │   IDE + OpenOCD   │                       │    (ST-Link)     │                  │   STM32F401   │
  └───────────────────┘                       └──────────────────┘                  └───────────────┘
                  the debugger translates PC commands into SWD/JTAG on the target pins
```

Three hardware debugging protocols exist for ARM targets:

| Protocol | Full Name | Pin Count | Notes |
|---|---|---|---|
| **JTAG** | Joint Test Action Group | `4` (+ `nRST`) | Full-duplex, higher cost (`++`), supported on Cortex-M4 |
| **cJTAG** | Compact JTAG | `2` (half) or `4` (full) | Compact version of JTAG |
| **SWD** | Serial Wire Debug | `2` (+ `nRST`) | Half-duplex, cheaper, slightly slower — **most popular with STM32**, supported on Cortex-M4 |

> [!IMPORTANT]
> **Correction on original notes**: The original notes expanded JTAG as *"Joint Test Access Group"*. The official expansion is **Joint Test Action Group**.

---

## Part 2: SWD / JTAG Pinout & STM32 Shared Pins

| SWD Pin | JTAG Pin | Function |
|---|---|---|
| `SWCLK` | `TCK` | Debug clock |
| `SWDIO` | `TMS` | **SWD**: bidirectional data in/out on one wire. **JTAG**: `TMS` selects JTAG state/commands |
| — | `TDI` | Data input (to target) |
| `SWO` | `TDO` | **JTAG**: data output. **SWD**: `SWO` outputs serial trace data |
| `nRST` | `nRST` | Hardware reset — **active low** (negative logic: low = reset) |

> [!NOTE]
> **STM32 Shared Debug Pins (`SWJ-DP`)**: On STM32, SWD and JTAG share the same physical pins:
> - **`PA13`** = `SWDIO` / `TMS`
> - **`PA14`** = `SWCLK` / `TCK`
> - **`PB3`** = `SWO` / `TDO`
>
> **Never repurpose `PA13` or `PA14` as ordinary GPIO** unless you intentionally want to disable debugging — otherwise you will lock out the debugger and must use **"Connect Under Reset"** to recover the chip!

> [!WARNING]
> **Cable Length & Clock Speed**: The higher the debug `CLK` frequency, the shorter your jumper wires must be; long wires pick up interference and cause connection failures. If the debugger fails to connect reliably, **lower the SWD clock speed**.

---

## Part 3: Debugger Features, Tracing & Host Drivers

### Core Debugger Capabilities

1. **Download executable**: flashes `.elf`, `.hex`, `.axf`, `.out`, or `.bin` images into MCU Flash.
2. **Stepping**: execute one **assembly instruction** at a time, or one **C source line** at a time (which may span several assembly instructions).
3. **Halt / Pause**: freeze the core in Debug state.
4. **Breakpoint**: halt execution automatically at a chosen code address/line.
5. **Watchpoint**: monitor a variable/address and halt whenever it is read or written.
6. **Watch processor registers**: inspect `R0–R15`, `xPSR`, `CONTROL`, etc. *(requires the processor to be halted in Debug state)*.
7. **Watch memory & peripheral registers**: inspect RAM, Flash, and MMIO peripheral registers.
8. **Write on the fly**: modify RAM or peripheral registers live during debugging. *(Note: this is the exact attack vector a hacker exploits if the debug port is left unlocked in production — commercial products disable it using **Readout Protection**.)*
9. **Trace (SW Trace / SW Viewer)**: `printf`-like live output **without halting** the CPU (requires `CLK` + `SWO`).

### Additional IDE / Debugger Features

- **Var log / Snooper**: logs every change to a variable with a **timestamp** (elapsed time since program start) and can plot it as a graph *(e.g., available on Tiva C toolchains)*.
- **Scripting feature**: automates **software validation** to verify expected outputs automatically.

### Tracing Protocols

1. **SW Trace (Serial Wire Viewer / `SWO`)** — needs the `SWO` pin:
   - With **SWD**: `SWCLK` + `SWDIO` + `SWO` (`SW Trace IO`)
   - With **JTAG**: `TCK` + `TDI` + `TDO` + `TMS` (`SWO` is multiplexed on `TDO`)
2. **Multi-pin Trace (Parallel Trace Port)**: 4 trace data pins (`D0–D3`) + trace clock — **much faster** than `SWO`, usable alongside either SWD or JTAG.

### PC Host Driver / Software

- **STM32 (ST-Link)** → **OpenOCD** (or ST's GDB server)
- **TI Tiva C** → **Stellaris ICDI driver**

---

## Part 4: STM32F401CC ("Black Pill") & The Three Essential Documents

Our target board is the **"Black Pill"** built around the **`STM32F401CCU6`**:

- **Core**: ARM **Cortex-M4F** up to **84 MHz**
- **Flash**: **256 KB**
- **SRAM**: **64 KB**

To write bare-metal drivers for any peripheral, you must know how to navigate **three official documents** — each answers a different question:

| Document | What Is Inside | When to Consult |
|---|---|---|
| **Datasheet** | Hardware connections, pinout, alternate functions, electrical specs, high-level features | Read **first** to see what peripherals the chip has and which pin maps to what |
| **Reference Manual (`RM0368`)** | Peripheral technical details, hardware block diagrams, register addresses, every bit-field | **Most important document** while writing any peripheral driver (`RCC`, `GPIO`, `UART`, …) |
| **Programming Manual (`PM0214`)** | Cortex-M4 core internals: `NVIC`, `SysTick`, `MPU`, special registers, instruction set | Whenever configuring **core-level** features |

> [!NOTE]
> **Two Sources for the Cortex-M4 Programming Manual**: Both **ARM** (*Cortex-M4 Generic User Guide*) and **ST** (**`PM0214`**) publish a programming manual for Cortex-M4. ST's **`PM0214`** is more complete and easier to read because it is tailored directly to STM32 microcontrollers.

> [!WARNING]
> **Watch Out — Black Pill Crystal Frequency**: Genuine STM32F401 Black Pill boards carry a **25 MHz HSE crystal** (NOT 24 MHz!). Always physically check the crystal markings on your board before calculating **PLL** multipliers/dividers!

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Configuring `PA13` or `PA14` as GPIO output/input | Those are `SWDIO` and `SWCLK`; reassigning them breaks ST-Link access until you hold `nRST` (**Connect Under Reset**). |
| Leaving the debug port open in a shipped commercial product | Enable **Readout Protection (RDP)** so attackers cannot read Flash or "write on the fly" over SWD. |
| Searching the Datasheet for `GPIOx_MODER` bit-fields | The Datasheet only has pinouts and electrical specs; register bit-fields live in the **Reference Manual (`RM0368`)**, and core registers (`SysTick`, `NVIC`) live in **`PM0214`**. |
| Assuming the Black Pill HSE crystal is 8 MHz or 24 MHz | Genuine Black Pill boards use a **25 MHz** HSE crystal; verify the crystal on your board before configuring the PLL. |

---

## Summary

- **SWD** (2 pins: `PA13` `SWDIO`, `PA14` `SWCLK` + `nRST`) is the standard STM32 debug interface; **JTAG** (Joint Test Action Group) uses 4 pins (`TCK`, `TMS`, `TDI`, `TDO`). Keep wires short or lower SWD clock speed if unstable.
- Debuggers support flashing, stepping, halt, breakpoints, watchpoints, register/memory inspection, live write-on-the-fly (lock with Readout Protection in production), and non-intrusive tracing (**`SWO`** on `PB3` or 4-pin parallel trace).
- **STM32F401CCU6 (Black Pill)**: Cortex-M4F @ 84 MHz, 256 KB Flash, 64 KB SRAM, **25 MHz** HSE crystal.
- Three documents: **Datasheet** (pinout/specs) → **RM0368** (vendor peripherals/registers) → **PM0214** (Cortex-M4 core).

---

## Check yourself

<details>
<summary>1. Why is SWD preferred over JTAG on most STM32 boards, and which STM32 pins does it use?</summary>

**SWD** requires only **2 signal pins** (`SWDIO` on `PA13`, `SWCLK` on `PA14`, plus optional `nRST` and `PB3` `SWO`) instead of JTAG's 4 pins, saving precious MCU pins and PCB routing cost while still providing full Cortex-M4 debugging.

</details>

<details>
<summary>2. You accidentally reconfigured `PA13` and `PA14` as GPIO outputs and now ST-Link cannot connect. How do you recover the MCU?</summary>

Hold the MCU in reset using **`nRST`** (or enable **"Connect Under Reset"** in STM32CubeProgrammer / OpenOCD) so the debugger attaches before your firmware runs and reconfigures `PA13`/`PA14`, then erase or reflash the chip.

</details>

<details>
<summary>3. Which STM32 document should you open to find (a) which pin is `USART1_TX`, (b) the bit layout of `RCC_AHB1ENR`, and (c) the register layout of `SysTick`?</summary>

- (a) `USART1_TX` pin mapping → **Datasheet**
- (b) `RCC_AHB1ENR` register bits → **Reference Manual (`RM0368`)**
- (c) `SysTick` core registers → **Programming Manual (`PM0214`)**

</details>

---

## Interview questions

<details>
<summary>1. Compare JTAG, cJTAG, and SWD in terms of pin count, duplex mode, and typical use on Cortex-M.</summary>

- **JTAG** (Joint Test Action Group): 4 pins (`TCK`, `TMS`, `TDI`, `TDO`) + `nRST`, full-duplex, supports boundary-scan/daisy-chaining, higher pin/cost overhead.
- **cJTAG** (Compact JTAG): compressed JTAG using 2 pins (half-duplex) or 4 pins (full-duplex).
- **SWD** (Serial Wire Debug): ARM-specific 2-pin (`SWCLK`, `SWDIO`) + `nRST` half-duplex protocol; lower pin count and cost, standard for Cortex-M / STM32.

</details>

<details>
<summary>2. What is the difference between `SWO` tracing and stepping/breakpoints when debugging real-time firmware?</summary>

Breakpoints and stepping **halt the CPU** (entering Debug state), which breaks real-time timing (e.g., motor PWM, UART/CAN timeouts, watchdogs). **`SWO` (Serial Wire Output)** streams ITM trace messages (`printf`-like logs) out of `PB3` **without halting execution**, preserving real-time behavior.

</details>

<details>
<summary>3. Why is the debugger's "write on the fly" capability a security concern in production devices, and how is it mitigated?</summary>

If SWD/JTAG remains enabled in a shipped product, an attacker can attach a probe to dump proprietary Flash firmware or modify RAM/peripheral registers live ("write on the fly"). Manufacturers mitigate this by enabling **Readout Protection (RDP)** (e.g., RDP Level 1/2 on STM32) before shipping.

</details>

<details>
<summary>4. You need to bring up a brand-new STM32 MCU you have never used before. In what order do you read its three official documents, and why?</summary>

1. **Datasheet**: verify package pinout, power/clock limits, Flash/SRAM size, and peripheral alternate-function pin mappings.
2. **Reference Manual (`RM0368`)**: read the `RCC`, `GPIO`, and target peripheral chapters to get base addresses, clock-enable bits, and register bit-fields.
3. **Programming Manual (`PM0214`)**: consult when configuring Cortex-M4 core features (`NVIC`, `SysTick`, `MPU`, `SCB`, fault handlers, or assembly).

</details>

---

## Related

- [Section 02 Index](README.md)
- [01 - ARM History, Profiles & Cortex-M4 Internals](01-ARM-History-Profiles-and-Cortex-M4-Internals.md)
- [03 - Processor States, Modes & Instruction Sets](03-Processor-States-Modes-and-Instruction-Sets.md)
- [04 - Register Bank, Stack & Special Registers](04-Register-Bank-Stack-and-Special-Registers.md)
