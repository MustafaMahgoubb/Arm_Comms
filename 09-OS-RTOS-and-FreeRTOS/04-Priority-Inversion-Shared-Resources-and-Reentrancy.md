---
tags: [embedded, embedded/os, rtos, priority-inversion, priority-inheritance, priority-ceiling, reentrancy, shared-resources]
aliases: [Priority Inversion, Priority Inheritance, Priority Ceiling, Re-entrancy, Shared Resources, Test and Set]
course: "09 - OS, RTOS & FreeRTOS"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 1, Topics 7–8"
---

# Priority Inversion, Shared Resources & Re-entrancy

> [!TIP]
> **TL;DR**: **Priority Inversion** happens when a high-priority task (`TH`) blocks on a resource held by a low-priority task (`TL`), and an unrelated medium-priority task (`TM`) preempts `TL`—delaying `TH` indefinitely. It is solved via **Dynamic Priority** protocols: **Priority Inheritance** or **Priority Ceiling**. Meanwhile, any **non-re-entrant** function (using globals or shared hardware instead of purely local stack variables) is a **shared resource** and must be protected using **Disable IRQ**, **Test-and-Set (TAS)**, **Disable Scheduler**, or a **Semaphore / Mutex**.

**Contents**
1. Priority Inversion: Step-by-Step Scenario
2. Dynamic Priority Solutions: Priority Inheritance vs. Priority Ceiling
3. Shared Resources & Re-entrant vs. Non-Re-entrant Functions
4. Four Ways to Protect a Shared Resource
5. Test-and-Set (TAS) & Disable Scheduler Deep Dive

---

## Part 1: Priority Inversion — Step-by-Step Scenario

**Priority Inversion** occurs when a high-priority task (`TH`) is delayed because it is blocked waiting on a resource held by a lower-priority task (`TL`), and the real damage happens when an unrelated **medium-priority task (`TM`)** preempts `TL`—preventing `TL` from finishing and releasing the resource, leaving `TH` waiting for an **unbounded amount of time**.

```
  Priority Inversion (Without Protection)
  ─────────────────────────────────────────────────────────────────────────
  TH │         ┌────┐                           ┌──────────┐
     │         │ TH │ (blocked waiting on R!)   │    TH    │
  TM │         │    │      ┌──────────────┐     │          │
     │         │    │      │  TM runs  ◄──┼── inversion!   │
  TL │ ┌───────┘    │      │              │┌────┘          │
     │ │ TL holds R │      │              ││ TL            │
     └─┴────────────▲──────┴──────────────┴┴────▲──────────┴─────────────► time
                TH pends on R               TL posts R
```

**Step-by-step sequence**:
1. **`TL` (Low)** runs and acquires shared resource `R` (`Pend`).
2. **`TH` (High)** becomes `Ready`, preempts `TL`, and starts running.
3. **`TH`** needs the same resource `R` → because `TL` still holds it, `TH` moves to `Waiting/Pending`.
4. **`TM` (Medium)** is `Ready` and has higher priority than `TL` → `TM` runs instead of `TL`, while `TH` stays stuck waiting (**Priority Inversion**!).
5. Only after `TM` finishes can `TL` resume, release `R` (`Post`), and finally allow `TH` to run.

---

## Part 2: Dynamic Priority Solutions — Priority Inheritance vs. Priority Ceiling

Both standard fixes rely on **Dynamic Priority**—temporarily boosting the resource holder's priority so `TM` cannot preempt it:

| Solution | How It Works |
|---|---|
| **Priority Inheritance** | The task currently holding the resource (`TL`) **temporarily inherits the priority of the blocked high-priority task (`TH`)**. As a result, `TM` can no longer preempt `TL`, so `TL` finishes quickly and releases `R`. |
| **Priority Ceiling** | The **resource itself** is assigned a fixed "priority ceiling"—any task that acquires it is immediately boosted to that ceiling priority. In the course notes this is described as `"Inheritance + 1"`, ensuring no other task at `TH`'s level can preempt while the resource is held. |

```
  Priority Inheritance in Action
  ─────────────────────────────────────────────────────────────────────────
  TH │         ┌────┐               ┌──────────┐
     │         │ TH │               │    TH    │
  TM │         │    │               │          │┌──────────┐
     │         │    │               │          ││    TM    │
  TL │ ┌───────┘    │┌─────────────┐│          ││          │
     │ │ TL holds R ││TL = TH prio ││          ││          │
     └─┴────────────▲┴─────────────▲┴──────────┴┴──────────┴─────────────► time
                TH pends on R  TL posts R (drops back to TL prio)
                               ──► TH runs immediately, THEN TM runs!
```

> [!IMPORTANT]
> **Clarification / Correction on Priority Ceiling**:
> The standard textbook definition of **Immediate Priority Ceiling Protocol (IPCP)** sets a resource's ceiling to the **highest priority of any task that can request that resource**. The course notes wrote `"Inheritance + 1"` (meaning boosting above the high task's level)—a closely related idea, though *"highest priority of any task using that resource"* is the precise standard definition. **Mention both in interviews** so you are crystal clear.

