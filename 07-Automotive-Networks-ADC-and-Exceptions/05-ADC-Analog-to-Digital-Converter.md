---
tags: [embedded, embedded/peripherals, adc, sar, stm32, analog]
aliases: [ADC, Analog to Digital Converter, SAR ADC, Flash ADC, Ramp ADC, Vref]
course: "07 - Automotive Networks, ADC & Exceptions"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 5, Topic 7"
---

# ADC (Analog-to-Digital Converter)

> [!TIP]
> **TL;DR**: An **ADC** converts a continuous analog voltage $V_{\text{in}}$ into an $n$-bit digital code $\text{Digital} = \frac{V_{\text{in}}}{V_{\text{ref}}} \times (2^n - 1)$. Among the three core architectures — **RAMP** (slow), **SAR** (binary search in $n$ steps — the MCU workhorse), and **FLASH** (parallel comparators — fastest, largest) — STM32 MCUs use **SAR** with single-ended/differential inputs, timer triggers, DMA, and regular/injected channel groups.

| Resolution | Digital Range | Step Size (LSB) | Example ($V_{\text{ref}} = 5\text{ V}$) |
|---|---|---|---|
| **8-bit** | `0` … `255` | $V_{\text{ref}} / 255$ | `0 V → 0`, `5 V → 255` |
| **12-bit** | `0` … `4095` | $V_{\text{ref}} / 4095$ | `0 V → 0`, `Vref → 4095` |

**Contents**
1. Resolution & Conversion Formula
2. ADC Architectures: RAMP vs. SAR vs. FLASH
3. STM32 ADC Features
4. Improving Measurement Accuracy & Safety

---

## Part 1: Resolution & Conversion Formula

An ADC peripheral consists of analog conversion **hardware + memory-mapped registers**. It maps an input voltage $V_{\text{in}} \in [0, V_{\text{ref}}]$ into an $n$-bit integer:

$$\text{Digital} = \frac{V_{\text{in}}}{V_{\text{ref}}} \times (2^n - 1)$$

$$\text{Step size (1 LSB)} = \frac{V_{\text{ref}}}{2^n - 1}$$

- **8-bit ADC**: `0 V → 0`, `Vref (e.g. 5 V) → 255`.
- **12-bit ADC**: `0 V → 0`, `Vref → 4095`.

---

## Part 2: ADC Architectures — RAMP vs. SAR vs. FLASH

```
  ┌─────────────────────────┐  ┌─────────────────────────┐  ┌─────────────────────────┐
  │          RAMP           │  │     SAR (Most Used)     │  │    FLASH (Parallel)     │
  ├─────────────────────────┤  ├─────────────────────────┤  ├─────────────────────────┤
  │ Counter increments DAC  │  │ Binary search, n steps  │  │ Resistor ladder +       │
  │ step-by-step until      │  │ for n bits:             │  │ 1 comparator per level  │
  │ V_dac ≥ V_in            │  │ 1000 0000 → 1100 0000 … │  │ + priority encoder      │
  │                         │  │                         │  │                         │
  │ Simple, slow, time      │  │ Best speed/area balance │  │ Fastest (1 clock),      │
  │ depends on V_in value   │  │ Deterministic n cycles  │  │ huge silicon area       │
  └─────────────────────────┘  └─────────────────────────┘  └─────────────────────────┘
```

| Architecture | How It Works | Pros & Cons |
|---|---|---|
| **RAMP** | A counter steps an internal DAC up one LSB at a time until the comparator flips ($V_{\text{dac}} \ge V_{\text{in}}$). | Very simple hardware, but **slow** and conversion time depends on the input voltage magnitude. |
| **SAR (Successive Approximation)** | Performs a **binary search** from MSB to LSB: tests `1000 0000`, compares with $V_{\text{in}}$, keeps or clears the MSB, then tries `1100 0000` or `0100 0000`, and so on. | **Most widely used in MCUs**: deterministic **$n$ steps for $n$ bits**, great balance of speed, accuracy, and die area. |
| **FLASH (Parallel)** | A resistor divider ladder feeds one comparator per quantization level ($2^n - 1$ comparators) into a **priority encoder**. | **Fastest** possible conversion, but **largest silicon area** and highest power (impractical at high bit widths). |

