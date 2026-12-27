---
tags: [embedded, embedded/os, rtos, tcb, stack, context-switching, cortex-m, psp, msp]
aliases: [Tasks, Task Stack, TCB, Task Control Block, Context Switching, PSP vs MSP]
course: "09 - OS, RTOS & FreeRTOS"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 1, Topics 3–4"
---

# Tasks, Stacks, TCB & Context Switching

> [!TIP]
> **TL;DR**: Every task owns a **private stack in RAM** (allocated statically or dynamically) and a **Task Control Block (TCB)** struct holding its metadata and last saved Stack Pointer (`SP`). During a **Context Switch** on ARM Cortex-M, the CPU runs tasks on **PSP** and the OS/ISRs on **MSP**: hardware automatically stacks `R0–R3, R12, LR, PC, xPSR`, while OS porting code manually pushes `R4–R11`, saves `PSP` into the outgoing task's TCB, loads the incoming task's `PSP`, pops `R4–R11`, and returns from exception.

**Contents**
1. The Task & Its Private Stack in RAM
2. Static vs. Dynamic Stack Allocation
3. Context Switching: The Heart of the OS
4. Who Saves What on ARM Cortex-M (PSP vs. MSP)
5. The Task Control Block (TCB)

---

## Part 1: The Task & Its Private Stack in RAM

Every task requires its own **private stack** in RAM so its local variables and return addresses never collide with other tasks. Alongside the task stacks, the OS maintains its own RAM/stack area storing the **TCBs** (one TCB per task).

```
          RAM Layout                        TCB — Task Control Block
  ┌─────────────────────────┐             ┌───────────────────────────┐
  │      Stack Task 1       │             │ name       : task name    │
  ├─────────────────────────┤             │ stack      : top of stack │
  │      Stack Task 2       │             │ stack size : end of stack │
  ├─────────────────────────┤             │ SP         : saved SP     │
  │      Stack Task 3       │             │ priority   : task prio    │
  ├─────────────────────────┤             │ func task  : ptr to main  │
  │      free / heap        │             └───────────────────────────┘
  ├─────────────────────────┤               One TCB per task — stored
  │    OS stack (TCBs)      │               in the OS stack / OS RAM
  └─────────────────────────┘
```

---

## Part 2: Static vs. Dynamic Stack Allocation

Who reserves each task's stack memory? There are **two approaches**:

| Method | How It Works | Notes |
|---|---|---|
| **Static allocation** | User allocates the buffer explicitly and passes its top to the OS: `U8 stack[1024]; OS_CreateTask(..., &stack[1024]);` | Top of stack = last element because the stack grows **downward** (from high address to low address). |
| **Dynamic allocation** | You pass a `Stack_Size` to the OS, and the OS carves it out—either from a fixed array/region assigned to the OS or from the **Heap**. | Uses memory/porting functions that vary from one MCU to another. |

In short, you either **"hand the OS a ready-made stack for each task"** (static) or **"tell the OS each task's stack size and let it allocate from a pool/heap"** (dynamic).

> [!NOTE]
> **FreeRTOS Support**: FreeRTOS supports both approaches—`xTaskCreate()` allocates the stack and TCB dynamically from the heap, while `xTaskCreateStatic()` accepts user-provided static buffers. In **safety-critical systems**, **static allocation** is strongly preferred to avoid **heap fragmentation** and runtime allocation failures.

---

## Part 3: Context Switching — The Heart of the OS

A task's **Context** is the complete snapshot of the CPU state (all registers) at a given instant. To switch execution from `Task 1` to `Task 2`, the OS must perform **3 core steps**:

1. **Save** `Task 1`'s context onto `Task 1`'s private stack (and save its updated `SP` into `TCB1`).
2. **Pick** the next task to run (via the **Scheduler**).
3. **Restore** `Task 2`'s context from `Task 2`'s stack and resume execution right where `Task 2` left off.

