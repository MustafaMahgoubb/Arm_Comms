---
tags: [embedded, embedded/comms, dma, uart, hserial, architecture, polymorphism]
aliases: [DMA, Direct Memory Access, Double Buffering, Circular Mode, HSerial, C Polymorphism]
course: "06 - Communication Protocols & DMA"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 4, Topics 3–4"
---

# DMA & HSerial Abstraction

> [!TIP]
> **TL;DR**: **DMA (Direct Memory Access)** acts as an **AHB bus master** alongside the CPU, transferring data between RAM and peripherals (or memory-to-memory) on hardware events without CPU intervention. Combined with **double buffering** and **circular mode**, it eliminates buffer contention. Above the MCAL drivers, an **`HSerial` abstraction layer** uses a `struct` of function pointers (C polymorphism) so sensor drivers remain completely decoupled from whether UART or SPI sits underneath.

| Concept | Role |
|---|---|
| **DMA Controller** | AHB bus **master** (for data transfers) + **slave** (for CPU configuration registers) |
| **Streams & Channels** | 8 streams per DMA controller, each muxed across 8 peripheral request channels; 1 active transfer at a time via Arbiter |
| **Double Buffering** | DMA fills Buffer 1 while CPU processes Buffer 2, swapping on `HT`/`TC` IRQs |
| **`HSerial` Layer** | Function-pointer interface (`sendByte`, `recvByte`, `sendBuf`, `recvBuf`) hiding UART vs. SPI |

**Contents**
1. DMA Architecture on the AHB Bus Matrix
2. Stream Configuration, Channels, and Arbitration
3. Circular Mode, Double Buffering, FIFO, and Burst
4. UART Transmit & Receive via DMA (Layered Architecture)
5. `HSerial`: Polymorphic Abstraction Layer over UART/SPI

---

## Part 1: DMA Architecture on the AHB Bus Matrix

**DMA (Direct Memory Access)** is a dedicated hardware engine sitting on the **AHB bus matrix** right next to the CPU.

```
  ┌───────────┐    ┌────────────────────────┐
  │  CPU / MP │    │   DMA (8 streams +     │
  │  (Master) │    │    Arbiter)            │
  └─────┬─────┘    │  Master (data) +       │
        │          │  Slave  (config regs)  │
        │          └───────────┬────────────┘
        ▼                      ▼
  ╔══════════════════════════════════════════╗
  ║             AHB Bus Matrix               ║
  ╚═══╤═════════════╤══════════════════╤═════╝
      │             │                  │
      ▼             ▼                  ▼
  ┌───────┐     ┌───────┐      ┌──────────────┐
  │ Flash │     │  RAM  │      │  APB Bridge  │
  └───────┘     └───────┘      └──────┬───────┘
                                      ▼
                               ┌──────────────┐
                               │   UART DR    │ ◄── TXE event triggers DMA
                               │ (Peripheral) │
                               └──────────────┘
```

- **Dual bus role**: DMA is a **bus slave** when the CPU writes its configuration registers, and a **bus master** when it initiates data transfers across the bus matrix.
- **Supported transfers**: `RAM ↔ Peripheral DR` (triggered by peripheral hardware events like `TXE` or `RXNE`) and `Memory ↔ Memory` (e.g., `DMA_memcpy`).
- **Benefit**: Moves entire buffers autonomously without waking the CPU for every byte.

---

## Part 2: Stream Configuration, Channels, and Arbitration

### Per-Stream Configuration Settings

| Setting | Meaning |
|---|---|
| **Source** | Base address + `Psize`/`Msize` (element width: 8/16/32-bit) + `INC` (increment pointer after each transfer?) |
| **Destination** | Base address + `Psize`/`Msize` (element width) + `INC` (increment pointer?) |
| **Size (`NDTR`)** | Total number of data elements to transfer |
| **Event / Channel** | Which hardware peripheral request triggers each transfer (e.g., `USART1_TX`) |
| **Priority** | Software priority level (`Very High`, `High`, `Medium`, `Low`) |
| **Interrupt** | Enable `TC` (Transfer Complete) and/or `HT` (Half Transfer) interrupts |

### Streams, Channels, and Arbiter

- Each STM32F4 DMA controller has **8 streams**, and each stream can select from **8 channels** via an internal hardware multiplexer (only **one** channel/event can be active on a stream at a time).
- Internally, the DMA controller services **one stream at a time** on the bus. When multiple streams request transfers simultaneously, the **Arbiter** picks the winner in two steps:
  1. **Software priority** first: `Very High` > `High` > `Medium` > `Low`.
  2. **Hardware priority** tie-breaker: lower stream number wins (**Stream 0** highest → **Stream 7** lowest).

---

## Part 3: Circular Mode, Double Buffering, FIFO, and Burst

### Double Buffering & Circular Mode

```
  ┌────────────────────────┐              ┌────────────────────────┐
  │        Buffer 1        │   HT / TC    │        Buffer 2        │
  │  (DMA writes incoming  ├─────IRQ─────►│   (CPU processes old   │
  │   data continuously)   │              │    data safely)        │
  └────────────────────────┘              └────────────────────────┘
               ▲                                       │
               └───────────── swap roles ──────────────┘
                    Circular mode = continuous loop
```

