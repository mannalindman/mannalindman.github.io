---
title: "Microfluidic Device"
excerpt: "A custom resin printed microfluidic device for separating particles"
header:
  image: /assets/img/skateboard_assembly.jpg
  teaser: /assets/img/hanger.jpg
gallery:
  - image_path: assets/img/skateboard_assembly_side.jpg
  - image_path: assets/img/hanger_side.jpg
   
---

A custom microfluidic device for separating different sized particles, designed on CAD and resin printed.

---

# Introduction

Pinched flow fractionation sorts particles in a liquid by size by directing the flow of the liquid through tiny channels. Two streams of liquid go in, a plain buffer and a liquid carrying the particles. The buffer stream is pumped faster so that the particle stream is directed to flow against one wall as both streams pass through a narrow section called the "pinch." Because of that pressure, every particle gets pushed up against the wall. A particle's center cannot get closer to the wall than its own radius, so big particles sit farther from the wall than the small ones. After the pinch, the channel suddenly gets much wider and the flow spreads out. That small difference in position grows into a big separation. Small particles end up near the wall and large particles end up farther out, so separate outlets at the far end can collect each size.

Enhanced pinch flow incorporates a snake like divider coming down from the pinch. It sends most of the buffer down a "sink path" and spreads out only the thin layer holding the particles.

A situation in which this method would be used in real life would be in finding cancer cells in blood. PFF can be used to separate circulating tumor cells from white blood cells so that doctors and researchers can study them. This method is perfect when it comes to such miniscule cells, as other methods struggle to separate something so tiny accurately.

