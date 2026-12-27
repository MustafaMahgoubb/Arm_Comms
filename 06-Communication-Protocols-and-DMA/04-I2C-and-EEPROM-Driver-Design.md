---
tags: [embedded, embedded/comms, i2c, eeprom, open-drain, driver-design]
aliases: [I2C, Inter-Integrated Circuit, Clock Stretching, I2C Arbitration, EEPROM, ACK Polling]
course: "06 - Communication Protocols & DMA"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 4, Topics 9–10"
---

# I²C & EEPROM Driver Design

> [!TIP]
> **TL;DR**: **I²C** is a synchronous, half-duplex, multi-master/multi-slave 2-wire bus (`SDA`, `SCL`) using **open-drain outputs + pull-up resistors** to create **wired-AND** logic — enabling hardware **clock stretching** and lossless **multi-master arbitration**. An **I²C EEPROM** stores data in floating-gate pages where writing requires **erasing to `1`s then programming `0`s** (~`10 ms`), so production drivers use **ACK polling**, **Write & Verify**, and a non-blocking **Runnable state machine**.

| Concept | Key Mechanic |
|---|---|
| **I²C Physical Layer** | `SDA` + `SCL` open-drain with pull-ups (`Rp` to `3.3 V`) → wired-AND (`0` beats `1`) |
| **Framing** | `START` (`SDA↓` while `SCL=1`) · `7b Addr + R/W` · `ACK(0)/NACK(1)` · `Data` · `STOP` (`SDA↑` while `SCL=1`) |
| **EEPROM Write** | Internal erase page (`1`s) → write (`0`s), takes ~`10 ms`; exceeding page size wraps around |
| **EEPROM Read** | Dummy write (`Addr + W` + `MemAddr`) → **Repeated Start** → `Addr + R` → `Data…` → `NACK` → `STOP` |

**Contents**
1. I²C Overview & Why Open-Drain?
2. I²C Frame Format and Signaling Rules
3. I²C Features, Arbitration, and Failure Modes
4. Reserved I²C Addresses & 10-Bit Addressing
5. EEPROM Internals (Pages, Blocks, Erase-Before-Write)
6. I²C EEPROM Write/Read Frames, Page Wrap, and ACK Polling
7. Non-Blocking EEPROM Driver Architecture

---

## Part 1: I²C Overview & Why Open-Drain?

**I²C (Inter-Integrated Circuit)**, developed by Philips, is widely used to connect sensors and EEPROMs to an MCU over **just two wires** (`SDA` data + `SCL` clock, plus `GND`).

- **Characteristics**: Synchronous, **half-duplex**, **multi-master / multi-slave**, short bus distance (~`40 cm`), pull-up resistors (`Rp`) to `3.3 V` on both lines.

```
         3.3V ────┬────────┬────
                 [Rp]     [Rp]   (external pull-up resistors)
                  │        │
  SDA ────────────┼────────┼──────┬──────────┬──────────  (open-drain
  SCL ────────────┼────────┼────┬─┼────────┬─┼──────────   wired-AND)
                  │        │    │ │        │ │
              ┌───┴────────┴─┐ ┌┴─┴────┐ ┌─┴─┴────┐
              │     MCU      │ │Sensor │ │ EEPROM │
              └──────────────┘ └───────┘ └────────┘
```

### Why Open-Drain Instead of Push-Pull?

| Logic Level | Push-Pull | Open-Drain |
|---|---|---|
| **`1` (High)** | Actively driven to `3.3 V` | **Floating** (released; pull-up resistor `Rp` pulls the line High) |
| **`0` (Low)** | Actively driven to `GND` | Actively pulled to `GND` |

- **Wired-AND safety**: Because no device ever actively drives `3.3 V`, two devices transmitting opposite levels simultaneously **cannot cause a short circuit** — any device pulling low forces the entire bus to `0` (`0` is dominant).
- **Bus monitoring**: A master can read back `SDA` while transmitting; if it releases the line (`1`) yet reads `0`, it immediately knows another master is driving the bus (**arbitration**).
- **Internal pull-ups**: You may enable internal MCU pull-ups on **at most one** MCU on the bus (so the bus is referenced to a single supply rail; external `Rp` resistors are standard).

---

## Part 2: I²C Frame Format and Signaling Rules

