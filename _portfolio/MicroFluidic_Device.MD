---
title: "Resin Printed Pinch-Flow-Fractionation Device"
excerpt: "Using highly precise VPP to sort tiny particles."
header: 
  image: assets/img/Fluidic_Setup.jpeg
  teaser: assets/img/Fluidic_Setup.jpeg
gallery:
  - image_path: assets/img/Fluidic_Setup.jpeg
  - image_path: assets/img/Fluidic_Syringe_Pump.jpeg
  - image_path: assets/img/Fluidic_Particle_Solution.jpeg

---
<script>
window.MathJax = { tex: { inlineMath: [['\\(','\\)']], displayMath: [['$$','$$'], ['\\[','\\]']] } };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

## Introduction
 
Pinched flow fractionation (PFF) sorts particles by size using only laminar flow. A particle solution enters a narrow channel (the pinch) and a particle-free buffer pushes it against one wall. Every particle touches the wall, so the center of a large particle sits farther from the wall than the center of a small one. When the channel opens into a wide section, the streamlines spread apart and that small difference grows. Large particles end up nearer the center, small particles stay near the wall, and outlets collect each size ([Yamada et al., 2004](https://doi.org/10.1021/ac049863r)).
 
Enhanced PFF (EPFF) adds a snake-like divider to the wide section. One path (the sink) removes most of the buffer. The other path (the enhancing segment) carries only the thin particle stream and spreads it a second time. This increased separation by up to 70% in the original study ([Vig & Kristensen, 2008](https://doi.org/10.1063/1.3028652)).
 
One application is separating red blood cells from blood. Takagi et al. did this with a PFF-based device ([Takagi et al., 2005](https://doi.org/10.1039/b501885d)). A filter would clog as cells and debris build up. PFF has no membrane to clog, runs continuously, and needs only syringe pumps. A device like this one could also sort microplastics in water samples or two size classes of microcarrier beads in cell culture.

<p align ="center">
  <img src="/assets/img/Plasma-Treating-Image (2).jpg" alt="Short description" width="400">
  </p>
  <p align="center"><em>Example of PFF used for plasma treating.</em></p>

---
 
## Design
 
This device sorts two particle sizes, 53–63 µm and 125–150 µm, into separate outlets, with buffer leaving through a third. Two equations guided the design.
 
The position of a particle from the wall in an EPFF device ([Vig & Kristensen, 2008](https://doi.org/10.1063/1.3028652)):
 
$$y_{EPFF} = \left(\frac{R_E}{R_S} + 1\right)\frac{d_E}{w_p}\, r_p$$
 
The hydraulic resistance of a rectangular channel:
 
$$R = \frac{12\,\eta\,L}{w\,h^3\,\left(1 - 0.63\,\dfrac{h}{w}\right)}$$

Here $$R_E$$ is the resistance of the enhancing segment (narrow part plus wide part), $$R_S$$ is the resistance of the sink, $$d_E$$ is the width of the wide enhancing section, $$w_p$$ is the pinch width, and $$r_p$$ is the particle radius.
 
**Goal:** I wanted the largest possible gap between the small and large particle positions so each outlet could catch one size. The gap grows with $$R_E/R_S$$, so I made the enhancing segment long and narrow, which raises $$R_E$$. I kept the pinch at a 2:1 width to height ratio and the broad segment above 10:1. A wide, shallow channel keeps the flow laminar. A 1.5 mm height also lets the 150 µm particles pass without clogging and keeps the mold easy to print and release.

![Diagram of device with key dimensions noted.](/assets/img/Fluidic_Measurements.png)
*Diagram of my device with key dimensions noted.*

| Feature | Dimension (mm) |
| --- | --- |
| Channel height | 1.5 |
| Pinch width | 3 |
| Broad width | 19 |
| Snake distance from pinch | 8 |
| Narrow enhancing segment (length × width) | 18 × 5 |
| Wide enhancing segment (length × width) | 9 × 9.25 |
| Sink width | 8.25 |
 
**Snake placement.** The snake starts 8 mm after the pinch. Streamlines need several millimeters to spread after the pinch, and 5 to 10 mm is recommended. The narrow enhancing entrance is 5 mm wide, wider than the 3 mm pinch, so it captures the whole particle stream including the largest particles. The sink is 8.25 mm wide so it can carry away the buffer.
 
**Outlet placement.** The calculated particle positions are 1.112 mm for the small particles and 2.636 mm for the large particles, measured across the wide enhancing segment. That is a gap of about 1.5 mm. The small-particle outlet is centered on 1.112 mm, the large-particle outlet on 2.636 mm, and the boundary between them falls in the particle-free gap. The sink carries the buffer outlet.
 
**Equal flow at the outlets.** If one outlet resists flow more than the others, fluid shifts toward its neighbors and carries particles into the wrong stream. To avoid this, each outlet is pulled by its own syringe pump at a set rate. Channel resistance and tubing differences then do not decide the flow split. 
 
---
 
## Building the Device
 
1. Model the channels as raised features in Fusion on the provided 25 × 75 mm base. Add 1.0 mm posts for the inlets and outlets.
2. Print on the Form 4 with the bottom face parallel to the resin vat so it has no layer lines.
3. Wash 5 minutes on the build plate and 5 minutes off it in IPA. Do not exceed 15 minutes total.
4. Dry upside down for 30 minutes. Do not touch the inside of the mold.
5. Cure for 60 seconds at room temperature with the supports on. Then remove the supports.
6. Coat the mold with parylene.
7. Mix Sylgard 184 at 10:1, degas, pour over the mold, and cure.
8. Peel off the PDMS, plasma treat it and a glass slide, and press them together.
9. Attach barbs and tubing, prime the device, and remove bubbles.
 
**Why parylene?** Resin molds leach photoinitiators that poison the platinum catalyst in PDMS, so the PDMS stays uncured at the mold surface ([Venzac et al., 2021](https://doi.org/10.1021/acs.analchem.0c04944)). PDMS also sticks to resin molds. Parylene is a thin vapor-deposited film that coats the whole mold surface. 

| ![Mold](/assets/img/Fluidic_Cast.jpeg) | ![Device](/assets/img/Fluidic_Print.jpeg) |
| :---: | :---: |
| *Resin-printed mold.* | *Final device on glass.* |

---
## Setup
 
Insert a barb into each inlet and outlet of the finished device. Connect each inlet to its syringe pump: one for the particle solution and one for the buffer. Connect each outlet to its own syringe pump, which withdraws fluid at the set rate for that outlet.

| ![Setup](/assets/img/Fluidic_Setup.jpeg) | ![Solution](/assets/img/Fluidic_Particle_Solution.jpeg) |
| :---: | :---: |
| *Setting up PFF Device.* | *Syringe pump setup* |
 
## Results and Next Steps

<iframe width="560" height="315" src="https://www.youtube.com/embed/yijnhEEETzg" title="PFF device test" frameborder="0" allowfullscreen></iframe>

The device did not sort the particles into separate outlets. By eye, the large particles moved toward the position we calculated (about 2.6 mm), so the enhancing segment appears to be working, but the outlet channels were too narrow. The narrow outlets resisted flow, and the large particles were pulled into the top outlet instead of reaching their own.
 
The device also leaked. The very small channel features likely did not print cleanly or did not bond to the glass, and the leak changed the flow through the device. Because the flow was not what we set, we cannot judge the design from this test.

![Results](/assets/img/Fluidic_Results.png) 
*Displacement of large particles from narrow channels.

![Leak](/assets/img/Fluidic_Leak.jpeg) 
 *Evidence of leak.* 

Changes for the next version:
 
- Widen the outlet channels so they do not pull the particle streams off course, and keep them the same width and length so their resistance matches.
- Increase the smallest channel dimensions, staying inside the printer limits, so they print and bond reliably.
- Print and test until the device holds pressure without leaking before running particles.
 

 
## References
 
1. Yamada, M.; Nakashima, M.; Seki, M. Pinched Flow Fractionation: Continuous Size Separation of Particles Utilizing a Laminar Flow Profile in a Pinched Microchannel. *Anal. Chem.* **2004**, *76* (18), 5465–5471. [https://doi.org/10.1021/ac049863r](https://doi.org/10.1021/ac049863r)
2. Vig, A. L.; Kristensen, A. Separation Enhancement in Pinched Flow Fractionation. *Appl. Phys. Lett.* **2008**, *93* (20), 203507. [https://doi.org/10.1063/1.3028652](https://doi.org/10.1063/1.3028652)
3. Takagi, J.; Yamada, M.; Yasuda, M.; Seki, M. Continuous Particle Separation in a Microchannel Having Asymmetrically Arranged Multiple Branches. *Lab Chip* **2005**, *5* (7), 778–784. [https://doi.org/10.1039/b501885d](https://doi.org/10.1039/b501885d)
4. Venzac, B.; Deng, S.; Mahmoud, Z.; Lenferink, A.; Costa, A.; Bray, F.; Otto, C.; Rolando, C.; Le Gac, S. PDMS Curing Inhibition on 3D-Printed Molds: Why? Also, How to Avoid It? *Anal. Chem.* **2021**, *93* (19), 7180–7187. [https://doi.org/10.1021/acs.analchem.0c04944](https://doi.org/10.1021/acs.analchem.0c04944)
