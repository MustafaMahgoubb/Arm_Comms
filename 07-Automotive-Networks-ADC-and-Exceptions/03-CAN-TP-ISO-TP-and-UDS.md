---
tags: [embedded, embedded/automotive, can-tp, iso-tp, uds, can, diagnostics]
aliases: [CAN TP, ISO-TP, ISO 15765-2, UDS on CAN, Flow Control, BS STmin]
course: "07 - Automotive Networks, ADC & Exceptions"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 5, Topic 4"
---

# CAN TP (ISO-TP) & UDS on CAN

> [!TIP]
> **TL;DR**: **CAN TP (ISO-TP, ISO 15765-2)** is the software transport layer that splits large **UDS** diagnostic messages (up to **4095 bytes**) into 8-byte CAN frames and reassembles them with flow control. It uses 4 frame types encoded in the **PCI** byte: **Single Frame (SF)**, **First Frame (FF)**, **Consecutive Frame (CF)**, and **Flow Control (FC)** — where **FC is always sent by the receiver** to control **Block Size (`BS`)** and minimum separation time (**`STmin`**).

| Frame Type | PCI Upper Nibble | PCI Lower Nibble + Extra Bytes | Max Data in Classic CAN |
|---|---|---|---|
| **Single Frame (SF)** | `0` | 4-bit length (`1–7`) | **7 bytes** |
| **First Frame (FF)** | `1` | 12-bit total length (up to `4095`) | **6 bytes** |
| **Consecutive Frame (CF)** | `2` | 4-bit sequence number (`0–15`, wraps) | **7 bytes** |
| **Flow Control (FC)** | `3` | 4-bit Flow Status (`FS`) + `BS` + `STmin` | — (control only) |

**Contents**
1. Why CAN TP? Addressing vs. LIN
2. The Four ISO-TP Frame Types (PCI Byte)
3. Flow Control: `FS`, `BS`, `STmin` & Padding
4. CAN FD TP Adaptation
5. Walkthrough Scenarios: Single Frame & 1000-Byte Multi-Frame

---

## Part 1: Why CAN TP? Addressing vs. LIN

**UDS (Unified Diagnostic Services)** messages — such as flashing firmware or reading large diagnostic blocks — can be up to **4095 bytes** long, whereas a Classic CAN frame carries at most **8 bytes**. UDS therefore runs on top of a software transport protocol: **CAN TP (ISO 15765-2 / ISO-TP)**, which segments large payloads into chunks on the transmitter and reassembles them on the receiver.

- **No NAD byte on CAN**: Unlike LIN (which only has two diagnostic IDs `0x3C`/`0x3D` and therefore requires an 8-bit `NAD` byte inside the payload), CAN has abundant identifiers. Each ECU is simply assigned its own **Request CAN ID** and **Response CAN ID** (e.g., `0x1000` for Request, `0x1001` for Response).

---

## Part 2: The Four ISO-TP Frame Types (PCI Byte)

Every ISO-TP frame begins with a **PCI (Protocol Control Information)** field whose upper 4 bits identify the frame type:

```
  Single Frame (SF)       ┌───────────┬─────────────────────────────────────────┐
                          │ PCI 0|len │           Data ≤ 7 B (pad 0xFF/0xAA)    │
                          └───────────┴─────────────────────────────────────────┘

  First Frame (FF)        ┌───────────────────┬─────────────────────────────────┐
                          │  PCI 1|len (12b)  │           Data 6 B              │
                          └───────────────────┴─────────────────────────────────┘

  Consecutive Frame (CF)  ┌───────────┬─────────────────────────────────────────┐
                          │ PCI 2|SN  │           Data 7 B (SN = 0..15)         │
                          └───────────┴─────────────────────────────────────────┘

  Flow Control (FC)       ┌───────────┬────────┬────────┬───────────────────────┐
                          │ PCI 3|FS  │   BS   │ STmin  │    Padding (unused)   │
                          └───────────┴────────┴────────┴───────────────────────┘
                            FS: 0 = CTS (Continue) · 1 = Wait · 2 = Overflow/Abort
                            * FC is ALWAYS sent by the receiver
```

| Frame | PCI Format | Payload Capacity |
|---|---|---|
| **Single Frame (SF)** | 4-bit type `0` + 4-bit length | Up to **7 bytes** of data |
| **First Frame (FF)** | 4-bit type `1` + 12-bit total message length (max **4095 bytes**) | **6 bytes** of data |
| **Consecutive Frame (CF)** | 4-bit type `2` + 4-bit sequence counter (`SN`, starts at `1`, wraps `0..15`) | Up to **7 bytes** of data |
| **Flow Control (FC)** | 4-bit type `3` + 4-bit Flow Status (`FS`) \| `BS` (1 B) \| `STmin` (1 B) | — (no UDS payload) |

