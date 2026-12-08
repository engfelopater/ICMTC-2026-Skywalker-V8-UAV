# Skywalker V8 UAV: Aerodynamic & Engineering Data Sheet
**Project:** Autonomous Conventional-Tail Fixed-Wing UAV (ICMTC 2026/27)  
**Lead:** Aerodynamics & Mathematical Modeling  
**Primary Airfoil:** Eppler E423 High-Lift System  
**Airframe:** Skywalker V8 Composite Platform  

---

## 1. DESIGN SPECIFICATION SUMMARY

| Discipline | Key Parameter | Engineering Value | Target Sub-Team |
| :--- | :--- | :--- | :--- |
| **Aerodynamics** | Primary Airfoil | **Eppler E423** (High-Lift Undercambered) | CAD & Aero |
| **Geometry** | Total Wingspan ($b$) | **$2350.0 \text{ mm}$** ($2.35 \text{ m}$) | CAD Modeling |
| **Geometry** | Root Chord ($c_r$) / Tip Chord ($c_t$) | **$335.0 \text{ mm}$** / **$230.0 \text{ mm}$** | CAD Modeling |
| **Geometry** | Leading-Edge Sweep ($\Lambda_{LE}$) | **$15.0^\circ$** ($\Delta x_{LE} = 314.8 \text{ mm}$) | CAD Modeling |
| **Aerodynamics** | Root Incidence / Geometric Washout | **$+2.0^\circ$** / **$-2.5^\circ$** (Tip at $-0.5^\circ$) | CAD & Aero |
| **Structures** | Main Carbon Fiber Spar | **$22.0 \text{ mm OD} \times 19.0 \text{ mm ID}$** ($1.5 \text{ mm}$ wall) | Structures |
| **Structures** | Spar Safety Margin ($MS$) at $10 \text{ kg}$, $5.7g$ | **$+0.46$ (Safe, $\sigma_{max} = 308 \text{ MPa} < 450 \text{ MPa}$)** | Structures |
| **Stability** | Horizontal Tail Area ($S_H$) / Arm ($l_H$) | **$0.123 \text{ m}^2$** ($650 \times 190 \text{ mm}$) / **$850 \text{ mm}$** | CAD & Control |
| **Flight Dynamics** | Mission 1 Cruise Speed ($10 \text{ kg}$ MTOW) | **$18.0 \text{ m/s}$** ($65.0 \text{ km/h}$) | Flight Ops / Autopilot |
| **Flight Dynamics** | Mission 2 Loiter Speed ($3.5 \text{ kg}$ Stamina) | **$8.0 \text{ m/s}$** ($28.8 \text{ km/h}$), Sink = $0.61 \text{ m/s}$ | Flight Ops / Autopilot |

---

## 2. THEORETICAL FLUID DYNAMICS (MATHEMATICAL FOUNDATION)

### 2.1 Potential Flow & Laplace Field Equations
Outside the thin viscous boundary layer, the fluid field is governed by the steady, incompressible, inviscid, and irrotational equations:

$$ \nabla \cdot \mathbf{V} = 0 \quad \text{and} \quad \nabla \times \mathbf{V} = \mathbf{0} $$

Since the curl is zero, velocity is the gradient of a potential $\mathbf{V} = \nabla\phi$:

$$ \nabla^2\phi = \frac{\partial^2\phi}{\partial x^2} + \frac{\partial^2\phi}{\partial y^2} + \frac{\partial^2\phi}{\partial z^2} = 0 $$

In 2D cross-sections ($z = x + iy$), the flow is represented by the Complex Potential:

$$ W(z) = \phi(x, y) + i\psi(x, y) \implies \frac{dW}{dz} = u - iv $$

Where $\phi$ represents velocity potential lines and $\psi$ represents streamlines.

