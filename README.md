# SHA-256 Hardware Accelerator

> FPGA-oriented Verilog RTL implementation of the SHA-256 cryptographic hash
> algorithm with an Avalon-MM interface, modular compression datapath,
> message scheduling, and Nios II software integration.

## Overview

This project implements the **SHA-256 cryptographic hash algorithm** using
**Verilog HDL**, targeting FPGA-based System-on-Chip (SoC) platforms.

The design combines a dedicated SHA-256 hardware accelerator with a
**Nios II processor** through an **Avalon-MM interface**. The hardware
accelerator performs the computationally intensive SHA-256 compression
operations, while the Nios II processor is responsible for data preparation,
control, and result handling.

The project focuses on gaining practical experience in:

- RTL design using Verilog HDL
- Cryptographic hardware implementation
- SHA-256 algorithm architecture
- Modular hardware datapath design
- Avalon-MM interface integration
- Nios II and FPGA SoC development
- Hardware/software co-design
- Functional verification and simulation
- FPGA-oriented digital hardware design

---

## Architecture

The system consists of a Nios II processor, an Avalon-MM interface, and a
dedicated SHA-256 hardware accelerator.

```text
                         FPGA SoC
                            |
                    +-------+-------+
                    |               |
                Nios II       SHA-256 Accelerator
                    |               |
                    |    Avalon-MM  |
                    +-------+-------+
                            |
                    +-------+-------+
                    |               |
                 Control        SHA-256 Core
                                    |
                 +------------------+------------------+
                 |                  |                  |
           Message Controller   Message Memory   Round Logic
                 |                  |                  |
                 +------------------+------------------+
                                    |
                              Compression
                                 Function
                                    |
                              256-bit Digest
