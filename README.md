# Rotary-Wing Aerodynamics Course Project — Tiltrotor Helicopter
## Milestone 3: Final Tiltrotor Design and End-to-End Mission Demonstration

**Team Number:** 9 (`TR-9` Frozen Regional VTOL Tiltrotor)  
**Team Lead:** Aryan Meena (**23B0074**) [40% Lead Share]  \n**Team Members:** Aakanksha Patel (**23B0031**) [30% Share], Ayush Bhaskar (**23B0015**) [30% Share]  
**Course:** Rotary-Wing Aerodynamics  
**Primary Deliverable Notebook:** [`milestone3.ipynb`](milestone3.ipynb)  
**Consolidated Slide Deck:** [`Milestone3_Team9_Final.pptx`](Milestone3_Team9_Final.pptx)  

---

## 1. Executive Summary & Master Notebook Structure

The primary code submission for this project is **[`milestone3.ipynb`](milestone3.ipynb)**. It is a single, self-contained interactive Jupyter Notebook that preserves the complete development trajectory of the `TR-9` aircraft across all three project milestones:

| Notebook Cells | Project Milestone | Scope & Physical Engineering Models | Key Outputs |
| :--- | :--- | :--- | :--- |
| **Cells 0 – 3** | **Milestone 1** | Initial sizing, multi-$Re$ Boeing-Vertol VR-12 XFOIL polar interpolation, Viterna–Corrigan post-stall model, axial BEMT, and hover Figure of Merit ($FM$). | Initial vehicle gross weight sizing ($6,800\text{ kg}$), rotor radius ($R = 4.60\text{ m}$), axial thrust and hover power. |
| **Cells 4 – 23** | **Milestone 2** | Counter-rotating edgewise BEMT, Pitt–Peters dynamic wake skewing, Gormont (1973) 3D radial-flow stall delay, 6-DOF aircraft equilibrium trim solver, initial baseline conversion corridor sweeps, and transition test gates. | Rotor hub force/moment databases, baseline 475-point conversion corridor ($65/475$ feasible), and initial outbound/inbound transition trajectories. |
| **Cells 24 – 35** | **Milestone 3** *(New)* | Final frozen `TR-9` configuration, hub-CG pivot realignment, 360 rpm cruise speed, scheduled 20° flaperons, altitude-lapsing turboshaft propulsion, part-load SFC law, expanded 475-point conversion corridor ($170/475$ feasible), and full 750 km VTOL mission simulation. | 3-view engineering schematic, all Section 1–5 tables, 475-state corridor map, 6-panel mission telemetry dashboard, and whole-mission feasibility margin audits. |

All cells in [`milestone3.ipynb`](milestone3.ipynb) execute with **0 errors**, rendering all figures inline via `matplotlib` and saving publication-grade PNGs to [`milestone3_figures/`](milestone3_figures/) and precomputed datasets to [`results/`](results/).

---

## 2. What Was Added in Milestone 3 (After Milestone 1 & 2) and Why

Milestone 3 extends the aeromechanics and trim models developed in Milestones 1 and 2 to freeze the final aircraft design and prove end-to-end mission feasibility. The key additions and their physical justifications are detailed below:

### 2.1 Co-located Nacelle Pivot & Center of Gravity (Longitudinal Trim Authority)
* **Problem in Milestone 2:** In Milestone 2, the wingtip nacelle pivot was located at $x_{\text{hub}} = 6.10\text{ m}$ while the aircraft center of gravity was at $x_{\text{CG}} = 4.90\text{ m}$ (a $+1.20\text{ m}$ forward hub offset). In hover ($\theta_{\text{nac}} = 90^\circ$), the $66.7\text{ kN}$ rotor thrust generated a massive $+80.0\text{ kN}\cdot\text{m}$ nose-up pitching moment about the CG. The 6-DOF trim solver was forced to saturate cyclic flapping ($\theta_{1s} \approx -12^\circ$) and elevator deflection ($\delta_e \approx -25^\circ$), causing **86.3%** of the conversion corridor to fail trim convergence ($65/475 = 13.7\%$ feasible).
* **Milestone 3 Solution:** The wing layout and fuselage cabin were adjusted so that the nacelle pivot sits only $0.10\text{ m}$ ahead of the hover CG ($x_{\text{hub}} = 6.10\text{ m}$, $x_{\text{CG}} = 6.20\text{ m}$ in hover, shifting to $6.16\text{ m}$ in airplane mode). This reduced the hover hub pitching moment by **92%** (from $+87.4\text{ kN}\cdot\text{m}$ to $+6.7\text{ kN}\cdot\text{m}$), completely eliminating control saturation throughout conversion ($|\theta_{1s}| \le 2.5^\circ$, $|\delta_e| \le 5.8^\circ$).

