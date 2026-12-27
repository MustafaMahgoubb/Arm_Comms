---
tags: [embedded, embedded/automotive, can, can-fd, arbitration, protocol]
aliases: [CAN, CAN FD, Controller Area Network, CAN Arbitration, Bit Stuffing, CAN Error States]
course: "07 - Automotive Networks, ADC & Exceptions"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 5, Topics 2–3"
---

# CAN & CAN FD (Controller Area Network)

> [!TIP]
> **TL;DR**: **CAN** replaces tangled point-to-point ECU wiring with a single differential twisted-pair broadcast bus (`120 Ω` terminated at both ends). There is **no master** — nodes compete via non-destructive **wired-AND arbitration** where **dominant `0` beats recessive `1`** (lowest ID wins). Five error checks plus `TEC`/`REC` counters isolate faulty nodes (`Error Active → Error Passive → Bus-Off`). **CAN FD** removes Classic CAN's `1 Mbit/s` and `8 B` limits by switching to `5–8+ Mbit/s` during the data phase (`BRS`) and extending payloads up to **64 bytes**.

| Feature | Classic CAN | CAN FD (Flexible Data Rate) |
|---|---|---|
| **Max bit rate** | `1 Mbit/s` (High-speed) / `125 kbit/s` (Low-speed) | `~1 Mbit/s` arbitration + **`5–8+ Mbit/s`** data phase (`BRS`) |
| **Max payload** | **8 bytes** (`DLC 0–8`) | **64 bytes** (`DLC 0–15`, non-linear above 8) |
| **CRC** | 15-bit | 17-bit (`≤16 B`) or 21-bit (`>16 B`) + 3-bit stuff count + parity |
| **Bit stuffing** | Dynamic 5-bit rule from SOF through CRC | Dynamic 5-bit rule SOF→Data; **fixed stuff bit every 4 bits** in CRC |

**Contents**
1. Why CAN? Controller vs. Transceiver
2. Physical Layer: Low-Speed vs. High-Speed
3. Core Characteristics & Message Types
4. Classic (11-bit) & Extended (29-bit) Frame Formats
5. Wired-AND Arbitration
6. Error Detection, Bit Stuffing & TEC/REC State Machine
7. Classic CAN Limitations
8. CAN FD: Frame Changes, DLC Table & Advantages

---

## Part 1: Why CAN? Controller vs. Transceiver

Before CAN, ECUs communicated over point-to-point links (like UART between every pair of ECUs), creating heavy wiring harnesses and tight coupling where changing one ECU affected others. **CAN** puts all ECUs on a **single shared bus**, providing clean **modularity** (add or remove an ECU without rewiring the rest) while meeting four automotive challenges: **high speed**, **noise immunity**, **robust error detection**, and **~40 m bus length**.

```
  ┌───────────────────┐     CAN-Tx / CAN-Rx     ┌─────────────────────┐      CAN-H ═══════╗
  │   MCU + CAN       │◄───────────────────────►│   CAN Transceiver   │                   ║ 120 Ω
  │   Controller      │   (UART-like digital)   │  (external IC,      │      CAN-L ═══════╝
  │ (builds/parses    │                         │   differential +    │   Twisted pair
  │  frames, CRC,     │                         │   bit monitoring)   │   (120 Ω both ends)
  │  arbitration)     │                         └─────────────────────┘
  └───────────────────┘
```

- **CAN Controller** (typically inside the MCU): Builds and parses frames, performs arbitration, bit stuffing, CRC, and error counting; exposes digital `CAN-Tx` / `CAN-Rx` lines (similar to UART).
- **CAN Transceiver** (external chip): Converts `CAN-Tx`/`CAN-Rx` to differential **`CAN-H` / `CAN-L`** voltage levels and feeds back the bus state for **bit monitoring**.

---

## Part 2: Physical Layer — Low-Speed vs. High-Speed

CAN uses a **twisted pair** (`CAN-H` and `CAN-L`) with **differential signaling** ($V_{\text{diff}} = V_{\text{CAN-H}} - V_{\text{CAN-L}}$) so common-mode electromagnetic noise affects both wires equally and cancels out. Two **`120 Ω` termination resistors** sit at the two physical ends of the bus to prevent signal reflections.

| CAN Type | Recessive (`1`) | Dominant (`0`) | Max Speed |
|---|---|---|---|
| **Low-speed (fault-tolerant)** | `CAN-H = 0 V`, `CAN-L = 5 V` | `CAN-H ≈ 3.6 V`, `CAN-L ≈ 1.4 V` | `125 kbit/s` |
| **High-speed** | `CAN-H = CAN-L = 2.5 V` ($V_{\text{diff}} = 0\text{ V}$) | `CAN-H ≈ 3.5 V`, `CAN-L ≈ 1.5 V` ($V_{\text{diff}} = 2\text{ V}$) | `1 Mbit/s` (Classic) / `5–8+ Mbit/s` (FD) |

