# Safety, Privacy and Regulations

**Status:** Preliminary safety policy. This is not legal advice or an aviation approval.

## 1. Core safety policy

Patrick must not be designed or tested on the assumption that autonomous flight near people, roads, buildings or public spaces is automatically permissible. Flight is prohibited until the exact aircraft category, operation, location and approvals have been reviewed with the South African Civil Aviation Authority (SACAA) and any other relevant authority.

## 2. South African aviation research

SACAA's UAS information states that Part 101 applies to specified commercial, corporate, non-profit and private operations, while certain model and toy aircraft and other categories are treated separately. Its current guidance describes registration, approval and operating requirements that vary by operation type. The SACAA page also sets out restrictions and guidance relating to visual line of sight, airspace, aerodromes, people, property permission, altitude and operating conditions.

The exact classification of Patrick is unresolved. Its autonomy, mass, impact energy, operating purpose, indoor/outdoor use and proposed operating area may affect the applicable rules. Do not assume that an autonomous system is automatically exempt or that indoor testing has no other legal or safety obligations. Obtain written clarification from SACAA before any outdoor flight or any operation whose classification is unclear.

Official starting points:
- SACAA UAS information: https://www.caa.co.za/industry-information/uas/
- SACAA airworthiness and UAS Letter of Approval information: https://www.caa.co.za/industry-information/airworthiness/
- SACAA flight operations and Part 101 material: https://www.caa.co.za/industry-information/flight-operations/

The official guidance currently describes restrictions including avoiding operation close to people and property without permission, restrictions near aerodromes and controlled/restricted/prohibited airspace, and requirements that depend on the type of operation. These summaries are not a substitute for reading the current Civil Aviation Regulations, Part 101, associated technical standards and SACAA approvals for the specific operation.

## 3. Physical and electrical hazards

Maintain a hazard register covering propulsion contact, impact, unexpected arming, battery damage/thermal runaway, charging faults, electrical shock, fire, hot surfaces, structural failure, vibration, noise, loss of control and falling objects. Use independent power isolation, appropriate fusing, guarded moving parts, battery protection and thermal cut-outs. Never bypass safety devices to complete a demonstration.

## 4. Flight-specific safeguards

Require preflight checks, validated operating limits, geofencing where appropriate, reliable state estimation, communication-loss behaviour, low-energy reserve, sensor-fault handling, manual override and a tested emergency stop. Define safe behaviour for each failure mode. A return-to-home function must be energy-aware and obstacle-aware.

## 5. Privacy and security

Use data minimisation, local processing where practical, clear recording indicators, physical microphone mute, access controls and retention limits. Do not record or transmit private spaces, conversations or bystanders without lawful authority and appropriate notice/consent. Secure cameras, microphones, logs, Wi-Fi, MQTT and update channels. Store credentials outside source control.

## 6. Smart-home safety

Treat mains electricity, heaters, kettles, locks and water-related devices as safety-critical integrations. Use certified or appropriately rated components, enclosure, isolation, fusing and hardware interlocks. Preserve manual control and manufacturer protections. Require confirmation for high-impact actions.

## 7. Incident management

Define stop-work criteria, incident reporting, battery/fire response, lost-robot response, data breach handling and post-test inspection. Record near misses as well as failures. No test proceeds without a written procedure and responsible supervisor.

## 8. Review cadence

Re-check SACAA rules and local requirements before each new operating category, location or major design change. This document is a research baseline, not a permission to fly.
