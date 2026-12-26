# F1-Style Active-Aero Front Wing

A personal engineering project by Nikola Stefanov (Aeronautical Engineering, TU Sofia): designing and building a 2026 F1-style front wing with active aerodynamics (moving flaps).

## Finished wing: corner mode with ground (30 m/s)

![Flow around the finished front wing](images/cfd_final_wing.gif)

The finished base of the wing (main plane + middle part + working flaps) in corner mode, over a ground plane:
**67.3 N downforce, 17.0 N drag** (downforce/drag ≈ 4.0). Details: [run 4](analysis/cfd/run4_30ms_final_corner_mode_ground)

### Speed sweep: 30 → 70 m/s

![Forces vs speed](images/speed_sweep_forces.png)

| Speed | Downforce | Drag | Downforce / drag |
|---|---|---|---|
| 30 m/s (108 km/h) | 67.3 N | 17.0 N | 3.97 |
| 40 m/s (144 km/h) | 122.7 N | 29.7 N | 4.13 |
| 50 m/s (180 km/h) | 198.8 N | 46.7 N | 4.25 |
| 60 m/s (216 km/h) | 256.1 N | 66.2 N | 3.87 |
| 65 m/s (234 km/h) | 296.8 N | 76.2 N | 3.90 |
| 70 m/s (252 km/h) | **338.6 N** | 89.1 N | 3.80 |

Forces grow roughly with speed squared, as expected, and downforce-to-drag stays around 4. Details: [run 5](analysis/cfd/run5_speed_sweep_corner_mode)

## Active aero: CFD results (30 m/s)

| Flaps closed (high downforce) | Flap 1 open (low drag) |
|---|---|
| ![Flaps closed](images/cfd_flow_trajectories.gif) | ![Flap 1 open](images/cfd_flap1_open.gif) |
| Downforce **37.7 N** · Drag **10.7 N** | Downforce **26.5 N** · Drag **7.6 N** |

Opening Flap 1 cuts drag by **~29%** for ~30% less downforce. Details: [run 1](analysis/cfd/run1_30ms) · [run 2](analysis/cfd/run2_30ms_flap1_open)

## Ground effect (30 m/s, flaps closed)

![Flow with ground plane](images/cfd_ground_effect.gif)

With a ground plane under the wing, downforce rises to **65.7 N (+74% vs. free air)** with 15.8 N drag. Downforce-to-drag improves from 3.5 to **4.15**. Details: [run 3](analysis/cfd/run3_30ms_ground_effect)

## The wing

- **Layout:** main plane + middle part + 2 working flaps, with endplates
- **Active aero:** the flaps move, as on the 2026 F1 regulations: closed in **corner mode** (max downforce), opened 15° for the straights (low drag)
- **Airfoil:** custom profile, designed for this project
- **CAD:** Autodesk Fusion 360
- **Analysis:** XFLR5 (2D airfoil polars, 3D wing analysis), SOLIDWORKS Flow Simulation (CFD)
- **Manufacturing:** FDM 3D printing

## Repository layout

| Folder | Contents |
|---|---|
| `cad/fusion/` | Current F1 wing model (Fusion 360 exports: `.f3d`, `.step`), incl. the finished wing in corner mode and with flaps opened 15° (`..._MIDDLEPART+WORKINGFLAPS_...`), and earlier versions |
| `cad/formula-student-v1/` | Earlier Formula Student front wing, modelled in SolidWorks |
| `analysis/` | XFLR5 projects, polar plots, calculations |
| `analysis/cfd/` | CFD runs with setup, results and convergence data, plus a cut-plot video (`cut_plot_analysis.mp4`) |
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
- **Dec 2026:** third CFD test **with a ground plane** (ground effect), finer mesh (~808k cells): downforce up **74%** to 65.7 N, drag 15.8 N, L/D 4.15. Details in [`analysis/cfd/run3_30ms_ground_effect`](analysis/cfd/run3_30ms_ground_effect).
- **Dec 2026:** finished the base of the wing: added the **middle part and working flaps**, with corner-mode and 15°-open versions. Fourth CFD test (corner mode, with ground, surface goals on the wing): **67.3 N downforce, 17.0 N drag**. Details in [`analysis/cfd/run4_30ms_final_corner_mode_ground`](analysis/cfd/run4_30ms_final_corner_mode_ground).
- **Dec 2026:** speed sweep of the finished wing (corner mode, with ground) at **40, 50 and 60 m/s**: up to **256 N downforce and 66 N drag at 60 m/s (216 km/h)**; forces follow the v² trend. Details in [`analysis/cfd/run5_speed_sweep_corner_mode`](analysis/cfd/run5_speed_sweep_corner_mode).
- **Dec 2026:** extended the speed sweep to **65 and 70 m/s**: **338.6 N downforce and 89.1 N drag at 70 m/s (252 km/h)**.

## References

- Joseph Katz, *Race Car Aerodynamics*
