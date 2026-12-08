# 🛩️ Comprehensive Mathematical Manual for UAV Airfoil Design & Analysis
### Project: UAV Configuration Design (Skywalker V8 Custom Airframe)
**Prepared by:** Mariam Omran & Belal Abdelrhman

---

## 📌 1. Approved Baseline Specifications (UAV Configuration)

Based on the official engineering decision notes and technical reference chart:
* **Tail Configuration:** Conventional Tail (independent elevator for pitch and rudder for yaw).
* **Wing Placement:** High-Wing configuration with positive dihedral angle for enhanced lateral and roll stability.
* **Propulsion System:** Front-Mounted Brushless Outrunner (BLDC) Motor in Tractor Configuration with a Folding Propeller.
* **Total Wingspan ($b$):** $2350 \text{ mm} = 2.35 \text{ m}$
* **Root Chord ($c_r$):** $335 \text{ mm} = 0.335 \text{ m}$
* **Tip Chord ($c_t$):** $230 \text{ mm} = 0.230 \text{ m}$
* **Wing Semi-Span Panel:** $795 \text{ mm}$
* **Fuselage Length:** $1350 \text{ mm} = 1.35 \text{ m}$
* **Airfoil Selection Baseline:** Cambered 4-Digit Profile (NACA 4415 / Reflexed MH series)

---

# 📐 2. Parametric Airfoil Geometry Equations (Exact Project Formulations)

All geometric parameters are defined in standard non-dimensional coordinates:
* $\bar{x} = \frac{x}{c}$ (non-dimensional chordwise position, $0 \le \bar{x} \le 1$)
* $\bar{y} = \frac{y}{c}$ (non-dimensional vertical coordinate)
* $\bar{t} = \frac{t}{c}$ (maximum thickness-to-chord ratio, e.g., $\bar{t} = 0.15$ for a $15\%$ thick airfoil)
* $m$ (maximum camber fraction, e.g., $m = 0.04$ for $4\%$ camber)
* $p$ (chordwise location of maximum camber, e.g., $p = 0.4$ for $40\%$ of chord)

---

### Equation (1): Upper and Lower Surface Coordinates

The thickness distribution is applied perpendicularly (normal) to the mean camber line:

$$\boxed{ \bar{x}_U = \bar{x} - \bar{y}_t \sin\theta, \quad \bar{y}_U = \bar{y}_c + \bar{y}_t \cos\theta }$$

$$\boxed{ \bar{x}_L = \bar{x} + \bar{y}_t \sin\theta, \quad \bar{y}_L = \bar{y}_c - \bar{y}_t \cos\theta }$$

Where $\theta$ is the local slope angle of the mean camber line.

---

### Equation (2): Camber Line Slope Angle ($\theta$)

$$\boxed{ \theta = \arctan\left( \frac{d\bar{y}_c}{d\bar{x}} \right) }$$

---

### Equation (3): Leading-Edge Nose Radius ($r_t$)

The nose radius circle is defined as inscribed at the origin, with its center placed along the tangent line of the camber line at the origin at a distance equal to the nose radius:

$$\boxed{ \frac{r_t}{c} = 1.1019 \left( \frac{t}{c} \right)^2 = 1.1019 \, \bar{t}^2 }$$

**Numerical Evaluation ($t = 15\% \implies \bar{t} = 0.15$):**
$$\frac{r_t}{c} = 1.1019 \times (0.15)^2 = 1.1019 \times 0.0225 \approx 0.02479 \implies r_t = 0.02479 \cdot c$$

* **At Wing Root ($c_r = 335\text{ mm}$):** $r_t = 0.02479 \times 335\text{ mm} \approx \mathbf{8.31 \text{ mm}}$
* **At Wing Tip ($c_t = 230\text{ mm}$):** $r_t = 0.02479 \times 230\text{ mm} \approx \mathbf{5.70 \text{ mm}}$

---

### Equation (4): Thickness Profile Distribution ($\bar{y}_t$)

$$\boxed{ \pm \bar{y}_t = 5\bar{t} \left( A\sqrt{\bar{x}} - B\bar{x} - C\bar{x}^2 + D\bar{x}^3 - E\bar{x}^4 \right) }$$