```
  ┌───────┬───────────────┬─────┬──────────┬─────┬───┬──────────┬──────────┬──────┐
  │ Start │ Addr (7b)+R/W │ ACK │ Data (8b)│ ACK │ … │ Data N   │ ACK/NACK │ Stop │
  │ SDA↓  │  7-bit + 1b   │  0  │  8 bits  │  0  │   │  8 bits  │  0 / 1   │ SDA↑ │
  │ SCL=1 │               │     │          │     │   │          │          │ SCL=1│
  └───────┴───────────────┴─────┴──────────┴─────┴───┴──────────┴──────────┴──────┘
```

- **`START` condition**: `SDA` transitions **High → Low** (`SDA↓`) while `SCL` is **High**.
- **`STOP` condition**: `SDA` transitions **Low → High** (`SDA↑`) while `SCL` is **High**.
- **Data validity rule**: `SDA` may only **change** while `SCL` is **Low**, and is **sampled** while `SCL` is **High**.
- **Idle time**: The bus must remain idle for at least **2 clock cycles** before a `START` condition.
- **`ACK` / `NACK`**:
  - **`ACK = 0`** (receiver pulls `SDA` Low); **`NACK = 1`** (`SDA` left High).
  - Always driven by the **receiver** (the slave ACKs when the master writes; the master ACKs/NACKs when the master reads).
- **7-bit addressing**: Supports up to $2^7 = 128$ total addresses (112 usable after subtracting the 16 reserved addresses).
- **Throughput**: I²C has no fixed payload-efficiency percentage because a single frame has **no maximum data length** (each byte incurs 1 ACK bit, plus address/start/stop overhead).

---

## Part 3: I²C Features, Arbitration, and Failure Modes

| # | Feature / Issue | Explanation |
|---|---|---|
| **①** | **Clock Stretching** | A slow slave can hold **`SCL` Low** after a byte to pause the master until the slave is ready for the next bit/byte. |
| **②** | **Multi-Master Arbitration** | When two masters start simultaneously, wired-AND (`0` beats `1`) resolves contention without corrupting the winner's frame. Any master that sends `1` but reads `0` on `SDA` **loses arbitration** and immediately stops transmitting. Priority order: **smaller Address** → **`R/W` (Write `0` beats Read `1`)** → **smaller Data**. |
| **③** | **Bus Starvation** | If a master continuously issues **Repeated Start** instead of `STOP` (even after a `NACK` followed by Repeated Start), it never releases the bus, starving all other masters. |
| **④** | **Defected Node** | A single faulty node holding `SDA` or `SCL` stuck Low locks up the **entire bus**. |
| **⑤** | **Short Wire Limit** | Limited to roughly **`40 cm`** due to bus capacitance, pull-up rise times, and high clock frequencies. |

---

## Part 4: Reserved I²C Addresses & 10-Bit Addressing

| 7-Bit Address | Reserved Purpose |
|---|---|
| `0000 000` | **General Call** (broadcast to all devices on the bus) |
| `0000 001` | **CBUS** legacy compatibility |
| `0000 1xx` | **High-Speed mode** (`Hs-mode`) master code |
| `1111 0xx` | **10-bit addressing** prefix |
| `0000 xxx` / `1111 xxx` | Reserved range — **cannot** be assigned as ordinary 7-bit slave addresses |

### 10-Bit Addressing Frame

```
  Start │ 11110 A9 A8 (W) │ ACK │ A7..A0 │ ACK │ Repeated Start │ 11110 A9 A8 (R) │ ACK │ Data …
```

---

## Part 5: EEPROM Internals (Pages, Blocks, Erase-Before-Write)

**EEPROM (Electrically Erasable Programmable ROM)** is **non-volatile** 8-bit memory organized into **pages** (e.g., `16 bytes`) and **blocks** (e.g., `256 bytes`), commonly used to store odometers, usage history, and fault/defect logs.

- **Physical cell**: A **floating-gate transistor** storing trapped electrical charge.
- **Reading**: Fast and straightforward.
- **Writing (Erase-before-Write)**:
  1. **Erase page** — sets all bits in the page to **`1`**.
  2. **Write** — can only program bits from `1` → **`0`**.
  - An internal hardware latch performs both steps automatically when you write a byte — however, **if power is lost between the erase and the write, data is corrupted**.
