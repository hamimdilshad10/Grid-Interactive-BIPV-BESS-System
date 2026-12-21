# Design and Analysis of Grid-Interactive BIPV System Integrated with BESS

Simulation model for building-to-grid (B2G) applications, presented at the 12th IEEE International Conference on Power Electronics, Drives and Energy Systems (PEDES 2026), IIT Guwahati (Dec 2026).

## System Overview
* **BIPV Array:** Two BIPV050-S11 arrays (`40` series modules; `25` and `26` parallel strings, ~101.4 kWp total)
* **MPPT & DC Bus:** Incremental Conductance (INC) MPPT boost converter feeding a regulated 400 V DC bus
* **Energy Storage (BESS):** 240 V, 48 Ah Li-Ion BESS (11.52 kWh) with a bidirectional DC–DC converter
* **Control & Grid Synchronization:** Stateflow-based Energy Management System (EMS) and a full-bridge inverter with dq-frame PI current control and PLL

## Tools Used
* MATLAB R2025a
* Simulink (Specialized Power Systems, Stateflow)

## Files
* `*.slx` – Main Simulink model file
* `figures/` – Power flow waveforms and control schematics *(optional)*

## Publication
* *"Design and Analysis of Grid-Interactive BIPV System Integrated with BESS for Building-to-Grid Applications"*, 12th IEEE International Conference on Power Electronics, Drives and Energy Systems (PEDES 2026), IIT Guwahati, Dec 2026.

## Author
**Hamim Dilshad Hussain**  
B.Tech. Electrical Engineering, NIT Silchar