Standard Empirical Curve-Fit Constants:
* $A = 0.2969$
* $B = 0.1260$
* $C = 0.3516$
* $D = 0.2843$
* $E = 0.1015$

**Numerical Evaluation ($t = 15\% \implies \bar{t} = 0.15 \implies 5\bar{t} = 0.75$):**

$$\bar{y}_t(\bar{x}) = 0.75 \left[ 0.2969\sqrt{\bar{x}} - 0.1260\bar{x} - 0.3516\bar{x}^2 + 0.2843\bar{x}^3 - 0.1015\bar{x}^4 \right]$$

$$\boxed{ \bar{y}_t(\bar{x}) = 0.222675\sqrt{\bar{x}} - 0.0945\bar{x} - 0.2637\bar{x}^2 + 0.213225\bar{x}^3 - 0.076125\bar{x}^4 }$$

---

### Equation (5): Mean Camber Line Formulation ($\bar{y}_c$)

For $4\%$ maximum camber located at $40\%$ of the chord ($m = 0.04, p = 0.4$, e.g., NACA 4415):

$$\bar{y}_c(\bar{x}) = \begin{cases} 
\dfrac{m}{p^2} \left( 2p\bar{x} - \bar{x}^2 \right) & \text{for } 0 \le \bar{x} \le p \\[12pt] 
\dfrac{m}{(1-p)^2} \left[ (1-2p) + 2p\bar{x} - \bar{x}^2 \right] & \text{for } p \le \bar{x} \le 1 
\end{cases}$$

**Step-by-Step Algebraic Substitution:**

1. **Forward Region ($0 \le \bar{x} \le 0.4$):**
   $$\bar{y}_c(\bar{x}) = \frac{0.04}{(0.4)^2} \left( 2(0.4)\bar{x} - \bar{x}^2 \right) = \frac{0.04}{0.16}(0.8\bar{x} - \bar{x}^2)$$
   $$\boxed{ \bar{y}_c(\bar{x}) = 0.20\bar{x} - 0.25\bar{x}^2 }$$

2. **Aft Region ($0.4 \le \bar{x} \le 1.0$):**
   $$\bar{y}_c(\bar{x}) = \frac{0.04}{(1 - 0.4)^2} \left[ (1 - 0.8) + 2(0.4)\bar{x} - \bar{x}^2 \right] = \frac{0.04}{0.36}(0.2 + 0.8\bar{x} - \bar{x}^2)$$
   $$\boxed{ \bar{y}_c(\bar{x}) = \frac{1}{9}\left( 0.2 + 0.8\bar{x} - \bar{x}^2 \right) }$$

---

### Equation (6): Mean Camber Line Derivative ($\frac{d\bar{y}_c}{d\bar{x}}$)

$$\frac{d\bar{y}_c}{d\bar{x}} = \begin{cases} 
\dfrac{2m}{p^2}(p - \bar{x}) & \text{for } 0 \le \bar{x} \le p \\[12pt] 
\dfrac{2m}{(1-p)^2}(p - \bar{x}) & \text{for } p \le \bar{x} \le 1 
\end{cases}$$

**Step-by-Step Algebraic Substitution:**
$$\boxed{ \frac{d\bar{y}_c}{d\bar{x}} = \begin{cases} 
0.20 - 0.50\bar{x} & \text{for } 0 \le \bar{x} \le 0.4 \\[10pt] 
\dfrac{1}{9}(0.8 - 2\bar{x}) & \text{for } 0.4 \le \bar{x} \le 1.0 
\end{cases} }$$

---

# 🔬 3. 2D Section Aerodynamics & Thin Airfoil Theory

---

### 3.1 Dynamic Pressure & Operational Reynolds Number ($Re$)

$$q_\infty = \frac{1}{2} \rho_\infty V_\infty^2 \quad [\text{Pa}]$$

$$Re = \frac{\rho_\infty \cdot V_\infty \cdot c}{\mu_\infty}$$

Given standard atmospheric conditions at sea level ($\rho_\infty = 1.225 \text{ kg/m}^3$, $\mu_\infty = 1.81 \times 10^{-5} \text{ Pa}\cdot\text{s}$) and nominal cruise speed $V_\infty = 14 \text{ m/s}$ ($50.4 \text{ km/h}$):
* **At Wing Root ($c_r = 0.335\text{ m}$):**
  $$Re_{\text{root}} = \frac{1.225 \times 14 \times 0.335}{1.81 \times 10^{-5}} \approx \mathbf{317,000}$$
