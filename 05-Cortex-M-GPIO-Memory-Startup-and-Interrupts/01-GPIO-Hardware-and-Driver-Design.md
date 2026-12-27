---
tags: [embedded, embedded/cortex-m, gpio, stm32, drivers, mcal]
aliases: [GPIO Hardware, GPIO Driver Design, Push-Pull vs Open-Drain, BSRR, MODER, SWD Pins]
course: "05 - Cortex-M: GPIO, Memory, Startup & Interrupts"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 3, Topics 1–2"
---

# GPIO Hardware & Driver Design

> [!TIP]
> **TL;DR**: Every STM32 GPIO pin has an **input path** (Pull-up/Pull-down → Schmitt trigger → `IDR`, with Analog bypassing the Schmitt trigger to the ADC) and an **output path** (`BSRR` → `ODR` → AF/DIO mux → Push-Pull or Open-Drain MOSFET driver). In software, clean GPIO drivers pack configuration into a `GPIO_cfg_t` struct, hide register definitions behind an opaque `void*` port handle, and avoid touching `PA13`/`PA14`/`PA15` (SWD/JTAG debug pins).

**Contents**
1. GPIO Hardware Internals (Input & Output Paths)
2. Push-Pull vs. Open-Drain & Electrical Features
3. Key STM32 GPIO Registers
4. GPIO Driver Design: Configuration Struct & Bit-Field Packing
5. GPIO APIs & Passing the Port Handle
6. Application: Building a HAL LED Driver on Top of GPIO

---

## Part 1: GPIO Hardware Internals

**GPIO** stands for **General Purpose Input/Output**. A single MCU pin can be multiplexed into one of three fundamental roles:

- **DIO** (Digital Input/Output) — general software-controlled logic `0` or `1`.
- **AF** (Alternate Function) — routed to an internal peripheral (`UART`, `SPI`, `I2C`, `PWM`, etc.).
- **Analog** — routed directly to an analog peripheral (`ADC` / `DAC`).

```
  ┌────────────────────────────────────────────────────────────────────────────┐
  │                       GPIO Pin Internals (Simplified)                      │
  │                                                                            │
  │  Analog ◄──────────────────────────────────────────────────────────┐       │
  │  (to ADC, bypasses Schmitt trigger)                                │       │
  │                                                                    │       │
  │  ┌─────┐   ┌─────────────────┐                                     │       │
  │  │ IDR │◄──│ Schmitt Trigger │◄──────────────────────────────┐     │       │
  │  └─────┘   │ (clean 0/1,     │     Input Path                │     │       │
  │            │  noise immunity)│                               │     │       │
  │            └─────────────────┘                         ┌─────┴─────┴───┐   │
  │                                                        │  Pull-up /    │   │
  │  ┌──────┐   ┌─────┐   ┌────────┐   ┌───────────────┐  │  Pull-down    ├──► PIN
  │  │ BSRR │──►│ ODR │──►│ AF Mux │──►│ Output Driver │─►│  Resistors    │   │
  │  └──────┘   └─────┘   │DIO / AF│   │ (PMOS + NMOS) │  └───────────────┘   │
  │                       └───▲────┘   └───────────────┘                      │
  │                           │                                               │
  │                     Alt. Function                                         │
  │                    (UART/SPI/PWM)                                         │
  └────────────────────────────────────────────────────────────────────────────┘
```

### Input Path
$$\text{Pin} \rightarrow \text{Pull-up / Pull-down} \rightarrow \text{Schmitt Trigger} \rightarrow \text{IDR (Input Data Register)}$$

- The **Schmitt Trigger** converts a noisy external voltage into a clean digital `0` or `1` using hysteresis, providing noise immunity.
- In **Analog mode**, the signal **bypasses the Schmitt trigger** and goes directly to the `ADC` (disabling the digital input buffer also prevents shoot-through current from intermediate voltages).