### 2.2 Circulation & The Kutta-Joukowski Law
The aerodynamic lift force generated per unit span ($L'$) is strictly proportional to circulation $\Gamma$:

$$ L' = \rho_\infty V_\infty \Gamma \implies C_l = \frac{2\Gamma}{V_\infty c} $$

From the Blasius force integral:

$$ F_x - iF_y = \frac{i\rho_\infty}{2} \oint_C \left(\frac{dW}{dz}\right)^2 dz = -i\rho_\infty V_\infty \Gamma e^{-i\alpha} $$

### 2.3 Viscous Boundary Layer & Skin Friction
Shear drag along the chord is governed by the Von Kármán Momentum Integral:

$$ \frac{d\theta_m}{dx} + (2 + H)\frac{\theta_m}{U_e}\frac{dU_e}{dx} = \frac{C_f}{2} $$

* Laminar skin friction (Blasius): $C_{f,lam} = \frac{1.328}{\sqrt{Re}}$
* Turbulent skin friction (Prandtl-Schlichting): $C_{f,turb} = \frac{0.074}{Re^{0.2}}$

### 2.4 3D Finite Wing Induced Drag
Using Prandtl Lifting-Line Theory for the Skywalker planform ($AR = 8.322$, taper $\lambda = 0.6866$):

$$ C_{Di} = \frac{C_L^2}{\pi \cdot AR \cdot e} = K C_L^2 $$

Where Oswald efficiency factor $e \approx 0.882$, yielding:

$$ K = \frac{1}{\pi \times 8.322 \times 0.882} = \mathbf{0.04337} $$
$$ C_D = C_{D0} + 0.04337 C_L^2 \quad (C_{D0} \approx 0.025 \text{ for E423 system}) $$

---

## 3. WING CAD GEOMETRY & LOFTING SPECIFICATIONS (FOR CAD TEAM)

### 3.1 Planform Dimensions
* **Total Wingspan ($b$):** $2350 \text{ mm}$
* **Semi-Span ($b/2$):** $1175 \text{ mm}$
* **Root Chord ($c_r$):** $335 \text{ mm}$
* **Tip Chord ($c_t$):** $230 \text{ mm}$
* **Planform Area ($S$):** $0.6639 \text{ m}^2$
* **Aspect Ratio ($AR$):** $8.322$
* **Mean Aerodynamic Chord ($\bar{c}$):** $286.1 \text{ mm}$ (located $550.8 \text{ mm}$ from root)
* **Leading Edge Sweep ($\Lambda_{LE}$):** $15.0^\circ$ $\implies$ Tip setback $\Delta x_{LE} = 1175 \times \tan(15^\circ) = \mathbf{314.8 \text{ mm}}$
* **Dihedral Angle ($\Gamma_d$):** $\mathbf{+3.5^\circ}$ applied outward from fuselage pod
* **Winglet Height:** $75.0 \text{ mm}$ vertical blended tip

### 3.2 Aerodynamic Setting Angles
* **Root Incidence ($\alpha_{root}$):** $\mathbf{+2.0^\circ}$ (airfoil rotated nose-up at root).
* **Geometric Washout ($\theta_{twist}$):** $\mathbf{-2.5^\circ}$ linear washdown towards tip.
* **Tip Incidence ($\alpha_{tip}$):** $\mathbf{-0.5^\circ}$ ($+2.0^\circ - 2.5^\circ$).

### 3.3 Eppler E423 Airfoil CAD Coordinates (Scaled for Root & Tip)
Use these exact millimeter values for `Curve Through XYZ Points` in SolidWorks:

| $x/c$ | $y_U/c$ | $y_L/c$ | Root $X$ ($335\text{ mm}$) | Root $Y_U$ ($\text{mm}$) | Root $Y_L$ ($\text{mm}$) | Tip $X$ ($230\text{ mm}$) | Tip $Y_U$ ($\text{mm}$) | Tip $Y_L$ ($\text{mm}$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0.000** | 0.0000 | 0.0000 | **0.0** | **0.00** | **0.00** | **0.0** | **0.00** | **0.00** |
| **0.025** | 0.0415 | -0.0120 | **8.4** | **+13.90** | **-4.02** | **5.8** | **+9.55** | **-2.76** |
| **0.050** | 0.0592 | -0.0154 | **16.8** | **+19.83** | **-5.16** | **11.5** | **+13.62** | **-3.54** |
| **0.100** | 0.0841 | -0.0215 | **33.5** | **+28.17** | **-7.20** | **23.0** | **+19.34** | **-4.95** |
| **0.200** | 0.1180 | -0.0105 | **67.0** | **+39.53** | **-3.52** | **46.0** | **+27.14** | **-2.42** |
| **0.237** | 0.1252 | -0.0007 | **79.4** | **+41.94** | **-0.23** | **54.5** | **+28.80** | **-0.16** |
| **0.300** | 0.1250 | +0.0120 | **100.5** | **+41.88** | **+4.02** | **69.0** | **+28.75** | **+2.76** |
| **0.414** | 0.1190 | +0.0240 | **138.7** | **+39.87** | **+8.04** | **95.2** | **+27.37** | **+5.52** |
| **0.500** | 0.1085 | +0.0380 | **167.5** | **+36.35** | **+12.73** | **115.0** | **+24.96** | **+8.74** |
| **0.600** | 0.0912 | +0.0490 | **201.0** | **+30.55** | **+16.42** | **138.0** | **+20.98** | **+11.27** |
| **0.700** | 0.0715 | +0.0435 | **234.5** | **+23.95** | **+14.57** | **161.0** | **+16.45** | **+10.01** |
| **0.800** | 0.0485 | +0.0310 | **268.0** | **+16.25** | **+10.39** | **184.0** | **+11.16** | **+7.13** |
| **0.900** | 0.0245 | +0.0155 | **301.5** | **+8.21** | **+5.19** | **207.0** | **+5.64** | **+3.57** |
| **1.000** | 0.0000 | 0.0000 | **335.0** | **0.00** | **0.00** | **230.0** | **0.00** | **0.00** |

### 3.4 CAD SolidWorks Modeling Steps
1. **Root Plane ($y = 0$):** Insert Root Curve, scale to $335 \text{ mm}$, rotate by $+2.0^\circ$ around $x = 83.75 \text{ mm}$.
2. **Tip Plane ($y = 1175 \text{ mm}$):** Shift sketch origin back by $\Delta x = 314.8 \text{ mm}$ and up by $\Delta y = 71.9 \text{ mm}$ ($\tan 3.5^\circ$). Insert Tip Curve, scale to $230 \text{ mm}$, rotate by $-0.5^\circ$.
3. **Lofted Boss/Base:** Connect Root to Tip sketches with guide curves along LE and TE.
4. **Control Surfaces (Ailerons):** Spanwise stations $y = 650 \text{ mm}$ to $1100 \text{ mm}$ ($450 \text{ mm}$ span). Aileron chord depth $= 22\%$ local chord.

---

## 4. STRUCTURAL SPAR SIZING & STRESS ANALYSIS (FOR STRUCTURES TEAM)

### 4.1 Ultimate Design Load at 10 kg MTOW
* Maximum Takeoff Mass: $m_{TO} = 10.0 \text{ kg} \implies W = 98.1 \text{ N}$
* Ultimate Load Factor: $n_{ult} = 1.5 \times 3.8g = \mathbf{5.70g}$
* Ultimate Lift: $L_{ult} = 5.70 \times 98.1 \text{ N} = \mathbf{559.17 \text{ N}}$
* Per Semi-Span: $L_{semi} = 279.58 \text{ N}$
* Lift Centroid: $y_{cp} = 0.435(b/2) = 0.511 \text{ m}$
* **Root Bending Moment:**
  $$ M_{max} = L_{semi} \cdot y_{cp} = 279.58 \text{ N} \times 0.511 \text{ m} = \mathbf{142.87 \text{ N}}\cdot\text{m} $$

### 4.2 Verified Main Spar Sizing
To guarantee positive structural safety margin under full payload ($10 \text{ kg}$), the main spar is sized as follows:
* **Selected Spec:** Pultruded 3K Carbon Fiber Tube
* **Outer Diameter ($D_o$):** $\mathbf{22.0 \text{ mm}}$
* **Inner Diameter ($D_i$):** $\mathbf{19.0 \text{ mm}}$ (Wall thickness $= 1.5 \text{ mm}$)
* **Area Moment of Inertia ($I_{xx}$):**
  $$ I_{xx} = \frac{\pi}{64}\left[(0.022)^4 - (0.019)^4\right] = \mathbf{5.102 \times 10^{-9} \text{ m}^4} $$
* **Actual Maximum Bending Stress:**
  $$ \sigma_{max} = \frac{M_{max}(D_o / 2)}{I_{xx}} = \frac{142.87 \times 0.011}{5.102 \times 10^{-9}} = \mathbf{307.9 \text{ MPa}} $$
* **Allowable Tensile/Compressive Stress:** $\sigma_{allowable} \approx 450 \text{ MPa}$
* **Structural Margin of Safety ($MS$):**
  $$ MS = \frac{\sigma_{allowable}}{\sigma_{max}} - 1 = \frac{450}{307.9} - 1 = \mathbf{+0.46 \quad \text{(STRUCTURALLY SAFE)}} $$

### 4.3 Spar Placement in CAD
* **Main Spar Hole ($22 \text{ mm}$ tube):** Center at **$25\%$ chord line** (maximum section thickness):
  * At Root: $x = 0.25 \times 335 = \mathbf{83.75 \text{ mm}}$ from LE (Profile depth $= 41.9 \text{ mm} > 22 \text{ mm}$, fits easily).
  * At Tip: $x = 0.25 \times 230 = \mathbf{57.50 \text{ mm}}$ from LE (Profile depth $= 28.8 \text{ mm} > 22 \text{ mm}$, fits easily).
* **Secondary Hinge Spar ($6 \text{ mm}$ carbon tube):** Center at **$75\%$ chord line**:
  * At Root: $x = \mathbf{251.25 \text{ mm}}$ from LE.
  * At Tip: $x = \mathbf{172.50 \text{ mm}}$ from LE.

---

## 5. EMPENNAGE (TAIL) SIZING & STATIC STABILITY (FOR CONTROLS TEAM)

The E423 profile exhibits a strong nose-down pitching moment ($C_{m,ac} \approx -0.22$). The conventional tail empennage is specifically enlarged to ensure pitch trim and recovery in $15 \text{ m/s}$ gusts.

### 5.1 Tail Geometry & Volume Coefficients
* **Tail Moment Arm ($l_H \approx l_V$):** $\mathbf{850.0 \text{ mm}}$
* **Horizontal Stabilizer ($S_H$):**
  $$ V_H = \frac{S_H \cdot l_H}{S_w \cdot \bar{c}} = 0.55 \implies S_H = \mathbf{0.1229 \text{ m}^2} $$
  * Span ($b_H$): **$650.0 \text{ mm}$**
  * Chord ($c_H$): **$190.0 \text{ mm}$**
  * Elevator Chord ($c_e$): **$57.0 \text{ mm}$** ($30\%$ of $c_H$)
* **Vertical Stabilizer ($S_V$):**
  $$ V_V = \frac{S_V \cdot l_V}{S_w \cdot b} = 0.035 \implies S_V = \mathbf{0.0642 \text{ m}^2} $$
  * Height ($b_V$): **$280.0 \text{ mm}$**
  * Mean Chord ($c_V$): **$230.0 \text{ mm}$**
  * Rudder Chord ($c_r$): **$80.5 \text{ mm}$** ($35\%$ of $c_V$)

### 5.2 Center of Gravity (CG) Envelope
* **Neutral Point ($x_{np}$):**
  $$ \frac{x_{np}}{\bar{c}} = 0.25 + 0.55\left(\frac{3.80}{4.762}\right)(1 - 0.364) = \mathbf{0.529} $$
* **Design CG Target for 12% Static Margin ($SM = 0.12$):**
  $$ x_{cg} = (0.529 - 0.120) \times 286.1 \text{ mm} = \mathbf{117.0 \text{ mm from LE of MAC}} $$

---

## 6. FLIGHT MECHANICS & OPERATIONAL MISSION SPEEDS (FOR FLIGHT OPS)

The flight computer (ArduPilot / Pixhawk) must be loaded with separate airspeed regimes for each mission:

### 6.1 Mission 1: Rapid Assist (Full Payload, $m = 10.0 \text{ kg}$, $W = 98.1 \text{ N}$)
* **Stall Speed ($V_s$ at $C_{L,max} = 1.8$):**
  $$ V_s = \sqrt{\frac{2W}{\rho_\infty S C_{L,max}}} = \sqrt{\frac{2 \times 98.1}{1.225 \times 0.6639 \times 1.8}} = \mathbf{11.6 \text{ m/s} \quad (41.7 \text{ km/h})} $$
* **Takeoff Safety Speed ($1.2 V_s$):** $\mathbf{13.9 \text{ m/s} \quad (50.0 \text{ km/h})}$
* **Recommended Cruise/Drop Speed:** $\mathbf{18.0 \text{ m/s} \quad (65.0 \text{ km/h})}$ (ensures high controllability around $100\text{ m}$ cylindrical obstacles in gusts).

### 6.2 Mission 2: Stamina (Fixed 1 kg Payload, $m = 3.5 \text{ kg}$, $W = 34.34 \text{ N}$)
* **Stall Speed ($V_s$):**
  $$ V_s = \sqrt{\frac{2 \times 34.34}{1.225 \times 0.6639 \times 1.8}} = \mathbf{6.85 \text{ m/s} \quad (24.7 \text{ km/h})} $$
* **Best Glide Speed ($V_{bg}$, Maximum Distance):**
  $$ V_{bg} = \sqrt{\frac{2W}{\rho_\infty S C_{L,bg}}} = \sqrt{\frac{2 \times 34.34}{1.225 \times 0.6639 \times 0.759}} = \mathbf{10.5 \text{ m/s} \quad (37.8 \text{ km/h})} $$
* **Minimum Sink Speed ($V_{ms}$, Maximum Flight Time / Laps):**
  $$ V_{ms} = 3^{-1/4} V_{bg} = 0.7598 \times 10.5 = \mathbf{8.0 \text{ m/s} \quad (28.8 \text{ km/h})} $$
* **Minimum Vertical Sink Rate ($V_{z,min}$):**
  $$ V_{z,min} = \mathbf{0.61 \text{ m/s}} $$

---

## 7. PROPULSION & ELECTRICAL SYSTEM BASELINE

| Component | Selected Engineering Specification | Performance Parameter |
| :--- | :--- | :--- |
| **Brushless Motor** | Sunnysky X2820 KV800 (or equivalent Outrunner) | Max Power: $850 \text{ W}$, Max Current: $55 \text{ A}$ |
| **Propeller** | $12 \times 6.5$ Aeronaut Carbon Folding Propeller | Folded $\Delta C_{D,prop} = +0.0004$ (Zero soaring drag) |
| **ESC** | $60 \text{ A} - 80 \text{ A}$ with active braking (Opto) | Low thermal dissipation, telemetry output |
| **Battery Pack** | 4S2P Li-Ion (Molicel P42A, 14.8V, 8400 mAh) | High energy density ($230 \text{ Wh/kg}$ for Stamina) |
| **Static Thrust** | Measured at full throttle ($4\text{S}$) | **$3.2 \text{ kgf}$ ($31.4 \text{ N}$)** $\implies T/W = 0.32$ at MTOW |

---
**Document Status:** Final Technical Data Sheet  
**Classification:** Internal Engineering Specifications for CAD, Structures & Flight Ops Teams
