# Week 16: Prototype Implementation, Physical Layout & ASIC Sign-Off

## 📖 What is this week about?
The primary objective of Week 16 was the grand finale of the digital design flow: taking the fully verified `audioport` RTL and transforming it into a physically routable silicon layout. 

Moving beyond functional simulation and UVM verification, the challenge this week was physical implementation and sign-off. This involved synthesizing the logic with Design for Testability (DFT) scan chains, performing floorplanning and Clock Tree Synthesis (CTS), routing the physical wires using Cadence Innovus, and finally mathematically proving that the layout meets strict Power, Performance, and Area (PPA) constraints.

## 🛠️ What I Created
To achieve a tape-out ready design, I executed a complex EDA tool flow and generated the final physical prototypes:

* **Timing Constraints (SDC)**: Defined strict setup/hold and external I/O delays for the two asynchronous clock domains (`clk` at 17.5 ns and `mclk` at 54.25 ns) to guide the layout tools.
* **Design for Testability (DFT)**: Calculated and inserted 2 physical scan chains (5,978 flip-flops each) into the netlist to allow Automatic Test Pattern Generation (ATPG) for manufacturing defect detection.
* **Physical Layout Generation**: Used Cadence Innovus to place standard cells, balance the clock trees, and route the physical metal layers to achieve a highly optimized chip area.
* **Sign-Off Analysis Execution**: Configured and ran Synopsys Formality (Logic Equivalence), PrimeTime (Static Timing Analysis), and PrimePower (Dynamic Power Analysis) to extract and verify the final physical metrics.

## 📊 Results, Numeric Data & Proof of Concept
The layout was compiled and analyzed using industry-standard Cadence and Synopsys tools. The reports, waveforms, and physical layouts provided in this repository definitively prove the system is ready for silicon fabrication.

### 1. Final Implementation Results (PPA Metrics)
The design successfully fit into a highly optimized physical footprint while meeting all timing and power constraints. 

| Parameter | Synthesis with DFT & Clock Gating | Post-Layout Final Silicon |
| :--- | :--- | :--- |
| **Total Area (µm²)** | 107,448.04 | **106,134.00 (70% Density)** |
| **Setup Slack (`clk` domain)** | +8.16 ns | **+10.48 ns** |
| **Setup Slack (`mclk` domain)** | +16.40 ns | **+16.81 ns** |
| **Total Dynamic Power** | 3.9794 mW | **0.342 mW** |
| **Total Leakage Power**| 1.9142 mW | **1.885 mW** |

![Amoeba Layout](audioport_layout_amoeba.png)
*Figure 1: Amoeba view in Cadence Innovus demonstrating hierarchical module grouping and floorplanning.*

![Physical Layout](audioport_layout_physical.png)
*Figure 2: Final physical silicon layout displaying placed standard cells and routed metal layers.*

### 2. Clock Tree Synthesis (CTS) & Logic Equivalence
The physical clock tree was successfully routed and balanced to prevent timing failures. Synopsys Formality mathematically proved that the physical routing introduced 0 logic errors.
* **`clk` Max Skew:** 0.089 ns
* **`mclk` Max Skew:** 0.052 ns
* **Logic Equivalence (LEC):** SUCCEEDED (11,994 passing points, 0 failures).

![Clock Tree Structure](audioport_clocktree_structure.png)
*Figure 3: Visualization of the balanced clock tree synthesis across the physical layout.*

![Formality Equivalence Check](RTL_vs_gate_equivalence_successful.png)
*Figure 4: Synopsys Formality report proving 100% logic equivalence between the synthesized netlist and physical layout.*

### 3. Timing and Power Analysis
PrimePower analyzed a steady-state VCD simulation. While average power is exceptionally low, the tool successfully captured the maximum dynamic power spike caused by the DSP's combinational logic calculating new audio samples.

| Power Consumption Breakdown | Value |
| :--- | :--- |
| **Total Average Power** | 2.227 mW |
| **Peak Power Spike** | **156.2 mW (at 180,150.311 ns)** |
| **Largest Power Consumer** | Registers (57.40%) |
| **Primary Peak Power Source** | `dsp_unit` (154.0 mW of the spike) |

