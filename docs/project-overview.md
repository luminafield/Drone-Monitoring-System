# Project Overview

## Purpose
Build an educational quadcopter and companion mobile app for monitoring telemetry. The project teaches embedded systems, electronics, control, wireless communication, mobile development and teamwork.

## Minimum viable demonstration
- Safe power-on and clear system/connection status.
- Flight controller configured and checked using its supported tools.
- Stable manual flight only after supervised safety checks.
- Mobile dashboard displays real received telemetry with units and timestamps.
- Telemetry loss and low-battery conditions are visibly indicated.
- Emergency motor-disarm procedure is understood and safely tested.

## Proposed monitoring data

| Data | Source | Acceptance condition |
|---|---|---|
| Battery voltage | Flight controller / voltage sensor | Calibrated plausible reading, V |
| Altitude | Barometer/range sensor, if fitted | Source documented, m |
| Attitude | Flight controller IMU estimate | Roll/pitch/yaw fields and units |
| Link status | Telemetry receiver/app | Connected, stale or disconnected |
| Flight mode | Flight controller | Matches actual controller state |

Only show fields supported by the selected hardware. Never substitute invented values for missing telemetry.

## Constraints
- Target procurement budget: ¥600 total; track shipping and spares.
- Prefer compatible, documented components and a proven flight-control stack.
- Prioritize safe flight and basic telemetry over camera streaming or autonomy.
- Purchases and flight tests require team/supervisor agreement.

## Definition of done
A feature is complete only when implementation, wiring/configuration, test evidence, known limitations and accountable owner are recorded.