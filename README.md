# CSE 210 — Computer Architecture Sessional

Coursework for **CSE 210: Computer Architecture Sessional**, Department of CSE, BUET.

## Contents

### Assignment 1
- `Assignment-1/CSE210_Assignment1_v1.pdf` — assignment specification
- `Assignment-1/B2_Group_5.circ` — Logisim circuit design (Group 5), built in Logisim 2.7.1 using the 7400-series component library (7483, 7486, 7408, 7432, 7404, 74157)

### Assignment 2 — Floating Point Adder
A 32-bit floating-point adder (1 sign bit, 9 exponent bits, 22 fraction bits) with overflow/underflow detection and rounding, built in Logisim 2.7.1 (Group 8).
- `Assignment-2/210_FP_Adder.pdf` — assignment specification
- `Assignment-2/FPA.circ` — top-level floating-point adder module
- `Assignment-2/InputHandler.circ` — input parsing and handling
- `Assignment-2/adder32bit.circ` — 32-bit adder
- `Assignment-2/normalizer.circ` — result normalizer
- `Assignment-2/rounder.circ` — rounding stage
- `Assignment-2/leftShifterLib.circ` — left shifter
- `Assignment-2/rightShifterLib.circ` — right shifter

> **Note:** `FPA.circ` references an external `logi7400dip.circ` library (the bundled logi7400 7400-series DIP library). That library file is not included in this repository; if Logisim prompts for its location on load, point it to your local copy.

### Assignment 3 — MIPS Processor Design & Simulation
An 8-bit MIPS processor (instruction and data memory, register file, ALU, and a micro-programmed control unit) designed and simulated in Logisim. The 8-bit ALU is provided by the course as a Logisim JAR library, so it is loaded rather than built.
- `Assignment-3/CSE210_Project.pdf` — project specification (instruction set, instruction formats, memory model, submission guidelines)
- `Assignment-3/alu.circ` — 4-bit ALU built in Logisim 2.7.1 with the 7400-series library
- `Assignment-3/8BitAlu.zip` — provided course materials: the 8-bit ALU Logisim JAR library (`CSE210-ALU.jar`, loaded via Project → Load Library → JAR Library) and `ALUOpcode.txt` (ALU opcode reference)

> **Note:** `alu.circ` references an external `7400-lib.circ` library (not included); if Logisim prompts for its location on load, point it to your local copy. The JAR inside `8BitAlu.zip` must be unzipped before it can be loaded into Logisim.

## Opening the circuits

Open `.circ` files with [Logisim 2.7.1](http://www.cburch.com/logisim/). Some circuits reference external 7400-series library files; if Logisim prompts for a library location on load, point it to your local copy.
