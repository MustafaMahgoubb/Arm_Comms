---
tags: [embedded, embedded/fundamentals, memory, peripherals, mmio, pmio]
aliases: [SRAM vs DRAM, Flash vs EEPROM, Peripheral Hardware Logic, Shadow Register, Memory-Mapped IO, Port-Mapped IO]
course: "01 - Embedded Systems Fundamentals"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 1, Topics 6–8"
---

# Memory, Peripherals & Memory vs. Port Map

> [!TIP]
> **TL;DR**: Memory splits into **Volatile** (`SRAM` fast/expensive/no refresh for MCUs; `DRAM` dense/cheap/needs refresh for PCs) and **Non-Volatile** (`ROM`, `EEPROM`, `Flash`). Every **Peripheral** consists of **Interface Registers** + **Hardware Logic** (which only runs when clocked). **ARM uses Memory-Mapped I/O**, placing Flash, SRAM, and all peripheral registers inside one unified 32-bit (4 GB) address space accessed with the same `LDR`/`STR` instructions.

| Feature | Memory-Mapped I/O (ARM / STM32) | Port-Mapped I/O (x86 I/O ports) |
|---|---|---|
| Address space | Single shared space (4 GB) | Separate space per type (each starts at `0x0000`) |
| Instructions | Same `LDR` / `STR` for everything | Dedicated `IN` / `OUT` instructions |
| Compiler | Simpler | More complex |
| Debugging | Easier | Harder |

**Contents**
1. Memory Hierarchy & Volatile Memory (SRAM vs. DRAM)
2. DRAM Evolution
3. Non-Volatile Memory (ROM, EEPROM, Flash)
4. Peripherals & Hardware Logic
5. Shadow Registering
6. When Does Hardware Logic Actually Run?
7. Memory Design: Memory-Mapped I/O vs. Port-Mapped I/O

---

## Part 1: Memory Hierarchy & Volatile Memory (RAM)

```
                             ┌────────────┐
                             │   Memory   │
                             └─────┬──────┘
                    ┌──────────────┴──────────────┐
                    ▼                             ▼
          ┌──────────────────┐          ┌───────────────────┐
          │  Volatile (RAM)  │          │   Non-Volatile    │
          │ loses data when  │          │ keeps data without│
          │   power is off   │          │       power       │
          └────────┬─────────┘          └─────────┬─────────┘
             ┌─────┴─────┐                ┌───────┼───────┐
             ▼           ▼                ▼       ▼       ▼
          ┌──────┐    ┌──────┐         ┌─────┐ ┌─────┐ ┌────────┐
          │ SRAM │    │ DRAM │         │Flash│ │ ROM │ │ EEPROM │
          └──────┘    └──────┘         └─────┘ └─────┘ └────────┘
```

### SRAM vs. DRAM

| Property | SRAM (Static RAM) | DRAM (Dynamic RAM) |
|---|---|---|
| Built from | Transistors (flip-flop, ~6 transistors/bit) | 1 Capacitor + 1 transistor per bit |
| Speed | Very high (fastest RAM) | Slower |
| Cost / Area | Expensive (`++`), takes more silicon area | Cheap (`--`), very dense |
| Refresh | **Not needed** | **Periodic refresh required** (capacitor leaks charge) |
| Where it is used | Inside MCUs (STM32), CPU caches | Laptop / smartphone main RAM |

---

## Part 2: DRAM Evolution

| Generation | Key Idea |
|---|---|
| **Asynchronous DRAM** *(written `DoRAM` in raw notes)* | No shared clock with the CPU. Example: 5 µs read, 10 µs write — the processor must wait until the memory finishes. |
| **EDO DRAM** (*Extended Data Out*) | An extension/improvement over async DRAM allowing faster overlapping reads. |
| **SDRAM** (*Synchronous DRAM*) | Synchronized to a shared clock with the processor: 1 read/write per clock cycle. |
| **DDR** (*Double Data Rate*) | Transfers data on **both** clock edges (rising and falling) → **2× throughput** at the same clock frequency. |
| **DDR3 / DDR4 / DDR5** | Higher speed and lower power: each generation lowers the operating voltage, which also makes the circuit **more voltage-sensitive**. |

---

## Part 3: Non-Volatile Memory

- **Flash, ROM, and EEPROM** all retain data without power, at different speeds and erase granularities.
- Programming (writing) non-volatile memory requires **higher voltage / current** internally, which is why code is programmed using a **Debugger / Flash programmer (burner)**.