[Separation of cancer cells from white blood cells by pinched flow fractionation](https://pubs.rsc.org/lc/article/15/24/4598/481492/Separation-of-cancer-cells-from-white-blood-cells)

---

# Design

| Feature | Value |
|---|---|
| Device footprint | 25 mm x 75 mm | 
| Channel height | 0.3 mm |
| Pinch width | 0.6 mm |
| Broad section width | 19 mm |
| Snake divider wall thickness | 1.5 mm |
| Inlet/outlet posts | 1 mm diameter |

```math
y_{PFF} = \left(w_p - \frac{D}{2}\right)\frac{w_b}{w_p}
```
```math
y_{EPFF} = \left(\frac{R_E}{R_S} + 1\right)\frac{d_E}{w_p}\,r_p
```
```math
R_E = R_{\text{narrow}} + R_{\text{wide}} = 0.581 + 0.909 = 1.489\ \text{Pa·s/mm}^3
```

| Particle | Predicted position from top wall |
|---|---|
| 53 micrometers | 0.93 mm | 
| 63 micrometers | 1.10 mm |
| 125 micrometers | 2.19 mm |
| 150 micrometers | 2.62 mm |

According to Equation 2, the small particles land in a band from 0.93 to 1.10 mm. The large ones land from 2.19 to 2.62 mm. Between the bands is a gap with no particles, from 1.10 to 2.19 mm. 

The narrow entrance had to be wide enough to catch every particle and narrow enough for good separation. According to Equation 1, the largest particle will be approximately 2.38 mm from the top wall at the entrance, so 3.25mm was a good estimate for the narrow entance.

The wide section split the chamber's 19 mm width in half, leaving room for the 1.5 mm wall, which gave 8.75 mm. This needed to be wide enough for low resistance and narrow enough so there was not too much stretching, so this gave a good balance.

The snake divider acts at the divider wall for the buffer coming through the sink path, and starts where the streamlines have spread out.

---

# Instructions

**1. Design**

Start from the provided 25 × 75 mm base model.
Keep the solid features on the mold as channels (empty space) in the PDMS.
Keep channels at least 3 mm from the edges and 1.5 mm apart. Keep them at least 100 µm tall, and avoid features smaller than 50 µm.
Use 1.0 mm posts sticking about 1 mm above the mold for the inlets and outlets.

**2. Print**

Orient the bottom face parallel to the resin vat so it prints perfectly flat.
Pick a layer thickness that matches how fine your features are.

**3. Post-process the mold**

Wash 5 minutes in the large FormWash, then 5 minutes in the small one, never washing more than 15 minutes total.
Dry upside down for 30 minutes without touch the inside of the mold.
Cure for 60 seconds with no heat, then remove the supports.

**4. Cast the PDMS**

Cast mold in PDMS, let set, and peel the PDMS out of the mold.

**5. Bond to glass**

Press together the PDMS and glass plate.

**6. Test**

Connect the tubing with the liquid to the left side and syringe pumps to the right.
Set the pump rates to match your outlet split.

---

# Discussion

Why resin printing compared to other manufacturing techniques? 
• How could your design be scaled up or modified to handle a wider range of particle 
sizes? 
• What factors set the lower limit on the particle size that can be separated with pinch
flow fractionation?  

Resin printing allows or very fine detail, which is critical on a piece as small as a microfluidic device and uncommon in other printing techniques. It also generates smooth surfaces that are able to bond to glass. It is relatively fast, inexpensive, and easy. Many other printing techniques require a cleanroom or fancier lab, while resin printing can be done anywhere.

Making the channels taller and the pinch wider would allow the design to handle larger particle sizes. Shrinking the pinch would allow for smaller particles. Adding more outlets with new boundaries and pump rates would allow for more variety in particle size. Adjusting pump rates is a simple way to adjust for different sizes without reprinting.

Printer resolution and surface roughness of prints can be more of an issue with smaller particles. Small particles often end up coming close together naturally which shrinks the gap between bands.

---

# CAD Model

**17-4 PH**

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfcbcc6c7b3bcdd5c0?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

[View the CAD source files](cad/)

**AlSi10Mg**

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfa381709fd2117f0a?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

[View the CAD source files](cad/)

---

# 3D Rendering

![Pic of the assembly](/assets/img/longboard_render.png)

---

## Demonstration

See the completed system in action.

![GIF of the assembly driving](/assets/img/drivetrain.gif)

This first GIF shows what the assembly would look like when the skateboard is driving forward.

![GIF of the assembly turning](/assets/img/turning.gif)

This GIF shows what the assembly would look like when the skateboard is turning, and demonstrates the ability of the hanger to pivot.

---

## Discussion

**1. Generative Design and Powder Bed Fusion**

[3D Printing Meets High Performance in Czinger Hypercars](https://www.asme.org/topics-resources/content/3d-printing-meets-high-performance-in-czinger-hypercars)

Generative design produces organic, lattice-like shapes. It can create hollow sections, smooth blends and thin branches that follow given load paths. These shapes are difficult to machine or cast because a cutting tool can't reach inside, and a mold can't release them. Powder Bed Fusion builds parts one layer at a time and uses powder, so the complexity of the shape costs almost nothing extra. The surrounding powder also supports the part during the build, which means that it needs few support structures. Once the manufacturing limits are gone, generative design can also merge parts that used to be separate pieces.

A commercial example is the Czinger 21C hypercar. Czinger designs its structural parts with computational optimization driven by load and stress data and then prints them in metal. One of these parts, the BrakeNode, merges the brake caliper and the steering knuckle into a single printed structure. This decreases the part count and the weight. The rear subframe and gearbox case are printed the same way. Fewer parts means fewer fasteners and joints that can loosen or crack, less assembly labor, and a simpler supply chain.

**2. Load Cases**

Generative design is based off of loads, and it only knows about the loads inputed by the user. So these must be good in order to generate a good design. If a load is missing, the algorithm removes the material that would have resisted it and the part can fail. If a load is too large the part ends up too heavy, which defeats the point of the study. The process can be improved by taking real measurements. This can be done with strain gauges or an accelerometer placed on a truck during riding to show the actual peak loads.

To determine what loads should be used for this assignment, I took into consideration the loads from the assignment such as torque and an estimated rider weight of 90 kg. I estimated each magnitude using simple physics and AI assistance to find the force of the rider split over 4 wheels, tire friction coefficient for carving, and belt tension. All forces were split into load cases, because they do not happen simultaneously.

**3. Outcome Comparison**

The two materials used were AlSi10Mg aluminum and 17-4 PH stainless steel. The AlSi10Mg turned out very chunky and thick with about 242,000 mm^3 of material, while the 17-4 PH was much thinner with only 54,000 mm^3 of material. 17-4 PH is stronger and stiffer, so less material was needed and a lighter part was generated. However, because of how thin it is, it is harder to print and more sensitive to defects. The AlSi10Mg part is more robust and cheaper. For this project, I went with the 17-4 PH.

**4. Generative Design Critiques**

Generative design is a useful tool because it explores many shapes I would never have drawn. It helps you find clear load paths between the axles, pivot, kingpin and motor. On the other hand, setting it up took a lot of work. Every preserve, obstacle, constraint and load had to be perfect, and small mistakes change the result significantly or stop the study. The outputs often need cleanup in the Form workspace, can have thin features that are hard to print, and are hard to edit later because they are meshes instead of parametric features. It also depends on expensive powder printing machines, which is a limitation. Generative design is most useful when weight really matters and production volumes are low: aerospace brackets, racing and hypercar parts, drones, medical implants, and custom one-off parts like this hanger. It is less useful for cheap, high-volume parts, where casting or machining a simple shape is faster and cheaper.

---

{% include gallery caption="Gallery" %}
