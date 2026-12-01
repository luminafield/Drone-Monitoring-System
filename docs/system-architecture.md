# System Architecture

## Conceptual data flow

```text
Battery → Power distribution/regulators → Flight controller
                                      ↘ ESCs → Motors
Sensors (IMU, barometer, voltage) → Flight controller
Flight controller → Telemetry link → Mobile app
Mobile app → live values, status, timestamps and alerts
```

This is conceptual, not a wiring diagram. Final connections depend on the exact flight controller, ESCs, battery and telemetry hardware.

## Subsystems
1. Airframe and propulsion: frame, motors, propellers, ESCs and mounting.
2. Power: battery, connectors, power distribution and regulators.
3. Flight control: controller, firmware, IMU calibration, receiver, modes and failsafe.
4. Telemetry: supported interface/radio link and documented message format.
5. Mobile app: connection state, live values, timestamps, stale-data handling and alerts.

## Interfaces to document
- Battery voltage range and connector polarity.
- ESC signal protocol, motor order and direction.
- Receiver protocol and failsafe behavior.
- Telemetry interface, baud rate, protocol and message schema.
- App platform, OS requirements and permissions.

The mobile app is a monitoring layer, not a replacement for real-time stabilization or safety-critical failsafes. Do not route primary flight stabilization through a phone or ordinary Wi-Fi app.