> [!NOTE]
> **ROM vs. EEPROM vs. Flash** (and STM32F401CC specs):
>
> | Type | Erase Granularity | Typical Use |
> |---|---|---|
> | **ROM** | Not erasable (written at factory) | Fixed bootloader |
> | **EEPROM** | **Byte-by-byte** | Small settings / calibration data that change occasionally |
> | **Flash** | **Sector / Page** (large blocks) | Program code storage |
>
> On the **STM32F401CC (Black Pill)**: **256 KB Flash** (for code) + **64 KB SRAM** (for variables and stack). It has **no real hardware EEPROM** — if you need EEPROM behavior, you emulate it in Flash.

---

## Part 4: Peripherals & Hardware Logic

Every peripheral is composed of two parts:
1. **Memory Interface (Hardware Registers)**: `CR` (Control), `SR` (Status), `DR` (Data).
2. **Hardware Logic**: digital circuits that execute the actual action on external pins (`PA0`, `PA1`, …).

```
┌────┐          ┌──────────────────────────────────────────────────────┐
│    │          │                      Peripheral                      │
│    │          │   ┌─────────────────────────┐                        │
│ MP │◄─sysbus─►│   │   Interface Registers   │                        │
│    │          │   │  ┌───────────────────┐  │    ┌───────────────┐   │
└────┘          │   │  │   CR (control)    │  │    │               ├───┼──► PA0
                │   │  ├───────────────────┤  │◄──►│   Hardware    │   │    (pins)
                │   │  │   SR (status)     │  │    │    Logic      ├───┼──► PA1
                │   │  ├───────────────────┤  │    │               │   │
                │   │  │   DR (data)       │  │    └───────────────┘   │
                │   │  └───────────────────┘  │                        │
                │   └─────────────────────────┘                        │
                │       ▲ Bus Process                  ▲ Action Process│
                └──────────────────────────────────────────────────────┘
```

The CPU **cannot** talk to the hardware logic directly — it only reads and writes the **hardware registers** as if they were memory. The hardware logic then acts on those register values. That is why every peripheral datasheet/reference manual documents two things:
1. What the **hardware logic** does.
2. What the **memory interface (registers)** looks like.

### The Two Processes Inside Hardware Logic

| Process | What It Does |
|---|---|
| **Bus Process** | Senses the system bus on every clock edge (*"is there a bus transaction for me?"*). Handles writes into the peripheral's registers and returns data on reads. |
| **Action Process** | Reads the configuration/data in the registers and performs the real hardware work: drives a pin high, transmits a UART byte, increments a timer, etc. |

---

## Part 5: Shadow Registering

Hardware logic can map **one software address** to **more than one physical register**.

A classic example is the **UART Data Register (`DR`)**:

```
                                   write: DR = x     ┌────────────────────┐
┌───────────────────────────┐ ─────────────────────► │ TX register (phys) │──► TX wire
│  DR @ 0x00                │                        └────────────────────┘
│  (virtual — single addr)  │      read: x = DR      ┌────────────────────┐
└───────────────────────────┘ ◄───────────────────── │ RX register (phys) │◄── last byte
                                                     └────────────────────┘    received
```

`DR` at offset `0x00` is *"virtual"* — it is not a single physical register:
- **Writing** to `UART_DR` routes the byte into the physical **TX register** (to be transmitted on the wire).
- **Reading** from `UART_DR` reads from the physical **RX register** (the last byte received).

```c
UART_DR = 'A';       // write -> goes to the physical TX register (sent on the wire)
char c = UART_DR;    // read  -> comes from the physical RX register (last byte received)
// c != 'A'          // NOT the same physical register!
```

---

## Part 6: When Does Hardware Logic Actually Run?

- In digital design, every synchronous process runs **on a clock edge** (`CLK`). **No clock = no operation.**
- If a peripheral has its clock enabled, its hardware logic is alive (listening to the bus), but if its **Enable bit** in its control register is `0`, it performs no external action.

> [!TIP]
> **Key Takeaway**: To make any STM32 peripheral work, you **must** do two things:
> 1. **Give it a clock** from the **RCC** (*Reset and Clock Control*).
> 2. **Configure and enable it** through its own peripheral registers.
>
> This is why **RCC** is always the very first driver we write.

---

## Part 7: Memory Design — Memory-Mapped I/O vs. Port-Mapped I/O

The **Bus Interconnect** organizes the bus so each slave (Flash, RAM, each peripheral) gets its own address range (`start/base` to `end/high`). There are two ways a CPU can address memory and peripherals:

