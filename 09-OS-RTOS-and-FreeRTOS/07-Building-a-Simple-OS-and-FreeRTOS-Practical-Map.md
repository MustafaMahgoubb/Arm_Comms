---
tags: [embedded, embedded/os, rtos, freertos, tcb, bitmap, clz, pendsv, systick, svcall, heap]
aliases: [Building a Simple OS, MicroC/OS, Ready Bitmap, CLZ, CPU Starvation, FreeRTOS API Map, PendSV]
course: "09 - OS, RTOS & FreeRTOS"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 1, Topics 13–14"
---

# Building a Simple OS & FreeRTOS Practical Map

> [!TIP]
> **TL;DR**: Building a deterministic MicroC/OS-style RTOS from scratch combines a portable `TCB` struct, reusable `void *arg` task functions, static TCB tables (`TCB_Table[64]`, `Free_List`, `TCB_Priority_Table[64]`), and an **$O(1)$ 2-level bitmap + lookup table** (or ARM `CLZ`) to find the highest-priority `Ready` task in 2 steps. In **FreeRTOS** on ARM Cortex-M, all these concepts map cleanly to `xTaskCreate`, `vTaskDelay`, `xSemaphore*`, `xQueue*`, `heap_1..heap_5`, and three core exceptions: **`SysTick`**, **`SVCall`**, and lowest-priority **`PendSV`**.

**Contents**
1. Designing the TCB, Task Prototype & Stack Sizing
2. MicroC/OS-Style Static Data Structures
3. O(1) Highest-Priority Ready Lookup (Bitmap + LookupTable / CLZ) & CPU Starvation
4. FreeRTOS Practical API & Macro Map
5. Minimal FreeRTOS Blink Example & Heap Schemes (`heap_1`..`heap_5`)
6. The 3 Cortex-M Exceptions Powering FreeRTOS (`SysTick`, `SVCall`, `PendSV`)

---

## Part 1: Designing the TCB, Task Prototype & Stack Sizing

### 1. The TCB as a C `struct`

```c
typedef U32 OS_SP_t;            // in porting file (processor-dependent: U32 on ARM, maybe U16 elsewhere)

struct TCB {
    OS_SP_t TOS;                // Top Of Stack (current saved SP)
    U32     stack_size;
    U8      priority;
    void    (*func)(void *arg); // task entry function
    void    *arg;
    char    name[16];
};
```

Every task's stack must store CPU registers (`PC, LR, ..., R0`) in the **exact same order** so a single generic `POP` / restore routine works for any task.

### 2. Task Prototype & Reusing One Function via `void *arg`

```c
typedef void Task(void *arg);

void LED_Task(void *arg) {      // one function, multiple task instances
    LED_t LED = (LED_t)arg;
    while (1) {
        LED_Toggle(LED);
    }
}

OS_CreateTask("LED1", LED_Task, LED1, LED1_Stack, 1024, /* prio */ 0);
OS_CreateTask("LED2", LED_Task, LED2, LED2_Stack, 1024, /* prio */ 5);
```

Passing `void *arg` lets you write **one** reusable `LED_Task` and instantiate multiple independent tasks instead of duplicating `LED1_Toggle_Task` and `LED2_Toggle_Task`.

### 3. How to Calculate Task Stack Size

- Run a **static analysis tool** to estimate the worst-case call-tree stack usage of the task's functions—note that static analysis does **not** automatically account for asynchronous interrupts.
- Total required stack = `(static analysis: local variables + function calls + context switching)` + **worst-case interrupt path** (where applicable).
- **On ARM Cortex-M (dual SP: `MSP` + `PSP`)**: Interrupts execute on `MSP`. Hardware only pushes **one** exception frame (`PC, LR, ..., R0`) onto the interrupted task's `PSP`, and all subsequent nested interrupts stack onto `MSP`—saving significant per-task stack RAM.
- **On single-SP MCUs (e.g., AVR)**: Interrupts share the currently running **task's stack**, so every task stack must include extra margin for the worst-case **nested interrupt** chain.

---

## Part 2: MicroC/OS-Style Static Data Structures

