# 4x2 Encoder using Verilog

## Overview

This project implements a **4-to-2 Binary Encoder** using Verilog HDL.

The encoder converts one active input line into a 2-bit binary output.

## Truth Table

| Input | Output |
|--------|--------|
|0001|00|
|0010|01|
|0100|10|
|1000|11|

## Files

src/
- encoder_4x2.v

testbench/
- encoder_4x2_tb.v

simulation/
- encoder_waveform.png

## Tools Used

- Verilog HDL
- ModelSim / Vivado / Icarus Verilog
- GTKWave

## How to Run

Compile:

```bash
iverilog -o encoder encoder_4x2.v encoder_4x2_tb.v
```

Run:

```bash
vvp encoder
```

Generate waveform:

```bash
gtkwave encoder.vcd
```

## Applications

- Digital Communication
- Microprocessors
- Keyboard Encoding
- Digital Logic Systems

## Author

