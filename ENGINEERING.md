# Engineering notes

[Back to the project](README.md)

## How I controlled wall thickness

I represented solid material with positive field values and extracted the zero surface. For Schwarz Primitive and Gyroid, a fixed interval of field values gives different physical thicknesses where the field changes at different rates. Near the surface, I approximated distance as `abs(F) / norm(grad F)`. This first-order approximation works locally where the gradient is nonzero. BCC uses strut geometry instead.

| Operation | Positive-inside field |
| --- | --- |
| Join two regions | `max(A, B)` |
| Keep their intersection | `min(A, B)` |
| Cut a channel B out of A | `min(A, -B)` |

This let me combine solid ends, an internal channel and multiple lattice regions on one grid. In early models I used **0.3 mm** as the target opening in the denser region and **0.6 mm** in the more open region. The design intent was to distribute dielectric fluid near the face. The EDM tests did not measure that flow.

## Detecting unsupported faces

| Layer check | Face classification |
| :---: | :---: |
| ![Horizontal slices and a locally unsupported region in red](assets/slices.png) | ![Blue retained faces, red patches and yellow side faces](assets/zones.png) |

A downward normal flags a candidate overhang. To catch regions that start in midair, I also sliced the mesh along the build axis. Starting with a supported first layer, the routine checked whether intersected faces connected to supported neighbors as it advanced. This geometric test helped locate regions for review before changing the mesh.

- **Blue** faces remain outside the patch.
- **Red** faces define the area to rebuild.
- **Yellow** faces mark the side boundary where the chamfer must reach the exterior. Fixing every boundary vertex there would leave a new overhang.

A neighbor filter corrected isolated classifications. I gave the side faces priority so the algorithm would avoid deleting a vertical wall when it rebuilt the red region.

## Why subdivision was not enough

| Subdividing existing faces | Rebuilding the patch |
| :---: | :---: |
| ![Long narrow triangles remain after subdivision](assets/subdivide.png) | ![More even triangle spacing after local remeshing](assets/remesh.png) |

Splitting long, thin triangles left their uneven distribution in place. I rebuilt the patch with more uniform spacing, reconnected it to the surrounding surface and checked the classification again. I then used distance from the retained outline to calculate vertical displacement for a chamfer of about 45°. In the notebook example, this could use up to 1.5 mm of the solid section.

A separate change to the Schwarz Primitive generator moved the junction with the upper disk to the middle of a cell. The aim was to increase contact area. Testing the strength of the new joint would require another build.

## Preparing a volume mesh

| Stage | Reason |
| --- | --- |
| Remesh before applying the chamfer | Keep finer triangles around the lattice and reduce unnecessary detail on the larger cylindrical body. |
| Remesh after moving vertices | Reduce distortion and local overlap created by displacement. |
| Repair and check again | Inspect open edges, non-manifold regions, holes, intersecting faces and inconsistent orientation using PyMeshLab and PyMeshFix. Some cases needed manual intervention. |
| Regularize the surface and try Gmsh | A valid, closed STL can be converted into tetrahedra and exported as a .msh file for later analysis. |

A successful STL export alone did not guarantee a valid volume mesh. I treated conversion as conditional and kept simulation results outside the scope of this study.

## Applying a lattice to an existing STL

I also tested the workflow on imported parts about 30 mm tall. Computing distances to the entire mesh on a fine grid was expensive, so I isolated the band between **5 and 15 mm** in height. Only that band went through the scalar field and surface extraction steps. I then joined it to the original upper and lower portions using Boolean operations.

| Input | Lattice applied locally |
| :---: | :---: |
| ![Original cylinder](assets/solid.png) | ![Cylinder with a porous band](assets/band.png) |
| ![Original hollow part](assets/ring.png) | ![Lattice in one section of the hollow part](assets/porous-ring.png) |

These are digital examples. The next metrology step would be to register a reconstructed CT surface of an 8 mm copper specimen against the matching cropped design and map the deviations. The internship notes record a reconstruction, but no quantitative scan-to-design comparison.

*Based on my internship notebook and the mesh-processing appendices of my 2026 SUPMICROTECH-ENSMM report.*
