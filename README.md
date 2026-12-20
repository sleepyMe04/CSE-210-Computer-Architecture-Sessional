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

## Opening the circuits

Open `.circ` files with [Logisim 2.7.1](http://www.cburch.com/logisim/). Some circuits reference external 7400-series library files; if Logisim prompts for a library location on load, point it to your local copy.
