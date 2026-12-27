---
tags: [embedded, embedded/comms, spi, qspi, watchdog, iwdg, wwdg]
aliases: [SPI, Serial Peripheral Interface, CPOL, CPHA, QSPI, Watchdog Timer, IWDG, WWDG]
course: "06 - Communication Protocols & DMA"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 4, Topics 7–8"
---

# SPI & Watchdog Timer

> [!TIP]
> **TL;DR**: **SPI** is a synchronous, full-duplex, single-master/multi-slave protocol built on physical shift registers with **100% payload efficiency** (`8/8`) and four clock modes controlled by `CPOL` and `CPHA`. A **Watchdog Timer (WDT)** is a safety down-counter that resets the MCU if software hangs and fails to reload it in time — available as **IWDG** (independent `LSI` clock), **WWDG** (strict time window), or an **external WDT chip**.

| Protocol / Peripheral | Core Mechanism | Critical Rule |
|---|---|---|
| **SPI** | Shared `SCLK`/`MOSI`/`MISO` + per-slave `SS` | Never assert two `SS` lines at once (MISO short circuit / corruption) |
| **QSPI** | 4 data lines (`D0`–`D3`), half-duplex, ~100 MHz | Transfers 4 bits per clock for external Flash/RAM |
| **IWDG** | Down-counter on independent `LSI` clock | Survives main clock failure; reload period < timeout |
| **WWDG** | Windowed down-counter | Reloading **too early** or **too late** both trigger Reset |

**Contents**
1. SPI Architecture, Pins, and Shift-Register Mechanics
2. Clock Polarity (`CPOL`) and Clock Phase (`CPHA`) Modes
3. Quad-SPI (QSPI)
4. Watchdog Timer Fundamentals
5. IWDG, WWDG, and External Watchdog Chips
6. Feeding the Watchdog, Debugging, and Multi-Core Systems

---

## Part 1: SPI Architecture, Pins, and Shift-Register Mechanics

**SPI (Serial Peripheral Interface)** is a **synchronous**, **full-duplex**, **single-master / multi-slave** serial bus built directly on hardware **shift registers**.

```
  ┌──────────────┐       SCLK (shared)       ┌──────────────┐
  │              ├─────────────────────┬────►│   Slave 1    │
  │    Master    │       MOSI (shared) │     │              │
  │     (MCU)    ├───────────────────┬─┼────►│              │
  │              │       MISO (shared) │     │              │
  │              │◄──────────────────┼─┼─────┤              │
  │          SS1 ├───────────────────┼─┼────►│ CS (active L)│
  │              │                   │ │     └──────────────┘
  │              │                   │ │     ┌──────────────┐
  │              │                   │ └────►│ SCLK         │
  │              │                   └──────►│ MOSI Slave 2 │
  │              │◄──────────────────────────┤ MISO         │
  │          SS2 ├──────────────────────────►│ CS (active L)│
  └──────────────┘                           └──────────────┘
```

### Pin Definitions

| Pin | Full Name | Meaning |
|---|---|---|
| **`CLK` / `SCK`** | Serial Clock | Clock generated exclusively by the **Master**. |
| **`MOSI`** | Master Out, Slave In | Data shifted from Master to Slave. |
| **`MISO`** | Master In, Slave Out | Data shifted from Slave to Master. |
| **`SS` / `CS` / `NSS`** | Slave Select / Chip Select | **Active-low** enable line — one dedicated GPIO pin per slave. |

### Key Operational Properties

- **Simultaneous shift**: On every clock cycle, the master shifts a bit out on `MOSI` while the selected slave simultaneously shifts a bit out on `MISO` using the exact same clock.
- **Dummy writes for reads**: Because only the master generates `SCLK`, to **read** a byte from a slave, the master **must transmit a dummy byte** (e.g., `0xFF` or `0x00`) to clock the slave's data back on `MISO`.
- **Throughput efficiency**: SPI carries zero framing overhead (`8/8 = 100%`), compared to standard UART (`8/10 = 80%` due to Start + Stop bits).
- **Slave scalability**: The maximum number of slaves is limited by the number of available GPIO pins for `SS` lines (`MOSI`, `MISO`, and `CLK` are shared).

> [!WARNING]
> **Never activate two `NSS` lines simultaneously**: Selecting two slaves at once is a serious bus error. If `MISO` uses **push-pull** drivers and one slave drives `1` while the other drives `0`, it creates a direct **short circuit**! With **open-drain**, `0` (`GND`) dominates and the received data is **corrupted**.

---

## Part 2: Clock Polarity (`CPOL`) and Clock Phase (`CPHA`) Modes

SPI has four timing modes configured by two bits — **Master and Slave must use the exact same `(CPOL, CPHA)` values**:

- **`CPOL` (Clock Polarity)**: Defines the **idle state** of `SCLK` when no transfer is active (`0` = idle Low, `1` = idle High).
- **`CPHA` (Clock Phase)**: Defines which clock transition samples the data (`0` = sample on the **1st** edge, `1` = sample on the **2nd** edge).

