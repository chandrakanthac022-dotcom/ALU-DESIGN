# Arithmetic Logic Unit (ALU) Design

## Overview
The Arithmetic Logic Unit (ALU) is a fundamental component of digital processors responsible for performing arithmetic and logical operations. This project presents the design and implementation of a configurable ALU using Verilog/SystemVerilog for FPGA and ASIC applications.

The ALU supports multiple arithmetic, logical, comparison, and shift operations with optimized combinational logic and modular RTL architecture.

---

## Objectives
- Design a high-performance ALU module
- Implement arithmetic and logical operations
- Support configurable data width
- Develop synthesizable RTL code
- Verify functionality using simulation and testbench validation

---

## Features
- Arithmetic Operations
  - Addition
  - Subtraction
  - Increment
  - Decrement

- Logical Operations
  - AND
  - OR
  - XOR
  - NOT

- Shift Operations
  - Logical Left Shift
  - Logical Right Shift

- Comparison Operations
  - Equal To
  - Greater Than
  - Less Than

- Configurable Data Width
- Fast Combinational Logic
- FPGA Compatible Design
- Modular RTL Architecture

---

## System Architecture


                   +------------------+
                   |      Input A     |
                   +------------------+
                             |
                             |
                   +------------------+
                   |                  |
                   |       ALU        |
                   |                  |
                   +------------------+
                             |
                   +------------------+
                   |      Input B     |
                   +------------------+

            Control Signals / Opcode
                       |
                       v

               +----------------+
               |  Result Output |
               +----------------+
