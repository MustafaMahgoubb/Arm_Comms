---
tags: [embedded, embedded/automotive, flexray, tdma, safety, protocol]
aliases: [FlexRay, FlexRay Protocol, TDMA, Static Dynamic Segment, Bus Guardian]
course: "08 - FlexRay & Infineon TriCore (AURIX)"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 6, Topic 1"
---

# FlexRay Protocol

> [!TIP]
> **TL;DR**: **FlexRay** is a deterministic, fault-tolerant automotive network designed to overcome CAN's arbitration jitter, lack of redundancy, and small payload, as well as LIN's single point of failure. It runs at **10 Mbit/s per channel** across **two channels (A & B)** — enabling either dual-channel redundancy or **20 Mbit/s** throughput — using a synchronized **TDMA** communication cycle split into a **Static segment** (fixed slots `0..63`), **Dynamic segment** (mini-slots), **Symbol Window**, and **NIT**, carrying up to **254 bytes** per frame with a **24-bit CRC**.

| Property | FlexRay Specification |
|---|---|
| **Bit rate** | `10 Mbit/s` per channel (up to `20 Mbit/s` across Channels A + B) |
| **Access method** | **TDMA** in Static segment (`0..63` slots) + priority mini-slots in Dynamic segment |
| **Frame layout** | `5-byte` Header (`40 bits`) + `≤ 254-byte` Payload + `24-bit` CRC Trailer |
| **Configuration format** | `FIBEX` / `XML` / `.arxml` (AUTOSAR) |
| **Safety features** | Dual-channel redundancy, global clock sync, optional **Bus Guardian** |

**Contents**
1. Why FlexRay? Limitations of CAN & LIN
2. TDMA Slot Table & Configuration
3. Physical Layer: Dual Channels & Differential Voltages
4. Synchronization, Cold Start & Bus Guardian
5. Communication Cycle: Static vs. Dynamic Segments
6. FlexRay Frame Structure

---

## Part 1: Why FlexRay? Limitations of CAN & LIN

| Protocol | Key Weaknesses Solved by FlexRay |
|---|---|
| **CAN** | Non-deterministic **arbitration** (lower-priority frames can be delayed), **no backup path** if the bus fails, small payload (`8 B` Classic / `64 B` FD), limited speed. |
| **LIN** | **Single point of failure** (if the master dies, the entire network stops), very low speed (`≤ 20 kbit/s`). |

**FlexRay** solved all of these at **10 Mbit/s** per channel, though at a significantly higher hardware/development cost — which is why **Automotive Ethernet** (even higher speed, lower cost per bit) eventually took over its role in modern vehicle architectures.

- **Core design**: Every node on the bus holds the **exact same TDMA Schedule Table** synchronized to a common global clock. Each ECU has dedicated time slots in which it may **Write (`W`)**, while any other node can **Read (`R`)**.
- **Fault isolation**: If one ECU dies, the rest of the network simply sees an empty slot for that ECU and keeps operating without interruption.
- **Main engineering challenge**: Maintaining tight **clock synchronization** across all ECUs.

---

## Part 2: TDMA Slot Table & Configuration

Every ECU stores the identical cluster slot schedule (up to **64 static slots**, `0–63`, per cycle):

| Slot | `0` | `1` | `2` | `3` | … | `63` |
|---|---|---|---|---|---|---|
| **ECU A** | `W` | `R` | `R` | `R` | … | … |
| **ECU B** | `R` | `W` | `R` | `R` | … | … |
| **ECU C** | `R` | `R` | `W` | `R` | … | … |
| **ECU D** | `R` | `R` | `R` | `W` | … | … |

- Schedules and cluster parameters are configured via **`FIBEX` / `XML` / `.arxml`** files (the same AUTOSAR `.arxml` ecosystem used for CAN and LIN).

---

## Part 3: Physical Layer — Dual Channels & Differential Voltages

