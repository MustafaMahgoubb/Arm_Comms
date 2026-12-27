---
tags: [embedded, embedded/automotive, j1939, xcp, ccp, calibration, can, protocol]
aliases: [J1939, SAE J1939, PGN, SPN, XCP, CCP, A2L, ECU Calibration]
course: "07 - Automotive Networks, ADC & Exceptions"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 5, Topics 5–6"
---

# J1939 & XCP / CCP Calibration

> [!TIP]
> **TL;DR**: **SAE J1939** is the standardized heavy-duty truck/machinery protocol built on 29-bit CAN, structuring every ID as **`Priority (3) | PGN (18) | Source Address (8)`** so multi-vendor ECUs are plug-and-play via **SPN** signal definitions, dynamic **Address Claim** (64-bit `NAME`), and **TP.CM (`0xEC00`) / TP.DT (`0xEB00`)** multi-packet transport. **XCP / CCP** enable live runtime reading (**Upload** / **DAQ**) and tuning (**Download**) of ECU variables using an **A2L** description file instead of an intrusive hardware debugger.

| Protocol | Primary Domain | Key Abstraction |
|---|---|---|
| **SAE J1939** | Heavy-duty trucks, construction, agricultural & military vehicles | Standardized **PGN** (message), **SPN** (signal), **Address Claim**, **TP.CM / TP.DT** |
| **CCP / XCP** | Runtime ECU measurement & parameter calibration | **Master (PC) ↔ Slave (ECU)** over CAN (`CCP`) or any bus (`XCP`), governed by an **A2L** file |

**Contents**
1. Why SAE J1939?
2. J1939 29-Bit Identifier, PGN & SPN
3. Dynamic Address Claim (64-Bit NAME)
4. J1939 Transport Protocol (`TP.CM` & `TP.DT`)
5. XCP / CCP: Live ECU Calibration & Measurement
6. A2L Files, Commands, Polling & DAQ

---

## Part 1: Why SAE J1939?

Developed by **SAE** (running over Classic CAN since the 1980s, and over **CAN FD** since **2021**), **J1939** targets **trucks, heavy machinery, and military vehicles**.

- **Core goal**: **Plug-and-play maintenance and diagnostics across different vendors** — an operator can swap a faulty ECU or sensor from another manufacturer without going back to the original vehicle OEM.
- To guarantee interoperability, **every detail is standardized**: ECU addresses, message IDs (PGNs), signal layouts (SPNs), and scaling/transformation functions.

---

## Part 2: J1939 29-Bit Identifier, PGN & SPN

Every J1939 frame uses a **29-bit Extended CAN ID** split into three top-level fields:

```
  ┌──────────────┬───────────────────────────────────────────────┬──────────────────────┐
  │ Priority (3) │                  PGN (18 bits)                │  Source Address (8)  │
  │    0 – 7     ├───────┬───────┬───────────────┬───────────────┤     Sender ECU ID    │
  │              │ EDP 1 │ DP 1  │   PF (8 bits) │   PS (8 bits) │                      │
  └──────────────┴───────┴───────┴───────────────┴───────────────┴──────────────────────┘
                                   ▲
                                   ├─ PF 0–239   → Peer-to-Peer (PS = Destination Address)
                                   └─ PF 240–255 → Broadcast    (PS = Group Extension)
```

| Field | Bits | Meaning |
|---|---|---|
| **Priority** | 3 (`0–7`) | CAN arbitration priority (`0` = highest). |
| **PGN** | 18 | **Parameter Group Number**: `EDP (1)` \| `DP (1)` \| `PF (8)` \| `PS (8)`. |
| **Source Address (SA)** | 8 | Address of the transmitting ECU. |

### PDU Format (`PF`) & PDU Specific (`PS`)
| `PF` Range | Communication Mode | `PS` Field Meaning |
|---|---|---|
| `0` → `239` (`0x00`–`0xEF`) | **Peer-to-peer** | **Destination Address** (target ECU) |
| `240` → `255` (`0xF0`–`0xFF`) | **Broadcast** | **Group Extension** (e.g., lighting, drivetrain, engine groups) |

