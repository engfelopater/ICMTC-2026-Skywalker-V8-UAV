# Complete UAV Aircraft Sizing, Empennage & 3D Integration Guide
## From 2D Airfoil to Full 3D Aircraft Configuration
**Author:** Aerospace Engineering Systems & Flight Dynamics  
**Target Focus:** Complete UAV Sizing Ratios, Tail Mechanics, Stability Coupling & Control  

---

## 1. WHY THE AIRFOIL IS ONLY 10% OF THE PROBLEM

In aerospace design, selecting an airfoil is an isolated 2D optimization problem. The real challenge—where 90% of student and industrial UAV projects fail—is **Total Aircraft Synthesis**:

```
        2D Airfoil Section (Cl, Cd, Cm)
                    │
                    ▼
       ┌────────────────────────┐
       │ 3D Wing Planform (S,b) │ ◄──────┐
       └───────────┬────────────┘        │
                   │ Downwash (ε)        │ Aero-Elastic &
                   ▼                     │ Static Stability
       ┌────────────────────────┐        │ Feedback Loop
       │  Tail Sizing (SH, SV)  │ ◄──────┤
       └───────────┬────────────┘        │
                   │ Moment Arms (lH)    │
                   ▼                     │
       ┌────────────────────────┐        │
       │ Fuselage Sizing (L/b)  │ ───────┘
       └────────────────────────┘
```

If any link in this chain is incorrectly proportioned:
* **Short Fuselage:** Tail arm is too small $\implies$ requires a massive, heavy tail $\implies$ shifts CG aft $\implies$ catastrophic pitch instability.
* **Long Fuselage:** Excessive wetted surface area $\implies$ high parasitic skin friction drag $\implies$ tail boom flutter and structural bending.
* **Incorrect Tail Volume:** Elevator cannot trim out the wing's pitching moment ($C_m$) $\implies$ aircraft dives or stalls uncontrollably.

---

## 2. THE GOLDEN SIZING RATIOS (EMPIRICAL BENCHMARKS FOR UAVs)

Across decades of aeronautical engineering (Raymer, Roskam, Anderson), fixed-wing UAVs conform to precise geometric ratios:

| Ratio / Parameter | Typical UAV Range | Skywalker V8 Baseline | Engineering Rationale |
| :--- | :---: | :---: | :--- |
| **Fuselage Length / Wingspan ($L_{fuse} / b$)** | **$0.55 - 0.75$** | **$0.574$** ($1.35\text{ m} / 2.35\text{ m}$) | Balances tail moment arm against fuselage parasitic wetted area. |
| **Tail Moment Arm / Fuselage ($l_H / L_{fuse}$)** | **$0.55 - 0.65$** | **$0.630$** ($0.85\text{ m} / 1.35\text{ m}$) | Maximizes control leverage while keeping the tail structure stiff. |
| **Horizontal Tail Area / Wing Area ($S_H / S_w$)** | **$15\% - 25\%$** | **$18.5\%$** ($0.123\text{ m}^2 / 0.664\text{ m}^2$) | Necessary to trim wing camber pitching moments ($C_m$). |
| **Vertical Tail Area / Wing Area ($S_V / S_w$)** | **$7\% - 12\%$** | **$9.7\%$** ($0.064\text{ m}^2 / 0.664\text{ m}^2$) | Provides directional weathercock stability ($C_{n\beta} > 0$). |
| **Wing Aspect Ratio ($AR = b^2/S$)** | **$7.0 - 12.0$** (Glider/UAV) | **$8.322$** | High $AR$ suppresses induced drag ($C_{Di} \propto 1/AR$). |
| **Wing Taper Ratio ($\lambda = c_t/c_r$)** | **$0.60 - 0.70$** | **$0.6866$** ($230 / 335$) | Mimics elliptical lift distribution with straight-taper construction. |
| **Horizontal Tail Aspect Ratio ($AR_H$)** | **$3.0 - 5.0$** | **$3.44$** ($b_H = 650, c_H = 190$) | Lower than wing to ensure tail stalls *after* the main wing. |
| **Vertical Tail Aspect Ratio ($AR_V$)** | **$1.2 - 2.0$** | **$1.22$** ($b_V = 280, c_V = 230$) | Short and stiff to resist torsional boom twisting. |

