# ICMTC 2026 Multi-Mission Fixed-Wing UAV — Skywalker V8

[![Competition](https://img.shields.io/badge/ICMTC%202026-UAVC--9%20Fixed%20Wing-0369a1.svg)](#)
[![Airfoil Analysis](https://img.shields.io/badge/XFLR5-NACA%204415%20vs%20E423-1d4ed8.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Aerodynamic trade study, potential-flow & thin-airfoil mathematical formulation, wing/empennage sizing, and structural spar design for a multi-mission fixed-wing UAV engineered for the **10th International Competition of the Military Technical College (ICMTC 2026 — Fixed Wing Challenge UAVC-9)**.

**Authors:** Fatema Tamer & Felopater Edwar Aziz Rezkallah — *Aerospace Engineering, E-JUST*

---

## Mission & Operational Envelope

| Requirement | ICMTC UAVC-9 Specification |
| :--- | :--- |
| **Mission 1 (Rapid Assist)** | Heavy payload delivery ($\ge 0.5\text{ kg}$ increments) above $50\text{ m}$ AGL with cylindrical obstacle avoidance ($r = 5\text{–}10\text{ m}$) |
| **Mission 2 (Stamina)** | Endurance & range optimization carrying a fixed $1\text{ kg}$ ($10 \times 10 \times 10\text{ cm}$) internal payload |
| **Takeoff & Landing** | Strictly within a $30 \times 30\text{ m}$ runway box (Rule 4.2.2) |
| **Weather Resilience** | Sustained flight in $10\text{ m/s}$ wind, gusting to **$15\text{ m/s}$**; $8\text{ m/s}$ crosswind gusts (Rule 4.2.4) |
| **MTOW & Airspeed** | $\text{MTOW} \le 10.0\text{ kg}$, $V_{\max} \le 90\text{ m/s}$ |

---

## Airfoil Trade Study: `NACA 4415` vs. `Eppler E423`

Using XFLR5 viscous polars and thin-airfoil Fourier analysis:

| Metric | Eppler E423 | NACA 4415 | Design Implication |
| :--- | :--- | :--- | :--- |
| **Peak Lift ($C_{L,\max}$)** | $\approx 1.9$ | $\approx 1.05$ | E423 excels in extreme short-field heavy lift; NACA 4415 safely lifts up to $10\text{ kg}$ MTOW in $30\text{ m}$ |
| **Cruise Drag ($C_D$ at $C_L \approx 1.0$)** | $\approx 0.08$ | **$0.020\text{–}0.022$** | NACA 4415 yields superior endurance ($C_L^{3/2}/C_D$) and range ($C_L/C_D$) for Mission 2 |
| **Pitching Moment ($C_{m,ac}$)** | $-0.22 \text{ to } -0.25$ | **$-0.0922$** | NACA 4415 prevents severe nose-down aeroelastic twist in $15\text{ m/s}$ gusts with lower trim drag |

### XFLR5 Experimental Polars & Pressure Distribution
![Drag Polar Comparison](figures/drag_polar_comparison.png)
![E423 Pressure Distribution](figures/e423_pressure_distribution.png)
![XFLR5 Polars](figures/e423_xflr5_polars.png)

---

## Repository Structure

```text
ICMTC-2026-Skywalker-V8-UAV/
├── docs/
│   ├── ICMTC_2026_UAV_Master_Design_Report.md
│   ├── Skywalker_V8_Aerodynamics_and_Engineering_Datasheet.md
│   ├── Complete_UAV_Aircraft_Sizing_and_Integration_Guide.md
│   └── UAV_Airfoil_Mathematical_Manual_EN.md
├── figures/
│   ├── drag_polar_comparison.png
│   ├── e423_pressure_distribution.png
│   ├── e423_xflr5_polars.png
│   └── boundary_layer_transition.png
├── LICENSE
└── README.md
```
