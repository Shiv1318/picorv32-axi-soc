# PicoRV32-Based RISC-V System-on-Chip (SoC)

A Verilog-based RISC-V System-on-Chip integrating the PicoRV32 processor, ROM, SRAM, memory-mapped UART peripheral, and address-decoding logic. The repository also includes AXI4-Lite bridge and decoder RTL, simulation infrastructure, synthesis scripts, and physical-design configuration files.

## Overview

This project focuses on designing and integrating a compact RISC-V-based System-on-Chip (SoC) using Verilog HDL.

The system consists of a 32-bit PicoRV32 processor, 256-byte ROM, 256-byte SRAM, UART transmitter, and a memory bridge for address decoding and peripheral communication.

The design demonstrates processor-to-memory communication, memory-mapped peripheral interfacing, RTL integration, functional simulation, and physical-design preparation.

## Architecture

```text
                  +----------------------+
                  |       PicoRV32       |
                  |   32-bit RISC-V CPU  |
                  +----------+-----------+
                             |
                    Native Memory Interface
                             |
                  +----------v-----------+
                  |      MEM_BRIDGE      |
                  |  Address Decoding    |
                  +----------+-----------+
                             |
              +--------------+--------------+
              |              |              |
        +-----v-----+  +-----v-----+  +-----v------+
        |    ROM    |  |   SRAM    |  |    UART    |
        |  256 Byte |  |  256 Byte |  | Peripheral |
        +-----------+  +-----------+  +------+-----+
                                              |
                                      +-------v------+
                                      |   UART TX    |
                                      |  Transmitter |
                                      +-------+------+
                                              |
                                          UART TX Pin
```

### Main Components

| Component | Description |
|---|---|
| PicoRV32 | 32-bit RISC-V processor core |
| Memory Bridge | Address decoding and transaction routing |
| ROM | Stores firmware and program instructions |
| SRAM | Provides runtime data storage |
| UART | Memory-mapped serial communication peripheral |
| UART TX | Converts parallel data into serial data |
| AXI4-Lite Bridge | Converts the native PicoRV32 memory interface into AXI4-Lite transactions |
| AXI4-Lite Decoder | Routes AXI4-Lite transactions to selected slave interfaces |

**Note:** The AXI4-Lite bridge and decoder are included as separate RTL modules. The current `top.v` integrates the processor using `mem_bridge.v` and the simplified peripheral interfaces.

## Specifications

| Parameter | Specification |
|---|---|
| Processor | PicoRV32 |
| Architecture | RISC-V |
| Data Width | 32-bit |
| HDL | Verilog |
| ROM Capacity | 256 Bytes |
| SRAM Capacity | 256 Bytes |
| Peripheral | UART Transmitter |
| UART Baud Rate | 115200 |
| Clock Frequency | 50 MHz |
| Clock Period | 20 ns |
| Memory Interface | PicoRV32 Native Interface |
| Addressing | Memory-Mapped I/O |
| Simulation CPU | Mock CPU |
| Physical Design | Qflow / OpenROAD-oriented configuration |

### Processor Configuration

The PicoRV32 processor is configured with:

- Hardware multiplication disabled.
- Hardware division disabled.
- Interrupt support disabled.
- Compressed instructions disabled.
- Performance counters disabled.

## Memory Map

The memory bridge uses address decoding to select the appropriate peripheral.

| Peripheral | Base Address | Address Decoding |
|---|---|---|
| ROM | `0x00000000` | `mem_addr[31:16] == 16'h0000` |
| SRAM | `0x00010000` | `mem_addr[31:16] == 16'h0001` |
| UART | `0x10000000` | `mem_addr[31:16] == 16'h1000` |

ROM and SRAM each contain 256 bytes of actual storage. The address decoder reserves larger address windows than the implemented memory capacity.

## UART Configuration

The UART transmitter supports serial data transmission with the following configuration:

- Clock Frequency: 50 MHz
- Baud Rate: 115200
- Data Bits: 8
- Start Bits: 1
- Stop Bits: 1
- Transmission: LSB first

The UART peripheral accepts data through its memory-mapped interface and passes it to the UART transmitter.

## Repository Structure

