---
tags: [embedded, embedded/automotive, lin, uart, uds, protocol]
aliases: [LIN Protocol, Local Interconnect Network, LIN Frame, LIN Schedule Table, LDF]
course: "07 - Automotive Networks, ADC & Exceptions"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 5, Topic 1"
---

# LIN (Local Interconnect Network)

> [!TIP]
> **TL;DR**: **LIN** is a low-cost, low-speed (≤20 kbit/s) single-wire open-drain automotive sub-network sitting beneath a CAN backbone. It uses a **single-master, multi-slave** broadcast architecture driven by a deterministic **Schedule Table**. Every frame has a **Header** sent strictly by the master (`Break >13 low bits` + `Delimiter` + `Sync 0x55` + `PID`) followed by a **Response** (`1–8 data bytes` + `Checksum`) from the owning node.

| Property | LIN Specification |
|---|---|
| **Physical layer** | 1 data wire (`LIN Data`) + `GND`, open-drain pulled up to `Vbat` |
| **Max bit rate** | 20 kbit/s (commonly 19,200 bit/s) |
| **Topology & duplex** | Single master – multi-slave, half-duplex, broadcast by default |
| **Max payload** | 8 bytes per frame (each byte is a standard UART frame) |
| **Diagnostic IDs** | `0x3C` (60) Master Request, `0x3D` (61) Slave Response |

**Contents**
1. Why LIN? Position in the Vehicle Network
2. Physical Layer & Noise Margin
3. Core Characteristics & History
4. Frame Structure: Break, Header & Response
5. Checksums: Classic vs. Enhanced
6. Schedule Table & Timing
7. Signals, Scaling & LDF Files
8. LIN Frame Types
9. Diagnostics (UDS) & Transport Layer over LIN
10. Error Detection Mechanisms

---

## Part 1: Why LIN? Position in the Vehicle Network

LIN is a cheap, slow sub-network placed **underneath CAN** to connect simple, non-safety-critical sensors and actuators without paying the cost of a CAN controller and differential transceiver on every minor node.

```
  ═══════════════════════════ CAN Backbone ═══════════════════════════
                                   │
                        ┌──────────┴──────────┐
                        │    Gateway ECU      │  (CAN node + LIN Master)
                        │   (e.g. Door ECU)   │
                        └──────────┬──────────┘
                                   │  Single wire (open-drain, pull-up to Vbat)
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
     ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
     │  Handle switch  │  │    Door lock    │  │   Door sensor   │
     │   (LIN Slave)   │  │   (LIN Slave)   │  │   (LIN Slave)   │
     └─────────────────┘  └─────────────────┘  └─────────────────┘
```

- **Typical example**: A **Door Gateway ECU** sits on the CAN bus and acts as the **LIN Master** for simple door slaves (handle switches, door locking actuator, door sensors).
- **Design goal**: Use inexpensive, **off-the-shelf** low-power slave ECUs with minimal hardware and without needing to rewrite firmware for every variant.

---

## Part 2: Physical Layer & Noise Margin

LIN uses a **single wire** (`LIN Data`) plus `GND`, wired as **open-drain with a pull-up to `Vbat`**. To convert a standard MCU `UART` to LIN, you use either an open-drain GPIO circuit or a dedicated **LIN transceiver**.

| Node Role | Dominant (`0`) | Recessive (`1`) |
|---|---|---|
| **Sender** | `< 20% Vbat` | `> 80% Vbat` |
| **Receiver** | `< 40% Vbat` | `> 60% Vbat` |

- **Noise margin**: The gap between the transmitter output thresholds (`<20%` / `>80% Vbat`) and receiver input thresholds (`<40%` / `>60% Vbat`), enforced with a comparator / Schmitt trigger, provides strong immunity against automotive electrical noise.
- **Bit monitoring**: Even the sender reads back the bus line while transmitting to verify that the actual voltage matches what it drove.

---

## Part 3: Core Characteristics & History

