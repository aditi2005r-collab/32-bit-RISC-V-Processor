# 32-bit-RISC-V-Processor
Design and simulation of a 32-bit RISC-V datapath using Logisim Evolution, featuring an ALU, register file, instruction decoding and control logic.
# 32-bit RISC-V Processor Simulation

## Project Overview

An academic digital design project developed by a
three-member ECE team at MIT Manipal.

The project demonstrates the design and simulation
of a 32-bit RISC-V datapath based on selected RV32I
instructions using Logisim Evolution.

## Tools and Technologies

- Logisim Evolution 4.1.0
- RISC-V Instruction Set Architecture
- Digital logic design
- Computer architecture

## Architectural Components

- 32-bit Arithmetic Logic Unit (ALU)
- Register file with 32 registers
- Immediate generator
- Instruction decoding and control logic
- Multiplexers and operand selection
- Load control unit
- 256 x 32-bit data memory

## Supported ALU Operations

| Category | Operations |
|---|---|
| Arithmetic | ADD, SUB |
| Logical | AND, OR, XOR |
| Shift | SLL, SRL, SRA |
| Comparison | SLT, SLTU |

## Simulation and Verification

The circuit was evaluated using hexadecimal inputs
and manually calculated expected outputs.

### Documented ANDI Test Case

| Parameter | Value |
|---|---|
| Machine instruction | 0x00617193 |
| Assembly instruction | andi x3, x2, 6 |
| Source register x2 | 0x0000000A |
| Immediate value | 0x00000006 |
| Expected output | 0x00000002 |
| Observed output | 0x00000002 |

The observed output matches the expected result.

## Skills Demonstrated

- Processor datapath design
- Instruction decoding
- Register file organization
- Binary and hexadecimal arithmetic
- Combinational and sequential logic
- Circuit simulation and debugging
- Team collaboration

## Limitations and Future Scope

The project demonstrates selected RISC-V operations
and does not establish complete RV32I compliance.

Future improvements include:

- Extended instruction support
- Verilog implementation
- Testbench-based verification
- FPGA implementation

## References and Acknowledgements

- RISC-V International Instruction Set Manual:
  https://docs.riscv.org/reference/isa/unpriv/unpriv-index.html

- GeeksforGeeks: Datapath Components and Designs

- Chuck's Tech Talk: RISC-V Logisim ALU
  https://youtu.be/2NYc9KhW2Dw

This academic implementation was developed with
reference to the above learning resources.
## Processor Datapath

![Processor Datapath](PROCESSOR-DATAPATH.png)

## Simulation Results

![ANDI Test Result](ANDI-TEST-RESULT.png)

## Project Documentation

[View Project Report](32_BIT_RISCV_REPORT.docx)

[View Presentation](RISC_V_32bit_PPT.pptx)

## Source File Availability

The original Logisim circuit file is currently unavailable. Documentation and recorded simulation results are provided for reference.