---

## Part 3: STM32 ADC Features

Modern STM32 ADCs add rich hardware features to offload the CPU and improve signal integrity:

- **Single-ended vs. Differential inputs**:
  - **Single-ended**: Measures one sensor output pin referenced to the MCU's shared `GND`.
  - **Differential**: Measures the voltage difference between two pins ($V_+$ and $V_-$, e.g., `PA1` / `PA3`) — ideal for **noise-sensitive sensors** or sensors that produce **negative voltages**.
- **Flexible Triggers**: Conversions can be started by **software**, a **Timer** (for exact periodic sampling), or an **external trigger** pin.
- **Single vs. Continuous mode**:
  - **Single**: Performs one conversion per trigger.
  - **Continuous**: Automatically starts the next conversion as soon as the previous one completes.
- **DMA support**: Stream large blocks of samples (e.g., **1000 readings**) straight into SRAM with **zero CPU intervention**.
- **Regular & Injected Groups**: Group multiple ADC channels together with shared sequencing/sampling configuration and run them automatically (Injected groups can even preempt Regular groups for high-priority measurements).

---

## Part 4: Improving Measurement Accuracy & Safety

Real-world analog signals rarely sit cleanly between `0 V` and a rock-steady `3.3 V`. Three practical hardware/firmware techniques handle edge cases:

| Measurement Challenge | Technique |
|---|---|
| **Very low voltage** (e.g., thermocouple) | **Lower $V_{\text{ref}}$** to shrink the LSB step size and increase effective resolution. Example: $V_{\text{ref}} = 1000\text{ mV}$ on a 12-bit ADC gives $4095 / 1000 = 4.095\text{ counts/mV}$. |
| **Very high voltage** (e.g., `Vbat` = 12 V / 24 V) | Use a **resistor voltage divider (`R–R`)** to scale the voltage down into $[0, V_{\text{ref}}]$, paired with an **RC low-pass filter** at the ADC input pin to attenuate noise. |
| **Drifting / unstable $V_{\text{ref}}$** | Monitor $V_{\text{ref}}$ continuously for safety: either read the STM32's **internal `Vrefint` channel (~1.2 V)**, or connect a precision external **2.5 V** reference to an ADC channel (e.g., `PA0`). If a 12-bit reading on a `5 V` system is no longer **`2047`**, you immediately detect that $V_{\text{ref}}$ has drifted and trigger a **safety reaction**. |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Connecting `Vbat` (12 V) directly to an MCU ADC pin | Always scale high voltages down with a **voltage divider + RC filter** so $V_{\text{in}}$ never exceeds $V_{\text{ref}}$ / `VDD`. |
| Trusting raw ADC counts blindly in safety-critical ECUs | Periodically sample the **internal `Vrefint` (~1.2 V)** or a precision external reference channel to verify $V_{\text{ref}}$ has not drifted. |
| Polling the ADC in a tight loop for 1000 samples | Pair **Timer-triggered** conversions with **DMA** so samples land in SRAM at exact intervals with zero CPU overhead. |
| Using single-ended mode for a tiny, noisy sensor signal | Use **differential mode** ($V_+ - V_-$) to reject common-mode noise and handle bipolar outputs. |

---

## Summary

- ADC formula: $\text{Digital} = \frac{V_{\text{in}}}{V_{\text{ref}}} \times (2^n - 1)$; step size $= \frac{V_{\text{ref}}}{2^n - 1}$ (`8-bit → 0..255`, `12-bit → 0..4095`).
- Architectures: **RAMP** (simple, slow, value-dependent), **SAR** (binary search in $n$ steps — standard in MCUs), **FLASH** (parallel comparators + priority encoder — fastest, largest).
- STM32 ADC features: **Single-ended vs. Differential**, **SW/Timer/External triggers**, **Single vs. Continuous**, **DMA**, and **Regular/Injected groups**.
- Conditioning & safety: lower $V_{\text{ref}}$ for tiny signals, **R–R divider + RC filter** for high voltages, and **internal `Vrefint` (~1.2 V) / precision external reference** to detect $V_{\text{ref}}$ drift.

