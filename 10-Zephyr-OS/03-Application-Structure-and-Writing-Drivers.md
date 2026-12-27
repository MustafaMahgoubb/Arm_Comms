---
tags: [embedded, embedded/zephyr, drivers, cmake, west, devicetree]
aliases: [Zephyr Application Structure, Writing Zephyr Drivers, DT_INST_FOREACH_STATUS_OKAY, DEVICE_DT_INST_DEFINE, west build]
course: "10 - Zephyr OS"
source: "Embedded_OS_FreeRTOS_ARM_Notes.pdf — Part 2, Topics 4–5"
---

# Application Structure & Writing Drivers

> [!TIP]
> **TL;DR**: A Zephyr application needs `CMakeLists.txt`, `prj.conf`, `src/main.c`, and an optional `.overlay`, built with `west build`. Every built-in driver exposes a `*_dt_spec` helper struct. When writing your own custom driver/module, you provide `zephyr/module.yaml`, `Kconfig`, `CMakeLists.txt`, a `.yaml` binding, and a `.c` driver that separates `const` **Config** from mutable **Data** and instantiates every `status = "okay"` DT node via `DT_DRV_COMPAT`, `DT_INST_FOREACH_STATUS_OKAY`, and `DEVICE_DT_INST_DEFINE`.

| Layer / File | Purpose |
|---|---|
| **App `CMakeLists.txt`** | Pulls in optional `ZEPHYR_EXTRA_MODULES`, calls `find_package(Zephyr)`, registers `src/main.c` |
| **App `prj.conf`** | Mandatory project Kconfig (e.g., `CONFIG_PWM=y`, `CONFIG_POWER_SWITCH=y`) |
| **Driver `config` struct** | Immutable hardware settings read from Device Tree (pins, delays) |
| **Driver `data` struct** | Mutable runtime state per device instance |
| **Driver `API` struct** | Function-pointer vtable hiding internal implementation details from the user |

**Contents**
1. Application Project Structure & `west build`
2. Using a Built-In Driver: PWM Example & Discovering APIs
3. Kernel Timers & Threads in Application Code
4. Writing a Custom Zephyr Driver / Out-of-Tree Module
5. Config vs. Data, Device Registration & Init Levels

---

## Part 1: Application Project Structure & `west build`

A standard Zephyr application has the following directory layout:

```
my_app/
├── CMakeLists.txt      # cmake_minimum_required(VERSION 3.20.0)
│                       # set(ZEPHYR_EXTRA_MODULES <path>)   (optional external modules)
│                       # find_package(Zephyr)
│                       # project(my_app)
│                       # target_sources(app PRIVATE src/main.c)
├── prj.conf            # mandatory: Kconfig for the project (CONFIG_PWM=y ...)
├── app.overlay         # or boards/<board>.overlay
├── src/
│   └── main.c
└── include/
    └── *.h
```

A minimal `CMakeLists.txt` looks like this:

```cmake
cmake_minimum_required(VERSION 3.20.0)

# Optional: register out-of-tree driver/module directories
set(ZEPHYR_EXTRA_MODULES ${CMAKE_CURRENT_SOURCE_DIR}/modules/power_switch)

find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(my_app)

target_sources(app PRIVATE src/main.c)
```

