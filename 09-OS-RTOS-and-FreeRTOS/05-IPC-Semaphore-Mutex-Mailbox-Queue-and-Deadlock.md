---
tags: [embedded, embedded/os, rtos, ipc, semaphore, mutex, mailbox, queue, deadlock]
aliases: [Semaphore, Mutex, Mailbox, Queue, IPC, Deadlock, Coffman Conditions]
course: "09 - OS, RTOS & FreeRTOS"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 1, Topics 9–10"
---

# IPC: Semaphore, Mutex, Mailbox, Queue & Deadlock

> [!TIP]
> **TL;DR**: An RTOS provides **Semaphores** (binary for 1 resource/signaling; counting for $N$ identical resources), **Mutexes** (mutual exclusion with **ownership** and **priority inheritance**), **Mailboxes** (sharing 1 variable), and **Queues** (sharing a FIFO buffer). **Deadlock** happens when tasks hold resources while cyclically waiting for each other's resources—prevent it by breaking one of the **4 Coffman conditions**, most commonly by acquiring locks in a **strict global order** (releasing in reverse) or using **timeouts**.

**Contents**
1. Semaphores (Binary & Counting)
2. Inter-Task Communication: Mailbox vs. Queue
3. Mutex vs. Semaphore (and the ISR Signaling Rule)
4. Deadlock: How It Happens
5. Coffman's 4 Conditions & Deadlock Solutions

---

## Part 1: Semaphores (Binary & Counting)

A **Semaphore** acts like an OS-managed flag representing a resource: `Pend` (Take) acquires it and `Post` (Give) releases it. If the resource is already taken, the calling task transitions from **`Ready` → `Waiting`** until another task calls `Post`.

```
                    Semaphore Protecting a Shared Resource
  ┌──────────────────────────┐        ┌──────────────────────────┐
  │          Task 1          │        │          Task 2          │
  │  OS_Semaphore_Pend(&R1)  │        │  OS_Semaphore_Pend(&R1)  │
  │  Swap();                 │        │  Swap();                 │
  │  OS_Semaphore_Post(&R1)  │        │  OS_Semaphore_Post(&R1)  │
  └────────────┬─────────────┘        └────────────┬─────────────┘
               └─────────────────┬─────────────────┘
                                 ▼
                   ┌───────────────────────────┐
                   │       Semaphore R1        │
                   │   1 = free  /  0 = taken  │
                   └─────────────┬─────────────┘
                                 ▼
                   ┌───────────────────────────┐
                   │      Shared Resource      │
                   │      (Swap, UART, ...)    │
                   └───────────────────────────┘
     taken? ──► caller moves Ready → Waiting until Post

     • Binary semaphore   : 1 resource (0 or 1)
     • Counting semaphore : N identical resources (e.g., 10 buffers)
```

```c
Semaphore R1;                           // shared object (extern in other files)

void Task1(void) {
    OS_xCreate_Semaphore(&R1);          // register semaphore with the OS
    while (1) {
        OS_Semaphore_Pend(&R1);         // free -> continue | taken -> Ready->Waiting
        Swap();
        OS_Semaphore_Post(&R1);         // release
    }
}
```

- **Binary semaphore** — `OS_xCreate_Semaphore(&R1)`: represents a **single resource** (only one holder at a time) or a binary event signal.
- **Counting semaphore** — `OS_xCreate_Semaphore(&R1, 10)`: tracks **$N$ identical resources** (for example, a buffer manager holding `buf1..buf10`); as long as the count is $> 0$, a task can take one.
- **Deferred ISR pattern**: If an ISR interacts with a shared resource, handle the heavy resource work in a **dedicated Task** (the ISR simply sends an event/signal to wake that task).

### Two Main Uses of a Semaphore

1. **Handling a shared resource** (mutual exclusion).
2. **Synchronization between tasks** — e.g., `Task 1` fills `UARTBuffer` and calls `OS_Semaphore_Post()`, while `Task 2` waits on `OS_Semaphore_Pend()` and transmits the buffer once signaled.

---

## Part 2: Inter-Task Communication — Mailbox vs. Queue

```
                       Inter-Task Communication (IPC)
  ─────────────────────────────────────────────────────────────────────────
  Mailbox (shares ONE variable):
  ┌───────────────────────────┐   ┌──────────────────┐   ┌───────────────────────┐
  │          Task 1           │   │  Mailbox "Temp"  │   │        Task 2         │
  │ Adc_Read(&Temperature);   │──►│   shares ONE     │──►│ OS_PendMailbox(Temp,&v│
  │ OS_MailboxPost(Temp, ...) │   │    variable      │   │ LCD_write(v);         │
  └───────────────────────────┘   └──────────────────┘   └───────────────────────┘

  Queue (shares a FIFO BUFFER):
  ┌───────────────────────────┐   ┌──────────────────┐   ┌───────────────────────┐
  │          Task 1           │──►│ [ 1 ][ 2 ][ 3 ]  │──►│        Task 2         │
  │     fills a buffer        │   │   Queue (FIFO)   │   │  reads items in order │
  └───────────────────────────┘   └──────────────────┘   └───────────────────────┘
```

