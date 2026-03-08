# Study of Machining Processes Using Finite Element Method

**Author:** Paouleanos Paris  
**Supervisor:** Tapoglou Nikolaos, Assistant Professor  
**Institution:** International Hellenic University – School of Mechanical Engineering Vehicles

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Literature Review](#2-literature-review)
3. [Simulation and Analysis Model](#3-simulation-and-analysis-model)
4. [Computational Analysis](#4-computational-analysis)
5. [Results](#5-results)
6. [Repository Structure](#repository-structure)

---

## 1. Introduction

Toothed wheels are the most common mechanical components used for motion and power transmission. The **Power Skiving** method is a modern gear machining technology, which combines characteristics of Gear Shaping and Gear Hobbing. This process presents certain advantages over traditional methods.

The purpose of this thesis is the analysis of the mechanical behaviors of the cutting tool as well as the chip of the workpiece, emphasizing the study of **stresses**, **cutting forces**, and **deformations** resulting from the Power Skiving process. The analysis is done through the **Finite Element Method (FEM)**, using the **Ansys** software.

---

## 2. Literature Review

### 2.1 Categories of Toothed Wheels

#### 2.1.1 Spur Gears

Spur gears have teeth parallel to the axis of rotation, allowing direct engagement with the corresponding gear. Their design is simple and they exhibit relatively low power transmission losses. Key design parameters include the **module (m)**, the **pressure angle (φ)** (typically 20°), and the **tooth width (b)**.

![Figure 2.1 – Spur Gears](thesis-source/images/figure2.1.png)  
*Figure 2.1: Spur gears*

---

#### 2.1.2 Helical Gears

In helical gears, the teeth are at an angle relative to the wheel axis, resulting in smoother transmission with reduced vibrations and noise. The helix angle typically ranges from **15° to 30°**.

![Figure 2.2 – Helical Gear Teeth](thesis-source/images/figure2.2.png)  
*Figure 2.2: Right-hand and left-hand teeth*

---

#### 2.1.3 Herringbone Gears

Herringbone gears consist of two gears with teeth of opposite inclination joined in one body. Axial forces cancel out and continuous tooth contact is maintained. They are ideal for high-load industrial applications.

![Figure 2.3 – Helical Gear](thesis-source/images/figure2.3.png)  
*Figure 2.3: Helical gear*

---

#### 2.1.4 Bevel Gears

Bevel gears have a conical shape and transmit motion between two intersecting axes. They are widely used in gearboxes and vehicle differentials.

![Figure 2.4 – Herringbone Gear](thesis-source/images/figure2.4.png)  
*Figure 2.4: Herringbone gear*

---

#### 2.1.5 Hypoid Gears

A variation of bevel gears where the gear axes **do not intersect**, creating an eccentricity that enables higher torque transmission. Commonly used in vehicle gearboxes and wind turbines.

---

#### 2.1.6 Internal Gears

Teeth are located on the inner side of the ring wheel. They cooperate with spur gears in planetary transmission systems, offering compact design and reduced friction losses.

![Figure 2.5 – Bevel Gears](thesis-source/images/figure2.5.png)  
*Figure 2.5: Bevel gears*

---

### 2.2 Basic Terminology

| Parameter | Symbol | Formula |
|---|---|---|
| Module | m | `m = Dp / z` |
| Gear Ratio | i | `i = n₂ / n₁` |
| Reference Diameter | d | `d = z · m` |
| Tip Diameter | da | `da = d + 2m` |
| Root Diameter | df | `df = d – 2.5m` |
| Clearance | c | `c = 0.25 · m` |
| Center Distance | a | `a = (d₁ + d₂) / 2` |
| Base Circle Diameter | db | `db = d · cos(α)` |

---

### 2.3 Gear Materials

| Material | Example Grades | Key Property |
|---|---|---|
| Carbon Steel | C45, S45C | High strength, heat-treatable |
| Stainless Steel | SUS303, SUS304 | Corrosion resistant |
| Alloy Steel | SCM440, SCM415 | Wear & heat resistant |
| Aluminum / Copper | — | Low weight, low friction |
| Plastics | PA, POM | Low friction, no lubrication |
| Cast Copper Alloys | CAC502, CAC702 | Excellent wear resistance |

---

### 2.5 Gear Manufacturing Technologies

#### 2.5.5 Power Skiving

Power Skiving is a modern gear machining method combining the advantages of **hobbing** and **shaping**, offering faster and more accurate production. The cutting tool and workpiece rotate simultaneously at different speeds, with a tool angle of **10°–45°**.

**Advantages:**
- Excellent machining speed
- Superior surface quality
- Machines both internal and external gears
- Single-stage process — reduced production cost

---

## 3. Simulation and Analysis Model

### 3.1 Finite Element Method (FEM)

The Finite Element Method is based on the discretization of a continuous field into a finite number of smaller elements connected via nodes. The fundamental equilibrium equation is:

$$\nabla \cdot \sigma + f = 0$$

where **σ** is the stress tensor and **f** is body forces per unit volume.

Strain-displacement and constitutive relations:

$$\varepsilon = \frac{1}{2}\left(\nabla u + (\nabla u)^T\right), \quad \sigma = D \cdot \varepsilon$$

The discrete form solved by ANSYS:

$$K \cdot U = F$$

where **K** is the stiffness matrix, **U** is the nodal displacement vector, and **F** is the external force vector.

![Figure 3.1 – FEM Nodes and Elements](thesis-source/images/figure3.1.png)  
*Figure 3.1: Example of nodes and division into elements*

---

## 4. Computational Analysis

The simulation was performed in **ANSYS** using the following workflow:

1. Creation of cutting tool profile
2. Placement of the tool in 3D space
3. Definition of material properties and boundary conditions
4. Meshing and solution
5. Post-processing — stress, strain, and deformation visualization

---

## 5. Results

Simulation results across different cutting positions are shown below.

![Result 1 – Stress Distribution](simulations/results/result1.png)  
*Stress distribution during Power Skiving*

![Result 2 – Strain Analysis](simulations/results/result2.png)  
*Strain analysis at cutting tool contact zone*

![Result 3 – Deformation](simulations/results/result3.png)  
*Deformation of chip at workpiece surface*

Additional figures from the results chapter:

![Figure 5.9](images/figure5.9.png)  
*Figure 5.9*

![Figure 5.10](images/figure5.10.png)  
*Figure 5.10*

---

## Repository Structure

```
thesis-portfolio/
├── README.md                        ← this file
├── thesis.pdf                       ← final submitted thesis
├── thesis-source/
│   ├── thesis.docx                  ← editable source document
│   └── images/                      ← figures used in the thesis
│       ├── figure2.1.png
│       ├── figure2.2.png
│       ├── figure2.3.png
│       ├── figure2.4.png
│       ├── figure2.5.png
│       └── figure3.1.png
├── simulations/
│   ├── ansys-model-files/           ← ANSYS project files
│   └── results/                     ← exported simulation images
│       ├── result1.png
│       ├── result2.png
│       └── result3.png
├── presentations/
│   └── thesis-defense.pptx         ← defense presentation
└── images/                          ← key result figures
    ├── figure5.9.png
    └── figure5.10.png
```
