---
layout: project
title: Bridge Design and Analysis
description: ENGRD 2020 Bridge Design and Analysis
featured: true
image: /assets/images/Howe-Truss-Bridge.webp
imagealt: Truss Bridge
---

# 1. Executive Summary and Design Objectives

The Ithaca community is planning to construct a lightweight pedestrian bridge across a
narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction. Our goal is to propose a truss design, including material selction

Design Objectives
- Span: 12m, Height: 2-3m, Width: 2m
- Must support a uniform load across the length: 30kN
- Minimum Factor of safety of 2
- Maximum allowable vertical deflection: 25mm
- Structural Configuration: Pin-jointed Planar Truss

# 2. Conceptual Design and Proposed Truss Geometry

## 2.1 Initial Design Concepts

First, it helpful to keep the design general and sketch out the overall layout of the problem. This first sketch contains the overall general truss design, with one end of the bridge pinned and the other on a roller.

![Truss design](../../assets/images/Untitled1000.jpg)

![Truss design](../../assets/images/Untitled1001.jpg)


## 2.2 Proposed Truss Geometry

Based on the initial design requriements, I decided to initially go for a Warren truss design, where the geometry consists of alternating diagnals along the length of the bridge. The height will be 2m, and to maintain symmetry, the truss will be divided into 6 "panels", each 2m long, to divide the load up among its members.

This Warren truss is a much simpler design compared to other designs, and its simple geometry makes effective use of material. Furthermore, this bridge is relatively small and therefore the loads will not be too complicated to require more complex support modes.

## 2.3 Dimensioned Engineering Drawing

This design includes:
- 9 Horizontal members - 2m
- 2 Horizontal members - 3m
- 2 Vertical members - 2m
- 8 Interior Diagonal members - $\sqrt{2^2 + 1^2} = 2.23\text{ m}$
- 2 Outer Diagonal members - $\sqrt{2^2 + 2^2} = 2.83\text{ m}$

Total length: $51.55 \text{ m}$

![Truss design](../../assets/images/Untitled1002.jpg)

We are not sure about the cross section yet, the internal loads from the Free Body Diagram and structural analysis combined with the design criteria will enforce the geometry constraints.

# 3. Structural Loading and Free-Body Diagrams

## 3.1 Applied Loads and Support Conditions

The bridge must support an applied load of $30 \text{ kN}$ split across the two trusses, so $\frac{30}{2} = 15\text{ kN}$ across each individual truss. The support condition is a pin capable of preventing translation, and a roller capable of restricting vertical movement.

## 3.2 Overall Bridge Free-Body Diagram

![Truss design](../../assets/images/Untitled1003.jpg)

Equilibrium analysis to find reaction forces:

$$\sum F_x = 0$$

$$A_x = 0$$

$$\sum M_A = 0$$

$$12(B_y) - 6(15000)= 0$$

$$B_y = 7500 \text{ N}$$

$$\sum F_y = 0$$

$$A_y - 15000 + 7500 = 0$$

$$A_y = 7500 \text{ N}$$

## 3.3 Individual Joint and Member Free-Body Diagrams

Next we need to analyze the individual joints to calculate internal loads in each member to make sure the design can support the loads. It is important to note that every member is a two force member, where every member is only in axial tension/compression and the force aligns with the geometry of the member.

To do method of joints, the force needs to act only on the pins, so we need to calculate the applied load to each of the pins. Each interior joint carries half of the load on one side of the pint, and half of the load on the other side. The total load acting over this one area is $15000(\frac{2}{12}) = 2500 \text{ N}$. The end joints only have one horizontal member connected to it, so it only recieves one half of the length of the applied load, or $15000(\frac{1}{12}) = 1250 \text{ N}$

Furthermore, the truss is completely symmetric about the centerline, so we can simplify calculation by only doing one half of the truss.

For reference, we will label:

![Truss design](../../assets/images/Untitled1004.jpg)

The Free Body Diagram is:

![Truss design](../../assets/images/Untitled1005.jpg)

# 4. Complete Structural Member-Force Analysis

## 4.1 Method of Joints

For diagonal CD, the angle is 45 degrees. For all interior angles, $\sin \theta = \frac{2}{\sqrt{5}}, \cos \theta = \frac{1}{\sqrt{5}}$.

Pin A

$$\sum F_x = 0 \implies F_{AD} = 0$$

$$\sum F_y = 0 \implies F_{AC} = -6250 \text{ N}$$

Pin C

$$\sum F_y = 0$$

$$-F_{AC} - F_{CD}(\frac{\sqrt{2}}{2}) = 0 \implies F_{CD} = 8883.8 \text{ N}$$

$$\sum F_x = 0$$