![PrimeTime STA](audioport_sta_wave_setup_clk.png)
*Figure 5: Synopsys PrimeTime histogram and waveform confirming a comfortable setup slack of +10.48 ns on the critical path.*

![Peak Power Waveform](audioport_peakpower.png)
*Figure 6: Synopsys PrimePower waveform capturing the instantaneous 156.2 mW dynamic power spike during a DSP calculation cycle.*

### 4. ATPG & Testability
The inserted scan chains successfully allowed TetraMAX to generate test patterns, achieving exceptional fault coverage across the chip.

| ATPG Scan Results | Value |
| :--- | :--- |
| **Total Test Patterns** | 1,662 |
| **Stuck-At Fault Test Coverage** | **99.11%** |
| **Not Detected (ND) Faults** | 1,424 (Primarily deep in the DSP logic) |

![Clock Gating Schematic](audioport_clock_gating_schematic.png)
*Figure 7: Schematic representation of the power-saving clock gating logic implemented in the design.*

![Post Layout Design Summary](Post_Layout_Design.png)
*Figure 8: Top-level architectural overview of the finalized Post-Layout implementation.*

## 📄 Comprehensive Project Report
This repository represents the final week of a comprehensive 16-week ASIC design and verification project. For a complete, in-depth technical review of the entire system architecture, RTL development, UVM verification, and physical implementation, the final project report has been attached.

🔗 **[View Full Project Report: DT3_Final_Submission_Arafat_Miah_2512200.pdf](DT3_Final_Submission_Arafat_Miah_2512200.pdf)**

## 📂 Repository Files
*(Note: Raw images and documents are included for deep technical review).*

* `audioport_layout_amoeba.png` - Visual grouping of the hierarchical modules.
* `audioport_layout_physical.png` - Final routed standard-cell silicon layout.
* `audioport_clocktree_structure.png` - Visualization of the balanced clock tree.
* `RTL_vs_gate_equivalence_successful.png` - Proof of 0 logic failures via Formality.
* `audioport_sta_wave_setup_clk.png` - PrimeTime waveform of the critical timing path.
* `audioport_peakpower.png` - PrimePower waveform capturing the DSP power spike.
* `audioport_clock_gating_schematic.png` - Schematic of the clock gating logic.
* `Post_Layout_Design.png` - Top-level overview of the final design blocks.
* `DT3_Final_Submission_Arafat_Miah_2512200.pdf` - The complete 16-week laboratory project report.

## 🧠 What I Learned This Week

* **The Reality of Physical Silicon:** I learned that an RTL design isn't finished just because it simulates correctly. Dealing with physical wire delays (RC parasitics), balancing clock trees, and routing metal layers bridges the gap between software code and actual hardware.
* **Power Profiling:** I discovered how to analyze a real simulation dump (VCD) to find the exact nanosecond a chip consumes maximum power, directly linking physical transistor switching in my DSP adder chains to milliwatt spikes.
* **Zero-Error Execution:** Because I spent weeks meticulously optimizing my SystemVerilog code, assertions, and constraints in the earlier labs, I encountered zero logical errors during this final layout phase. The tools ran flawlessly, validating my upfront design effort.
* **Project Completion & Research Alignment:** Completing this end-to-end ASIC flow—from a blank text file to a physical layout with 11,956 flip-flops—is a massive milestone. This deeply complex engineering process directly supports my ongoing academic research and publications in Q1 journals.
* **AI-Assisted Engineering:** I continued to use AI as a guiding tool throughout this module. When faced with interpreting dense timing/power reports or navigating complex EDA tool flows, I used AI as an interactive tutor to clarify the concepts, while ensuring all design implementation remained strictly my own work.

## Disclaimer
This repository contains **only a portion of the full laboratory project** and is shared **solely for demonstration and portfolio purposes**.

It is **not intended to be used as a solution reference** for academic coursework or assessments.  
Any reuse should be for learning or professional evaluation only.

---

## Author
**Arafat Miah,**  
Master of Science Student, Electronics  
University of Oulu