| Primitive | Use Case | Blocking Behavior |
|---|---|---|
| **Mailbox** | Share a **single variable** (e.g., `Temperature`). | `OS_PendMailbox()` blocks the receiver (`Waiting`) until `Temp` is updated. |
| **Queue** | Share a **buffer** (FIFO list of items). | Receiver blocks if the queue is **empty**; sender blocks if the queue is **full**. |

```c
Mailbox Temp;   // global

// Task 1 (Producer)
while (1) {
    Adc_Read(&Temperature);
    OS_MailboxPost(Temp, Temperature);
}

// Task 2 (Consumer)
while (1) {
    OS_PendMailbox(Temp, &newTemp);
    LCD_write(newTemp);
}
```

---

## Part 3: Mutex vs. Semaphore (and the ISR Signaling Rule)

| Property | Mutex | Semaphore |
|---|---|---|
| **Ownership** | **Yes** — only the task that locked it may unlock it. | **No** — any task (or ISR) can call `Post` / `Give`. |
| **In ISR** | **Cannot** be used in an ISR. | `Post` / `Give` **from ISR is allowed** (for signaling). |
| **Priority Inheritance** | **Usually yes** (automatic in FreeRTOS). | **No**. |
| **Typical Use** | Protecting a shared resource (**mutual exclusion**). | **Signaling** (ISR→Task, Task→Task) / counting identical resources. |

> [!IMPORTANT]
> **Clarification / Correction on Semaphore & ISRs**:
> The course notes state *"Semaphore handles only Task & Task (not ISR)"* — that is **true for protecting a shared resource (mutual exclusion)** because an ISR can never block on `Pend`/`Take`. However, for **signaling**, an ISR calling **`Give` on a binary semaphore** (`xSemaphoreGiveFromISR()`) to wake up a deferred-processing task is a **very common and recommended RTOS pattern** (**short ISR + heavy work done in a Task**).

---

## Part 4: Deadlock — How It Happens

**Deadlock** occurs when two (or more) tasks each hold one resource and block forever waiting for the resource held by the other (*"you let go first, then I'll let go"*):

```
                                 Deadlock
  ┌─────────────────────┐    T1 waits for R2     ┌─────────────────────┐
  │       Task 1        │───────────────────────►│     Resource R2     │
  │      holds R1       │                        │     held by T2      │
  └──────────▲──────────┘                        └──────────┬──────────┘
             │ held by T1                                   │
  ┌──────────┴──────────┐    T2 waits for R1     ┌──────────▼──────────┐
  │     Resource R1     │◄───────────────────────│       Task 2        │
  │     held by T1      │                        │      holds R2       │
  └─────────────────────┘                        └─────────────────────┘

  Fix: pend in the SAME order (R1, R2) & post in reverse | timeout on Pend | reset
```

```c
// Task 1                          // Task 2
OS_Pend(R1);                       OS_Pend(R2);
  // <-- context switch here: T1 holds R1, T2 holds R2 -->
OS_Pend(R2);  // blocks forever!   OS_Pend(R1);  // blocks forever!
OS_Post(R1);                       OS_Post(R2);
OS_Post(R2);                       OS_Post(R1);
```

---

## Part 5: Coffman's 4 Conditions & Deadlock Solutions

Deadlock can only occur when **all 4 Coffman conditions** hold simultaneously:
1. **Mutual exclusion** — resources cannot be shared concurrently.
2. **Hold and wait** — a task holds at least one resource while waiting for another.
3. **No preemption** — a resource cannot be forcibly taken away from its holder.
4. **Circular wait** — a closed cycle of tasks waiting on each other's resources.

### Three Deadlock Solutions

| # | Solution | Comment |
|---|---|---|
| **1** | **Reset the system** | The worst/last-resort recovery (typically triggered automatically by a **watchdog timer**). |
| **2** | **Pend resources in the same global order & release in reverse order** | e.g., `Task 1`: `Pend(R1) → Pend(R2) → Pend(R3)` and `Post(R3) → Post(R2) → Post(R1)`. `Task 2` **must** use the exact same `Pend` order (`R1, R2, R3`). Zero runtime cost and works like a charm—breaks **Circular Wait**. |
| **3** | **Semaphore timeout** | `OS_Pend(R1, 100)` (wait max 100 ticks). If it times out, the task gives up, releases what it holds, and retries/handles the error (or the OS forces release). |

> [!TIP]
> **Key Takeaway**: Deadlock requires all **4 conditions** (Mutual Exclusion + Hold & Wait + No Preemption + Circular Wait). **Break just one**—most cleanly **Circular Wait** via a consistent lock-acquisition order—and deadlock becomes impossible.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Calling `xSemaphoreTake()` (blocking `Pend`) inside an ISR | ISRs must **never block**. Only use non-blocking `FromISR` signaling APIs (`xSemaphoreGiveFromISR()`, `xQueueSendFromISR()`). |
| Using a Mutex for ISR-to-Task signaling | Mutexes require **task ownership** and cannot be given from an ISR; use a **Binary Semaphore** or **Task Notification** instead. |
| Acquiring multiple locks in inconsistent orders across tasks | Establish a global lock-ordering hierarchy (e.g., always lock `R1` before `R2`) and release in reverse order (`R2`, then `R1`). |
| Using `portMAX_DELAY` (infinite wait) everywhere without a recovery plan | Use bounded timeouts where recovery is possible, and back critical systems with a watchdog timer. |

