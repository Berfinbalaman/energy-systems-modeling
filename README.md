# Energy Systems Modeling & Thermodynamic Simulation

This repository contains thermodynamic modeling, parametric optimization, and building energy simulation projects developed using **MATLAB (with NIST REFPROP)** and **EnergyPlus**. The main focus is evaluating energy efficiency, system utilization ratios, and economic performance in thermal and building energy systems.

---

## 📂 Repository Contents

### 1. Cogeneration (CHP) System Thermodynamic & Economic Modeling (`MATLAB`)
* **Files:** `ornek10revize.m` (and associated MATLAB scripts)
* **Tools:** MATLAB, NIST REFPROP (`refpropm`)
* **Overview:** A thermodynamic and economic simulation of a dual-turbine Combined Heat and Power (CHP) cogeneration plant. The model calculates state-point properties, mass/energy balances, net power output, process heat generation, utilization ratio ($\varepsilon_u$), and hourly operating profit based on natural gas consumption and electricity/thermal energy tariffs.

#### 📊 Parametric Analysis Results
To evaluate system performance under varying operating conditions, parametric analyses were conducted for turbine inlet temperature and boiler/turbine inlet pressure:

##### Effect of Turbine Inlet Temperature (`temperature_effect.png`)
![Temperature Effect on Profit and Utilization Ratio](temperature_effect.png)
* **Scope:** Evaluates system response across inlet temperatures ranging from **600°C to 800°C**.
* **Key Findings:** Increasing the turbine inlet temperature significantly enhances the thermal efficiency of the cycle. Both the **Utilization Ratio (%)** (rising from ~82.6% to ~83.8%) and the **Hourly Operating Profit (TL/h)** (increasing from ~16,600 TL/h to ~24,400 TL/h) show a strong positive linear trend.

##### Effect of Inlet Pressure (`Pressure_effect.png`)
![Pressure Effect on Profit and Utilization Ratio](Pressure_effect.png)
* **Scope:** Evaluates system response across operating pressures ranging from **4000 kPa to 8000 kPa**.
* **Key Findings:** Higher inlet pressure improves specific work output and overall energy utilization. As pressure increases from 4000 kPa to 8000 kPa, the **Utilization Ratio (%)** improves steadily from ~82.63% to ~83.31%, while **Hourly Operating Profit (TL/h)** rises from ~15,100 TL/h to ~21,600 TL/h.

---

### 2. Building Energy Simulation (`EnergyPlus`)
* **Files:** `proje 1.idf`
* **Tools:** EnergyPlus v26.1
* **Overview:** A single-zone building energy model created to simulate thermal loads, HVAC system behavior, and annual energy consumption profiles under dynamic weather conditions.

---

## 🛠️ Prerequisites & Usage

* **MATLAB & REFPROP:** To run the `.m` thermodynamic scripts, ensure that NIST REFPROP is installed and properly linked to your MATLAB environment via the `refpropm` function.
* **EnergyPlus:** Open `proje 1.idf` using EnergyPlus (v26.1 or compatible) along with an appropriate `.epw` weather file to execute the building thermal load simulations.
* **Note on File Paths:** Make sure `temperature_effect.png` and `Pressure_effect.png` are uploaded to the root directory of the repository (alongside `README.md`) so the images render properly.
