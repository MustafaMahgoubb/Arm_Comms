---
tags: [embedded, embedded/cortex-m, lcd, scheduler, runnables, debouncing, fsm, v-model, static-analysis]
aliases: [Character LCD, 7-Segment, LED Matrix, Scheduler, Runnables, Switch Debouncing, Finite State Machine, V-Model, Static Analysis]
course: "05 - Cortex-M: GPIO, Memory, Startup & Interrupts"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 3, Topics 12–16"
---

# Displays, Scheduler, Debouncing, FSM & V-Model

> [!TIP]
> **TL;DR**: Real embedded firmware replaces blocking delays with a **SysTick-driven cyclic Scheduler** running short **Runnables** (spaced out with `first_delay` to avoid CPU load spikes). Mechanical switches are **debounced** by requiring $N$ consecutive identical samples; slow peripherals like **Character LCDs** become non-blocking by refactoring them into a **Finite State Machine (FSM) + callback**. In automotive engineering, this entire stack is engineered and verified through the **V-Model** and **Static Analysis** (Klocwork, CPPCheck, MISRA).

**Contents**
1. Character LCD, 7-Segment & 8×8 LED Matrix
2. Scheduler & Runnables (Structured Super-Loop)
3. Switch Debouncing
4. Non-Blocking LCD via Finite State Machine (FSM)
5. Development Lifecycle (V-Model) & Static Analysis

---

## Part 1: Character LCD, 7-Segment & 8×8 LED Matrix

An MCU communicates with external devices either via serial protocols (`UART`, `CAN`, `SPI`, `I2C`, `LIN`) or directly via **DIO** (Digital I/O), as used by a Character LCD (CLCD).

```
  ┌──────┐                                     ┌────────────────────────────────────────┐
  │      │─── En    (↑ fetch / ↓ execute) ────►│              Inside LCD                │
  │      │─── D0–D7 (data bus)            ────►│  ┌──────────┐   ┌──────────────────┐   │
  │  MC  │─── R/W   (1=read, 0=write)     ────►│  │  LCD HW  │──►│ DDRAM (ASCII)    │   │
  │      │─── RS    (1=data, 0=cmd)       ────►│  │  Logic   │──►│ CGROM (5×8 fixed)│   │
  └──────┘                                     │  │          │──►│ CGRAM (8 custom) │   │
                                               │  └──────────┘   └──────────────────┘   │
                                               └────────────────────────────────────────┘
     2×16 LCD: row1 0x00–0x0F, row2 0x40–0x4F   |   4×20 LCD: 0x00 / 0x40 / 0x14 / 0x54
```

### Character LCD Control Pins

| Pin | Function |
|---|---|
| `En` | **Enable**: `HIGH` = fetch bus data / `LOW` (falling edge) = latch & execute |
| `D0–D7` | 8-bit parallel data bus |
| `R/W` | `HIGH` = read, `LOW` = write |
| `RS` | **Register Select**: `HIGH` = data (character), `LOW` = instruction (command) |

### Internal LCD Memories

| Memory | Role |
|---|---|
| **DDRAM** | **Display Data RAM** — stores ASCII codes currently shown on screen. **2×16**: row 1 = `0x00–0x0F`, row 2 = `0x40–0x4F`. **4×20**: `0x00`, `0x40`, `0x14`, `0x54`. |
| **CGROM** | **Character Generator ROM** — fixed factory 5×8 dot-matrix font patterns. |
| **CGRAM** | **Character Generator RAM** — holds up to **8 custom characters** (addresses `0x00–0x07`, 8 bytes each). |

**Command sequence**: Set `RS = Instruction (0)`, put command on `D0–D7`, set `R/W = Write (0)`, pulse `En = HIGH`, wait, then set `En = LOW` (falling edge executes).

### Typical HAL APIs (LCD & 7-Segment)
```c
/* Character LCD */
LCD_init(&LCD);
LCD_writeChar(&LCD, ch);
LCD_writeString(&LCD, str);
LCD_clearLCD(&LCD);
LCD_SetCursorPosition(&LCD, row, col);
LCD_SaveCustomCharacter(&LCD, custom, pos);

/* 7-Segment */
Sseg_init();
Sseg_writeNum(n);
Sseg_ENdot();
Sseg_Enable();
Sseg_Disable();
```

### 8×8 LED Matrix
- Uses only **16 pins** (`R0–R7` rows + `C0–C7` columns) to control **64 LEDs**.
- Selecting one row (`HIGH`) and one column (`LOW`) lights a specific LED.
- Rapidly scanning across rows exploits **POV (Persistence of Vision)** so the human eye perceives a complete, flicker-free image.

---

## Part 2: Scheduler & Runnables (Structured Super-Loop)

