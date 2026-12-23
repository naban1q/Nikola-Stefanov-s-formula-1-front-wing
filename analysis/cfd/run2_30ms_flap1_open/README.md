# CFD run 2: Flap 1 open (active aero) at 30 m/s

Same conditions as [run 1](../run1_30ms), but with **Flap 1 rotated open**,
like a straight-line / low-drag mode
(`F1_2026_front_wing_MAIN_PLANE+FLAPS+ENDPLATE_ROTATED_15_DEGREES`).

![Flow vectors with Flap 1 open](../../../images/cfd_flap1_open.jpg)

Flow trajectories coloured by X-velocity: [video](flow_vectors_flap1_open.mp4).

## Setup

| | |
|---|---|
| Software | SOLIDWORKS Flow Simulation 2023 |
| Analysis | External flow, steady state, air |
| Freestream | 30 m/s (108 km/h) along X |
| Mesh | ~141 000 cells |
| Converged | Yes: all force goals reached 100% after 122 iterations |

## Results vs. run 1 (flaps closed)

| | Flaps closed (run 1) | Flap 1 open (run 2) | Change |
|---|---|---|---|
| Drag (X) | 10.74 N | 7.62 N | **−29%** |
| Downforce (−Y) | 37.70 N | 26.46 N | **−30%** |
| Side force (Z) | ≈ 0 N | ≈ 0 N | — |
| Downforce / drag | 3.51 | 3.47 | ≈ same |

Opening Flap 1 cuts drag by about 29%, at the cost of about 30% of the downforce:
the trade-off active aero is meant to give for the straights.

## Limitations

Same as run 1: no ground plane (no ground effect), fairly coarse mesh, isolated wing.

## Files

- `goal_plot_run2.xlsx`: Excel goal plot exported from Flow Simulation (force values and convergence per iteration)
- `force_x_drag.txt`, `force_y_downforce.txt`, `force_z_side.txt`: force at every solver iteration
- `global_parameters.txt`: solver progress per iteration
- `run_info.json`: run summary exported by Flow Simulation
- `flow_vectors_flap1_open.mp4`: flow visualisation video
