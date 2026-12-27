---
tags: [embedded, interview, peripherals, uart, spi, i2c, dma, can, lin, flexray, uds, autosar, safety]
aliases: [Peripherals Interview Questions, Automotive Networks Interview Questions, Design Process Interview Questions]
course: "11 - Interview Questions"
source: "Embedded_Systems_OS_FreeRTOS_ARM.pdf — Parts 7 & 8 (Q69–Q100)"
---

# Peripherals, Automotive & Design Questions

[← Section 11: Interview Questions](README.md)

> [!TIP]
> Answer each question out loud before opening `<details>` to verify your understanding.

---

## Peripherals & Protocols (Q69–Q79)

### Q69. Explain open-drain vs push-pull.

<details>
<summary>Show answer</summary>

- **Push-pull**: Actively drives both `0` (low) and `1` (high).
- **Open-drain**: Can only pull the line to `0`; logic `1` is produced by an external **pull-up resistor** (wired-AND behavior). This is the foundation of I2C and CAN-like buses because multiple drivers can share the bus without causing a short circuit.

</details>

### Q70. UART frame and how to calculate the baud rate register.

<details>
<summary>Show answer</summary>

- **Frame**: `Start (0)` + `5–9 data bits` + optional `parity` + `Stop (1)`.
- **STM32 BRR calculation**:

$$\text{USARTDIV} = \frac{f_{\text{ck}}}{8 \times (2 - \text{OVER8}) \times \text{baud}}$$

Split `USARTDIV` into `mantissa` and `fraction` (scaled by 16 when `OVER8 = 0`), then set `BRR = (mantissa << 4) | fraction`.

</details>

### Q71. UART polling vs interrupt vs DMA?

<details>
<summary>Show answer</summary>

- **Polling**: Keeps the CPU busy spinning on status flags.
- **Interrupt**: Interrupts the CPU on every byte (good for low latency, higher CPU load at high baud rates).
- **DMA**: Transfers an entire buffer directly between UART and memory and notifies the CPU only when done (best for **high throughput**).

</details>

### Q72. How does DMA work and what is double buffering?

<details>
<summary>Show answer</summary>

**DMA** acts as a bus master on the bus matrix, transferring data directly between memory and peripherals in response to hardware requests without CPU involvement.

**Double buffering**: DMA fills **Buffer A** while the CPU processes **Buffer B**, then they swap (triggered by half-transfer / full-transfer interrupts).

</details>

### Q73. SPI: pins, modes and advantages over UART?

<details>
<summary>Show answer</summary>

- **Pins**: `SCK`, `MOSI`, `MISO`, `CS`.
- **Modes**: 4 modes defined by `CPOL` / `CPHA` (`00`, `01`, `10`, `11`).
- **Advantages over UART**: Synchronous, full-duplex, much higher speed, and zero framing overhead (100% payload throughput).
- **Trade-off**: Requires a dedicated `CS` pin per slave and more wires.

</details>

### Q74. I2C: how does addressing, ACK and arbitration work?

<details>
<summary>Show answer</summary>

- **Transaction**: `Start` → `7-bit address + R/W` → `ACK` from receiver (`0`) → data bytes each followed by `ACK` → `Stop`.
- **Arbitration**: Uses **wired-AND** bus monitoring. Any master that sends `1` (releases the bus) while reading `0` on `SDA` loses arbitration and backs off. The lower address wins first, followed by `R/W`, then data bits.

</details>

### Q75. Why does I2C need pull-up resistors?

<details>
<summary>Show answer</summary>

Because I2C devices are **open-drain** and can only pull the lines to `0`. The pull-up resistors return `SDA` and `SCL` to `1` when no device is pulling low; their resistance determines the **rise time** and maximum bus speed.

</details>

### Q76. What is I2C clock stretching and bus starvation?

<details>
<summary>Show answer</summary>

- **Clock stretching**: A slave holds `SCL` low to slow down or pause the master until it is ready.
- **Bus starvation**: A master repeatedly sends **Repeated Start** instead of `Stop`, monopolizing the bus so other masters never get access.

</details>

### Q77. Why must EEPROM be erased before writing and how do you know it finished?

<details>
<summary>Show answer</summary>

In a **floating-gate** memory cell, writing can only pull bits down to `0`, so an **erase** step is required first to restore bits to `1`. A write cycle takes roughly **5–10 ms**; you detect completion using **ACK polling** (or read-back verification).

</details>

### Q78. How does a watchdog work and what is a window watchdog?