> [!NOTE]
> **FreeRTOS & Mars Pathfinder**:
> In **FreeRTOS**, a **Mutex** (`xSemaphoreCreateMutex()`) supports **priority inheritance automatically**, whereas a **Binary Semaphore does NOT**—one of the most frequently asked RTOS interview questions. A famous real-world example of priority inversion is the **1997 Mars Pathfinder** mission, which suffered repeated watchdog resets until NASA enabled priority inheritance remotely via an earth-to-Mars patch.

---

## Part 3: Shared Resources & Re-entrant vs. Non-Re-entrant Functions

A **shared resource** is anything accessible by more than one task or ISR (a global variable, a `UART` peripheral, a shared buffer, etc.). Corruption happens when execution is preempted midway through using it.

### Re-entrant vs. Non-Re-entrant Functions

```c
U8 Temp = 0;                          // shared global

void Swap(U8 *x, U8 *y) {             // NON-re-entrant (uses global Temp)
    Temp = *x;
    *x = *y;
    *y = Temp;
}

U16 Sum(U8 x, U8 y) {                 // RE-ENTRANT (local variables only)
    return x + y;
}
```

Imagine **`Task 1` (low)** calls `Swap(&x, &y)` with `x = 10, y = 20`, executes `Temp = *x;` (`Temp = 10`), and is immediately preempted by **`Task 2` (high)** calling `Swap(&a, &b)` with `a = 100, b = 200`. When `Task 1` resumes, `Temp` has been overwritten with `100` → **`Task 1` produces a corrupted result**.

- **Re-entrant function**: Uses **only local variables** (each caller has its own private stack frame, so concurrent calls cannot interfere). Safe without locking.
- **Non-re-entrant function**: Accesses global/static data or shared hardware registers → must be treated and protected as a **shared resource**.

---

## Part 4: Four Ways to Protect a Shared Resource

| Solution | Task ↔ Task | Task ↔ ISR | Notes |
|---|:---:|:---:|---|
| **1. Disable / Enable Interrupt** | ✓ | ✓ | Increases **Interrupt Latency** for the entire protected region. |
| **2. TAS (Test and Set)** | ✓ | ✓ | Uses an atomically checked busy flag. |
| **3. Disable / Enable Scheduler** | ✓ | ✗ | Can delay higher-priority tasks even if they do **not** need the resource. |
| **4. Semaphore / Mutex** | ✓ | ✗ *(for mutual exclusion)* | Standard RTOS solution (blocks only tasks contending for that specific resource). |

---

## Part 5: Test-and-Set (TAS) & Disable Scheduler Deep Dive

### 2. TAS — Test and Set

```c
Flag_Swap = 0;

void Task1(void) {
    while (1) {
        Disable_Interrupt();
        if (Flag_Swap == 0) {         // test
            Flag_Swap = 1;            // set (mark busy)
            Enable_Interrupt();

            Swap(&x, &y);             // use the resource (IRQs enabled!)
            Flag_Swap = 0;            // release
        } else {
            Enable_Interrupt();
            // busy -> do something else / retry
        }
    }
}
```

