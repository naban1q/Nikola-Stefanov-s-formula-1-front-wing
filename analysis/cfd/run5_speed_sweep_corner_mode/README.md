# CFD run 5: speed sweep, finished wing in corner mode with ground

The finished wing (main plane + middle part + working flaps, corner mode) over a ground plane,
simulated at **30, 40, 50, 60, 65 and 70 m/s**. The 30 m/s case is [run 4](../run4_30ms_final_corner_mode_ground).
Same model, mesh (~260 000 fluid cells) and surface goals on the wing in all six runs; only the speed changes.

![Forces vs speed](../../../images/speed_sweep_forces.png)

## Results (forces on the wing)

| Speed | Downforce | Drag | Downforce / drag | Iterations |
|---|---|---|---|---|
| 30 m/s (108 km/h) | 67.3 N | 17.0 N | 3.97 | 271 |
| 40 m/s (144 km/h) | 122.7 N | 29.7 N | 4.13 | 511 |
| 50 m/s (180 km/h) | 198.8 N | 46.7 N | 4.25 | 511 |
| 60 m/s (216 km/h) | 256.1 N | 66.2 N | 3.87 | 511 |
| 65 m/s (234 km/h) | 296.8 N | 76.2 N | 3.90 | 511 |
| 70 m/s (252 km/h) | **338.6 N** | 89.1 N | 3.80 | 511 |

Note: the 65 and 70 m/s projects are named `DONE_FIRST_F1_WING_60_MS(1)` and `(2)` in Flow Simulation, but their inlet settings are 65 and 70 m/s.

## What the numbers show

- **The forces scale roughly with speed squared**, as aerodynamic forces should: doubling the speed from 30 to 60 m/s gives ~3.8–3.9× the force (ideal: 4×).
- **Drag follows v² very closely.** Its area coefficient stays at CdA ≈ 0.030–0.031 m² at every speed.
- **Downforce scales a bit less than v² at the top end.** ClA is ≈ 0.12–0.13 m² up to 50 m/s and drifts down to ≈ 0.115 m² at 70 m/s. Part of this is solver scatter (see below), so a finer mesh would be needed to say whether the wing really loses efficiency at high speed.
- **Downforce-to-drag stays around 4** (3.8–4.25) across the whole range.

(Coefficients use air density 1.204 kg/m³: CdA = 2·Drag/(ρv²), ClA = 2·Downforce/(ρv²).)

## Convergence

The 40–70 m/s runs all stopped at the 511-iteration limit. Over the last 100 iterations the forces still
oscillate by about ±5%, and at 40 and 50 m/s the downforce goal didn't meet its convergence criterion
(39% and 40% progress); at 65 m/s it reached 95%, and at 60 and 70 m/s 100%. Drag converged in all runs. The table gives the final-iteration values, as Flow Simulation reports them.
Raising the iteration limit, or refining the mesh, would tighten the downforce numbers.

## Files (per speed folder)

- `wing_force_x_drag.txt`, `wing_force_y_downforce.txt` (and `wing_force_z_side.txt` where set): surface-goal forces per iteration
- `goal_plot_XXms.xlsx`: Excel goal plot exported from Flow Simulation
- `global_parameters.txt`: solver progress per iteration
- `run_info.json`: run summary exported by Flow Simulation
