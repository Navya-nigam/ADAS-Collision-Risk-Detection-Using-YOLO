# Collision Risk Detection Prototype (YOLO11)

## Overview
Prototype pipeline for rear-view monocular images:
1. Detect vehicles (YOLO11)
2. Track vehicles (ByteTrack)
3. Estimate distance (monocular approximation)
4. Compute relative velocity
5. Compute incoming speed (with default ego speed)
6. Compute TTC and alert level
7. Render annotated output images

## Current Prototype Assumptions
- Monocular distance is approximate (class-height prior + camera FOV assumption)
- Ego speed is fixed default (for prototype)
- Metrics are estimates, not calibrated ground truth

## Outputs
- CSV with per-frame metrics: distance, relative velocity, speed, TTC, alert
- Annotated frames with:
  - bbox metrics (`distance`, `relative speed`, `speed`, `TTC`)
  - top-right frame alert (`MEDIUM`/`HIGH`)

## Run
Open notebook:
`notebooks/collision_risk_pipeline.ipynb`

## Next Steps
- Reconnect original lidar/radar metadata for calibrated metric accuracy.
