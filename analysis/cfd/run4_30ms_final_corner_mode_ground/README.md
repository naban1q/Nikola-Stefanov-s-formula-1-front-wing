# CFD run 4: finished wing, corner mode, with ground (30 m/s)

First simulation of the **finished front wing base**: main plane + middle part + working flaps,
in **corner mode** (flaps closed, maximum downforce), running over a ground plane
(`F1_2026_front_wing_MAIN_PLANE+MIDDLEPART+WORKINGFLAPS_CORNER_MODE`).

![Flow around the finished wing](../../../images/cfd_final_wing.jpg)

Flow trajectories coloured by velocity: [video](flow_final_wing.mp4).

## Setup

| | |
|---|---|
| Software | SOLIDWORKS Flow Simulation 2023 |
| Analysis | External flow, steady state, air |
| Freestream | 30 m/s (108 km/h) along X |
| Ground | Plate under the wing |
| Mesh | ~260 000 fluid cells |
| Goals | **Surface goals on the wing** (force X, force Y), so the ground plate isn't counted |
| Converged | Yes: both goals reached 100% after 271 iterations |

## Results (forces on the wing)

| | Run 3: first wing, ground | **Run 4: finished wing, corner mode, ground** |
|---|---|---|
| Downforce (−Y) | 65.7 N | **67.3 N** |
| Drag (X) | 15.8 N | **17.0 N** |
| Downforce / drag | 4.15 | **3.97** |

The finished wing makes slightly more downforce than the first version, for a bit more drag.
The two runs used different meshes (808k vs. 260k cells), so small differences may partly come from the mesh.

## Files

- `wing_force_x_drag.txt`, `wing_force_y_downforce.txt`: surface-goal forces on the wing at every iteration
- `goal_plot_run4.xlsx`: Excel goal plot exported from Flow Simulation
- `global_parameters.txt`: solver progress per iteration
- `run_info.json`: run summary exported by Flow Simulation
- `flow_final_wing.mp4`: flow visualisation video