### Output Path
$$\text{BSRR (Bit Set/Reset)} \rightarrow \text{ODR (Output Data Register)} \rightarrow \text{Mux (DIO vs. AF)} \rightarrow \text{Output Driver (PMOS + NMOS)} \rightarrow \text{Pin}$$

---

## Part 2: Push-Pull vs. Open-Drain & Electrical Features

| Output Type | How It Works | Notes & Use Cases |
|---|---|---|
| **Push-Pull (PP)** | **PMOS** connects pin to $V_{DD}$ (drives `1`); **NMOS** connects pin to `GND` (drives `0`) | Actively drives both `0` and `1` on its own. Default for LEDs, SPI, UART TX. |
| **Open-Drain (OD)** | Only **NMOS** is active — drives `0` to `GND`, or leaves the pin **floating** (high-Z) for `1` | Requires an internal or external **pull-up resistor** to produce a `1`. Used for **I2C** and shared wired-AND lines. |

### Key Pin & Port Characteristics
- **Pull-up / Pull-down resistors**: Internal switchable resistors that tie an otherwise floating input pin to `3.3 V` or `GND` when nothing external is driving it.
- **FT (Five-volt Tolerant) pins**: Pins that safely tolerate `5 V` input signals even though the STM32 MCU operates at `3.3 V`.
- **16 pins per port**: Each STM32 port (`GPIOA`, `GPIOB`, …) has 16 pins (`0..15`).
  - `MODER` allocates **2 bits per pin** to choose between `Input`, `Output`, `AF`, and `Analog`.
  - `AFR` (`AFRL`/`AFRH`) allocates **4 bits per pin** to select `AF0` through `AF15`.

---

## Part 3: Key STM32 GPIO Registers

> [!NOTE]
> **Essential STM32 GPIO Registers**:
> - `MODER` — Pin mode (2 bits/pin: `00` Input, `01` Output, `10` Alternate Function, `11` Analog)
> - `OTYPER` — Output type (1 bit/pin: `0` Push-Pull, `1` Open-Drain)
> - `OSPEEDR` — Output slew-rate / speed (2 bits/pin)
> - `PUPDR` — Pull-up / Pull-down configuration (2 bits/pin: none / PU / PD)
> - `IDR` — Input Data Register (read-only pin logic levels)
> - `ODR` — Output Data Register (read/write output latches)
> - `BSRR` — Bit Set/Reset Register (**atomic** set/reset of individual pins without a read-modify-write sequence)
> - `AFRL` / `AFRH` — Alternate Function Low (pins 0–7) and High (pins 8–15), 4 bits per pin

---

## Part 4: GPIO Driver Design — Configuration Struct & Bit-Field Packing

A clean MCAL GPIO driver groups all pin parameters into a configuration struct and encodes multiple hardware fields (`Mode`, `PP/OD`, `PU/PD`) into a single `Mode` macro using bit-fields and masks:

```c
typedef struct {
    void *Port;   /* e.g., GPIOA, GPIOB ... */
    u32   Pin;    /* Pin number 0..15       */
    u32   Mode;   /* Encoded combination: IN/OUT/AF/ANALOG + PP/OD + PU/PD */
    u32   Speed;  /* Low / Medium / High / Very High */
} GPIO_cfg_t;

#define GPIO_DIR_MSK          0x03U
#define GPIO_MODE_OUT_PP_PU   0x...U   /* [PU/PD bits][OD/PP bit][mode 2 bits] */

/* Set 2 bits for pin n in MODER: always clear first, then set */
MODER &= ~(3U << (Pin * 2U));
MODER |=  ((Mode & GPIO_DIR_MSK) << (Pin * 2U));
```

**Why pack `Mode` into bit-fields?** Instead of forcing the caller to fill 3 separate struct fields (`Direction`, `OutputType`, `Pull`), one descriptive macro (like `GPIO_MODE_OUT_PP_PU`) carries all three settings, and the driver extracts each field with bitmasks and shifts.

---

## Part 5: GPIO APIs & Passing the Port Handle

