---
layout: project
title: Torque Wrench Design
description: Designed a Torque Wrench
technologies: [Torque wrench design]
image: /assets/images/BaselineGeometryPic.png
imagealt: Baseline torque wrench geometry
---

## Baseline Design

### Overview

The starting point for this project was a non-ratcheting, 3/8-inch-drive torque wrench with a rectangular M42 steel handle. At its rated torque of 600 in·lbf, the baseline hand calculations predicted only 0.42 in of handle deflection and a crack-growth safety factor of 1.06, falling short of the 1.0 in and 2.0 requirements, respectively. My goal was to improve the wrench’s sensitivity by increasing handle deflection per unit of torque while meeting static strength, fracture, and fatigue requirements. I explored changes to the handle geometry and material with weight, cost, and machinability in mind.

### Baseline Design Pictures

<div class="project-gallery large-gallery">
  <figure class="gallery-item">
    <img src="{{ "/assets/images/BaselineGeometryPic.png" | relative_url }}" alt="Baseline torque wrench geometry" />
    <figcaption>Baseline torque wrench geometry</figcaption>
  </figure>

  <figure class="gallery-item">
    <img src="{{ "/assets/images/BaselineDeformationPic.png" | relative_url }}" alt="Baseline torque wrench deformation results" />
    <figcaption>Baseline total deformation results</figcaption>
  </figure>
</div>

### Baseline FEM Details

At the rated torque of 600 in·lbf, the baseline ANSYS model predicted a load-point deflection of 0.468 in, about 11% higher than the hand-calculated value of 0.421 in. Both values fell short of the 1.0 in design requirement. The FEM peak normal stress was approximately 109 ksi at the drive, about 3.1 times the nominal bending stress of 35.56 ksi from the hand calculation. The higher local stress is consistent with a stress concentration at the drive, where the geometry and restraint differ from the idealized beam model.

---

## My Design

### Overview

I redesigned the torque wrench using 17-4 PH stainless steel and a tapered handle. I kept more material around the drive, where the baseline FEA showed the highest stress, and tapered the handle into a thinner rectangular shaft. The thicker drive region helps carry the high local stresses, while the thinner shaft bends more under load to improve the wrench’s sensitivity. I chose 17-4 PH for its combination of high yield strength and corrosion resistance. Its strength helps the thinner shaft stay elastic under repeated loading, and its corrosion resistance is useful for a tool exposed to moisture during use and storage.

### My Design Pictures

<div class="project-gallery large-gallery">
  <figure class="gallery-item">
    <img src="{{ "/assets/images/DesignSetupPic.png" | relative_url }}" alt="My torque wrench design setup" />
    <figcaption>My torque wrench design setup</figcaption>
  </figure>

  <figure class="gallery-item">
    <img src="{{ "/assets/images/DesignDeformationResultsPic.png" | relative_url }}" alt="My torque wrench design deformation results" />
    <figcaption>My design total deformation results</figcaption>
  </figure>

  <figure class="gallery-item">
    <img src="{{ "/assets/images/DesignStressResultsPic.png" | relative_url }}" alt="My torque wrench design normal stress results" />
    <figcaption>My design normal stress results</figcaption>
  </figure>
</div>



### Analysis and Results

At the rated torque of 600 in·lbf, my hand calculations modeled the 17-4 PH H1025 stainless steel handle as a uniform rectangular cantilever. The model predicted a load-point deflection of 1.069 in and a peak bending stress of 63.5 ksi. The corresponding safety factors were 2.28 for yielding, 5.16 for crack growth, and 1.58 for fatigue, each above its design minimum. ANSYS predicted 1.018 in of deflection, 4.8% below the hand calculation and just above the 1.00 in requirement. The peak normal stress was 63.2 ksi at the taper fillet, within 0.5% of the hand-calculated peak. Compared with the baseline ANSYS results, the redesign more than doubled the load-point deflection and reduced peak normal stress by 42%.

Using the uniform rectangular handle model, I estimated the redesigned wrench’s weight at **0.642 lb** and its raw material cost at **$2.09**, based on a density of 0.283 lb/in³ and a price of $3.25/lb for 17-4 PH H1025 stainless steel. The alloy is recyclable and offers excellent resistance to freshwater corrosion, which helps protect the wrench during routine use and storage. I assumed acceptable machinability for the initial design estimate, since a Granta rating was unavailable. The weight and cost estimates are based on the simplified handle geometry.The final CAD model of my redesigned torque wrench, including the drive and tapered handle, gave a weight of **0.725 lb**. At **$3.25/lb** for 17-4 PH H1025 stainless steel, the finished part contains approximately **$2.36** worth of material. The alloy is recyclable and offers excellent resistance to freshwater corrosion, which helps protect the wrench from moisture during use and storage. I assumed acceptable machinability for this design evaluation because a Granta rating was unavailable.