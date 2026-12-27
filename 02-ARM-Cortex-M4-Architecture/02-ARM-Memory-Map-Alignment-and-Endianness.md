---
tags: [embedded, arm, cortex-m4, memory-map, alignment, endianness, stm32f401]
aliases: [ARM Memory Map, STM32F401 Memory Map, Memory Alignment, Endianness, Little Endian]
course: "02 - ARM Cortex-M4 Architecture"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 2, Topics 11, 13 (Alignment), 19"
---

# ARM Memory Map, Alignment & Endianness

> [!TIP]
> **TL;DR**: ARM enforces a **fixed 4 GB memory map** across every Cortex-M4 MCU (`Code`, `SRAM`, `Peripherals`, `External RAM`, `External Devices`, `System/PPB`) using a **Modified Harvard** bus split. Data is **aligned** when its address is a multiple of its size (`addr & 0xFFFFFFFC` for 4-byte words), and Cortex-M4/STM32 stores multi-byte values in **little-endian** order (LSB at the lowest address).

| Property | ARM Cortex-M4 / STM32F401CC |
|---|---|
| **Address space** | 32-bit = **4 GB** (`0x0000_0000` – `0xFFFF_FFFF`), fixed regions |
| **Word size** | **4 bytes** (32-bit); align with `addr & 0xFFFFFFFC` |
| **Unaligned access** | Supported for normal `LDR`/`STR` (slower); forbidden on `SP`; optional fault via `SCB->CCR.UNALIGN_TRP` |
| **Endianness** | **Little-endian** (LSB at lowest address); `REV` swaps bytes in 1 cycle |

**Contents**
1. The Fixed 4 GB ARM Memory Map
2. Important Architecture Notes & STM32F401CC Map + Boot
3. Memory Alignment & Struct Padding
4. Endianness (Little-Endian vs. Big-Endian)

---

## Part 1: The Fixed 4 GB ARM Memory Map

ARM mandates a **fixed 4 GB memory map** on every Cortex-M4 silicon manufacturer: code must go in the `Code` region, RAM in `SRAM`, peripherals in `Peripherals`, and so on.

This layout implements **Modified Harvard** architecture: the `Code` region has separate **I-bus** (instruction fetch, read-only) and **D-bus** (data/constants, `R/W`), while SRAM, peripherals, and external regions use the **System bus**, and internal core peripherals use the **PPB**.

```
                        0xFFFF_FFFF ┌──────────────────────────────┐
                                    │ System / Private Peripherals │  0.5 GB
                        0xE000_0000 ├──────────────────────────────┤◄── PPB
                                    │       External Devices       │  1 GB
                        0xA000_0000 ├──────────────────────────────┤
  ┌───────────┐                     │         External RAM         │  1 GB
  │ Cortex-M4 │─── System bus ─────►├──────────────────────────────┤ 0x6000_0000
  │           │                     │          Peripherals         │  0.5 GB
  │           │                     ├──────────────────────────────┤ 0x4000_0000
  │           │                     │             SRAM             │  0.5 GB
  │           │                     ├──────────────────────────────┤ 0x2000_0000
  │           │── I-bus (fetch) ───►│                              │
  │           │── D-bus (data R/W) ►│         Code (Flash)         │  0.5 GB
  └───────────┘                     └──────────────────────────────┘ 0x0000_0000
```

| Region | Start Address | End Address | Size | Contents |
|---|---|---|---|---|
| **Code** | `0x0000_0000` | `0x1FFF_FFFF` | 0.5 GB | Flash (code + `const`), optionally RAM |
| **SRAM** | `0x2000_0000` | `0x3FFF_FFFF` | 0.5 GB | Variables, stack, heap |
| **Peripherals** | `0x4000_0000` | `0x5FFF_FFFF` | 0.5 GB | `GPIO`, `RCC`, `UART`, `Timers`, … |
| **External RAM** | `0x6000_0000` | `0x9FFF_FFFF` | 1 GB | External memory (if present) |
| **External Devices** | `0xA000_0000` | `0xDFFF_FFFF` | 1 GB | External memory-mapped devices |
| **System / Private** | `0xE000_0000` | `0xFFFF_FFFF` | 0.5 GB | `NVIC`, `SysTick`, `MPU`, `SCB`, debug |