---

## Check yourself

<details>
<summary>1. What digital value does a 12-bit ADC output when Vin = 2.5 V and Vref = 5.0 V?</summary>

$$\text{Digital} = \frac{2.5}{5.0} \times (2^{12} - 1) = 0.5 \times 4095 \approx \mathbf{2047}$$

</details>

<details>
<summary>2. Why is a FLASH ADC impractical for a 12-bit MCU peripheral?</summary>

A FLASH ADC needs one comparator per quantization level ($2^n - 1$). For 12 bits that would require **4095 comparators** plus a massive resistor ladder and priority encoder — consuming huge silicon area and power compared to a SAR ADC that finishes in just 12 binary-search steps.

</details>

<details>
<summary>3. How can an STM32 detect if its external Vref supply has drifted?</summary>

By reading either the MCU's **internal `Vrefint` channel (~1.2 V)** or a precision external reference (e.g., `2.5 V` on `PA0`). If the converted code deviates from its expected count (e.g., `2047` for `2.5 V` at `5 V` $V_{\text{ref}}$), firmware detects the $V_{\text{ref}}$ drift and enters a safe state.

</details>

---

## Interview questions

<details>
<summary>1. How does a SAR ADC work? How would you measure a very small or very large voltage?</summary>

- **SAR (Successive Approximation Register) ADC**: Uses a **binary search** taking exactly **$n$ steps for $n$ bits**. Starting at the MSB (`1000 0000`), it drives an internal DAC and compares $V_{\text{dac}}$ against $V_{\text{in}}$: if $V_{\text{in}} \ge V_{\text{dac}}$, the bit stays `1` (next trial `1100 0000`); otherwise it clears to `0` (next trial `0100 0000`). This repeats down to the LSB.
- **Very small voltage (e.g., thermocouple)**: **Reduce $V_{\text{ref}}$** to increase resolution (e.g., $V_{\text{ref}} = 1000\text{ mV}$ on 12-bit gives `4.095 counts/mV`), and/or use **differential input** mode to reject noise.
- **Very large voltage (e.g., 12 V `Vbat`)**: Scale it down into $[0, V_{\text{ref}}]$ using a **resistor voltage divider (`R–R`)** combined with an **RC low-pass filter** at the ADC pin.

</details>

<details>
<summary>2. Compare RAMP, SAR, and FLASH ADC architectures in terms of speed, determinism, and hardware size.</summary>

- **RAMP**: Counter increments a DAC step-by-step until $V_{\text{dac}} \ge V_{\text{in}}$. Smallest hardware, but slow and **non-deterministic** (high voltages take up to $2^n$ steps).
- **SAR**: Binary search in exactly **$n$ steps** regardless of $V_{\text{in}}$. Deterministic, compact, and fast enough for almost all MCU applications.
- **FLASH**: Parallel resistor ladder + $2^n - 1$ comparators + priority encoder. **Fastest** (1 cycle), but area and power grow exponentially with $n$.

</details>

<details>
<summary>3. When would you choose a Differential ADC input over a Single-Ended input?</summary>

Choose **Differential** ($V_+ - V_-$ across two pins, e.g., `PA1`/`PA3`) when reading **noise-sensitive sensors** (common-mode interference on both leads cancels out) or sensors that output **negative / bipolar voltages** relative to a midpoint, whereas **Single-Ended** is sufficient for simple signals sharing a clean `GND` with the MCU.

</details>

<details>
<summary>4. How would you acquire 1000 periodic ADC samples without blocking the CPU?</summary>

Configure a **hardware Timer** as the ADC trigger source (for jitter-free sampling intervals) and enable **DMA** in circular or normal mode to transfer each conversion result directly from the ADC data register into a 1000-element SRAM buffer, raising a single DMA transfer-complete interrupt when all 1000 samples are ready.

</details>

---

## Related

- [Section 07 Index](README.md)
- [06 - ARM Cortex-M Exceptions](06-Cortex-M-Exceptions.md)
- [02 - DMA & HSerial Abstraction](../06-Communication-Protocols-and-DMA/02-DMA-and-HSerial-Abstraction.md)
