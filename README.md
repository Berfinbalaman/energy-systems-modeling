# Energy Systems Modeling & Thermodynamic Simulation

This repository contains computational models, thermodynamic cycle analyses, and energy simulation workflows developed during my B.Sc. in Mechanical Engineering.

---

## 1. High-Efficiency Combined Heat and Power (CHP) Cogeneration Plant
**Tools:** `MATLAB` | `NIST REFPROP (refpropm)` | `Python`

Thermodynamic state-point modeling, energy/exergy balance calculations, and operating cost-benefit analysis of a high-efficiency cogeneration plant. The model evaluates hourly profit (`TL/h`) and energy utilization factor (`%`) across varying turbine inlet temperatures (`K`) under both **actual efficiency** and **isentropic efficiency** conditions.

### Key Results & Parametric Analysis

| Actual Efficiency Case | Isentropic Efficiency Case |
| :---: | :---: |
| ![Profit & Utilization - Actual Efficiency](chp_profit_utilization_actual.png) | ![Profit & Utilization - Isentropic Efficiency](chp_profit_utilization_isentropic.png) |

* **Parametric Sweep:** Evaluates system performance across inlet temperatures ranging from `673 K` to `1073 K`.
* **Thermodynamic & Economic Coupling:** Integrates real-fluid properties via NIST REFPROP to compute net power output, thermal recovery, utilization ratio, and hourly operating profit.

---

## 2. Single-Zone Building Thermal Load Simulation
**Tools:** `EnergyPlus 26.1`

Dynamic building energy model (`proje 1.idf`) simulating thermal loads, air infiltration, and internal occupancy/equipment schedules for a single-zone structure.