---

## Part 2: Important Notes & Actual STM32F401CC Memory Map

Key architectural observations:

- **Peripheral alignment**: Every peripheral must be aligned to a fixed boundary (notes mention 512 B; on **STM32F401**, each peripheral actually receives a **1 KB = `0x400`** block — e.g., `GPIOA = 0x4002_0000`, `GPIOB = 0x4002_0400`).
- **Clock wires**: Every peripheral requires a clock line (`1000` peripherals → `1000` clock lines), which directly motivates the **RCC** clock-gating tree.
- **Can you place RAM inside the `Code` region?** Yes — useful for **bootloaders** or code that must execute at maximum speed or while erasing Flash. In normal runtime, we do not put code in RAM unless specifically needed.
- **Benefit of separate buses**: If the `I-bus` runs at `3 MHz` and the `D-bus` runs at `1 MHz`, the CPU can fetch 3 instructions in the same time window as 1 data execution without either bus stalling the other.

> [!NOTE]
> **Actual STM32F401CC Memory Map + Boot Sequence**:
>
> | STM32F401CC Region | Address Range / Base |
> |---|---|
> | **Flash (256 KB)** | `0x0800_0000` – `0x0803_FFFF` |
> | **System memory (ST bootloader)** | `0x1FFF_0000` |
> | **SRAM (64 KB)** | `0x2000_0000` – `0x2000_FFFF` |
> | **APB1 peripherals** | `0x4000_0000` |
> | **APB2 peripherals** | `0x4001_0000` |
> | **AHB1** (`GPIOA` … `RCC`, Flash interface) | `0x4002_0000` |
> | — `GPIOA` | `0x4002_0000` |
> | — `RCC` | `0x4002_3800` |
> | — `FLASH` interface (`ACR`) | `0x4002_3C00` |
> | **AHB2** (`USB OTG FS`) | `0x5000_0000` |
>
> **How Boot Works**: On reset, the Cortex-M4 hardware reads the first 32-bit word at `0x0000_0000` and loads it into **MSP** (initial stack pointer), then reads the second word at `0x0000_0004` (`Reset_Handler` address) and jumps to it — these are the first two entries of the **Vector Table**. When pin `BOOT0 = 0`, ST's hardware **aliases** Flash (`0x0800_0000`) onto `0x0000_0000`, so the boot sequence executes directly from Flash.

---

## Part 3: Memory Alignment & Struct Padding

The **Word size** is the native chunk of data a processor reads in a single bus transaction (**4 bytes = 32-bit** on Cortex-M4). Data is **aligned** when its memory address is a multiple of its size:

- **Word (4 bytes)**: address divisible by `4` (last 2 bits = `00`).
- **Half-word (2 bytes)**: even address (last bit = `0`).

```
         +0      +1      +2      +3
       ┌───────┬───────┬───────┬───────┐
0x00   │       │       │       │       │
       ├───────┼───────┼───────┼───────┤
0x04   │███████████████████████████████│  ◄── aligned word @ 0x04 → 1 bus access
       ├───────┼───────┼───────┼───────┤
0x08   │       │       │▒▒▒▒▒▒▒│▒▒▒▒▒▒▒│  ◄── word @ 0x0A ...
       ├───────┼───────┼───────┼───────┤       unaligned → 2 bus accesses
0x0C   │▒▒▒▒▒▒▒│▒▒▒▒▒▒▒│       │       │  ◄── ... continues
       └───────┴───────┴───────┴───────┘
```

- **Force word alignment (divisible by 4)** by clearing the lowest 2 bits:
  ```c
  aligned_addr = addr & 0xFFFFFFFCu;  // or: addr & ~0x3u
  ```
- **MicroBlaze (Xilinx)**: any unaligned access immediately triggers an exception/error.
- **Cortex-M4**: supports both aligned and unaligned accesses for standard `LDR`/`STR` instructions, **but unaligned accesses are slower** because the hardware splits them into multiple bus transfers. You can optionally force a fault on unaligned access by setting the **`UNALIGN_TRP`** bit in **`SCB->CCR`**.
- **Stack Pointer (`SP`)**: hardware **always** forces `SP` to be 4-byte aligned (lowest 2 bits are hardwired to `0`). Unaligned stack access is never allowed.