---

## Part 3: Flow Control — `FS`, `BS`, `STmin` & Padding

- **Flow Status (`FS`)**:
  - `0` = **CTS** (Clear To Send — continue sending CFs)
  - `1` = **Wait** (pause — receiver is busy, wait for another FC)
  - `2` = **Overflow / Abort** (abort the multi-frame transfer)
- **Block Size (`BS`)**: How many **Consecutive Frames (CFs)** the sender may transmit before pausing to wait for the next `FC` frame. (`BS = 0` means send all remaining CFs without waiting for another FC.)
- **Separation Time Minimum (`STmin`)**: Minimum time gap the sender must wait between consecutive `CF` frames.
- **Receiver controls flow**: **`FC` is ALWAYS sent by the receiver** (contrast this with LIN, where the master controls all bus timing).
- **Padding**: Unused trailing bytes in an 8-byte CAN frame are filled with a fixed padding byte (typically **`0xFF`** or **`0xAA`**) so the frame length stays fixed and actual data boundaries remain clear.

---

## Part 4: CAN FD TP Adaptation

When ISO-TP runs over **CAN FD** (where a single frame can carry up to **64 bytes**), a 4-bit SF length nibble (`0–15`) is not enough for single frames larger than 7 bytes. CAN FD TP uses an extended Single Frame header:

```
  ┌───────────┬──────────────────┬───────────────────────────────────┐
  │ PCI = 0x00│ Length (1 byte)  │         Data (up to 62 B)         │
  └───────────┴──────────────────┴───────────────────────────────────┘
```

---

## Part 5: Walkthrough Scenarios

### Scenario 1 — Single Frame (5 bytes)
- **Request** on CAN ID `0x1000`:
  ```
  05  B0  B1  B2  B3  B4  AA  AA
  ▲   └──── 5 data bytes ────┘ └── padding
  SF (type 0, len 5)
  ```
- **Response** returned by the ECU on CAN ID `0x1001`.

### Scenario 2 — Multi-Frame Transfer (1000 bytes)
```
  Sender (Tester / ECU A)                          Receiver (ECU B)
  ───────────────────────                          ────────────────
        │ ── FF (len = 1000, first 6 data bytes) ─────────► │
        │ ◄─ FC (FS = 0 CTS, BS = 3, STmin = 10 ms) ─────── │
        │                                                   │
        │ ── CF 0x21 (7 B) ───────────────────────────────► │
        │        [wait ≥ 10 ms]                             │
        │ ── CF 0x22 (7 B) ───────────────────────────────► │
        │        [wait ≥ 10 ms]                             │
        │ ── CF 0x23 (7 B) ───────────────────────────────► │
        │                                                   │
        │ ◄─ FC (Wait, or CTS with new BS = 10) ─────────── │
        │                 ... repeat until ...              │
        │ ── Final CF (remaining bytes + padding) ────────► │
```

1. Sender transmits **FF** containing total length `1000` (`0x13 0xE8`) + first 6 bytes.
2. Receiver replies with **FC** (`CTS`, `BS = 3`, `STmin = 10 ms`).
3. Sender transmits 3 Consecutive Frames (`0x21`, `0x22`, `0x23`), each carrying 7 bytes and spaced by `10 ms`.
4. Sender pauses and waits for the next **FC** (receiver can send `Wait` if its buffer is full, or `CTS` with a new `BS = 10`).
5. Process repeats until the final block completes all 1000 bytes.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Thinking the sender transmits Flow Control (`FC`) | **`FC` is ALWAYS sent by the receiver** to throttle the sender according to its receive buffer capacity. |
| Starting the first Consecutive Frame sequence number at `0` (`0x20`) | The First Frame (`FF`) counts as sequence 0; the first Consecutive Frame starts at **`SN = 1` (`0x21`)**, increments to `0x2F`, then wraps to `0x20`. |
| Forgetting that `FF` carries only 6 data bytes, not 7 | `FF` uses **2 bytes** for its PCI (`4-bit type 1` + `12-bit length`), leaving **6 data bytes** in an 8-byte Classic CAN frame. |
| Leaving unused CAN bytes uninitialized | Always pad unused trailing bytes with a deterministic fill value (`0xFF` or `0xAA`) as required by the OEM specification. |

---

## Summary