- **Write latency**: Internal erase + write takes roughly **`10 ms`** ⇒ software must use a **Runnable (state machine)** instead of busy-waiting.

---

## Part 6: I²C EEPROM Write/Read Frames, Page Wrap, and ACK Polling

### Write Frame

```
  Start │ 1010 A2 A1 A0 + W │ ACK │ Mem Addr (A7..A0) │ ACK │ Data (auto-inc) │ ACK │ … │ Stop
```

### Read Frame (Random / Sequential Read)

```
  Start │ 1010 A2 A1 A0 + W │ ACK │ Mem Addr │ ACK │ Repeated Start │ 1010 A2 A1 A0 + R │ ACK │ Data … │ NACK (last) │ Stop
```

- **Device address byte**: `1010` is the fixed EEPROM device-type prefix; `A2 A1 A0` match hardware address pins on the chip (allowing up to **8 EEPROM chips** on one I²C bus).
- **10-bit address EEPROMs**: Use an `E` (chip select) pin and embed address bits `A9 A8` inside the control byte.
- **Page buffer & wrap-around**: During a multi-byte write, the EEPROM buffers incoming bytes (up to one page size) and then erases/writes the page upon `STOP`. Sending **more bytes than a single page** causes the internal address counter to **wrap around** and overwrite the beginning of the same page!
- **ACK Polling**: To check whether the ~`10 ms` internal write cycle has finished, the master repeatedly sends `Start + Control Address`:
  - EEPROM responds **`NACK`** while still busy writing.
  - EEPROM responds **`ACK`** as soon as the write completes.
- **Write & Verify**: Because I²C writes can fail due to bus noise or wear-out, critical writes follow: **Write → Wait (~`10 ms` with timeout) → Read back → Compare**.

---

## Part 7: Non-Blocking EEPROM Driver Architecture

```c
void EEPROM_init(void);
void EEPROM_Write(u16 Address, u8 *Buffer, u32 len);   /* triggers I2C IRQ, sends 1st byte, starts Runnable SM */
void EEPROM_Read(u16 Address, u8 *Buffer, u32 len);
void EEPROM_WritePage(u16 pageNo, u8 *Buffer);
void EEPROM_ReadPage(u16 pageNo, u8 *Buffer);
void EEPROM_WriteAndVerify(u16 Address, u8 *Buffer, u32 timeout);
                                                       /* (1) write (2) wait ~10ms w/ timeout in runnable (3) read & compare */
u8   EEPROM_IsBusy(void);
```

- **Design**: `EEPROM_Write` and `EEPROM_Read` kick off the **I²C interrupt** (handling byte/frame events) and start a **Runnable state machine** that manages the ~`10 ms` write-cycle wait (via timeout/ACK polling) **without blocking** the CPU.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Configuring I²C pins as push-pull instead of open-drain | Push-pull causes short circuits during ACK, clock stretching, and arbitration. Always configure `SDA`/`SCL` as **Alternate Function Open-Drain** with pull-ups. |
| Writing across a page boundary in one I²C EEPROM transaction | The EEPROM's internal page counter **wraps around** and overwrites the start of the same page. Split multi-byte writes at page boundaries in the driver. |
| Blocking with a `10 ms` `delay_ms(10)` after every EEPROM write | Starves the entire system/RTOS. Use a non-blocking **Runnable state machine** + **ACK polling** with a timeout counter. |
| Sending `ACK` instead of `NACK` on the last byte of an I²C EEPROM read | If the master ACKs the final byte, the slave keeps holding `SDA` for the next byte and blocks `STOP`. Always send `NACK` on the last read byte before `STOP`. |

---

## Summary

- **I²C**: 2-wire (`SDA`, `SCL`) synchronous, half-duplex, multi-master/multi-slave bus using **open-drain + pull-ups** (wired-AND, `0` dominates `1`), max ~`40 cm`.
- **Signaling**: `START` (`SDA↓` while `SCL=1`), `STOP` (`SDA↑` while `SCL=1`), `SDA` changes only when `SCL=0`, `ACK = 0` from receiver.
- Supports **clock stretching** (slave holds `SCL` low) and **arbitration** (sending `1` while reading `0` loses). 16 reserved 7-bit addresses (`0000xxx`, `1111xxx`).
- **EEPROM**: Floating-gate non-volatile memory; writing = **erase page (`1`s) → write (`0`s)** (~`10 ms`).
- Safe EEPROM driver design requires **page-boundary splitting**, **ACK polling**, **Write & Verify**, and a **non-blocking Runnable state machine**.

