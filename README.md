# Collision Risk Detection Prototype (YOLO11)

## Overview
Prototype pipeline that detects incoming vehicles from rear view monocular images:
1. Detect vehicles (YOLO11)
2. Track vehicles (ByteTrack)
3. Estimate distance (monocular approximation)
4. Compute relative velocity
5. Compute incoming speed (with default ego speed for this prototype)
6. Compute TTC
7. Generate risk alert
8. Render annotated output images

## Current Prototype Assumptions
- Monocular distance is approximate (class-height prior + camera FOV (field of view) assumption)
- Ego speed is fixed default (for prototype)
- Metrics are estimates, not calibrated ground truth

## Outputs
For each tracked vehicle (per frame), the pipeline outputs:
- `distance_m` (estimated)
- `relative_velocity_mps` (closing speed, positive = approaching)
- `incoming_speed_mps` (estimated from ego + relative velocity)
- `ttc_s`
- `alert_level` (`LOW`, `MEDIUM`, `HIGH`)

## Alert Logic (Prototype)

- `HIGH`: TTC < 2.0 s  
- `MEDIUM`: 2.0 s <= TTC < 4.0 s  
- `LOW`: TTC >= 4.0 s or not closing

Includes basic stability controls:
- relative velocity gating
- consecutive-frame confirmation
- hysteresis for alert transitions

## Visual Output

Annotated frames include:

- Bounding-box text with:
  - distance
  - relative velocity
  - speed
  - TTC
- Top-right global frame alert (`ALERT: MEDIUM/HIGH`)

Sample results are in:

`runs/sample_outputs/`


## Next Steps
- Connect lidar/radar metadata for calibrated metric accuracy.
