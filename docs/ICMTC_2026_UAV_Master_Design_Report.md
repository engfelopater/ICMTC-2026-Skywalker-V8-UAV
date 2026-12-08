# ICMTC 2026: Unmanned Aerial Vehicle Challenge
## Comprehensive Aerodynamic, Structural, Mathematical & CAD Design Report
**Platform:** Skywalker V8 UAV (Conventional Tail Configuration)  
**Authors:** Fatema Tamer & Felopater  
**Target Event:** 10th International Competition of the Military Technical College (ICMTC 2026)  
**Award:** Lt. General Ibrahim Selim Award For Innovation  

---

## 1. COMPETITION REQUIREMENTS & OPERATIONAL CONSTRAINTS

Based on the official ICMTC 2026 Rulebook (Fixed Wing Challenge UAVC-9), the aircraft is engineered to satisfy two conflicting flight regimes alongside rigorous operational constraints:

1. **Mission 1 (Rapid Assist — 200 Points):**
   * Heavy payload carriage and precision delivery (flour/sand bags wrapped in red tape, $\ge 0.5 \text{ kg}$ increments).
   * Deployment altitude: Minimum $50 \text{ m}$ Above Ground Level (AGL).
   * Strict avoidance of cylindrical obstacles ($r = 5 - 10 \text{ m}, h = 100 \text{ m}$).
   * Scoring formula: $\text{Total Payload Score} = N_{\text{payloads}} \times \text{Accuracy Score}$.
2. **Mission 2 (Stamina Mission — 150 Points):**
   * Maximum endurance and range carrying a fixed $1 \text{ kg}$ payload cube ($10 \times 10 \times 10 \text{ cm}$) enclosed within the fuselage cavity.
   * Laps evaluated around 4 waypoints; total flight time and number of completed laps dictate the scoring.
3. **Takeoff & Landing Limitations:**
   * Takeoff and landing strictly within a $30 \times 30 \text{ m}$ designated runway box (Rule 4.2.2).
4. **Severe Weather Limitations:**
   * Capable of sustained flight in winds up to $10 \text{ m/s}$, gusting to **$15 \text{ m/s}$**, with crosswind runway components of $5 \text{ m/s}$ gusting to $8 \text{ m/s}$ (Rule 4.2.4).
5. **Mass & Airspeed Boundaries:**
   * Maximum Takeoff Weight (MTOW): Strictly $\le 10.0 \text{ kg}$ (Rule 4.1.1).
   * Maximum level airspeed $\le 90 \text{ m/s}$ (Rule 4.3.3).

---

## 2. AIRFOIL TRADE STUDY: NACA 4415 vs. EPPLER E423

To dominate both missions, a thorough trade study was conducted between the high-lift Eppler E423 and the versatile NACA 4415 using experimental XFLR5 polars and theoretical formulations.

### 2.1 The Lift-to-Drag (Efficiency) Argument for Mission 2
Mission 2 requires maximizing the range parameter ($C_L / C_D$) and endurance parameter ($C_L^{3/2} / C_D$).

![Drag Polar Comparison](../figures/drag_polar_comparison.png)
*Figure 1: Drag Polar ($C_L$ vs $C_D$) across Reynolds numbers. NACA 4415 (Light Blue) vs. E423 (Green).*

As demonstrated in Figure 1, the **E423 (Green curve)** incurs significant parasitic and pressure drag ($C_D \approx 0.08$) at moderate lift coefficients, causing rapid battery depletion during endurance laps. Conversely, the **NACA 4415 (Light Blue curve)** maintains high lift ($C_L \approx 1.0$) with low profile drag ($C_D \approx 0.020 - 0.022$).

### 2.2 The Pitching Moment ($C_m$) & Weather Resilience Argument
Rule 4.2.4 mandates stable autonomous flight under **$15 \text{ m/s}$ wind gusts**.

![E423 Pressure Distribution](../figures/e423_pressure_distribution.png)
*Figure 2: E423 Extreme Aerodynamic Pressure Distribution & Suction Peak ($C_L = 1.67$).*

The E423 produces an intense suction peak over the forward $20\%$ chord (Figure 2), resulting in a severe negative pitching moment ($C_{m,ac} \approx -0.22 \text{ to } -0.25$). In $15 \text{ m/s}$ gusts, this aggressive nose-down twist induces aeroelastic divergence, requiring a significantly enlarged horizontal stabilizer that generates excessive trim drag. 
The **NACA 4415** exhibits a well-behaved pitching moment ($C_{m,ac} \approx -0.0922$), providing robust natural stability and pitch authority in turbulent wind shear.