<details>
<summary>Show answer</summary>

A **watchdog** is a down-counter that resets the MCU if it reaches `0`; software must periodically refresh ("kick") it. A **window watchdog (WWDG)** rejects refreshes that arrive **too early** or **too late**, catching runaway loops as well as hangs.

</details>

### Q79. SAR ADC: how does it work and what is its resolution?

<details>
<summary>Show answer</summary>

A **Successive Approximation Register (SAR) ADC** performs a **binary search** using an internal DAC and comparator, taking $n$ steps for an $n$-bit conversion. For a **12-bit** ADC, there are `4096` levels and $\text{LSB} = V_{\text{ref}} / 4096$.

</details>

---

## Automotive Networks (Q80–Q92)

### Q80. LIN: describe the frame and the checksums.

<details>
<summary>Show answer</summary>

- **Frame**: `Break` + `delimiter` + `Sync (0x55)` + `PID (6-bit ID + 2 parity bits)` + `Data (≤ 8 bytes)` + `Checksum`.
- **Checksums**:
  - **Classic checksum**: Computed over **data bytes only**.
  - **Enhanced checksum**: Computed over **PID + data bytes**.
- **Bus**: Master–slave, up to **20 kbit/s**.

</details>

### Q81. LIN schedule table and frame types?

<details>
<summary>Show answer</summary>

The **schedule table** defines the exact order and timing of master headers (frame slots).

**Frame types**: Unconditional, Event-triggered, Sporadic, and Diagnostic.

</details>

### Q82. What is a CAN frame and how does arbitration work?

<details>
<summary>Show answer</summary>

- **Frame**: `SOF`, `11-bit ID` (or 29-bit extended), `RTR`, `IDE`, `DLC`, `Data (≤ 8 bytes)`, `CRC`, `ACK`, `EOF`.
- **Arbitration**: Non-destructive **wired-AND** arbitration — the node transmitting the **lowest ID** (first dominant `0` bit) wins without corrupting the frame. There is **no master**.

</details>

### Q83. Why bit stuffing in CAN?

<details>
<summary>Show answer</summary>

After **5 consecutive identical bits**, the transmitter inserts 1 opposite-polarity bit to guarantee signal edges for **clock synchronization** (NRZ encoding) and to enable **error detection** (6 identical consecutive bits = stuff error).

</details>

### Q84. CAN error mechanisms and node states?

<details>
<summary>Show answer</summary>

- **Error checks**: Bit monitoring, CRC check, ACK check, bit stuffing check, and form check.
- **Node states**: `Error Active` → `Error Passive` (`TEC` or `REC ≥ 128`) → `Bus-Off` (`TEC > 255`).

</details>

### Q85. Why is classic CAN limited to 1 Mbit/s?

<details>
<summary>Show answer</summary>

Bitwise arbitration requires `bit time ≥ 2 × propagation delay` across the bus, and the `ACK` bit must be read back from all receivers within the same bit time — tying maximum bit rate directly to bus length.

</details>

### Q86. CAN FD vs classic CAN?

<details>
<summary>Show answer</summary>

- **Payload**: Up to **64 bytes** (instead of 8 bytes).
- **Speed**: Faster **data phase** enabled by the `BRS` (Bit Rate Switch) bit, while the **arbitration phase** stays at classic slower speed.
- **Error protection**: **17-bit / 21-bit CRC** with **fixed stuff bits** and a **stuff count** protected inside the CRC.

</details>

### Q87. Explain ISO-TP (CAN TP) frame types and flow control.

<details>
<summary>Show answer</summary>

- **SF** (Single Frame): Payload ≤ 7 bytes.
- **FF** (First Frame): Carries a 12-bit total message length (up to 4095 bytes).
- **CF** (Consecutive Frame): Sequence number `0–15`.
- **FC** (Flow Control): Sent by the **receiver** (`CTS` / `Wait` / `Abort`, plus Block Size `BS` and Separation Time `STmin`) to control transmission flow.

</details>

### Q88. What is UDS and common services?

<details>
<summary>Show answer</summary>

**Unified Diagnostic Services (ISO 14229)**. Common services:
- `0x10` — Diagnostic Session Control
- `0x22` — Read Data By Identifier (DID)
- `0x2E` — Write Data By Identifier (DID)
- `0x27` — Security Access
- `0x31` — Routine Control
- `0x34` / `0x36` / `0x37` — Request Download / Transfer Data / Request Transfer Exit