To guarantee deterministic $O(1)$ allocation without a dynamic heap, a MicroC/OS-style kernel pre-allocates fixed static tables for up to **63 user tasks + 1 Idle task = 64 tasks**, each with a **unique priority**:

```
       Static Tables for TCBs (MicroC/OS style, max 63 tasks + Idle)
  ─────────────────────────────────────────────────────────────────────────
  TCB_Table[64] (pre-allocated array of all TCBs):
  ┌───────┬───────┬───────┬───────┬───────┬───────┬─────┐
  │ TCB 0 │ TCB 1 │ TCB 2 │ TCB 3 │ TCB 4 │ TCB 5 │ ... │
  └───────┴───────┴───────┴───────┴───────┴───────┴─────┘

  Free_List (doubly linked list of unused TCBs):
  ┌────────┐ ◄──► ┌────────┐ ◄──► ┌────────┐ ◄──► ┌────────┐
  │ free 0 │      │ free 1 │      │ free 2 │      │ free 3 │ ...
  └────────┘      └────────┘      └────────┘      └────────┘

  TCB_Priority_Table[64] (index = priority ──► pointer to TCB):
  ┌───┬───┬───┬───┬───┬───┬───┬───┬─────┐
  │[0]│[1]│[2]│[3]│[4]│[5]│[6]│[7]│ ... │
  └───┴───┴───┴───┴───┴─┬─┴───┴───┴─────┘
                        ▼
             ┌────────────────────────────────┐
             │ TCB { TaskPtr, SP, arg, pri=5 }│
             └────────────────────────────────┘
```

| Item | Value / Role |
|---|---|
| **Max tasks** | `63` user tasks + `Idle` = **`64`** |
| **Priority** | **Unique** per task (no two tasks share the same priority) |
| `TCB_Table[64]` | Pre-allocated static array holding all TCB structs |
| `Free_List` | Doubly linked list (`next`/`prev`) pointing to the first unused TCB |
| `TCB_Priority_Table[64]` | Direct lookup: `index = priority` → pointer to the task's TCB |
| `TCB_List` | List of currently active/created TCBs |

---

## Part 3: $O(1)$ Highest-Priority Ready Lookup & CPU Starvation

### Finding the Highest-Priority `Ready` Task in 2 Steps (Bitmap)

Instead of looping over all 64 tasks on every reschedule ($O(N)$), we split the 64 priorities into **8 groups × 8 bits**:
- `GRP_Num = priority >> 3` (which of the 8 groups)
- `Idx_Num = priority & 7` (which bit inside that group)
- Example: `priority = 9` → `group 1, idx 1`.

We maintain `U8 ReadyGRP` (bit `i` = 1 if group `i` has at least one `Ready` task) and `U8 GRP[8]` (each byte holds the 8 priority bits of that group):

```
                Finding the Highest-Priority Ready Task Fast
  ─────────────────────────────────────────────────────────────────────────
  ReadyGRP (8 bits — bit i = 1 means group i has a Ready task):
     bit:   7   6   5   4   3   2   1   0
          ┌───┬───┬───┬───┬───┬───┬───┬───┐
          │ 0 │ 1 │ 0 │ 1 │ 0 │ 0 │ 1 │ 1 │
          └───┴───┴───┴───┴───┴───┴───┴───┘

  GRP[8] (each entry = 8 priorities of that group):
  GRP[0]: ┌───┬───┬───┬───┬───┬───┬───┬───┐
          │ 0 │ 0 │ 0 │ 1 │ 0 │ 0 │ 0 │ 0 │
          └───┴───┴───┴───┴───┴───┴───┴───┘
  GRP[1]: ┌───┬───┬───┬───┬───┬───┬───┬───┐
          │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │
          └───┴───┴───┴───┴───┴───┴───┴───┘
  GRP[2]: ┌───┬───┬───┬───┬───┬───┬───┬───┐
          │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │
          └───┴───┴───┴───┴───┴───┴───┴───┘
  ...

  GRP_Num  = LookupTable[ReadyGRP];
  Idx_Num  = LookupTable[GRP[GRP_Num]];
  priority = Idx_Num + (GRP_Num * 8);      // or HW: ARM CLZ instruction
```

