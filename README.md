# Industrial Parallel-Jaw Robotic Gripper

A single-actuator, two-finger parallel gripper designed and evaluated in SOLIDWORKS 2025 for industrial robotic manipulation.

**Author:** Karthigeyan S | Mechanical Engineering, NIT Puducherry | August 2026

![Final CAD assembly](Media/gripper-assembly.jpg)

## Design and working principle

A rotary actuator drives a central crank through a shaft and coupling. Two connecting links transmit crank rotation to guided sliders, producing synchronized opposing jaw motion. The linear guides constrain the sliders so that the jaws remain parallel.

| Open configuration | Closed configuration |
|---|---|
| ![Open gripper](Media/gripper-open.png) | ![Closed gripper](Media/gripper-closed.png) |

## Design specifications

| Parameter | Value |
|---|---:|
| Design payload | 10 kg |
| Overall width × height × depth | 190.10 × 70.00 × 90.80 mm |
| Jaw opening shown in the drawing | 52.10 mm |
| Assumed friction coefficient | 0.3 |
| Calculated design gripping force (per jaw, as reported) | 327 N |
| Estimated actuator torque | 5.23 N·m |
| Recommended actuator output torque range | 6.5–8 N·m |
| Minimum target structural factor of safety | 1.5 |
| Minimum simulated factor of safety | 1.7 (shaft) |

These are design estimates and simplified simulation results, not experimentally verified load or torque ratings.

## Structural analysis

Component-level static studies were conducted in SOLIDWORKS Simulation under the representative load cases documented in the design report.

| Component | Representative load | Minimum FOS |
|---|---|---:|
| Shaft | 5 N·m torque | 1.7 |
| Crank pivot pin | Transverse load | 3.2 |
| Jaw | 200 N | 3.9 |
| Pivot pin | Representative load | 4.4 |
| Slider | 327 N | 5.4 |
| Central crank | Opposing link loads | 12 |
| Connecting link | 200 N | 17 |
| Base frame | ±327 N | 72 |

No interference was detected at the tested open, intermediate and closed positions. All analyzed components exceeded the selected minimum factor-of-safety criterion within their respective load cases.

## Repository contents

- `cad_files/` — Native SOLIDWORKS part and assembly files, engineering drawing and drawing PDF.
- [Design report (PDF)](Documentation/Design_Report.pdf) — Design rationale, dimensions, calculations, BOM, motion verification, interference detection and FEA results.
- `Media/` — CAD assembly and mechanism views extracted from the design report.

## Open the CAD model

1. Download this repository or clone it.
2. Keep the native part and assembly files together in `cad_files/`.
3. Open `final_gripper_assembly.SLDASM` in SOLIDWORKS 2025.
4. Open the assembly drawing for the BOM and dimensional information.

## Limitations and future work

The design has not yet undergone physical prototype testing. Component-level FEA does not capture all assembly contact, dynamic impact, joint clearance, manufacturing tolerances, friction or fatigue effects. Prototype testing and assembly-level structural validation are required before establishing a real payload rating.

Future work includes shaft optimization, bearing/bushing integration, high-friction jaw pads and closed-loop gripping-force control.