You build and flash the project using **`west`** (Zephyr's meta-tool wrapping CMake/Ninja and flashers):

```bash
west build -b blackpill_f401cc
west flash
```

---

## Part 2: Using a Built-In Driver: PWM Example & Discovering APIs

### PWM Overlay + Application Code

First, declare the PWM node (and its alias) in `app.overlay`, and enable `CONFIG_PWM=y` in `prj.conf`:

```dts
/* app.overlay */
/ {
    aliases {
        my_pwm = &my_led;
    };

    pwm_leds {
        compatible = "pwm-leds";
        my_led: myled {
            pwms = <&pwm4 1 PWM_MSEC(20)>;
        };
    };
};
```

Then consume it in `src/main.c` using the driver's `*_dt_spec` helper:

```c
/* src/main.c */
#include <zephyr/kernel.h>
#include <zephyr/drivers/pwm.h>

#define MY_PWM DT_ALIAS(my_pwm) /* alias from overlay */

const struct pwm_dt_spec my_pwm_led = PWM_DT_SPEC_GET(MY_PWM);

int main(void)
{
    if (!pwm_is_ready_dt(&my_pwm_led)) {
        return 0;
    }

    /* Period = 20 ms, Pulse = 10 ms → 50% duty cycle */
    pwm_set_dt(&my_pwm_led, PWM_MSEC(20), PWM_MSEC(10));
    return 0;
}
```

### How to Discover Any Driver's API in Zephyr

Whenever you need to use a new Zephyr peripheral driver, follow this 3-step checklist from the notes:

1. **Search for `<driver>_dt_spec`** (e.g., `pwm_dt_spec`, `gpio_dt_spec`) — **every Zephyr driver** provides a `*_dt_spec` structure and matching `*_DT_SPEC_GET` / `*_dt` functions.
2. **Search for the peripheral name** (e.g., `"pwm"`) inside the **SoC `.dtsi` / board `.dts`** file to see the node labels and cell format (`&pwm4`, channel index, period, flags).
3. **Check `dt-bindings/<subsystem>.h`** (e.g., `dt-bindings/pwm/pwm.h` or `dt-bindings/pwm.h`) for macros like `PWM_MSEC(...)` and polarity flags.

---

## Part 3: Kernel Timers & Threads in Application Code

### Timers

Define the timer statically **outside `main()`**, then start it with an initial delay and a repeating period:

```c
/* Timer (defined outside main) */
K_TIMER_DEFINE(my_timer, handler_fn, NULL);

/* Inside main() or a thread: initial duration = 1 s, period = 1 s */
k_timer_start(&my_timer, K_SECONDS(1), K_SECONDS(1));
```

### Threads

Allocate a thread stack and `struct k_thread` control block, then spawn the thread with `k_thread_create`:

```c
/* Thread */
K_THREAD_STACK_DEFINE(my_stack, 256);
struct k_thread my_thread;

k_tid_t id = k_thread_create(
    &my_thread,
    my_stack,
    K_THREAD_STACK_SIZEOF(my_stack),
    fn,
    arg1, arg2, arg3,
    /* prio    */ 5,
    /* options */ 0,
    K_NO_WAIT
);
```

---

## Part 4: Writing a Custom Zephyr Driver / Out-of-Tree Module

Zephyr's device model automatically turns every enabled Device Tree node matching your driver into a registered `struct device` instance:

```
  ┌─────────────────────────┐     ┌───────────────────────┐     ┌─────────────────────────┐
  │      overlay node       │     │     DT_DRV_COMPAT     │     │     FOREACH_OKAY        │
  │                         │────►│                       │────►│                         │
  │ my_switch: pswitch {    │     │ vendor_power_switch   │     │ DT_INST_FOREACH_        │
  │   compatible =          │     │ = the compatible      │     │ STATUS_OKAY(inst):      │
  │     "vendor,power-switch"     │   string of driver    │     │ once per "okay" node    │
  │   gpio-ctrl = <..>;     │     └───────────────────────┘     └────────────┬────────────┘
  │ };                      │                                                │
  └─────────────────────────┘                                                ▼
  ┌─────────────────────────┐                                   ┌─────────────────────────┐
  │      struct device      │                                   │  DEVICE_DT_INST_DEFINE  │
  │                         │◄──────────────────────────────────┤                         │
  │ registered by kernel;   │                                   │ config##inst            │
  │ user gets it with       │                                   │ data##inst              │
  │ DEVICE_DT_GET(..)       │                                   │ init_fn + API struct    │
  └─────────────────────────┘                                   └─────────────────────────┘

  Kernel boot: init PRE-modules → read each okay node → create struct device per instance
               → init POST-modules → main()
```

### Step 1: Module File Structure

```
modules/power_switch/
├── zephyr/
│   └── module.yaml                     # name, build: cmake: . ; kconfig: Kconfig
├── Kconfig                             # CONFIG_POWER_SWITCH bool, depends on GPIO
├── CMakeLists.txt                      # if(CONFIG_POWER_SWITCH) zephyr_library() ... endif()
├── power_switch.c / power_switch.h
└── dts/
    └── bindings/
        └── iti,power-switch.yaml
```

### Step 2: The Binding (`.yaml`)

```yaml
description: "Power switch"
compatible: "iti,power-switch"   # lowercase letters, dashes only, no underscores

properties:
  gpio-ctrl:
    type: phandle-array
    required: true
  start-delay:
    type: int
```

### Step 3: The Overlay (Device Instance)

```dts
my_switch: pswitch {
    compatible = "iti,power-switch";
    gpio-ctrl = <&gpioa 3 0>;
    start-delay = <10>;
};
```

### Step 4: The Driver Implementation (`power_switch.c`)

```c
#define DT_DRV_COMPAT iti_power_switch /* matches "iti,power-switch" */

/* Constant hardware settings (populated from Device Tree) */
typedef struct {
    struct gpio_dt_spec gpio_ctrl;
    int start_delay;
} power_switch_config_t;

/* Mutable runtime state */
typedef struct {
    int state;
} power_switch_data_t;

/* Driver API vtable */
typedef struct {
    int (*set)(const struct device *dev, uint32_t state);
    int (*get)(const struct device *dev, uint32_t *state);
} power_switch_API_t;

/* Internal implementations — static/hidden from user so they can change freely */
static int init_fn(const struct device *dev)
{
    /* initialize GPIO / hardware using dev->config and dev->data */
    return 0;
}

static int set_impl(const struct device *dev, uint32_t s)
{
    /* real work */
    return 0;
}

static int get_impl(const struct device *dev, uint32_t *s)
{
    return 0;
}

/* Public API wrapper */
int power_switch_set(const struct device *dev, uint32_t s)
{
    const power_switch_API_t *api = dev->api;
    return api->set(dev, s);
}

/* Instantiation macro — expanded once per DT node with status = "okay" */
#define POWER_SWITCH_DEF(inst)                                                \
    static power_switch_data_t data##inst;                                    \
    static const power_switch_config_t cfg##inst = {                          \
        .gpio_ctrl   = GPIO_DT_SPEC_INST_GET(inst, gpio_ctrl),                \
        .start_delay = DT_INST_PROP_OR(inst, start_delay, 0),                 \
    };                                                                        \
    static const power_switch_API_t api##inst = {                             \
        .set = set_impl,                                                      \
        .get = get_impl,                                                      \
    };                                                                        \
    DEVICE_DT_INST_DEFINE(inst, init_fn, NULL, &data##inst, &cfg##inst,       \
                          POST_KERNEL, CONFIG_KERNEL_INIT_PRIORITY_DEVICE,    \
                          &api##inst);

DT_INST_FOREACH_STATUS_OKAY(POWER_SWITCH_DEF) /* run for every node with status="okay" */
```

> [!IMPORTANT]
> **Correction / Clarification on the Notes**: The lecture notes write the macro names as `DT_FOREACH_STATUS_OKAY` and `DEVICE_DT_DEFINE`. In actual Zephyr driver code that defines `DT_DRV_COMPAT`, you use the **instance-indexed (`INST`)** variants: **`DT_INST_FOREACH_STATUS_OKAY`** and **`DEVICE_DT_INST_DEFINE`**. The underlying mechanism is the same.

> [!WARNING]
> **Watch Out — `compatible` String Conversion**: In YAML bindings and `.overlay`/`.dts` files, `compatible` uses lowercase letters, a comma, and hyphens: **`"iti,power-switch"`** (no underscores). In C (`DT_DRV_COMPAT`), both the **comma (`,`) and hyphen (`-`) are converted to underscores (`_`)**: **`iti_power_switch`**.

---

## Part 5: Config vs. Data, Device Registration & Init Levels

Understanding why Zephyr splits every driver into these pieces makes the whole device model click:

- **`Config` (`const power_switch_config_t`)**: Constant, read-only settings derived from the Device Tree (pin spec, `start_delay`). Because it is `const`, the linker can place it in **Flash**, saving SRAM.
- **`Data` (`power_switch_data_t`)**: Mutable runtime state (e.g., current switch `state`, locks, counters) stored in **SRAM** — one independent copy per instance (`data0`, `data1`, …).
- **`DT_INST_FOREACH_STATUS_OKAY(POWER_SWITCH_DEF)`**: Expands `POWER_SWITCH_DEF(0)`, `POWER_SWITCH_DEF(1)`, … for every DT node matching `DT_DRV_COMPAT` whose status is `"okay"`. Adding a second power switch in `app.overlay` automatically creates a second independent driver instance with zero C code changes.
- **`DEVICE_DT_INST_DEFINE(...)`**: Creates and registers a `struct device` entry in the kernel's device table containing:
  - `init_fn` (called automatically during boot)
  - Power-management callback (`NULL` if unused)
  - `&data##inst` and `&cfg##inst`
  - **Init level** and **priority** (e.g., `POST_KERNEL`, `CONFIG_KERNEL_INIT_PRIORITY_DEVICE`)
  - `&api##inst` (public function-pointer vtable)
  - The user retrieves the handle via `DEVICE_DT_GET(...)` and never needs to know internal struct layouts.

### Driver Init Levels

| Init Level | When It Runs | Typical Use |
|---|---|---|
| **`PRE_KERNEL_1`** | Very early boot, before kernel services | Clocks, interrupt controllers, low-level SoC setup |
| **`PRE_KERNEL_2`** | After `PRE_KERNEL_1`, still before kernel services | Bus/GPIO controllers needed by higher-level drivers |
| **`POST_KERNEL`** | After kernel initialization, before `main()` | Most application drivers (sensors, `power_switch`, drivers needing threads/timers/GPIO) |
| **`APPLICATION`** | After `POST_KERNEL`, just before `main()` | High-level application subsystems |

Within each level, smaller numeric priority values (such as `CONFIG_KERNEL_INIT_PRIORITY_DEVICE`) initialize earlier.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `#define DT_DRV_COMPAT iti,power-switch` or `iti-power-switch` in C | Always replace commas and hyphens with underscores: `#define DT_DRV_COMPAT iti_power_switch`. |
| Using underscores in the YAML `compatible` string (`"iti,power_switch"`) | Keep `compatible` strictly **lowercase with hyphens only** (`"iti,power-switch"`). |
| Mixing up `DT_FOREACH_STATUS_OKAY` / `DEVICE_DT_DEFINE` with the `INST` macros | When using `DT_DRV_COMPAT`, use **`DT_INST_FOREACH_STATUS_OKAY`** and **`DEVICE_DT_INST_DEFINE`**. |
| Calling `K_TIMER_DEFINE` inside `main()` | Static kernel object macros (`K_TIMER_DEFINE`, `K_THREAD_STACK_DEFINE`) belong at **file scope** (outside `main()`). |
| Calling `pwm_set_dt` without checking `pwm_is_ready_dt` | Always check `*_is_ready_dt()` first to confirm the driver's `init_fn` succeeded during boot. |

---

## Summary

- A Zephyr app combines **`CMakeLists.txt`**, **`prj.conf`**, **`app.overlay`** (or `boards/<board>.overlay`), and **`src/main.c`**, built via **`west build`**.
- Built-in drivers expose **`*_dt_spec`** structs (e.g., `pwm_dt_spec` via `PWM_DT_SPEC_GET(DT_ALIAS(...))`), and kernel primitives like timers (`K_TIMER_DEFINE`) and threads (`k_thread_create`) are straightforward to declare.
- A custom out-of-tree driver/module contains `zephyr/module.yaml`, `Kconfig`, `CMakeLists.txt`, `dts/bindings/<vendor>,<name>.yaml`, and `.c`/`.h`.
- Drivers separate `const` **Config** (DT settings in Flash) from mutable **Data** (runtime state in RAM), hide implementation behind a `const` **API** struct, and register one `struct device` per `"okay"` node via **`DT_INST_FOREACH_STATUS_OKAY`** + **`DEVICE_DT_INST_DEFINE`**.

---

## Check yourself

<details>
<summary>1. What are the 3 steps to quickly find the API for any built-in Zephyr driver (such as PWM)?</summary>

1. Search for **`<driver>_dt_spec`** (e.g., `pwm_dt_spec`) — every Zephyr driver follows the `*_dt_spec` pattern.
2. Search for the peripheral name (e.g., `"pwm"`) in the **SoC/board `.dts`** file to see node names and cell formats.
3. Inspect **`dt-bindings/<driver>.h`** (e.g., `dt-bindings/pwm.h`) for helper macros and flags.

</details>

<details>
<summary>2. How does a YAML `compatible` string like `"iti,power-switch"` translate into `DT_DRV_COMPAT` in C?</summary>

Both the comma (`,`) and hyphen (`-`) become underscores (`_`), so `"iti,power-switch"` becomes:
`#define DT_DRV_COMPAT iti_power_switch`.

</details>

<details>
<summary>3. Why does Zephyr separate a driver's `config` struct from its `data` struct?</summary>

**`config`** holds constant hardware configuration read from the Device Tree (like pin specs and delays) and is marked `const` so it can live in **Flash**. **`data`** holds mutable runtime state (like the current switch state) that must live in **SRAM**, with one copy per device instance.

</details>

---

## Interview questions

<details>
<summary>1. How does Zephyr instantiate multiple instances of the same driver without duplicating C code?</summary>

The driver defines `DT_DRV_COMPAT` and wraps its per-instance `data##inst`, `cfg##inst`, `api##inst`, and `DEVICE_DT_INST_DEFINE(...)` inside a macro (e.g., `POWER_SWITCH_DEF(inst)`). Calling **`DT_INST_FOREACH_STATUS_OKAY(POWER_SWITCH_DEF)`** causes the preprocessor to stamp out one complete, independent `struct device` instance for every Device Tree node with that `compatible` string and `status = "okay"`.

</details>

<details>
<summary>2. Why does a Zephyr driver expose a `const` API struct of function pointers instead of letting callers invoke `set_impl` directly?</summary>

Routing calls through `dev->api` decouples the public interface from the underlying implementation (`static` functions like `set_impl` and `get_impl`). Multiple hardware backends can implement the exact same API contract, and internal driver details can change freely without breaking application code.

</details>

<details>
<summary>3. What is the difference between `PRE_KERNEL_1`/`PRE_KERNEL_2` and `POST_KERNEL` driver init levels?</summary>

`PRE_KERNEL_1` and `PRE_KERNEL_2` run early during boot **before** the kernel scheduler and kernel services are active — used for low-level peripherals like clocks, interrupt controllers, and base GPIO/bus drivers. `POST_KERNEL` runs **after** the kernel is initialized (and before `main()`), which is where most device drivers (like `power_switch`) initialize because they depend on lower-level drivers or kernel primitives.

</details>

<details>
<summary>4. What files are required to package a custom driver as an external Zephyr module?</summary>

Five key pieces:
1. **`zephyr/module.yaml`** (tells Zephyr where the module's `CMakeLists.txt` and `Kconfig` live)
2. **`Kconfig`** (defines `CONFIG_<DRIVER>` and its dependencies)
3. **`CMakeLists.txt`** (conditionally compiles the driver with `zephyr_library()` when enabled)
4. **`dts/bindings/<vendor>,<name>.yaml`** (defines the DT schema and `compatible` string)
5. **`.c` / `.h` driver files** (implement config, data, API, `init_fn`, and `DT_INST_FOREACH_STATUS_OKAY`).

</details>

---

## Related

- [Section 10 Index](README.md)
- [01 - Zephyr Overview, FreeRTOS Comparison & Kernel Services](01-Zephyr-Overview-vs-FreeRTOS-and-Kernel-Services.md)
- [02 - Kconfig, Device Tree & Overlays](02-Kconfig-Device-Tree-and-Overlays.md)
- [04 - Build & Boot Story and HIL Test Bench](04-Build-Boot-Story-and-HIL-Test-Bench.md)
- [04 · Toolchain, Configuration & Driver Structure](../04-Driver-Development-and-RCC-Driver/01-Toolchain-Configuration-and-Driver-Structure.md)