- **PGN (Parameter Group Number)**: Identifies a standardized message group — for example, **`PGN 0xF004`** = *Electronic Engine Controller 1* (carrying engine speed, actual torque, demand torque).
- **SPN (Suspect Parameter Number)**: A unique standardized number assigned to every individual **signal**, specifying its name, parent PGN, start bit, bit length, and factor/offset conversion.

---

## Part 3: Dynamic Address Claim (64-Bit NAME)

Unlike static CAN networks, J1939 ECU addresses are **not hardcoded permanently**:
1. At **startup**, every ECU broadcasts an **Address Claim PGN** containing its desired **8-bit Source Address** and its globally unique **64-bit `NAME`** (encoding manufacturer code, ECU function, identity number, etc.).
2. If **two ECUs claim the same address**, they compare their 64-bit `NAME` values:
   - The ECU with the **numerically lower `NAME` wins** and keeps the address.
   - The losing ECU must claim a **different free address** (if self-configurable) or report an address-claim failure (`Cannot Claim Address`).

---

## Part 4: J1939 Transport Protocol (`TP.CM` & `TP.DT`)

For messages larger than 8 bytes, J1939 defines two dedicated Transport Protocol PGNs:

| PGN | Name | Purpose & Payload Format |
|---|---|---|
| **`0xEC00`** | **`TP.CM`** (Connection Management) | Control frames: `Control Byte (1 B) \| Message Size (2 B) \| Number of Packets (1 B) \| ... \| Target PGN (3 B)` |
| **`0xEB00`** | **`TP.DT`** (Data Transfer) | Carries the segmented payload packets (`Sequence Number (1 B) \| 7 bytes data`) |

### `TP.CM` Control Bytes
| Control Type | Value | Meaning |
|---|---|---|
| **RTS** | `0x10` | Request To Send (peer-to-peer initiation) |
| **CTS** | `0x11` | Clear To Send (receiver grants permission & packet count) |
| **EndOfMsgACK** | `0x13` | End of Message Acknowledge |
| **BAM** | `0x20` | Broadcast Announce Message |
| **Abort** | `0xFF` | Abort connection |

> [!IMPORTANT]
> **Correction / Clarification (`J1939-21`)**: The raw lecture notes listed `ACK = 0x12` and `Abort = 0x15`. Under the **SAE J1939-21** standard reference, the correct control bytes are **`EndOfMsgACK = 0x13`** and **`Abort = 0xFF`**.

### Transfer Flows
- **Peer-to-Peer (Connection Mode)**:
  ```
  ECU A                                              ECU B
    │ ── TP.CM: RTS (0x10) ────────────────────────► │
    │ ◄─ TP.CM: CTS (0x11) ───────────────────────── │
    │ ── TP.DT (0xEB00) × N data packets ──────────► │
    │ ◄─ TP.CM: CTS (next block) or EndOfMsgACK ──── │
  ```
- **Broadcast (`BAM`, `0x20`)**:
  - `ECU A` announces the transfer with a `TP.CM` **`BAM` (`0x20`)** frame, then transmits all `TP.DT` (`0xEB00`) packets to everyone on the bus **without flow control or ACK**.

---

## Part 5: XCP / CCP — Live ECU Calibration & Measurement

- **CCP (CAN Calibration Protocol)**: Runs specifically over **CAN**.
- **XCP (Universal Measurement and Calibration Protocol)**: The **`X`** stands for **universal** — it runs over CAN, CAN FD, Ethernet, FlexRay, USB, or SPI.
- **Purpose**: Read and modify internal ECU RAM/flash-emulation variables **while the vehicle/ECU is running live** — e.g., tuning engine parameters (**calibration**) and capturing live telemetry (**measurement**).
- **Why not just use a JTAG/SWD debugger?** A hardware debugger halts or intrudes on the CPU and requires physical probe access — completely impractical on a running vehicle.