- **History**: Developed by a consortium of **BMW, Daimler, Audi, VW, and Bosch**. First release in **1999**; latest specification is **LIN 2.2A (2010/2011)**.
- **Speed**: Maximum **20 kbit/s** (**19,200 bit/s** is the most common rate in practice).
- **Architecture**: **Single master – multi-slave**, **half-duplex**, **broadcast** by default.
- **Message-oriented**: The frame **ID** identifies the *data content* (not the node address). Each ID has **one publisher (sender)** and **any number of subscribers (receivers)**.
- **Header + Response split**:
  - **Header**: Always sent exclusively by the **Master**.
  - **Response**: Sent by the owning **Slave**.
  - If the **Master** itself needs to transmit data, it runs both a **Master Task** (to send the Header) and an internal **Slave Task** (to send the Response).
- **Ideal use cases**: Small networks, low cost, low speed, non-critical body/comfort data.

---

## Part 4: Frame Structure — Break, Header & Response

Every LIN frame starts with a **Break** field so slaves can distinguish a LIN frame start from ordinary UART traffic.

```
  ◄──────────────────── Header (Master only) ────────────────────►◄─── Response (Slave) ───►
  ┌──────────────────┬───────────┬──────────────┬────────────────┬──────────────┬──────────┐
  │      Break       │ Delimiter │  Sync (0x55) │  PID (8 bits)  │  Data 1–8 B  │ Checksum │
  │  > 13 bits low   │ 1–3 high  │   01010101   │ ID0..ID5+P0 P1 │  UART bytes  │  1 byte  │
  └──────────────────┴───────────┴──────────────┴────────────────┴──────────────┴──────────┘
```

### Generating the Break Field
A standard UART byte only has at most 9 consecutive zeros (start bit + `0x00`), so a Break requires **more than 13 dominant (`0`) bit times**, followed by a **Break Delimiter** of **1–3 recessive (`1`) bits**. Two ways to generate it:
1. **GPIO + Timer**: Drive the TX pin low as a GPIO for >13 bit times using a timer, then switch back to UART.
2. **UART baud-rate reduction**: Temporarily lower the UART baud rate (e.g., to half), transmit `0x00` (8 zeros become ~16 zero bit times at the normal baud rate), then restore the normal baud rate.

### Header Fields
| Field | Size / Value | Purpose |
|---|---|---|
| **Break** | `> 13` bits low (`0`) | Marks the start of a new LIN frame (distinct from normal UART bytes). |
| **Delimiter** | `1–3` bits high (`1`) | Separates the Break from the Sync field. |
| **Sync** | `0x55` (`01010101`) | Alternating edges let each slave measure bit duration with a timer and **auto-detect / synchronize its baud rate** (no expensive crystal needed on slaves). |
| **PID** | 8 bits (`ID0..ID5` + `P0`, `P1`) | Protected Identifier: 6-bit frame ID (0–63) + 2 parity bits. |

### PID Parity Formulas & Reserved IDs
- **Even parity `P0`**:
  $$P_0 = \text{ID}_0 \oplus \text{ID}_1 \oplus \text{ID}_2 \oplus \text{ID}_4$$
- **Odd parity `P1`**:
  $$P_1 = \neg(\text{ID}_1 \oplus \text{ID}_3 \oplus \text{ID}_4 \oplus \text{ID}_5)$$

| Frame ID Range | Assignment |
|---|---|
| `0` – `59` (`0x00`–`0x3B`) | Standard data frames |
| `60` (`0x3C`) | **Diagnostic request** (Master → Slave) |
| `61` (`0x3D`) | **Diagnostic response** (Slave → Master) |
| `62` (`0x3E`) | User-defined extension |
| `63` (`0x3F`) | Reserved for future protocol enhancements |

### Response Field (Data Frame)
- **Data Byte `0` … `N`** (up to **8 bytes**), followed by a **1-byte Checksum**.
- Every byte (Sync, PID, Data, Checksum) is transmitted as a **normal UART frame** (1 start bit, 8 data bits, 1 stop bit = 10 bits/byte).
- **Broadcast behavior**: When the master sends a header, `Slave 1` transmits the data; the master does not necessarily care about the payload, while `Slave 2` can listen and consume it directly.

---

## Part 5: Checksums — Classic vs. Enhanced

