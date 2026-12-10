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
- Maximum normal stress: 34.69 ksi
- Deflection: 0.467 inches

### 1.2 Questions

The FEM maximum normal stress was found by probing along the beam as to ignore the stress concentration on the driver interaction. The normal stress found from this has a 2.56% difference from the normal stress found through hand calculations. With further refinement, it is likely there will be a node with a closer normal stress to that predicted by hand calculations, though this is very close.

The deflection has only a 10.4% difference. The beam model assumes that the beam is supported in-plane and rigidly. Greater deflection is observed in the FEM model because of torsion at the interface between the driver and the torque wrench body.

## 2. My Design

### 2.1 Results

<div style="text-align: center;">
  <img src="{{ '/assets/images/WCAD.png' | relative_url }}" alt="Torque wrench CAD model" style="max-width: 100%; height: auto;">
</div>

**Material: 1020 Steel, Annealed**

<table style="width: 100%; border-collapse: collapse;">
  <thead>
    <tr>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left;">Property</th>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left;">Value</th>
    </tr>
  </thead>
  <tbody>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">Young's Modulus</td><td style="border: 1px solid #ccc; padding: 8px;">30 × 10⁶ psi</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">Poisson's Ratio</td><td style="border: 1px solid #ccc; padding: 8px;">0.29</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">Yield Strength</td><td style="border: 1px solid #ccc; padding: 8px;">43 ksi</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">Fracture Toughness</td><td style="border: 1px solid #ccc; padding: 8px;">50 ksi</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">Fatigue Strength (10⁵ cycles)</td><td style="border: 1px solid #ccc; padding: 8px;">41 ksi</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">Density</td><td style="border: 1px solid #ccc; padding: 8px;">0.2836 lb/in³</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">Cost</td><td style="border: 1px solid #ccc; padding: 8px;">$0.60/lb</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">FOS – Strength</td><td style="border: 1px solid #ccc; padding: 8px;">2.00</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">FOS – Crack Propagation</td><td style="border: 1px solid #ccc; padding: 8px;">5.90</td></tr>
    <tr><td style="border: 1px solid #ccc; padding: 8px;">FOS – Fatigue</td><td style="border: 1px solid #ccc; padding: 8px;">1.92</td></tr>
  </tbody>
</table>

<div style="text-align: center;">
  <img src="{{ '/assets/images/Setup.png' | relative_url }}" alt="FEM setup" style="max-width: 100%; height: auto;">
</div>

<div style="text-align: center;">
  <img src="{{ '/assets/images/stress.png' | relative_url }}" alt="FEM stress analysis" style="max-width: 100%; height: auto;">
</div>

<div style="text-align: center;">
  <img src="{{ '/assets/images/cstress.png' | relative_url }}" alt="FEM concentrated stress analysis" style="max-width: 100%; height: auto;">
</div>

Probing along the beam once again, the maximum normal stress is 21137 psi. This is a 0.92 percent difference from the maximum stress derived from hand calculations, 21333 psi. This is much closer than the base case, and seems to be a very good aproximation.

<div style="text-align: center;">
  <img src="{{ '/assets/images/deform.png' | relative_url }}" alt="Torque wrench deformation analysis" style="max-width: 100%; height: auto;">
</div>

The deflection is almost double the predicted deformation (1.011 inch), which is a benefit of having a very long torque wrench. The same angular deflection due to torsion at the driver has a greater impact on the linear deflection at the end of the torque wrench.

With approximately 2 inches of deflection under a 600 in-lb load, this produces a torque sensitivity of approximately 300 in-lb per inch of deflection.

**Additional Design Properties:**
- Weight: 2.55 lb
- Material Cost: $1.53
- Recyclability: Very good recyclability as it is a low carbon steel and will not degrade much when reformed
- Manufacturability: Easily machinable, does not require expensive tooling for cutting
- Corrosion Resistance: Resistant to freshwater corrosion

### 2.2 Reflection

This design is optimized only for the parameters specified in this assignment, but in reality, it would not function particularly well as a torque wrench. For mass production, it's a very ideal design as it allows for the use of a low carbon steel which is very cheap both in material and tooling cost. Unfortunally, the length should be a factor in the torque wrench's design, since this current design, at more than 3.5 feet in length, would be very difficult to handle.

There are many more skills required to fully design this torque wrench. It would be important to understand different manufacturing methods, such as plastic overmolding to add a handle to the torque wrench or casting to enable mass production. Both methods come with their own tooling costs, which would need to be factored into the cost of each wrench based on production volume.

Since this design is relatively thin, it may alternatively be reasonable design it in such a way that one could use sheet metal. This would require the engineer to consider grain direction and its effects on deflection and stress. Additional information would also be required to understand how these torque wrenches physically perform in terms of accuracy.

Larger companies typically have internal wikis and databases that provide resources for finding information on vendors to use for tooling or how to make a mold. Additionally, for required material data, it would make sense to use references such as MMPDS. To determine how well these wrenches physically perform, testing should be conducted on a large sample before production to ensure that the model correctly predicts the deflection for a given torque. Depending on how uniform the wrenches are, this testing may demonstrate that individual calibration is necessary.

Lifelong learning is definitely essential as an engineer, since each project requires its own unique skillset. I plan to approach each project as a completely new entity in which I get to figure out something new, guided by my existing knowledge. It has been described to me that mechanical engineers are the "multitool" of the engineering world, and this is clearly true. The challenges of each new project call for something entirely different, requiring me to constantly learn new things.

### MATLAB Code

```matlab
% Material properties and design parameters

name = '1020';       % Material name
M = 600;             % Maximum torque (in-lbf)
L = 40;              % Length from drive to load application (inches)
h = 0.75;            % Width (inches)
b = 0.3;              % Thickness (inches)
E = 30.E6;            % Young's modulus (psi)
nu = 0.29;            % Poisson's ratio
su = 43.E3;           % Yield strength (psi)
KIC = 50.E3;          % Fracture toughness (psi*sqrt(in))
sfatigue = 41.E3;     % Fatigue strength at 10^5 cycles, R = -1 (psi)
rho = 0.2836;         % Density (lb/in^3)
cost = 0.6;           % Cost ($/lb)

% Cross-sectional moment of inertia
I = b*(h^3)/12;

% Stress and deflection calculations
max_stress = M*h/(2*I);
max_deflec = (M/L)*L^3/(3*E*I);

% Safety factor calculations
X0 = su/max_stress;
XK = KIC/(1.12*max_stress*sqrt(pi*0.04));
XS = sfatigue/max_stress;

% Weight and cost calculations
V = L*b*h;
mass = V*rho;
full_cost = mass*cost;

% Display results
fprintf('Stress = %.3f psi\n', max_stress);
fprintf('Deformation = %.3f in\n', max_deflec);
fprintf('Safety factor for strength = %.1f\n', X0);
fprintf('Safety factor for crack growth = %.2f\n', XK);
fprintf('Safety factor for fatigue = %.2f\n', XS);
fprintf('Weight = %.2f lb\n', mass);
fprintf('Cost = %.2f dollars\n', full_cost);
```