| SPI Mode | `CPOL` | `CPHA` | Idle Clock | Sample Edge |
|---|---|---|---|---|
| **Mode 0** | `0` | `0` | Low | **Rising** (1st edge) |
| **Mode 1** | `0` | `1` | Low | **Falling** (2nd edge) |
| **Mode 2** | `1` | `0` | High | **Falling** (1st edge) |
| **Mode 3** | `1` | `1` | High | **Rising** (2nd edge) |

---

## Part 3: Quad-SPI (QSPI)

- Primarily used to interface with **external memories** (SPI NOR Flash, PSRAM).
- Replaces single `MOSI`/`MISO` with **4 bidirectional data lines (`D0`–`D3`)** plus `CLK` and `CS` → transfers **4 bits per clock cycle**, **half-duplex**, at very high frequencies (~`100 MHz`).
- **Bit packing**: A 4-bit nibble transferred on one clock edge combines as:

  `Data = D0 | (D1 << 1) | (D2 << 2) | (D3 << 3)`

> [!NOTE]
> **Course-notes clarification**: Some raw lecture notes write shifts `<< 2`, `<< 4`, `<< 6`, which only applies if describing a full byte assembled across two half-byte (nibble) clock transfers; for a single 4-bit clock cycle, the four lines map directly to bit positions `0, 1, 2, 3`.

---

## Part 4: Watchdog Timer Fundamentals

A **Watchdog Timer (WDT)** is a hardware **down-counter** that forces a **system Reset** of the MCU if it counts all the way down to `0`.

```
  ┌─────────────────────────┐          reaches 0          ┌────────────┐
  │   Watchdog Down-Counter │────────────────────────────►│  RESET MCU │
  │  (e.g., 12-bit on LSI)  │                             └────────────┘
  └────────────▲────────────┘
               │ periodic reload ("kick" / "feed")
  ┌────────────┴────────────┐
  │ Runnable: reload_WDT()  │  (period < WDT timeout)
  └─────────────────────────┘
```

- Firmware must periodically **reload** ("feed" or "kick") the counter to prove that the application is still alive and making forward progress (not stuck in an infinite loop, deadlock, or bus fault).

---

## Part 5: IWDG, WWDG, and External Watchdog Chips

| Type | Clock & Mechanism | When It Resets the MCU |
|---|---|---|
| **IWDG (Independent Watchdog)** | Runs on **`LSI`** (Low-Speed Internal oscillator), completely **independent** of the main system clock (`HSE`/`PLL`). Uses a **Prescaler** + **12-bit Reload** register. | Counter reaches `0` (not fed before timeout). Still works even if the main CPU clock fails. |
| **WWDG (Window Watchdog)** | Clocked from the APB bus; enforces a **valid reload time window**. | Reloaded **too late** (counter underflows) **OR** reloaded **too early** (above the window threshold — catches runaway loops). |
| **External WDT Chip** | Dedicated external IC used in **safety-critical** projects. MCU sends heartbeat pulses on **`WDI`**; chip drives **`WDO`** connected to the MCU's Reset pin. Timeout configured via hardware pins (`SET0`/`SET1` → `20 ms`, `40 ms`, …). | `WDI` pulses fail to arrive within the hardware-configured timeout. Immune to total MCU silicon/power-domain lockups. |

```
  Window Watchdog (WWDG) timeline:
  Counter:  0x7F ──────────► Window Value ──────────► 0x3F (Reset)
            │   TOO EARLY   │     VALID WINDOW       │  TOO LATE
            │  (Reset MCU!) │   (reload accepted)    │ (Reset MCU!)
```

---

## Part 6: Feeding the Watchdog, Debugging, and Multi-Core Systems

### Periodic Runnable Pattern

```c
void WDT_Runnable(void) {
    reload_WDT();
}
/* Example: runnable period = 50 ms  <  WDT timeout = 100 ms */
```

- **Timeout margin**: The watchdog timeout must always be **strictly greater** than the runnable's period (accounting for worst-case scheduling jitter).
- **Debugging**: When halting the CPU at a breakpoint, the **debugger can freeze/halt the watchdog** (via STM32 `DBGMCU` freeze registers) so the MCU doesn't reset while you inspect variables.
- **Multi-core systems**: Use **one dedicated watchdog per core** so a hang on Core 1 cannot go undetected while Core 0 keeps running.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Activating two SPI `NSS` pins at the same time | Always deassert (`High`) the current slave's `NSS` before asserting (`Low`) the next slave's `NSS`. |
| Mismatched `CPOL`/`CPHA` between master and slave | Check the slave datasheet's timing diagram; a 1-bit shift or garbled MSB/LSB is the classic symptom of wrong `CPOL`/`CPHA`. |
| Feeding the watchdog inside a high-priority Timer ISR | If the main application or RTOS tasks deadlock while interrupts keep firing, the timer ISR keeps kicking the watchdog — **defeating the entire purpose of the WDT**. Feed it from a monitored application/supervisor runnable. |
| Forgetting to enable WDT freeze during debugging | Enable the `DBGMCU` IWDG/WWDG freeze bits in debug builds so breakpoints don't trigger unexpected resets. |