- **CAN TP (ISO 15765-2)** segments UDS messages up to **4095 bytes** over CAN using dedicated per-ECU Request/Response CAN IDs (no `NAD` byte).
- Four PCI frame types: **SF** (`0|len`, ≤7 B), **FF** (`1|12b len`, 6 B), **CF** (`2|SN`, 7 B), **FC** (`3|FS`, `BS`, `STmin`).
- **Receiver** controls pacing via **`FC`** (`FS`: `0=CTS`, `1=Wait`, `2=Overflow/Abort`), **`BS`** (CFs per block), and **`STmin`** (minimum delay between CFs).
- **CAN FD TP** adds a 1-byte length field (`PCI | length | Data`) for payloads >7 bytes in a single frame.

---

## Check yourself

<details>
<summary>1. Why doesn't CAN TP need a NAD byte like LIN diagnostics does?</summary>

LIN only reserves two diagnostic frame IDs (`0x3C` and `0x3D`) for the entire bus, so an 8-bit `NAD` byte is needed inside the payload to address a specific slave. CAN has plenty of identifiers, so each ECU gets its own dedicated **Request CAN ID** and **Response CAN ID** (e.g., `0x1000` / `0x1001`).

</details>

<details>
<summary>2. How many bytes of UDS payload fit in a Single Frame vs. a First Frame on Classic CAN?</summary>

- **Single Frame (SF)**: **7 bytes** (1 byte PCI + 7 bytes data).
- **First Frame (FF)**: **6 bytes** (2 bytes PCI for type + 12-bit length + 6 bytes data).

</details>

<details>
<summary>3. What does the receiver do if its buffer is temporarily full during a multi-frame transfer?</summary>

It sends a **Flow Control (`FC`)** frame with **`FS = 1` (Wait)**, telling the sender to pause sending Consecutive Frames until the receiver sends a subsequent `FC` with `FS = 0` (`CTS`), or `FS = 2` (`Overflow/Abort`) if it cannot accept the message.

</details>

---

## Interview questions

<details>
<summary>1. Explain ISO-TP: single, first, consecutive, and flow-control frames. What are BS and STmin?</summary>

**ISO-TP (ISO 15765-2)** segments messages up to 4095 bytes over CAN using 4 frame types identified by the upper nibble of the PCI byte:
- **Single Frame (SF, `0|len`)**: Complete message in one frame (≤7 data bytes on Classic CAN).
- **First Frame (FF, `1|12-bit len`)**: Starts a multi-frame transfer, carries total length (up to 4095) and the first 6 data bytes.
- **Consecutive Frame (CF, `2|SN`)**: Carries 7 data bytes per frame with a 4-bit sequence counter (`1..15`, wrapping to `0`).
- **Flow Control (FC, `3|FS | BS | STmin`)**: **Always sent by the receiver** with Flow Status (`0=CTS`, `1=Wait`, `2=Overflow/Abort`), **Block Size (`BS`)** = how many CFs the sender may send before waiting for the next `FC`, and **`STmin`** = minimum separation time between consecutive CFs.

</details>

<details>
<summary>2. Walk through how a 1000-byte UDS message is transmitted over Classic CAN using ISO-TP.</summary>

1. Sender transmits **FF** with 12-bit length `1000` (`0x13 0xE8`) + first 6 bytes.
2. Receiver replies with **FC** (`FS=0 CTS`, e.g., `BS=3`, `STmin=10 ms`).
3. Sender transmits 3 **CF**s (`0x21`, `0x22`, `0x23`), each with 7 bytes, separated by `≥10 ms`.
4. Receiver sends the next **FC** (`CTS` with a new `BS`, or `Wait` if busy).
5. This repeats until all 1000 bytes are delivered, with unused bytes in the final CF padded (e.g., `0xFF` or `0xAA`).

</details>

<details>
<summary>3. How does ISO-TP change when moving from Classic CAN to CAN FD?</summary>

On Classic CAN, a Single Frame's 4-bit length field only covers `1–7` bytes. On CAN FD (payload up to 64 bytes), Single Frames larger than 7 bytes use a 2-byte header (`PCI = 0x00` followed by a **1-byte length** field, then `Data`), allowing up to 62 bytes in a single frame without triggering a multi-frame `FF`/`FC`/`CF` exchange.

</details>

<details>
<summary>4. How does ISO-TP detect a lost Consecutive Frame during a multi-frame transfer?</summary>

Each Consecutive Frame carries a 4-bit **sequence number (`SN`)** in the lower nibble of its PCI byte (`0x21`, `0x22`, …, `0x2F`, `0x20`, …). If the receiver sees an unexpected sequence number (e.g., `0x23` directly after `0x21`), it detects the missing frame and aborts the reception.

</details>

---

## Related

- [Section 07 Index](README.md)
- [01 - LIN Protocol](01-LIN-Protocol.md)
- [02 - CAN & CAN FD](02-CAN-and-CAN-FD.md)
- [04 - J1939 & XCP / CCP Calibration](04-J1939-and-XCP-CCP-Calibration.md)