FlexRay defines **Channel A** and **Channel B**, each using a differential wire pair (**`BP`** = Bus Plus, **`BM`** = Bus Minus). This supports three operating modes:
1. **Redundancy (Safety)**: Transmit identical data on both Channel A and Channel B.
2. **Double bandwidth (`20 Mbit/s`)**: Transmit different data on Channel A and Channel B simultaneously (`10 + 10 Mbit/s`).
3. **Power saving**: Operate on a single channel when redundancy/extra bandwidth is not needed.

### Differential Voltage Levels
| Bus State | `BP` | `BM` | Differential (`BP − BM`) |
|---|---|---|---|
| **Idle (low power)** | `0 V` | `0 V` | `0 V` |
| **Idle** | `2.5 V` | `2.5 V` | `0 V` |
| **Logic `1`** | `3.5 V` | `1.5 V` | `+2 V` |
| **Logic `0`** | `1.5 V` | `3.5 V` | `−2 V` |

> [!IMPORTANT]
> **Correction / Clarification**: The raw lecture notes wrote `2 V` for the Idle level; the standard FlexRay bus idle level is approximately **`2.5 V`** on both lines (`BP = BM = 2.5 V`, differential voltage = `0 V`).

---

## Part 4: Synchronization, Cold Start & Bus Guardian

- **Hardware architecture**: A FlexRay **Controller** exposes two channel interfaces (`Tx1/Rx1` and `Tx2/Rx2`), each wired to its own **Transceiver** (`BP`/`BM`).
- **Microtick vs. Macrotick**:
  - **Microtick**: Derived directly from each ECU's local oscillator (e.g., an `80 MHz` clock → `12.5 ns` per microtick).
  - **Macrotick**: The global cluster time unit shared across all synchronized ECUs (e.g., `1 ms = 80,000` microticks), continuously adjusted via **time-offset** and **frequency-offset** correction so every node stays locked together.
- **Sync frames**: Designated sync ECUs transmit frames with the **sync bit** and **cycle counter** set, allowing all other ECUs to measure drift and align their clocks.
- **Cold Start Frame**: Wakes up all ECUs and establishes initial cluster synchronization; sent **once at startup** (any authorized cold-start ECU may initiate it) and is not counted as a normal data slot.
- **Bus Guardian** *(optional)*: An independent watchdog-like hardware block sitting between the controller and transceiver that physically **prevents a faulty ("babbling idiot") node from transmitting outside its assigned TDMA slot**.

---

## Part 5: Communication Cycle — Static vs. Dynamic Segments

```
  ┌───────────────────────────────────────────────────────────────────────────────────┐
  │                           FlexRay Communication Cycle                             │
  ├─────────────────────────────────┬─────────────────────────────┬─────────┬─────────┤
  │       Static Segment (TDMA)     │       Dynamic Segment       │ Symbol  │   NIT   │
  │         Slots 0 … 63            │  Priority by lowest Frame ID│ Window  │(Network │
  │  Fixed-duration periodic slots  │   Event / Diag mini-slots   │         │Idle Time│
  └─────────────────────────────────┴─────────────────────────────┴─────────┴─────────┘
```

| Property | Static Segment | Dynamic Segment |
|---|---|---|
| **Slot numbering** | Fixed slots **`0 → 63`** (6-bit counter) | Begins immediately after the Static segment |
| **Purpose** | Periodic, **time-triggered** real-time data. If a node has nothing to send, it transmits a **Null frame**. | Lower-priority / event-driven / **diagnostic** data. Priority goes to the **lowest Frame ID**. |
| **Slot duration** | **Fixed** duration (an ECU may own multiple slots). | Variable via **mini-slots**: if nobody transmits in a mini-slot, it passes quickly; runs until the end of the cycle. |

Following the Dynamic segment are the **Symbol Window** (for special network symbols) and **NIT (Network Idle Time)** (used by controllers to compute and apply clock synchronization offsets before the next cycle starts).