### Standard MCAL GPIO APIs
```c
GPIO_enuErr_t GPIO_enuErrInit(const GPIO_cfg_t *cfg);
GPIO_enuErr_t GPIO_enuErrSetPinDir(void *Port, u32 Pin, u32 Dir);
GPIO_enuErr_t GPIO_enuErrSetPinValue(void *Port, u32 Pin, u32 Val);
GPIO_enuErr_t GPIO_enucfgAlternFunc(void *Port, u32 Pin, u32 AF);
```

### How Should the Caller Pass `Port`? (3 Common Approaches + 1 Alternative)

| Option | How It Works | Verdict |
|---|---|---|
| **1. `enum` + base-address array** | `enum { GPIOA, GPIOB, ... }` indexed into `GPIO_BaseAddress[6]` inside the `.c` file | **OK** — simple and encapsulates registers, with a tiny array lookup. |
| **2. Pointer to register `struct`** | Expose `GPIO_reg_t *` directly in the public `.h` file | **Not ideal** — leaks internal register layout details to upper layers. |
| **3. Opaque `void *` handle** | `#define GPIOA ((void *)0x40020000)` in `.h`; cast inside `.c`: `volatile GPIO_reg_t *r = (volatile GPIO_reg_t *)Port;` | **Best** — zero overhead AND the user never sees the register struct. |

- **4th style (Xilinx-style handle creation)**: `GPIO_CreatePIN(&cfg, Port)` — the user fills a config struct, calls a constructor-like function that initializes a handle, and then passes a pointer to that handle to all remaining APIs.

> [!WARNING]
> **STM32F401 Debug Pin Lockout (`PA13`, `PA14`, `PA15`)**:
> On STM32F401, **`PA13` (SWDIO)**, **`PA14` (SWCLK)**, and **`PA15` (JTDI)** are used by the **SWD/JTAG debugger**. If your firmware reconfigures them as regular GPIO, the debugger loses connection and cannot halt or re-flash the MCU.
> **Recovery**: Hold down the **NRST** button (connect-under-reset) while starting the flash operation, then release NRST so the debugger regains control before your code runs.

> [!NOTE]
> **Inline Functions vs. Macros**:
> An `inline` function avoids function-call overhead just like a preprocessor macro, **but is much safer** because the compiler performs full **type checking** and avoids macro side-effect bugs (such as double evaluation of arguments).

---

## Part 6: Application — Building a HAL LED Driver

Upper layers (HAL) never touch GPIO registers directly; they call the MCAL GPIO driver:

```c
void LED_init(void);               /* Loops over LED config array and calls GPIO_enuErrInit() */
void LED_Turnon(u32 LED_name);
void LED_Turnoff(u32 LED_name);
void LED_Toggle(u32 LED_name);
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `ODR |= (1 << pin)` when ISRs also modify other pins on the same port | Read-modify-write on `ODR` is **not atomic** and can lose an ISR's update. Use `BSRR` for single-write atomic bit set/reset. |
| Setting bits in `MODER` with `\|=` without clearing first | Always clear the 2-bit field (`&= ~(3U << (Pin * 2))`) before ORing in the new mode. |
| Reconfiguring `PA13`, `PA14`, or `PA15` as general GPIO on STM32F401 | Avoid these pins for normal I/O; if locked out, flash with **Connect Under Reset** (hold `NRST`). |
| Using Open-Drain without a pull-up resistor | Open-drain cannot drive HIGH; enable internal pull-up or attach an external pull-up resistor. |

---

## Summary

- A GPIO pin supports **DIO**, **Alternate Function**, and **Analog** modes.
- **Input path**: Pin → PU/PD → Schmitt Trigger → `IDR` (Analog bypasses the Schmitt trigger to the ADC).
- **Output path**: `BSRR` → `ODR` → Mux → PMOS/NMOS driver (**Push-Pull** drives 0/1; **Open-Drain** drives 0/floating).
- Key STM32 registers: `MODER`, `OTYPER`, `OSPEEDR`, `PUPDR`, `IDR`, `ODR`, `BSRR`, `AFRL`/`AFRH`.
- Passing `Port` as an opaque `void *` hides register structs from upper layers with zero runtime cost.
- `inline` functions give macro-like speed with compiler type checking.

---

## Check yourself

<details>
<summary>1. Why does the Analog path bypass the Schmitt trigger inside a GPIO pin?</summary>

A Schmitt trigger quantizes the input voltage into a digital `0` or `1` with hysteresis. An ADC needs the raw continuous analog voltage, so the analog signal bypasses the Schmitt trigger directly to the ADC (and disabling the digital buffer also avoids wasted current from mid-rail voltages).

</details>

<details>
<summary>2. What is the difference between Push-Pull and Open-Drain outputs, and which protocol requires Open-Drain?</summary>

**Push-Pull** uses both a PMOS and an NMOS transistor to actively drive HIGH (`1`) and LOW (`0`). **Open-Drain** uses only the NMOS transistor to pull the line LOW (`0`) and leaves it floating (high-Z) for `1`, relying on a pull-up resistor. **I2C** requires Open-Drain so multiple devices can share the bus safely without shorting $V_{DD}$ to `GND`.

</details>

<details>
<summary>3. Why is passing `Port` as `void *` preferred over exposing `GPIO_reg_t *` in the public header?</summary>

Passing `void *` (e.g., `#define GPIOA ((void *)0x40020000)`) keeps the `GPIO_reg_t` struct private inside the `.c` file. Upper layers cannot accidentally bypass the driver and poke hardware registers directly, while the cast inside the driver incurs zero runtime overhead.