A **Runnable** is a **periodic (cyclic) function** invoked at a fixed interval — unlike an RTOS task, it has **no `while (1)` loop** and returns quickly after doing one step of work.

### Blocking vs. Non-Blocking with SysTick
```c
/* Blocking (busy-waits, wastes CPU) */
while (1) {
    Toggle_led();
    Systick_wait(500);
}

/* Non-blocking (interrupt / callback driven) */
init_module();
init_systick();
systick_register_cbf(toggle_led);
systick_start();
while (1) {}
```

### CPU Load Spikes & `first_delay`
Suppose tick time = `1 ms`, and you schedule `R1` (every `5 ms`), `R2` (every `10 ms`), and `R3` (every `10 ms`):

```
  Cyclic Runnables on a 1 ms Tick (without first_delay)
  ──────────────────────────────────────────────────────────────────────
  R1 (5 ms)  :  [R1]           [R1]           [R1]           [R1]
  R2 (10 ms) :  [R2]                          [R2]
  R3 (10 ms) :  [R3]                          [R3]
                ├──────────────┼──────────────┼──────────────┼─────────► time
               0 ms           5 ms          10 ms          15 ms

  Spike at t = 0, 10, 20 ms: R1 + R2 + R3 all fire together (~0.8 ms / 1 ms = 80% CPU load!)
  Fix: set distinct first_delay offsets so runnables spread across different ticks.
```

### Measuring Runnable Execution Time

| Method | How It Works | Trade-Offs |
|---|---|---|
| **GPIO + Oscilloscope** | Set a spare GPIO pin `HIGH` at runnable entry and `LOW` at exit | Pulse width = **execution time**; distance between rising edges = **cyclic period**. |
| **Professional Debugger** (Lauterbach, UDE, iSystem) | Hardware trace / Snooper / Variable log records state changes | **Picosecond accuracy** and **non-intrusive**, but expensive tooling. |
| **Software Timer Driver** | Read a hardware timer at start and end in code | **Intrusive** (adds measurement overhead); **not preferred in industry**. |

### Scheduler Data Structure & Usage
```c
typedef struct {
    cbf_t Func;            /* Runnable function pointer */
    u32   periodicity_ms;  /* How often to call (ms)    */
    u32   first_delay;     /* Initial tick offset (ms)  */
    void *arg;             /* Optional argument         */
    u32   priority;        /* Execution order priority  */
} Runnable_t;

Runnable_t LED_Runnable = {
    .Func           = Runnable,
    .periodicity_ms = 10,
    .first_delay    = 0,
    .arg            = LED0,
    .priority       = 0
};

int main(void) {
    init_modules();
    sched_Init(1 /* tick ms */);
    sched_registerRunnable(&LED_Runnable);
    sched_start();
    while (1);
}
```

> [!WARNING]
> **Architectural Layer Rule**: The **Scheduler** sits **above HAL** (in the Service layer). **APP** and **HAL** may register Runnables, but **MCAL must NOT** depend on the Scheduler.

> [!NOTE]
> **How the Tick Handler Dispatches Runnables**: On every tick, the scheduler iterates through registered runnables in priority order and calls each runnable whose time is due: `(tick - first_delay) % periodicity == 0` (once `tick >= first_delay`).

---

## Part 3: Switch Debouncing

A mechanical push-button physically bounces for several milliseconds on press/release, generating false rapid `0/1` transitions.

**Solution**: Sample each switch periodically (e.g., every `~5 ms` in a Runnable) and accept a new state **only after $N$ consecutive identical readings** (here $N = 5$, i.e., `25 ms` stable):

```c
u8 curr[SW_MAX], prev[SW_MAX], counter[SW_MAX], state[SW_MAX];

void SwitchRunnable(void) {                  /* Called every ~5 ms */
    for (u8 i = 0; i < SW_MAX; i++) {
        curr[i] = read_pin(i);
        if (curr[i] == prev[i]) {
            counter[i]++;
        } else {
            counter[i] = 0;
        }
        if (counter[i] == 5) {               /* Stable for 5 samples → accept */
            state[i] = curr[i];
        }
        prev[i] = curr[i];
    }
}

u8 switch_getState(u8 sw) {
    return state[sw];
}
```

---

## Part 4: Non-Blocking LCD via Finite State Machine (FSM)

A standard blocking `LCD_writeString()` stalls the CPU for `~2 ms` per character. Converting it into an **asynchronous Finite State Machine (FSM)** inside a periodic `LCD_Runnable` eliminates blocking completely: each call executes one tiny step and returns immediately, firing a callback when finished.