### Option A: Memory-Mapped I/O (MMIO)

Every component — Flash, RAM, and every peripheral (`DIO`, `UART`, …) — has a **unique address** inside **one unified address space**:

```
                                0xFFFF_FFFF ↑
┌────┐     ┌──────────────────┐  ┌──────────┐
│    │     │                  │  │   UART   │ 0x4000_1000
│ MP │◄───►│ Bus Interconnect │─►├──────────┤
│    │     │(address decoder) │  │   DIO    │ 0x4000_0000
└────┘     └──────────────────┘  ├──────────┤
                                 │   RAM    │ 0x2000_0000
                                 ├──────────┤
                                 │  Flash   │ 0x0000_0000
                                 └──────────┘
```

**Step-by-step trace** (example from the notes — CPU outputs `0x0100`, the first address of RAM in a simplified map):
1. The CPU places `0x0100` on the **Address Bus**.
2. The **Bus Interconnect** compares `0x0100` against the `low` and `high` address bounds of each region.
3. It sees `0x0100` falls inside the **RAM** range → activates the RAM bus.
4. It passes the relative **offset** `0x0000` (relative to RAM's base) to the RAM block.

- With a **32-bit Address Bus**: $2^{32} = 4\text{ GB}$ of addressable locations (`0x0000_0000` to `0xFFFF_FFFF`), 1 byte per address.
- Peripherals are accessed just like normal memory using the **exact same `LDR` / `STR` instructions**. This is what **ARM** uses.

> [!IMPORTANT]
> **Correction on the original notes**: The raw notes wrote *"address = 32KB"*. The correct statement is that the address bus is **32 bits wide**, giving $2^{32} = 4\text{ GB}$ of address space.

---

### Option B: Port-Mapped I/O (PMIO)

Each memory/peripheral domain starts at its **own `0x0000`**, and a **Selector** chooses which bus to activate based on the **instruction itself** (`LOAD` → RAM, `IN` → DIO):

```
                                   ┌───────────────────┐
                               ┌──►│ Flash  0x0000 ... │
┌────┐     ┌──────────────┐    │   └───────────────────┘
│ MP │────►│   Selector   │────┼──►┌───────────────────┐
└────┘     │ LOAD → RAM   │    │   │ RAM    0x0000 ... │
           │ IN   → DIO   │    │   └───────────────────┘
           └──────────────┘    │   ┌───────────────────┐
                               └──►│ DIO    0x0000 ... │
                                   └───────────────────┘
```

### Comparison

| Aspect | Memory-Mapped I/O | Port-Mapped I/O |
|---|---|---|
| Address space | One shared space | Separate space per type |
| Instructions | Same `LDR` / `STR` for everything | Dedicated instructions (`IN` / `OUT`) |
| Compiler | Simpler | More complex |
| Debugging | Easier | Harder |
| Examples | **ARM Cortex-M (STM32)** | **x86** (I/O ports) |

> [!NOTE]
> **AVR hybrid note**: The raw notes mention **AVR** next to Port-Mapped I/O. AVR indeed has dedicated `IN`/`OUT` instructions for I/O registers, *and* those same registers also have addresses inside data memory — making AVR a **hybrid** of both approaches.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Configuring a peripheral's registers before enabling its clock in RCC | Without a clock, the peripheral's **Bus Process** isn't running — writes are silently ignored (or fault). Always enable the RCC clock **first**. |
| Reading back `UART_DR` expecting the byte you just wrote | `UART_DR` is a **shadow register**: writes go to physical `TX`, reads come from physical `RX`. |
| Treating Flash like EEPROM and writing single bytes repeatedly | Flash must be erased in **whole sectors/pages** and has limited erase cycles. Use EEPROM emulation with wear leveling if needed. |
| Saying a 32-bit address bus gives "32 KB" | $2^{32}\text{ bytes} = 4\text{ GB}$ (`0x0000_0000` to `0xFFFF_FFFF`). |

---

## Summary

- **SRAM** (fast, 6T flip-flop, no refresh) is used in MCUs; **DRAM** (1T1C, dense, needs refresh) is used in PCs/phones and evolved Async → EDO → SDRAM → DDR → DDR3/4/5.
- **Non-volatile**: ROM (factory), EEPROM (byte-erasable), Flash (sector/page-erasable). STM32F401CC has 256 KB Flash, 64 KB SRAM, no real EEPROM.
- **Peripheral** = Interface Registers (`CR`, `SR`, `DR`) + Hardware Logic (Bus Process + Action Process). Needs **RCC clock + register enable**.
- **Shadow registering** maps one address to different physical registers on read vs. write (e.g., `UART_DR` → TX/RX).
- **ARM uses Memory-Mapped I/O** (one 4 GB address space, `LDR`/`STR`); **Port-Mapped I/O** uses separate spaces and special `IN`/`OUT` instructions.

---

## Check yourself

<details>
<summary>1. Why do microcontrollers use SRAM instead of DRAM for internal RAM?</summary>

**SRAM** is much faster and requires **no refresh circuitry** (each bit is held in a flip-flop as long as power is applied). MCUs only need tens to hundreds of kilobytes, so SRAM's simplicity, speed, and low standby complexity outweigh DRAM's density advantage.

</details>

<details>
<summary>2. You write `'A'` to `UART_DR` and immediately read `char c = UART_DR;`. Why is `c` not `'A'`?</summary>

Because `UART_DR` uses **shadow registering**: the single address maps to two separate physical registers — writes go to the **TX** register, while reads come from the **RX** register (holding the last received byte).

</details>

<details>
<summary>3. You write the exact right configuration values to `GPIOA` registers on STM32F401, but nothing happens on the pin. What is the first thing to check?</summary>

Whether you **enabled `GPIOA`'s clock in RCC** (`RCC_AHB1ENR`). Without a clock signal, the peripheral's hardware logic does not execute its Bus Process or Action Process.

</details>

---

## Interview questions

<details>
<summary>1. Compare SRAM and DRAM in terms of hardware structure, speed, refresh, and typical usage.</summary>

- **SRAM**: Built from flip-flops (~6 transistors/bit), very fast, expensive/larger area, **no refresh needed** → used for CPU caches and MCU internal RAM.
- **DRAM**: Built from 1 capacitor + 1 transistor per bit, slower, cheap and very dense, **requires periodic refresh** because capacitors leak charge → used for PC/smartphone main memory.

</details>

<details>
<summary>2. What is the difference between Flash and EEPROM, and how do you handle persistent settings on an STM32 that has no EEPROM?</summary>

**EEPROM** can be erased and written **byte-by-byte** and typically supports higher write endurance (100k–1M cycles), ideal for small configuration parameters. **Flash** can only be erased in **sectors/pages** (e.g., 16 KB–128 KB) and has lower endurance (~10k cycles), ideal for firmware code. On STM32F401 (which has no hardware EEPROM), you either use **Flash EEPROM emulation** (reserving two Flash sectors with wear leveling) or connect an **external I2C/SPI EEPROM**.

</details>

<details>
<summary>3. Explain Memory-Mapped I/O vs. Port-Mapped I/O. Why does ARM use MMIO?</summary>

In **Memory-Mapped I/O**, memory and peripheral registers share a single unified address space, so the CPU accesses peripherals with normal `LDR`/`STR` instructions (and C pointers like `*(volatile uint32_t*)0x40020000`). In **Port-Mapped I/O**, I/O devices live in a separate address space accessed via special `IN`/`OUT` instructions. ARM uses MMIO because it keeps the RISC instruction set simple, simplifies compilers, allows standard C pointer/struct register access, and makes debugging straightforward.

</details>

<details>
<summary>4. What is a shadow register? Give a real peripheral example.</summary>

A **shadow register** is a technique where one register address maps to multiple physical hardware registers (or buffers). Examples:
- **UART `DR`**: writing accesses the physical TX shift/data register; reading accesses the physical RX data register.
- **Timer `ARR` (Auto-Reload Register)** with preload enabled: software writes to a preload buffer, and hardware copies it into the active shadow register at the next update event to prevent mid-cycle glitches.

</details>

<details>
<summary>5. Why is RCC always the first driver initialized on an STM32?</summary>

Every peripheral's internal digital hardware logic is synchronous and requires a clock edge to run both its **Bus Process** (accepting register reads/writes) and **Action Process** (driving pins/timers/comms). By default after reset, peripheral clocks are gated off to save power — so you must configure the system clock and enable each peripheral's clock in RCC before accessing its registers.

</details>

---

## Related

- [Section 01 Index](README.md)
- [01 - Big Picture & Microprocessor Internals](01-Big-Picture-and-Microprocessor-Internals.md)
- [02 - Instruction Set, Opcode & Pipeline](02-Instruction-Set-Opcode-and-Pipeline.md)
- [03 - Bus & AMBA Architecture](03-Bus-and-AMBA-Architecture.md)
