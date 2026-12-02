
---
layout: default
title: Project 4
---

# Project 4: Digital Waveform Synthesizer

## 1. Introduction

This project focuses on digital waveform synthesis using the Basys3 and an external Digital-to-Analog Converter (DAC). The purpose is to generate periodic analog signals like the sine, square, and triangle waves from digital logic and verify them on an oscilloscope. 

## 2. Design

This block diagram shows a Direct Digital Synthesis (DDS) circuit that generates a digital sine wave. On each clock cycle, an adder and multiplexor loop counts continuously from 0 to 255 (addr_reg) to step through a lookup table storing pre-calculated wave values. The resulting 8-bit amplitude samples are synchronized through an output register and sent out via port JA[7:0] to an external DAC.

<img width="1201" height="462" alt="image" src="https://github.com/user-attachments/assets/1a3145f3-5b9a-457e-8d4a-fe788af9a679" />


## 3. Code

Explain the key sections of your VHDL code and how they implement the required functionality.

Provide links to the relevant design files:

- **Design source:** [https://github.com/tudorberea1-222/digital-systems-portfolio/blob/main/projects/project_4/wave_package.vhd]
--> Defines an 8-bit, 256 entry ROM array type and uses the sine_rom function to pre-calculate and scale one full sine wave period into unsigned values at compile time
  
  [https://github.com/tudorberea1-222/digital-systems-portfolio/blob/main/projects/project_4/wavegen.vhd]
--> Uses a synchronous process with reset and enable controls to step through sine_table on each rising clock edge, wrapping addr back to 0 at max_address to output a continuous digital sine wave on wave_out and JA.
  
- **Testbench:** [https://github.com/tudorberea1-222/digital-systems-portfolio/blob/main/projects/project_4/wavegen.xdc]
--> Drives the design with a 100 ns clock, applies an initial reset pulse, and asserts enable to verify periodic waveform generation in simulation 

- **Constraints (XDC):** [https://github.com/tudorberea1-222/digital-systems-portfolio/blob/main/projects/project_4/wavegen_tb.vhd]
--> Maps clock to the Basys3 100 MHz oscillator (W5), enable to switch SW0, reset to the center push button, and JA[7:0] to PMOD Header JA for DAC output

## 4. Simulation

Sim 1:

<img width="1186" height="338" alt="image" src="https://github.com/user-attachments/assets/2ed5159a-6c0b-436f-9c6c-8306b045f61b" />

Sim 2:

<img width="1191" height="586" alt="image" src="https://github.com/user-attachments/assets/cace29d3-9781-4354-9af0-0c5bf54ac885" />


For each scenario, explain:
- What was tested
Sim 1: Normal continuous operation of the digital sine wave generator with reset held low, enable held high, and a clock period of 100,000 ps
Sim 2: Extended continuous operation over a wider time window with reset held low, enable held high, and a clock period of 100,000 ps, along with observing the individual bit transistions of wave_out[7:0]
  
- Expected behaviour
Sim 1: With enable active and reset inactive, the circuit should continuously step through all 256 ROM addresses on every rising clock edge, producing a smooth, periodic sine wave with a period of 25.6 us.
Sim 2: Across multiple consecutive periods, the circuit should repeatedly wrap from address 255 back to 0 without drifting, generating a steady sine wave where the most significant bit toggles once per cycle and lower bits toggle at progressively higher frequencies.  

  
- Observed results
Sim 1: Both wave_out and JA output a continuous , periodic sine wave with consistent amplitude and frequency, confirming proper address wrapping and ROM lookup
Sim 2: wave_out[7:0] and JA[7:0] produce nearly 9 continuous, identical sine wave cycles over the 230 us window, and the expanded bits show clean, synchronized binary transistions without missed samples.

  
- Any discrepancies and their resolution
  Sim 1: None
  Sim 2: None

## 5. Hardware

Include and discuss:

- **Elaborated design:** <img width="1193" height="337" alt="image" src="https://github.com/user-attachments/assets/a99882e7-bef9-433f-a115-107c35dea09a" />

--> The schematic synthesizes the address counter using an adder, multiplexer, and 8-bit register that wraps back to 0 at 255 when enable is high. The current address feeds into the inferred ROM block, which outputs each 8-bit sample to the output register (sine_vector_reg) driving JA[7:0] and wave_out[7:0]
  
- **Synthesized design:** <img width="350" height="507" alt="image" src="https://github.com/user-attachments/assets/982896b2-5678-42a1-aa20-80bed104a9b9" />

--> Maps the elaborated RTL netlist onto physical Artix-7 primitives (LUTs, flip-flops, and I/O buffers) across the Basys3 device floorplan. At this stage, the logic cells and constrained I/O pins are instantiated, though internal routing and physical slice placement are not yet finalized.
  
  
- **Implementation:** <img width="311" height="487" alt="image" src="https://github.com/user-attachments/assets/f258e998-1449-4f0f-bea9-db0ccc790cc2" />

--> Places and routes the synthesized logic slice tightly inside clock region X1Y1 directly adjacent to the PMOD JA output pins on the right edge to minimize propagation delay
  
- **Resource utilization:** <img width="772" height="357" alt="image" src="https://github.com/user-attachments/assets/5b9b940d-a5f0-465b-9c4a-1ef1a6cd8ce2" />

--> The design uses minimal FPGA logic, only 35 LUTs and 32 Flip-Flops out of the available Artix-7 resources, since the 256-entry ROM synthesizes efficiently into distributed LUT memory. 19 I/O pins are utilized for the clock, reset, enable switch, and dual 8-bit output buses.
  
- **Hardware testing:** Observed behaviour on the Basys3 board compared with expected functionality

-->When enable is toggled high on the Basys3 board, an oscilloscope connected to PMOD Header JA displays a smooth, continuous sine wave matching the simulated frequency. Pressing the center reset button immediately zeroes the output voltage, and releasing it restarts the waveform cleanly.

## 6. Reflection

Technical challenges: The hardest part was figuring out the math to make the triangle wave ramp run smoothly up and back down using the same address counter as the other waves. I fixed this by splitting the counter at the halfway mark, doubling the count to go up in the first half, and subtracting it from 255 to back down in the second half.

What I learned: I learned how to generate different waveforms in VHDL using lookup tables and basic math logic, and how to test them in Vivado before running it on the Basys3 board.

How the work relates to the course: This project ties directly into the sequential and combinational logic we covered in class, like using synchronous counters, clock enables, and asynchronous resets to step through memory.





