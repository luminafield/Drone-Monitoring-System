# Drone Monitoring System

An educational quadcopter project combining a safe, stable flight platform with a mobile application for live monitoring and telemetry.

## Project status
- Stage: planning and repository setup
- Stable branch: `main`
- Integration branch: `develop`
- Procurement target: **¥600** (verify current supplier prices, shipping and compatibility)
- Team: 11 students

## Objectives
1. Build and validate a stable quadcopter before advanced features.
2. Display real battery voltage, altitude/attitude when supported, flight mode and link status.
3. Transmit telemetry reliably to a mobile monitoring app.
4. Document emergency motor-disarm and failsafe procedures.
5. Keep wiring, firmware, app setup and test evidence in GitHub.

## Repository map
- `docs/` — overview, architecture, team roles and safety plan
- `hardware/` — components, datasheets and wiring
- `firmware/` — flight-controller and telemetry code
- `mobile-app/` — monitoring application
- `communication/` — telemetry protocol and link tests
- `tests/` — bench and supervised flight-test records
- `reports/` — meeting notes and final report

## Start here
Read [Project Overview](docs/project-overview.md), [System Architecture](docs/system-architecture.md), [Team Roles](docs/team-roles.md) and [Safety Plan](docs/safety-plan.md).

## Team workflow
Use feature branches from `develop`, then submit Pull Requests to `develop`. Keep `main` stable. See [Contributing](CONTRIBUTING.md).

## Safety
Remove propellers for bench testing. Do not fly until hardware compatibility, calibration, failsafe behavior and the pre-flight checklist have been reviewed with the instructor.

## Important
The exact flight controller, frame, motors, ESCs, battery, sensors, telemetry link and app platform are not yet confirmed. Do not claim a feature is implemented until verified on the actual hardware. Do not display simulated values as real aircraft telemetry.