- **Double Buffering**: The application provides **two buffers**. DMA writes into Buffer 1; upon completion it triggers an IRQ so the CPU can process Buffer 1 while DMA immediately switches to writing Buffer 2 — **zero data races or overwrites**.
- **Circular Mode**: Continuous copying — once the transfer count reaches zero, DMA automatically reloads the initial address and count and wraps back to the beginning. Circular mode is **always** used together with double buffering (or with a single ring buffer split in half).
- **Half-Transfer (`HT`) & Transfer-Complete (`TC`) Interrupts**: Useful for ping-pong buffer processing (e.g., process the first half on `HT` while DMA fills the second half, then process the second half on `TC` while DMA wraps to the first half).

### FIFO & Burst Transfers

- **FIFO**: Used when the **source data width ≠ destination data width** (for example, packing four 8-bit peripheral bytes into a single 32-bit word before writing to RAM).
- **Burst**: Transfers multiple elements back-to-back in a **single bus transaction**, improving AHB bus efficiency and reducing arbitration overhead.

---

## Part 4: UART Transmit & Receive via DMA (Layered Architecture)

### Step-by-Step UART TX via DMA

1. **Configure UART**: Enable the UART TX DMA request (`DMAT`).
2. **Configure DMA stream**:
   - **Source**: RAM buffer address, `INC = Enabled`.
   - **Destination**: `&USART->DR`, `INC = Disabled` (always write to the same `DR` register!).
   - Set `Psize`/`Msize` (byte), `Size` (buffer length), triggering **event/channel** (`TXE`), and interrupts.
3. **Start DMA** stream.
4. Every time `TXE` is asserted, DMA copies the next byte into `DR`. After the last byte finishes shifting out of the UART shift register, UART asserts **`TC = 1`** (true transmission completion).

```
  TXE ──► DMA copies byte 1 → DR ──► byte 2 → DR ──► ... ──► last byte → DR
                                                                   │
                                                UART shift reg finishes
                                                                   ▼
                                                           UART TC = 1 (IRQ)
```

> [!IMPORTANT]
> **Which `TC` flag do you wait for?**
> - **Transmit (TX)** → wait for **UART's `TC` flag** (DMA finishes as soon as it hands the last byte to `TDR`, while that byte is still being shifted out on the wire).
> - **Receive (RX)** → wait for **DMA's `TC` flag** (guarantees the final received byte has actually been written into your RAM buffer).

### Layered Software Architecture (APP → HAL → MCAL)

| Layer | Component & APIs |
|---|---|
| **APP** | `while (HSerial_isBusy() != 0);` → `HSerial_SendByte(...);` → `while (HSerial_isBusy() != 0);` (check busy state before initiating or assuming completion) |
| **HAL (`HSerial`)** | `HSerial_init(cfg, dma, cbf)`, `HSerial_SendBuffer`, `HSerial_ReceiveBuf`, `HSerial_isBusy` (checks `TXE`, `TC`, and software `Busy` flag), `HSerial_SendByte` |
| **MCAL** | **UART driver** + **DMA driver**: `DMA_init`, `DMA_Start`, `DMA_getTransferredDataNum`, `DMA_getTransferStatus`, `DMA_memcpy(dst, src, len)` |

---

## Part 5: `HSerial` — Polymorphic Abstraction Layer over UART/SPI

Instead of hardcoding a sensor driver to call UART or SPI directly, introduce an abstraction interface (`HSerial`) that exposes generic serial operations:

```c
typedef struct {
    void (*sendByte)(u8);
    u8   (*recvByte)(void);
    void (*sendBuf)(u8 *, u32);
    void (*recvBuf)(u8 *, u32);
} HSerial_inst_t;

/* Factory function: returns either the UART or SPI implementation */
HSerial_inst_t *HSerial_init(HSerial_cfg_t cfg);

/* Upper-layer usage (completely agnostic to the underlying peripheral): */
inst->sendBuf(txBuf, len);
inst->recvBuf(rxBuf, len);
```

### Real-World Example

Consider a Texas Instruments (TI) temperature sensor that supports both **UART** and **SPI** using the exact same logical frame (`Address | Len | Data`). By coding the sensor driver against `HSerial_inst_t *`, switching hardware buses requires changing only the configuration passed to `HSerial_init()` — **zero changes** to the sensor driver.

> [!NOTE]
> **Polymorphism in C**: A `struct` containing function pointers is the exact C equivalent of C++ virtual tables (polymorphism). Each concrete backend (UART, SPI) populates the struct with its own implementation functions, and callers invoke them uniformly through the interface pointer.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Enabling destination address increment (`PINC`) for UART TX DMA | `USART->DR` is a single fixed address. Enabling `PINC` causes DMA to scribble over adjacent UART registers (`BRR`, `CR1`, …). Only increment the RAM buffer address (`MINC`). |
| Disabling UART TX or entering sleep as soon as **DMA `TC`** fires | DMA `TC` only means the last byte was written to `TDR`. Wait for **UART `TC`** before shutting down the transceiver or clocking down. |
| Assigning two simultaneous peripherals to the same DMA stream | Each stream can service only **one channel** at a time. Map concurrent peripherals (e.g., UART TX and UART RX) to distinct streams using the STM32 DMA request mapping table. |
| Reading a single DMA RX buffer while DMA is still writing to it | Use **double buffering** or **circular mode with `HT`/`TC` interrupts** so CPU and DMA always operate on separate memory regions. |