```
  ┌──────────────────────────┐    Upload (read) / Download (write)    ┌──────────────────────────┐
  │   PC Calibration Tool    │◄──────────────────────────────────────►│         Target ECU       │
  │      (XCP Master)        │◄───────── DAQ (timestamp + data) ──────│        (XCP Slave)       │
  │   Loads .a2l contract    │                                        │  Reads/writes memory     │
  └──────────────────────────┘                                        │  addresses directly      │
                                                                      └──────────────────────────┘
```

---

## Part 6: A2L Files, Commands, Polling & DAQ

### The A2L File (`.a2l`)
To read or write a variable inside a compiled ECU binary, the PC tool must know five things:
1. **Variable name**
2. **Memory address** (extracted from the linker `.elf`/`.map` file)
3. **Data type**
4. **Size**
5. **Conversion formula** (raw ↔ physical engineering units)

All of this metadata is stored in the **A2L file**, which acts as the **contract between the calibration engineer (PC tool) and the ECU**.

### XCP Architecture & Operating Modes
- **XCP Master (PC application)** ↔ **XCP Slave (firmware module inside the ECU)** that reads/writes directly to the requested memory addresses.
- **Core commands**:
  - **Upload** = Read from ECU memory (Slave → Master).
  - **Download** = Write to ECU memory (Master → Slave).
- **Two acquisition modes**:
  - **Polling**: Master sends a request and waits for a response (simple, lower rate).
  - **DAQ (Data Acquisition)**: Event-based periodic streaming (e.g., every `1 ms`) where the ECU automatically pushes **`timestamp + data`** packets to the master for **real-time measurement**.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Using `0x12` for `EndOfMsgACK` or `0x15` for `Abort` in J1939 `TP.CM` | Per **SAE J1939-21**, **`EndOfMsgACK = 0x13`** and **`Abort = 0xFF`**. |
| Treating `PS` as always being a Destination Address in J1939 | Check **`PF`** first: `PF 0–239` means `PS` is the Destination Address (peer-to-peer); `PF 240–255` means `PS` is a Group Extension (broadcast). |
| Confusing XCP Upload vs. Download direction | XCP names commands from the **Master's** perspective: **Upload** = read *from* the ECU; **Download** = write *to* the ECU. |
| Using an outdated `.a2l` file after recompiling ECU firmware | Recompiling shifts variable RAM addresses; always regenerate/update the `.a2l` addresses from the matching `.elf` file or XCP will read/corrupt the wrong memory locations! |

---

## Summary

- **SAE J1939** standardizes heavy-duty CAN (and CAN FD since 2021) for cross-vendor plug-and-play using a 29-bit ID: **`Priority (3) | PGN (18: EDP|DP|PF|PS) | SA (8)`**.
- `PF 0–239` = peer-to-peer (`PS` = Destination); `PF 240–255` = broadcast (`PS` = Group Extension). **SPNs** uniquely define signals; **Address Claim** resolves startup address collisions using the lowest 64-bit `NAME`.
- J1939 Transport uses **`TP.CM` (`0xEC00`)** (`RTS=0x10`, `CTS=0x11`, `EndOfMsgACK=0x13`, `BAM=0x20`, `Abort=0xFF`) and **`TP.DT` (`0xEB00`)**.
- **XCP / CCP** provide non-intrusive live ECU calibration (**Download**) and measurement (**Upload** / **Polling** / real-time event-based **DAQ**) guided by an **A2L** file.

---

## Check yourself

<details>
<summary>1. Given a J1939 frame with PF = 0xF0 and PS = 0x04, is it peer-to-peer or broadcast?</summary>

**Broadcast**, because `PF = 0xF0` (`240`) falls in the **`240–255`** broadcast range. Therefore `PS = 0x04` is the **Group Extension**, forming `PGN 0xF004` (Electronic Engine Controller 1).

</details>

<details>
<summary>2. How does J1939 BAM differ from RTS/CTS multi-packet transport?</summary>