> [!IMPORTANT]
> **Correction on original notes**: The original notes wrote `address & 0xFFFE`. That clears only **1 bit** (half-word = 2-byte alignment) *and* zeroes out the upper 16 bits of a 32-bit address! To clear the lowest 2 bits for 32-bit word alignment, use `addr & 0xFFFFFFFC` (or `addr & ~0x3u`).

> [!NOTE]
> **Why the C compiler adds struct padding**: The compiler inserts unused padding bytes inside `struct`s so every member stays naturally aligned. For example:
> ```c
> struct Example {
>     uint8_t  a;  // offset 0 (1 byte)
>                  // 3 bytes of padding (offsets 1..3)
>     uint32_t b;  // offset 4 (4 bytes, 4-byte aligned)
> };
> // sizeof(struct Example) == 8, NOT 5!
> ```

---

## Part 4: Endianness

**Endianness** defines the byte order in which a multi-byte value is stored across consecutive memory addresses. Consider the 32-bit value `x = 0x12345678` (MSB = `0x12`, LSB = `0x78`):

```
  Address ──►     0x00     0x01     0x02     0x03
                ┌────────┬────────┬────────┬────────┐
  Little-endian │  0x78  │  0x56  │  0x34  │  0x12  │  ← STM32 (Cortex-M4), x86
                └────────┴────────┴────────┴────────┘
                ┌────────┬────────┬────────┬────────┐
  Big-endian    │  0x12  │  0x34  │  0x56  │  0x78  │  ← Network byte order
                └────────┴────────┴────────┴────────┘
```

- **Little-endian** (most common): stores the **LSB** (`0x78`) at the **lowest address** (`0x00`). Used by **Cortex-M4 / STM32** and **x86**.
- **Big-endian**: stores the **MSB** (`0x12`) at the **lowest address** (`0x00`). Used by **network protocols** (*network byte order*).

```c
uint32_t x = 0x12345678;
uint16_t *ptr = (uint16_t *)&x;
printf("%x", *ptr);   // little-endian -> 0x5678  |  big-endian -> 0x1234

uint8_t *b = (uint8_t *)&x;
// little-endian: b[0]=0x78, b[1]=0x56, b[2]=0x34, b[3]=0x12
```

> [!IMPORTANT]
> **Correction on original notes**: In the original notes' sketch, `12 34 56 78` was labeled `Big` and `78 56 34 12` was labeled `Little` — which is only accurate if addresses increase right-to-left. When reading addresses left-to-right (`0x00 → 0x03`, as above), little-endian places `0x78` first at `0x00`. Always remember the rule: **little-endian = LSB at the lowest address**. The `printf` output in the notes (`Little → 0x5678`, `Big → 0x1234`) was correct.

> [!NOTE]
> **When Endianness Matters**: Endianness becomes critical whenever you exchange multi-byte data between different systems (`UART`, `CAN`, `Ethernet`) or cast pointers between different widths. ARM provides a dedicated **`REV`** instruction that reverses byte order in a **single clock cycle**.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Using `addr & 0xFFFE` to word-align a 32-bit pointer | That truncates the upper 16 bits and only aligns to 2 bytes; always use `addr & 0xFFFFFFFCu` (`addr & ~0x3u`). |
| Assuming `sizeof(struct { uint8_t a; uint32_t b; }) == 5` | Compiler padding aligns `b` to a 4-byte boundary, making the struct **8 bytes**. |
| Sending raw `uint32_t` structs over Ethernet/CAN without byte-order conversion | STM32 is **little-endian**, while network protocols are **big-endian**; convert explicitly (e.g., via ARM `REV` / `htonl`). |
| Wondering why reset reads `0x0000_0000` when STM32 Flash starts at `0x0800_0000` | With `BOOT0 = 0`, STM32 hardware aliases `0x0800_0000` onto `0x0000_0000`. |

---

## Summary