### 2.2 Proprotor Cruise RPM & Twist Refinement (Blade Stall Elimination)
* **Problem in Milestone 2:** Milestone 2 dropped cruise proprotor speed to $200\text{ rpm}$ ($37\%$ of hover RPM). At the design cruise speed of $111.1\text{ m/s}$ ($400\text{ km/h}$), the blade advance ratio $\mu = V / (\Omega R)$ spiked, pushing outer blade sections into severe aerodynamic stall ($C_l > 1.4$) and lowering propulsive efficiency to $\eta_p \approx 0.58$, which artificially inflated required vehicle MTOW to $7,428\text{ kg}$.
* **Milestone 3 Solution:** Cruise proprotor speed was refined to **$360\text{ rpm}$** ($67.3\%$ of hover RPM), holding advance ratio below $\mu = 0.64$ and advancing tip Mach to $M_{\text{tip}} = 0.616$. Combined with $-35.0^\circ$ linear blade twist and a $0.17R$ ($0.782\text{ m}$) root cutout, this eliminated blade stall, raised propulsive efficiency to **$\eta_p = 0.834$**, lowered cruise shaft power to **$1,082.6\text{ kW}$**, and reduced structural MTOW to **$6,800\text{ kg}$**.

### 2.3 Scheduled 20° Conversion Flaperons & Download Modeling
* **Wing Flaperon Scheduling:** In transition flight, wing flaperons are scheduled as $\delta_f = 20^\circ \sin(\theta_{\text{nac}})$. This deflection increases maximum wing lift coefficient from $C_{L,\max} = 1.38$ (clean) to $1.65$, reducing the 1g sea-level stall speed from $42.8\text{ m/s}$ to **$39.2\text{ m/s}$** and providing a generous lift buffer during low-speed conversion.
* **Fountain Download:** An empirical 5.2% hover fountain download ($F_{\text{DL}} = 0.052\, T \sin^2\theta_{\text{nac}} e^{-V/22}$) is integrated into hover power demand ($+116\text{ kW}$ at SL) and decays exponentially as forward translational lift washes out the downward impingement.

### 2.4 Expanded 475-State Speed–Nacelle Conversion Corridor (2.62× Wider)
* Combining the hub-CG alignment, 360 rpm cruise speed, and scheduled flaperons expanded the verified 500 m ISA conversion corridor from **65 / 475** ($13.7\%$) in Milestone 2 to **170 / 475** (**$35.8\%$**) in Milestone 3.
* The conversion corridor provides a wide **$55\text{ to }70\text{ m/s}$** speed margin across mid-tilt angles ($30^\circ \le \theta_{\text{nac}} \le 60^\circ$), bounded on the left by wing stall and on the right by advancing tip Mach ($M_{\text{tip}} > 0.850$).

### 2.5 Turboshaft Altitude Lapse & Part-Load Fuel Burn (SFC) Model
* **Propulsion Lapse:** Twin turboshafts ($2 \times 2,150\text{ kW} = 4,300\text{ kW}$ installed SL) lapse with atmospheric density and temperature: $P_{\text{thermo}}(h) = P_{\text{SL}} (\rho/\rho_0)^{0.95} \sqrt{T/T_0}$. Shaft power delivered to the proprotors is capped at **$4,050\text{ kW}$** by the mechanical gearbox torque limit ($\eta_{\text{gb}} = 0.96$).
* **Part-Load SFC Law:** Turboshaft thermal efficiency droop at low throttle is modeled via $\text{SFC} = 0.255 \cdot (0.82 + 0.18/\chi)\text{ kg/(kW}\cdot\text{h)}$, where $\chi = P_{\text{req}} / P_{\text{avail}}$. This increases cruise SFC from the rated $0.255$ to $\approx 0.34\text{ kg/(kW}\cdot\text{h)}$ at ~35% cruise power, ensuring realistic fuel consumption.

