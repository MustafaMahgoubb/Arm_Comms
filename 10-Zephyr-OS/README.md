---
tags: [embedded, embedded/zephyr, rtos, moc]
aliases: [Section 10, Zephyr OS, Zephyr RTOS]
course: "10 - Zephyr OS"
source: "Embedded_OS_FreeRTOS_ARM_Notes.pdf — Part 2 (Topics 1–7)"
---

# 10 · Zephyr OS

A Linux-inspired, open-source real-time operating system hosted by the Linux Foundation: how Zephyr compares to FreeRTOS, how its scheduler and kernel services work, how Kconfig, Device Tree, YAML bindings, and overlays configure hardware at compile time, how to structure applications and write custom device drivers, how the build-to-boot pipeline runs, and how automated Hardware-in-the-Loop (HIL) test benches validate embedded firmware.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Zephyr Overview, FreeRTOS Comparison & Kernel Services](01-Zephyr-Overview-vs-FreeRTOS-and-Kernel-Services.md) | History (Virtuoso → Rocket → Zephyr), Hard vs. Firm RTOS, Zephyr vs. FreeRTOS, scheduler & ready queues, kernel services, ISR golden rule |
| 02 | [Kconfig, Device Tree & Overlays](02-Kconfig-Device-Tree-and-Overlays.md) | Compile-time build flow, `prj.conf`, `.dts`, `.overlay`, `.yaml` bindings, `menuconfig`/`guiconfig`, Black Pill LED alias example |
| 03 | [Application Structure & Writing Drivers](03-Application-Structure-and-Writing-Drivers.md) | App layout, `CMakeLists.txt`, `west build`, PWM driver & `*_dt_spec`, timers/threads, custom module, `DT_INST_FOREACH_STATUS_OKAY` & `DEVICE_DT_INST_DEFINE` |
| 04 | [Build & Boot Story and HIL Test Bench](04-Build-Boot-Story-and-HIL-Test-Bench.md) | End-to-end build pipeline (`zephyr.elf`), kernel boot sequence (`PRE_KERNEL` → `POST_KERNEL` → `main`), Mini Test Bench (HIL + Python + Robot Framework) |

**Suggested order:** 01 → 02 → 03 → 04. Each note builds on the concepts and configuration files introduced in the previous one.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 2) | Note |
|---|---|
| 1. What Is Zephyr? And How Does It Differ from FreeRTOS? | [01 - Zephyr Overview, FreeRTOS Comparison & Kernel Services](01-Zephyr-Overview-vs-FreeRTOS-and-Kernel-Services.md) |
| 2. Kernel Services in Zephyr | [01 - Zephyr Overview, FreeRTOS Comparison & Kernel Services](01-Zephyr-Overview-vs-FreeRTOS-and-Kernel-Services.md) |
| 3. Kconfig, `prj.conf`, Device Tree & Overlays | [02 - Kconfig, Device Tree & Overlays](02-Kconfig-Device-Tree-and-Overlays.md) |
| 4. Application Structure & Code Examples | [03 - Application Structure & Writing Drivers](03-Application-Structure-and-Writing-Drivers.md) |
| 5. How to Write a Driver/Module in Zephyr | [03 - Application Structure & Writing Drivers](03-Application-Structure-and-Writing-Drivers.md) |
| 6. The Build & Boot Story | [04 - Build & Boot Story and HIL Test Bench](04-Build-Boot-Story-and-HIL-Test-Bench.md) |
| 7. Mini Test Bench Project (HIL Testing) | [04 - Build & Boot Story and HIL Test Bench](04-Build-Boot-Story-and-HIL-Test-Bench.md) |

</details>

## Zephyr build & configuration flow