```c
typedef enum {
    No_action, Function_Set, Display_On, Clear_LCD, Entry_Mode, Init_Done
} LCD_initSeq_t;

typedef enum {
    LCD_init, LCD_write, LCD_No_action
} LCD_States_t;

static LCD_initSeq_t initSeq = No_action;
static LCD_States_t  curState = LCD_No_action;
static u8           *requestedString = NULL;

void LCD_writeString(u8 *s, u8 x, u8 y) {
    if (initSeq == Init_Done && curState == LCD_No_action) {
        if (s != NULL) {
            requestedString = s;
            curState = LCD_write;
        }
    } else {
        err = LCD_NotInit;   /* Reject if LCD is not initialized or busy */
    }
}

void LCD_Runnable(void *arg) {   /* Called every 2 ms */
    switch (curState) {
        case LCD_init:
            switch (initSeq) {
                case Function_Set:
                    /* Two-phase Enable pulse: HIGH on first tick, LOW on next tick */
                    if (counter == 0) {
                        sendCommand(FUNC_SET);
                        setEnable(HIGH);
                        counter++;
                    } else {
                        setEnable(LOW);
                        initSeq++;
                        counter = 0;
                    }
                    break;
                /* Display_On, Clear_LCD, Entry_Mode follow the exact same two-phase pattern */
                case Init_Done:
                    curState = LCD_No_action;
                    callback();
                    break;
                default:
                    break;
            }
            break;

        case LCD_write:
            LCD_writeChar(*requestedString++);
            if (*requestedString == '\0') {
                curState = LCD_No_action;
                callbackWrite();
            }
            break;

        default:
            break;
    }
}
```

> [!TIP]
> **Key Takeaway**: **Blocking function → Finite State Machine inside a Runnable + Callback = Non-Blocking Driver.** A Finite State Machine has a **finite** number of states and explicit transitions — never an unbounded loop.

---

## Part 5: Development Lifecycle (V-Model) & Static Analysis

### Automotive Project Flow (V-Model)

```
  Left Side: Specification & Design                    Right Side: Verification & Validation
  ─────────────────────────────────                    ─────────────────────────────────────
  1. Customer Requirements (Business Eng.)  ◄────────► Acceptance Testing
       │
       ▼
  2. High-Level Reqs + Safety (ASIL A–D / QM) ◄──────► System Testing
       │
       ▼
  3. System Engineer: SRS & HRS             ◄────────► Integration Testing
       │
       ▼
  4. HW Architect (ECU/PCB + HSI) &         ◄────────► Unit Testing & Static Analysis
     SW Architect (SW Arch + CDD)                      (Klocwork, CPPCheck, MISRA)
       │                                                     ▲
       └────────────────────► Implementation (Code) ─────────┘
```

1. **Customer** delivers clear, precise requirements to the **Business Engineer**.
2. Requirements are refined into **High-Level Requirements** + **Safety Level** (**ASIL A, B, C, D** or **QM** — Quality Management).
3. **System Engineer** splits them into **SRS** (Software Requirements Specification) and **HRS** (Hardware Requirements Specification).
4. **Hardware Architect** designs the **ECU (PCB)** and defines the **HSI** (Hardware-Software Interface).
5. **Software Architect** defines the **SW Architecture** and **Component Detailed Design (CDD)**.

### Example: Door-Open Warning System

| Inputs | Outputs |
|---|---|
| Ignition, Button (tactile switch), Engine, Door sensor (magnetic reed switch) | MIL (Malfunction Indication Lamp), Buzzer (dual-tone) |

- **SW Architecture**: `APP (Ignition system)` → `HAL (Buzzer, Motor, Switch, LED)` → `MCAL (RCC, NVIC, GPIO)`.

### Detailed Design Artifacts (Example: GPIO Module)
- **Module interaction diagram**: `User ↔ GPIO` (`Set_PIN` / `Get_PIN`) and `GPIO ↔ Bit_Util` (`set_bit` / `clear_bit`).
- **Flow chart**: Validate pin → return error OR set/clear bit → return OK.
- **Sequence diagram**: Time-ordered calls across modules.

### Static Analysis
Tools that inspect source code **without executing it** to catch defects that would otherwise surface at runtime (such as dereferencing a pointer not checked against `NULL`, uninitialized variables, buffer overflows, or coding-standard violations):
- **Klocwork** (commercial enterprise)
- **CPPCheck** (free / open-source)
- **MISRA-C checkers** (mandatory in safety-critical automotive software)

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Scheduling all runnables with `first_delay = 0` | Causes periodic CPU load spikes when multiples align; stagger `first_delay` across ticks. |
| Putting `while (1)` or blocking delays inside a Runnable | A runnable must execute one quick slice and return; otherwise it starves every other runnable in the scheduler. |
| Reading a mechanical switch directly in `main()` without debouncing | Contact bounce will register multiple fake presses; sample periodically and require $N$ consistent readings. |
| Relying only on runtime testing to catch `NULL`-pointer bugs | Run **Static Analysis** (CPPCheck, Klocwork, MISRA) in CI to catch defects before flashing hardware. |