$$F_{CE} + F_{CD}(\frac{\sqrt{2}}{2}) = 0 \implies F_{CE} = -6250 \text{ N}$$

Pin D

$$\sum F_y = 0$$

$$F_{CD}(\frac{\sqrt{2}}{2}) + F_{DE}(\frac{2}{\sqrt{5}}) - 2500 = 0 \implies F_{DE} = -4192.6 \text{ N}$$

$$\sum F_x = 0$$

$$-F_{AD} - F_{CD}(\frac{\sqrt{2}}{2}) + F_{DE}(\frac{1}{\sqrt{5}}) + F_{DF} = 0 \implies F_{DF} = 8125 \text{ N}$$

Pin E

$$\sum F_y = 0$$

$$-F_{DE}(\frac{2}{\sqrt{5}}) - F_{EF}(\frac{2}{\sqrt{5}}) = 0 \implies F_{EF} = 4192.6 \text{ N}$$

$$\sum F_x = 0$$

$$-F_{CE} - F_{DE}(\frac{1}{\sqrt{5}}) + F_{EF}(\frac{1}{\sqrt{5}}) + F_{EG} = 0 \implies F_{EG} = -10000 \text{ N}$$

Pin F

$$\sum F_y = 0$$

$$F_{EF}(\frac{2}{\sqrt{5}}) + F_{FG}(\frac{2}{\sqrt{5}}) - 2500 = 0 \implies F_{FG} = -1397.5 \text{ N}$$

$$\sum F_x = 0$$

$$-F_{DF} - F_{EF}(\frac{1}{\sqrt{5}}) + F_{FG}(\frac{1}{\sqrt{5}}) + F_{FH} = 0 \implies F_{FH} = 10625 \text{ N}$$

Pin G

$$\sum F_y = 0$$

$$-F_{FG}(\frac{2}{\sqrt{5}}) + F_{GH}(\frac{2}{\sqrt{5}}) = 0 \implies F_{GH} = 1397.5 \text{ N}$$

$$\sum F_x = 0$$

$$-F_{EG} - F_{FG}(\frac{1}{\sqrt{5}}) + F_{GH}(\frac{1}{\sqrt{5}}) + F_{GI} = 0 \implies F_{FH} = -11250 \text{ N}$$

Pin H consists of members that are symmetric to the members just calculated.

## 4.2 Member Force Results

| Member | Force (N) | T or C? |
|----------|----------|----------|
| $F_{AD}, F_{BL}$  | 0  | N/A |
| $F_{AC}, F_{BM}$  | 6250   | C   |
| $F_{CD}, F_{ML}$  | 8838.8  | T   |
| $F_{CE}, F_{MK}$  | 6250  | C   |
| $F_{DE}, F_{LK}$  | 4192.6 | C   |
| $F_{DF}, F_{LJ}$  | 8125 | T   |
| $F_{EF}, F_{KJ}$  | 4192.6 | T   |
| $F_{EG}, F_{IK}$  | 10000 | C   |
| $F_{FG}, F_{JI}$  | 1397.5 | C   |
| $F_{FH}, F_{JH}$  | 10625 | T   |
| $F_{GH}, F_{IH}$  | 1397.5 | T   |
| $F_{GI}$  | 11250 | C   |

## 4.3 Critical Members

Based on the analysis, member $F_{GI}$ carries the most load with $11250$ N. This is the member where we will apply our safety criteria since it represents the worst case stress in our design.

# 5. Material Selection and Cross-Section Design

## 5.1 Stress Analysis and Factor of Safety

Since we have a required Factor of Safety and worst case load in our design, we can calculate the minimum axial yield stress required by our design.

$$FOS = \frac{\sigma_y}{\sigma_{worst}} = 2 \implies \frac{2 \times 11250}{A} = \sigma_y$$

$$A_{min} = \frac{22500 \text{ N}}{\sigma_y}$$

## 5.2 Material Selection

Based on these constraints and the loading mode, there are some common materials used in bridge design.

| Material | Yield / Compressive Strength (MPa) | Young's Modulus (GPa) | Density (kg/m³) | Min. Required Area (mm²) | Equivalent Simple Section | Notes |
|----------|------------------------------------|-----------------------|-----------------|--------------------------|---------------------------|-------|
| A36 Structural Steel | 250 | 200 | 7,850 | 90 | 11 mm round rod or 10 × 10 mm square bar | Cheapest and easiest to source/weld |
| A500 Grade B/C Steel | 317 | 200 | 7,850 | 71 | 9.5 mm round rod or 9 × 9 mm square bar | Standard structural tubing steel. Has higher strength than A36 |
| 6061-T6 Aluminum | 276 | 69 | 2,700 | 82 | 10.5 mm round rod or 10 × 10 mm square bar | ~3× lighter than steel that's corrosion-resistant |
| Douglas Fir / SYP Timber | 30 | 11 | 530 | 750 | 30 × 30 mm square (standard 2×2 is 38 × 38 mm) | Strength parallel to grain. Much cheaper and easy to cut/bolt |
| Pultruded Carbon Fiber | 600 | 135 | 1,600 | 38 | 7 mm round rod | Ultra-lightweight with highest strength-to-weight ratio |

