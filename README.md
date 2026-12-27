# Arm_Comms

My English reference notes for **ARM Cortex-M4 (STM32F401)**, **Embedded Communication Protocols**, **Automotive Networks**, **FreeRTOS**, and **Zephyr OS**, organized from study guides based on Eng. Ahmed Kishk's lectures.

Every note explains **how the hardware and software work underneath** (registers, buses, memory maps, pipelines, timing), uses text diagrams that render identically on GitHub and Obsidian, and ends with self-check quizzes and interview questions.

## Sections

| # | Section | Status |
|---|---|---|
| 01 | [Embedded Systems Fundamentals](01-Embedded-Systems-Fundamentals/README.md) | ✅ 4 notes |
| 02 | [ARM Cortex-M4 Architecture](02-ARM-Cortex-M4-Architecture/README.md) | ✅ 6 notes |
| 03 | [RCC & Clock System](03-RCC-and-Clock-System/README.md) | ✅ 3 notes |
| 04 | [Driver Development & RCC Driver](04-Driver-Development-and-RCC-Driver/README.md) | ✅ 4 notes |
| 05 | [Cortex-M GPIO, Memory, Startup & Interrupts](05-Cortex-M-GPIO-Memory-Startup-and-Interrupts/README.md) | ✅ 7 notes |
| 06 | [Communication Protocols & DMA](06-Communication-Protocols-and-DMA/README.md) | ✅ 5 notes |
| 07 | [Automotive Networks, ADC & Exceptions](07-Automotive-Networks-ADC-and-Exceptions/README.md) | ✅ 6 notes |
| 08 | [FlexRay & Infineon TriCore (AURIX)](08-FlexRay-and-Infineon-TriCore/README.md) | ✅ 2 notes |
| 09 | [OS, RTOS & FreeRTOS](09-OS-RTOS-and-FreeRTOS/README.md) | ✅ 7 notes |
| 10 | [Zephyr OS](10-Zephyr-OS/README.md) | ✅ 4 notes |
| 11 | [Interview Questions](11-Interview-Questions/README.md) | ✅ 4 notes (100 Q&As) |
| 12 | [Reference Appendices](12-Reference-Appendices/README.md) | ✅ 3 notes |

## How each note is organized

1. **TL;DR**: the whole topic in a few lines, plus a quick comparison table where useful
2. **Contents**: the parts of the note
3. **Parts**: concept → diagram / example → underlying hardware mechanics → rules
4. **Pitfalls** and **Summary**
5. **Check yourself**: short quizzes (answers folded)
6. **Interview questions**: interview-ready Q&A (answers folded)
7. **Related**: links to connected notes

Folded sections (▶) hold answers, quick revisions, and topic maps so the core reads cleanly top to bottom.

Callout boxes follow GitHub and Obsidian syntax:
- **Note**: extra context and background details
- **Important**: corrections or clarifications on the original lecture notes
- **Warning**: common pitfalls and watch-outs
- **Tip**: key takeaways and TL;DRs

## Using it in Obsidian

1. Clone the repo.
2. In Obsidian: **Open folder as vault** → select the `Arm_Comms` folder.
3. Start from this file or a section's `README.md`. Graph view shows how topics connect.

Links are standard relative Markdown links, so they work identically on GitHub and in Obsidian. The included `.obsidian/app.json` keeps new links in the same format.
