# VLSI Design of FIR Filter for DSP Applications

## Project Overview

This project implements an 8-Tap Low Pass FIR (Finite Impulse Response) Filter for DSP applications using MATLAB and SystemVerilog. FIR coefficients were generated using MATLAB and then implemented in hardware description language for simulation and verification.

The design was simulated using EDA Playground with Icarus Verilog and verified using EPWave waveform analysis.

---

## Objectives

* Generate FIR filter coefficients using MATLAB.
* Implement FIR filter architecture using SystemVerilog.
* Simulate and verify filter behavior.
* Analyze waveform response.
* Study area, speed and power considerations.

---

## FIR Filter Specifications

* Filter Type: Low Pass FIR Filter
* Number of Taps: 8
* Filter Order: 7
* Normalized Cutoff Frequency: 0.4

### MATLAB Generated Coefficients

```text
-0.0072   0   0.1351   0.3721   0.3721   0.1351   0   -0.0072
```

---

## Tools Used

* MATLAB Online
* SystemVerilog
* EDA Playground
* Icarus Verilog 12.0
* EPWave Waveform Viewer
* GitHub

---

## EDA Playground Simulation

Project Link:

https://www.edaplayground.com/x/8cwX

Simulation Configuration:

* Language: SystemVerilog / Verilog
* Simulator: Icarus Verilog 12.0
* Waveform Viewer: EPWave

---

## Project Structure

```text
VLSI-Design-of-FIR-Filter-for-DSP-Applications
│
├── MATLAB
│   └── coefficient_generation.m
│
├── Verilog
│   ├── fir_filter.sv
│   └── fir_tb.sv
│
├── Screenshots
│   ├── matlab_coefficients.png
│   ├── fir_waveform_epwave.png
│   └── eda_playground_simulation.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Working Principle

1. MATLAB generates FIR filter coefficients.
2. Coefficients are implemented in the SystemVerilog FIR architecture.
3. Input samples are applied through the testbench.
4. The FIR filter performs weighted accumulation using delay registers.
5. Output is observed through waveform simulation.
6. EPWave is used to verify filter response.

---

## Simulation Results

### MATLAB Coefficient Generation

The FIR coefficients were successfully generated using MATLAB Online.

### FIR Filter Simulation

The SystemVerilog implementation was simulated successfully using EDA Playground.

### Waveform Verification

The output waveform confirmed correct FIR filtering behavior for varying input samples.

---

## Area, Speed and Power Analysis

### Area

The design uses:

* 8 delay registers
* Fixed coefficient multipliers
* Accumulator logic

### Speed

The FIR filter processes one input sample per clock cycle and operates synchronously with the system clock.

### Power

The architecture uses a limited number of registers and arithmetic blocks, making it suitable for low-resource DSP applications.

---

## Screenshots

### MATLAB Coefficient Generation

![MATLAB](Screenshots/matlab_coefficients.png)

### EPWave Waveform Output

![Waveform](Screenshots/fir_waveform_epwave.png)

### EDA Playground Simulation

![Simulation](Screenshots/eda_playground_simulation.png)

---

## Author

MUZAHID BASHA SHAIK

Digital Electronics & VLSI Intern