| Checksum Type | Fields Covered | Computation | Where Used |
|---|---|---|---|
| **Classic** | Data bytes **only** | Sum with carry (modulo-255 addition), then bitwise invert | **LIN 1.x**, and **always** for Diagnostic frames (`0x3C` / `0x3D`) |
| **Enhanced** | **Data bytes + PID** | Sum with carry (modulo-255 addition), then bitwise invert | **LIN 2.0+** (all non-diagnostic frames) |

- **Verification at receiver**: Compute `(sum with carry of covered bytes) + received checksum`. If valid, the result equals **`0xFF`**.
- **Detecting frame length**: The receiver knows the expected byte count from the LDF configuration (or detects the end of the frame via the **maximum response time** timeout).

---

## Part 6: Schedule Table & Timing

The LIN Master runs a periodic **Master Task (runnable)** — e.g., every `1 ms` or `5 ms` (shorter periods increase CPU load) — that steps through a **Schedule Table** and sends headers in deterministic order.

| Slot | Frame ID | Delay (ms) |
|---|---|---|
| `0` | `0x02` | `10` |
| `1` | `0x07` | `20` |
| `2` | `0x09` | `10` |

- **Cyclic time**: Sum of all slot delays in the table (`10 + 20 + 10 = 40 ms` in the example above).
- **Minimum slot delay**: Must be at least the full **frame transmission time** plus margin. For a header + 8 data bytes + checksum at `20 kbit/s` (~9–10+ bytes × 10 bits + Break), the slot delay is typically **`≥ 10 ms`**.
- **Multiple schedule tables**: A LIN master typically maintains several tables — e.g., Table `0` = Normal operation, Table `1` = Diagnostic, Tables `2..N` = special modes — and switches between them as needed.

---

## Part 7: Signals, Scaling & LDF Files

The 64-bit (8-byte) frame payload is packed into individual **Signals**, each defined by its **bit offset** and **bit length** (e.g., `Speed`: 3 bits at offset 0; `Torque`: 4 bits at offset 4).

### Signal Encoding & Decoding
```c
/* Receiver (Decoding): raw bits -> physical value */
physical = raw * factor + offset;

/* Sender (Encoding): physical value -> raw bits */
raw = (physical - offset) / factor;
```

### LDF (LIN Description File — `.ldf`)
A single shared `.ldf` configuration file acts as the contract across all nodes on the LIN cluster. It defines:
- **Nodes** (Master and all Slaves)
- **Frames** (ID, length, publisher/sender, subscribers/receivers)
- **Signals** (bit position, size, initial value)
- **Schedule tables** (slot order and delays)
- **Encoding definitions**:
  - Physical scaling: `encoded_signal { speed_calc: 20, 0 }` (factor = 20, offset = 0)
  - Logical/enum mapping: `logical_encoded_signal { 0 "running", 1 "Error", 2 "Torque mode" }`

---

## Part 8: LIN Frame Types

| Frame Type | Behavior & Usage |
|---|---|
| **Unconditional** | Standard frame sent according to the Schedule Table; single owner per ID, **no collisions**. |
| **Sporadic** | Not continuously active on the schedule table (or only sent when updated); used primarily for **testing** / master-initiated occasional updates. |
| **Event-triggered** | Scheduled periodically (e.g., ID `0x20` every `10 ms`); *any* slave with a pending event responds. High **collision risk** — if two slaves reply simultaneously, the master detects the collision and switches to a **Collision Resolution Table** (e.g., polling unconditional frames `0x02`, `0x09`, `0x07` in priority order one by one). **Rarely used** in practice. |
| **Diagnostic** | Carries **UDS** diagnostic traffic strictly on IDs `0x3C` (request) and `0x3D` (response). |

---

## Part 9: Diagnostics (UDS) & Transport Layer over LIN

LIN carries **UDS (Unified Diagnostic Services)** over the dedicated diagnostic frame IDs:

| Direction | PID / ID | Data Frame Layout (8 bytes) |
|---|---|---|
| **Request (Master)** | `0x3C` | `NAD \| PCI \| SID \| Data ...` |
| **Positive Response (Slave)** | `0x3D` | `NAD \| PCI \| RSID (= SID + 0x40) \| Data ...` |
| **Negative Response (Slave)** | `0x3D` | `NAD \| PCI \| 0x7F \| SID \| NRC` |

### Common UDS Services (SIDs)
| SID | Service Name |
|---|---|
| `0x22` | Read Data By Identifier |
| `0x2E` | Write Data By Identifier |
| `0x27` | Security Access |
| `0x31` | Routine Control (e.g., Erase Memory) |
| `0x34` | Request Download |

### LIN Transport Layer (PCI Byte)
- **NAD** (8 bits): **Node Address** identifying which slave ECU the diagnostic message targets.
- **PCI** (Protocol Control Information): **4-bit frame type** + **4-bit length** (or sequence counter). Because UDS payloads can reach **4095 bytes** while a LIN frame holds only 8 bytes (`NAD` + `PCI` + up to 6 data bytes), LIN uses a lightweight Transport Layer:

| PCI Type | Value | Meaning |
|---|---|---|
| **Single Frame (SF)** | `0` | Entire UDS payload fits in **6 bytes or fewer** |
| **First Frame (FF)** | `1` | Multi-frame start (> 6 bytes): uses an additional 8-bit length byte (12-bit total length, **max 4095 bytes**) |
| **Consecutive Frame (CF)** | `2` | Continuation frames after FF: `PCI = 2 \| CTR` (4-bit counter `0..15` that wraps around) |

---

## Part 10: Error Detection Mechanisms

| # | Mechanism | What It Catches |
|---|---|---|
| 1 | **PID Parity (`P0`, `P1`)** | Corrupted frame ID bits in the header |
| 2 | **Checksum (8-bit)** | Corrupted payload bytes (and PID in Enhanced checksum) |
| 3 | **Bit Monitoring** | Bus contention or short circuits (sender reads back every bit it drives) |
| 4 | **Break / Delimiter validation** | Framing errors or spurious noise pulses mistaken for frame start |
| 5 | **Sync field (`0x55`)** | Clock drift or baud-rate mismatch |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Using **Enhanced checksum** on LIN diagnostic frames (`0x3C` / `0x3D`) in LIN 2.x | Diagnostic frames (`0x3C` and `0x3D`) **always** use the **Classic checksum** (data bytes only), even in LIN 2.0/2.2A. |
| Thinking the Master cannot send data on LIN | The Master can send data by running both a **Master Task** (sends the Header) and an internal **Slave Task** (sends the Response). |
| Setting a Schedule Table slot delay shorter than the physical frame time | Always make each slot delay `≥` the maximum frame duration at the chosen baud rate (e.g., `≥ 10 ms` for an 8-byte frame at 20 kbit/s) so frames never overlap. |
| Assuming LIN slaves require expensive quartz crystals | The `0x55` Sync byte lets slaves measure bit timing with a timer and auto-sync their internal RC oscillator to the master's baud rate. |

---

## Summary

- **LIN** is a low-cost, ≤20 kbit/s single-wire open-drain sub-network under CAN, built for non-critical body electronics.
- **Single Master** sends the **Header** (`Break >13 low` + `Delimiter` + `Sync 0x55` + `PID`); the owning **Slave** sends the **Response** (`1–8 data bytes` + `Checksum`).
- **Classic checksum** covers data only (LIN 1.x & all diagnostic frames); **Enhanced checksum** covers data + PID (LIN 2.0+).
- Communication is deterministic via a **Schedule Table** and fully specified by a shared **LDF** file.
- **UDS over LIN** uses `0x3C` (request) and `0x3D` (response) with `NAD`, `PCI` (`SF`/`FF`/`CF`), and `SID`/`RSID`/`0x7F` negative responses.

---

## Check yourself

<details>
<summary>1. Why does every LIN frame begin with a Break (>13 low bits) followed by 0x55?</summary>

A normal UART byte can have at most 9 consecutive low bits (start bit + `0x00`), so a **Break (>13 low bits)** unambiguously marks the start of a LIN frame. The **Sync byte (`0x55` = `01010101`)** provides regular alternating edges so low-cost slave MCUs (without precision crystals) can measure bit time with a timer and auto-synchronize their baud rate.