Based on these materials, I chose to go with 6061-T6 Aluminum alloy. This material gives a great balance between strength and weight, which helps reach our goal of minimizing weight. It's very common and less expensive than steel or carbon fiber, and can easily be welded/bolted into our design. However, the Young's Modulus is a little low, which means it will be more suseptible to deflection and bending. The cross sectional area will therefore be heavily influenced by the deflection calculation.

## 5.3 Cross-Section Selection

I chose to go with a hollow tube because it provides a greater moment of inertia to resist sagging and bending under its own weight. It also makes manufacturing and construction/fitting easier. Since our min required area is 82 mm$^2$, I chose the closest standard tube to this area, which is 20x20x2mm with cross sectional area 144 mm$^2$

**Final material and geometry selection**
- 6061-T6 Aluminum alloy
- 20x20x2mm hollow squrare tube - Cross-sectional area: 144 mm$^2$

# 6. Vertical Deflection Analysis

Based on this simply supported bridge with a uniformly distributed load and with a symmetric deseign, we can assume that the maximum deflection occurs directly at the midpoint, or at pin H.

To analyze the vertical deflection, we can use the Unit-Load Method. Using the equation:

$$\delta = \sum \frac{N_in_iL_i}{E_iA_i}$$

$$\delta = \frac{1}{EA}\sum N_in_iL_i$$

Where $n_i$ is the axial force in member $i$ due to the unit load. Note that the terms in the sum $N_in_iL_i$ are independent of the cross section or area. Applying a 1 N downward on pin H will give the max displacement of our truss. Furthermore, the 1 N load split equally among the two reaction forces gives an upward force on pin A of 0.5 N. Removing all applied loads, the Free Body Diagram is:

![Truss design](../../assets/images/Untitled1008.jpg)

Pin A

$$\sum F_x = 0 \implies F_{AD} = 0$$

$$\sum F_y = 0 \implies F_{AC} = -0.5 \text{ N}$$

Pin C

$$\sum F_y = 0$$

$$-F_{AC} - F_{CD}(\frac{\sqrt{2}}{2}) = 0 \implies F_{CD} = 0.707 \text{ N}$$

$$\sum F_x = 0$$

$$F_{CE} + F_{CD}(\frac{\sqrt{2}}{2}) = 0 \implies F_{CE} = -0.5 \text{ N}$$

Pin D

$$\sum F_y = 0$$

$$F_{CD}(\frac{\sqrt{2}}{2}) + F_{DE}(\frac{2}{\sqrt{5}})= 0 \implies F_{DE} = -0.559\text{ N}$$

$$\sum F_x = 0$$

$$-F_{AD} - F_{CD}(\frac{\sqrt{2}}{2}) + F_{DE}(\frac{1}{\sqrt{5}}) + F_{DF} = 0 \implies F_{DF} = 0.75 \text{ N}$$

Pin E

$$\sum F_y = 0$$

$$-F_{DE}(\frac{2}{\sqrt{5}}) - F_{EF}(\frac{2}{\sqrt{5}}) = 0 \implies F_{EF} = 0.559 \text{ N}$$

$$\sum F_x = 0$$

$$-F_{CE} - F_{DE}(\frac{1}{\sqrt{5}}) + F_{EF}(\frac{1}{\sqrt{5}}) + F_{EG} = 0 \implies F_{EG} = -1 \text{ N}$$

Pin F

$$\sum F_y = 0$$

$$F_{EF}(\frac{2}{\sqrt{5}}) + F_{FG}(\frac{2}{\sqrt{5}})= 0 \implies F_{FG} = -0.559 \text{ N}$$

$$\sum F_x = 0$$

$$-F_{DF} - F_{EF}(\frac{1}{\sqrt{5}}) + F_{FG}(\frac{1}{\sqrt{5}}) + F_{FH} = 0 \implies F_{FH} = 1.25 \text{ N}$$

Pin G

$$\sum F_y = 0$$

$$-F_{FG}(\frac{2}{\sqrt{5}}) + F_{GH}(\frac{2}{\sqrt{5}}) = 0 \implies F_{GH} = 0.559 \text{ N}$$

$$\sum F_x = 0$$

$$-F_{EG} - F_{FG}(\frac{1}{\sqrt{5}}) + F_{GH}(\frac{1}{\sqrt{5}}) + F_{GI} = 0 \implies F_{FH} = -1.5 \text{ N}$$

