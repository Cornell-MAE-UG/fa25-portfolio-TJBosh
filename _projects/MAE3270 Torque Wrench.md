---
layout: project
title: Torque Wrench Analysis
description: Class Assignment
image: /assets/images/deform.png
---

## Assignment Background


In MAE 3270 - Mechanics of Materials, we were tasked with designing a non-ratcheting torque wrench with regards to strength, fatigure, crack propagation, and cost such that it will deflect an inch under a 600 in-lb load.

## 1. Baseline Design

### 1.1 Results

From hand calculations: 

Maximum normal stress = 35.6 ksi</n>
Deflection = 0.421 inches</n>


From FEM:

Maximum normal stress = 67.17 ksi</n>
Deflection = 0.467 inches</n>


### 1.2 Questions

The FEM maximum normal stress has a 61.4% difference from the normal stress found from hand calculations. This is due to stress concentrations at the driver of the torque wrench. The beam bending model overlooks the interaction with the "beam" portion of the torque wrench and the driver. The stress concentration at this local area creates a very large stress, while the normal stress along the torque wrench body itself is very similar to the model.

The deflection has only a 10.4% difference. The beam model assumes that the beam is supported in-plane and rigidly. More deflection is observed in the FEM model since there is torsion in the interface between the driver and the torque wrench body.

## 2. My Design

### 2.1 Results

<div style="text-align: center;">
  <img src="{{ '/assets/images/WCAD.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

Material: 1020 Steel Annealed </n>
Young's Modulus: 30e6 psi</n>
Poisson's Ratio: 0.29</n>
Yield Strength: 43 ksi</n>
Fracture Toughness: 50 ksi</n>
Fatigue Strength (10^5 Cycles): 41 ksi</n>
Density: 0.2836 lb per cubic inch</n>
Cost: 0.6 dollars per pound</n>

<div style="text-align: center;">
  <img src="{{ '/assets/images/Setup.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

<div style="text-align: center;">
  <img src="{{ '/assets/images/stress.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>
<div style="text-align: center;">
  <img src="{{ '/assets/images/cstress.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

The FEM once again shows a higher maximum normal stress, yet similarly shows almost an identical normal stress on the beam portion of the wrench. 

<div style="text-align: center;">
  <img src="{{ '/assets/images/deform.png' | relative_url }}" alt="Centered Image" style="max-width:100%; height:auto;">
</div>

The deflection is almost double the predicted deflection which is a benefit of having a very long torque wrench. The same angular deflection due to the torsion on the driver has a larger impact on the linear deflection on the end of the torque wrench. With an about 2 inch deflection for a 600 in-lb load, this produces a fidelity of 300 in-lb for each inch of deflection. 

Weight: 2.55 lb</n>
Cost: $1.53</n>
Recyclable, easily machinable, and is corrosion resistant to freshwater</n>

### 2.2 Reflection

This design is optimized only for the parameters given in this assignment, but in reality would not function well as a torque wrench. For mass production it would be better to have a material that could be cast. Additionaly, length should be a factor in the torque wrench's design since this current design, more than 3.5 feet in length, would be very difficult to handle.

There's many more skills required to fully design this torque wrench. It would be important to know different means of manufacturing such as plastic overlaying to put a handle on the torque wrench, or casting to mass produce these. Those both come with their own tooling costs which, based on the amount of these wrenches being produced, would be factored into the cost of each. Since this design is relatively thin, it may alternatively be reasonable to use sheet metal which would require the engineer to think about grain direction for deflection and stress. Information would also be required on how these torque wrenches physically perform in terms of accuracy.

Larger companies typically have internal wikis/databases on how to find information like this. Addtionally, for required data it would make sense to use textbooks like MMPDS. For figuring out how well these wrenches physically work, testing should be performed on a large number of them before to insure that the model correctly predicts the deflection for a certain torque. Depending on how uniform the wrenches are, this testing may prove that these wrenches need to be individually calibrated.

Lifelong learning is definitely essential as an engineer since each project requires its own unique skillset. I plan to approach each project as a completely new entity in which I get to figure out something new with the guide of my existing knowledge. It has been described to me that mechanical engineers are the "multitool" of the engineering world, and this is clearly true as the challenges of a new project calls for something entirely different each time, requiring me to constantly be learning new things.

