# 8-bit RISC-V Processor — ECE 4740: Digital VLSI Design (Spring 2026)

**Team:** Dennis Bui, Irwin Wang, Jodi Hahn, Liam Lahar, Zephan Sanghani

<a href="VLSI_Processor_Floorplan.png">
  <img src="VLSI_Processor_Floorplan.png" width="500">
</a>

Final project for Cornell's ECE 4740 (Digital VLSI Design): an 8-bit multi-cycle processor implementing a 7-instruction subset of RISC-V (Tiny2RV), designed and physically laid out at the transistor level in GPDK45. The datapath, register file, ALU, and control FSM were hand-drawn using a bitslice methodology, then verified through schematic-vs-layout comparison and mixed-signal (Verilog + Spectre) cosimulation.

- **ISA & datapath:** 7 instructions (ADDI, ADD, LW, SW, JAL, JR, BNE), 8-bit data / 16-bit instruction words, 8×8-bit register file with 2 read ports and 1 write port
- **Custom transistor-level layout:** bitslice mux2/mux4 cells, clock-gated registers and register file, a Sklansky-tree adder ALU with a NOR-NAND-NOR comparator, and hand-routed "zipper" select/clock distribution
- **Control:** 16-state multi-cycle FSM with an instruction encoding chosen by brute-force search (8! = 40,320 permutations) over sympy-simplified boolean logic to minimize control-signal complexity
- **Verification:** clean schematic-vs-extracted LVS/ERC, Verilog-vs-schematic netlist comparison, Cadence AMS cosimulation against a Verilog memory model, and 5-corner Monte Carlo process-variation runs
- **Performance:** 500 MHz / 458 fJ per cycle extracted (2 GHz / 119.5 fJ schematic-only), 66×30 = 1980 µm² total area

## Verification

<a href="VLSI_Processor_LVS_Clean.png">
  <img src="VLSI_Processor_LVS_Clean.png" width="500">
</a>

**[View the full project report →](./VLSI_Processor_Report.pdf)** · **[View the poster →](./VLSI_Processor_Poster.pdf)** · **[Source on GitHub →](https://github.com/zephanrs/vlsiproc)**
