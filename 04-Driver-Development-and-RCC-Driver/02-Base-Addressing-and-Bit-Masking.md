---
tags: [embedded, embedded/drivers, stm32, registers, bitmasking, c]
aliases: [Base Addressing, Bit Masking, Mask Insertion, Verify Mask, volatile, RCC_Reg_t]
course: "04 - Driver Development & RCC Driver"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 4, Topics 30–31"
---

# Base Addressing & Bit Masking

> [!TIP]
> **TL;DR**: Hardware registers live in `rcc_prv.h` and are accessed from C via `#define` pointers, a **`volatile` `struct` overlay** (CMSIS standard, preserving every `RESERVED` gap), or `union` bit-fields (less portable). Modifying multi-bit register fields safely requires **clear-then-insert mask insertion** (`FIELD_SET`), and passing bit-position enums lets a **verify mask** (`~(VALID_BITS)`) reject invalid caller arguments in one instruction.

**Contents**
1. Base Addressing — Three Ways to Access Registers from C
2. Fundamental Bit Masking Operations
3. Mask Insertion (`FIELD_SET`)
4. The Verify Mask Pattern

---

## Part 1: Base Addressing — Three Ways to Access Registers from C

From the Reference Manual you obtain each peripheral's **base address** and every register's **offset**. Inside `rcc_prv.h`, there are **3 ways** to map those registers in C:

### Method 1 — `#define` per Register

```c
#define RCC_BASE      0x40023800UL
#define RCC_CR        (*(volatile uint32_t *)(RCC_BASE + 0x00))
#define RCC_PLLCFGR   (*(volatile uint32_t *)(RCC_BASE + 0x04))
#define RCC_CFGR      (*(volatile uint32_t *)(RCC_BASE + 0x08))

RCC_CR |= (1u << 16);   // HSEON = 1
```

Casting `(volatile uint32_t *)` turns the numeric address into a pointer, and the outer `*` dereferences it — making `RCC_CR` behave like a C variable pinned to that exact hardware address.

### Method 2 — `struct` Overlay (Most Common — CMSIS Style)

```c
typedef struct {
    volatile uint32_t CR;            /* 0x00 */
    volatile uint32_t PLLCFGR;       /* 0x04 */
    volatile uint32_t CFGR;          /* 0x08 */
    volatile uint32_t CIR;           /* 0x0C */
    volatile uint32_t AHB1RSTR;      /* 0x10 */
    volatile uint32_t AHB2RSTR;      /* 0x14 */
    uint32_t          RESERVED0[2];  /* 0x18 - 0x1C : gap -> MUST keep it */
    volatile uint32_t APB1RSTR;      /* 0x20 */
    volatile uint32_t APB2RSTR;      /* 0x24 */
    uint32_t          RESERVED1[2];  /* 0x28 - 0x2C */
    volatile uint32_t AHB1ENR;       /* 0x30 */
    volatile uint32_t AHB2ENR;       /* 0x34 */
    uint32_t          RESERVED2[2];  /* 0x38 - 0x3C */
    volatile uint32_t APB1ENR;       /* 0x40 */
    volatile uint32_t APB2ENR;       /* 0x44 */
} RCC_Reg_t;

#define RCC   ((RCC_Reg_t *)RCC_BASE)   /* pointer to the struct at the base address */

RCC->CR = value;                        /* member offset = register offset */
```

- **Member order = register order in memory**; each `uint32_t` advances the offset by **4 bytes**.
- **`RESERVED` padding is mandatory** wherever there is an unused address gap between registers — omitting a gap shifts every subsequent member to the wrong hardware address.

> [!IMPORTANT]
> **Correction to original lecture notes**:
> The `struct` example in the original lecture notes (`CR`, `Cfg`, `reserved[2]`, `pll_cfg` at offsets `0x00, 0x04, 0x0C`) was illustrative only. The actual STM32F401 register order in RM0368 is **`CR = 0x00`, `PLLCFGR = 0x04`, `CFGR = 0x08`** — matching the `struct` above.

> [!WARNING]
> **`volatile` is mandatory!**
> Without `volatile`, an optimizing compiler assumes memory cannot change behind its back and hoists the register read out of a polling loop — turning `while (!(RCC->CR & HSIRDY));` into an **infinite loop** under `-O2`. `volatile` tells the compiler: *"Hardware can change this value at any time; reload it from memory on every access."*

### Method 3 — `union` + Bit-Fields

```c
typedef union {
    uint32_t reg;              /* access the whole register */
    struct {
        uint32_t SW    : 2;    /* bits 1:0 */
        uint32_t SWS   : 2;    /* bits 3:2 */
        uint32_t HPRE  : 4;    /* bits 7:4 */
        uint32_t       : 2;    /* bits 9:8 -> 2 bits reserved */
        uint32_t PPRE1 : 3;    /* bits 12:10 */
        uint32_t PPRE2 : 3;    /* bits 15:13 */
        uint32_t       : 16;   /* rest */
    } bits;
} RCC_CFGR_t;

((volatile RCC_CFGR_t *)&RCC->CFGR)->bits.SW = 2;   /* select PLL */
```

