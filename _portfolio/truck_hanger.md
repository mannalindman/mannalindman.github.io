---
title: "Truck Hanger + Motor Mount"
excerpt: "A custom powder printed generative design skateboard part"
header:
  image: /assets/img/skateboard_assembly.jpg
  teaser: /assets/img/hanger.jpg
gallery:
  - image_path: assets/img/skateboard_assembly_side.jpg
  - image_path: assets/img/hanger_side.jpg
   
---

A truck hanger and motor mount for a skateboard all in one powder printed piece made with generative design in CAD.

---

# The Challenge

Traditional truck hangers can be heavy and use excess unnecessary material. The motor mount is often a separate piece from the hanger, requiring more parts. The goal of this project was to create a lightweight hanger for an electic skateboard with an integrated motor mount.

The design needed to:

- Consolidate both the hanger and motor mount into one part
- Optimize the load paths for simultaneous riding and driving
- Minimize mass with a minimum safety factor of 2
- Work with two metals (AlSi10Mg aluminum and 17-4 PH stainless steel)
- Fit the assembly with all of the other required parts
- Use generative design to create a lighter part

The result is a part that minimizes the material used while still allowing the skateboard to move and turn properly.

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

- image_path: assets/img/longboard_render.png

---

## Demonstration

See the completed system in action.

![GIF of the pliers opening, closing, and picking up a resistor](/assets/img/plier-demo.gif)

The demonstration shows the handles being squeezed, the jaws gripping a through-hole resistor, and the spring returning the pliers to the open position after release.

The final result is a functional tool fabricated from rigid and flexible polymers, assembled without conventional fasteners, and designed specifically for small-component handling.

---

# Applied Forces

| Name of Force | Magnitude | Where it was applied | Rational
|---|---|---|---|
| Rider weight | 221 N per axle end | Both axle ends, toward the deck | 90 kg × 9.81 m/s² = 883 N, split over 2 trucks and 2 wheels per truck |
| Bump/landing | 550 N per axle end | Both axle ends, toward the deck | ~2.5× rider weight for hitting cracks, curbs and small drops |
| Carving (lateral) | 130 N per axle | Both axle ends, along the axle, same direction | Tire grip of about 0.6 × 441 N per truck during a hard turn |
| Motor torque | 8 Nm | Motor mounting hole preserves, about the motor shaft axis | Rated torque of the motor reacting into the mount (reversed for braking) |
| Belt tension | 630 N | Motor mounting holes toward the wheel pulley, and the drive-side axle end toward the motor | 8 Nm ÷ 0.0127 m pulley radius (16T HTD 5M pulley) |
| Braking | 90 N per axle end | Both axle ends, pointing backwards | ~0.4 g of braking on 441 N per truck |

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

Generative design is a useful tool because it explores many shapes I would never have drawn. It helps you find clear load paths between the axles, pivot, kingpin and motor. On the other hand, setting it up took a lot of work. Every preserve, obstacle, constraint and load had to be perfect, and small mistakes change the result significantly or stop the study. The outputs often need cleanup in the Form workspace, can have thin features that are hard to print, and are hard to edit later because they are meshes instead of parametric features. It also depends on expensive powder printing machines, which is a limitation.

Generative design is most useful when weight really matters and production volumes are low: aerospace brackets, racing and hypercar parts, drones, medical implants, and custom one-off parts like this hanger. It is less useful for cheap, high-volume parts, where casting or machining a simple shape is faster and cheaper.
---

{% include gallery caption="Gallery" %}
