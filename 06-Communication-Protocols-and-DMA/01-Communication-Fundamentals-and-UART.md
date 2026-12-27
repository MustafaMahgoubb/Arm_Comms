---
tags: [embedded, embedded/comms, uart, usart, serial, baud-rate]
aliases: [Communication Fundamentals, UART, USART, Baud Rate Register, BRR, Shadow Register, NRZ, Manchester]
course: "06 - Communication Protocols & DMA"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 4, Topics 1–2"
---

# Communication Fundamentals & UART

> [!TIP]
> **TL;DR**: A digital communication protocol is a **contract** defining speed, start condition, data width, and end condition. **UART** is an asynchronous, full-duplex, frame-based protocol (`Start | Data | Parity | Stop`) that uses a **shadow Data Register (`DR`)** (`TDR` on write, `RDR` on read) backed by shift registers, three key status flags (`TXE`, `TC`, `RXNE`), and a fractional baud-rate divider (`BRR`) to transfer bytes without a shared clock wire.

| Property | Asynchronous (UART) | Synchronous (SPI, I²C) |
|---|---|---|
| **Clock wire** | No (both sides agree on baud rate) | Yes (`CLK` pin + data pin) |
| **Sampling** | Timed by agreed baud rate | Sampled on `CLK` rising/falling edge |
| **Duplex** | Full-duplex (separate `TX`/`RX`) | SPI: Full-duplex · I²C: Half-duplex |

**Contents**
1. Analog, Digital PWM, and Digital Protocols
2. Protocol Contract, Sync vs. Async, and Duplex Modes
3. UART Architecture, Wiring, and Frame Format
4. The Shadow Data Register (`DR`) and Status Flags
5. Four Ways to Transmit a Buffer (Polling → DMA)
6. Bit Decoding: NRZ vs. Manchester
7. Fractional Baud Rate (`BRR`) Calculation

---

## Part 1: Analog, Digital PWM, and Digital Protocols

Embedded systems exchange information between devices using three broad signaling approaches:

| Type | Core Idea | Example |
|---|---|---|
| **Analog** | The voltage level itself *is* the message. | Tachometer: `3000 mV` = `3000 RPM`. |
| **Digital PWM** | Duty cycle carries the data (low frequency ~100 Hz, low speed, low cost). | A slave ECU outputs a duty-cycle pattern on a `PWM_Diag` line to signal *"I have a fault"* + fault code. |
| **Digital Protocol** | Discrete bits structured inside an agreed-upon frame. | `UART`, `SPI`, `I²C`, `CAN`, `LIN`, … |

---

## Part 2: Protocol Contract, Sync vs. Async, and Duplex Modes

### Components of a Protocol ("The Contract")

Every communication protocol is a **contract** specifying the exact frame/message rules agreed upon by transmitter and receiver:

1. **Speed**: Transmit bit time equals receive bit time (e.g., `1 ms` per bit).
2. **Start condition**: Unambiguous signal marking the beginning of a frame.
3. **Fixed data size**: Agreed payload width (e.g., `8 bits`).
4. **End condition**: Unambiguous signal marking the end of a frame.

### Asynchronous vs. Synchronous

```
Asynchronous (UART) — no clock wire; both sides agree on baud rate:
  Idle(1)  Start(0)  D0  D1  D2  D3  D4  D5  D6  D7  Stop(1)
  ────────┐        ┌───┐   ┌───────┐   ┌───┐       ┌─────────
          └────────┘   └───┘       └───┘   └───────┘
                   ▲   ▲   ▲   ▲   ▲   ▲   ▲   ▲
                   sample at bit centers using local baud clock

Synchronous (SPI / I²C) — shared CLK pin defines exact sampling edges:
  CLK  ───┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌───
          └─┘  └─┘  └─┘  └─┘  └─┘  └─┘  └─┘  └─┘
            ▲    ▲    ▲    ▲    ▲    ▲    ▲    ▲   (sample on edge)
  DATA ───[ D0 ][ D1 ][ D2 ][ D3 ][ D4 ][ D5 ][ D6 ][ D7 ]───
```

| Aspect | Asynchronous | Synchronous |
|---|---|---|
| **Clock wire** | No (both sides agree on speed/baud rate) | Yes (`CLK` pin + data pin) |
| **Sampling** | Timed internally using the baud rate | Triggered directly on rising or falling `CLK` edge |
| **Examples** | UART | SPI, I²C |

### Duplex Modes

| Duplex Mode | Meaning | Example |
|---|---|---|
| **Simplex / Half-Duplex** | One direction only (simplex), or one shared pin for both directions at different times (half-duplex). | I²C (half-duplex) |
| **Full-Duplex** | Separate `TX` and `RX` pins transmitting and receiving simultaneously. | UART, SPI |

