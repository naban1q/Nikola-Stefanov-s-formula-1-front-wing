# F1-Style Active-Aero Front Wing

A personal engineering project by Nikola Stefanov (Aeronautical Engineering, TU Sofia): designing and building a 2026 F1-style front wing with active aerodynamics (moving flaps).

![CFD flow trajectories around the front wing at 30 m/s](images/cfd_flow_trajectories.gif)

*First CFD test (SOLIDWORKS Flow Simulation, 30 m/s): ≈37.7 N downforce, ≈10.7 N drag. [Full-quality video](analysis/cfd/run1_30ms/flow_trajectories.mp4) · [results](analysis/cfd/run1_30ms)*

## Active aero: CFD results (30 m/s)

| Flaps closed (high downforce) | Flap 1 open (low drag) |
|---|---|
| ![Flaps closed](images/cfd_flow_trajectories.gif) | ![Flap 1 open](images/cfd_flap1_open.gif) |
| Downforce **37.7 N** · Drag **10.7 N** | Downforce **26.5 N** · Drag **7.6 N** |

Opening Flap 1 cuts drag by **~29%** for ~30% less downforce. Details: [run 1](analysis/cfd/run1_30ms) · [run 2](analysis/cfd/run2_30ms_flap1_open)

## The wing

- **Layout:** 1 main plane + 2 flaps
- **Active aero:** the flaps move, as on the 2026 F1 regulations
- **Airfoil:** custom profile, designed for this project
- **CAD:** Autodesk Fusion 360
- **Analysis:** XFLR5 (2D airfoil polars, 3D wing analysis), SOLIDWORKS Flow Simulation (CFD)
- **Manufacturing:** FDM 3D printing

## Repository layout

| Folder | Contents |
|---|---|
| `cad/fusion/` | Current F1 wing model (Fusion 360 exports: `.f3d`, `.step`), incl. full assembly with endplates and a version with Flap 1 rotated open (15°) |
| `cad/formula-student-v1/` | Earlier Formula Student front wing, modelled in SolidWorks |
| `analysis/` | XFLR5 projects, polar plots, calculations |
| `analysis/cfd/` | CFD runs with setup, results and convergence data |
| `analysis/airfoils/` | Airfoil profiles (coordinates `.csv`, sketch `.dxf`): NACA 8412 main plane, 100 mm chord |
| `docs/` | Design decisions, sketches, references |
| `images/` | Renders, screenshots, build photos |

## Project history

1. **Formula Student front wing (v1):** first design, modelled in SolidWorks, as a learning project in aero and CAD.
2. **2026 F1-style active-aero wing (current):** new sketches, custom airfoil, moving flaps, modelled in Fusion 360.

## Progress log

- **Dec 2026:** switched from the Formula Student wing to the F1-style active-aero wing. Started modelling the main plane in Fusion 360.
- **Dec 2026:** changed the orientation of the main plane in Fusion 360.
- **Dec 2026:** added Flap 1 and Flap 2 — the model now has all three elements (main plane + 2 flaps).
- **Dec 2026:** added endplates and ran the first CFD test (SOLIDWORKS Flow Simulation, 30 m/s): **≈37.7 N downforce, ≈10.7 N drag, L/D ≈ 3.5**. Details in [`analysis/cfd/run1_30ms`](analysis/cfd/run1_30ms).
- **Dec 2026:** second CFD test with **Flap 1 rotated open** (active-aero low-drag mode): drag down **29%** (10.7 → 7.6 N), downforce down 30% (37.7 → 26.5 N). Details in [`analysis/cfd/run2_30ms_flap1_open`](analysis/cfd/run2_30ms_flap1_open).

## References

- Joseph Katz, *Race Car Aerodynamics*
