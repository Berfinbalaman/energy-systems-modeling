# Energy Systems Modeling & Thermodynamic Simulation

This repository contains thermodynamic modeling, building energy simulation, and Excel-based heating load calculation projects developed using **MATLAB (with NIST REFPROP)**, **EnergyPlus**, and **Microsoft Excel**. The main focus is evaluating energy efficiency, system utilization ratios, thermal loads, and economic performance in thermal and building energy systems.

---

## 📂 Repository Contents

### 1. Cogeneration (CHP) System Thermodynamic & Economic Modeling (`MATLAB`)
- **Files:** `ornek10revize.m` (and associated MATLAB scripts)
- **Tools:** MATLAB, NIST REFPROP (`refpropm`)
- **Overview:** A thermodynamic and economic simulation of a dual-turbine Combined Heat and Power (CHP) cogeneration plant. The model calculates state-point properties, mass/energy balances, net power output, process heat generation, utilization ratio ($\varepsilon_u$), and hourly operating profit based on natural gas consumption and electricity/thermal energy tariffs.

---

### 2. Building Energy Simulation (`EnergyPlus`)
- **Files:** `proje 1.idf`
- **Tools:** EnergyPlus v26.1
- **Overview:** A single-zone building energy model created to simulate thermal loads, HVAC system behavior, and annual energy consumption profiles under dynamic weather conditions.

---

### 3. Heat Load & Monthly Heating Energy Demand Calculations (`Excel`)
- **Files:** `heat_load_calculation_sheet.xlsx`, `monthly_heating_energy_demand_calculation_table.xlsx`
- **Tools:** Microsoft Excel
- **Overview:** Excel-based thermal load and annual heating energy demand calculations for a single-zone space following TS 825 methodology.
  - **`heat_load_calculation_sheet.xlsx`:** Room heat loss calculation based on building envelope components (double windows `ÇP`, external door `DK`, external walls `DD`, ceiling `Ta`, and floor `Dö`) including directional, height, and combined allowance factors ($Z = 1.12$).
  - **`monthly_heating_energy_demand_calculation_table.xlsx`:** Monthly heating energy demand calculation using specific heat loss ($H$), internal heat gains ($\Phi_i$), solar heat gains ($\Phi_s$), gain-to-loss ratio (`KKO`), and utilization factor ($\eta$).

#### Key Results

| Parameter | Value |
| --- | --- |
| Design Temperature Difference ($\Delta T$) | 16.1 K (12 K for floor) |
| Base Transmission Heat Loss ($Q_0$) | 858.45 W |
| Total Design Heat Load ($Q_{\text{total}}$) | 1,814.66 W |
| Specific Heat Loss ($H$) | 112.7 W/K |
| Annual Heating Energy Demand | 4,070.37 kWh/year |

*(Note: January solar heat gain of 152.96 W is entered directly from hand calculations.)*

---

## 🛠️ Prerequisites & Usage

- **MATLAB & REFPROP:** To run the `.m` thermodynamic scripts, ensure that NIST REFPROP is installed and properly linked to your MATLAB environment via the `refpropm` function.
- **EnergyPlus:** Open `proje 1.idf` using EnergyPlus (v26.1 or compatible) along with an appropriate `.epw` weather file to execute the building thermal load simulations.
- **Microsoft Excel:** Open `heat_load_calculation_sheet.xlsx` and `monthly_heating_energy_demand_calculation_table.xlsx` in Microsoft Excel or any compatible spreadsheet software (e.g., LibreOffice Calc) to inspect formulas and results.