**RTS/CTS** is a **peer-to-peer** connection with flow control (`CTS`) and final acknowledgment (`EndOfMsgACK = 0x13`). **BAM (`0x20`)** is a **broadcast** multi-packet transfer where the sender announces the message and transmits all `TP.DT` (`0xEB00`) packets with **no flow control and no ACK**.

</details>

<details>
<summary>3. Why is DAQ preferred over Polling in XCP when measuring fast engine signals?</summary>

**Polling** requires a round-trip request/response for each sample, adding bus overhead and jitter. **DAQ** configures the ECU slave to automatically push **`timestamp + data`** synchronously on an internal ECU event (e.g., every `1 ms`), delivering accurate real-time measurement.

</details>

---

## Interview questions

<details>
<summary>1. Break down the J1939 29-bit identifier and explain the difference between PGN and SPN.</summary>

The 29-bit J1939 CAN ID consists of:
- **Priority (3 bits)**: CAN arbitration priority (`0–7`).
- **PGN (18 bits)**: `EDP (1)` + `DP (1)` + `PF (8)` + `PS (8)`. If `PF` is `0–239`, the frame is peer-to-peer and `PS` is the destination address; if `PF` is `240–255`, the frame is broadcast and `PS` is a group extension.
- **Source Address (8 bits)**: Sending ECU's claimed address.

A **PGN (Parameter Group Number)** identifies a whole message group (e.g., `0xF004` = Engine Controller 1), whereas an **SPN (Suspect Parameter Number)** uniquely identifies an individual **signal** inside that PGN (including its start bit, length, and physical scaling).

</details>

<details>
<summary>2. How does J1939 Address Claim resolve an address conflict between two ECUs at startup?</summary>

At startup, each ECU broadcasts an **Address Claim PGN** containing its desired 8-bit Source Address and its unique **64-bit `NAME`** (manufacturer, function, identity). If two ECUs claim the same address, both compare `NAME`s: the ECU with the **numerically smaller 64-bit `NAME` wins** and keeps the address, while the other must claim a new free address or go offline with an address-claim failure.

</details>

<details>
<summary>3. Explain J1939 multi-packet transport (TP.CM and TP.DT) and name the key control bytes.</summary>

Messages exceeding 8 bytes use two PGNs:
- **`TP.CM` (`0xEC00`)** for Connection Management: `Control Byte | Message Size (2 B) | Packet Count (1 B) | Target PGN (3 B)`. Key control bytes (J1939-21): **`RTS = 0x10`**, **`CTS = 0x11`**, **`EndOfMsgACK = 0x13`**, **`BAM = 0x20`**, **`Abort = 0xFF`**.
- **`TP.DT` (`0xEB00`)** for Data Transfer packets carrying the segmented payload.

Peer-to-peer transfers use `RTS → CTS → TP.DT packets → EndOfMsgACK`; broadcast transfers use `BAM → TP.DT packets` with no ACK or flow control.

</details>

<details>
<summary>4. What is XCP, how does it differ from CCP, and what is the role of an A2L file?</summary>

**CCP (CAN Calibration Protocol)** and **XCP (Universal Calibration Protocol)** allow an engineer to measure and tune ECU RAM/calibration variables live while the vehicle is running, without attaching an intrusive JTAG debugger. **CCP** works only over CAN, whereas **XCP** is transport-independent (CAN, CAN FD, Ethernet, FlexRay, etc.). The **A2L file** is the contract between the PC XCP Master and the ECU XCP Slave, mapping each variable's **name** to its exact **memory address, data type, size, and physical conversion formula**.

</details>

---

## Related

- [Section 07 Index](README.md)
- [02 - CAN & CAN FD](02-CAN-and-CAN-FD.md)
- [03 - CAN TP (ISO-TP) & UDS on CAN](03-CAN-TP-ISO-TP-and-UDS.md)
- [01 - FlexRay Protocol](../08-FlexRay-and-Infineon-TriCore/01-FlexRay-Protocol.md)