```text
picorv32-axi-soc/
│
├── src/
│   ├── top.v
│   ├── picorv32.v
│   ├── mem_bridge.v
│   ├── axi_lite_bridge.v
│   ├── axi_lite_decoder.v
│   ├── rom_axi.v
│   ├── sram_axi.v
│   ├── uart_axi.v
│   ├── uart_tx.v
│   ├── rom.v
│   ├── sram.v
│   ├── firmware.hex
│   └── rom.hex
│
├── sim/
│   ├── tb_top.v
│   ├── top_sim.v
│   ├── mock_cpu.v
│   └── firmware.hex
│
├── qflow_proj/
│   ├── source/
│   ├── synthesis/
│   └── layout/
│
├── config.json
├── pin_order.cfg
├── top.sdc
└── .gitignore
```

## Module Description

| Module | Functionality |
|---|---|
| `top.v` | Top-level SoC integration |
| `picorv32.v` | RISC-V processor implementation |
| `mem_bridge.v` | Memory address decoding and request routing |
| `axi_lite_bridge.v` | Native memory interface to AXI4-Lite conversion |
| `axi_lite_decoder.v` | AXI4-Lite address decoding and slave routing |
| `rom_axi.v` | ROM implementation |
| `sram_axi.v` | SRAM implementation with byte-write support |
| `uart_axi.v` | UART peripheral interface |
| `uart_tx.v` | UART serial transmitter |
| `tb_top.v` | Simulation testbench |
| `top_sim.v` | Simulation-level system integration |
| `mock_cpu.v` | Generates memory transactions for functional testing |

## Simulation and Verification

The simulation environment verifies the memory bridge and peripheral functionality using a mock CPU.

The testbench performs the following operations:

1. Reads data from ROM.
2. Writes `0xDEADBEEF` into SRAM.
3. Reads back the stored SRAM data.
4. Writes `0x41` (ASCII 'A') to the UART peripheral.
5. Checks SRAM contents and reports the simulation result.

### Simulation Setup

**Requirements:**
- Icarus Verilog
- GTKWave (optional, for waveform analysis)

**Compile and run:**

```bash
cd sim

iverilog -g2012 -o sim.out \
tb_top.v \
top_sim.v \
mock_cpu.v \
../src/mem_bridge.v \
../src/rom_axi.v \
../src/sram_axi.v \
../src/uart_axi.v \
../src/uart_tx.v

vvp sim.out
```

The testbench generates a waveform file:

```text
mini_soc.vcd
```

Open it using GTKWave:

```bash
gtkwave mini_soc.vcd
```

**Verification scope:** The supplied testbench uses `mock_cpu.v` rather than the actual PicoRV32 core. It verifies memory transactions and basic peripheral behavior, not execution of RISC-V firmware.

## Synthesis and Physical Design

The repository includes synthesis and physical-design-related files and configuration.

The implementation configuration includes:

- Clock period: 20 ns (50 MHz)
- Target core utilization: 35%
- Placement target density: 65%
- Configured die area: 1000 × 1000 µm (configuration units)
- Clock Tree Synthesis configuration
- Timing constraints through SDC
- Routing and physical verification settings
- DRC, LVS and antenna-check configuration

### Design Constraint Files

| File | Purpose |
|---|---|
| `config.json` | Physical-design configuration |
| `top.sdc` | Timing constraints |
| `pin_order.cfg` | I/O pin placement configuration |

The `qflow_proj` directory also contains synthesis and layout artifacts.

## Key Concepts Demonstrated

- RISC-V processor architecture
- System-on-Chip design
- RTL design and module integration
- Memory interfacing
- Address decoding
- Memory-mapped I/O
- AXI4-Lite protocol and bridge architecture
- SRAM byte-enable logic
- UART serial communication
- Verilog testbench development
- Functional simulation and waveform analysis
- Synthesis and static timing analysis concepts
- Physical-design flow configuration

## Future Improvements

- Integrate the AXI4-Lite bridge and decoder into the main SoC hierarchy.
- Implement and integrate UART receiver functionality.
- Execute actual RISC-V firmware in the integrated processor simulation.
- Expand ROM and SRAM capacities.
- Add interrupt-driven peripheral communication.
- Extend verification using more comprehensive testbenches.
- Complete and validate the physical implementation through routing and final GDSII generation.

## Author

**Shiv Kumar**

B.Tech – Electronics and Communication Engineering (VLSI)

Jaypee Institute of Information Technology, Noida

---

**Project:** PicoRV32-Based RISC-V System-on-Chip  
**Language:** Verilog HDL  
**Focus:** RTL Design, SoC Integration, Verification and Physical Design
