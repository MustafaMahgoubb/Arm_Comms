---
tags: [embedded, embedded/zephyr, kconfig, devicetree, overlay, bindings]
aliases: [Kconfig, prj.conf, Device Tree, DTS, Overlay, Bindings, menuconfig, guiconfig]
course: "10 - Zephyr OS"
source: "Embedded_OS_FreeRTOS_ARM_Notes.pdf — Part 2, Topic 3"
---

# Kconfig, Device Tree & Overlays

> [!TIP]
> **TL;DR**: Zephyr separates **software feature selection** (`Kconfig` / `prj.conf`) from **hardware description** (`Device Tree .dts` + app `.overlay` + `.yaml` bindings). Everything is parsed, validated, and merged **at compile time** into generated C headers (`zephyr_generated.h` with `CONFIG_*` and `DT_*` macros), giving you Linux-style portability with zero runtime parsing overhead.

| File | Answers the Question | Edit in Your App? |
|---|---|---|
| **`Kconfig` / `prj.conf`** | *Which software modules & options are enabled?* | Yes (`prj.conf`) |
| **Board `.dts`** | *What hardware exists on this board?* | **No** (board-owned) |
| **`app.overlay`** | *How does my app customize/alias board hardware?* | Yes (optional) |
| **Binding `.yaml`** | *What properties are valid for a given DT node?* | Only for custom drivers |

**Contents**
1. The Zephyr Compile-Time Build Flow
2. The Four Configuration Roles
3. Advantages of Kconfig & Configuration Tools
4. Practical Overlay Example: LED on STM32 Black Pill

---

## Part 1: The Zephyr Compile-Time Build Flow

Just like in Linux, Zephyr merges **Kconfig**, **Device Tree**, **Overlays**, and **YAML Bindings** **at compile time** before compiling a single line of your C code:

```
  ┌─────────────────────┐   ┌─────────────────────┐   ┌─────────────────────┐
  │ prj.conf / Kconfig  │   │     Board .dts      │   │     app.overlay     │
  │   enable modules    │   │ hardware description│   │ app-specific nodes  │
  │                     │   │                     │   │     / aliases       │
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
                                    [ flash ]
```

Because all resolution happens at **compile time**, the MCU never parses `.dts` or `.yaml` text files at runtime — your C code simply reads compile-time constants (`CONFIG_*` and `DT_*` macros) from generated headers.

---

## Part 2: The Four Configuration Roles

| Item | Role | Notes |
|---|---|---|
| **`Kconfig` / `prj.conf`** | Enable or disable software modules and drivers (e.g., `CONFIG_GPIO=y`). | If you omit an option, the **board defaults** apply. All resolved options are merged into **`build/.config`**. |
| **Device Tree (`.dts`)** | Describes the **hardware of the board**: peripherals (base address, `status`, interrupts) and **pin connections**. | Belongs to the board — **do not modify it directly**. |
| **Overlay (`.overlay`)** | Customizes the Device Tree for a specific **application** (optional). | Uses the **exact same syntax** as `.dts` and **overwrites / extends** nodes from the board `.dts`. |
| **Binding (`.yaml`)** | Defines the legal shape of a DT node: its **`compatible`** string and allowed **`properties`**. | Acts like a **type definition / schema** used during build verification. |

> [!NOTE]
> **Kconfig vs. Device Tree mental model**:
> - **Device Tree** says *"what hardware is physically wired on the chip/board"* (addresses, pins, channels).
> - **Kconfig** says *"what software features and drivers should be compiled into the firmware"* (`CONFIG_GPIO=y`, `CONFIG_PWM=y`, buffer sizes, log levels).

---

## Part 3: Advantages of Kconfig & Configuration Tools

Why does Zephyr use **Kconfig** instead of a manual `#define` header like `FreeRTOSConfig.h`?

1. **Smaller firmware footprint**: You compile only the exact modules and drivers your application needs — unused code is never built or linked.
2. **Separation of user configuration from source code**: Application engineers configure behavior in `prj.conf` without touching driver `.c`/`.h` source files.
3. **Configurable driver parameters with defaults**: Driver authors can expose variables (for example, `DEBOUNCE_TIME_MS`) with default values in `Kconfig`; these automatically become `CONFIG_*` C macros in the code.

### Interactive Configuration Tools

Instead of memorizing every `CONFIG_*` symbol name, Zephyr provides two interactive Kconfig UIs:

| Tool | Interface | How It Helps |
|---|---|---|
| **`menuconfig`** | Console / terminal UI | Browse, search, and toggle Kconfig options with dependency checks right in the terminal (`west build -t menuconfig`). |
| **`guiconfig`** | Graphical UI (**Qt**) | Point-and-click tree view of all Kconfig options (`west build -t guiconfig`). |

---

## Part 4: Practical Overlay Example: LED on STM32 Black Pill

Suppose you are running on an **STM32 Black Pill** (where the onboard LED is wired to `PC13`, active-low) and want your application code to stay completely board-independent. You place an `app.overlay` in your project:

```dts
/ {
    aliases {
        myled = &led0; /* app uses the alias, not the pin */
    };

    leds {
        compatible = "gpio-leds";
        led0: led_0 {
            gpios = <&gpioc 13 GPIO_ACTIVE_LOW>;
            label = "My LED";
        };
    };
};
```

### Why `aliases` Matter

In `main.c`, your application references **`DT_ALIAS(myled)`** rather than hardcoding `"PC13"` or `GPIOC` pin 13.