> [!WARNING]
> **UART is NOT a complete standard**: UART only defines the **frame format** (bits, start, stop, parity). The **physical layer** — voltage levels (`±15 V`, `5 V`, `3.3 V`), connectors, and wiring — is defined separately by a vendor or physical standard such as **RS-232** or **RS-485**.

---

## Part 3: UART Architecture, Wiring, and Frame Format

**UART** stands for **Universal Asynchronous Receiver Transmitter** (STM32's Black Pill includes **USART** peripherals, which support both Synchronous and Asynchronous modes).

### Wiring

Two UART devices connect with **crossed data lines** and a **mandatory common ground**:

```
  ┌─────────┐           ┌─────────┐
  │  MCU A  │           │  MCU B  │
  │      TX ├──────────►│ RX      │
  │      RX │◄──────────┤ TX      │
  │     GND ├───────────┤ GND     │  ← required reference for voltage levels
  └─────────┘           └─────────┘
```

Without a shared `GND`, neither side has a common voltage reference to distinguish logic `0` from logic `1`.

### UART Frame Format

```
  ┌─────────┬──────────────────────────────┬───────────┬──────────┐
  │ Start 0 │   Data: 8 bits (LSB first)   │  Parity   │  Stop 1  │
  │ (1 bit) │   D0  D1  D2  D3  D4  D5  D6 D7 │ (optional)│ (1–2 bit)│
  └─────────┴──────────────────────────────┴───────────┴──────────┘
```

| Field | Value / Rule |
|---|---|
| **Start** | Always `Low` (`0`), 1 bit — wakes the receiver from the idle `High` (`1`) state. |
| **Data** | `8 bits` (`D0` … `D7`), transmitted **LSB first**. |
| **Parity** | Optional error-detection bit (`Even` or `Odd`). |
| **Stop** | Always `High` (`1`), 1 (or 2) bits — guarantees a rising edge before the next Start bit. |

- **Even parity**: parity bit = `1` if the count of `1`s in the data bits is **odd** (making the total count of `1`s **even**).
- **Odd parity**: parity bit = `1` if the count of `1`s in the data bits is **even** (making the total count of `1`s **odd**).

---

## Part 4: The Shadow Data Register (`DR`) and Status Flags

UART's `DR` register is a **shadow register**: software accesses a **single memory-mapped address**, which routes to two physically separate registers depending on whether the CPU performs a write or a read.

```
                         ┌──────────────────────────────┐
     CPU Write ─────────►│  TDR  │───►│ Tx Shift Reg │──┼──► TX pin
               DR        ├───────┘    └──────────────┘  │
         (1 address)     │                              │
     CPU Read  ◄─────────┤  RDR  │◄───│ Rx Shift Reg │◄─┼─── RX pin
                         └──────────────────────────────┘
```

- **Write to `DR`** → loads **TDR** (Transmit Data Register) → hardware copies it into the **Tx Shift Register** → shifts bits out on `TX`.
- **Read from `DR`** ← reads **RDR** (Receive Data Register) ← hardware transfers completed byte from the **Rx Shift Register** ← shifted in from `RX`.
- Because of the shift registers, software can safely write the next byte into `TDR` while the previous byte is still being shifted out on the wire (double-buffered transmit/receive).

### Core Status Flags

| Flag | Full Name | Meaning |
|---|---|---|
| **`TXE`** | Transmit Data Register Empty | `1` → `TDR` is empty (its byte moved to the Tx shift register); safe to write the next byte to `DR`. |
| **`TC`** | Transmission Complete | `1` → both `TDR` and the Tx shift register are empty; the final frame has completely finished shifting out onto the `TX` pin. |
| **`RXNE`** | Receive Data Register Not Empty | `1` → a received byte has been transferred to `RDR`; software can read it from `DR`. |

---

## Part 5: Four Ways to Transmit a Buffer (Polling → DMA)

Sending a multi-byte buffer (e.g., 1024 bytes) can be designed in four progressively better ways:

| Method | Code Idea | Verdict |
|---|---|---|
| **① Synchronous (Polling)** | `for (i < 1024) { DR = buf[i]; while (!TXE); }` | **Blocking — bad**: CPU stalls for the entire transmission. |
| **② Runnable (Periodic Poll)** | Every `1 ms`: `if (TXE) DR = next_byte;` | **Wastes CPU time**: checks the flag periodically even when nothing is being sent, and caps throughput to the runnable period. |
| **③ Interrupt-Driven** | Enable `TXE` interrupt; the ISR writes the next byte into `DR`. | **Much better**, but firing 1 interrupt per byte still adds context-switch latency/overhead. |
| **④ DMA** | DMA controller moves bytes from RAM buffer to `DR` autonomously on each `TXE` event. | **Best**: CPU is almost completely free (only 1 interrupt at completion). |

### Interrupt-Driven Asynchronous Buffer Driver Pattern

```c
typedef struct {
    u8 *Buffer;
    u32 length;
} Buffer_t;

static Buffer_t Buf;
static u32 idx;
static volatile u8 Busy;
static UART_cbf_t cbf;

void UART_registerCbf(UART_cbf_t f) {
    cbf = f;
}

void SendBuffer(u8 *buf, u32 len) {
    if (Busy) return;              /* ensure peripheral is not busy */
    Busy       = 1;
    Buf.Buffer = buf;
    Buf.length = len;
    idx        = 0;
    Enable_TXE_Interrupt();
    DR = buf[idx++];               /* kick off transfer by sending first byte */
}

void USART_IRQHandler(void) {
    if (TXE) {
        if (idx < Buf.length) {
            DR = Buf.Buffer[idx++];
        } else {
            Busy = 0;
            Disable_TXE_Interrupt();
            if (cbf) cbf();        /* transfer done → notify upper layer */
        }
    }
}
```

### UART Configuration Struct

```c
typedef struct {
    u32       Baudrate;
    UART_Inst inst;     /* UART1 / UART2 / UART6 base address */
    cbf_t     cbf_Rx;   /* RX completion callback */
    cbf_t     cbf_Tx;   /* TX completion callback */
} UART_cfg_t;
```

---

## Part 6: Bit Decoding: NRZ vs. Manchester

| Aspect | NRZ (Non-Return-to-Zero) | Manchester |
|---|---|---|
| **Core idea** | Standard level encoding: sample the voltage at the **middle** of each bit period. | Each bit is encoded as a **mid-bit transition** (e.g., `1` = falling edge, `0` = rising edge per IEEE 802.3). |
| **Clocking** | Requires both sides to agree on an accurate baud rate. | **Self-clocking** (every bit contains a transition to synchronize on). |
| **Hardware support** | Directly supported by standard UART peripherals. | If the hardware peripheral does not support it, it must be implemented in software. |

---

## Part 7: Fractional Baud Rate (`BRR`) Calculation

STM32 USART generates its baud rate using a **fractional divider** (`USARTDIV`) stored in the `USART_BRR` register:

$$\text{Baud} = \frac{f_{\text{CK}}}{8 \times (2 - \text{OVER8}) \times \text{USARTDIV}}$$

- **`OVER8 = 0`** → **16× oversampling** (default, better noise immunity).
- **`OVER8 = 1`** → **8× oversampling** (allows higher maximum baud rates at the cost of tighter clock tolerance).
- `USART_BRR` packs a **12-bit mantissa** (bits `[15:4]`) and a **4-bit fraction** (bits `[3:0]`).

### Step-by-Step Calculation

1. Solve for `USARTDIV` from the peripheral clock $f_{\text{CK}}$ and desired baud rate.
2. Compute `Fraction = round(fractional_part × 16)` (or `× 8` if `OVER8 = 1`).
3. Take `Mantissa = integer_part` (if rounded `Fraction` overflows to `16` when `OVER8 = 0`, increment `Mantissa` by `1` and set `Fraction = 0`).
4. Pack into the register: `BRR = (mantissa << 4) | fraction`.

### Worked Example

Given $\text{USARTDIV} = 4.3402$ with `OVER8 = 0` (16× oversampling):

- $\text{Fraction} = 0.3402 \times 16 = 5.4432 \approx 5$
- $\text{Mantissa} = 4$
- `BRR = (4 << 4) | 5 = 0x45`

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Connecting `TX` to `TX` and `RX` to `RX`, or forgetting the shared `GND` | Always cross `TX ↔ RX` and tie both boards' `GND` together so logic levels share a reference. |
| Polling `TXE` instead of `TC` before entering sleep mode or disabling UART/RS-485 DE pin | `TXE = 1` only means `TDR` is empty — the last byte is **still shifting out** on the wire. Wait for `TC = 1` before shutting down the transmitter. |
| Assuming UART defines `±15 V` or `3.3 V` signaling | UART defines only the frame format; RS-232 (`±15 V`), RS-485 (differential), or CMOS/TTL (`3.3 V`/`5 V`) define the physical layer. |
| Leaving `TXE` interrupt enabled after sending the last byte | An empty `TDR` keeps `TXE = 1` permanently, causing an infinite ISR storm. Always disable `TXEIE` in the ISR once `idx == Buf.length`. |

---

## Summary

- A communication protocol is a **contract**: speed, start condition, data width, and end condition.
- **Asynchronous** (UART) relies on an agreed baud rate; **Synchronous** (SPI, I²C) uses a shared clock wire.
- UART frame: `Start(0) | 8-bit Data (LSB first) | Optional Parity | Stop(1)`.
- `DR` is a **shadow register** (`TDR` on write, `RDR` on read) decoupled from the wire by TX/RX shift registers.
- `TXE` = ready for next byte, `TC` = last frame fully on the wire, `RXNE` = byte received.
- Buffer TX hierarchy: Polling (worst) < Runnable < Interrupt < **DMA (best)**.
- `BRR = (mantissa << 4) | fraction` where `USARTDIV = f_CK / (8 * (2 - OVER8) * Baud)`.

---

## Check yourself

<details>
<summary>1. Why can you write a new byte to UART DR while the previous byte is still being transmitted on the TX pin?</summary>

Because `DR` is a shadow register pointing to `TDR` on writes, and `TDR` feeds a separate **Tx Shift Register**. As soon as hardware copies `TDR` into the Tx shift register (`TXE = 1`), `TDR` is free to accept the next byte while the shift register clocks out the current byte bit by bit.

</details>

<details>
<summary>2. What is the difference between NRZ and Manchester encoding?</summary>

**NRZ** represents bits as voltage levels sampled at the middle of each bit period, so transmitter and receiver must maintain an agreed baud rate. **Manchester** encodes each bit as a mid-bit transition (`1` = falling, `0` = rising per IEEE), making the signal **self-clocking**.

</details>

<details>
<summary>3. If OVER8 = 0 and USARTDIV = 4.3402, what hexadecimal value do you write to USART_BRR?</summary>

`Mantissa = 4` (`0x4`), `Fraction = round(0.3402 × 16) = round(5.44) = 5` (`0x5`). Packing `(4 << 4) | 5` gives `0x45`.

</details>

---

## Interview questions

<details>
<summary>1. How do you calculate the baud-rate register (BRR)? What are TXE, TC, and RXNE?</summary>

- **BRR calculation**: Using $\text{Baud} = \frac{f_{\text{CK}}}{8 \times (2 - \text{OVER8}) \times \text{USARTDIV}}$, solve for `USARTDIV`. Split into the 12-bit integer **mantissa** and the fractional part; multiply the fractional part by `16` (for `OVER8 = 0`) or `8` (for `OVER8 = 1`) and round to the nearest integer (carrying into mantissa if it rounds to 16/8). Write `(mantissa << 4) | fraction` to `USART_BRR`.
- **Flags**:
  - **`TXE`** (*Transmit Data Register Empty*): `TDR` has been transferred to the Tx shift register and can accept the next byte.
  - **`TC`** (*Transmission Complete*): Both `TDR` and the Tx shift register are empty — the final Stop bit has left the `TX` pin.
  - **`RXNE`** (*Receive Data Register Not Empty*): A received frame has been moved from the Rx shift register into `RDR` and is ready to be read.

</details>

<details>
<summary>2. Why is UART described as "not a full standard" compared to RS-232 or RS-485?</summary>

UART only specifies the **logical frame format** (Start bit, data bits, optional parity, Stop bits, asynchronous timing). It does not mandate voltage levels, connector pinouts, or differential vs. single-ended signaling. Standards like **RS-232** (`±15 V` single-ended) or **RS-485** (differential twisted pair) define the physical layer on top of UART framing.

</details>

<details>
<summary>3. Compare polling, runnable, interrupt, and DMA approaches for sending a 1 KB UART buffer.</summary>

- **Polling**: CPU spins on `TXE` for the entire transfer — blocks all other work.
- **Runnable**: Non-blocking, but wastes CPU cycles polling when idle and limits throughput to the runnable's tick rate.
- **Interrupt (`TXEIE`)**: Event-driven and non-blocking, but triggers 1024 ISRs (significant context-switch overhead at high baud rates).
- **DMA**: Hardware moves all 1024 bytes from RAM to `USART_DR` on `TXE` events with zero CPU involvement, raising a single interrupt on completion.

</details>

<details>
<summary>4. Why must the Busy flag in an interrupt-driven UART driver be declared volatile?</summary>

`Busy` is set in normal thread/application context (`SendBuffer`) and cleared inside `USART_IRQHandler`. Without `volatile`, the compiler may cache `Busy` in a CPU register inside a waiting loop (`while (Busy);`), causing an infinite loop even after the ISR clears it in RAM.

</details>

---

## Related

- [Section 06 Index](README.md)
- [02 - DMA & HSerial Abstraction](02-DMA-and-HSerial-Abstraction.md)
- [03 - SPI & Watchdog Timer](03-SPI-and-Watchdog-Timer.md)
- [04 - I²C & EEPROM Driver Design](04-I2C-and-EEPROM-Driver-Design.md)
- [05 - Detailed Build Process & Test Bench](05-Detailed-Build-Process-and-Test-Bench.md)
