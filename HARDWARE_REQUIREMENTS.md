# Hardware Requirements and Research Areas

**Status:** Preliminary requirements; no purchasing approval.

## 1. Design constraints

The spherical enclosure, payload, propulsion, battery, electronics, sensors, face display and safety guards all compete for mass and volume. A mass budget and centre-of-gravity model are prerequisites to component selection. Every proposed part must have verified dimensions, mass, voltage/current limits, thermal ratings, environmental limits and supplier documentation.

## 2. Functional subsystems

| Subsystem | Requirement to investigate | Key risks / evidence needed |
|---|---|---|
| Structure and shell | Lightweight, impact-tolerant spherical frame with service access | Mass, stiffness, vibration, impact safety, airflow blockage |
| Lift and directional thrust | Enclosed/guarded propulsion concept with controllable thrust vector | Thrust-to-weight, efficiency, control authority, duct losses, noise |
| Flight controller | Deterministic stabilisation, sensor fusion and failsafe support | Supported firmware, sensor redundancy, actuator compatibility |
| Companion compute | Voice, vision, planning, device integration and logging | Compute load, boot time, heat, power draw |
| Battery and BMS | Protected rechargeable pack with monitoring and safe charging | Peak current, energy density, cell safety, thermal runaway protection |
| Power distribution | Separate protected rails for propulsion, compute and peripherals | EMI, voltage sag, fusing, isolation and transient loads |
| Sensors | IMU, barometer, range/depth, cameras and proximity sensing as justified | Lighting, reflective surfaces, blind spots, calibration and latency |
| Face and lighting | Circular display, eyes/expressions and status lighting | Visibility, brightness, power, heat, distraction |
| Audio | Microphone array, speaker and acoustic isolation | Propeller noise, echo cancellation, privacy indicator |
| Docking | Guided landing geometry, charge contacts and alignment sensing | Contact reliability, tolerance, safe power sequencing |
| Thermal system | Temperature sensing, heat paths and controlled airflow | Heat sources, duct interaction, dust, sensor and battery limits |

## 3. Requirements to quantify

Before buying hardware, establish:
- target all-up mass and maximum dimensions;
- required hover thrust and control margin;
- desired indoor test duration and energy reserve;
- battery voltage, peak current and safe discharge envelope;
- acoustic target and acceptable vibration;
- compute, camera and display power budgets;
- allowable surface temperatures and ambient operating range;
- charging time, connector safety and docking tolerance;
- ingress protection and maintainability goals.

## 4. Candidate technology families

Research, do not prematurely select: ESP32-class microcontrollers for peripheral control; a dedicated flight controller for flight-critical control; a companion computer for AI and perception; cameras and depth/range sensors; protected battery-management electronics; and a certified/appropriately rated charging supply. A phone may be useful for early voice/UI experiments but must not be assumed suitable for flight-critical control.

## 5. Safety requirements

Propulsion must be physically guarded during any eventual ground test. Bench tests require secure mounting, exclusion zones, remote power isolation and a documented test procedure. Battery charging requires chemistry-appropriate protection, temperature monitoring and a non-combustible controlled location. No exposed rotating propulsion test is authorised by this document.

## 6. Evidence gate

A component may be recommended only after a comparison records datasheet evidence, mass, dimensions, cost, availability in South Africa, interface compatibility, safety certification where relevant and reasons for selection. This document does not authorise purchases.
