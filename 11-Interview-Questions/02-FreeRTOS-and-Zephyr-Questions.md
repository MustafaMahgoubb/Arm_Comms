---
tags: [embedded, interview, freertos, zephyr, rtos, devicetree, kconfig]
aliases: [FreeRTOS Interview Questions, Zephyr Interview Questions]
course: "11 - Interview Questions"
source: "Embedded_Systems_OS_FreeRTOS_ARM.pdf — Parts 7 & 8 (Q30–Q47)"
---

# FreeRTOS & Zephyr Questions

[← Section 11: Interview Questions](README.md)

> [!TIP]
> Answer each question out loud before opening `<details>` to verify your understanding.

---

## FreeRTOS (Q30–Q41)

### Q30. How do you create a task in FreeRTOS?

<details>
<summary>Show answer</summary>

Call `xTaskCreate(fn, "name", stackDepthWords, arg, priority, &handle)` for dynamic allocation, or `xTaskCreateStatic(...)` (supplying your own stack and TCB buffers) for static allocation. Then start the scheduler with `vTaskStartScheduler()`.

</details>

### Q31. Static vs dynamic allocation in FreeRTOS?

<details>
<summary>Show answer</summary>

- **Dynamic**: Uses one of FreeRTOS's heap implementations (`heap_1`..`heap_5`). Easier to use, but risks heap fragmentation and is problematic in safety-critical systems.
- **Static**: You supply pre-allocated buffers at compile time — completely **deterministic** and preferred for **automotive / safety-critical** systems.

</details>

### Q32. What does `vTaskDelay` do vs `vTaskDelayUntil`?

<details>
<summary>Show answer</summary>

- `vTaskDelay(n)`: Blocks for `n` ticks **relative to the moment it is called** (so total period drifts based on task execution time).
- `vTaskDelayUntil(&lastWakeTime, period)`: Maintains an **exact fixed period** relative to the previous wake time — ideal for **cyclic / periodic tasks**.

</details>

### Q33. How do priorities work in FreeRTOS?

<details>
<summary>Show answer</summary>

A **higher number means higher priority** (the opposite of ARM NVIC hardware priorities). The idle task runs at priority `0`. Tasks at the same priority share the CPU via **round-robin** (if time-slicing is enabled). The total number of priority levels is configured by `configMAX_PRIORITIES`.

</details>

### Q34. Which Cortex-M exceptions does FreeRTOS use?

<details>
<summary>Show answer</summary>

1. **SysTick** — generates the periodic OS tick.
2. **SVC** — starts the very first task.
3. **PendSV** — performs context switches (configured at the **lowest** interrupt priority).

</details>

### Q35. Why is PendSV used for context switching?

<details>
<summary>Show answer</summary>

Because PendSV is set to the **lowest** priority, the context switch happens **only after all active ISRs have finished**. This ensures a context switch never preempts an ISR in the middle or degrades interrupt latency. `SysTick` and other ISRs simply **pend** PendSV and return immediately.

</details>

### Q36. What is `configMAX_SYSCALL_INTERRUPT_PRIORITY`?

<details>
<summary>Show answer</summary>

It defines the **highest interrupt priority** allowed to call FreeRTOS `...FromISR` APIs. ISRs with an even higher priority (lower numerical value in NVIC) bypass the OS completely — they are never masked by FreeRTOS critical sections, and **must never call any FreeRTOS API** (doing so triggers an assert or crash).

</details>

### Q37. Queues vs task notifications?

<details>
<summary>Show answer</summary>

- **Queue**: Passes one or more items by copy; supports multiple senders and multiple receivers.
- **Task notification**: Much lighter and faster — delivers a signal or 32-bit value directly to **one specific task** without allocating a separate kernel object.

</details>

### Q38. How do you detect stack overflow in FreeRTOS?

<details>
<summary>Show answer</summary>

Enable `configCHECK_FOR_STACK_OVERFLOW` (method `1` or `2`) and implement `vApplicationStackOverflowHook()`. You can also measure the minimum remaining free stack space at runtime with `uxTaskGetStackHighWaterMark()`.

</details>

### Q39. What are software timers in FreeRTOS?

<details>
<summary>Show answer</summary>

Timers created with `xTimerCreate()` (either **one-shot** or **auto-reload**). Their callbacks execute in the **Timer Service / Daemon task** (not in an ISR), so callbacks **must never block**.

</details>

### Q40. What happens if `xTaskCreate` fails or the scheduler returns?

<details>
<summary>Show answer</summary>

- `xTaskCreate()` returns `errCOULD_NOT_ALLOCATE_REQUIRED_MEMORY` if there is not enough heap space.
- `vTaskStartScheduler()` never returns under normal operation; it only returns if there is insufficient heap to allocate the **idle** or **timer** task.

</details>

### Q41. Explain the time-slicing and preemption configuration.

<details>
<summary>Show answer</summary>

- `configUSE_PREEMPTION = 1`: Enables preemptive scheduling; setting it to `0` makes the scheduler **cooperative**.
- `configUSE_TIME_SLICING = 1`: Switches between equal-priority Ready tasks on every tick.

</details>

---

## Zephyr (Q42–Q47)

### Q42. Zephyr vs FreeRTOS?

<details>
<summary>Show answer</summary>

- **Zephyr**: A full ecosystem — kernel + drivers + Devicetree + Kconfig + build system (`CMake` / `west`), with out-of-the-box support for hundreds/thousands of boards.
- **FreeRTOS**: Primarily a lightweight **kernel**; drivers are supplied separately by you or the silicon vendor.

</details>

### Q43. What are Kconfig, devicetree and overlay?

<details>
<summary>Show answer</summary>

- **Kconfig** (`prj.conf`): Selects and configures software features and subsystems.
- **Devicetree (DT)**: Describes the board's hardware (peripherals, pins, addresses, clocks).
- **Overlay**: Modifies or adds application-specific Devicetree nodes/aliases without editing the base board files.

</details>

### Q44. How does Zephyr bind a driver to a devicetree node?

<details>
<summary>Show answer</summary>

A **YAML binding** defines the `compatible` string and expected properties. The driver defines `DT_DRV_COMPAT` and uses `DT_INST_FOREACH_STATUS_OKAY` together with `DEVICE_DT_INST_DEFINE` so a driver instance is automatically created for every matching enabled node.

</details>

### Q45. Why use a DT alias in code?

<details>
<summary>Show answer</summary>

To keep application code **portable**: instead of hard-coding a pin, the code references `DT_ALIAS(myled)`, and each board file or overlay maps that alias to the actual physical pin.

</details>

### Q46. What is the Zephyr boot sequence?

<details>
<summary>Show answer</summary>

`Reset → PRE_KERNEL_1 / PRE_KERNEL_2 → kernel start → POST_KERNEL (devices) → APPLICATION → main thread`.

Devices are initialized automatically in order according to their init **level** and **priority**.

</details>

### Q47. How do you keep ISRs short in Zephyr?

<details>
<summary>Show answer</summary>

Inside the ISR, only **submit a work item**, call `k_sem_give()`, or set a flag; let a **work queue** or dedicated **thread** execute the heavier logic.

</details>

---

[← Previous: OS, RTOS & Synchronization Questions](01-OS-RTOS-and-Synchronization-Questions.md) | [Next: Embedded C, Memory & ARM Cortex-M Questions →](03-Embedded-C-Memory-and-ARM-Cortex-M-Questions.md)