### 2.6 Complete 750 km End-to-End VTOL Mission Simulation
Milestone 3 implements a full time-marching simulation across all 5 flight segments plus a 20-minute loiter reserve under a continuous **$4.0\text{ m/s}$ headwind**:
1. **Segment 1 — Takeoff & Hover Climb:** 0 to 400 m, 3.5 min, peak power $1,858.0\text{ kW}$ at MTOW ($6,800\text{ kg}$).
2. **Segment 2 — Outbound Conversion:** 400 to 550 m, accelerating from 12 to 92 m/s over 90 s, nacelles tilt $88^\circ \to 0^\circ$, burns $12.1\text{ kg}$ fuel.
3. **Segment 3 — Airplane Cruise:** Climb to 3,000 m ISA, steady cruise at $111.1\text{ m/s}$ TAS ($107.1\text{ m/s}$ GS), descent to 550 m, burns $715.8\text{ kg}$ fuel over $725.0\text{ km}$ ground distance.
4. **Segment 4 — Inbound Reconversion:** 550 to 480 m, decelerating from 58 to 14 m/s over 135 s, nacelles tilt $0^\circ \to 90^\circ$, burns $12.8\text{ kg}$ fuel.
5. **Segment 5 — Descent & Vertical Landing:** 480 to 0 m, vertical touchdown at $6,008\text{ kg}$ gross weight, leaving **$308.3\text{ kg}$** landing fuel ($+198.3\text{ kg}$ surplus above the $110.0\text{ kg}$ protected reserve).
* **All 6 Physical Limit Margins Audited (157/157 steps feasible):** Fuel reserve, shaft power, rotor blade stall, advancing tip Mach, wing stall, and control travel remain strictly positive throughout the mission.

---

## 3. Final Aircraft Design Summary (`TR-9`)

| Parameter Group | Design Parameter | Final Value | Units | Notes / Source |
| :--- | :--- | :--- | :--- | :--- |
| **Mass Breakdown** | Design MTOW / Empty Mass | **6,800 / 4,200** | kg | Sized for 1,000 km still-air range ($f_{\text{empty}} = 0.618$) |
| | Design Payload / Usable Fuel | **1,500 / 1,100** | kg | 10% tank reserve ($110\text{ kg}$); $990\text{ kg}$ mission-usable |
| **Proprotors** | Count × Blades / Radius $R$ | **2 × 3 / 4.60** | – / m | Counter-rotating; disk area $2A = 132.95\text{ m}^2$ ($DL = 502\text{ N/m}^2$) |
| | Root Chord / Taper / Solidity $\sigma$ | **0.50 / 0.75 / 0.091** | m / – / – | $c_{\text{tip}} = 0.375\text{ m}$; thrust-weighted solidity |
| | Linear Twist $\theta_{\text{tw}}$ / Root Cutout | **−35.0 / 0.782 (0.17R)** | deg / m | Balances hover $FM$ ($0.689$) and cruise $\eta_p$ ($0.834$) |
| | Blade Airfoil Section | **Boeing-Vertol VR-12** | – | Multi-$Re$ XFOIL polars + Viterna + Gormont 3D stall |
| | Rotor Speed (Hover / Cruise) | **535 / 360** | rpm | $V_{\text{tip}} = 257.7\text{ m/s}$ hover ($M=0.757$); $173.4\text{ m/s}$ cruise ($67.3\%$) |
| **Main Wing** | Area $S$ / Span $b$ / Aspect Ratio | **43.0 / 20.00 / 9.30** | m² / m / – | NACA 23015; $W/S = 1,551\text{ N/m}^2$; $\lambda_w = 0.65$; $e = 0.80$ |
| | Incidence $i_w$ / Scheduled Flaperon | **3.5 / 20.0 sin $\theta_{\text{nac}}$** | deg | $C_{L,\max} = 1.38$ clean $\to 1.65$ conversion; $C_{D0} = 0.028$ |
| **Empennage** | Horizontal Tail $S_{\text{ht}}$ / Arm $l_{\text{ht}}$ | **9.80 / 7.60** | m² / m | NACA 0012, $AR_{\text{ht}} = 4.2$, $V_H = 0.80$, $x_{\text{ac,ht}} = 13.80\text{ m}$ |
| | Vertical Tail $S_{\text{vt}}$ / Arm $l_{\text{vt}}$ | **4.60 / 7.40** | m² / m | NACA 0012, $AR_{\text{vt}} = 1.6$, $V_V = 0.039$, $x_{\text{ac,vt}} = 13.60\text{ m}$ |
| **Propulsion** | Installed SL Power / Gearbox Cap | **4,300 (2×2,150) / 4,050** | kW | ISA lapse $(\rho/\rho_0)^{0.95}\sqrt{T/T_0}$; $\eta_{\text{gb}} = 0.96$; OEI capable |
| | Rated $\text{SFC}_0$ & Part-Load Law | **0.255 · (0.82 + 0.18/χ)** | kg/(kW·h) | Includes accessory idle power & low-load thermal droop |
| **Layout & CG** | CG Station (Helo / Air) & Hub | **6.20 / 6.16 ; $x_{\text{hub}} = 6.10$** | m aft nose | Pivot 0.10 m fwd of hover CG, $z_{\text{hub}} = -0.85\text{ m}$ (above CG) |
| **Controls** | Nacelle / Collective / Cyclic / Elev | **[0, 95] / [−4, 48] / ±12 / ±25** | deg | Max tilt rate $3.0^\circ/\text{s}$; cyclic washed out as $\theta_{\text{nac}} \to 0^\circ$ |