---

## Part 3: Core Characteristics & Message Types

- **Broadcast**: Every node on the bus hears the active transmitter simultaneously.
- **Multi-master (no master/slave)**: Every node can initiate transmission when the bus is idle.
- **Priority = Message ID**: Arbitration is priority-based — the **numerically lowest ID wins**.
- **Single owner per ID**: Exactly **one ECU** may own (transmit) any given Message ID to avoid mid-frame collisions after arbitration.

### Message Transmission Types
| Type | Behavior |
|---|---|
| **Event** | Sent only when a specific event occurs (e.g., fault detected). |
| **Cyclic** | Sent periodically at a fixed interval (e.g., `1 ms`, `10 ms`). |
| **Event + Cyclic** | Sent periodically *and* immediately upon an event (e.g., temperature sent periodically, but transmitted immediately if it hits `100 °C`). |

---

## Part 4: Classic (11-bit) & Extended (29-bit) Frame Formats

### Classic (Standard, 11-bit ID) Frame
```
  ◄── Arbitration ──►
  ┌───┬─────────┬───┬───┬──┬───┬──────────┬─────┬───┬───┬───┬─────┬─────┐
  │SOF│ ID (11) │RTR│IDE│r0│DLC│ Data     │ CRC │CRC│ACK│ACK│ EOF │ IFS │
  │ 0 │  Msg ID │ 0 │ 0 │0 │ 4 │ 0–8 B    │ 15  │DEL│ 0 │DEL│  7  │  3  │
  │dom│         │   │std│  │0-8│          │     │ 1 │ack│ 1 │1111111│111│
  └───┴─────────┴───┴───┴──┴───┴──────────┴─────┴───┴───┴───┴─────┴─────┘
```

| Field | Size / Value | Meaning |
|---|---|---|
| **SOF** | 1 bit (`0` dominant) | Start of Frame — synchronizes all listening nodes. |
| **ID** | 11 bits | Message Identifier and arbitration priority (lowest wins). |
| **RTR** | 1 bit | Remote Transmission Request: `0` = Data frame, `1` = Remote request (rare in automotive because messages are cyclic). |
| **Arbitration field** | `ID + RTR` | Participates in bitwise arbitration. |
| **IDE / `r0`** | 1 bit (`0`) / 1 bit (`0`) | `IDE = 0` marks a standard 11-bit frame; `r0` is reserved dominant. |
| **DLC** | 4 bits (`0000`–`1000`) | Data Length Code: `0` to `8` bytes. |
| **Data** | `0–8` bytes | Message payload. |
| **CRC + CRC DEL** | 15 bits + 1 bit (`1`) | CRC computed from `SOF` through `Data`. `CRC DEL` gives receivers time to finish CRC verification. |
| **ACK + ACK DEL** | 1 bit + 1 bit (`1`) | Transmitter sends recessive `1`; **any** receiver that got a valid frame pulls the slot **dominant (`0`)** = positive ACK. |
| **EOF** | 7 bits (`1111111`) | End of Frame (7 recessive bits). |
| **IFS** | 3 bits (`111`) | Inter-Frame Space separating consecutive frames. |

### Extended (29-bit ID) Frame
```
  ┌───┬─────────┬─────┬─────┬──────────┬───┬─────┬───┬──────┬─────┐
  │SOF│ ID (11) │ SRR │ IDE │ ID ext   │RTR│r1 r0│DLC│ Data │ ... │
  │ 0 │ base ID │  1  │  1  │ 18 bits  │   │ 0 0 │ 4 │ 0–8B │     │
  │   │         │ rec │ ext │          │   │     │   │      │     │
  └───┴─────────┴─────┴─────┴──────────┴───┴─────┴───┴──────┴─────┘
```

- Provides $2^{29}$ identifiers without breaking backward compatibility: **`IDE = 0`** = Standard, **`IDE = 1`** = Extended.
- **Standard vs. Extended collision**: If a standard frame and an extended frame start with the **same 11-bit base ID**, the **standard frame wins** because it sends `RTR = 0` / `IDE = 0` (dominant) while the extended frame sends `SRR = 1` / `IDE = 1` (recessive).
- A classic controller listening to an extended frame sees `IDE = 1`, recognizes it is extended, and waits until the frame ends.

---

## Part 5: Wired-AND Arbitration

