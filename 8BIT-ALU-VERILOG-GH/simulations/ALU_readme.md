# 8-bit ALU Design with 16 Operations using Verilog

## Overview
This project implements an **8-bit Arithmetic Logic Unit (ALU)** in Verilog HDL, capable of performing **16 arithmetic and logic operations**.  
It was simulated in **Xilinx Vivado 2023.2** and implemented on a **Spartan-7 FPGA** development board.

The ALU takes two 8-bit inputs (`A` and `B`), a 4-bit opcode to select the operation, and produces an 8-bit output along with status flags.  
It is verified both in simulation and on hardware.


## Features
- 8-bit operands
- 16 operations including:
  - Arithmetic: Addition, Subtraction, Increment, Decrement, Division, Modulo
  - Logical: AND, OR, XOR, NOT
  - Shifting: Logical Left, Logical Right
  - Comparison: Greater Than, Less Than, Equal To
  - Data Transfer & Clear
- Fully tested in simulation and FPGA hardware


## Folder Structure
src/ # Verilog source code (ALU.v)
simulation/ # Testbench files (ALU-TB.v)
results/ # Simulation results (PDF)
docs/ # Project report,  and reference documents(WORD)
README.md # Project description (this file)




## Tools & Hardware
- **Xilinx Vivado 2023.2** (Design, Simulation, Synthesis)
- **Spartan-7 FPGA Board** (PYNQ S7)
- **Verilog HDL**


## Simulation Results
The simulation waveforms for all 16 operations are compiled in:
- [`results/simulation-results.pdf`](results/simulation-results.pdf)


## Hardware Implementation
- Synthesized and implemented on Spartan-7 FPGA
- Inputs provided via on-board switches
- Outputs observed via LEDs and 7-segment display


## How to Run the Project
1. Clone or download the repository.
2. Open `src/ALU.v` and `simulation/ALU-TB.v` in Xilinx Vivado.
3. Run **Behavioral Simulation** to verify logic.
4. Generate Bitstream and program the Spartan-7 FPGA.
5. Test using switches and LEDs.


## Detailed Documentation
Full technical report available in:
- [`docs/8_bit_alu_using_16_operations_final`](docs/8_bit_alu_using_16_operations_final)


## Author
**Riya Sai Nayak**  
B.Tech ECE, 2026 Batch  
Institute of Engineering & Management

---