```
                   Context Switching on ARM Cortex-M
  ───────────────────────────────────────────────────────────────────────
                 ① ISR (tick / SVC / PendSV)
  ┌───────────┐ ──────────────────────────────► ┌──────────────────────┐
  │  Task 1   │                                 │     OS / Kernel      │
  │ (uses PSP)│  ② save context (PSP → TCB1)    │     (uses MSP)       │
  └───────────┘                                 │  ③ pick next task    │
                                                │                      │
  ┌───────────┐ ◄────────────────────────────── │  ④ restore Task 2    │
  │  Task 2   │     load TCB2.SP → PSP & POP    └──────────────────────┘
  │ (uses PSP)│
  └───────────┘

  What is saved on each task's stack?
  ┌─────────────────────────────────────────────────────────────────────┐
  │ By HARDWARE (automatic stacking on exception entry):                │
  │   R0, R1, R2, R3, R12, LR, PC, xPSR                                 │
  ├─────────────────────────────────────────────────────────────────────┤
  │ By OS SOFTWARE (manual PUSH / POP in porting code):                 │
  │   R4, R5, R6, R7, R8, R9, R10, R11  (+ PSP value saved in TCB)      │
  └─────────────────────────────────────────────────────────────────────┘
```

---

## Part 4: Who Saves What on ARM Cortex-M (PSP vs. MSP)

| Registers | Saved By | How |
|---|---|---|
| `R0–R3`, `R12`, `LR`, `PC`, `xPSR` | **Hardware** | Automatic **stacking** by Cortex-M hardware on interrupt/exception entry onto the active task stack (`PSP`). |
| `R4–R11` | **OS (Software)** | Manual `PUSH` / `POP` (e.g., `STMDB` / `LDMIA`) inside the OS **porting code**. |
| `PSP` value (Stack Pointer) | **OS (Software)** | Stored inside the outgoing task's **TCB** (`TCB->SP`). |

Key architectural details on Cortex-M:

- **Dual Stack Pointers (`PSP` vs. `MSP`)**: Tasks execute using the **Process Stack Pointer (`PSP`)**, while the OS kernel and all ISRs execute using the **Main Stack Pointer (`MSP`)**. This gives every task an isolated stack and protects the OS stack from task overflows.
- **Porting files**: The low-level code that coordinates the hardware-saved frame (`PC, LR, R0–R3, R12, xPSR`) and manually saves/restores `R4–R11` lives in the MCU-specific **porting files**.
- **Uniform stack frame layout**: Every task's stack must store the saved registers in the **exact same order** (`All tasks stack → all registers`) so the same generic restore routine works identically for any task—even when starting a brand-new task for the very first time (by pre-populating a fake initial stack frame).

> [!NOTE]
> **Single-SP Architectures (e.g., AVR)**: Unlike ARM Cortex-M, an **AVR** MCU has only **one Stack Pointer (`SP`)** (no `MSP`/`PSP` split). The OS must manually save each task's `SP` into its TCB and swap between task stacks and the OS stack in software—which is why **porting files differ from one MCU architecture to another**.

---

## Part 5: The Task Control Block (TCB)

The **TCB** is a C `struct` allocated in OS RAM/stack—one per task—that holds everything the kernel needs to manage that task:

| Field | Meaning |
|---|---|
| `name` | Human-readable task name (useful for debugging/tracing). |
| `stack` | **Top of stack** (starting address of the task's stack memory). |
| `stack size` | **End of stack** / size boundary (used to detect **stack overflow**). |
| `SP` | Last saved **Stack Pointer** value captured during the previous context switch. |
| `priority` | Task scheduling priority. |
| `func task` | Function pointer to the task's entry point (`main` function of the task). |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Passing `&stack[0]` instead of `&stack[SIZE]` as the initial top-of-stack on downward-growing stacks | On ARM Cortex-M (full-descending stack), stacks grow from high addresses to low addresses, so the initial top-of-stack is the high end (properly 8-byte aligned). |
| Using dynamic `xTaskCreate()` in safety-critical firmware without bounds | Prefer `xTaskCreateStatic()` so stack and TCB memory is verified at link time and immune to heap fragmentation. |
| Assuming Cortex-M hardware saves *all* registers on interrupt entry | Hardware only stacks `R0–R3, R12, LR, PC, xPSR` (caller-saved registers per AAPCS); the OS porting layer **must** manually save/restore `R4–R11` (and FPU `S16–S31` if FPU is active). |
| Inconsistent initial stack frame layout when creating a task | Pre-build the initial stack frame in `OS_CreateTask()` with the exact same register order that the context-switch restore code expects to pop. |

---

## Summary

- Each task has a **private stack** in RAM (allocated statically by the user or dynamically by the OS) and a **TCB** struct managed by the kernel.
- **Context** = CPU register state at a point in time; **Context Switching** = Save Task 1 → Scheduler picks Task 2 → Restore Task 2.
- On **Cortex-M**, tasks use **PSP** and ISRs/OS use **MSP**. Hardware automatically stacks `R0–R3, R12, LR, PC, xPSR`; OS software pushes/pops `R4–R11` and saves/loads `PSP` in the TCB.
- All task stacks must share the exact same register layout so one uniform restore sequence works for every task.

---

## Check yourself

<details>
<summary>1. Why do we pass &stack[1024] (the end of the array) as the top of stack in static allocation?</summary>

Because on ARM Cortex-M (and most embedded CPUs), the stack is **descending**—it starts at the highest address of the buffer and grows downward toward lower addresses as items are pushed.

</details>

<details>
<summary>2. What information is stored inside a Task Control Block (TCB)?</summary>

A TCB holds the task's `name`, `stack` (top/start address), `stack size` (boundary for overflow detection), saved `SP` (current stack pointer snapshot), `priority`, and `func task` (pointer to the task's entry function).