---

## Summary

- **SPI**: Synchronous, full-duplex, single-master/multi-slave shift-register bus (`SCLK`, `MOSI`, `MISO`, per-slave `SS`). 100% payload efficiency; reading requires dummy writes; 4 modes via `CPOL`/`CPHA`.
- **QSPI**: 4 bidirectional data lines (`D0`–`D3`), half-duplex, ~100 MHz for external Flash/RAM.
- **Watchdog**: Down-counter that resets a hung MCU. **IWDG** (independent `LSI` clock), **WWDG** (resets if fed too early or too late), **External WDT** (`WDI`/`WDO` for safety-critical systems).
- Feed the watchdog from a periodic runnable (`period < timeout`), freeze it during debug sessions, and assign one watchdog per core in multi-core MCUs.

---

## Check yourself

<details>
<summary>1. Why must an SPI master send dummy data just to read a byte from a slave?</summary>

SPI is synchronous and only the **master generates `SCLK`**. Because master and slave are wired as a closed shift-register ring, the master must initiate a transmit (writing a dummy byte like `0xFF`) to produce the 8 clock pulses that shift the slave's byte back on `MISO`.

</details>

<details>
<summary>2. What is the clock idle state and sampling edge for SPI Mode 2 (CPOL = 1, CPHA = 0)?</summary>

`CPOL = 1` sets the idle clock level to **High**. `CPHA = 0` samples on the **1st edge** after idle — which, starting from High, is the **Falling edge**.

</details>

<details>
<summary>3. What happens if two SPI slaves have their SS/CS pins pulled low at the same time?</summary>

Both slaves drive the shared `MISO` line simultaneously. With push-pull outputs, one driving `1` and the other driving `0` causes a **short circuit** (high current / hardware damage risk); with open-drain, `0` dominates and the received data is **corrupted**.

</details>

---

## Interview questions

<details>
<summary>1. What is the difference between an Independent Watchdog (IWDG) and a Window Watchdog (WWDG)? Why should you NOT feed the watchdog from a timer ISR?</summary>

- **IWDG vs. WWDG**:
  - **IWDG** runs off its own internal `LSI` clock (survives main clock failure) and accepts a reload at any time before reaching `0`.
  - **WWDG** enforces a strict time window: reloading **too late** (underflow) *or* **too early** (runaway loop / code jumping straight to reload) both trigger a reset.
- **Why not feed from a timer ISR**: Hardware interrupts continue firing even when the main loop or RTOS tasks are deadlocked, starved, or stuck in an infinite loop. Kicking the WDT inside a timer ISR hides the hang and prevents the watchdog from ever recovering the system. Instead, feed it from a low-priority supervisor task/runnable after verifying all critical tasks checked in.

</details>

<details>
<summary>2. Compare SPI and UART in terms of clocking, throughput efficiency, and multi-slave wiring.</summary>

- **Clocking**: SPI is synchronous (shared `SCLK`), allowing much higher speeds without clock-drift issues; UART is asynchronous (agreed baud rate).
- **Efficiency**: SPI has no start/stop framing bits (`8/8 = 100%`); UART uses at least 1 Start + 1 Stop bit (`8/10 = 80%`).
- **Topology**: UART is strictly point-to-point (1-to-1); SPI supports 1 master and multiple slaves sharing `SCLK`/`MOSI`/`MISO` with one dedicated `SS` GPIO per slave.

</details>

<details>
<summary>3. When would you add an external Watchdog IC instead of relying solely on the MCU's internal IWDG?</summary>

In **safety-critical** systems (e.g., automotive ASIL, medical, industrial), an internal watchdog shares the same silicon die and power supply as the MCU. An **external WDT chip** (`WDI` input pulses from MCU, `WDO` wired to MCU hardware reset) provides physical independence and can recover the system even if the MCU's internal clock tree, silicon logic, or brown-out circuitry locks up.

</details>

<details>
<summary>4. How does QSPI achieve much higher throughput than standard SPI, and what is the trade-off?</summary>

**QSPI** uses **4 data lines (`D0`–`D3`)** instead of separate `MOSI`/`MISO`, transferring 4 bits per clock cycle at up to ~`100 MHz` (4× the bits/clock of standard SPI). The trade-off is that QSPI operates in **half-duplex** mode (all 4 lines switch direction together) and uses more pins.

</details>

---

## Related

- [Section 06 Index](README.md)
- [01 - Communication Fundamentals & UART](01-Communication-Fundamentals-and-UART.md)
- [02 - DMA & HSerial Abstraction](02-DMA-and-HSerial-Abstraction.md)
- [04 - I²C & EEPROM Driver Design](04-I2C-and-EEPROM-Driver-Design.md)
- [05 - Detailed Build Process & Test Bench](05-Detailed-Build-Process-and-Test-Bench.md)
