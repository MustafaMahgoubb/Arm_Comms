---
tags: [embedded, embedded/zephyr, build-system, boot, hil, robot-framework]
aliases: [Zephyr Build Flow, Zephyr Boot Sequence, HIL Testing, Mini Test Bench, Robot Framework]
course: "10 - Zephyr OS"
source: "Embedded_OS_FreeRTOS_ARM_Notes.pdf — Part 2, Topics 6–7"
---

# Build & Boot Story and HIL Test Bench

> [!TIP]
> **TL;DR**: A Zephyr firmware image goes through two clear phases: **Build** (`CMakeLists.txt` discovers extra modules via `module.yaml` → Kconfig generates `CONFIG_*` → `find_package(Zephyr)` parses & cross-validates Kconfig + DTS + overlay + bindings → generates `zephyr_generated.h` → links `zephyr.elf`) and **Boot** (flash `zephyr.elf` → init `PRE`-modules → instantiate/init `struct device` nodes → init `POST`-modules → run `main()` thread). Once built and flashed, a **Mini Test Bench (HIL)** lets a PC running **Python + Robot Framework** drive an **STM test bench** over **Ethernet** to automatically validate a real **DUT (ECU)**.

| Phase / System | Core Pipeline |
|---|---|
| **Zephyr Build** | `CMakeLists.txt` → `module.yaml` → Kconfig → `find_package(Zephyr)` (parse + verify) → `zephyr_generated.h` → `zephyr.elf` |
| **Zephyr Boot** | Flash `zephyr.elf` → `PRE`-modules → `struct device` instances → `POST`-modules → `main()` thread |
| **HIL Test Bench** | PC (Python / Robot Framework) ↔ Ethernet ↔ STM Test Bench ↔ Physical I/O ↔ DUT (ECU) |

**Contents**
1. The Build Phase — From `CMakeLists.txt` to `zephyr.elf`
2. The Boot Phase — From Reset to `main()`
3. Mini Test Bench Project (Hardware-in-the-Loop Testing)
4. Robot Framework + Python Keyword Bridge

---

## Part 1: The Build Phase — From `CMakeLists.txt` to `zephyr.elf`

Here is the complete step-by-step story of what happens when you run `west build`:

1. **Discover extra modules**: `CMakeLists.txt` sets `ZEPHYR_EXTRA_MODULES(<path>)`. Zephyr reads each module's **`zephyr/module.yaml`** to locate the module's **`CMakeLists.txt`** and **`Kconfig`** files.
2. **Parse Kconfig**: Zephyr parses all `Kconfig` files (Zephyr core, board defaults, extra modules, and project `prj.conf`) → generates **`CONFIG_*` macros** and environment variables → drives CMake configuration.
3. **Parse & verify everything in `find_package(Zephyr)`**: `find_package(Zephyr)` parses all Kconfig settings, the board Device Tree (`.dts`), the application **`.overlay`**, and the **`.yaml` bindings**, and **cross-checks them against each other** for schema or dependency errors.
4. **Generate headers & link**: Zephyr generates **`zephyr_generated.h`** (exposing `CONFIG_*` and `DT_*` macros for C code), compiles all selected sources, and links the final binary: **`zephyr.elf`**.

```
  BUILD PHASE (Host PC)
  ┌─────────────────────────┐
  │ 1. CMakeLists.txt       │  ZEPHYR_EXTRA_MODULES → reads module.yaml
  │                         │  → locates module CMake & Kconfig
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │ 2. Kconfig parse        │  Generates CONFIG_* macros & env vars → runs CMake
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │ 3. find_package(Zephyr) │  Parses & cross-validates:
  │                         │  Kconfig + Board .dts + .overlay + .yaml bindings
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │ 4. Generate & Link      │  Emits zephyr_generated.h → compiles → zephyr.elf
  └────────────┬────────────┘
               │
               ▼  [ west flash ]
  BOOT PHASE (Target MCU)
  ┌─────────────────────────┐
  │ 1. Flash zephyr.elf     │  Reset handler boots Zephyr kernel
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │ 2. Init PRE-modules     │  Low-level hardware before devices (clocks, IRQ, buses)
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │ 3. Device instances     │  DT_INST_FOREACH_STATUS_OKAY entries → struct device
  │                         │  registered & initialized per "okay" node
  └────────────┬────────────┘
               ▼
  ┌─────────────────────────┐
  │ 4. Init POST-modules    │  Higher-level drivers → then launches main() thread
  └─────────────────────────┘
```

---

## Part 2: The Boot Phase — From Reset to `main()`

Once `zephyr.elf` is flashed and the MCU resets, the kernel brings the system up in a deterministic order:

1. **Flash `zephyr.elf`** onto the target microcontroller.
2. **Initialize `PRE`-modules** (`PRE_KERNEL_1` / `PRE_KERNEL_2`): hardware foundations that must be ready before higher-level devices run.
3. **Instantiate / initialize Device Tree devices**: every `struct device` created via `DT_INST_FOREACH_STATUS_OKAY` + `DEVICE_DT_INST_DEFINE` for each `"okay"` node is initialized in level/priority order.
4. **Initialize `POST`-modules** (`POST_KERNEL`): drivers that rely on kernel services or lower-level devices run their `init_fn`, and finally the kernel starts the **`main()` thread**.

> [!NOTE]
> Notice that in Zephyr, **`main()` is itself a kernel thread** — by the time your first line of `main()` executes, the kernel, scheduler, and all `PRE_KERNEL` / `POST_KERNEL` drivers are already initialized and running.

---

## Part 3: Mini Test Bench Project (Hardware-in-the-Loop Testing)

### The Core Idea

In **Hardware-in-the-Loop (HIL)** testing, a dedicated **STM test bench** board is physically wired to the **DUT (Device Under Test — the ECU being validated)** and controlled remotely from a **PC** so software validation runs automatically against real hardware.

```
  ┌──────────────────────────────┐        Ethernet         ┌──────────────────────────────┐
  │              PC              │       (for speed)       │        STM Test Bench        │
  │  Python + Robot Framework    │◄───────────────────────►│  Generates stimulus & reads  │
  │  Runs .robot test cases      │                         │  responses (TX/RX/GPIO/...)  │
  └──────────────────────────────┘                         └──────────────┬───────────────┘
                                                                          │
                                                                 Physical signals
                                                                 (UART, GPIO, ...)
                                                                          │
                                                                          ▼
                                                           ┌──────────────────────────────┐
                                                           │          DUT (ECU)           │
                                                           │    Device Under Test         │
                                                           └──────────────────────────────┘
```

| Part | Role |
|---|---|
| **PC (`Python` / `Robot Framework`)** | Executes automated test cases (`.robot` files) — typically used by **Software Test / Automation Engineers**. |
| **Link `PC ↔ STM`** | **Ethernet** (chosen for high speed and reliable host-to-bench communication). |
| **STM Test Bench** | Generates electrical/protocol **stimulus** and captures **responses** (`TX`/`RX`, `GPIO`, etc.) from the DUT. |
| **DUT** | The target **ECU** (Device Under Test) whose firmware is being validated. |

---

## Part 4: Robot Framework + Python Keyword Bridge

Test engineers write readable, keyword-driven test cases in **`.robot`** files:

```robotframework
*** Test Cases ***
UART Test
    ${frames} =    check_UART    1    2
    Should Be Equal    ${frames}    ${expected}
```

Behind the scenes, each Robot Framework keyword maps to a **Python function** that communicates with the STM test bench over Ethernet:

```python
def check_UART(chnl: int, no_bytes: int):
    # 1. Send command over Ethernet to the STM test bench (select UART channel & byte count)
    # 2. STM test bench captures the live UART frames from the DUT
    # 3. Return the received frames to Robot Framework for assertion
    ...
```

- When Robot Framework runs `UART Test`, it calls `check_UART(1, 2)`, receives the actual frames captured from the DUT by the STM test bench, and verifies them with `Should Be Equal ${frames} ${expected}`.
- This delivers repeatable, **automated software validation (HIL = Hardware-in-the-Loop)** without manual oscilloscope probing for every regression run.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Assuming `main()` runs before drivers are initialized | In Zephyr, `PRE_KERNEL` and `POST_KERNEL` drivers initialize **before** the `main()` thread starts; `main()` only needs to verify `*_is_ready_dt()` and use them. |
| Forgetting to point `ZEPHYR_EXTRA_MODULES` to a custom module directory | Without `ZEPHYR_EXTRA_MODULES`, CMake never reads your `zephyr/module.yaml`, so your module's `Kconfig`, `CMakeLists.txt`, and bindings are invisible to `find_package(Zephyr)`. |
| Using a slow UART link between PC and Test Bench for high-throughput HIL | The architecture uses **Ethernet** between the PC and the STM test bench specifically **for speed** when exchanging commands and captured frames. |
| Confusing unit testing (host-only mocks) with HIL testing | **HIL** tests the real compiled firmware running on the real **DUT (ECU)** with physical electrical signals driven and measured by a test bench. |

---

## Summary

- **Build phase**: `CMakeLists.txt` loads `ZEPHYR_EXTRA_MODULES` (`module.yaml`) → Kconfig generates `CONFIG_*` → `find_package(Zephyr)` parses and cross-validates Kconfig + `.dts` + `.overlay` + `.yaml` bindings → generates `zephyr_generated.h` → compiles & links **`zephyr.elf`**.
- **Boot phase**: Flash `zephyr.elf` → **`PRE`-modules** initialize → **`struct device`** instances (from `DT_INST_FOREACH_STATUS_OKAY`) initialize → **`POST`-modules** initialize → **`main()` thread** runs.
- **HIL Test Bench**: **PC** (Python + **Robot Framework** `.robot` suites) communicates over **Ethernet** with an **STM test bench** wired to the **DUT (ECU)**, enabling automated hardware-in-the-loop software validation.