</details>

<details>
<summary>2. How does a LIN receiver verify an 8-bit checksum?</summary>

The receiver adds all covered bytes using **sum-with-carry (modulo-255)** and adds the received checksum byte to that sum. Because the transmitter inverted the sum, a valid frame always yields **`0xFF`**.

</details>

<details>
<summary>3. What happens when two slaves respond simultaneously to an Event-Triggered frame?</summary>

A bus collision occurs, detected via bit monitoring / checksum / framing error. The master then switches to a **Collision Resolution Table** and polls each candidate slave's **Unconditional** frame individually in priority order.

</details>

---

## Interview questions

<details>
<summary>1. Walk me through a LIN frame. What are the classic vs. enhanced checksum and the diagnostic IDs 0x3C/0x3D?</summary>

A LIN frame has two parts:
1. **Header (sent only by the Master)**:
   - **Break** (`>13` dominant `0` bits) + **Delimiter** (`1–3` recessive `1` bits)
   - **Sync (`0x55`)** for slave baud-rate auto-synchronization
   - **PID (8 bits)**: 6-bit Frame ID (`0–63`) + 2 parity bits (`P0` even, `P1` odd)
2. **Response (sent by the owning Slave, or Master's slave task)**:
   - **1–8 Data bytes** (each sent as a standard UART byte)
   - **1-byte Checksum** (sum-with-carry, inverted)

- **Classic checksum** covers **data bytes only** — used in LIN 1.x and **always** used for diagnostic frames.
- **Enhanced checksum** covers **data bytes + PID** — used in LIN 2.0+ for standard data frames.
- **Diagnostic IDs**: `0x3C` (60) is the **Master Request** frame (`NAD | PCI | SID | Data`) and `0x3D` (61) is the **Slave Response** frame (`NAD | PCI | RSID | Data` or negative `0x7F | SID | NRC`).

</details>

<details>
<summary>2. How can you generate a LIN Break field if your MCU's UART peripheral has no dedicated LIN mode?</summary>

There are two standard software techniques:
1. **GPIO + Timer**: Reconfigure the TX pin as a GPIO, drive it low for `>13` bit times using a hardware timer, drive it high for the delimiter (`1–3` bit times), then switch the pin back to UART mode.
2. **Baud-rate halving**: Temporarily reduce the UART baud rate (e.g., to half), transmit `0x00` (so the 1 start bit + 8 data zeros stretch to ~18 normal bit times), wait for TX complete, and restore the normal baud rate.

</details>

<details>
<summary>3. What is an LDF file and what information does it contain?</summary>

**LDF (LIN Description File, `.ldf`)** is the shared network configuration contract for all nodes in a LIN cluster. It specifies the **Nodes** (master/slaves), **Frames** (ID, length, publisher, subscribers), **Signals** (bit offset and length inside the 64-bit payload), **Schedule Tables** (slot order and delays), and **Signal Encodings** (physical `factor`/`offset` formulas and logical enum strings).

</details>

<details>
<summary>4. How does LIN achieve noise immunity on a single wire without differential signaling?</summary>

LIN uses a wide **voltage threshold gap (noise margin)** referenced to `Vbat` (`12 V`) with a comparator/Schmitt trigger: the transmitter drives `<20% Vbat` for dominant `0` and `>80% Vbat` for recessive `1`, while the receiver accepts `<40% Vbat` as `0` and `>60% Vbat` as `1`. That 20% `Vbat` margin on both ends absorbs significant noise, and bit monitoring catches any remaining corruption.

</details>

---

## Related

- [Section 07 Index](README.md)
- [02 - CAN & CAN FD](02-CAN-and-CAN-FD.md)
- [03 - CAN TP (ISO-TP) & UDS on CAN](03-CAN-TP-ISO-TP-and-UDS.md)
- [01 - Communication Fundamentals & UART](../06-Communication-Protocols-and-DMA/01-Communication-Fundamentals-and-UART.md)