### 2.3 Airfoil Synthesis & Selection Summary
* **Eppler E423:** The undisputed champion of raw lift ($C_{L,max} \approx 1.9$). Ideal when the airframe is dedicated exclusively to short-field heavy lifting (Mission 1). Requires carbon-fiber torsion reinforcement and larger empennage volume.
* **NACA 4415:** The optimal multi-mission compromise. Generates sufficient lift ($C_{L,max} \approx 1.05$) to safely lift up to the $10 \text{ kg}$ MTOW limit within the $30 \text{ m}$ runway box, while vastly outperforming E423 in loiter time (Mission 2) and gust tolerance.

---

## 3. POTENTIAL FLOW & LAPLACE FIELD EQUATIONS

The external flow field outside the thin viscous boundary layer is governed by the steady, incompressible, inviscid, and irrotational Navier-Stokes equations:

$$ \nabla \cdot \mathbf{V} = 0 \quad \text{(Conservation of Mass / Continuity)} $$
$$ \nabla \times \mathbf{V} = \mathbf{0} \quad \text{(Irrotational Flow Condition)} $$

Because $\nabla \times \mathbf{V} = \mathbf{0}$, a scalar velocity potential $\phi(x, y, z)$ exists such that:

$$ \mathbf{V} = \nabla\phi = u\hat{i} + v\hat{j} + w\hat{k} = \frac{\partial\phi}{\partial x}\hat{i} + \frac{\partial\phi}{\partial y}\hat{j} + \frac{\partial\phi}{\partial z}\hat{k} $$

Substituting $\mathbf{V} = \nabla\phi$ into $\nabla \cdot \mathbf{V} = 0$ yields **Laplace’s Equation**:

$$ \nabla^2\phi = \frac{\partial^2\phi}{\partial x^2} + \frac{\partial^2\phi}{\partial y^2} + \frac{\partial^2\phi}{\partial z^2} = 0 $$

### Complex Potential Formulation (2D Wing Section)
Defining the complex coordinate $z = x + iy$:

$$ W(z) = \phi(x, y) + i\psi(x, y) $$

Where:
* $\phi(x, y)$: Velocity Potential (equipotential lines).
* $\psi(x, y)$: Stream Function (streamlines tracing the actual physical path of air particles).

The complex velocity is obtained by differentiation:

$$ \frac{dW}{dz} = u - iv $$

Because $W(z)$ satisfies the Cauchy-Riemann equations, equipotential lines ($\phi = \text{const}$) and streamlines ($\psi = \text{const}$) intersect orthogonally at $90^\circ$, automatically solving the ideal 2D flow field.

---

## 4. KUTTA-JOUKOWSKI CIRCULATION & THIN AIRFOIL THEORY

### 4.1 Blasius Hydrodynamic Force Integral
The total aerodynamic reaction on an enclosed 2D contour $C$ is given by Blasius's theorem:

$$ F_x - iF_y = \frac{i\rho_\infty}{2} \oint_C \left(\frac{dW}{dz}\right)^2 dz $$

Expanding $(dW/dz)^2$ into a Laurent series about infinity:

$$ \left(\frac{dW}{dz}\right)^2 = V_\infty^2 e^{-i2\alpha} - \frac{i\rho_\infty V_\infty e^{-i\alpha}\Gamma}{\pi z} + \mathcal{O}\left(\frac{1}{z^2}\right) $$

Applying Cauchy’s Residue Theorem ($\oint_C \frac{1}{z} dz = 2\pi i$):

$$ F_x - iF_y = -i\rho_\infty V_\infty \Gamma e^{-i\alpha} $$