```c
GRP_Num  = LookupTable[ReadyGRP];        // highest group with a ready task
Idx_Num  = LookupTable[GRP[GRP_Num]];    // highest bit inside that group
priority = Idx_Num + (GRP_Num * 8);
```

The 256-entry `LookupTable` returns the lowest/highest set bit index in $O(1)$ time—or on ARM Cortex-M, you can use the single-cycle hardware **`CLZ` (Count Leading Zeros)** instruction directly!

### CPU Starvation

**CPU Starvation** (possible in both preemptive and non-preemptive systems) happens when one task monopolizes the CPU and never gives lower-priority tasks a chance to run.

**Fixes**: assign priorities properly, insert `OS_delay()` / blocking waits inside infinite loops, enable **Round-Robin** among equal-priority tasks, and supervise with a **watchdog timer**.

---

## Part 4: FreeRTOS Practical API & Macro Map

Here is how every general RTOS concept maps to its exact **FreeRTOS** API or configuration macro:

| General Concept | FreeRTOS API / Macro |
|---|---|
| **Create task (dynamic)** | `xTaskCreate(fn, "name", stackWords, arg, priority, &handle)` |
| **Create task (static)** | `xTaskCreateStatic(...)` |
| **Start scheduler** | `vTaskStartScheduler()` *(never returns unless out of heap)* |
| **Delay (`OS_delay`)** | `vTaskDelay(ticks)` / `vTaskDelayUntil()` *(exact periodic rate)* |
| **Delete / suspend** | `vTaskDelete()`, `vTaskSuspend()`, `vTaskResume()` |
| **Binary semaphore** | `xSemaphoreCreateBinary()`, `xSemaphoreTake()` (Pend), `xSemaphoreGive()` (Post) |
| **Counting semaphore** | `xSemaphoreCreateCounting(max, initial)` |
| **Mutex (with inheritance)** | `xSemaphoreCreateMutex()`, `xSemaphoreCreateRecursiveMutex()` |
| **Queue / Mailbox** | `xQueueCreate()`, `xQueueSend()`, `xQueueReceive()` *(length 1 + `xQueueOverwrite()` = mailbox)* |
| **From ISR** | `xQueueSendFromISR()`, `xSemaphoreGiveFromISR()` + `portYIELD_FROM_ISR()` |
| **Event / sync** | **Task Notifications**, **Event Groups** |
| **Software timers** | `xTimerCreate()` *(executed inside the Timer Service task)* |
| **Critical section** | `taskENTER_CRITICAL()` / `taskEXIT_CRITICAL()`; `vTaskSuspendAll()` = disable scheduler |
| **Tick time** | `configTICK_RATE_HZ` *(e.g., `1000` → 1 ms)* |
| **Preemption / Round-Robin** | `configUSE_PREEMPTION`, `configUSE_TIME_SLICING` |
| **Idle hook / stack check** | `configUSE_IDLE_HOOK`, `configCHECK_FOR_STACK_OVERFLOW` |
| **Heap schemes** | `heap_1.c` .. `heap_5.c` (`heap_4` = coalescing free) |

---

## Part 5: Minimal FreeRTOS Blink Example & Heap Schemes

```c
#include "FreeRTOS.h"
#include "task.h"

void vBlink(void *p) {
    for (;;) {
        LED_Toggle();
        vTaskDelay(pdMS_TO_TICKS(500));  // blocks -> other tasks run
    }
}

int main(void) {
    HW_Init();
    xTaskCreate(vBlink, "blink", 128, NULL, 2, NULL);  // stack = 128 words, priority 2
    vTaskStartScheduler();                             // only returns if heap is insufficient
    for (;;);
}
```

### FreeRTOS Heap Schemes (`heap_1.c` .. `heap_5.c`)

