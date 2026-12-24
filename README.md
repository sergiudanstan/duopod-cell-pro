# DuoPod Transfer Cell Pro

[![CI](https://github.com/sergiudanstan/duopod-cell-pro/actions/workflows/ci.yml/badge.svg)](https://github.com/sergiudanstan/duopod-cell-pro/actions/workflows/ci.yml)
[![CodeQL](https://github.com/sergiudanstan/duopod-cell-pro/actions/workflows/codeql.yml/badge.svg)](https://github.com/sergiudanstan/duopod-cell-pro/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sergiudanstan/duopod-cell-pro/badge)](https://scorecard.dev/viewer/?uri=github.com/sergiudanstan/duopod-cell-pro)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**[Launch the Pro digital twin](https://sergiudanstan.github.io/duopod-cell-pro/)** · [Release history](https://github.com/sergiudanstan/duopod-cell-pro/releases) · [Physics counterpart](https://github.com/sergiudanstan/duopod-cell-mujoco)

> Educational engineering simulation. Results are modeled estimates; the displayed safety devices, interlocks, motor sizing and generated Structured Text are not a validated physical control or safety specification. Do not deploy the example ST to machinery without qualified engineering review and independent validation.

## Model overview

```mermaid
flowchart LR
  A[Conveyor and carton model] --> B[Scheduled transfer simulation]
  B --> C[Virtual robot and gripper]
  B --> D[Charts and HMI]
  C --> E[Sizing reports]
```

The Pro variant extends the base browser twin with model-based engineering reports and the linked physics project. Assumptions and limitations are part of interpreting the results.

## Quick start

Serve a downloaded release from its root:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/` in a WebGL-capable browser. The public model uses procedural geometry.

This is the pro version of [duopod-cell](https://sergiudanstan.github.io/duopod-cell/). A ceiling-mounted 2-axis parallel robot moves 3 kg cartons from an infeed belt to the belt beside it. The robot is modelled on the Autonox DuoPod RVS2-1000-3kg, A_00913.

The vendor CAD is never published. The public page uses a detailed procedural model built on the measured dimensions.

## What is new in Pro

### Engineering
- **Rigid-body dynamics.** Mass, centre of mass and planar inertia of every part come from the vendor STEP (signed-volume integrals). Torques are computed by virtual work, and the test suite checks them against dV/dθ.
- **Motor sizing.** The motor is the Beckhoff AM8053-0N21 that Autonox recommends:
  - motor-side torque τ/(i·η) + J·i·θ̈;
  - peak, RMS and speed are each checked against Mmax, the S1 line and nmax.
  - The gearbox ratio is not published, so it is an assumption you can change in What-if.
- **Vacuum safety factor** on corrugated board.
- **Time-optimal motion scale.** Bisection finds the fastest scale that keeps every limit, and names the limit that binds.
- **Smart cycle.** The robot returns straight to the next carton, but only when the photo-eye has confirmed it before the descent starts.
- **Place-zone interlock on belt B.**

### Interactive
- Live what-if sliders: belt speeds, payload, travel height, gearbox ratio, time scale and motor limit.
- Torque–time and torque–speed charts.
- HMI pages on the 3D panel.
- I/O list and a Structured Text program generated from the simulation constants.
- Printable report (browser "Save as PDF").

### Look
- Detailed procedural DuoPod.
- Real 80×80 slot-8 profiles.
- Acrylic guards with a door and safety switch, plus light curtains at the belt openings.
- Electrical cabinet, air preparation unit and cable tray.
- Conveyors with drums, return run, bearings, adjustable guides and geared motors.
- Pneumatic escapement with a valve terminal and PU tubes.
- Labelled cartons.

## Checks

```sh
node tools/build.mjs           # concatenate src/ into index.html
node tests/run.mjs             # kinematics, range, cartons, clearances, dynamics, motor, vacuum, smart cycle, optimizer, what-if sweep
node tests/run.mjs --perturb   # escapement released on vacuum OK: must fail (exit 1)
node tools/shots.mjs           # stills, console errors, fps, CAD-vs-logic check
node tools/record.mjs          # optional local recording
uv run --python 3.13 --with trimesh --with numpy --with scipy python -I tools/cad/mass.py _cad/duopod.glb   # mass properties (local CAD)
```

Results are a sizing estimate, not a validated machine. The model leaves out joint friction, backlash, gearbox stiffness and cable forces.

Autonox, DuoPod and Beckhoff are trademarks of their owners.

## Development

`index.html` is generated from `src/`; CI fails if the committed copy differs from a fresh `node tools/build.mjs`. `npm ci --ignore-scripts && npm test` runs the logic tests and the headless smoke test (needs Google Chrome). See [CONTRIBUTING.md](CONTRIBUTING.md) for branches and releases, [SECURITY.md](SECURITY.md) for reporting vulnerabilities, and [CHANGELOG.md](CHANGELOG.md) for history.
