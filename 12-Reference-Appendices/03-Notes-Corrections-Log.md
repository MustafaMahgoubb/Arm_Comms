---
tags: [embedded, reference, corrections, errata, stm32, cortex-m, rtos, zephyr, automotive]
aliases: [Notes Corrections Log, Errata, Lecture Notes Corrections]
course: "12 - Reference Appendices"
source: "ARM_Cortex-M4_STM32_Notes.pdf (Appendix C) & Embedded_Systems_OS_FreeRTOS_ARM.pdf (Appendix C)"
---

# Notes Corrections Log

[← Section 12: Reference Appendices](README.md)

> [!WARNING]
> Every correction below was explained in detail in its respective section; this log consolidates all errata from **Appendix C** of both PDFs so you never memorize an inaccurate value from the original raw lecture notes.

---

## 1. ARM Cortex-M4 & STM32F401 Corrections (21 items)

*Source: `ARM_Cortex-M4_STM32_Notes.pdf` — Appendix C*

| In the original notes | Correct value |
|---|---|
| Address `32KB` | Address width = `32-bit` → `4 GB` |
| ARM founded `1991` / `"ARCon"` | **November 1990** — **Acorn** + Apple + VLSI |
| System bus = `APB` | System bus = **`AHB-Lite`** (bridges to `APB1` / `APB2`) |
| FPU regs `S0–S12` | **`S0–S31`** |
| Cortex-M has ARM state | Cortex-M runs **Thumb / Thumb-2 only** |
| `address & 0xFFFE` for alignment | Word alignment: **`address & 0xFFFFFFFC`** |
| `STR [r0], r3` | **`STR r3, [r0]`** |
| Interrupt stores all GPR via `BL` | Hardware stacks **8 registers**; `LR = EXC_RETURN` |
| `MSR ISFR, #0` | `MSR` requires a register: **`MOV r0, #0 ; MSR CONTROL, r0`** |
| Align/Unalign in `CONTROL` | `UNALIGN_TRP` is in **`SCB->CCR`** |
| Bit alias `0x2004_0000…0x208F_FFFF` | SRAM alias **`0x2200_0000…0x23FF_FFFF`** |
| Endian drawing order | Little-endian: **`0x78` at lowest address** |
| `JTAG` = Joint Test Access Group | **Joint Test Action Group** |
| `HSI = 1 MHz` (mux drawing) | **`HSI = 16 MHz`** |
| `CD` = Continuous Development | **Continuous Delivery / Deployment** |
| `RCC` `CR/CFG/PLL` offsets `0x00/0x04/0x0C` | **`CR 0x00`, `PLLCFGR 0x04`, `CFGR 0x08`** |
| `SW/SWS` bit-field in `CR` | `SW/SWS` are in **`CFGR`** |
| `while(isReady && timeout--)` | **`while(!ready && --timeout)`** |
| Flowchart HSI: read `SWS → HSE` | **`SWS → HSI`** |
| PLL switch list missing step | **Enable PLL before waiting for `PLLRDY`** |
| `SPI = 63 → index 2` | **`63 / 32 = 1`** |

---

## 2. OS, FreeRTOS, Zephyr & Automotive Corrections (7 items)

*Source: `Embedded_Systems_OS_FreeRTOS_ARM.pdf` — Appendix C*

| In the original notes | Correct value |
|---|---|
| Zephyr first release `2021` | Project started **2016 (v1.0)**; newer LTS releases came later |
| Priority ceiling = `inheritance + 1` | Ceiling = **highest priority of any task that can use the resource** |
| Semaphore only `Task↔Task` | Also valid for **`ISR → Task` signaling** (`Give` from ISR) |
| Zephyr Hard vs Firm | **Depends on configuration** — know both |
| `DT_FOREACH_STATUS_OKAY` / `DEVICE_DT_DEFINE` | **`DT_INST_FOREACH_STATUS_OKAY`** / **`DEVICE_DT_INST_DEFINE`** |
| J1939 `ACK 0x12` / `Abort 0x15` | **`EndOfMsgACK 0x13`** / **`Abort 0xFF`** |
| FlexRay idle `2V` | **`≈ 2.5 V` idle (`BP = BM`)** |

---

[← Previous: Glossaries](02-Glossaries.md) | [Section 12: Reference Appendices](README.md)