---

## Summary

- **Character LCD** uses `En` (falling edge), `RS`, `R/W`, `D0–D7` and three internal memories: `DDRAM`, `CGROM`, `CGRAM`; **8×8 LED Matrix** scans 16 pins using POV.
- **Scheduler** runs cyclic **Runnables** (no `while (1)`) on SysTick; use `first_delay` to smooth peak CPU load and measure timing via GPIO + oscilloscope or non-intrusive hardware trace.
- **Switch debouncing** accepts a new state only after $N$ consecutive identical samples.
- **Non-blocking drivers** replace busy-waits with an **FSM** inside a Runnable plus a completion **callback**.
- Automotive development follows the **V-Model** (`Customer → ASIL/QM → SRS/HRS → HSI → SW Arch/CDD`) backed by **Static Analysis** (Klocwork, CPPCheck, MISRA).

---

## Check yourself

<details>
<summary>1. What are the three memories inside a Character LCD and what does each store?</summary>

- **DDRAM**: ASCII codes of the characters currently displayed on screen.
- **CGROM**: Fixed factory 5×8 dot patterns for standard ASCII characters.
- **CGRAM**: Up to 8 user-defined custom characters (`0x00–0x07`, 8 bytes each).

</details>

<details>
<summary>2. Why does `Runnable_t` include a `first_delay` field?</summary>

If multiple runnables share compatible periods (e.g., 5 ms and 10 ms) and all start at `t = 0`, they all fire on the same ticks (`0, 10, 20 ms`), creating high CPU load spikes (e.g., 80%). `first_delay` offsets their start ticks so they execute on different ticks and keep peak CPU utilization low.

</details>

<details>
<summary>3. How does the `SwitchRunnable` debounce algorithm filter out mechanical bounce?</summary>

It reads the pin every ~5 ms and increments `counter[i]` only when `curr[i] == prev[i]`, resetting `counter[i]` to `0` on any change. Only when `counter[i]` reaches `5` (5 consecutive identical readings = ~25 ms stable) does it update `state[i]`.

</details>

---

## Interview questions

<details>
<summary>1. What is the V-Model? What is Static Analysis?</summary>

- **V-Model**: A disciplined software/systems development lifecycle (standard in automotive) where every specification/design stage on the left side (**Customer Reqs → High-Level/ASIL → SRS/HRS → HSI/Architecture/CDD**) pairs directly with a corresponding verification/testing stage on the right side (**Unit → Integration → System → Acceptance testing**).
- **Static Analysis**: Automated inspection of source code **without running it** to uncover potential runtime bugs (unchecked `NULL` pointers, uninitialized reads, memory/array bounds errors) and enforce safety coding standards like **MISRA-C** (using tools such as Klocwork and CPPCheck).

</details>

<details>
<summary>2. How do you convert a blocking driver (like a Character LCD) into a non-blocking driver in a bare-metal system?</summary>

Replace blocking waits with a **Finite State Machine (FSM)** executed inside a periodic **Runnable** (e.g., every 2 ms). Split multi-step hardware sequences (such as pulsing `En` HIGH then LOW, or writing one character at a time) into discrete states, store the pending request buffer in module-private `static` variables, return immediately from the public API, and invoke a registered **callback** when the FSM reaches the completion state.

</details>

<details>
<summary>3. Compare the three ways of measuring a runnable's execution time in embedded projects.</summary>

1. **GPIO + Oscilloscope**: Toggle a pin HIGH at start and LOW at end — cheap, simple, and accurate (pulse width = execution time, period = cyclic time), requiring one spare pin.
2. **Hardware Trace Debugger (Lauterbach, UDE, iSystem)**: Picosecond resolution and completely **non-intrusive**, but expensive.
3. **Software Timer Driver**: Uses a timer in code — **intrusive** (alters timing/code size) and generally avoided in production automotive work.

</details>

<details>
<summary>4. What is the difference between a Runnable in a cyclic scheduler and a Task in an RTOS?</summary>

A **Runnable** is a short function with **no `while (1)` loop** that executes one step and returns control to the scheduler (cooperative, shares a single stack). An **RTOS Task** typically runs an infinite `while (1)` loop, owns its own private stack, and can be preempted or blocked on semaphores/queues by the kernel.

</details>

---

## Related

- [Section 05 Index](README.md)
- [02 - Layered Architecture: MCAL, HAL & AUTOSAR](02-Layered-Architecture-MCAL-HAL-AUTOSAR.md)
- [05 - Callbacks, Async, AAPCS & EXC_RETURN](05-Callbacks-Async-AAPCS-and-EXC_RETURN.md)
- [06 - Interrupts, NVIC & SysTick Timer](06-Interrupts-NVIC-and-SysTick-Timer.md)