---

## 3. 3D WING DESIGN: HOW A PROFILE BECOMES A REAL WING

Transforming a 2D airfoil into a high-performance 3D wing requires mastering five geometric parameters:

```
                            3D WING ARCHITECTURE
                                     
           |<------------------- Semi-Span (b/2) -------------------->|
           +----------------------------------------------------------+
           | Root Chord (c_r)                                         |
     =====>|                               \ Tip Chord (c_t)          |=====>
   Airflow |                                \                         | Airflow
           |                                 \                        |
           +----------------------------------\-----------------------+
           |<- Leading Edge Sweep (Λ_LE) ->|   \<- Washout Twist (θ) ->|
```

### 3.1 Aspect Ratio ($AR$) & Induced Drag Physics
While 2D airfoils have only profile drag ($C_d$), a 3D wing generates **Induced Drag ($C_{Di}$)** due to wingtip vortices:
$$C_{Di} = \frac{C_L^2}{\pi \cdot AR \cdot e}$$
* **High $AR$ ($>10$):** Minimizes induced drag, ideal for thermal gliders, but increases root bending moment and structural weight.
* **Moderate $AR$ ($7-9$):** Best compromise for utility UAVs balancing aerodynamic efficiency with carbon spar weight.

### 3.2 Taper Ratio ($\lambda = c_t / c_r$)
* Prandtl proved that an **Elliptical Lift Distribution** yields minimum induced drag ($e = 1.0$).
* Manufacturing an elliptical wing is complex. A straight tapered wing with **$\lambda \approx 0.65 - 0.70$** achieves $99\%$ of the elliptical efficiency ($e \approx 0.98$ for unswept wings).

### 3.3 Leading-Edge Sweep Angle ($\Lambda_{LE}$)
* In subsonic UAVs, sweep is **not** for transonic wave drag. It is used for:
  1. **Center of Gravity (CG) Management:** Sweeping the wing back shifts the aerodynamic center rearward, helping balance heavy forward payloads.
  2. **Lateral Stability ($C_{l\beta}$):** Sweep acts like dihedral; $10^\circ$ of sweep provides roughly $1^\circ$ of effective dihedral.
* *Drawback:* Sweep induces spanwise boundary-layer drift towards the tips, promoting **premature tip-stall**.

### 3.4 Geometric Washout (Twist Angle $\theta_{twist}$)
* To combat tip-stall induced by sweep and taper, the wingtip is twisted nose-down by **$-2.0^\circ \text{ to } -3.0^\circ$** relative to the root.
* **The Safety Rule:** The wing root must reach its stall angle of attack *before* the wingtip. This ensures:
  1. The aircraft pitches nose-down naturally at stall (stall recovery).
  2. The ailerons (located at the tips) remain fully functional during high-angle maneuvers.

### 3.5 Dihedral Angle ($\Gamma_d$) & Wing Placement
* **Dihedral:** Wingtips raised higher than the root. Produces restoring roll moment when slipping ($C_{l\beta} < 0$).
* **High Wing vs Low Wing:**
  * High-wing placement introduces a "pendulum effect" and fuselage crossflow that adds **$+1.0^\circ \text{ to } +2.0^\circ$ of effective dihedral**.
  * A high-wing UAV requires only $\Gamma_d \approx +2^\circ \text{ to } +3.5^\circ$, whereas a low-wing UAV requires $\Gamma_d \approx +5^\circ \text{ to } +7^\circ$ for equivalent spiral stability.

---

## 4. EMPENNAGE (TAIL) SIZING: THE MATHEMATICAL VOLUME METHOD

The tail does not generate lift to carry weight; it generates forces to provide **stability, trim, and maneuverability**.

```
                +---------------------------------------+
                |          THE TAIL MOMENT ARM          |
                +---------------------------------------+
                   Wing Aerodynamic Center (x_ac,w)
                               │
                               │<──────── l_H ────────>│
                        ───────┼───────────────────────┼───────
                             [ WING ]               [ TAIL ]
                                                        │
                                                        ▼
                                           Generates restoring moment
                                           M = - L_t * l_H
```