**Responses**: Positive = `SID + 0x40`; Negative = `0x7F, SID, NRC`.

</details>

### Q89. What is J1939?

<details>
<summary>Show answer</summary>

A higher-layer protocol over CAN for **heavy-duty vehicles**: uses a **29-bit ID** (`Priority + PGN + Source Address`), dynamic **Address Claim**, **SPNs** (Suspect Parameter Numbers) for signals, and **Transport Protocol (TP)** via `RTS/CTS` and `BAM`.

</details>

### Q90. What are XCP/CCP and the A2L file?

<details>
<summary>Show answer</summary>

- **XCP / CCP**: Protocols for runtime **measurement** and **calibration** of ECU variables (supporting both DAQ lists and polling).
- **A2L file**: Description file mapping variable names to their memory addresses, data types, and conversion formulas.

</details>

### Q91. FlexRay: static vs dynamic segment and why synchronization?

<details>
<summary>Show answer</summary>

FlexRay uses **TDMA**:
- **Static segment**: Deterministic, time-triggered fixed slots.
- **Dynamic segment**: Mini-slots for event-driven data.

**Synchronization** is mandatory because every node must share the exact same **macrotick** clock; otherwise nodes would transmit at the same time and overwrite each other on the bus.

</details>

### Q92. What distinguishes TriCore from Cortex-M?

<details>
<summary>Show answer</summary>

- **TriCore**: Combines RISC + DSP + deterministic peripherals; has **16 address + 16 data registers**; performs **hardware context switching** via **CSA** (Context Save Area); built for **ASIL-D** safety and multi-core automotive ECUs.
- **Cortex-M**: Simpler architecture with **software-assisted context switching** via `PendSV`.

</details>

---

## Design & Process (Q93–Q100)

### Q93. Explain the V-model.

<details>
<summary>Show answer</summary>

- **Left side (design & implementation)**: Requirements → System design → Architecture → Detailed design → Coding.
- **Right side (verification & validation)**: Unit test → Integration test → System test → Acceptance test.

Every development phase on the left maps directly to a corresponding test level on the right.

</details>

### Q94. What are ASIL levels?

<details>
<summary>Show answer</summary>

Under **ISO 26262**, safety integrity levels are **QM, ASIL A, B, C, D** (with **D** being the highest risk). They dictate the rigor of the development process and required hardware/software safety mechanisms.

</details>

### Q95. What is static analysis and name some tools.

<details>
<summary>Show answer</summary>

Inspecting source code **without executing it** to catch bugs such as null pointer dereferences, buffer/integer overflows, and **MISRA** coding rule violations.

**Tools**: `Klocwork`, `Cppcheck`, `Polyspace`, `PC-lint`.

</details>

### Q96. What is HIL testing?

<details>
<summary>Show answer</summary>

**Hardware-in-the-Loop (HIL)**: Testing a real **ECU** connected to a test bench that simulates the physical environment (sensors, actuators, electrical loads), automated and controlled from a PC (e.g., via `Robot Framework` / `Python`).

</details>

### Q97. How do you measure a runnable's execution time?

<details>
<summary>Show answer</summary>

- **GPIO toggle + oscilloscope** (virtually non-intrusive)
- **Hardware trace debugger** (e.g., `Lauterbach`)
- **Software timer** read before/after inside the code (intrusive)

</details>

### Q98. How do you debounce a switch?

<details>
<summary>Show answer</summary>

Sample the pin every OS tick and accept a new state only after **$N$ consecutive identical readings** (or in hardware using an **RC filter + Schmitt trigger**).

</details>

### Q99. Why non-blocking driver design (state machine in a runnable)?

<details>
<summary>Show answer</summary>

To avoid blocking the CPU during slow hardware waits (e.g., `10 ms` EEPROM write or `2 ms` LCD character command). The driver advances one state-machine step per tick and notifies the caller via a **callback** upon completion.

</details>

### Q100. Layered architecture: what are MCAL, HAL, Service layers?

<details>
<summary>Show answer</summary>

- **MCAL**: Interfaces directly with **MCU internal peripherals**.
- **HAL**: Interfaces with **external hardware devices** (sensors, displays, EEPROMs).
- **Service / OS**: Provides higher-level system services.

Each layer calls only the layer directly below it, and uses **callbacks** to notify upper layers.

</details>

---

[← Previous: Embedded C, Memory & ARM Cortex-M Questions](03-Embedded-C-Memory-and-ARM-Cortex-M-Questions.md) | [Section 11: Interview Questions](README.md)