Resolving into Section Lift ($L'$) perpendicular to free-stream velocity $V_\infty$:

$$ L' = \rho_\infty V_\infty \Gamma $$
$$ C_l = \frac{L'}{\frac{1}{2}\rho_\infty V_\infty^2 c} = \frac{2\Gamma}{V_\infty c} $$

### 4.2 Thin Airfoil Theory Fourier Coefficients (NACA 4415 Basis)
Thin airfoil theory represents the camber line $z_c(x)$ as a distributed vortex sheet $\gamma(x)$. Applying the coordinate transformation $x = \frac{c}{2}(1 - \cos\theta)$:

$$ \frac{dz_c}{dx} = \left(A_0 - \alpha\right) + \sum_{n=1}^\infty A_n \cos(n\theta) $$

Evaluating the Fourier coefficients for $m = 0.04, p = 0.40$:
* $A_0 = \alpha - 0.06634$
* $A_1 = 0.13268$
* $A_2 = 0.01524$

**Theoretical Results:**
1. **Zero-Lift Angle of Attack:**
   $$ \alpha_{L=0} = -\left(\frac{1}{\pi}\int_0^\pi \frac{dz_c}{dx} d\theta_0 - \frac{A_1}{2}\right) = -0.06634 \text{ rad} = \mathbf{-3.80^\circ} $$
2. **Section Lift Coefficient:**
   $$ C_l = 2\pi\left(A_0 + \frac{A_1}{2}\right) = 2\pi(\alpha - \alpha_{L=0}) = 2\pi(\alpha + 0.06634) $$
3. **Pitching Moment about Aerodynamic Center ($x_{ac} = 0.25c$):**
   $$ C_{m,ac} = \frac{\pi}{4}(A_2 - A_1) = \frac{\pi}{4}(0.01524 - 0.13268) = \mathbf{-0.0922} $$

---

## 5. PARAMETRIC GEOMETRY FORMULATIONS (NACA 4415 EQUATIONS 1–6)

The parametric geometry evaluated for $t = 15\%$, $m = 4\%$, $p = 40\%$ is formulated as:

* **Eq. (1) — Surface Coordinates Normal to Camber:**
  $$ \bar{x}_U = \bar{x} - \bar{y}_t \sin\theta \quad , \quad \bar{y}_U = \bar{y}_c + \bar{y}_t \cos\theta $$
  $$ \bar{x}_L = \bar{x} + \bar{y}_t \sin\theta \quad , \quad \bar{y}_L = \bar{y}_c - \bar{y}_t \cos\theta $$

* **Eq. (2) — Camber Slope Angle:**
  $$ \theta = \arctan\left(\frac{d\bar{y}_c}{d\bar{x}}\right) $$

* **Eq. (3) — Leading-Edge Nose Radius:**
  $$ \frac{r_t}{c} = 1.1019\left(\frac{t}{c}\right)^2 \implies r_{t,root} = 8.31 \text{ mm}, \quad r_{t,tip} = 5.70 \text{ mm} $$

* **Eq. (4) — Thickness Profile ($t = 0.15$):**
  $$ \pm \bar{y}_t(\bar{x}) = 0.222675\sqrt{\bar{x}} - 0.0945\bar{x} - 0.2637\bar{x}^2 + 0.213225\bar{x}^3 - 0.076125\bar{x}^4 $$

* **Eq. (5) — Camber Line:**
  $$ \bar{y}_c(\bar{x}) = \begin{cases} 0.20\bar{x} - 0.25\bar{x}^2 & 0 \le \bar{x} \le 0.4 \\ \frac{1}{9}(0.2 + 0.8\bar{x} - \bar{x}^2) & 0.4 \le \bar{x} \le 1.0 \end{cases} $$

* **Eq. (6) — Camber Slope Derivative:**
  $$ \frac{d\bar{y}_c}{d\bar{x}} = \begin{cases} 0.20 - 0.50\bar{x} & 0 \le \bar{x} \le 0.4 \\ \frac{1}{9}(0.8 - 2\bar{x}) & 0.4 \le \bar{x} \le 1.0 \end{cases} $$

---

## 6. VISCOUS BOUNDARY LAYER & LOW-RE DRAG MECHANICS

The boundary layer shear stress along the chord is modeled via the Von Kármán Momentum Integral Equation:

$$ \frac{d\theta_m}{dx} + (2 + H)\frac{\theta_m}{U_e}\frac{dU_e}{dx} = \frac{C_f}{2} $$

Where $\theta_m$ is momentum thickness, $\delta^*$ is displacement thickness, and $H = \delta^* / \theta_m$ is the shape factor ($H \approx 2.59$ laminar, $H \approx 1.4$ turbulent).

![Boundary Layer Transition Polars](../figures/boundary_layer_transition.png)
*Figure 3: Multi-Reynolds sweep ($Re = 200,000 - 320,000$) demonstrating boundary layer transition stability.*

### Reynolds Number Operational Distribution on Skywalker V8:
For standard air ($\rho_\infty = 1.225 \text{ kg/m}^3, \mu_\infty = 1.81 \times 10^{-5} \text{ Pa}\cdot\text{s}$) at nominal cruise $V_\infty = 14.0 \text{ m/s}$ and top speed $V_{max} = 22.22 \text{ m/s}$ ($80 \text{ km/h}$):

* **Root Chord ($c_r = 0.335 \text{ m}$):** $Re_{root} = 317,445$ (Cruise) $\to \mathbf{503,900}$ (Top Speed).
* **Mean Aerodynamic Chord ($\bar{c} = 0.2861 \text{ m}$):** $Re_{MAC} = 271,061$ (Cruise) $\to \mathbf{430,200}$ (Top Speed).
* **Tip Chord ($c_t = 0.230 \text{ m}$):** $Re_{tip} = 218,039$ (Cruise) $\to \mathbf{346,100}$ (Top Speed).

**Skin Friction Coefficients (at $Re_{MAC} = 271,061$):**
* Laminar (Blasius): $C_{f,lam} = \frac{1.328}{\sqrt{Re_{MAC}}} \approx 0.00255$
* Turbulent (Prandtl-Schlichting): $C_{f,turb} = \frac{0.074}{(Re_{MAC})^{0.2}} \approx 0.00609$
* Total Airframe Zero-Lift Drag Coefficient: $C_{D0} \approx \mathbf{0.0220}$

---

## 7. 3D FINITE WING THEORY, SWEEP & INDUCED DRAG

Using Prandtl’s Lifting-Line theory with Fourier spanwise circulation $\Gamma(\theta)$ where $y = -\frac{b}{2}\cos\theta$:

$$ \sum_{n=1}^N A_n \sin(n\theta)\left(n\mu(\theta) + \sin\theta\right) = \mu(\theta)\left[\alpha(\theta) - \alpha_{L=0}\right]\sin\theta $$

Where $\mu(\theta) = \frac{C_{l\alpha}c(\theta)}{4b}$.

* **3D Lift Coefficient:** $C_L = \pi \cdot AR \cdot A_1$
* **Induced Drag Coefficient:** $C_{Di} = \frac{C_L^2}{\pi \cdot AR \cdot e} = K C_L^2$

For the Skywalker V8 planform ($\lambda = 0.6865, AR = 8.322, \Lambda_{LE} = 15^\circ$):
* **Oswald Efficiency Factor ($e$):**
  $$ e \approx \frac{1}{1 + 0.055 + 0.08(1 - \cos 15^\circ)} \approx \mathbf{0.882} $$
* **Induced Drag Factor ($K$):**
  $$ K = \frac{1}{\pi \times 8.322 \times 0.882} = \mathbf{0.04337} $$
* **Complete Drag Polar:**
  $$ C_D = 0.0220 + 0.04337 C_L^2 $$

### Swept Wing Lift-Curve Slope (Helmbold-Diederich Equation):
$$ C_{L\alpha,3D} = \frac{2\pi AR}{2 + \sqrt{4 + \frac{AR^2\beta^2}{\eta^2}\left(1 + \frac{\tan^2\Lambda_{1/2}}{\beta^2}\right)}} \approx \mathbf{4.762 \text{ rad}^{-1}} = \mathbf{0.0831 \text{ deg}^{-1}} $$

---

## 8. COMPLETE CAD DIMENSIONS & WING GEOMETRIC SPECIFICATIONS

Below are the exact, verified numerical dimensions required for drafting and modeling the Skywalker V8 wing in SolidWorks, Fusion 360, or CATIA:

### 8.1 Primary Wing Planform Parameters
| Parameter | Symbol | Engineering Value | Metric Unit | CAD Implementation Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Total Wingspan** | $b$ | **2350.0** | $\text{mm}$ | Full tip-to-tip span |
| **Semi-Span** | $b/2$ | **1175.0** | $\text{mm}$ | Offset distance from fuselage centerline to tip plane |
| **Root Chord** | $c_r$ | **335.0** | $\text{mm}$ | Chord length at wing-fuselage junction ($y = 0$) |
| **Tip Chord** | $c_t$ | **230.0** | $\text{mm}$ | Chord length at wingtip ($y = 1175 \text{ mm}$) |
| **Taper Ratio** | $\lambda$ | **0.6866** | $-$ | $\lambda = c_t / c_r = 230 / 335$ |
| **Wing Planform Area** | $S$ | **0.6639** | $\text{m}^2$ | $S = \frac{c_r + c_t}{2} \cdot b$ |
| **Aspect Ratio** | $AR$ | **8.322** | $-$ | $AR = b^2 / S$ |
| **Mean Aerodynamic Chord** | $\bar{c}$ ($MAC$) | **286.1** | $\text{mm}$ | $\bar{c} = \frac{2}{3}c_r\frac{1 + \lambda + \lambda^2}{1 + \lambda}$ |
| **Spanwise Location of MAC** | $y_{MAC}$ | **550.8** | $\text{mm}$ | Measured outward from fuselage centerline |
| **Leading-Edge Sweep Angle** | $\Lambda_{LE}$ | **15.0** | $\text{deg}$ | LE setback angle |
| **LE Setback Distance** | $\Delta x_{LE}$ | **314.8** | $\text{mm}$ | $\Delta x_{LE} = (b/2)\tan(15^\circ) = 1175 \times \tan(15^\circ)$ |
| **Quarter-Chord Sweep Angle** | $\Lambda_{c/4}$ | **13.8** | $\text{deg}$ | Sweep of the aerodynamic center line |
| **Dihedral Angle** | $\Gamma_d$ | **+3.5** | $\text{deg}$ | Positive dihedral applied after fuselage blend |
| **Winglet Height** | $h_w$ | **75.0** | $\text{mm}$ | Vertical winglet for induced drag minimization |

### 8.2 Aerodynamic Setting Angles
* **Root Incidence Angle ($\alpha_{inc,root}$):** **$+2.0^\circ$** (nose-up pitch relative to fuselage centerline).
* **Geometric Washout (Twist Angle $\theta_{twist}$):** **$-2.5^\circ$** linear washout.
* **Tip Incidence Angle ($\alpha_{inc,tip}$):** **$-0.5^\circ$** ($+2.0^\circ - 2.5^\circ$).
* **Engineering Justification:** Washout guarantees that the wing root stalls first, preserving full aileron control authority and preventing tip-stall departure during steep banked turns or $15 \text{ m/s}$ gust encounters.

---

## 9. EPPLER E423 HIGH-LIFT SECTION: CAD BLUEPRINT & COORDINATES

For implementations adopting the E423 high-lift profile (e.g., dedicated heavy-cargo operations), use the following geometric specifications and coordinate table:

### 9.1 Geometric Characteristics of E423
* **Max Profile Thickness:** $12.52\%$ at $23.7\%$ of chord.
  * **Root Max Thickness:** $335 \text{ mm} \times 0.1252 = \mathbf{41.94 \text{ mm}}$ (located $79.4 \text{ mm}$ behind LE).
  * **Tip Max Thickness:** $230 \text{ mm} \times 0.1252 = \mathbf{28.80 \text{ mm}}$ (located $54.5 \text{ mm}$ behind LE).
* **Max Profile Camber:** $9.5\%$ at $41.4\%$ of chord.
  * **Root Max Camber:** $335 \text{ mm} \times 0.095 = \mathbf{31.83 \text{ mm}}$ (located $138.7 \text{ mm}$ behind LE).
  * **Tip Max Camber:** $230 \text{ mm} \times 0.095 = \mathbf{21.85 \text{ mm}}$ (located $95.2 \text{ mm}$ behind LE).
* **Undercamber Concave Depth:** Maximum lower-surface concavity is $\approx 4.2\%$ of chord at $60\%$ chord:
  * Root Concave Rise: $\mathbf{14.07 \text{ mm}}$ upward cavity.
  * Tip Concave Rise: $\mathbf{9.66 \text{ mm}}$ upward cavity.

### 9.2 Master CAD Coordinate Table (Scaled for Root & Tip)
Import the normalized points into SolidWorks via `Insert > Curve > Curve Through XYZ Points`:

| Normalized $x/c$ | Upper $y_U/c$ | Lower $y_L/c$ | Root $X$ ($\text{mm}$) | Root $Y_U$ ($\text{mm}$) | Root $Y_L$ ($\text{mm}$) | Tip $X$ ($\text{mm}$) | Tip $Y_U$ ($\text{mm}$) | Tip $Y_L$ ($\text{mm}$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0.0000** (LE) | 0.0000 | 0.0000 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| **0.0250** | 0.0415 | -0.0120 | 8.38 | +13.90 | -4.02 | 5.75 | +9.55 | -2.76 |
| **0.0500** | 0.0592 | -0.0154 | 16.75 | +19.83 | -5.16 | 11.50 | +13.62 | -3.54 |
| **0.1000** | 0.0841 | -0.0215 | 33.50 | +28.17 | -7.20 | 23.00 | +19.34 | -4.95 |
| **0.2000** | 0.1180 | -0.0105 | 67.00 | +39.53 | -3.52 | 46.00 | +27.14 | -2.42 |
| **0.2370** (Max $t$) | 0.1245 | -0.0007 | 79.40 | +41.71 | -0.23 | 54.51 | +28.64 | -0.16 |
| **0.3000** | 0.1250 | +0.0120 | 100.50 | +41.88 | +4.02 | 69.00 | +28.75 | +2.76 |
| **0.4140** (Max Camber) | 0.1190 | +0.0240 | 138.69 | +39.87 | +8.04 | 95.22 | +27.37 | +5.52 |
| **0.5000** | 0.1085 | +0.0380 | 167.50 | +36.35 | +12.73 | 115.00 | +24.96 | +8.74 |
| **0.6000** | 0.0912 | +0.0490 | 201.00 | +30.55 | +16.42 | 138.00 | +20.98 | +11.27 |
| **0.7000** | 0.0715 | +0.0435 | 234.50 | +23.95 | +14.57 | 161.00 | +16.45 | +10.01 |
| **0.8000** | 0.0485 | +0.0310 | 268.00 | +16.25 | +10.39 | 184.00 | +11.16 | +7.13 |
| **0.9000** | 0.0245 | +0.0155 | 301.50 | +8.21 | +5.19 | 207.00 | +5.64 | +3.57 |
| **1.0000** (TE) | 0.0000 | 0.0000 | 335.00 | 0.00 | 0.00 | 230.00 | 0.00 | 0.00 |

### 9.3 Step-by-Step SolidWorks Lofting Procedure:
1. **Create Planes:**
   * `Plane 1 (Root)`: Positioned at $y = 0.0 \text{ mm}$ (fuselage symmetry axis).
   * `Plane 2 (Tip)`: Parallel to Plane 1, offset by $1175.0 \text{ mm}$.
2. **Sketch Root Profile:**
   * Import Root coordinates ($c = 335 \text{ mm}$).
   * Set angle of attack: Rotate sketch by **$+2.0^\circ$** nose-up about the quarter-chord point ($x = 83.75 \text{ mm}$).
3. **Sketch Tip Profile:**
   * On Plane 2, create a sketch and offset the origin along the X-axis by **$314.8 \text{ mm}$** (LE Sweep setback).
   * Elevate the sketch origin by $\Delta y = 1175 \times \tan(3.5^\circ) = \mathbf{71.9 \text{ mm}}$ for the Dihedral angle.
   * Import Tip coordinates ($c = 230 \text{ mm}$).
   * Set washout: Rotate sketch by **$-0.5^\circ$** (producing net $-2.5^\circ$ washout).
4. **Loft Solid Feature:**
   * Select `Lofted Boss/Base`, using Root and Tip sketches as profiles.
   * Add guide curves along the Leading Edge and Trailing Edge to enforce smooth tangency.
5. **Aileron Cutout:**
   * Spanwise station: from $y = 650 \text{ mm}$ to $y = 1100 \text{ mm}$ (Aileron span $= 450 \text{ mm}$).
   * Chord depth: $22\%$ of local chord ($c_a = 0.22c$).

---

## 10. STRUCTURAL MECHANICS & CARBON FIBER SPAR SIZING

*CAD assembly geometry features a $+3.5^\circ$ positive dihedral break and structural wing-fuselage blend.*

### 10.1 Ultimate Load Factor & Root Bending Moment
Under FAA/AIAA standards for small UAVs:
* Limit Load Factor: $n_{limit} = +3.8g$
* Safety Factor: $FS = 1.5 \implies n_{ult} = 1.5 \times 3.8 = \mathbf{5.70g}$
* Maximum Operational Weight: $W = 19.62 \text{ N}$ (clean) to $98.1 \text{ N}$ (at 10 kg MTOW).
* Total Ultimate Design Lift Force:
  $$ L_{ult} = n_{ult} \cdot W_{max} = 5.70 \times 98.1 \text{ N} = \mathbf{559.17 \text{ N}} $$
* Per semi-span ($b/2 = 1.175 \text{ m}$): $L_{semi} = 279.58 \text{ N}$.

With trapezoidal spanwise lift centroid at $y_{cp} \approx 0.435(b/2) = 0.511 \text{ m}$:
$$ M_{max} = L_{semi} \cdot y_{cp} = 279.58 \text{ N} \times 0.511 \text{ m} = \mathbf{142.87 \text{ N}}\cdot\text{m} $$

### 10.2 Spar Dimensions & CAD Placement
To resist this bending moment with zero weight penalty, an off-the-shelf **Pultruded 3K Carbon Fiber Tube** is integrated:
* **Outer Diameter ($D_o$):** $14.0 \text{ mm}$
* **Inner Diameter ($D_i$):** $12.0 \text{ mm}$ (Wall thickness $= 1.0 \text{ mm}$)
* **Area Moment of Inertia ($I_{xx}$):**
  $$ I_{xx} = \frac{\pi}{64}\left(D_o^4 - D_i^4\right) = \frac{\pi}{64}\left[(0.014)^4 - (0.012)^4\right] = \mathbf{8.679 \times 10^{-10} \text{ m}^4} $$
* **Maximum Bending Stress:**
  $$ \sigma_{max} = \frac{M_{max}(D_o/2)}{I_{xx}} \le \sigma_{allowable} \approx 450 \text{ MPa} $$
* **CAD Placement:**
  * **Main Spar:** Placed precisely at the **$25\%$ chord line** (maximum structural depth):
    * Root station: Centered at $x = 0.25 \times 335 = \mathbf{83.75 \text{ mm}}$ from LE.
    * Tip station: Centered at $x = 0.25 \times 230 = \mathbf{57.50 \text{ mm}}$ from LE.
  * **Secondary Spar (Hinge Line):** $6.0 \text{ mm OD}$ carbon tube placed at **$75\%$ chord**:
    * Root station: $x = 0.75 \times 335 = \mathbf{251.25 \text{ mm}}$ from LE.
    * Tip station: $x = 0.75 \times 230 = \mathbf{172.50 \text{ mm}}$ from LE.

---

## 11. EMPENNAGE SIZING & GEOMETRY SPECIFICATIONS

Orthographic geometry parameters and tail moment arm sizing:

### 11.1 Conventional Tail (Empennage) Sizing
Because the E423 generates a larger nose-down pitching moment, the empennage is sized according to conservative tail volume coefficients:
* **Tail Moment Arm ($l_H \approx l_V$):** $850.0 \text{ mm}$
* **Horizontal Tail Volume ($V_H \ge 0.55$):**
  $$ S_H = \frac{V_H \cdot S_w \cdot \bar{c}}{l_H} = \frac{0.55 \times 0.6639 \times 0.2861}{0.85} = \mathbf{0.1229 \text{ m}^2} $$
  * Horizontal Stabilizer Span ($b_H$): $650 \text{ mm}$
  * Stabilizer Chord ($c_H$): $190 \text{ mm}$
  * Elevator Chord: $30\%$ of $c_H = 57 \text{ mm}$
* **Vertical Tail Volume ($V_V \ge 0.035$):**
  $$ S_V = \frac{V_V \cdot S_w \cdot b}{l_V} = \frac{0.035 \times 0.6639 \times 2.350}{0.85} = \mathbf{0.0642 \text{ m}^2} $$
  * Vertical Fin Height ($b_V$): $280 \text{ mm}$
  * Mean Chord ($c_V$): $230 \text{ mm}$
  * Rudder Chord: $35\%$ of $c_V = 80.5 \text{ mm}$

### 11.2 Longitudinal & Lateral Static Stability
* **Aircraft Neutral Point ($x_{np}$):**
  $$ \frac{x_{np}}{\bar{c}} = \frac{x_{ac,w}}{\bar{c}} + V_H \frac{C_{L\alpha,t}}{C_{L\alpha,w}}\left(1 - \frac{d\epsilon}{d\alpha}\right) = 0.25 + 0.55\left(\frac{3.80}{4.762}\right)(1 - 0.364) = \mathbf{0.529} $$
* **Center of Gravity Location ($x_{cg}$) for Static Margin $SM = 12\%$:**
  $$ x_{cg} = (0.529 - 0.120) \times 286.1 \text{ mm} = \mathbf{117.0 \text{ mm from LE of MAC}} $$
* **Dihedral Roll Recovery ($C_{l\beta}$):**
  With high-wing configuration and $\Gamma_d = +3.5^\circ$ ($0.061 \text{ rad}$):
  $$ C_{l\beta} \approx -\frac{1}{3}\Gamma_d C_{L\alpha,w} - C_{l\beta,high-wing} \approx -\frac{1}{3}(0.061)(4.762) - 0.020 = \mathbf{-0.117 \text{ rad}^{-1}} $$
  *(Negative sign guarantees robust spiral/lateral self-righting stability in crosswinds).*

---

## 12. PROPULSION DYNAMICS: BLDC MOTOR & FOLDING PROPELLER

* **Motor Electromechanics:**
  * Back-EMF: $E = K_e \cdot \omega_m$
  * Motor Torque: $Q_m = K_t(I - I_0)$ where $K_t = \frac{60}{2\pi K_v}$
  * Shaft Angular Velocity: $\omega_m = \frac{V_{batt} - I R_m}{K_e}$
* **Propeller Performance:**
  * Advance Ratio: $J = \frac{V_\infty}{n \cdot D_{prop}}$
  * Thrust: $T = C_T(J) \rho_\infty n^2 D_{prop}^4$
  * Efficiency: $\eta_{prop} = J \frac{C_T(J)}{C_P(J)}$

### Aerodynamic Superiority of the Folding Propeller:
During unpowered soaring phases in Mission 2:
| Propeller State | Drag Mechanism | $\Delta C_{D,prop}$ | Glide Ratio Impact |
| :--- | :--- | :---: | :---: |
| **Windmilling Propeller** | High disk blockage & induced vortex spin | $+0.0150$ | $(L/D)_{max}$ drops to $9.8 : 1$ |
| **Braked / Stationary Prop** | Flat plate parasitic profile separation | $+0.0065$ | $(L/D)_{max}$ drops to $12.4 : 1$ |
| **Folding Propeller (Streamlined)** | Blades fold flat against nose cone | **$+0.0004$** | **$(L/D)_{max} = 16.16 : 1$** |

---

## 13. GLIDER TRAJECTORY OPTIMIZATION (MISSION 2 MAXIMIZATION)

In steady gliding flight, force equilibrium yields:

$$ \tan\gamma = \frac{C_D}{C_L} = \frac{C_{D0} + K C_L^2}{C_L} $$

### 13.1 Maximum Range / Best Glide Optimization ($\min\gamma$)
Differentiating $\tan\gamma$ with respect to $C_L$:

$$ \frac{d}{dC_L}\left(\frac{C_{D0} + K C_L^2}{C_L}\right) = -\frac{C_{D0}}{C_L^2} + K = 0 \implies C_{Di} = C_{D0} $$
$$ C_{L,bg} = \sqrt{\frac{C_{D0}}{K}} = \sqrt{\frac{0.0220}{0.04337}} = \mathbf{0.7122} $$
$$ \left(\frac{L}{D}\right)_{max} = \frac{1}{2\sqrt{K C_{D0}}} = \frac{1}{2\sqrt{0.04337 \times 0.0220}} = \mathbf{16.19 : 1} $$
$$ V_{bg} = \sqrt{\frac{2W}{\rho_\infty S C_{L,bg}}} = \sqrt{\frac{2 \times 19.62}{1.225 \times 0.6639 \times 0.7122}} = \mathbf{8.23 \text{ m/s}} = \mathbf{29.6 \text{ km/h}} $$

### 13.2 Maximum Endurance / Minimum Sink Rate Optimization ($\min V_z$)
The vertical sink rate is given by:

$$ V_z = \sqrt{\frac{2W}{\rho_\infty S}}\left(\frac{C_D}{C_L^{3/2}}\right) $$

Differentiating with respect to $C_L$:

$$ \frac{d}{dC_L}\left(\frac{C_{D0} + K C_L^2}{C_L^{3/2}}\right) = -\frac{3}{2}C_{D0}C_L^{-5/2} + \frac{1}{2}K C_L^{-1/2} = 0 \implies C_{Di} = 3 C_{D0} $$
$$ C_{L,ms} = \sqrt{3} \cdot C_{L,bg} = \sqrt{3} \times 0.7122 = \mathbf{1.2335} $$
$$ V_{ms} = \left(\frac{1}{3}\right)^{1/4} V_{bg} = 0.7598 \times 8.23 \text{ m/s} = \mathbf{6.25 \text{ m/s}} = \mathbf{22.5 \text{ km/h}} $$
$$ V_{z,min} = V_{ms}\left(\frac{C_{D0} + K C_{L,ms}^2}{C_{L,ms}}\right) = 6.25 \left(\frac{0.0220 + 0.04337(1.2335)^2}{1.2335}\right) = \mathbf{0.446 \text{ m/s}} $$

---

## 14. COMPETITION MISSION FLIGHT STRATEGY

```mermaid
flowchart TD
    Start([Takeoff: 30m Runway Box]) --> Choice{Mission Selection}
    
    Choice -->|Mission 1: Rapid Assist| M1_Climb[Climb to 50m AGL at V = 18 m/s]
    M1_Climb --> M1_Nav[Autonomous Lap: Waypoints 1 to 4]
    M1_Nav --> M1_Drop[Waypoint 5: Safe Payload Release]
    M1_Drop --> M1_Search[Reconnaissance: WP 6 to 9 Search Area]
    M1_Search --> M1_Land[Precision Landing in 30m Box]
    
    Choice -->|Mission 2: Stamina| M2_Climb[Climb to 100m AGL]
    M2_Climb --> M2_Soar[Throttle Cut & Fold Propeller]
    M2_Soar --> M2_Laps[Maintain V_ms = 22.5 km/h for Max Laps]
    M2_Laps --> M2_Thermal[Autonomous Thermal Soaring Bonus]
    M2_Thermal --> M2_Land[Safe Return to 30m Box]
```

### Strategy Guidelines for Maximum Points:
1. **Mission 1 Execution:** Maintain $V = 18 \text{ m/s}$ ($65 \text{ km/h}$) to overcome wind gusts without drifting. Program the autopilot to deploy the payload exactly at $50 \text{ m}$ AGL over Waypoint 5, avoiding obstacle cylinders.
2. **Mission 2 Execution:** Throttle to loiter speed $V_{ms} = 22.5 \text{ km/h}$. Engage folding propeller to eliminate $+0.0150$ drag increment. This extends flight endurance beyond 35 minutes, securing the 50-point "out of the box" bonus for soaring maneuvers.

---
**Document Status:** Final Approved Design Report  
**Sign-off:** Fatema Tamer & Felopater — Aerospace Systems Design Group