### 4.1 Horizontal Tail Volume Coefficient ($V_H$)
The control authority of the horizontal stabilizer is governed by:
$$V_H = \frac{S_H \cdot l_H}{S_w \cdot \bar{c}}$$
Where:
* $S_H$: Horizontal tail planform area.
* $l_H$: Tail moment arm (distance between wing aerodynamic center and tail aerodynamic center).
* $S_w$: Main wing planform area.
* $\bar{c}$: Main wing mean aerodynamic chord ($MAC$).

**Sizing Guidelines:**
* For mild camber airfoils (NACA 2412, Clark Y): $V_H \approx 0.45 - 0.50$.
* For highly cambered airfoils (E423, S1223): $V_H \ge \mathbf{0.55 - 0.65}$ (mandatory to overcome strong $C_{m,ac} \approx -0.22$).

### 4.2 Vertical Tail Volume Coefficient ($V_V$)
The directional (yaw/rudder) authority is governed by:
$$V_V = \frac{S_V \cdot l_V}{S_w \cdot b}$$
Where:
* $S_V$: Vertical fin planform area.
* $l_V$: Vertical tail moment arm.
* $b$: Main wingspan.

**Sizing Guidelines:**
* Standard tractor propeller UAVs: $V_V \approx \mathbf{0.030 - 0.045}$.
* Twin-engine or high-crosswind UAVs: $V_V \ge 0.050$.

---

## 5. LONGITUDINAL STABILITY: THE CENTER OF GRAVITY (CG) EQUATION

An airplane is statically stable in pitch if and only if any disturbance in angle of attack produces a restoring moment:
$$\frac{dC_m}{d\alpha} < 0$$

```
                         AIRCRAFT PITCH STABILITY AXIS
                         
                Leading Edge 
                    │
                    ├── x_cg (Center of Gravity)
                    │       │
                    │       ├── x_ac,w (Wing AC @ 25% MAC)
                    │       │       │
                    │       │       └── x_np (Neutral Point)
                    ▼       ▼               ▼
               ─────┼───────┼───────────────┼─────────────> Chord x
                            |<-- Static ──->|
                            |    Margin     |
```

### 5.1 The Aircraft Neutral Point ($x_{np}$)
The Neutral Point is the aerodynamic center of the *complete aircraft* (wing + fuselage + tail). Sited along the MAC:
$$\frac{x_{np}}{\bar{c}} = \frac{x_{ac,w}}{\bar{c}} - \frac{C_{m\alpha,fus}}{C_{L\alpha,w}} + \eta_t \frac{S_H}{S_w}\frac{l_H}{\bar{c}}\frac{C_{L\alpha,t}}{C_{L\alpha,w}}\left(1 - \frac{d\epsilon}{d\alpha}\right)$$

Where:
* $\eta_t \approx 0.90$: Dynamic pressure ratio at the tail ($q_t / q_\infty$).
* $\frac{d\epsilon}{d\alpha} = \frac{2 C_{L\alpha,w}}{\pi \cdot AR}$: The **Downwash Gradient** (the wing's downwash reduces the tail's effective angle of attack).

### 5.2 The Static Margin ($SM$)
Static Margin represents the inherent pitch stability of the aircraft:
$$SM = \frac{x_{np} - x_{cg}}{\bar{c}}$$

* **If $x_{cg} > x_{np}$ ($SM < 0$):** Statically unstable. The aircraft will pitch up violently and diverge into a flat spin or structural failure.
* **If $x_{cg} = x_{np}$ ($SM = 0$):** Neutral stability. Highly maneuverable, zero control restoring force (acrobatic/fighter jets).
* **If $x_{cg} < x_{np}$ ($SM > 0$):** Statically stable. The nose naturally drops when speed drops, recovering automatically.
  * **Optimal Target for Autonomous UAVs:** $\mathbf{SM = 10\% - 15\%}$ ($0.10 - 0.15$).

