
# 8-Bit Arithmetic Logic Unit (ALU) using Verilog HDL

## Overview
An 8-Bit Arithmetic Logic Unit (ALU) designed using Verilog HDL to perform multiple arithmetic, logical, shifting, rotation, and comparison operations.

The ALU uses a 4-bit selection input (ALU_Sel) to determine the operation performed on two 8-bit input operands (A and B), producing an 8-bit result.

## Features
- 8-bit input operands (A and B).
- 4-bit operation selection.
- Arithmetic operations.
- Logical operations.
- Left and right shift operations.
- Rotate left and rotate right operations.
- Greater-than and equality comparisons.
- Combinational logic implementation.

## Design Specifications

| Parameter | Description |
|---|---|
| HDL | Verilog |
| Design Type | RTL Design |
| Architecture | Combinational Logic |
| Operand Width | 8-Bit |
| Selection Input | 4-Bit |
| Output Width | 8-Bit |
| Verification | Verilog Testbench |

## Supported ALU Operations

| ALU_Sel | Operation | Description |
|---|---|---|
| 0000 | Addition | A + B |
| 0001 | Subtraction | A - B |
| 0011 | Division | A / B |
| 0100 | Shift Left | A << 1 |
| 0101 | Shift Right | A >> 1 |
| 0110 | Rotate Left | Circular left rotation |
| 0111 | Rotate Right | Circular right rotation |
| 1000 | AND | A & B |
| 1001 | OR | A \| B |
| 1010 | XOR | A ^ B |
| 1011 | NOR | ~(A \| B) |
| 1100 | NAND | ~(A & B) |
| 1101 | XNOR | ~(A ^ B) |
| 1110 | Greater Than | A > B |
| 1111 | Equality | A == B |

## Concepts Demonstrated
- Combinational RTL Design
- Arithmetic and Logical Operations
- Bitwise Operations
- Shift and Rotate Operations
- Opcode Decoding
- Conditional Comparisons
- Verilog Case Statements
- Functional Simulation and Verification

## Repository Structure

```text
8-Bit-ALU/
├── rtl/
│   └── alu_8bit.v
├── testbench/
│   └── tb_alu_8bit.v
├── simulation/
│   └── waveform.png
├── docs/
│   └── block_diagram.png
└── README.md
```

## Simulation Results
The ALU functionality is verified through a Verilog testbench by applying different input combinations and operation selection codes.

Simulation waveforms demonstrate the arithmetic, logical, shifting, rotation, and comparison operations.

## Future Enhancements
- Multiplication operation
- Carry and zero flag generation
- Overflow detection
- Signed arithmetic support
- RTL synthesis and timing analysis
- FPGA implementation
- RTL-to-GDSII implementation
---
**Part of my RTL Design and VLSI Learning Portfolio.**