CAN uses **wired-AND** bus logic (just like I²C): if *any* node drives dominant (`0`), the bus reads `0`.

**Example**: Two nodes start transmitting simultaneously:
- `ID1 = 00000000001`
- `ID2 = 00000000010`

1. Both send identical bits through bit 9 (`000000000`).
2. At the **first differing bit** (bit 10):
   - `ID1` drives **dominant `0`**.
   - `ID2` drives **recessive `1`**, but **reads back `0`** on the bus.
3. `ID2` immediately realizes it **lost arbitration**, stops transmitting, and becomes a receiver.
4. `ID1` continues **without a single corrupted bit or wasted cycle** (non-destructive arbitration).

---

## Part 6: Error Detection, Bit Stuffing & TEC/REC State Machine

### Five Error Detection Mechanisms
| # | Mechanism | How It Works |
|---|---|---|
| 1 | **Bit Monitoring** | Transmitter compares every transmitted bit against the actual bus level (outside arbitration and ACK). |
| 2 | **CRC Check** | 15-bit CRC (Classic) or 17/21-bit CRC (FD) verified by all receivers. |
| 3 | **ACK Check** | Transmitter checks that at least one receiver pulled the ACK slot dominant (`0`). |
| 4 | **Bit Stuffing** | More than 5 consecutive identical bits in the stuffed region triggers a stuff error. |
| 5 | **Frame Format Check** | Fixed-format fields (`CRC DEL`, `ACK DEL`, `EOF`) must have their required recessive levels. |

### Bit Stuffing
CAN uses **NRZ + Bit Stuffing** (not Manchester encoding), handled automatically by the CAN controller: after **5 consecutive identical bits**, the transmitter inserts **1 opposite bit** (and receivers strip it).
- **Benefit 1 — Short-circuit / stuck-bus detection**: 6 consecutive identical bits immediately flag an error.
- **Benefit 2 — Clock synchronization**: Guarantees frequent signal edges so receivers stay synchronized.

### Error Frame
When *any* node (even the transmitter) detects an error, it transmits an **Error Frame**: a **6-bit Error Flag** (6 dominant bits if Error Active — intentionally violating the bit-stuffing rule so every node on the bus notices and discards the corrupted frame) followed by an **Error Delimiter**.

### Error Confinement: "Reward & Punishment" (`TEC` / `REC`)
Every CAN controller maintains two counters: **TEC** (Transmit Error Counter) and **REC** (Receive Error Counter). Counters **increase** on errors and **decrease** on successful transmissions/receptions, so a faulty node gradually isolates itself from the bus.

```
                      TEC ≥ 128 or REC ≥ 128
  ┌──────────────────┐ ────────────────────► ┌───────────────────┐     TEC > 255     ┌──────────────────┐
  │   Error Active   │                       │   Error Passive   │ ────────────────► │     Bus-Off      │
  │ (default state)  │ ◄──────────────────── │  sends recessive  │                   │ cannot transmit  │
  │ sends dominant   │   both counters < 128 │  error flags only │                   │   any frames     │
  │   error flags    │                       └───────────────────┘                   └────────┬─────────┘
  └────────▲─────────┘                                                                        │
           └─────────────────── SW reset or 128 × 11 recessive bits ──────────────────────────┘
```

