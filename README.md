# 3-Process Traffic Light Controller (FSM)

A robust, industry-standard 3-Process Finite State Machine (FSM) Traffic Light Controller designed in Verilog HDL. The system safely manages a two-way intersection (North-South Main Street and East-West Side Street) based on a vehicle detection sensor input.

## Features
- **3-Process FSM Architecture:** Complete separation of sequential state registers, next-state combinational logic, and output logic to ensure glitch-free operation.
- **Sensor-Driven Transitions:** Dynamically transitions to the side street only when traffic is detected (`vecsen = 1`) and automatically returns to the main street when clear.
- **Glitch-Free Output Encodings:** Outputs are driven via a 3-bit bus representing [Green, Yellow, Red] conditions per street.

## FSM State Architecture
The controller steps through 4 unified global intersection states:
1. `NS_GREEN` (2'b00): North-South Green, East-West Red. (Default/Reset state)
2. `NS_YELLOW` (2'b01): North-South Yellow, East-West Red.
3. `EW_GREEN` (2'b10): North-South Red, East-West Green.
4. `EW_YELLOW` (2'b11): North-South Red, East-West Yellow.

## Verification & Simulation
The design was compiled and verified using the **Icarus Verilog 12.0** engine and simulated via **EPWave**. 

### Simulation Waveform Analysis
- **0ns - 20ns:** Active-high reset (`rst = 1`) forces the machine safely into `NS_GREEN`.
- **120ns:** `vecsen` transitions to high. On the subsequent rising edge of `clk`, the machine sequences safely from `NS_GREEN` -> `NS_YELLOW` -> `EW_GREEN`.
- **320ns:** `vecsen` drops back to low. The controller seamlessly hands priority back to the main street through `EW_YELLOW` back to `NS_GREEN`.