---

## Check yourself

<details>
<summary>1. When is SDA allowed to change state during normal I²C data transfer, and what happens if it changes while SCL is High?</summary>

During normal data transfer, `SDA` may only change while **`SCL` is Low** and must stay stable while `SCL` is High. A change on `SDA` while `SCL` is High is interpreted as a **`START`** (`SDA↓`) or **`STOP`** (`SDA↑`) condition.

</details>

<details>
<summary>2. Why does an I²C EEPROM read sequence start with a Write control byte (1010 A2A1A0 + W)?</summary>

Because the master must first load the EEPROM's internal address pointer with the target `Mem Addr`. It writes the address byte using `Addr + W`, then issues a **Repeated Start** followed by `Addr + R` to switch directions and read data starting from that address.

</details>

<details>
<summary>3. What happens if you send 20 bytes in a single write transaction to an EEPROM with a 16-byte page size?</summary>

The EEPROM buffers incoming bytes inside the current 16-byte page; after byte 16, the page address counter **wraps around** to offset 0 of the same page, so bytes 17–20 **overwrite** bytes 1–4.

</details>

---

## Interview questions

<details>
<summary>1. Why does I²C use open-drain and pull-ups? How does arbitration work?</summary>

- **Open-drain + pull-ups**: Prevents electrical short circuits when multiple devices share `SDA` and `SCL` (wired-AND: any device can pull low to `0`, and pull-up resistors return the line to `1` when all release it). This makes `ACK`, clock stretching, and multi-master arbitration electrically safe.
- **Arbitration**: If two masters begin transmitting simultaneously, both monitor `SDA` as they send. Because `0` dominates `1`, the first bit where Master A releases the line (`1`) while Master B pulls it low (`0`), Master A reads back `0 ≠ 1`, detects arbitration loss, and immediately backs off without corrupting Master B's frame. Priority follows: smaller Address → `R/W` (Write `0` wins over Read `1`) → smaller Data.

</details>

<details>
<summary>2. Why can you only write 0 to an EEPROM cell without erasing? How do you know a write is finished?</summary>

- **Erase-before-write**: EEPROM cells use floating-gate transistors. Erasing a page clears trapped charge so every bit reads as **`1`**; programming injects charge to flip individual bits from `1` to **`0`**. Turning a `0` back into a `1` requires erasing the page first (which the EEPROM's internal latch does automatically during a write cycle, taking ~`10 ms`).
- **Detecting completion**: Use **ACK polling** — repeatedly send `Start + Control Address`. While the EEPROM's internal erase/write cycle is active, it ignores the bus and returns **`NACK`**; the moment the cycle finishes, it responds with **`ACK`**.

</details>

<details>
<summary>3. What is I²C clock stretching, and how can a faulty slave hang the entire I²C bus?</summary>

- **Clock stretching**: A slave that needs extra time (e.g., preparing data or servicing an interrupt) holds the open-drain `SCL` line **Low** after a byte, forcing the master to pause clocking until the slave releases `SCL`.
- **Bus lockup**: Because `SDA` and `SCL` are wired-AND, any single defective node stuck holding either line Low prevents all other devices from generating `START`/`STOP` or clock pulses, halting the entire bus.

</details>

<details>
<summary>4. How would you architect an EEPROM driver so that a 10 ms write cycle never blocks an RTOS or bare-metal superloop?</summary>

Trigger the I²C frame transfer asynchronously via **I²C interrupts** (or DMA), and drive the post-`STOP` ~`10 ms` wait inside a periodic **Runnable state machine** (`IDLE → WRITING → WAIT_POLL_ACK → VERIFY_READ → DONE/ERROR`) with a software timeout counter and `EEPROM_IsBusy()` status API.

</details>

---

## Related

- [Section 06 Index](README.md)
- [01 - Communication Fundamentals & UART](01-Communication-Fundamentals-and-UART.md)
- [02 - DMA & HSerial Abstraction](02-DMA-and-HSerial-Abstraction.md)
- [03 - SPI & Watchdog Timer](03-SPI-and-Watchdog-Timer.md)
- [05 - Detailed Build Process & Test Bench](05-Detailed-Build-Process-and-Test-Bench.md)
