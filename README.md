# -Simplified-Predicated-RISC-Processor
A Verilog implementation of a 32-bit predicated RISC processor with a multi-stage datapath, separate instruction/data memories (Harvard architecture), and a control unit that supports R-Type, I-Type, and J-Type instructions.
# Simplified Predicated RISC Processor

A Verilog implementation of a 32-bit predicated RISC processor with a multi-stage datapath, separate instruction/data memories (Harvard architecture), and a control unit that supports R-Type, I-Type, and J-Type instructions.

---

## Project Overview

This project was developed for the **Computer Architecture (ENCS4370)** course at **Birzeit University** (Electrical & Computer Engineering Department). It implements a simplified predicated RISC processor capable of executing 32-bit instructions with conditional execution based on a predicate register.

**Authors:**
- Batol Abu Samhadana
- Hala Sarsour


---

## Key Features

- **32-bit instruction width** with R-Type, I-Type, and J-Type formats
- **32 general-purpose registers** (32-bit each), including:
  - `R0` hardwired to zero (reads 0, cannot be written)
  - `R30` hardwired to the Program Counter (PC)
  - `R31` hardwired to the return address register
- **Harvard architecture** — separate instruction and data memories
- **Predicated execution** — conditional instruction execution based on the value of a predicate register (`Rp`)
- **Multi-stage datapath**: Fetch → Decode → Execute → Memory Read/Write → Write-Back
- **Control unit** generated from truth tables, Boolean equations, and state diagrams
- **Testbench verification** covering all instruction types and predicated execution

---

## Instruction Set Architecture

### Instruction Formats

| Format | Layout |
|--------|--------|
| **R-Type** | `Opcode[5] | Rp[5] | Rd[5] | Rs[5] | Rt[5] | Unused[7]` |
| **I-Type** | `Opcode[5] | Rp[5] | Rd[5] | Rs[5] | Immediate[12]` |
| **J-Type** | `Opcode[5] | Rp[5] | Offset[22]` |

### Supported Instructions