> [!WARNING]
> Inside **TAS**, testing and setting `Flag_Swap` **must be atomic**—interrupts are disabled only for that tiny test-and-set window, **not** for the entire duration of `Swap()`. Some MCUs provide dedicated atomic hardware instructions for this (such as ARM's `LDREX`/`STREX` or legacy `SWP`).

### 3. Disable / Enable Scheduler

```c
Disable_Sched();
Swap(&x, &y);
Enable_Sched();
```

Disabling the scheduler protects **Task ↔ Task** access only (not **Task ↔ ISR**, because hardware interrupts still fire). Its downside is that it delays **all** other tasks—even higher-priority tasks that have nothing to do with `Swap()`.

> [!TIP]
> **Key Takeaway**: **Re-entrant** = safe by design. **Non-re-entrant** = must be protected (Disable IRQ / TAS / Disable Scheduler / Semaphore or Mutex).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Using a FreeRTOS Binary Semaphore to protect a shared resource instead of a Mutex | Binary Semaphores do **not** support priority inheritance; always use a **Mutex** (`xSemaphoreCreateMutex()`) for mutual exclusion between tasks. |
| Using `Disable_Sched()` to protect data shared between a Task and an ISR | Disabling the scheduler does **not** disable hardware interrupts; use a short critical section (`Disable/Enable Interrupt`) or atomic operations for Task ↔ ISR sharing. |
| Holding interrupts disabled during a long operation instead of using TAS or a Mutex | Keep IRQ-disabled regions minimal (just the test-and-set or a few-instruction copy) so interrupt latency stays bounded. |
| Assuming a function is re-entrant just because it has no global variables | Check for **`static` local variables**, shared hardware peripherals, non-re-entrant C library calls (`strtok`, `malloc`), and pointer aliases too. |

---

## Summary

- **Priority Inversion**: `TH` blocks on resource `R` held by `TL`, while unrelated `TM` preempts `TL` and starves `TH`.
- **Fixes**: **Priority Inheritance** (holder temporarily inherits blocked waiter's priority) and **Priority Ceiling** (resource has a ceiling equal to the highest priority of any task that can request it).
- **Re-entrant** functions use only local stack variables and are inherently safe; **non-re-entrant** functions use globals/static state/hardware and must be treated as shared resources.
- **4 protection mechanisms**: Disable IRQ (`Task↔Task`, `Task↔ISR`), TAS (`Task↔Task`, `Task↔ISR`), Disable Scheduler (`Task↔Task` only), and Semaphore/Mutex (`Task↔Task` mutual exclusion).

---

## Check yourself

<details>
<summary>1. Why does Priority Inversion require three tasks (TH, TM, TL) rather than just TH and TL?</summary>

If only `TH` and `TL` exist, `TH` waits only for the short bounded time `TL` needs to finish and release the resource. The inversion becomes dangerous when an unrelated **medium-priority task (`TM`)** preempts `TL`—delaying `TL` (and therefore `TH`) for an unbounded duration.

</details>

<details>
<summary>2. Why is Swap() using a global Temp variable non-re-entrant, whereas Sum(U8 x, U8 y) is re-entrant?</summary>

`Swap()` stores intermediate state in a single shared global variable `Temp`; if a higher-priority task preempts `Swap()` and calls `Swap()` itself, it overwrites `Temp` and corrupts the first caller's result. `Sum()` uses only local parameters/registers on each caller's private stack, so concurrent calls never interfere.

</details>

<details>
<summary>3. Why does Test-and-Set (TAS) still need Disable_Interrupt() (or LDREX/STREX) around the flag check?</summary>

Because checking `if (Flag_Swap == 0)` and setting `Flag_Swap = 1` are two separate operations in C. If a preemption or ISR occurs between the test and the set, two callers could both see `0` and enter the critical resource simultaneously. Making only the test-and-set atomic avoids holding interrupts disabled for the entire resource operation.

</details>

---

## Interview questions

<details>
<summary>1. What is priority inversion and how do you prevent it?</summary>

**Priority inversion** happens when a high-priority task (`TH`) is blocked waiting for a shared resource held by a low-priority task (`TL`), and an unrelated medium-priority task (`TM`) preempts `TL`—preventing `TL` from releasing the resource and causing `TH` to suffer unbounded delay.

It is prevented using **dynamic priority** protocols:
- **Priority Inheritance**: Temporarily raises `TL`'s priority to match `TH`'s priority until `TL` releases the resource (built into FreeRTOS Mutexes).
- **Priority Ceiling**: Assigns each resource a ceiling equal to the highest priority of any task that can acquire it (or `"Inheritance + 1"`), immediately raising the holder's priority upon acquisition.

</details>

<details>
<summary>2. What is a re-entrant function? How do you make a non-re-entrant function safe?</summary>

A **re-entrant function** can be safely interrupted mid-execution and called again ("re-entered") by another task or ISR without corrupting either invocation's data. It achieves this by using only local stack variables/registers, avoiding `static`/global mutable state, and not calling non-re-entrant functions.

To make a non-re-entrant function safe:
1. **Refactor it** to eliminate globals/statics (e.g., move `Temp` inside `Swap()` as a local variable), OR
2. **Protect it as a shared resource** using a **Mutex** (Task↔Task), **Disable/Enable Scheduler** (Task↔Task), **TAS**, or **Disable/Enable Interrupts** (Task↔ISR).

</details>

<details>
<summary>3. Why shouldn't you use Disable_Scheduler() to protect a variable shared between a Task and an ISR?</summary>

Disabling the scheduler only prevents **task context switches**—hardware interrupts remain enabled and can still preempt the task at any instruction. For Task↔ISR shared data, you must use a brief interrupt-disabled critical section (or lock-free atomic instructions like `LDREX`/`STREX`).

</details>

<details>
<summary>4. What is the difference between Priority Inheritance and Priority Ceiling?</summary>

- **Priority Inheritance** is **reactive**: the holder (`TL`) only gets boosted *when* a higher-priority task (`TH`) actually blocks on the resource. It fixes simple inversion but does not prevent deadlocks or chained blocking.
- **Priority Ceiling (Immediate Ceiling)** is **proactive**: the moment `TL` acquires the resource, its priority is immediately raised to the resource's ceiling (the highest priority of any task that may use that resource). This prevents both priority inversion and circular-wait deadlocks on single-core systems.

</details>

---

## Related

- [Section 09 Index](README.md)
- [03 - Task States, Scheduler, Kernel & Preemption](03-Task-States-Scheduler-Kernel-and-Preemption.md)
- [05 - IPC: Semaphore, Mutex, Mailbox, Queue & Deadlock](05-IPC-Semaphore-Mutex-Mailbox-Queue-and-Deadlock.md)
- [07 - Building a Simple OS & FreeRTOS Practical Map](07-Building-a-Simple-OS-and-FreeRTOS-Practical-Map.md)