```
  ┌─────────────────────┐   ┌─────────────────────┐   ┌─────────────────────┐
  │ prj.conf / Kconfig  │   │     Board .dts      │   │     app.overlay     │
  │   enable modules    │   │ hardware description│   │ app nodes / aliases │
  └──────────┬──────────┘   └──────────┬──────────┘   └──────────┬──────────┘
             │                         │                         │
             └─────────────────────────┼─────────────────────────┘
                                       ▼
                     ┌───────────────────────────────────┐   ┌────────────────────┐
                     │     CMake + Kconfig + DTS         │◄──┤   Binding .yaml    │
                     │         parse & verify            │   │ allowed properties │
                     └─────────────────┬─────────────────┘   └────────────────────┘
                                       ▼
                     ┌───────────────────────────────────┐
                     │        zephyr_generated.h         │
                     │      CONFIG_* + DT_* macros       │
                     └─────────────────┬─────────────────┘
                                       ▼
                     ┌───────────────────────────────────┐
                     │    compile + link → zephyr.elf    │
                     └─────────────────┬─────────────────┘
                                       ▼
                     ┌───────────────────────────────────┐
                     │  flash → PRE-modules → devices →  │
                     │        POST-modules → main()      │
                     └───────────────────────────────────┘
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **Zephyr OS** is an open-source RTOS under the **Linux Foundation** (~2 KB minimum kernel footprint, widely used in IoT; described in the notes as a Firm Real-Time OS). Lineage: **Virtuoso (2001) → Rocket (2015) → Zephyr (2016, v1.0 also released in 2016)**.
- **Zephyr vs. FreeRTOS**: **Zephyr = full OS** (kernel + scheduler + services + built-in drivers via Kconfig & Device Tree + `CMake`/`west`). **FreeRTOS = kernel only** (`FreeRTOSConfig.h`, any build system, you bring your own drivers or vendor HAL).
- **Zephyr kernel services**: Preemptive & Cooperative scheduling, Round-Robin time slicing, configurable ready queue (simple linked list, Red-Black tree, or traditional multi-queue per priority), optional **EDF** (Earliest Deadline First) among equal-priority threads, Threads/Timers/Semaphores/Mutexes/Queues, interrupt services, coalescing heap (similar to FreeRTOS `heap_4`), and VFS (FAT).
- **Golden rule of ISRs**: Keep ISRs tiny (e.g., set a flag or signal a thread/work queue) to minimize **interrupt latency**; defer heavy logic to a thread.
- **Compile-time configuration (4 files)**:
  - `Kconfig` / `prj.conf`: enable/disable modules & set `CONFIG_*` options (merged into `build/.config`; editable via `menuconfig` / `guiconfig`).
  - `Board .dts`: board hardware description (addresses, pins, statuses) — never edit directly.
  - `app.overlay`: application-specific DT overrides and `aliases` (e.g., `DT_ALIAS(myled)` keeps code portable across boards).
  - `Binding .yaml`: schema defining `compatible` and valid properties (like a type definition).
- **Application layout**: `CMakeLists.txt` (`ZEPHYR_EXTRA_MODULES`, `find_package(Zephyr)`, `project()`, `target_sources()`), `prj.conf`, `app.overlay` (or `boards/<board>.overlay`), `src/main.c`. Every driver exposes a `*_dt_spec` struct (e.g., `pwm_dt_spec`).
- **Custom driver/module**: `zephyr/module.yaml` + `Kconfig` + `CMakeLists.txt` + `dts/bindings/<vendor>,<name>.yaml` + `.c`/`.h`. Separate `const` **Config** (from DT) from mutable **Data** (runtime state), define an **API** vtable, and instantiate every `status = "okay"` node using `DT_DRV_COMPAT` + **`DT_INST_FOREACH_STATUS_OKAY`** + **`DEVICE_DT_INST_DEFINE`**. Remember: `"iti,power-switch"` in YAML/DTS becomes `iti_power_switch` in C.
- **Build → Boot**: `CMakeLists.txt` loads extra modules → Kconfig generates `CONFIG_*` → `find_package(Zephyr)` parses & validates Kconfig + DTS + overlay + bindings → generates headers → links `zephyr.elf` → flashes → **PRE-modules** → instantiate/init `struct device` nodes → **POST-modules** → **`main()` thread**.
- **HIL Test Bench**: **PC** (Python + **Robot Framework** `.robot` tests) ↔ **Ethernet** (for speed) ↔ **STM Test Bench** (generates stimulus, reads TX/RX/GPIO) ↔ **DUT** (ECU under test) for automated hardware-in-the-loop software validation.

</details>