* **At Wing Tip ($c_t = 0.230\text{ m}$):**
  $$Re_{\text{tip}} = \frac{1.225 \times 14 \times 0.230}{1.81 \times 10^{-5}} \approx \mathbf{218,000}$$

---

### 3.2 Zero-Lift Angle of Attack ($\alpha_{L=0}$)

According to Classical Thin Airfoil Theory, transforming using $\bar{x} = \frac{1}{2}(1 - \cos\theta_0)$:

$$\alpha_{L=0} = -\frac{1}{\pi} \int_0^\pi \frac{d\bar{y}_c}{d\bar{x}} (1 - \cos\theta_0) \, d\theta_0$$

Evaluating this analytical integral with the piecewise slopes from Equation (6):
$$\boxed{ \alpha_{L=0} \approx -3.8^\circ \approx -0.0663 \text{ rad} }$$

### 3.3 Section Lift and Moment Coefficients

$$\boxed{ C_l = 2\pi (\alpha - \alpha_{L=0}) = 2\pi (\alpha + 0.0663) }$$

* **Section Lift Curve Slope:** $C_{l_\alpha} = \frac{dC_l}{d\alpha} = 2\pi \approx 6.28 \text{ rad}^{-1} \approx 0.11 \text{ deg}^{-1}$
* **Aerodynamic Center:** $x_{ac} = 0.25 \, c$ (Quarter-chord point)
* **Pitching Moment at Aerodynamic Center:** $C_{m,ac} \approx -0.092$ (Constant with respect to $\alpha$)

---

# 🦅 4. 3D Finite Wing Transformations (Skywalker V8 Planform)

---

### 4.1 Planform Geometric Properties

1. **Taper Ratio ($\lambda$):**
   $$\lambda = \frac{c_t}{c_r} = \frac{0.230}{0.335} \approx \mathbf{0.6865}$$

2. **Total Planform Wing Area ($S$):**
   $$S = 2 \left[ \left( \frac{c_r + c_t}{2} \right) \cdot \frac{b}{2} \right] = \left( \frac{0.335 + 0.230}{2} \right) \times 2.35 \approx \mathbf{0.6639 \text{ m}^2}$$

3. **Aspect Ratio ($AR$):**
   $$\boxed{ AR = \frac{b^2}{S} = \frac{(2.35)^2}{0.6639} \approx \mathbf{8.32 } }$$

4. **Mean Aerodynamic Chord (MAC $\bar{c}$):**
   $$\boxed{ \bar{c} = \frac{2}{3} c_r \left( \frac{1 + \lambda + \lambda^2}{1 + \lambda} \right) = \frac{2}{3}(0.335)\left(\frac{1 + 0.6865 + 0.4713}{1 + 0.6865}\right) \approx \mathbf{0.286 \text{ m} = 286 \text{ mm}} }$$

---

### 4.2 Total Wing Drag Polar Formulation

$$C_{Di} = \frac{C_L^2}{\pi \cdot AR \cdot e}$$

For a high-wing configuration with positive dihedral, the Oswald Efficiency Factor is estimated as $e \approx 0.88$:

$$K = \frac{1}{\pi \cdot AR \cdot e} = \frac{1}{\pi \times 8.32 \times 0.88} = \frac{1}{23.00} \approx \mathbf{0.0435}$$

Assuming a zero-lift parasite drag coefficient $C_{D0} \approx 0.022$ (fuselage, tail, and wing profile drag):

$$\boxed{ C_D = C_{D0} + C_{Di} = 0.022 + 0.0435 \, C_L^2 }$$

---

### 4.3 3D Wing Lift Curve Slope ($C_{L\alpha}$)

Accounting for moderate sweep angle ($\Lambda_{LE} \approx 15^\circ$):

$$\boxed{ C_{L\alpha} = \frac{C_{l\alpha}}{\sqrt{1 + \left( \dfrac{C_{l\alpha}}{\pi AR} \right)^2} + \dfrac{C_{l\alpha}}{\pi AR}} \approx \mathbf{4.75 \text{ rad}^{-1} \approx 0.083 \text{ deg}^{-1}} }$$