| Member | Length L (m) | Real Force F (N) | Virtual Force f (N/N) | F * f * L (N*m) |
|--------|--------------|------------------|-----------------------|-----------------|
| AC | 2.00 | -6,250.00 | -0.500 | 6,250.00 |
| AD | 2.00 | 0.00 | 0.000 | 0.00 |
| CD | 2.83 | 8,838.83 | 0.707 | 17,677.67 |
| CE | 3.00 | -6,250.00 | -0.500 | 9,375.00 |
| DE | 2.24 | -4,192.63 | -0.559 | 5,240.78 |
| DF | 2.00 | 8,125.00 | 0.750 | 12,187.50 |
| EF | 2.24 | 4,192.63 | 0.559 | 5,240.78 |
| EG | 2.00 | -10,000.00 | -1.000 | 20,000.00 |
| FG | 2.24 | -1,397.54 | -0.559 | 1,746.93 |
| FH | 2.00 | 10,625.00 | 1.250 | 26,562.50 |
| GH | 2.24 | 1,397.54 | 0.559 | 1,746.93 |
| **Left Half Subtotal** | | | | **106,028.09** |
| **Both Halves (x2)** | | | | **212,056.19** |
| GI (center) | 2.00 | -11,250.00 | -1.500 | 33,750.00 |
| **Grand Total** | | | | **245,806.19** |

Calculating displacement:

$$\delta = \frac{1}{EA}\sum N_in_iL_i = \frac{245,806.19 \text{ Nm}}{(69 \text{ GPa})(144 \text{mm}^2)} = 24.74 \text{ mm}$$

Based on the final delfection calculation, although it is technically below the acceptable threshold for vertical deflection, this cross sectional area does not seem optimal to choose. Becasue it's so close to the limit, small differences in modeling and assumption choices I made could absolutely push the actual deflection above the threshold because there is little slack. As a result, we will have to choose a different cross sectional area, at the expense of weight. However, this does seem like a reasonable choice because a cross section of 20x20x2mm is extremely small for bridge supports.

A standard tube choice with a larger area is 50x50x3mm with a cross sectional area 564mm$^2$. This gives a final deflection:
$$\delta = \frac{1}{EA}\sum N_in_iL_i = \frac{245,806.19 \text{ Nm}}{(69 \text{ GPa})(564 \text{mm}^2)} = 6.3 \text{ mm}$$

This is well below the deflection calculation, so it passes this criteria. The new factor of safety is:

$$\sigma_{worst} = \frac{11250 \text{ N}}{564 mm^2} = 19.95 \text{ MPa}$$

$$FOS = \frac{\sigma_y}{\sigma_{worst}} = \frac{276 \text{ MPa}}{\text{19.95 MPa}} = 13.8$$

Which is well above the required factor of safety threshold.

# 7. Total Structural Mass Calculation

The bridge consists of:

- 9 Horizontal members - 2m
- 2 Horizontal members - 3m
- 2 Vertical members - 2m
- 8 Interior Diagonal members - $\sqrt{2^2 + 1^2} = 2.23\text{ m}$
- 2 Outer Diagonal members - $\sqrt{2^2 + 2^2} = 2.83\text{ m}$

With a total length of $51.55 \text{ m}$, the total weight is:

$$W = \rho \cdot A \cdot L_{total} \cdot g = 2700 \text{kg/m$^3$} \cdot (564 \times 10^{-6} \text{ m}^2) \times 51.55 \text{ m} \times 9.81 \text{m/s}^2 = 770 \text{ N}$$

# 8. Final Design and Engineering Recommendations

## 8.1 Final Design Drawing

![Truss design](../../assets/images/Untitled1007.jpg)

## 8.2 Final Design Summary

Features:
- Material: 6061-T6 Aluminum alloy, Cross section: 50x50x3mm tube.
- Maximum tensile stress: $10625 \text{ N}$, Maximum compressive stress: $11250 \text{ N}$
- Factor of safety: 13.8
- Maximum vertical deflection: 6.4 mm
- Total structural mass: 770 N

## 8.3 Engineering Recommendations

It is important to note that buckling was not taken into account in this analysis. In this case, the geometry found by calculating max loads may differ than if buckling were included. Furthermore, in actual construction there will need to be another truss joining the two individual truses to prevent buckling into the plane.

In terms of limitations, member $AD$ and $MB$ are zero force members, meaning that it does not carry any strucutral load. It may be beneficial in the future to redesign the geometry near the ends so that these members carry some of the load and reduce the stress on some of the higher load carrying members. Also, since the loads vary greatly between members, it may be beneficial in the future for some members to have smaller cross sections to reduce wieght where the load is the lightest.