---

## Check yourself

<details>
<summary>1. What happens during `find_package(Zephyr)` in the build phase?</summary>

`find_package(Zephyr)` parses all **Kconfig** settings (project `prj.conf` + defaults), the **Device Tree** (`.dts`), the **overlay** (`.overlay`), and the **YAML bindings**, and **cross-validates them against each other** before generating `zephyr_generated.h`.

</details>

<details>
<summary>2. In what order do `PRE`-modules, `POST`-modules, and `main()` run during Zephyr boot?</summary>

1. **`PRE`-modules** (`PRE_KERNEL_1` / `PRE_KERNEL_2`) initialize first.
2. Device Tree **`struct device`** instances initialize at their configured init level/priority.
3. **`POST`-modules** (`POST_KERNEL`) finish initializing.
4. The **`main()` thread** starts last.

</details>

<details>
<summary>3. Why is Ethernet used between the PC and the STM test bench in the Mini Test Bench architecture?</summary>

**Ethernet** is chosen **for speed** — it provides fast, reliable bandwidth for sending test commands and streaming captured frames/signals between the PC (Robot Framework/Python) and the STM test bench.

</details>

---

## Interview questions

<details>
<summary>1. Explain the Zephyr build flow: Kconfig, Device Tree, overlay, bindings, and CMake.</summary>

1. `CMakeLists.txt` registers any `ZEPHYR_EXTRA_MODULES` (reading each module's `zephyr/module.yaml` to find its `CMakeLists.txt` and `Kconfig`).
2. **Kconfig** parses defaults and `prj.conf` to resolve `CONFIG_*` options into `build/.config`.
3. `find_package(Zephyr)` parses the board **Device Tree** (`.dts`), applies the app **overlay** (`.overlay`), and validates all nodes against their **`.yaml` bindings**.
4. Zephyr generates C headers (`zephyr_generated.h` with `CONFIG_*` and `DT_*` macros), then CMake/Ninja compiles only the enabled modules and links **`zephyr.elf`**.

</details>

<details>
<summary>2. What is HIL (Hardware-in-the-Loop) testing, and what does Robot Framework do?</summary>

**HIL testing** validates embedded software running on the actual target hardware (**DUT / ECU**) by wiring it to a test bench (e.g., an **STM test bench**) that applies real electrical/protocol stimuli (`UART`, `GPIO`, etc.) and measures the DUT's real responses. **Robot Framework** is a keyword-driven test automation framework running on the PC: test engineers write human-readable `.robot` test cases that invoke **Python** helper functions (such as `check_UART(chnl, no_bytes)`), which command the test bench over Ethernet and assert that actual responses match expected results.

</details>

<details>
<summary>3. How does Zephyr know which drivers to initialize before `main()` starts?</summary>

Each driver registers its `struct device` at compile time via `DEVICE_DT_INST_DEFINE(...)` with an explicit **init level** (`PRE_KERNEL_1`, `PRE_KERNEL_2`, `POST_KERNEL`, `APPLICATION`) and **priority**. The linker places these device descriptors into ordered sections so the kernel's boot code walks them sequentially — running `PRE`-modules, then `POST`-modules — before launching the `main()` thread.

</details>

<details>
<summary>4. How do `zephyr/module.yaml` and `ZEPHYR_EXTRA_MODULES` work together?</summary>

Setting `ZEPHYR_EXTRA_MODULES` in the application's `CMakeLists.txt` points Zephyr's build system to external module directories. Inside each directory, **`zephyr/module.yaml`** declares the module's name and the paths to its `CMakeLists.txt`, `Kconfig`, and `dts/bindings`, allowing Zephyr to seamlessly integrate out-of-tree drivers as if they were built-in.

</details>

---

## Related

- [Section 10 Index](README.md)
- [01 - Zephyr Overview, FreeRTOS Comparison & Kernel Services](01-Zephyr-Overview-vs-FreeRTOS-and-Kernel-Services.md)
- [02 - Kconfig, Device Tree & Overlays](02-Kconfig-Device-Tree-and-Overlays.md)
- [03 - Application Structure & Writing Drivers](03-Application-Structure-and-Writing-Drivers.md)
- [05 · Build Flow, Linker Script & Startup Code](../05-Cortex-M-GPIO-Memory-Startup-and-Interrupts/04-Build-Flow-Linker-Script-and-Startup-Code.md)
- [05 · Displays, Scheduler, Debouncing, State Machine & V-Model](../05-Cortex-M-GPIO-Memory-Startup-and-Interrupts/07-Displays-Scheduler-Debouncing-State-Machine-and-V-Model.md)
- [06 · Detailed Build Process & Test Bench](../06-Communication-Protocols-and-DMA/05-Detailed-Build-Process-and-Test-Bench.md)