---

## Part 6: FlexRay Frame Structure

```
  ┌────────────────────────────────────────────────────────┬───────────────────┬──────────────┐
  │                  Header — 5 bytes (40 bits)            │  Payload          │   Trailer    │
  ├────────┬───────────┬─────────────┬───────────┬─────────┤  0 – 254 bytes    │  24-bit CRC  │
  │ Status │ Frame ID  │ Payload Len │ Header CRC│  Cycle  │  (length in       │              │
  │ 5 bits │  11 bits  │ 7b (words)  │  11 bits  │  6 bits │   2-byte words)   │              │
  └────────┴───────────┴─────────────┴───────────┴─────────┴───────────────────┴──────────────┘
```

| Part | Size | Contents |
|---|---|---|
| **Header** | **5 bytes** (`40 bits`) | `Status (5 bits)` \| `Frame ID (11)` \| `Payload length (7, in words)` \| `Header CRC (11)` \| `Cycle count (6)` |
| **Payload** | **≤ 254 bytes** | Length is encoded in **2-byte words** (max `127 words × 2 = 254 bytes`). |
| **Trailer** | **24 bits** | Full-frame **CRC**. |

- **Header Status bits (5 bits)**: `Reserved`, `Payload preamble`, `Null frame`, `Sync frame`, `Startup frame`.

> [!IMPORTANT]
> **Correction / Clarification**: The FlexRay header contains **5 status bits** (`reserved`, `payload preamble`, `null frame`, `sync frame`, `startup frame`), giving `5 + 11 + 7 + 11 + 6 = 40 bits = 5 bytes ✓`. The "Cold start" indicator corresponds to the **`startup frame`** bit.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Assuming FlexRay's idle bus voltage is `2 V` | Standard FlexRay active Idle is **`2.5 V`** on both `BP` and `BM` (`Diff = 0 V`); low-power Idle is `0 V / 0 V`. |
| Confusing Payload Length units in the FlexRay header | The 7-bit Payload Length counts **2-byte words** (not bytes), so max `127 words = 254 bytes`. |
| Thinking a failed ECU brings down the FlexRay bus like a dead LIN master | Because every node holds the shared TDMA table, a dead ECU only leaves its own slot empty; the rest of the cluster continues operating normally. |
| Allowing a faulty node to corrupt other ECUs' TDMA slots | Use an optional hardware **Bus Guardian**, which physically blocks the transceiver outside the ECU's assigned slots. |

---

## Summary

- **FlexRay** delivers **10 Mbit/s per channel** across **2 channels (A & B)** — supporting dual-channel redundancy or **20 Mbit/s** aggregate throughput — to eliminate CAN's arbitration jitter and LIN's single point of failure.
- Every ECU shares a **TDMA Schedule Table** (`FIBEX / XML / .arxml`), synchronized via local **Microticks** and global **Macroticks** (time + frequency offset correction), initialized by **Cold Start frames**, and optionally policed by a **Bus Guardian**.
- Each cycle contains a **Static segment** (fixed slots `0..63`, Null frames when idle), **Dynamic segment** (priority mini-slots by lowest Frame ID), **Symbol Window**, and **NIT**.
- Frame layout: **5-byte (40-bit) Header** (`5 status + 11 ID + 7 len-words + 11 HCRC + 6 cycle`) + **≤254-byte Payload** + **24-bit CRC**.

---

## Check yourself

<details>
<summary>1. What are the three ways an automotive system can use FlexRay's Channel A and Channel B?</summary>

1. **Redundancy**: Duplicate the exact same frames on both channels for safety-critical fault tolerance.
2. **Higher throughput (20 Mbit/s)**: Send different data on Channel A and Channel B (`10 + 10 Mbit/s`).
3. **Power saving**: Run on a single channel when redundancy or extra bandwidth is unnecessary.

</details>

