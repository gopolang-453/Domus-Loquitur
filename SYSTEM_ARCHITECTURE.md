# System Architecture

**Status:** Proposed logical architecture; interfaces and hardware remain unselected.

## 1. Architectural view

Patrick should be organised into safety-separated layers:

1. **User interaction:** microphone, wake-word handling, speech recognition, display/face, speaker and manual controls.
2. **Conversation and intent:** language model or dialogue manager converts requests into structured intents; it does not directly drive motors or relays.
3. **Policy and authorisation:** identity, permissions, safety rules, confirmation gates, rate limits and audit log.
4. **Task and mission orchestration:** decomposes an approved request into bounded steps, checks prerequisites, monitors progress and reports outcomes.
5. **Domain services:** smart-home adapter, navigation service, perception service, flight supervisor, docking service and telemetry.
6. **Real-time control:** dedicated flight controller and hardware interlocks handle stabilisation, motor outputs, arming and emergency states independently of cloud AI.
7. **Hardware:** propulsion, battery management, sensors, compute, display, lighting, charging contacts and connected appliances.

## 2. Trust boundaries

The conversational AI is not a flight controller. It may request a high-level action such as “go to waypoint A”; a validated mission supervisor decides whether the request is allowed. The flight controller owns fast control loops and must remain safe if the companion computer, network or language model fails.

Smart-home commands must pass through an allow-listed device registry and policy engine. High-impact loads (heating, kettles, locks, cooking equipment or mains-powered custom appliances) require device-specific interlocks and, where appropriate, explicit confirmation. A voice transcript alone is not sufficient proof of authority for sensitive actions.

## 3. Data and communication paths

- Internal real-time flight link: a documented, bounded interface between companion computer and flight controller.
- Local device messaging: MQTT is a candidate for telemetry and smart-home events, protected by authentication, ACLs and network segmentation.
- Home Assistant: candidate integration layer for supported household entities and automations.
- External services: accessed through a controlled internet gateway; external results are labelled with source and timestamp.
- Observability: structured logs, health status, battery/thermal telemetry, mission events and safety-trigger records.

All interfaces should define message schema, units, timestamp source, freshness limits, error behaviour, authentication and versioning.

## 4. Operating modes

Proposed states: OFF, CHARGING, IDLE, LISTENING, CONVERSING, HOME_CONTROL, MISSION_PLANNING, MISSION_APPROVED, PREFLIGHT_CHECK, ARMED, FLIGHT, RETURNING, DOCKING, FAULT and EMERGENCY. Transitions must be explicit and guarded. A software restart or lost network must never silently arm propulsion.

## 5. Deployment concept

Prefer local-first operation for safety-critical and home-control functions. Internet access may support research, weather and remote AI services, but flight stabilisation, emergency stop, geofence enforcement and battery protection must not depend on internet availability.

## 6. Open architecture decisions

- Single-board computer versus phone-based companion compute.
- Flight controller and supported firmware ecosystem.
- Local versus remote speech and language models.
- MQTT broker location and Home Assistant deployment.
- Sensor suite and synchronisation strategy.
- Data retention, user profiles and access control.
- Whether flight and home automation share a process, host or isolated services.

No component is selected by this document.
