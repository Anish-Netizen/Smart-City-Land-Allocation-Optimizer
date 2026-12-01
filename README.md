# Wind-Aware Smart City Land Allocation Optimizer

A spatial matrix modeling and heuristic optimization engine developed during a Research Internship at **Tata Steel (Tatanagar, Jharkhand)** to minimize urban Air Quality Index (AQI) exposure through strategic land-use planning.

---

## Overview
Urban and industrial expansion often places high-emission zones upwind of residential and ecological areas, amplifying peak pollution levels. This project models a **100×100 spatial grid** across **5 distinct land-use zones**, simulating prevailing wind vectors and environmental dispersion multipliers to find optimal zone arrangements that reduce overall and peak AQI.

---

## Key Features & Methodology

### 1. Baseline Data & Zone Modeling
* **Data Source:** Extracted Central Pollution Control Board (CPCB) environmental datasets across 5 geographic classifications, aggregating 13 hourly variables into normalized seasonal baseline metrics.
* **Zone Parameters:** Configured baseline AQI values, dispersion impact multipliers, and minimum land allocation constraints:
  * **Forest:** Baseline AQI `40` | Impact Multiplier `0.5` | Min Share `25%`
  * **Agriculture:** Baseline AQI `55` | Impact Multiplier `0.7` | Min Share `15%`
  * **Urban:** Baseline AQI `115` | Impact Multiplier `1.0` | Min Share `25%`
  * **Industrial:** Baseline AQI `180` | Impact Multiplier `1.4` | Min Share `10%`
  * **Mining:** Baseline AQI `165` | Impact Multiplier `1.3` | Min Share `5%`

### 2. Spatial Wind-Vector Simulation
* Simulates directional wind dispersion across a **100×100 cell matrix**, dynamically recalculating local AQI shifts based on upwind emission sources and downwind buffer zones (such as forest belts).

### 3. Heuristic Optimization Engine
* Implements a custom iterative **cell-swapping heuristic algorithm** using **9-cell local neighborhood averaging** to systematically relocate high-impact zones away from wind corridors and expand low-AQI urban clusters while strictly preserving minimum land-use quotas.

---

## Results & Validation
* **Quantifiable AQI Reduction:** Demonstrated measurable drops in both **Peak AQI** and **Mean City-Wide AQI**, alongside a significant expansion of safe, low-AQI habitable zones compared to randomized layouts.
* **Industry Validation:** Presented and validated before a senior technical panel at **Tata Steel**.

---

## Tech Stack
* **Language:** Python 3
* **Libraries:** NumPy, SciPy, Matplotlib
* **Environment:** Google Colab / Jupyter Notebook (`SmartCityFinal.ipynb`)

---

## How to Run
1. Open `SmartCityFinal.ipynb` directly in **Google Colab** (using the badge at the top of the notebook) or clone this repository locally:
   ```bash
   git clone https://github.com<your-username>/Smart-City-Land-Allocation-Optimizer.git
   ```
2. Install dependencies:
   ```bash
   pip install numpy scipy matplotlib
   ```
3. Run all cells in `SmartCityFinal.ipynb` to generate the baseline heatmaps, wind-dispersion simulations, and optimized land-allocation grids.

---

## Author
**Anish Chattopadhyay**  
B.E. Production Engineering, Jadavpur University  
[LinkedIn](https://www.linkedin.com/in/anish-chattopadhyay-9802b6285/) • [GitHub](https://github.com/Anish-Netizen)
