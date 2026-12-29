# Copper lattice electrodes for sinker EDM

**Eduardo Schroeder** · FEMTO-ST Institute, Applied Mechanics Department · Besançon, France · 2026

Can a copper electrode carry enough current to machine steel if you replace part of its solid body with a porous lattice?

**Two printed electrodes did.** Both used a Schwarz Primitive lattice. Getting a structure that could survive printing, handling and clamping proved to be the first challenge.

![Copper electrodes after preparation for machining trials](assets/423.jpg)

*Prepared copper electrodes. Only two specimens were stiff enough to mount for testing.*

## Why put channels inside an electrode?

In sinker electrical discharge machining (EDM), electrical discharges remove material across a narrow gap between the tool and the workpiece. Debris can accumulate in that gap. The idea was to feed dielectric fluid through the tool and distribute it through a lattice near the working end.

I developed a **parametric Python workflow** to explore that geometry, check the resulting meshes and adapt the design after the first copper builds. The project involved ICB for copper fabrication and the FEMTO-ST team for preparation and machining trials.

![Longitudinal section showing the internal passage and lattice region](assets/370.png)

*Longitudinal section of the digital model. The channel runs through the solid body toward the lattice.*

## From a scalar field to a printable surface

| Body-centered cubic (BCC) | Gyroid | Schwarz Primitive |
| :---: | :---: | :---: |
| ![BCC struts](assets/350.png) | ![Gyroid surface](assets/352.png) | ![Schwarz Primitive surface](assets/354.png) |

1. **Define the electrode.** I parameterized the external dimensions, solid section, channel diameter, pore size and wall or strut thickness. This let me change the internal geometry while keeping the same external envelope.
2. **Generate the surface.** I sampled the geometry on a 3D grid using NumPy and extracted a triangular surface with Marching Cubes in scikit-image.
3. **Check the mesh.** I checked connectivity, intersections and non-manifold regions before STL export. Some repairs still required manual inspection. Closed, valid surfaces could also be converted into tetrahedral meshes with Gmsh for future simulation.

### Why I stopped specifying the number of cells

My first generator took a cell count and a wall thickness. Each time I switched topology, I had to tune the count again to get a comparable opening. A BCC strut and a curved Gyroid wall occupy different parts of a cell, even when the cells have the same pitch.

| Same cell count | Same target pore size |
| :---: | :---: |
| ![Openings vary across the three regions at a fixed cell count](assets/cells.png) | ![The cell pattern changes to target comparable openings](assets/pores.png) |

Look at the BCC region in the lower right. The revised generator fits more cells into the same space. I made **target pore size** an input and calculated the cell spacing for each topology. This made the designs easier to compare. The targets describe the models. Actual openings after printing still require measurement.

| Five specimens in one model | Comparison design |
| :---: | :--- |
| ![Five electrodes sharing a common holder](assets/five.png) | I paired Schwarz Primitive and Gyroid at two wall thicknesses, **0.8 and 1.2 mm**, with a common **0.6 mm target pore size**. A fifth, solid electrode provided a reference. This was a design for future comparisons, separate from the three tools used in the machining trials. |

### How fine does the reference mesh need to be?

To evaluate a resolution-160 model, I compared it with two finer references across an 8 mm width. Resolutions 200 and 260 gave similar distance distributions. The finer reference took roughly twice as long for the point-to-surface comparison, so I kept **200** for subsequent evaluations.

I also tested how aggressively I could simplify the surface. At an aggressiveness setting of 2.5, **1.17% of evaluated faces** exceeded 20 µm deviation. This slightly exceeded the exploratory 1% threshold. A setting of 4 introduced larger deviations in the lattice. These results describe numerical mesh differences, not dimensional measurements of the printed parts.

## What broke during printing

| First copper build | Proposed design changes |
| :---: | :--- |
| ![Deformed lattice sections on the build plate](assets/417.jpg) | The first laser powder bed fusion (L-PBF) build exposed a weak transition between the lattice and the lower disk. The overhang and low stiffness contributed to deformation and fractures, especially in the Gyroid and BCC specimens. I added a chamfer, widened the lattice into a cone reaching 12 mm at the top and increased wall thickness to 1.2 mm in the model. |

**The redesign remained digital.** The specimens used in the EDM trials came from a second build that retained the original cylindrical geometry. Only the Schwarz Primitive specimens were stiff enough for the trials.

### Correcting the overhang without filling the pores

I wanted to keep the lattice openings intact, so I formed the chamfer on the solid side of the junction. The routine checked which faces lacked support layer by layer, rebuilt the affected patch and moved its vertices along the build axis. The distance to the fixed boundary determined how far each vertex moved.

| Before correction | After correction |
| :---: | :---: |
| ![Abrupt transition above the lattice](assets/before.png) | ![Sloping transition after vertex displacement](assets/after.png) |

*Digital mesh views. The revised transition still needs a physical build test.*

[Explore the algorithm, mesh repairs and examples on imported STL files](ENGINEERING.md)

## Machining trials

| Solid reference | N2 · Schwarz Primitive | H2 · Schwarz Primitive |
| :---: | :---: | :---: |
| ![Machined copper reference](assets/429.jpg) | ![Printed N2 electrode](assets/430.jpg) | ![Printed H2 electrode](assets/432.jpg) |

The three electrodes had the same diameter. We used steel immersed in dielectric fluid and programmed a cavity depth of 1 mm and a gap of 0.1 mm. These values were machine settings. We did not measure the final cavity volume.

| Electrode | First run | Second run |
| --- | ---: | ---: |
| Solid reference | 5 min 40 s | — |
| N2 | 7 min 08 s | — |
| H2 | 10 min 35 s | 5 min 50 s |

*Machine-reported “Temps du régime”. A dash indicates no second run.*

The two H2 runs differed by **4 min 45 s**. That spread makes a ranking based on the fastest run misleading. Both printed tools sustained discharges and machined steel, but the four runs cannot establish a productivity advantage or a material removal rate.

**The next experiment** would be to repeat the tests with controlled internal injection and measure the volume removed and electrode wear. The original setup lacked a pump for through-electrode injection, so the proposed improvement in debris evacuation remains an open question.

---

*Source · Eduardo Schroeder Pereira dos Santos, SUPMICROTECH-ENSMM internship report, 2026. Figures 5, 6 and 10–12. Trial times from Table 3, p. 31. Mesh evaluation on pp. 47–49. Additional images and design decisions come from my internship engineering notebook. This repository documents the study. The original generation scripts are not included.*