| Instruction | Type | Opcode | Meaning (RTN) |
|-------------|------|--------|---------------|
| `ADD Rd, Rs, Rt, Rp` | R | 0 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = Reg[Rs] + Reg[Rt]` |
| `SUB Rd, Rs, Rt, Rp` | R | 1 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = Reg[Rs] - Reg[Rt]` |
| `OR Rd, Rs, Rt, Rp` | R | 2 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = Reg[Rs] \| Reg[Rt]` |
| `NOR Rd, Rs, Rt, Rp` | R | 3 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = ~(Reg[Rs] \| Reg[Rt])` |
| `AND Rd, Rs, Rt, Rp` | R | 4 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = Reg[Rs] & Reg[Rt]` |
| `ADDI Rd, Rs, Imm, Rp` | I | 5 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = Reg[Rs] + Imm` |
| `ORI Rd, Rs, Imm, Rp` | I | 6 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = Reg[Rs] \| Imm` |
| `NORI Rd, Rs, Imm, Rp` | I | 7 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = ~(Reg[Rs] \| Imm)` |
| `ANDI Rd, Rs, Imm, Rp` | I | 8 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = Reg[Rs] & Imm` |
| `LW Rd, Imm(Rs), Rp` | I | 9 | `If (Reg[Rp] ≠ 0) → Reg[Rd] = Mem(Reg[Rs] + Imm)` |
| `SW Rd, Imm(Rs), Rp` | I | 10 | `If (Reg[Rp] ≠ 0) → Mem(Reg[Rs] + Imm) = Reg[Rd]` |
| `J Label, Rp` | J | 11 | `If (Reg[Rp] ≠ 0) → Jump to target address` |
| `CALL Label, Rp` | J | 12 | `If (Reg[Rp] ≠ 0) → Jump to function, store return address in R31` |
| `JR Rs, Rp` | R | 13 | `If (Reg[Rp] ≠ 0) → Jump to address in Reg[Rs]` |

---

## Datapath Components

| Component | Description |
|-----------|-------------|
| **Multiplexers** | 4×1 mux for next-PC selection (`PC_src`), 2×1 muxes for register/ALU source selection |
| **Instruction Memory** | Read-only, single read port; receives 32-bit address from PC, outputs 32-bit instruction |
| **Data Memory** | Controlled by `mem_read` and `mem_write`; asynchronous read, synchronous write on positive clock edge |
| **Register File** | 32×32-bit registers; three read ports (`BusA`, `BusB`, `BusP`) plus hardwired PC read port; general write port and PC write port |
| **ALU** | 32-bit arithmetic/logic unit controlled by 3-bit `ALU_ctrl` (ADD, SUB, OR, NOR, AND) |
| **Jump_Calc** | Sign-extends 22-bit offset to 32 bits, adds to PC, decrements by 1 to compensate for PC+1 |
| **Comparators** | Two instances: one compares `Rp` register number with `R0` (unconditional predicate), one compares `BusP` value with 0 |
| **PC Increment** | Dedicated module that adds 1 to the current PC |
| **Registers** | Instruction register (`inst_reg`) and pipeline registers (`ALU_Reg`, `Mem_out`, `OpA`, `OpB`) |

---

## Control Signals

### Single-Bit Signals

| Signal | De-asserted | Asserted |
|--------|-------------|----------|
| `reg_dest` | Destination is `Rd` | Destination is `R31` |
| `reg_write` | Writing to register file disabled | Writing to register file enabled |
| `Ext_op` | Immediate zero-extended | Immediate sign-extended |
| `Mem_read` | Data memory read disabled | Data memory read enabled |
| `Mem_write` | Data memory write disabled | Data memory write enabled |
| `PC_write` | PC write disabled | PC write enabled |
| `IR_write` | IR write disabled | IR write enabled |
| `Reg_src` | `Rb` = `Rt` | `Rb` = `Rd` |
| `ALU_srcB` | Second ALU input = `OpB` | Second ALU input = sign-extended immediate |

### Multi-Bit Signals

| Signal | Value | Effect |
|--------|-------|--------|
| `ALU_ctrl` | `000` | Addition |
| | `001` | Subtraction |
| | `010` | OR |
| | `011` | NOR |
| | `100` | AND |
| `PC_src` | `00` | PC + 1 |
| | `01` | Jump address |
| | `10` | `Reg[Rs]` |
| `WB_data` | `00` | ALU result |
| | `01` | Data memory result |
| | `10` | PC value |

---

## Testing

The processor was verified using a testbench covering:

- **R-Type instructions:** ADD, SUB, OR, NOR, AND, NO OP
- **I-Type instructions:** ADDI, ORI, NORI, ANDI
- **Memory instructions:** LW, SW
- **J-Type and control flow:** J, CALL, JR
- **Predicated execution:** conditional execution based on predicate register values

Waveforms for each test case are included in the project report.

---

## Repository Structure

```
├── Report.pdf              # Full project report (design, schematics, waveforms)
├── README.md               # This file
├── src/                    # Verilog source files
    ├── modules.v           # modules from which the multicycle is built
    ├── multicycle.v
    └── tb.v                #test bench of multicycle


## Getting Started

### Prerequisites

- A Verilog simulator such as **ActiveHDL**

---

## Design Highlights

- **Predicated execution** is implemented by adding an extra read port (`BusP`) to the register file and comparing the predicate register value against zero before allowing instruction execution.
- **Harvard architecture** separates instruction and data memories, allowing simultaneous instruction fetch and data access.
- **PC and return address** are mapped to hardwired registers `R30` and `R31` respectively, simplifying control flow instructions (`J`, `CALL`, `JR`).
- **Sign/zero extension** is controlled by `Ext_op`, supporting both unsigned logical immediates and signed arithmetic immediates.

---

## Report

The complete design documentation — including instruction formats, datapath schematics, controller truth tables, Boolean expressions, state diagrams, full datapath diagram, and simulation waveforms — is available in [`Report.pdf`](./Report.pdf).

---

## License

This project was developed for academic purposes as part of the ENCS4370 course at Birzeit University.