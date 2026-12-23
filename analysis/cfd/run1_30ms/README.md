# CFD run 1: main plane + 2 flaps + endplates at 30 m/s

First airflow simulation of the full front wing assembly
(`F1_2026_front_wing_MAIN_PLANE+FLAPS+ENDPLATES`).

## Setup

| | |
|---|---|
| Software | SOLIDWORKS Flow Simulation 2023 |
| Analysis | External flow, steady state, air |
| Freestream | 30 m/s (108 km/h) along X |
| Ambient | 101 325 Pa, 293.2 K |
| Mesh | ~121 000 fluid cells |
| Model size | ~200 mm chord direction × ~460 mm span |
| Converged | Yes: all force goals reached 100% after 271 iterations |

## Results

| Force | Value | Meaning |
|---|---|---|
| X | +10.74 N | Drag |
| Y | −37.70 N | Downforce (negative Y = pushing down) |
| Z | ≈ 0 N | Side force (symmetric, as expected) |

**Downforce-to-drag ratio: ≈ 3.5**

## Limitations

- No ground plane, so ground effect (a big part of real front-wing downforce) isn't modelled yet.
- Fairly coarse mesh; a mesh-refinement check is the next step before trusting the exact numbers.
- Isolated wing: no nose, wheels or car body.

## Flow visualisation

![Flow trajectories coloured by velocity](../../../images/cfd_flow_trajectories.jpg)

Flow trajectories coloured by velocity: [video](flow_trajectories.mp4).

## Files

- `goal_plot_run1.xlsx`: Excel goal plot exported from Flow Simulation (force values and convergence per iteration)
- `force_x_drag.txt`, `force_y_downforce.txt`, `force_z_side.txt`: force value at every solver iteration (shows convergence)
- `global_parameters.txt`: solver progress per iteration
- `run_info.json`: run summary exported by Flow Simulation (mesh, final goal values, settings)