---

## 4. How to Reproduce All Results

### 4.1 Environment Setup
In a Python 3.10+ virtual environment:
```bash
pip install -r requirements.txt
```
*(Dependencies: `numpy>=1.24`, `scipy>=1.10`, `pandas>=2.0`, `matplotlib>=3.7`, `pyyaml>=6.0`, `ipykernel`, `python-pptx`)*

### 4.2 Running the Master Notebook
Launch Jupyter:
```bash
jupyter notebook milestone3.ipynb
```
Select **Kernel $\to$ Restart & Run All**.
* **Cells 0–23:** Execute Milestone 1 & 2 physics models and verification tests.
* **Cells 24–35:** Execute Milestone 3, computing all performance curves, corridor maps, and the 750 km VTOL mission simulation, displaying all tables and figures inline.

### 4.3 100% Standalone Notebook Execution & Outputs
All physical calculations, numerical trim solvers, mission simulations, tables, and figures execute entirely inside [`milestone3.ipynb`](milestone3.ipynb) with zero external script dependencies:
* Precomputed numerical CSV datasets and summary JSON files are automatically saved to [`results/`](results/) for instant verification.
* High-resolution publication figures are rendered inline and exported directly to [`milestone3_figures/`](milestone3_figures/).
* The final presentation ([`Milestone3_Team9_Final.pptx`](Milestone3_Team9_Final.pptx)) is submitted separately per course instructions.
* The clean code submission package ([`Team9_Milestone3_CodePackage.zip`](Team9_Milestone3_CodePackage.zip)) is **12.54 MB** (strictly `< 20 MB`).

---

## 5. File & Directory Organization

```
Team9_Milestone3_CodePackage.zip (12.54 MB, < 20 MB Submission Package)
├── README.md                           # This technical overview and execution guide
├── requirements.txt                    # Pinned Python package dependencies (numpy, scipy, pandas, matplotlib)
├── milestone3.ipynb                    # Master Jupyter Notebook (100% self-contained physics & mission solvers)
│
├── airfoils/                           # Aerodynamic polar tables
│   ├── vr12_polar_re*.csv              # Boeing-Vertol VR-12 multi-Reynolds XFOIL polars
│   └── naca0012_polar.csv              # Empennage section polar
│
├── results/                            # Precomputed CSV tables & mission JSON metrics
│   ├── sec3_1_hover_cruise_table.csv
│   ├── sec3_2_conversion_corridor_final.csv
│   ├── sec3_3_operating_limits.csv
│   ├── sec3_4_tiltrotor_comparison.csv
│   ├── sec4_2_mission_telemetry.csv
│   ├── sec4_2_segment_summary.csv
│   ├── sec4_3_limit_checks.csv
│   ├── performance_summary.json
│   └── mission_summary_metrics.json
│
└── milestone3_figures/                 # Publication-grade PNG figures generated inline by milestone3.ipynb
    ├── fig_1_1_final_aircraft_schematic.png
    ├── fig_2_2_integrated_workflow.png
    ├── fig_3_1a_hover_performance.png
    ├── fig_3_1b_cruise_performance.png
    ├── fig_3_2_conversion_corridor.png
    ├── fig_4_2_combined_mission_dashboard.png
    ├── fig_4_2a_p1_altitude.png
    ├── fig_4_2a_p2_speed_dist.png
    ├── fig_4_2a_p3_mass_fuel.png
    ├── fig_4_2b_p1_nacelle_rpm.png
    ├── fig_4_2b_p2_power.png
    ├── fig_4_2b_p3_margins.png
    └── fig_4_3_normalized_margins.png
```