- ARM fixes a **4 GB** memory map (`Code`, `SRAM`, `Peripherals`, `External RAM`, `External Devices`, `System/PPB`) with Modified Harvard buses (`I-bus`, `D-bus`, `System`, `PPB`).
- On **STM32F401CC**, Flash is `0x0800_0000` (256 KB, aliased to `0x0000_0000` on boot), SRAM is `0x2000_0000` (64 KB), and peripherals start at `0x4000_0000` (`GPIOA = 0x4002_0000`, `RCC = 0x4002_3800`).
- **Word alignment** = address divisible by 4 (`addr & 0xFFFFFFFC`). Cortex-M4 tolerates unaligned `LDR`/`STR` at a speed penalty (unless `SCB->CCR.UNALIGN_TRP` is set), but `SP` is always word-aligned.
- **Cortex-M4 / STM32 is little-endian**: LSB at the lowest address; `REV` reverses byte order in 1 cycle.

---

## Check yourself

<details>
<summary>1. On reset with `BOOT0 = 0`, what two 32-bit words does the STM32F401 hardware read, and from where?</summary>

Hardware reads `0x0000_0000` (aliased to Flash `0x0800_0000`) to initialize **MSP**, and `0x0000_0004` (aliased to `0x0800_0004`) to get the address of **`Reset_Handler`** and jump to it.

</details>

<details>
<summary>2. Why does `addr & 0xFFFE` fail for word-aligning a 32-bit address?</summary>

First, `0xFFFE` only clears bit 0 (2-byte half-word alignment, not 4-byte word alignment). Second, it is only 16 bits wide, so it zeroes out bits `31:16` of the 32-bit address. Use `addr & 0xFFFFFFFCu`.

</details>

<details>
<summary>3. Given `uint32_t x = 0x12345678;` on STM32F401, what are `((uint8_t*)&x)[0]` and `*(uint16_t*)&x`?</summary>

STM32 is **little-endian**, so `0x78` is at offset 0 and `0x56` at offset 1. Thus `((uint8_t*)&x)[0] == 0x78` and `*(uint16_t*)&x == 0x5678`.

</details>

---

## Interview questions

<details>
<summary>1. Why does ARM enforce a fixed 4 GB memory map across all Cortex-M silicon vendors?</summary>

A fixed memory map lets ARM hardwire bus routing (`I-Code`/`D-Code` for `< 0x2000_0000`, `System` for SRAM/Peripherals, `PPB` for `>= 0xE000_0000`), default memory attributes (cacheability, execute-never on peripherals), and core peripheral locations (`NVIC`, `SysTick`, `MPU`, `SCB`) identically across every vendor.

</details>

<details>
<summary>2. What happens on Cortex-M4 when software performs an unaligned 32-bit `LDR`?</summary>

By default (`SCB->CCR.UNALIGN_TRP = 0`), the hardware splits the access into multiple bus transactions, so it succeeds but takes extra clock cycles. If `UNALIGN_TRP = 1`, it triggers a **UsageFault** (or HardFault if UsageFault is disabled). Note that `SP` accesses and `LDM`/`STM` never allow unaligned addresses.

</details>

<details>
<summary>3. How can you minimize struct size without using `__attribute__((packed))`?</summary>

Order struct members from **largest alignment to smallest** (e.g., `uint32_t`, then `uint16_t`, then `uint8_t`) so the compiler inserts minimal or zero padding while keeping every member naturally aligned for single-cycle access.

</details>

<details>
<summary>4. Write a 3-line C check to detect host endianness at runtime, and explain how ARM converts endianness in hardware.</summary>

```c
uint32_t x = 1;
bool is_little_endian = (*(uint8_t *)&x == 1);
```
On ARM Cortex-M4, the **`REV`** instruction reverses all 4 bytes of a 32-bit register in a single cycle (`REV16` reverses bytes within each half-word).

</details>

---

## Related

- [Section 02 Index](README.md)
- [01 - ARM History, Profiles & Cortex-M4 Internals](01-ARM-History-Profiles-and-Cortex-M4-Internals.md)
- [03 - Processor States, Modes & Instruction Sets](03-Processor-States-Modes-and-Instruction-Sets.md)
- [05 - Compiler Local Variables & Bit-Banding](05-Compiler-Local-Variables-and-Bit-Banding.md)
- [Section 01 · Memory, Peripherals & Memory vs Port Map](../01-Embedded-Systems-Fundamentals/04-Memory-Peripherals-and-Memory-vs-Port-Map.md)
