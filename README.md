# ⚡ Diploma in Electric Vehicle — Course 1 Notes

Handwritten class notes of **Course 1 – Diploma in Electric Vehicle**, converted into clean, readable Markdown with formulas, an animated diagram and a fully solved assignment.

## 📘 About the Course

The **Diploma in Electric Vehicle** is a program that teaches the engineering fundamentals behind electric vehicles (EVs). **Course 1** starts from the basics: *how a vehicle moves and which forces it must overcome*. This understanding is the foundation for later topics such as motor selection, torque/power requirement and battery sizing.

**Module 1 – Vehicle Dynamics** covers:

- Forces acting on a vehicle (weight, normal load, climbing force, rolling resistance, aerodynamic drag)
- Aerodynamic drag formula and its unit derivation
- Road grade / incline (in % and in degrees)
- Rolling resistance and climbing force
- Unit conversions (km/h ↔ m/s, degrees ↔ radians)
- **Assignment 2.1** – force calculations for 2-, 3- and 4-wheelers

## 🎯 What You Get in This Repository

| Item | Description |
|---|---|
| 📝 Complete notes | All formulas and definitions from Module 1, with variable meanings and units |
| 🎞️ Animated diagram | Vehicle on an incline showing every force appearing step by step |
| 🧮 Solved Assignment 2.1 | Step-by-step calculations and a final results table |
| 📊 Quick comparison | How drag, rolling resistance and climbing force change with vehicle type and speed |

## 🧠 What You Will Learn

- Calculate **aerodynamic drag** at different speeds and see why it grows with v²
- Calculate **rolling resistance** and **climbing force** for a given load and slope
- Convert between **grade %** and **slope angle**
- Compare the forces on small (2W) and large (4W) vehicles

## 📁 Repository Structure

```
├── README.md                  # Course overview + complete notes + assignment solution
└── assets/
    └── vehicle-forces.svg     # Animated force diagram used in this README
```

## 🛠️ Prerequisites

