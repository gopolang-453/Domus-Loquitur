# Architectural Decisions and Assumptions

This file records current project-level decisions. Proposed decisions are not proof of technical feasibility.

## D-001 — Documentation-first stage
**Status:** Accepted  
**Decision:** The current work is limited to vision, requirements, research, repository organisation and roadmap. No software, firmware, electronics or mechanical implementation is authorised.  
**Reason:** Establish feasibility, safety boundaries and interfaces before spending money or building hardware.

## D-002 — Patrick is the product/assistant name
**Status:** Accepted for this documentation baseline  
**Decision:** Use “Patrick” as the working name throughout project documentation.  
**Reason:** This is the name specified in the current project brief. Revisit only if the owner requests a change.

## D-003 — Integrated ecosystem
**Status:** Accepted  
**Decision:** Treat AI, voice, robotics, flight, docking and smart-home automation as one system with modular services and hardware interfaces.  
**Reason:** Preserve a coherent user experience without tightly coupling subsystems.

## D-004 — Separate AI reasoning from flight control
**Status:** Accepted  
**Decision:** Conversational AI must not directly control propulsion. A dedicated flight controller and safety supervisor own real-time control and interlocks.  
**Reason:** Language models are probabilistic and unsuitable for deterministic safety-critical control.

## D-005 — Central lift plus directional thrust is a hypothesis
**Status:** Open pending research  
**Decision:** Retain the user's preferred concept as the lead concept to investigate, not as the selected or proven architecture.  
**Reason:** Control authority, efficiency, stability, duct losses, mass and thermal effects are not yet demonstrated.

## D-006 — Local-first smart-home integration
**Status:** Proposed  
**Decision:** Evaluate Home Assistant and MQTT as primary integration candidates.  
**Reason:** They offer modular device integration and local operation, but security and device support must be verified.

## D-007 — No component purchasing before requirements
**Status:** Accepted  
**Decision:** Do not select expensive components until mass, power, interface, safety and availability comparisons are documented.  
**Reason:** Early purchasing can lock the design into incompatible constraints.

## D-008 — South African regulatory review is a design dependency
**Status:** Accepted  
**Decision:** Obtain operation-specific SACAA guidance before flight testing or outdoor operations.  
**Reason:** Vehicle classification and operating approvals are unresolved.

## D-009 — Human approval for consequential actions
**Status:** Accepted  
**Decision:** Require explicit authorisation for physical missions and high-risk home-device actions.  
**Reason:** Prevent unintended travel, privacy violations, injury, property damage and unsafe appliance operation.

## D-010 — Thermal management is independent of flight safety
**Status:** Accepted  
**Decision:** No cooling arrangement may compromise propulsion, airflow, stability or emergency performance.  
**Reason:** Flight safety takes precedence over electronics cooling.

## Change process

Add a decision ID, date, status, context, options considered, decision, rationale, consequences and evidence. Do not silently rewrite accepted decisions; supersede them with a new entry.


## D-011 — Solar generation remains an open feasibility option
**Status:** Open pending quantitative analysis  
**Date:** 2026-12-23  
**Decision:** Investigate lightweight onboard photovoltaic cells and a separate solar-powered docking station. Do not select either arrangement or assume a flight-endurance benefit until realistic energy yield, installed mass, conversion losses, seasonal conditions and safety are quantified.  
**Reason:** Solar generation may supplement Patrick's energy supply, but airborne PV competes with propulsion mass and usable surface area. A stationary dock may support a larger array without adding mass to the aircraft.  
**Consequences:** Compare no-solar, onboard-PV, solar-dock and hybrid configurations. Preserve the required flight-battery reserve in every case. See [Solar Power Research](SOLAR_POWER_RESEARCH.md).