| Scheme | Behavior |
|---|---|
| `heap_1.c` | Simplest allocator: allocates only, **never frees** (`vPortFree` not supported). Deterministic, zero fragmentation. |
| `heap_2.c` | Best-fit allocator that allows freeing, but does **not** coalesce adjacent free blocks (prone to fragmentation; largely superseded by `heap_4`). |
| `heap_3.c` | Thread-safe wrapper around the standard C library `malloc()` / `free()` (suspends scheduler around calls). |
| **`heap_4.c`** | **Most popular**: allocates and frees with **coalescing** of adjacent free blocks to minimize fragmentation. |
| `heap_5.c` | Same coalescing algorithm as `heap_4`, but spans **multiple non-contiguous RAM regions**. |

---

## Part 6: The 3 Cortex-M Exceptions Powering FreeRTOS

On ARM Cortex-M, FreeRTOS relies on exactly **3 system exceptions**:

| Exception | Role in FreeRTOS |
|---|---|
| **`SysTick`** | Generates the periodic OS **tick** (increments the tick counter, wakes delayed tasks, and pends `PendSV` if a switch is needed). |
| **`SVCall`** | Starts the **very first task** inside `vTaskStartScheduler()` (and occasionally handles privileged syscalls). |
| **`PendSV`** | Performs the **actual context switch**. Configured at the **lowest interrupt priority** in the system so it **never preempts any hardware ISR**. |

> [!TIP]
> **Key Takeaway**: Smaller ISR = lower latency. `SysTick` only **pends** `PendSV`, and **`PendSV` (at lowest priority)** performs the actual task context switch only **after all active hardware ISRs have finished**.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Passing bytes instead of **words** to `xTaskCreate(..., stackDepth, ...)` | In FreeRTOS, `stackDepth` is in **words** (`StackType_t`, 4 bytes on Cortex-M), so `128` allocates `512` bytes. |
| Calling normal `xQueueSend()` / `xSemaphoreGive()` inside an ISR | Always use the `FromISR` variant (`xQueueSendFromISR()`, `xSemaphoreGiveFromISR()`) and pass `xHigherPriorityTaskWoken` to `portYIELD_FROM_ISR()`. |
| Raising `PendSV` priority above hardware ISRs | Keep `PendSV` (and `SysTick`) at the **lowest NVIC priority** so context switches never preempt or delay time-critical hardware ISRs. |
| Forgetting to enable `configCHECK_FOR_STACK_OVERFLOW` during development | Enable stack overflow checking (`1` or `2`) and implement `vApplicationStackOverflowHook()` to catch silent stack corruption early. |

---

## Summary

- A clean custom RTOS defines a portable `TCB` (`OS_SP_t TOS`, `stack_size`, `priority`, `func`, `arg`, `name`), reuses task functions via `void *arg`, and sizes stacks using static analysis + interrupt margin (smaller per-task on dual-SP Cortex-M than single-SP AVR).
- MicroC/OS-style static tables (`TCB_Table[64]`, `Free_List`, `TCB_Priority_Table[64]`) plus a 2-level bitmap (`ReadyGRP` + `GRP[8]` + 256-entry `LookupTable`, or ARM `CLZ`) find the highest-priority `Ready` task in **$O(1)$**.
- **CPU Starvation** is prevented with proper priorities, blocking delays (`OS_delay()`), Round-Robin, and watchdogs.
- **FreeRTOS** maps every concept directly (`xTaskCreate`, `vTaskDelay`/`vTaskDelayUntil`, `xSemaphore*`, `xQueue*`, `heap_1..5`) and runs on Cortex-M using **`SysTick`**, **`SVCall`**, and lowest-priority **`PendSV`**.

---

## Check yourself

<details>
<summary>1. Why does a task on ARM Cortex-M need less interrupt stack margin than on an AVR MCU?</summary>

On ARM Cortex-M, interrupts run on the separate **MSP** stack—only a single hardware exception frame is pushed onto the interrupted task's **PSP**, even during nested interrupts. On AVR (single `SP`), all nested interrupts push directly onto the running task's stack, requiring larger per-task stack margins.

</details>

<details>
<summary>2. How does the 2-level bitmap (ReadyGRP + GRP[8]) find the highest-priority Ready task among 64 tasks without a loop?</summary>