Basic physics (forces, Newton's laws) and trigonometry (sin, cos, tan). No software is needed — just read the notes on GitHub.

---

# 📖 Notes — Module 1: Vehicle Dynamics


![Animated force diagram of a vehicle on an incline](assets/vehicle-forces.svg)

*Animation: forces appear one by one — weight → normal load → climbing force → rolling resistance → aerodynamic drag.*

## Contents
1. [Acting Forces](#1-acting-forces)
2. [Aerodynamic Drag](#2-aerodynamic-drag)
3. [Grade / Incline](#3-grade--incline)
4. [Rolling Resistance](#4-rolling-resistance)
5. [Climbing Force](#5-climbing-force)
6. [Assignment 2.1 — Solution](#assignment-21)

---

## 1) Acting Forces

A vehicle moving on an incline of angle $\theta$ experiences:

| Force | Expression | Direction |
|---|---|---|
| Weight | $mg$ | Vertically down |
| Normal component of weight | $mg\cos\theta$ | Perpendicular to the slope |
| Climbing (gradient) force | $mg\sin\theta$ | Along the slope, downhill |
| Rolling resistance | $\mu\, mg\cos\theta$ | Opposes motion at the tyres |
| Aerodynamic drag | $\tfrac12 \rho C_D A v^2$ | Opposes motion (air) |

---

## 2) Aerodynamic Drag

$$F_{drag} = \frac{1}{2} \times \rho \times C_D \times A \times v^2$$

where

1. $v$ = velocity (m/s)
2. $\rho$ = air density = 1.2 kg/m³
3. $A$ = vehicle frontal (projected) area (m²)
4. $C_D$ = drag coefficient (dimensionless)

### Unit of aerodynamic drag

$$\frac{\text{kg}}{\text{m}^3} \times \text{m}^2 \times \left(\frac{\text{m}}{\text{s}}\right)^2 = \frac{\text{kg·m}}{\text{s}^2} = \text{Newton (N)}$$

---

## 3) Grade / Incline

With rise $p$ (height of grade) and base $b$:

$$\text{Grade (\%)} = \frac{\text{Height of grade}}{\text{Base of grade}} \times 100 = \frac{p}{b}\times 100\ \%$$

$$\text{Grade (degree)} = \tan^{-1}\!\left(\frac{p}{b}\right)$$

---

## 4) Rolling Resistance

$$F_{roll} = mg\,\mu\cos\theta$$

where

- $m$ = permissible load (total vehicle mass)
- $\mu$ = rolling coefficient

## 5) Climbing Force

$$F_{climb} = mg\sin\theta$$

Maximum grade: $\theta^\circ = \dfrac{\theta\,\pi}{180}$ radians.

**Speed conversion:** $1\ \text{km/h} = \dfrac{1000}{3600}\ \text{m/s} = \dfrac{1}{3.6}\ \text{m/s}$

---

<a id="assignment-21"></a>
## Assignment 2.1

**Problem:** Compute the force due to drag, rolling resistance and gradient for the following vehicles, assuming $\rho = 1.2\ \text{kg/m}^3$ and $\theta = 8^\circ$. For the three vehicles in the table, find the aerodynamic drag at velocities $V_1$ & $V_2$, and also find the rolling resistance.

| Vehicle | m (kg) | C<sub>D</sub> | A (m²) | μ | V1 (km/h) | V2 (km/h) | Tyre radius (m) |
|---|---|---|---|---|---|---|---|
| 1) 2-wheeler | 200 | 0.9 | 0.6 | 0.015 | 30 | 80 | 0.28 |
| 2) 3-wheeler | 600 | 0.45 | 1.6 | – | 30 | 80 | 0.2 |
| 3) 4-wheeler | 1500 | 0.3 | 2.5 | – | 30 | 80 | 0.3 |

### Common values (g = 9.81 m/s²)

- $V_1 = 30/3.6 = 8.333$ m/s → $V_1^2 = 69.44$
- $V_2 = 80/3.6 = 22.222$ m/s → $V_2^2 = 493.83$
- $\cos 8^\circ = 0.99027$, $\sin 8^\circ = 0.13917$
- Grade $= \tan 8^\circ \times 100 = 14.05\ \%$ ; $8^\circ = 0.1396$ rad

### Step 1 — Aerodynamic drag, $F = 0.5 \times 1.2 \times C_D A \times v^2$

**2-wheeler** ($C_D A = 0.9 \times 0.6 = 0.54$)
- $V_1$: $0.6 \times 0.54 \times 69.44 = \mathbf{22.5\ N}$
- $V_2$: $0.6 \times 0.54 \times 493.83 = \mathbf{160.0\ N}$

**3-wheeler** ($C_D A = 0.45 \times 1.6 = 0.72$)
- $V_1$: $0.6 \times 0.72 \times 69.44 = \mathbf{30.0\ N}$
- $V_2$: $0.6 \times 0.72 \times 493.83 = \mathbf{213.3\ N}$

**4-wheeler** ($C_D A = 0.3 \times 2.5 = 0.75$)
- $V_1$: $0.6 \times 0.75 \times 69.44 = \mathbf{31.25\ N}$
- $V_2$: $0.6 \times 0.75 \times 493.83 = \mathbf{222.2\ N}$

### Step 2 — Rolling resistance, $F_{roll} = m g \mu \cos\theta$

**2-wheeler:** $200 \times 9.81 \times 0.015 \times 0.99027 = \mathbf{29.14\ N}$

> μ is not given for the 3- and 4-wheeler (marked "–" in the table). The values below **assume μ = 0.015** (same as the 2-wheeler) — replace with your sheet's value if provided.

**3-wheeler:** $600 \times 9.81 \times 0.015 \times 0.99027 = \mathbf{87.43\ N}$ *(assumed μ)*

**4-wheeler:** $1500 \times 9.81 \times 0.015 \times 0.99027 = \mathbf{218.58\ N}$ *(assumed μ)*

### Step 3 — Gradient (climbing) force, $F = m g \sin\theta$

- 2-wheeler: $200 \times 9.81 \times 0.13917 = \mathbf{273.06\ N}$
- 3-wheeler: $600 \times 9.81 \times 0.13917 = \mathbf{819.17\ N}$
- 4-wheeler: $1500 \times 9.81 \times 0.13917 = \mathbf{2047.93\ N}$

### Final results (θ = 8°)

| Vehicle | Drag @ 30 km/h (N) | Drag @ 80 km/h (N) | Rolling resistance (N) | Climbing force (N) |
|---|---|---|---|---|
| 2-wheeler | 22.50 | 160.00 | 29.14 | 273.06 |
| 3-wheeler | 30.00 | 213.33 | 87.43* | 819.17 |
| 4-wheeler | 31.25 | 222.22 | 218.58* | 2047.93 |

\* assumed μ = 0.015

> **Observation:** drag rises with $v^2$ (≈ 7.1× from 30 → 80 km/h), while rolling resistance and climbing force depend only on mass and slope.
> The tyre radius is not needed for these forces; it is used later to convert force to wheel torque ($T = F \times r$).