---

## Summary

- **DMA** is an AHB bus master (for transfers) and slave (for configuration) that moves data on peripheral events without CPU intervention.
- STM32F4 DMA has **8 streams × 8 channels**, arbitrated by **software priority** first, then **hardware priority** (`Stream 0` > … > `Stream 7`).
- **Double buffering + Circular mode** with `HT`/`TC` interrupts prevents data races during continuous streaming; **FIFO** handles width mismatches and **Burst** improves bus throughput.
- On UART + DMA: **TX completion = UART `TC`**; **RX completion = DMA `TC`**.
- **`HSerial`** achieves **polymorphism in C** using a struct of function pointers, decoupling upper-layer sensor drivers from UART vs. SPI.

---

## Check yourself

<details>
<summary>1. Why is the DMA controller both a master and a slave on the bus?</summary>

It acts as a **bus slave** when the CPU reads/writes its control and status registers to configure a stream, and as a **bus master** when it autonomously initiates AHB read/write transactions between RAM and peripherals.

</details>

<details>
<summary>2. If Stream 2 and Stream 5 both have "High" software priority and trigger simultaneously, which stream wins the bus?</summary>

**Stream 2** wins. When software priorities are tied, the DMA arbiter falls back to hardware priority, where the **lower stream number** has higher priority (`Stream 0` highest → `Stream 7` lowest).

</details>

<details>
<summary>3. Why do we wait for UART TC on transmit, but DMA TC on receive?</summary>

On **TX**, DMA finishes as soon as it copies the final byte into `USART_DR` (`TDR`), before the UART shift register finishes clocking it onto the TX wire — so only **UART `TC`** proves the wire transfer is done. On **RX**, the byte arrives in `RDR` first and must still be copied into RAM — so **DMA `TC`** proves all bytes have landed in the destination RAM buffer.

</details>

---

## Interview questions

<details>
<summary>1. Why use DMA for UART? Explain double buffering.</summary>

- **Why DMA**: Sending/receiving large or high-baud-rate UART buffers via polling blocks the CPU, and even interrupt-driven I/O fires an ISR for every single byte (high context-switch overhead). DMA offloads byte-by-byte transfers completely to hardware triggered by `TXE`/`RXNE`, freeing the CPU and raising only one interrupt per buffer (or half-buffer).
- **Double buffering**: Software allocates two buffers (Buffer 1 and Buffer 2) and enables circular/double-buffer mode. While DMA writes incoming data into Buffer 1, the CPU is free. When Buffer 1 fills, DMA raises an IRQ and seamlessly switches to writing Buffer 2 while the CPU processes Buffer 1 — then they swap. This eliminates data corruption and missed bytes during continuous streaming.

</details>

<details>
<summary>2. When do you need the DMA FIFO and Burst features?</summary>

- **FIFO** is needed when the **source and destination element sizes differ** (e.g., reading 8-bit bytes from a peripheral and packing 4 bytes into a single 32-bit word write to SRAM).
- **Burst** transfers multiple elements in a single continuous AHB bus transaction instead of re-arbitrating for every element, maximizing bus utilization.

</details>

<details>
<summary>3. How do you implement polymorphism in C for embedded drivers, and why is it useful?</summary>

Define a `struct` containing function pointers for the common operations (e.g., `sendByte`, `recvByte`, `sendBuf`, `recvBuf` in `HSerial_inst_t`). Each concrete driver (UART, SPI) instantiates this struct with its own functions, and an init/factory function returns a pointer to the chosen instance. Upper-layer drivers (like a temperature sensor) call `inst->sendBuf(...)` without knowing or caring which peripheral is underneath — making hardware swaps and unit testing effortless.

</details>

<details>
<summary>4. What happens if you accidentally enable peripheral address increment (PINC) on a UART TX DMA stream?</summary>

Instead of writing every byte to the fixed `USART->DR` address, DMA will increment the destination pointer after the first byte and overwrite subsequent UART memory-mapped registers (such as `BRR`, `CR1`, `CR2`), corrupting peripheral configuration and breaking communication.

</details>

---

## Related

- [Section 06 Index](README.md)
- [01 - Communication Fundamentals & UART](01-Communication-Fundamentals-and-UART.md)
- [03 - SPI & Watchdog Timer](03-SPI-and-Watchdog-Timer.md)
- [04 - I²C & EEPROM Driver Design](04-I2C-and-EEPROM-Driver-Design.md)
- [05 - Detailed Build Process & Test Bench](05-Detailed-Build-Process-and-Test-Bench.md)
