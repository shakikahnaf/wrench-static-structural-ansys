# Wrench: Static Structural Analysis in Ansys Mechanical

3D linear static analysis of a 3 mm thick stainless-steel wrench. The wrench is fixed at its hexagonal hole and loaded by a pressure of 2 MPa on the upper arc of the open jaw.

Exercise from the course *Virtual Prototyping* (M.Sc., Università degli Studi della Tuscia). CAD in SolidWorks 2022, simulation in Ansys Mechanical 2026 R1 Student.

<p align="center"><img src="von_mises_stress.png" width="820" alt="Von Mises stress contour of the wrench"></p>
<p align="center"><em>Von Mises stress. The maximum, 162.6 MPa, is at the sharp corner where the handle meets the hexagon end. The deformed shape is exaggerated.</em></p>

<p align="center"><img src="total_deformation.png" width="820" alt="Total deformation contour of the wrench"></p>
<p align="center"><em>Total deformation: maximum 0.130 mm at the tip of the upper jaw.</em></p>

## Results

| Quantity | Value |
|---|---|
| Maximum total deformation | 0.130 mm |
| Maximum von Mises stress (sharp corner) | 162.6 MPa |
| Beam-theory stress at the same section | 93.2 MPa |
| Maximum von Mises stress at the hexagon | 107.7 MPa |
| Maximum von Mises stress in the jaw fillets | 52.6 MPa |
| Vertical reaction at the hexagon | 131.59 N |

The wrench bends like a cantilever: the stress grows along the handle, from the jaw towards the fixed hexagon.

## Setup

| Item | Value |
|---|---|
| Analysis | Static structural, 3D, linear elastic |
| Thickness | 3 mm |
| Open end | R12.5 mm head, 12 mm jaw opening, R2.5 mm fillets |
| Handle | 12 mm wide |
| Hexagon end | R10 mm, hexagonal hole 7 mm across flats |
| Material | Stainless steel, E = 193 GPa, ν = 0.27 |
| Support | Fixed support on the 6 inner faces of the hexagon |
| Load | 2 MPa pressure on the upper arc face of the jaw, pushing downwards |
| Mesh | 3606 quadratic hexahedral-dominant elements (SOLID186), 19 339 nodes, 1 mm, 3 layers through the thickness |

## Checks

**Equilibrium.** The pressure acts on an arc whose chord is 2 × √(12.5² − 6²) = 21.93 mm. The resultant force is 2 MPa × 3 mm × 21.93 mm = 131.59 N, equal to the reaction force from Ansys.

**Beam theory.** Away from the ends, the handle is a beam in bending, with σ = M/Z and Z = 3 × 12² / 6 = 72 mm³. Between x = 20 mm and x = 45 mm, Ansys agrees with this to within 0.33 %.

<p align="center"><img src="handle_stress_vs_beam_theory.png" width="640" alt="Stress along the top edge of the handle, Ansys against beam theory"></p>
<p align="center"><em>Stress on the top edge of the handle. x is measured from the centre of the open jaw.</em></p>

## How to read the 162.6 MPa peak

The model has a sharp inner corner where the handle meets the hexagon end. In linear elasticity, the stress at such a corner is a **singularity**: it keeps rising as the mesh gets finer and never settles on a final value. The 162.6 MPa therefore depends on the 1 mm mesh and should not be quoted as the real maximum stress. The corners of the fixed hexagon have the same problem.

The stress along the handle and the deformation are the reliable results. To get a meaningful peak, the corner would need a fillet, as on a real wrench, and a mesh-convergence study. Neither was done here.

## Files

| File | Content |
|---|---|
| `von_mises_stress.png`, `total_deformation.png` | Contours exported from Ansys Mechanical |
| `handle_stress_vs_beam_theory.png`, `handle_stress_profile.csv` | Stress along the handle, Ansys against beam theory |
| `results_summary.csv` | Main results and checks |
| `nodal_results.csv` | Coordinates, displacement and von Mises stress at the corner nodes of the mesh |
| `Wrench.SLDPRT`, `Wrench.x_t` | SolidWorks part and the Parasolid file imported into Ansys |
| `Wrench_Ansys_project.zip` | Complete Ansys Workbench project with mesh, setup and solved results |

## Open the project in Ansys

1. Download `Wrench_Ansys_project.zip` and extract the whole zip.
2. Keep `Wrench.wbpj` and the `Wrench_files` folder side by side.
3. Open `Wrench.wbpj` in Ansys Workbench 2026 R1 or later.

The geometry is stored inside the project, so nothing needs to be re-linked.

To build the simulation from scratch instead, import `Wrench.x_t` into a Static Structural system and apply the setup above.
