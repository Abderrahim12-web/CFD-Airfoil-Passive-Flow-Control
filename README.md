
# CFD Investigation of Passive Flow Control Using Surface Dimples

## 1. Project Overview

This project investigates the aerodynamic performance of smooth and dimpled NACA 0018, NACA 0021, and NACA 4412 airfoils using Computational Fluid Dynamics (CFD).

The study explores the potential of surface dimples as a passive flow-control technique to influence boundary-layer development, delay flow separation, and modify aerodynamic performance.

## 2. Research Objectives

- Investigate the influence of surface dimples on boundary-layer behaviour.
- Examine flow separation characteristics at different angles of attack.
- Evaluate changes in lift and drag coefficients.
- Compare smooth and dimpled airfoil configurations.
- Assess the effectiveness of surface dimples for passive flow control.

## 3. Airfoil Geometries

Three NACA airfoil profiles are considered:

- NACA 0018
- NACA 0021
- NACA 4412

Both smooth and dimpled configurations are investigated.

## 4. Dimple Geometric Parameters

The dimple configurations use the following geometric parameters:

| Airfoil | Dimple Count | Radius (m) | Chordwise Positions (%c) |
|---|---:|---:|---|
| NACA 0018 | 14 | 0.005 | 17, 25, 28, 34, 38, 40, 42, 48, 50, 55, 60, 65, 70, 75 |
| NACA 0021 | 5 | 0.005 | 7, 10, 15, 17, 70 |
| NACA 4412 | 6 | 0.005 | 3, 5, 7, 10, 12, 14 |

## 5. Numerical Methodology

The numerical investigation is conducted using ANSYS Fluent.

**Simulation details:**

- Solver: ANSYS Fluent
- Reynolds number: 342,000
- Turbulence model: Transition SST
- Freestream velocity: 5 m/s
- Chord length: 1 m
- Angles of attack: 0°, 5°, 10°, and 15°
- Configurations: Smooth 2D and dimpled 3D airfoils

## 6. Results and Analysis

The investigation focuses on:

- Velocity and pressure distributions
- Boundary-layer development
- Flow separation and reattachment
- Lift coefficient (CL)
- Drag coefficient (CD)
- Comparative aerodynamic performance

Simulation contours, mesh visualizations, and aerodynamic comparison plots will be documented here as results become available.

| Airfoil | AoA | Lift Change | Drag Change | L/D Change |
|---|---:|---:|---:|---:|
| NACA 0018 | 15° | +29.06% | -21.18% | +63.76% |
| NACA 0021 | 15° | +46.72% | Increased | Decreased |
| NACA 4412 | 15° | +70.04% | -24.52% | +125.14% |

The results indicate that the aerodynamic influence of surface dimples varies considerably with airfoil geometry and angle of attack.
Among the investigated configurations, the dimpled NACA 4412 at 15° AoA demonstrated the largest improvement, achieving a 70.04% increase in lift and a 125.14% improvement in lift-to-drag ratio while reducing drag by 24.52%.

These findings highlight the potential of surface dimples as a passive flow-control technique, although their effectiveness is dependent on the airfoil profile and operating conditions.


## 7. Software and Tools

- ANSYS DesignModeler
- ANSYS Meshing
- ANSYS Fluent
## Research Publication Status

**Manuscript Status:** Completed – Preparing for Submission

The research manuscript based on this investigation has been completed and is being prepared for submission to an Elsevier journal.



---

**Research Area:** Computational Fluid Dynamics | Aerodynamics | Passive Flow Control | Boundary-Layer Control