---

## 6. Course Requirement Compliance Summary

| # | Course Requirement | Target Value | Final TR-9 Result | Compliance Status | Evidence in Deliverables |
| :-: | :--- | :--- | :--- | :---: | :--- |
| **1** | Design payload capacity | $1,500\text{ kg}$ | **$1,500\text{ kg}$** | **Achieved** | Carried door-to-door across full 750 km VTOL mission (Sec. 1.2, 4.1) |
| **2** | Still-air range (10% reserve) | $\ge 1,000\text{ km}$ | **$1,248\text{ km}$** (best) / **$1,105\text{ km}$** (400 km/h) | **Achieved** | At 3,000 m ISA with $990\text{ kg}$ usable fuel (Sec. 3.1) |
| **3** | Design cruise speed (3,000 m) | $400\text{ km/h}$ ($111.1\text{ m/s}$) | **$400\text{ km/h}$** ($111.1\text{ m/s}$) | **Achieved** | $P_{\text{req}} = 1,082.6\text{ kW} \ll P_{\text{avail}} = 3,128\text{ kW}$; $\eta_p = 0.834$ (Sec. 3.1) |
| **4** | Max level airspeed capability | $\ge 450\text{ km/h}$ ($125.0\text{ m/s}$) | **$481\text{ km/h}$** ($133.6\text{ m/s}$) | **Achieved** | Level flight trimmed up to collective limit at 3,000 m (Sec. 3.1, 3.3) |
| **5** | OGE hover ceiling (MTOW, ISA) | $\ge 2,000\text{ m}$ | **$7,400\text{ m}$ OGE** ($8,800\text{ m}$ IGE) | **Achieved** | Low disk loading ($502\text{ N/m}^2$) & OEI-sized power (Sec. 3.1, 3.3) |
| **6** | Airplane service ceiling | $\ge 7,000\text{ m}$ | **$11,500\text{ m}$** | **Achieved** | $\ge 100\text{ kW}$ excess climb power at 85 m/s (Sec. 3.3) |
| **7** | 750 km VTOL mission + reserve | Feasible with $\ge 110\text{ kg}$ reserve | **$308.3\text{ kg}$** landing fuel ($+198.3\text{ kg}$ surplus) | **Achieved** | 4.0 m/s continuous headwind; 157/157 steps feasible (Sec. 4.2–4.3) |


---

## 7. Submission Note & Acknowledgements

### 7.1 Submission Note
> **Note on Individual Submission:** This submission represents my independently completed version of the team assignment. Due to coordination difficulties arising during the ongoing placement season, I proceeded with the work individually to ensure timely completion rather than delay the submission. The analysis, implementation, engineering decisions, and verification presented in this submission were carried out independently by me.

### 7.2 Acknowledgements

#### Course Instruction & Guidance
* **Course Instructor and Teaching Assistants, Rotary-Wing Aerodynamics** — for their valuable feedback during Milestones 1 and 2, which helped guide the refinement of hub-CG trim conditions and cruise RPM selection.

#### Open-Source Software & Data
* **Python Scientific Ecosystem** — NumPy, SciPy (`scipy.optimize.least_squares` and `brentq`), Pandas, Matplotlib, and PyYAML for numerical computation, data processing, visualization, and computational workflows.
* **UIUC Applied Aerodynamics Group / XFOIL** — for providing baseline Boeing-Vertol VR-12 and NACA airfoil section aerodynamic polars.

#### Generative AI Disclosure
* Generative AI tools were used as an assistance tool during the project, primarily to translate engineering data, equations, and design requirements into Python code and computational workflows.
* AI assistance was also used to explore design alternatives, support preliminary engineering decisions, generate and refine code, and assist with data processing and visualization.
* The code, physical models, engineering assumptions, design choices, and numerical results were independently reviewed and verified by me. All final engineering judgments and conclusions are my own.
