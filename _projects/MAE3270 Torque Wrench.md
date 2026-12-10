
---
layout: project
title: Torque Wrench Analysis
description: Class Assignment
image: /assets/images/deform.png
---

## Assignment Background

In MAE 3270 – Mechanics of Materials, we were tasked with designing a non-ratcheting torque wrench that satisfies specified strength, fatigue, crack propagation, and cost requirements while deflecting one inch under a 600 in-lb load.

## 1. Baseline Design

### 1.1 Results

**Hand Calculations:**
- Maximum normal stress: 35.6 ksi
- Deflection: 0.421 inches

**Finite Element Analysis (FEM):**
- Maximum normal stress: 67.17 ksi
- Deflection: 0.467 inches

### 1.2 Questions

The FEM maximum normal stress has a 61.4% difference from the normal stress found through hand calculations. This is due to stress concentrations at the driver of the torque wrench. The beam bending model overlooks the interaction between the beam portion of the torque wrench and the driver. The stress concentration in this local area creates a significantly higher stress, while the normal stress along the torque wrench body itself is very similar to the analytical model.

The deflection has only a 10.4% difference. The beam model assumes that the beam is supported in-plane and rigidly. Greater deflection is observed in the FEM model because of torsion at the interface between the driver and the torque wrench body.

## 2. My Design

### 2.1 Results

<div style="text-align: center;">
  <img src="{{ '/assets/images/WCAD.png' | relative_url }}" alt="Torque wrench CAD model" style="max-width: 100%; height: auto;">
</div>

**Material: 1020 Steel, Annealed**

| Property | Value |
|:---|:---|
| Young's Modulus | 30 × 10⁶ psi |
| Poisson's Ratio | 0.29 |
| Yield Strength | 43 ksi |
| Fracture Toughness | 50 ksi |
| Fatigue Strength (10⁵ cycles) | 41 ksi |
| Density | 0.2836 lb/in³ |
| Cost | $0.60/lb |

<div style="text-align: center;">
  <img src="{{ '/assets/images/Setup.png' | relative_url }}" alt="FEM setup" style="max-width: 100%; height: auto;">
</div>

<div style="text-align: center;">
  <img src="{{ '/assets/images/stress.png' | relative_url }}" alt="FEM stress analysis" style="max-width: 100%; height: auto;">
</div>

<div style="text-align: center;">
  <img src="{{ '/assets/images/cstress.png' | relative_url }}" alt="FEM concentrated stress analysis" style="max-width: 100%; height: auto;">
</div>

The FEM once again shows a higher maximum normal stress, yet the normal stress along the beam portion of the wrench remains almost identical to the analytical prediction.

<div style="text-align: center;">
  <img src="{{ '/assets/images/deform.png' | relative_url }}" alt="Torque wrench deformation analysis" style="max-width: 100%; height: auto;">
</div>

The deflection is almost double the predicted deflection, which is a benefit of having a very long torque wrench. The same angular deflection due to torsion at the driver has a greater impact on the linear deflection at the end of the torque wrench.

With approximately 2 inches of deflection under a 600 in-lb load, this produces a torque sensitivity of approximately 300 in-lb per inch of deflection.

**Additional Design Properties:**
- Weight: 2.55 lb
- Material Cost: $1.53
- Recyclability: Recyclable
- Manufacturability: Easily machinable
- Corrosion Resistance: Resistant to freshwater corrosion

### 2.2 Reflection

This design is optimized only for the parameters specified in this assignment, but in reality, it would not function particularly well as a torque wrench. For mass production, it would be better to use a material that could be cast. Additionally, length should be a factor in the torque wrench's design, since this current design, at more than 3.5 feet in length, would be very difficult to handle.

There are many more skills required to fully design this torque wrench. It would be important to understand different manufacturing methods, such as plastic overmolding to add a handle to the torque wrench or casting to enable mass production. Both methods come with their own tooling costs, which would need to be factored into the cost of each wrench based on production volume.

Since this design is relatively thin, it may alternatively be reasonable to use sheet metal. This would require the engineer to consider grain direction and its effects on deflection and stress. Additional information would also be required to understand how these torque wrenches physically perform in terms of accuracy.

Larger companies typically have internal wikis and databases that provide resources for finding this type of information. Additionally, for required material data, it would make sense to use references such as MMPDS. To determine how well these wrenches physically perform, testing should be conducted on a large sample before production to ensure that the model correctly predicts the deflection for a given torque. Depending on how uniform the wrenches are, this testing may demonstrate that individual calibration is necessary.

Lifelong learning is definitely essential as an engineer, since each project requires its own unique skillset. I plan to approach each project as a completely new entity in which I get to figure out something new, guided by my existing knowledge. It has been described to me that mechanical engineers are the "multitool" of the engineering world, and this is clearly true. The challenges of each new project call for something entirely different, requiring me to constantly learn new things.
