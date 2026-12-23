# CFD run 3: ground effect at 30 m/s (flaps closed)

Same wing and speed as [run 1](../run1_30ms), but now with a **ground plane under the wing**,
so the wing runs in ground effect like it would on a real car.

![Flow with ground plane](../../../images/cfd_ground_effect.jpg)

Flow trajectories coloured by velocity: [video](flow_with_ground.mp4). Under the wing the air speeds up to ~60 m/s,
twice the freestream speed, which is where the extra downforce comes from.

## Setup

| | |
|---|---|
| Software | SOLIDWORKS Flow Simulation 2023 |
| Analysis | External flow, steady state, air |
| Freestream | 30 m/s (108 km/h) along X |
| Ground | Solid plate under the wing |
| Mesh | ~808 000 fluid cells (≈7× finer than run 1) |
| Iterations | 746 |

## Results: forces on the wing (surface parameters)

| | Free air (run 1) | With ground (run 3) | Change |
|---|---|---|---|
| Downforce (−Y) | 37.7 N | **65.7 N** | **+74%** |
| Drag (X) | 10.7 N | 15.8 N | +47% |
| Downforce / drag | 3.5 | **4.15** | better |

Source: `wing_surface_forces.xlsx` (Flow Simulation surface parameters, wing surfaces only, 0.202 m² wetted area).

## Note on the global goals

The global force goals in this run (`global_force_*.txt`, `run_info.json`) read 25.9 N in X and −7.1 N in Y.
They **don't match the wing forces** because global goals add up the forces on every solid in the domain,
and this run includes the ground plate as a solid body. The surface-parameter numbers above
are taken on the wing alone, so they're the ones to compare with runs 1 and 2.
To get clean goals in future runs, use **surface goals on the wing faces** instead of global goals.

The Z-force goal finished at 82.5% convergence; the X and Y goals reached 100%.

## Files

- `wing_surface_forces.xlsx`: forces and surface data on the wing only
- `global_force_x.txt`, `global_force_y.txt`, `global_force_z.txt`: global goals per iteration (include the ground plate, see note)
- `global_parameters.txt`: solver progress per iteration
- `run_info.json`: run summary exported by Flow Simulation
- `flow_with_ground.mp4`: flow visualisation video