---

## Summary

- **Binary Semaphore** = 1 resource or event signal; **Counting Semaphore** = $N$ identical resources.
- **Mailbox** transfers **1 shared variable**; **Queue** transfers a **FIFO buffer** of items (blocking receiver when empty, sender when full).
- **Mutex** = **ownership + priority inheritance + no ISR use** (for mutual exclusion). **Semaphore** = **no ownership + no priority inheritance + ISR `Give` allowed** (for signaling / counting).
- **Deadlock** occurs when all 4 **Coffman conditions** hold; break **Circular Wait** by pending locks in the **same order** and posting in **reverse order**, or use **timeouts** (with watchdog reset as last resort).

---

## Check yourself

<details>
<summary>1. What is the difference between a Mailbox and a Queue?</summary>

A **Mailbox** shares a **single variable** (e.g., the latest `Temperature` reading; the receiver blocks until updated). A **Queue** shares a **FIFO buffer** holding multiple items in order (the receiver blocks when empty, and the sender blocks when full).

</details>

<details>
<summary>2. Why can an ISR call xSemaphoreGiveFromISR() on a binary semaphore, but cannot use a Mutex?</summary>

A **Mutex** enforces **ownership** (the same task that locks it must unlock it) and may perform **priority inheritance** on a task TCB—neither of which applies to an ISR. A **Binary Semaphore** has no ownership, so an ISR can safely `Give` it to wake a waiting task.

</details>

<details>
<summary>3. Which Coffman condition is broken when all tasks acquire resources in the same fixed order (R1 then R2)?</summary>

It breaks **Circular Wait**—no task holding `R2` is ever allowed to request `R1`, so a wait cycle can never form.

</details>

---

## Interview questions

<details>
<summary>1. Mutex vs. Binary Semaphore — what are the differences, and when do you use each?</summary>

- **Ownership**: A **Mutex** is owned by the task that takes it—only that same task can give it back. A **Binary Semaphore** has no owner; any task or ISR can give it.
- **Priority Inheritance**: A **Mutex** supports priority inheritance (preventing priority inversion); a **Binary Semaphore** does not.
- **ISR usage**: A **Mutex** cannot be used inside an ISR; a **Binary Semaphore** can be given from an ISR (`xSemaphoreGiveFromISR()`).
- **When to use**: Use a **Mutex** for **mutual exclusion** (protecting a shared peripheral/variable between tasks). Use a **Binary Semaphore** for **synchronization / signaling** (especially ISR → Task wakeup or Task A → Task B handoff).

</details>

<details>
<summary>2. What is a deadlock, what are its 4 conditions, and how do you avoid it in embedded firmware?</summary>

**Deadlock** is a permanent stall where two or more tasks hold resources while waiting for resources held by each other. It requires all **4 Coffman conditions**: (1) Mutual Exclusion, (2) Hold and Wait, (3) No Preemption, and (4) Circular Wait.

**Avoidance**:
- **Consistent lock ordering** (best, zero overhead): Every task acquires locks in the exact same order (`R1 → R2 → R3`) and releases in reverse (`R3 → R2 → R1`), breaking Circular Wait.
- **Bounded timeouts**: Use `OS_Pend(R, timeout)` so a task backs off and releases held locks if acquisition times out.
- **Watchdog reset**: Last-resort safety net to recover the system if a deadlock slips into production.

</details>

<details>
<summary>3. Explain the deferred interrupt processing pattern using a Binary Semaphore.</summary>

Instead of performing heavy or blocking work (like parsing a UART packet or writing to Flash) inside an ISR—which spikes interrupt latency—the ISR does only the minimum hardware work (reads/clears the flag, copies raw bytes) and calls `xSemaphoreGiveFromISR()` (plus `portYIELD_FROM_ISR()`). A dedicated high-priority handler task blocked on `xSemaphoreTake()` wakes up immediately and processes the data safely in task context.

</details>

<details>
<summary>4. When would you use a Counting Semaphore instead of a Binary Semaphore or Queue?</summary>

Use a **Counting Semaphore** when managing a pool of **$N$ identical resources** (e.g., 10 DMA/memory buffers) or **counting multiple queued events** from a fast ISR so no events are lost if the ISR fires several times before the consumer task runs. If you also need to pass actual data payloads in FIFO order, use a **Queue**.

</details>

---

## Related

- [Section 09 Index](README.md)
- [04 - Priority Inversion, Shared Resources & Re-entrancy](04-Priority-Inversion-Shared-Resources-and-Reentrancy.md)
- [06 - Tick Time, CPU Load, RTOS Classes & OS Architecture](06-Tick-Time-CPU-Load-RTOS-Classes-and-OS-Architecture.md)
- [07 - Building a Simple OS & FreeRTOS Practical Map](07-Building-a-Simple-OS-and-FreeRTOS-Practical-Map.md)