---

## 6. CONTROL SURFACES: SIZING ELEVATORS, AILERONS & RUDDER

Control surfaces alter the effective camber of the lifting surface when deflected.

```
       Main Wing / Tail Chord (c)
   |----------------------------------------->|
   +------------------------------------+-----+
   | Fixed Stabilizing Surface          | Flap/Control Surface
   +------------------------------------+-----+
                                        |<--->|
                                       Chord Ratio (c_f / c)
```

### 6.1 Control Surface Sizing Table
| Control Surface | Spanwise Location | Chord Ratio ($c_f / c$) | Maximum Deflection | Function & Authority |
| :--- | :--- | :---: | :---: | :--- |
| **Ailerons** | $60\% - 95\%$ of semi-span ($b/2$) | $20\% - 25\%$ | $\pm 20^\circ$ | Roll rate ($\dot{p} \ge 45^\circ/\text{s}$ for agile obstacle avoidance). |
| **Elevator** | Full span of horizontal tail | $30\% - 40\%$ | $+25^\circ / -20^\circ$ | Takeoff rotation within $30\text{ m}$ box; pitch trim. |
| **Rudder** | $70\% - 100\%$ of vertical fin height | $30\% - 40\%$ | $\pm 25^\circ$ | Crosswind landing alignment ($5-8\text{ m/s}$ crosswind). |
| **Flaps (Optional)**| $15\% - 55\%$ of semi-span (inboard) | $25\% - 30\%$ | $+30^\circ \text{ to } +45^\circ$| Reduces stall speed ($V_s$) by increasing $C_{L,max}$ by $0.4-0.6$. |

---

## 7. STEP-BY-STEP CONCEPTUAL SIZING ALGORITHM (THE DESIGN SPIRAL)

When starting any new fixed-wing UAV from scratch, follow this exact mathematical sequence:

```mermaid
sequenceDiagram
    participant M as 1. Mission Constraints
    participant W as 2. Wing Sizing (S, b)
    participant T as 3. Tail Sizing (SH, SV)
    participant B as 4. Fuselage & Arms
    participant S as 5. Stability & CG Check

    M->>W: MTOW (10kg) + V_stall (12m/s) -> Compute Wing Area S
    W->>W: Choose Aspect Ratio AR -> Compute Span b & MAC
    W->>B: Set Fuselage Length L = 0.6 * b -> Set Tail Arm lH = 0.6 * L
    W->>T: Apply Tail Volumes (VH=0.55, VV=0.035) -> Compute SH, SV
    T->>S: Compute Downwash (dε/dα) -> Determine Neutral Point x_np
    S->>S: Enforce Static Margin SM = 12% -> Determine Required CG Position
    S-->>M: Iterate mass distribution until physical CG matches required CG
```

### Step 1: Calculate Wing Planform Area ($S_w$)
From the stall speed requirement ($V_s$) and MTOW:
$$S_w = \frac{2 W}{\rho_\infty V_s^2 C_{L,max}}$$

### Step 2: Determine Wingspan ($b$) and Chords ($c_r, c_t$)
Select Aspect Ratio ($AR$) based on mission efficiency:
$$b = \sqrt{AR \cdot S_w}$$
$$c_r = \frac{2 S_w}{b (1 + \lambda)}, \quad c_t = \lambda \cdot c_r$$

### Step 3: Size the Fuselage and Tail Arm
Set fuselage length based on golden ratios:
$$L_{fuse} \approx 0.58 \cdot b$$
$$l_H \approx 0.63 \cdot L_{fuse}$$

### Step 4: Calculate Tail Areas ($S_H, S_V$)
$$S_H = \frac{V_H \cdot S_w \cdot \bar{c}}{l_H}, \quad S_V = \frac{V_V \cdot S_w \cdot b}{l_V}$$

### Step 5: Solve for Neutral Point and Balance the CG
Compute $x_{np}$ and mandate:
$$x_{cg} = x_{np} - 0.12 \bar{c}$$
*Arrange batteries, motor, and payload so the physical balance point lands exactly on $x_{cg}$.*
