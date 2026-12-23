# Patrick — Project Vision

**Status:** Concept and feasibility research  
**Document type:** Vision baseline  
**Implementation status:** Not started; this repository is documentation-only.

## 1. Purpose

Patrick is envisioned as an integrated AI-powered flying companion and smart-home automation system. Its long-term form is a spherical mobile robot with an expressive digital face, enclosed propulsion, onboard sensing, natural voice interaction and authorised access to connected home systems.

Patrick is one ecosystem, not a collection of unrelated demonstrations. A common software platform should coordinate conversation, identity, permissions, mission planning, navigation, flight safety, device control, telemetry and reporting. Hardware modules may evolve independently behind stable interfaces.

## 2. Product principles

1. **Safety before autonomy:** every physical action must be bounded by verified operating limits, a human-authorised mission and fail-safe behaviour.
2. **Human authority:** Patrick may recommend and prepare actions, but sensitive, risky, costly or externally consequential actions require explicit approval.
3. **Modularity:** sensors, flight controller, companion computer, voice stack and home devices communicate through documented interfaces.
4. **Honest capability:** distinguish a demonstrated capability from a prototype, a simulation, a hypothesis or a future aspiration.
5. **Privacy by design:** minimise collection, process locally where practical, protect stored data and provide clear controls.
6. **Graceful degradation:** loss of internet must not disable essential local safety functions.
7. **Repairability and upgradeability:** favour replaceable modules and documented wiring/interfaces over tightly coupled construction.

## 3. Intended experience

A person should be able to speak naturally to Patrick, receive a clear response and ask it to perform permitted tasks. Examples include playing music, setting a room scene, checking weather, reporting device status, or planning a nearby information-gathering mission.

A mission such as checking whether a nearby shop is open must begin with online research. Physical travel is a separate, optional step requiring user authorisation, a lawful route, suitable weather, adequate energy reserve, permitted airspace, reliable communications and a safe return plan. Patrick must not trespass, enter buildings, approach people intrusively, record private spaces without authority, or represent an online inference as physical verification.

## 4. Physical concept

The preferred concept is a smooth sphere with a circular display face, animated eyes, integrated lighting, rechargeable power, concealed propulsion and a docking station. A central lift source plus directional thrust control is a **design hypothesis**, not a validated aircraft architecture.

A spherical shell creates difficult trade-offs: airflow obstruction, mass, drag, heat rejection, acoustic noise, access for maintenance, sensor visibility, centre-of-gravity placement and safe interaction with people. A visually spherical enclosure may need internal structural frames, guarded ducts, compliant exterior features and carefully placed sensor apertures.

## 5. Capability boundaries

The system's operating envelope must be derived from measured thrust, mass, power draw, battery ageing, thermal limits, wind tolerance, sensor performance, communications and legal constraints. No unlimited range, all-weather capability, safe flight near people, or reliable autonomous outdoor operation is assumed.

Initial research should treat indoor tethered or restrained testing, simulation and non-flying bench experiments as separate risk-controlled activities. Free flight is not an early milestone.

## 6. Success criteria

The project advances only when each phase has:
- written requirements and measurable acceptance criteria;
- a hazard analysis and mitigations appropriate to the phase;
- reproducible test procedures and recorded results;
- a documented decision to proceed, revise or stop;
- a rollback path and clear owner approval.

A successful first release of this repository is a coherent, traceable blueprint—not a working robot.