- If you move the same application to another STM32 or nRF board where the LED sits on `PA5` (active-high), you **do not change a single line of `main.c`** — you only update the board's `.overlay` so `myled` points to the new node.
- This is what makes Zephyr applications genuinely **portable across boards**.

> [!NOTE]
> **Extra Info — Finding Valid Properties**: Whenever you see a node with `compatible = "gpio-leds"`, search Zephyr's bindings directory for **`gpio-leds.yaml`** to inspect every allowed property, its type, whether it is required, and official usage examples.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Editing the board's `.dts` file inside the Zephyr tree directly | Never edit board `.dts` files; put all application-specific hardware changes in **`app.overlay`** (or `boards/<board>.overlay`) so your changes survive Zephyr updates and stay portable. |
| Enabling a peripheral in `.overlay` (`status = "okay"`) but forgetting `prj.conf` | Hardware must be enabled in **both** places: Device Tree describes/enables the hardware node, and **Kconfig** (`prj.conf`, e.g., `CONFIG_GPIO=y`) compiles the driver code into the image. |
| Hardcoding pin numbers (`PC13`) in C application code | Define an **`alias`** in the overlay (e.g., `myled = &led0;`) and reference it with `DT_ALIAS(myled)` so the C code stays portable across boards. |
| Guessing property names in `.overlay` | Always check the matching **`<compatible>.yaml`** binding file (e.g., `gpio-leds.yaml`) — CMake will reject unknown or mistyped properties at build time. |

---

## Summary

- Zephyr resolves **`Kconfig` / `prj.conf`**, **Board `.dts`**, **`app.overlay`**, and **Binding `.yaml`** completely at **compile time**, outputting generated headers (`CONFIG_*` and `DT_*` macros) before compiling `zephyr.elf`.
- **`prj.conf`** enables/configures software modules (merged into `build/.config`; browsable via `menuconfig` / `guiconfig`).
- **`.dts`** describes board hardware (do not edit); **`.overlay`** overrides/extends it for your app; **`.yaml`** validates node schemas.
- Using **`aliases`** (`DT_ALIAS(myled)`) decouples application code from physical pins, making firmware portable across boards.

---

## Check yourself

<details>
<summary>1. What happens if you do not specify a Kconfig option in `prj.conf`?</summary>

Zephyr falls back to the **board's default configuration** (and the option's `default` value in `Kconfig`), and the final resolved set of symbols is merged into **`build/.config`**.

</details>

<details>
<summary>2. Why shouldn't you edit the board's `.dts` file directly, and what should you use instead?</summary>

The board `.dts` file belongs to the Zephyr repository and describes the base hardware of that board for all projects. Instead, create an **`app.overlay`** (or `boards/<board>.overlay`), which uses the exact same `.dts` syntax to override or add nodes cleanly for your specific application.

</details>

<details>
<summary>3. Where do you look to find out which properties are valid for `compatible = "gpio-leds"`?</summary>

Look in Zephyr's `dts/bindings/` tree for **`gpio-leds.yaml`**. The YAML binding acts as the node's type definition, listing all allowed properties, their types, and usage examples.

</details>

---

## Interview questions

<details>
<summary>1. What is the difference between Kconfig and Device Tree in Zephyr?</summary>

**Kconfig** (`prj.conf`) configures **software** — which subsystems, drivers, and compile-time parameters (like `CONFIG_GPIO=y` or `DEBOUNCE_TIME_MS`) are compiled into the binary. **Device Tree** (`.dts` + `.overlay`) describes **hardware** — which peripherals exist, their base addresses, pin mappings, and board-level connections. Both are parsed at compile time to generate C macros.

</details>

<details>
<summary>2. What role do `.yaml` bindings play in Zephyr's Device Tree system?</summary>

A `.yaml` binding acts as a **schema / type definition** tied to a `compatible` string. During the build, Zephyr validates every Device Tree node against its matching binding to verify that required properties are present and property types match, and uses the binding metadata to generate typed `DT_*` C macros.

</details>

<details>
<summary>3. How do Device Tree overlays and aliases improve firmware portability?</summary>

The board `.dts` describes fixed board hardware, while an **overlay** lets an application attach logical **`aliases`** (such as `myled = &led0`) to whichever physical pin/peripheral that board uses. Application C code only queries `DT_ALIAS(myled)`, so porting to a new board requires only a new overlay — zero changes to application logic.

</details>

<details>
<summary>4. Does Zephyr parse the Device Tree at runtime on the microcontroller?</summary>

**No.** Unlike desktop/embedded Linux where the kernel often parses a compiled DTB blob at boot, Zephyr parses and validates Kconfig, `.dts`, `.overlay`, and `.yaml` bindings **entirely at compile time**, emitting C macros into generated headers (`zephyr_generated.h` / `devicetree_generated.h`). This eliminates runtime parsing overhead and Flash/RAM waste on constrained MCUs.

</details>

---

## Related

- [Section 10 Index](README.md)
- [01 - Zephyr Overview, FreeRTOS Comparison & Kernel Services](01-Zephyr-Overview-vs-FreeRTOS-and-Kernel-Services.md)
- [03 - Application Structure & Writing Drivers](03-Application-Structure-and-Writing-Drivers.md)
- [04 - Build & Boot Story and HIL Test Bench](04-Build-Boot-Story-and-HIL-Test-Bench.md)
