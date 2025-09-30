# LC-3b Simulator

This project is an **LC-3b Simulator** written in C for the EE 460N course at The University of Texas at Austin.

## Overview

The LC-3b simulator emulates the microarchitecture of the LC-3b machine, including:
- Microsequencer and control store logic
- Memory cycle emulation with word and byte addressing
- Bus drivers for ALU, PC, MARMUX, SHF, MDR
- Datapath latching for MAR, MDR, IR, BEN, REG, CC, and PC

It provides functionality to load microprograms and machine language programs, run them cycle by cycle, and inspect system state.

## Features

- Load and execute LC-3b machine language programs
- Simulate memory cycles and READY signals
- Command interface for:
  - `go` — run program to completion
  - `run n` — run for *n* cycles
  - `mdump low high` — dump memory contents
  - `rdump` — dump register/bus values
  - `?` — help menu
  - `quit` — exit simulator

## File Structure

- **lc3bsim3.c** — Main simulator implementation
- **ucode** — Microprogram file (input)
- **isaprogram** — LC-3b machine language program file (input)

## Compilation

To compile the simulator:

```bash
gcc -o lc3bsim3 lc3bsim3.c
```

## Usage

```bash
./lc3bsim3 <micro_code_file> <program_file_1> <program_file_2> ...
```

Example:

```bash
./lc3bsim3 ucode isaprogram
```

## Notes

- The simulator halts execution when the program counter (PC) reaches `0x0000`.
- Memory is word-addressable; byte-level operations are supported through MAR[0].
- A `dumpsim` file is automatically generated with register/memory state when using `rdump` or `mdump`.

## Author

- Neev Mehra  
- EE 460N — The University of Texas at Austin

---