---

# 🚀 5. Glider Flight Performance Optimization

Assuming an all-up operational weight $m = 2.0 \text{ kg} \implies W = m \cdot g = 19.62 \text{ N}$:

### 5.1 Maximum Glide Ratio (Best Lift-to-Drag Ratio)

Occurs when induced drag equals parasite drag ($C_{Di} = C_{D0}$):

$$\boxed{ \left(\frac{L}{D}\right)_{\max} = \frac{1}{2} \sqrt{\frac{\pi \cdot AR \cdot e}{C_{D0}}} = \frac{1}{2}\sqrt{\frac{23.00}{0.022}} \approx \mathbf{16.16 : 1} }$$

$$\tan \gamma_{\min} = \frac{1}{(L/D)_{\max}} = \frac{1}{16.16} \implies \gamma_{\min} \approx \mathbf{3.54^\circ}$$

> 💡 **Physical Interpretation:** For every **$1 \text{ m}$ of altitude lost**, the unpowered UAV glides forward **$16.16 \text{ m}$ horizontally**.

---

### 5.2 Airspeed for Maximum Range (Best Glide Speed $V_{bg}$)

Optimal lift coefficient for best glide:
$$C_{L,bg} = \sqrt{\frac{C_{D0}}{K}} = \sqrt{\frac{0.022}{0.0435}} \approx \mathbf{0.711}$$

$$\boxed{ V_{bg} = \sqrt{\frac{2W}{\rho_\infty S C_{L,bg}}} = \sqrt{\frac{2 \times 19.62}{1.225 \times 0.6639 \times 0.711}} \approx \mathbf{8.24 \text{ m/s} \approx 29.7 \text{ km/h}} }$$

---

### 5.3 Airspeed for Maximum Endurance (Minimum Sink Speed $V_{ms}$)

Occurs when induced drag is three times parasite drag ($C_{Di} = 3 C_{D0}$):

$$C_{L,ms} = \sqrt{3} \cdot C_{L,bg} = 1.732 \times 0.711 \approx \mathbf{1.231}$$

$$\boxed{ V_{ms} = \left(\frac{1}{3}\right)^{1/4} V_{bg} \approx 0.7598 \times 8.24 \approx \mathbf{6.26 \text{ m/s} \approx 22.5 \text{ km/h}} }$$

**Minimum Vertical Sink Rate ($V_{z,\min}$):**

$$V_{z,\min} = V_{ms} \left(\frac{C_D}{C_L}\right)_{ms} \approx 6.26 \times \left( \frac{0.022 + 0.0435(1.231)^2}{1.231} \right) = 6.26 \times \frac{0.0879}{1.231} \approx \mathbf{0.447 \text{ m/s}}$$

> 💡 **Endurance Capability:** When released or cutting throttle from an altitude of $100 \text{ m}$, the UAV will stay airborne in still air for:
> $$t = \frac{100 \text{ m}}{0.447 \text{ m/s}} \approx 224 \text{ seconds} \approx \mathbf{3.73 \text{ minutes of unpowered flight!}}$$

---

# 💻 6. Python Airfoil Coordinate Generator Script

Run this script to generate `.dat` coordinate files ready for direct import into **SolidWorks (Curve through XYZ Points)** and **XFLR5**:

```python
import numpy as np

def generate_naca_4digit(m=0.04, p=0.4, t=0.15, chord=1.0, n_points=100):
    """
    Generates exact 2D coordinates for NACA 4-digit airfoil based on project formulas.
    """
    # Cosine spacing for high resolution around leading edge
    beta = np.linspace(0, np.pi, n_points)
    x_bar = (1.0 - np.cos(beta)) / 2.0
    
    # 1. Thickness Distribution (Eq. 4)
    y_t_bar = 5.0 * t * (
        0.2969 * np.sqrt(x_bar) 
        - 0.1260 * x_bar 
        - 0.3516 * (x_bar**2) 
        + 0.2843 * (x_bar**3) 
        - 0.1015 * (x_bar**4)
    )
    
    # 2. Mean Camber Line (Eq. 5) & Slope (Eq. 6)
    y_c_bar = np.zeros_like(x_bar)
    dyc_dx = np.zeros_like(x_bar)
    
    for i, x in enumerate(x_bar):
        if x <= p:
            y_c_bar[i] = (m / (p**2)) * (2.0 * p * x - x**2)
            dyc_dx[i] = (2.0 * m / (p**2)) * (p - x)
        else:
            y_c_bar[i] = (m / ((1.0 - p)**2)) * ((1.0 - 2.0*p) + 2.0*p*x - x**2)
            dyc_dx[i] = (2.0 * m / ((1.0 - p)**2)) * (p - x)
            
    theta = np.arctan(dyc_dx)
    
    # 3. Upper and Lower Surface Transformation (Eq. 1)
    x_U = (x_bar - y_t_bar * np.sin(theta)) * chord
    y_U = (y_c_bar + y_t_bar * np.cos(theta)) * chord
    
    x_L = (x_bar + y_t_bar * np.sin(theta)) * chord
    y_L = (y_c_bar - y_t_bar * np.cos(theta)) * chord
    
    # Reassemble from Trailing Edge upper to LE, then to Trailing Edge lower
    x_coords = np.concatenate([x_U[::-1], x_L[1:]])
    y_coords = np.concatenate([y_U[::-1], y_L[1:]])
    
    return x_coords, y_coords

# Generate coordinates for Root Chord (c = 0.335 m)
x_root, y_root = generate_naca_4digit(m=0.04, p=0.4, t=0.15, chord=0.335, n_points=120)

# Export to XFLR5 / SolidWorks .dat format
filename = "NACA4415_Skywalker_V8_Root.dat"
with open(filename, "w") as f:
    f.write("NACA 4415 Skywalker V8 Root Airfoil\n")
    for xi, yi in zip(x_root, y_root):
        f.write(f"{xi/0.335:12.6f} {yi/0.335:12.6f}\n")

print(f"✅ File '{filename}' generated successfully!")
```

---

# 📋 7. Summary Master Reference Sheet

| Parameter / Output | Symbol | Governing Mathematical Formula | Calculated Value |
|:---|:---:|:---|:---:|
| **Wingspan** | $b$ | Baseline spec | $2.35 \text{ m}$ |
| **Wing Planform Area** | $S$ | $S = \frac{c_r + c_t}{2} \cdot b$ | $0.6639 \text{ m}^2$ |
| **Aspect Ratio** | $AR$ | $AR = b^2 / S$ | $8.32$ |
| **Mean Aerodyn. Chord** | $\bar{c}$ (MAC) | $\frac{2}{3} c_r \left(\frac{1+\lambda+\lambda^2}{1+\lambda}\right)$ | $0.286 \text{ m}$ ($286 \text{ mm}$) |
| **Nose Radius (Root)** | $r_{t,\text{root}}$ | $1.1019 (t/c)^2 \cdot c_r$ | $8.31 \text{ mm}$ |
| **Zero-Lift AoA** | $\alpha_{L=0}$ | $-\frac{1}{\pi}\int_0^\pi \frac{dy_c}{dx}(1-\cos\theta_0)d\theta_0$ | $-3.8^\circ$ |
| **Max Lift-to-Drag Ratio** | $(L/D)_{\max}$ | $\frac{1}{2}\sqrt{\frac{\pi AR e}{C_{D0}}}$ | $\mathbf{16.16 : 1}$ |
| **Best Glide Speed** | $V_{bg}$ | $\sqrt{\frac{2W}{\rho S}} (\pi AR e C_{D0})^{-1/4}$ | $\mathbf{8.24 \text{ m/s}}$ ($29.7 \text{ km/h}$) |
| **Minimum Sink Speed** | $V_{ms}$ | $0.7598 \cdot V_{bg}$ | $\mathbf{6.26 \text{ m/s}}$ ($22.5 \text{ km/h}$) |
| **Minimum Sink Rate** | $V_{z,\min}$ | $V_{ms} (C_D/C_L)_{ms}$ | $\mathbf{0.447 \text{ m/s}}$ |

---
*Official Mathematical Reference Document for the Skywalker V8 Custom UAV Project.*