| State | Entry Condition | Behavior |
|---|---|---|
| **Error Active** | Initial state (`TEC < 128` and `REC < 128`) | Transmits **active (dominant)** error flags. |
| **Error Passive** | `TEC ≥ 128` **or** `REC ≥ 128` | Transmits **passive (recessive)** error flags only (cannot disrupt other nodes' valid traffic). |
| **Bus-Off** | `TEC > 255` | **Disconnects from bus** — forbidden from sending any data. Recovers only via **SW reset** or observing **128 occurrences of 11 consecutive recessive bits**. |

---

## Part 7: Classic CAN Limitations

Classic CAN is fundamentally capped at **1 Mbit/s** and **8 bytes** of payload. Why can't Classic CAN simply clock faster than `1 Mbit/s`?
1. **Arbitration propagation delay**: Every node must see every other node's bit within the **same bit time** for bitwise arbitration to work, requiring $T_{\text{bit}} \ge 2 \times T_{\text{propagation}}$ across the bus (~40 m).
2. **ACK slot round-trip**: All receivers must pull the ACK bit dominant and the transmitter must read it back **within that single ACK bit time**.

**FlexRay** solved both speed (`10 Mbit/s`) and payload size, but required completely new hardware, controllers, and gateways — raising cost significantly. **CAN FD** was introduced as the cost-effective upgrade.

---

## Part 8: CAN FD — Frame Changes, DLC Table & Advantages

**CAN FD (Flexible Data Rate)** keeps the Classic CAN arbitration rate (`~1 Mbit/s`) during arbitration and ACK, then **switches to a higher bit rate (`5–8+ Mbit/s`)** exclusively during the data phase — from the `BRS` bit through the `CRC delimiter` — when only **one** winning node is transmitting.

### New / Changed Control Fields in CAN FD
| Field | Meaning |
|---|---|
| **RRS** | Remote Request Substitute (always dominant `0`; remote frames removed in FD). |
| **IDE** | Standard (`0`) vs. Extended (`1`) identifier. |
| **FDF** | **FD Format**: `1` = CAN FD frame (replaces Classic `r0`). |
| **BRS** | **Bit Rate Switch**: `1` = switch to the fast data-phase bit rate after this bit. |
| **ESI** | **Error State Indicator**: `0` = transmitter is Error Active, `1` = Error Passive. |
| **DLC** | 4 bits encoding **0 to 64 bytes** (non-linear table below). |
| **Data** | Up to **64 bytes**. |
| **Stuff count** | 3-bit counter (modulo 8) of dynamic stuff bits + 1 parity bit. |
| **CRC** | **17-bit** if payload `≤ 16 bytes`; **21-bit** if payload `> 16 bytes`. |

### Bit Stuffing Difference
- **Classic CAN**: Dynamic 5-bit stuffing from `SOF` through the end of `CRC`.
- **CAN FD**: Dynamic 5-bit stuffing from `SOF` through the end of `Data`, then **fixed stuff bits inserted after every 4 bits** inside the `CRC` field.

### CAN FD DLC Encoding Table
| DLC | `0–8` | `9` | `10` | `11` | `12` | `13` | `14` | `15` |
|---|---|---|---|---|---|---|---|---|
| **Payload (bytes)** | `0–8` | `12` | `16` | `20` | `24` | `32` | `48` | `64` |

### Advantages of CAN FD
- **High, stable speed** (`5–8+ Mbit/s` data phase) over the same `~40 m` bus distance.
- **Large payload**: Up to **64 bytes** per frame (8× Classic CAN).
- **Cheaper than FlexRay**: Reuses existing CAN transceivers/wiring with no dedicated FlexRay gateway required.
- **Backward-friendly**: Simpler network migration path alongside existing Classic CAN tooling and architecture.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Omitting the `120 Ω` termination resistors at both ends of a CAN bus | Without `120 Ω` at **both physical ends** (total measured resistance `≈ 60 Ω` unpowered), signal reflections corrupt frames, especially at high bit rates. |
| Assigning the same CAN Message ID to two different ECUs | Each CAN ID must have **one unique owner**. If two ECUs transmit the same ID with different payloads, arbitration finishes identically and they collide mid-data, causing bit errors and Bus-Off. |
| Thinking CAN FD runs the *entire* frame at 5–8 Mbit/s | Only the **data phase** (from `BRS` to `CRC delimiter`) runs at the higher rate; arbitration and ACK still run at the nominal (~1 Mbit/s) rate. |
| Confusing `REC ≥ 255` with Bus-Off | Only **`TEC > 255`** triggers **Bus-Off**; a receive-only error (`REC ≥ 128`) moves the node to Error Passive, not Bus-Off. |

---

## Summary

- **CAN** is a multi-master, broadcast, differential twisted-pair bus (`120 Ω` both ends) using **non-destructive wired-AND arbitration** (dominant `0` beats recessive `1`, lowest ID wins).
- **Standard** frames use 11-bit IDs (`IDE=0`); **Extended** frames use 29-bit IDs (`IDE=1`). Standard beats Extended on identical base IDs.
- **5 error checks** (bit monitoring, CRC, ACK, bit stuffing, format) drive `TEC`/`REC` through **Error Active → Error Passive (≥128) → Bus-Off (`TEC > 255`)**.
- **Classic CAN** is limited to `1 Mbit/s` by arbitration/ACK round-trip propagation delay and `8 B` payload.
- **CAN FD** adds `FDF`, `BRS`, `ESI`, 64-byte non-linear DLC, stuff count, and 17/21-bit CRC with fixed CRC stuffing.

---

## Check yourself

<details>
<summary>1. Two CAN nodes transmit ID 0x102 and ID 0x105 simultaneously. Which wins and what happens to the loser?</summary>

**`0x102` wins** because at the first differing bit (`0x102` = `...010`, `0x105` = `...101`), `0x102` sends dominant `0` while `0x105` sends recessive `1`. The `0x105` node reads back `0`, immediately stops transmitting, switches to receive mode, and retries once the bus is idle — with zero corruption to `0x102`.

</details>

<details>
<summary>2. What are the two benefits of CAN bit stuffing?</summary>

1. **Short-circuit / stuck-bus detection**: 6 consecutive identical bits violate the stuffing rule and immediately raise an error.
2. **Clock synchronization**: Guarantees frequent bit transitions (edges) under NRZ encoding so receivers stay phase-locked.

</details>

<details>
<summary>3. If a CAN FD frame has DLC = 13, how many data bytes does it carry and which CRC length is used?</summary>

`DLC = 13` encodes **32 bytes**. Since `32 > 16 bytes`, CAN FD uses the **21-bit CRC** (with fixed stuff bits every 4 bits).

</details>

---

## Interview questions

<details>
<summary>1. Explain CAN arbitration, bit stuffing, and error states.</summary>

- **Arbitration**: CAN is wired-AND (`0` dominant, `1` recessive). When multiple nodes start at `SOF`, they send their ID MSB-first while monitoring the bus. The first node to send `1` while reading `0` loses arbitration and immediately drops out without corrupting the winner's frame. Thus the **lowest ID wins** non-destructively.
- **Bit stuffing**: Under NRZ encoding, after **5 consecutive identical bits**, the controller inserts **1 opposite bit** (stripped by receivers). This guarantees edges for clock synchronization and detects stuck-bus faults (6 equal bits = stuff error).
- **Error states**: Managed by `TEC` (Transmit) and `REC` (Receive) error counters:
  - **Error Active** (`TEC, REC < 128`): normal operation, sends dominant error flags.
  - **Error Passive** (`TEC ≥ 128` or `REC ≥ 128`): sends recessive error flags only so it cannot disrupt the bus.
  - **Bus-Off** (`TEC > 255`): disconnected from transmitting until SW reset or `128 × 11` consecutive recessive bits.

</details>

<details>
<summary>2. CAN vs. CAN FD: what changes in the frame and why is speed limited in Classic CAN?</summary>

- **Why Classic CAN is capped at 1 Mbit/s**: (1) Bitwise **arbitration** requires every bit time to exceed twice the bus propagation delay ($T_{\text{bit}} \ge 2 \times T_{\text{prop}}$) so all nodes agree on the bus level; (2) the **ACK slot** requires receivers to assert dominant `0` and the transmitter to sample it within one bit time.
- **What changes in CAN FD**:
  - Replaces `RTR` with `RRS` (always `0`) and `r0` with `FDF = 1`.
  - Adds **`BRS`** (Bit Rate Switch to `5–8+ Mbit/s` for the data phase up to `CRC DEL`) and **`ESI`** (Error State Indicator).
  - Extends **DLC `9–15`** to non-linear payloads up to **64 bytes** (`12, 16, 20, 24, 32, 48, 64`).
  - Adds a **3-bit modulo-8 stuff count + parity** and upgrades CRC to **17-bit** (`≤16 B`) or **21-bit** (`>16 B`) with fixed stuff bits every 4 bits in the CRC field.

</details>

<details>
<summary>3. What is the difference between a CAN Controller and a CAN Transceiver?</summary>

The **CAN Controller** (inside the MCU) handles the digital Data Link Layer: framing, arbitration, bit stuffing, CRC, filtering, and `TEC`/`REC` error management over `CAN-Tx`/`CAN-Rx`. The **CAN Transceiver** (external IC) handles the Physical Layer: converting digital `Tx`/`Rx` to differential `CAN-H`/`CAN-L` voltages (`2.5 V` recessive, `3.5 V / 1.5 V` dominant on high-speed CAN) and feeding the bus state back for bit monitoring.

</details>

<details>
<summary>4. What happens if a Standard (11-bit) and an Extended (29-bit) CAN frame start simultaneously with the same 11-bit base ID?</summary>

The **Standard (11-bit) frame wins arbitration**. Immediately after the 11-bit base ID, the standard frame transmits dominant `RTR = 0` and `IDE = 0`, whereas the extended frame transmits recessive `SRR = 1` and `IDE = 1`. The extended node reads dominant `0` while driving recessive `1` and backs off.

</details>

---

## Related

- [Section 07 Index](README.md)
- [01 - LIN Protocol](01-LIN-Protocol.md)
- [03 - CAN TP (ISO-TP) & UDS on CAN](03-CAN-TP-ISO-TP-and-UDS.md)
- [04 - J1939 & XCP / CCP Calibration](04-J1939-and-XCP-CCP-Calibration.md)
- [01 - FlexRay Protocol](../08-FlexRay-and-Infineon-TriCore/01-FlexRay-Protocol.md)
