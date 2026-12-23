# Software Architecture

**Status:** Proposed software direction; no software implementation authorised.

## 1. Design goals

The software should be modular, observable, testable and local-first. Separate conversational reasoning from deterministic control and safety enforcement. Define typed, versioned interfaces between services.

## 2. Candidate technologies

| Area | Candidate | Why investigate it | Caveat |
|---|---|---|---|
| Main application/services | Python | Broad AI, automation, vision and robotics ecosystem | Runtime latency and dependency management |
| Microcontroller firmware | C/C++ or ESP-IDF | Mature embedded support for ESP32 peripherals | Not a substitute for flight controller firmware |
| Home automation | Home Assistant | Device registry, scenes, integrations and user-facing controls | Must review integration security and reliability |
| Device messaging | MQTT | Lightweight publish/subscribe for telemetry and commands | Broker ACLs, TLS and topic design are essential |
| Robotics middleware | ROS 2 | Potential modular message, lifecycle and robotics tooling | Resource overhead and integration complexity |
| Flight control | Established flight-controller stack (research required) | Real-time attitude and motor control | Select only after airframe/propulsion analysis |
| Speech-to-text | Local and hosted engines to compare | Converts voice to text | Noise, language support, latency and privacy |
| Text-to-speech | Local and hosted engines to compare | Natural spoken feedback | Voice licensing, offline operation and latency |
| AI reasoning | Local model and hosted API options | Dialogue, planning and summarisation | Hallucinations, cost, privacy and tool misuse |
| Data | SQLite initially; other stores if justified | Local state and audit history | Define retention, backup and migration |

## 3. Service boundaries

Proposed services: identity and permissions; audio input/output; dialogue; intent parser; policy engine; task planner; mission supervisor; smart-home adapter; perception; navigation; flight supervisor interface; docking; telemetry; update manager and audit log.

Each service should expose narrow operations, validate input, enforce timeouts and return structured status. A model-generated response must never be interpreted as a raw actuator command.

## 4. Command lifecycle

1. Capture and transcribe the user's request.
2. Resolve the speaker and applicable permissions.
3. Convert the request to a typed intent.
4. Check policy, safety, device state and prerequisites.
5. Ask for confirmation where required.
6. Execute through a domain-specific adapter.
7. Verify the resulting state independently where possible.
8. Report success, partial completion or failure with evidence.

## 5. Security and reliability

Use unique device identities, least-privilege credentials, encrypted network links, signed updates where feasible, secrets outside source control, dependency pinning, backups and an audit trail. Do not expose MQTT, debug consoles or device control endpoints directly to the public internet. Define offline behaviour and safe defaults.

## 6. Quality strategy

Plan unit, integration, simulation, hardware-in-the-loop and acceptance tests. Include malformed input, stale telemetry, sensor disagreement, network loss, low battery, process crash, reboot and unauthorised speaker scenarios. Test safety policy separately from language-model quality.