</details>

<details>
<summary>3. What is the advantage of having both MSP and PSP on ARM Cortex-M compared to a single-SP MCU like AVR?</summary>

On Cortex-M, tasks run on **PSP** while interrupts and the OS kernel run on **MSP**. This automatically isolates the OS/ISR stack from task stacks, prevents task stack overflows from corrupting kernel/ISR execution, and simplifies context switching compared to single-SP MCUs like AVR where software must manually juggle one `SP` between tasks and the OS.

</details>

---

## Interview questions

<details>
<summary>1. Explain step-by-step what happens during a context switch on ARM Cortex-M.</summary>

1. A context switch is triggered by an exception (typically `PendSV`, pended by `SysTick` or a syscall).
2. **Hardware stacking**: Cortex-M automatically pushes `R0–R3, R12, LR, PC, xPSR` onto the outgoing task's stack (`PSP`) and switches to `MSP` in Handler mode.
3. **Software save**: The OS porting handler reads `PSP`, manually pushes `R4–R11` onto the outgoing task's stack, and stores the updated `PSP` into the outgoing task's **TCB**.
4. **Schedule**: The OS scheduler selects the next highest-priority Ready task and retrieves its `TCB`.
5. **Software restore**: The handler loads the incoming task's saved `PSP` from its TCB, manually pops `R4–R11`, and writes the updated pointer back into `PSP`.
6. **Hardware unstacking**: Executing exception return (`BX LR` with `EXC_RETURN` pointing to `PSP`) causes Cortex-M hardware to automatically pop `R0–R3, R12, LR, PC, xPSR` from the new task's stack and resume the new task seamlessly.

</details>

<details>
<summary>2. Why does Cortex-M hardware only stack R0–R3, R12, LR, PC, and xPSR automatically, leaving R4–R11 to software?</summary>

Because of the ARM **AAPCS** (Procedure Call Standard): `R0–R3` and `R12` are caller-saved scratch registers, so normal C ISRs can execute directly without any assembly prologue if hardware saves them. `R4–R11` are callee-saved registers—a regular C ISR only pushes the ones it uses, saving interrupt latency. Only a full **OS context switch** needs to save and restore all of `R4–R11` in software.

</details>

<details>
<summary>3. When would you choose xTaskCreateStatic() over xTaskCreate() in FreeRTOS?</summary>

In **safety-critical, automotive, medical, or long-uptime systems** where deterministic memory usage is mandatory. `xTaskCreateStatic()` places task stacks and TCBs in statically allocated arrays verified at link time, eliminating heap fragmentation and the risk of runtime out-of-memory failures.

</details>

<details>
<summary>4. How does the OS start a newly created task for the very first time using the exact same context-restore code?</summary>

During `OS_CreateTask()`, the OS pre-populates a **fake initial stack frame** on the task's private stack in the exact same register order expected by a context restore: `PC` is set to the task's entry function (`func task`), `xPSR` has the Thumb bit (`T=1`) set, `R0` holds the task's `arg` pointer, and `R4–R11` are initialized to known values. When the scheduler switches to the task for the first time, popping that frame seamlessly jumps straight into the task function.

</details>

---

## Related

- [Section 09 Index](README.md)
- [01 - Bare Metal vs. OS & System Types](01-Bare-Metal-vs-OS-and-System-Types.md)
- [03 - Task States, Scheduler, Kernel & Preemption](03-Task-States-Scheduler-Kernel-and-Preemption.md)
- [07 - Building a Simple OS & FreeRTOS Practical Map](07-Building-a-Simple-OS-and-FreeRTOS-Practical-Map.md)