- The number after `:` is the **bit width** of that field.
- **Pros**: Very readable.
- **Cons**: Bit-field ordering and packing are **implementation-defined in the C standard** (compiler-dependent), and every field assignment performs a separate **read-modify-write**. For these reasons, most production firmware uses **bit masks** instead.

> [!IMPORTANT]
> **Correction to original lecture notes**:
> The original notes placed `SW` and `SWS` inside a bit-field type named `RCC_register_CR_t`. On STM32F401, `SW` and `SWS` belong to **`RCC_CFGR`**, not `RCC_CR`.

---

## Part 2: Fundamental Bit Masking Operations

| Operation | C Code | When Used |
|---|---|---|
| **Set bit `n`** | `REG |= (1u << n);` | Enable a feature / turn ON |
| **Clear bit `n`** | `REG &= ~(1u << n);` | Disable a feature / turn OFF |
| **Toggle bit `n`** | `REG ^= (1u << n);` | Invert a bit (e.g., LED blink) |
| **Read bit `n`** | `(REG >> n) & 1u` | Read a status flag (`0` or `1`) |
| **Check mask** | `if (REG & MASK)` | Test whether any bit in `MASK` is `1` |

---

## Part 3: Mask Insertion (`FIELD_SET`)

When writing a multi-bit value into a register field without corrupting neighboring bits, always perform a **two-step clear-then-insert**:

```
  31       26   24                                  0
 ┌────────┬───────┬──────────────────────────────────┐
 │        │ field │                                  │
 └────────┴───────┴──────────────────────────────────┘
   ① clear:  REG &= ~(0b111 << 24)       → bits 26:24 = 000, others unchanged
   ② insert: REG |=  (val & 0b111) << 24 → put the new value in place
```

```c
/* Register = (Register & ~(mask << pos)) | ((value & mask) << pos)
 *                        ^ clear the field only      ^ put the new value (trimmed to its size) */

#define FIELD_SET(REG, MASK, POS, VAL) \
    ((REG) = ((REG) & ~((MASK) << (POS))) | (((VAL) & (MASK)) << (POS)))

FIELD_SET(RCC->PLLCFGR, 0x3Fu,  0,   8);   /* PLLM = 8   (6 bits @ 0)  */
FIELD_SET(RCC->PLLCFGR, 0x1FFu, 6, 168);   /* PLLN = 168 (9 bits @ 6)  */
FIELD_SET(RCC->PLLCFGR, 0x3u,  16,   1);   /* PLLP = /4  (01 @ 16)     */
FIELD_SET(RCC->PLLCFGR, 0xFu,  24,   7);   /* PLLQ = 7   (4 bits @ 24) */
```

- **`MASK`** encodes the **field width** in bits: `0b111` (`0x7`) → 3 bits, `0xF` → 4 bits, `0x3F` → 6 bits, `0x1FF` → 9 bits.
- **`POS`** is the **starting bit index** (LSB of the field).
- **`(VAL) & (MASK)`** trims `VAL` so an oversized value can never spill over into adjacent register fields.

> [!NOTE]
> **Tip — Single-Write Local Copy**:
> Instead of running four separate `FIELD_SET` read-modify-writes directly on `RCC->PLLCFGR`, **read the register into a local `uint32_t` variable, modify all fields locally, and write it back once**. It is faster and ensures the hardware never observes invalid intermediate values.

---

## Part 4: The Verify Mask Pattern

**Idea**: Set each `enum` constant equal to its actual **bit mask** in the register, and define a **verify mask** covering all *forbidden* bits (`~(all allowed bits)`). If the caller passes any foreign bit (or `0`), reject it immediately:

```c
#define RCC_CR_HSION   (1u << 0)
#define RCC_CR_HSEON   (1u << 16)
#define RCC_CR_PLLON   (1u << 24)

typedef enum {
    RCC_HSI = RCC_CR_HSION,
    RCC_HSE = RCC_CR_HSEON,
    RCC_PLL = RCC_CR_PLLON
} RCC_Clk_t;

#define RCC_CLK_VERIFY_MASK   (~(RCC_CR_HSION | RCC_CR_HSEON | RCC_CR_PLLON))  /* bits that must be 0 */

RCC_enuErrorStatus_t RCC_CtrlClk(uint32_t clk, RCC_State_t state)
{
    if ((clk == 0) || (clk & RCC_CLK_VERIFY_MASK)) {
        return RCC_enuWrongClk;   /* foreign bit */
    }

    if (state == RCC_ENABLE) {
        RCC->CR |= clk;
    } else {
        RCC->CR &= ~clk;
    }
    return RCC_enuOk;
}

/* Bonus: user may enable several clocks at once -> RCC_CtrlClk(RCC_HSI | RCC_HSE, RCC_ENABLE); */
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Omitting `volatile` on register pointers or struct members | Always qualify hardware register definitions as `volatile uint32_t` so the compiler never caches or removes polling reads. |
| Missing a `RESERVED` array in a register `struct` | Compare every member offset against RM0368 (`offsetof(RCC_Reg_t, AHB1ENR) == 0x30`) or use `_Static_assert`. |
| Inserting a field with `REG |= (val << pos)` without clearing first | Existing `1` bits in the field stay `1`! Always clear with `&( ~(mask << pos) )` first. |
| Using `1 << 31` (signed `int`) instead of `1u << 31` (unsigned) | Left-shifting `1` into the sign bit of a 32-bit signed `int` is **undefined behavior** in C. Always use `1u`. |

---

## Summary

- **Register mapping**: `#define` pointers, **`volatile` `struct` overlay** (most common; preserve `RESERVED` gaps), or `union` + bit-fields (compiler-dependent).
- **`volatile`** is mandatory for all MMIO registers to prevent compiler optimization bugs in status-flag loops.
- **Mask insertion**: `REG = (REG & ~(MASK << POS)) | ((VAL & MASK) << POS)` — prefer modifying a local copy and writing back once.
- **Verify mask**: `~(ALLOWED_BITS)` validates bitmask parameters in O(1) and lets callers combine flags with `|`.

---

## Check yourself

<details>
<summary>1. Why does `while (!(RCC->CR & HSIRDY));` hang forever under `-O2` if `CR` is not declared `volatile`?</summary>

Without `volatile`, the compiler sees that nothing inside the loop modifies `RCC->CR`, so it loads `RCC->CR` **once** into a CPU register before the loop and tests that stale register value forever.

</details>

<details>
<summary>2. Why do we write `((VAL) & (MASK)) << (POS)` instead of just `(VAL) << (POS)` in `FIELD_SET`?</summary>

Anding `VAL` with `MASK` clamps `VAL` to the field's exact bit width so an out-of-range value can never bleed into and corrupt neighboring bits in the register.

</details>

<details>
<summary>3. How does `RCC_CLK_VERIFY_MASK` catch an invalid clock argument in `RCC_CtrlClk`?</summary>

`RCC_CLK_VERIFY_MASK` is the bitwise inverse (`~`) of all valid clock bit masks, so every *forbidden* bit is `1`. Computing `clk & RCC_CLK_VERIFY_MASK` produces a non-zero result if any disallowed bit is set; checking `clk == 0` catches the empty-mask case.

</details>

---

## Interview questions

<details>
<summary>1. Why do production embedded drivers (like CMSIS) prefer `struct` + bit-masks over `union` + C bit-fields?</summary>

The C standard leaves bit-field bit ordering (MSB-first vs. LSB-first), alignment, and access width implementation-defined across compilers and architectures. Moreover, modifying multiple bit-fields generates separate read-modify-write bus transactions, which can expose intermediate states to hardware or fail on write-only/clear-on-read registers. `volatile` `struct` + explicit shift/mask operations are 100% portable and give exact control over bus accesses.

</details>

<details>
<summary>2. Why should you read a register into a local variable, modify multiple fields, and write it back once?</summary>

1. **Atomicity / hardware safety**: Hardware never sees half-configured intermediate bit combinations.
2. **Performance**: Eliminates redundant `volatile` AHB/APB bus reads and writes (each `volatile` access cannot be merged by the compiler).

</details>

<details>
<summary>3. What happens if you forget a `RESERVED` field in `RCC_Reg_t`?</summary>

Every register declared after the missing gap shifts to a lower byte offset. Writing to `RCC->AHB1ENR` will actually write to an earlier reserved or unrelated register (like `0x28`), silently failing to enable the peripheral clock or corrupting another register.

</details>

<details>
<summary>4. Why is `1u << n` safer than `1 << n` in 32-bit embedded C?</summary>

`1` has signed type `int`. Shifting `1` into bit 31 (`1 << 31`) overflows a signed 32-bit integer, which is **undefined behavior** in C. Using the unsigned literal `1u` makes shifts up to `1u << 31` completely well-defined.

</details>

---

## Related

- [Section 04 Index](README.md)
- [01 - Toolchain, Configuration & Driver Structure](01-Toolchain-Configuration-and-Driver-Structure.md)
- [03 - RCC API & Clock Algorithms](03-RCC-API-and-Clock-Algorithms.md)
- [03 - STM32F401 RCC Registers](../03-RCC-and-Clock-System/03-STM32F401-RCC-Registers.md)