<details>
<summary>2. What is the maximum FlexRay payload size and why is it an even number of bytes?</summary>

**254 bytes**, because the 7-bit Payload Length field in the header encodes the length in **2-byte words** (`0..127 words × 2 bytes = 0..254 bytes`).

</details>

<details>
<summary>3. What does a Bus Guardian do on a FlexRay node?</summary>

It acts as an independent hardware watchdog between the FlexRay controller and transceiver, physically preventing a malfunctioning node from transmitting outside its assigned TDMA slot and corrupting other ECUs' frames.

</details>

---

## Interview questions

<details>
<summary>1. Why was FlexRay introduced? Static vs. dynamic segment? Why is synchronization critical?</summary>

- **Why introduced**: To fix **CAN's** non-deterministic arbitration (lower-priority messages can be delayed), lack of physical redundancy, and small payload/speed, as well as **LIN's** single point of failure (master) and low speed — providing deterministic **10–20 Mbit/s** safety-critical communication (later succeeded by Automotive Ethernet due to cost).
- **Static vs. Dynamic segment**:
  - **Static segment**: Fixed-duration **TDMA** slots (`0..63`) for deterministic, periodic time-triggered data (sends a **Null frame** if no data is ready).
  - **Dynamic segment**: Starts after the static segment for event-driven/diagnostic traffic using **mini-slots** prioritized by the **lowest Frame ID**; unused mini-slots pass quickly.
- **Why synchronization is critical**: Because FlexRay has **no collision arbitration** in the static segment — ECUs rely entirely on a shared **Macrotick** clock (derived from local Microticks with time and frequency offset correction) so each node transmits strictly inside its own TDMA slot without overlapping neighbors.

</details>

<details>
<summary>2. Break down the 40-bit (5-byte) FlexRay header.</summary>

The 5-byte header contains:
- **Status bits (5 bits)**: `Reserved`, `Payload preamble`, `Null frame`, `Sync frame`, `Startup frame` (cold-start indicator).
- **Frame ID (11 bits)**: Identifies the slot/frame.
- **Payload length (7 bits)**: Number of 2-byte words (`≤ 127` → `≤ 254 bytes`).
- **Header CRC (11 bits)**: Protects the header fields.
- **Cycle count (6 bits)**: Current communication cycle counter (`0–63`).

Total: `5 + 11 + 7 + 11 + 6 = 40 bits = 5 bytes`.

</details>

<details>
<summary>3. Explain FlexRay differential voltage levels for Idle, Logic 1, and Logic 0.</summary>

Each channel uses `BP` and `BM`:
- **Idle (low power)**: `BP = 0 V`, `BM = 0 V` (`Diff = 0 V`).
- **Idle (active)**: `BP = 2.5 V`, `BM = 2.5 V` (`Diff = 0 V`).
- **Logic `1`**: `BP = 3.5 V`, `BM = 1.5 V` (`Diff = +2 V`).
- **Logic `0`**: `BP = 1.5 V`, `BM = 3.5 V` (`Diff = −2 V`).

</details>

<details>
<summary>4. What is the difference between a Microtick and a Macrotick in FlexRay?</summary>

A **Microtick** is derived directly from an individual ECU's local oscillator (e.g., `12.5 ns` at `80 MHz`). A **Macrotick** is the cluster-wide synchronized time unit (e.g., `1 ms = 80,000` microticks) kept identical across all ECUs through continuous time-offset and frequency-offset correction driven by sync frames.

</details>

---

## Related

- [Section 08 Index](README.md)
- [02 - Infineon TriCore (AURIX)](02-Infineon-TriCore-AURIX.md)
- [02 - CAN & CAN FD](../07-Automotive-Networks-ADC-and-Exceptions/02-CAN-and-CAN-FD.md)
- [01 - LIN Protocol](../07-Automotive-Networks-ADC-and-Exceptions/01-LIN-Protocol.md)
