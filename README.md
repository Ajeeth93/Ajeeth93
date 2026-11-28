## Hi, I'm Ajeeth 👋

**MSc Microelectronics student at TU Delft** working on digital IC design: RTL, verification and physical design.
I take designs from SystemVerilog all the way to a signed-off layout, and I like finding out *why* a path is slow before changing anything.

Before this MSc I completed an MSc in Power Electronics at TU Delft (published thesis) and spent four years as a hardware engineer at Dow, where every failure needed a root cause.

📍 Delft, the Netherlands · 🔎 Looking for a **2027 internship or MSc thesis** in CPU design, verification or physical design

---

### 🔧 Featured projects

#### [RV32I CPU + 1 KiB write-back data cache: RTL to signed-off GDSII in 45 nm](https://github.com/Ajeeth93/riscv32i-cache-asic-45nm)
My pipelined RISC-V core and my cache, integrated with a pipeline stall on a miss and taken through the **Cadence** flow on gpdk045 / gsclib045: synthesis, place and route, crosstalk-aware sign-off, DRC/LVS, gate-level simulation, power and IR drop.

| | |
|---|---|
| Sign-off | **250 MHz**: setup +0.463 ns, hold +0.018 ns with crosstalk (AAE-SI, TQRC parasitics); **Assura DRC 0, LVS match** |
| PPA | **0.184 mm²**, 23,686 cells (11,228 flip-flops), **2.56 mW**; clock gating on 11,226 flip-flops; IR drop about 2 mV |
| Debugging | a DRC error traced into a library cell; a crosstalk setup failure of −1.310 ns found and closed with minimal, fingerprint-checked ECOs; two gate-level testbench races found, no chip bug |
| Verification | RTL scoreboard checked against my own ISS with a cache model; SDF gate-level simulation at slow and fast corners, 4/4 pass |
| Next | utilization sweep, then the cache data array as an SRAM macro drawn in Virtuoso |

#### [RV32I 5-stage pipelined CPU: RTL to GDSII](https://github.com/Ajeeth93/riscv32i-5stage-pipelined-cpu)
SystemVerilog RISC-V core with full forwarding, load-use stalls and branch flushing, verified with a self-checking testbench and a UVM environment, then taken to a signed-off layout in **SkyWater 130 nm** with LibreLane.

| | |
|---|---|
| Sign-off | **55.6 MHz**, 0 setup/hold violations at **9 PVT corners**, DRC/LVS clean |
| Optimisation | Critical path traced with STA + SDF gate-level simulation; dedicated branch comparator → **Fmax +22 %**; utilization sweep → **die −42 %** (0.123 mm²) |
| Verification | UVM: 1,170 transactions, 0 mismatches, **99.21 % coverage**; gate-level simulation with SDF at slow and fast corners |
| Explore | **[Interactive layout viewer](https://ajeeth93.github.io/riscv32i-5stage-pipelined-cpu/layout/)**: zoom from the whole die down to single transistors |

#### [16 KiB direct-mapped write-back cache](https://github.com/Ajeeth93/direct-mapped-writeback-cache)
Write-back, write-allocate cache controller (1,024 lines × 128 bit) with valid/ready CPU and memory interfaces. Self-checking testbench with a latency memory model: 13 directed tests and 1,000 random accesses, 0 mismatches. 100 MHz on Zynq-7000.

#### [MIPS 5-stage pipelined CPU](https://github.com/Ajeeth93/MIPS-5stage-pipelined-cpu)
Five-stage pipelined MIPS processor in Verilog.

---

### 🛠️ Tools and skills

| Area | |
|---|---|
| RTL design | SystemVerilog, Verilog · pipelined datapaths, hazard and forwarding logic, FSMs, valid/ready interfaces |
| Verification | UVM 1.2, self-checking testbenches, reference models, constrained-random stimulus, functional coverage, gate-level simulation with SDF (Incisive, Icarus, CVC) |
| Physical design | Cadence RTL Compiler, Encounter, Assura, Virtuoso, Genus, Innovus, Tempus · LibreLane (Yosys, OpenROAD, OpenSTA, Magic, KLayout, Netgen) · multi-corner and crosstalk STA, ECOs, IR drop, DRC/LVS |
| FPGA | Xilinx Vivado, Zynq-7000, AXI |
| Scripting | Python, Tcl, Bash · C (working knowledge), C++/CUDA (coursework) |

### 🚧 Currently working on
- Shrinking the CPU + cache chip: a utilization sweep, then an SRAM macro for the cache data array ([roadmap](https://github.com/Ajeeth93/riscv32i-cache-asic-45nm/blob/main/docs/roadmap.md))
- The same CPU through the newer Cadence tools (Genus, Innovus, Tempus) for a tool comparison

### 📫 Contact
[LinkedIn](https://www.linkedin.com/in/ajeeth-phrassanna)