</details>

---

## Interview questions

<details>
<summary>1. Why should you use `BSRR` instead of `ODR` to set or clear a GPIO pin in an interrupt-driven system?</summary>

Modifying `ODR` (`GPIOA->ODR |= (1 << 5)`) requires a **read-modify-write** sequence (LDR → ORR → STR). If an interrupt fires between the read and the write and modifies another pin on `GPIOA`, the main context's write overwrites and loses the ISR's change. Writing to `BSRR` is a **single atomic store** (`STR`) that hardware decodes to set (bits 0–15) or reset (bits 16–31) only the specified pins without affecting any other pin.

</details>

<details>
<summary>2. What happens if you accidentally configure `PA13` or `PA14` as GPIO outputs on an STM32, and how do you recover?</summary>

`PA13` (SWDIO) and `PA14` (SWCLK) are the SWD debug interface pins. Reconfiguring them disconnects the debugger so it can no longer attach while the firmware is running. To recover, hold the **NRST** pin low (or select *Connect Under Reset* in the programmer) so the debugger halts the core at reset before user code executes, then erase/re-flash the chip.

</details>

<details>
<summary>3. Explain how a GPIO driver configures a pin's mode in STM32 `MODER` without corrupting neighboring pins.</summary>

Each pin owns 2 bits in `MODER` at bit positions `2 * pin` and `2 * pin + 1`. The driver first clears only those two bits using a shifted 2-bit mask (`MODER &= ~(0x3U << (pin * 2))`), and then writes the new 2-bit value (`MODER |= ((mode & 0x3U) << (pin * 2))`). Reading, masking, and writing back leaves the other 15 pins untouched.

</details>

<details>
<summary>4. What are the advantages of `static inline` functions over `#define` macros in embedded drivers?</summary>

Both eliminate function-call overhead, but `inline` functions enforce **strict C type checking**, evaluate arguments **exactly once** (preventing bugs like `SQUARE(x++)`), respect normal scoping rules, and appear cleanly in debuggers.

</details>

---

## Related

- [Section 05 Index](README.md)
- [02 - Layered Architecture: MCAL, HAL & AUTOSAR](02-Layered-Architecture-MCAL-HAL-AUTOSAR.md)
- [03 - Memory Sections, Volatile & Optimization](03-Memory-Sections-Volatile-and-Optimization.md)
- [06 - Interrupts, NVIC & SysTick Timer](06-Interrupts-NVIC-and-SysTick-Timer.md)