The 64 priorities are split into 8 groups of 8 bits (`GRP_Num = prio >> 3`, `Idx_Num = prio & 7`). Two $O(1)$ table lookups (`GRP_Num = LookupTable[ReadyGRP]` and `Idx_Num = LookupTable[GRP[GRP_Num]]`) yield `priority = Idx_Num + (GRP_Num * 8)` in constant time—or a single ARM `CLZ` instruction can find the leading bit directly.

</details>

<details>
<summary>3. How do you implement a Mailbox in FreeRTOS?</summary>

Create a **Queue of length 1** (`xQueueCreate(1, sizeof(T))`) and write to it with **`xQueueOverwrite()`** so the latest value always replaces the previous one without blocking the writer.

</details>

---

## Interview questions

<details>
<summary>1. Why does FreeRTOS use PendSV for context switching instead of switching directly inside SysTick?</summary>

To **avoid switching contexts in the middle of other active hardware ISRs**. `PendSV` is configured at the **lowest interrupt priority** in the NVIC. When `SysTick` (or another ISR) determines a context switch is needed, it simply pends `PendSV` and exits quickly. Because `PendSV` has the lowest priority, the Cortex-M NVIC automatically defers it until **all other pending/active hardware ISRs have finished**, keeping interrupt latency low and preventing stack/state corruption.

</details>

<details>
<summary>2. What is the difference between vTaskDelay() and vTaskDelayUntil() in FreeRTOS?</summary>

- `vTaskDelay(ticks)` delays for a **relative** number of ticks from the moment it is called. If the task's own execution time varies or it gets preempted, the overall loop period **drifts**.
- `vTaskDelayUntil(&xLastWakeTime, period)` delays until an **absolute** tick timestamp, guaranteeing a **fixed, drift-free periodic execution rate** (essential for control loops and sensor sampling).

</details>

<details>
<summary>3. Compare FreeRTOS heap_1 through heap_5. Which one is most commonly used and why?</summary>

- `heap_1`: allocate-only, never frees (simplest, deterministic).
- `heap_2`: frees without coalescing (fragments easily; legacy).
- `heap_3`: thread-safe wrapper around standard `malloc`/`free`.
- **`heap_4`** *(most common)*: supports `pvPortMalloc`/`vPortFree` **and coalesces adjacent free blocks** to combat fragmentation.
- `heap_5`: `heap_4`'s coalescing algorithm across **multiple non-contiguous memory regions**.

</details>

<details>
<summary>4. What is CPU starvation in an RTOS, and how do you prevent it?</summary>

**CPU starvation** occurs when a high-priority task (or a non-yielding cooperative task) continuously stays `Ready`/`Running` without blocking, completely starving lower-priority tasks of CPU time. You prevent it by designing proper priority hierarchies, ensuring high-priority tasks block on events or `vTaskDelay()`/`OS_delay()`, using Round-Robin for equal-priority tasks, and monitoring liveness with a watchdog.

</details>

<details>
<summary>5. What are the roles of SysTick, SVCall, and PendSV in FreeRTOS on ARM Cortex-M?</summary>

- **`SysTick`**: Drives the periodic OS tick interrupt, increments the tick count, unblocks expired delays/timeouts, and pends `PendSV` when a reschedule is needed.
- **`SVCall`**: Invoked once by `vTaskStartScheduler()` to launch the very first task in Thread mode (and used for privileged system calls if MPU support is enabled).
- **`PendSV`**: Configured at the lowest NVIC priority to execute the actual register save/restore context switch only after all other ISRs complete.

</details>

---

## Related

- [Section 09 Index](README.md)
- [02 - Tasks, Stacks, TCB & Context Switching](02-Tasks-Stacks-TCB-and-Context-Switching.md)
- [05 - IPC: Semaphore, Mutex, Mailbox, Queue & Deadlock](05-IPC-Semaphore-Mutex-Mailbox-Queue-and-Deadlock.md)
- [06 - Tick Time, CPU Load, RTOS Classes & OS Architecture](06-Tick-Time-CPU-Load-RTOS-Classes-and-OS-Architecture.md)
