# Development Roadmap

**Status:** Sequence proposal; dates intentionally omitted.

The roadmap is dependency-driven. Each phase ends with a documented review and a proceed/revise/stop decision. Passing a phase does not automatically authorise the next.

## Phase 1 — Research, requirements and feasibility
Define use cases, operating boundaries, mass and power budgets, safety goals, legal questions, interfaces and measurable acceptance criteria. Compare spherical propulsion concepts analytically. Evaluate onboard PV against a solar-powered docking station, including installed mass, realistic daily energy yield, seasonal variation and net energy benefit. **Exit:** reviewed requirements, hazard register and evidence-based feasibility report covering propulsion, battery and any proposed solar contribution.

## Phase 2 — AI assistant and voice interaction
Develop a non-flying software-only assistant prototype on existing computing equipment. Evaluate wake word, speech recognition, dialogue, text-to-speech, permissions and memory. **Dependency:** privacy and security design. **Exit:** reliable command interpretation and safe refusal/confirmation behaviour.

## Phase 3 — Smart-home integrations
Connect a limited set of low-risk devices through Home Assistant/MQTT. Test local operation, authentication, state verification and manual override. **Exit:** audited device-control tests and documented electrical safety boundaries.

## Phase 4 — Propulsion feasibility experiments
Only after architecture review, conduct non-flight analytical, simulation and safely restrained bench experiments. **Dependency:** mass budget, test rig design, guarding, emergency isolation and hazard review. Exit evidence should include measured thrust, power, vibration, temperature and noise. If solar remains a candidate, separately measure PV output and charging-system performance; do not infer flight endurance from panel ratings alone.

## Phase 5 — Flight stabilisation and directional control
Evaluate a dedicated flight controller and a safe test platform in a controlled environment. Validate sensor fusion, actuator authority, failsafes and emergency stop. **Exit:** repeatable, bounded control performance under approved test conditions.

## Phase 6 — Autonomous navigation and obstacle avoidance
Progress from simulation to controlled low-risk trials. Evaluate localisation, mapping, perception, stopping distance, uncertainty and lost-sensor behaviour. **Exit:** documented performance envelope and fail-safe behaviour.

## Phase 7 — Charging station and autonomous docking
Prototype station detection, alignment, contact verification and charging interlocks independently. Evaluate a stationary solar-powered charging option, including energy storage if needed, grid backup and safe charge control. **Exit:** repeated docking success without unsafe energisation or unstable contact.

## Phase 8 — Spherical body integration
Only after propulsion, control, thermal and sensing requirements are understood, integrate the enclosure, display, lighting, audio and internal modules. **Exit:** mass properties, airflow, thermal, acoustic and serviceability validation.

## Phase 9 — Full system integration and controlled testing
Integrate mission planning, permissions, flight, docking and home automation. Conduct staged testing with independent safety oversight and applicable approvals. **Exit:** complete evidence pack, operational limitations and go/no-go decision.

## Cross-phase work

Maintain requirements traceability, cybersecurity review, privacy review, cost estimates, supplier research, test logs and risk register continuously. Revisit earlier decisions when evidence changes. No phase has a promised completion date; cost and duration depend on feasibility results and regulatory obligations.

Solar is a candidate supplemental energy source only. It must not replace the flight battery, safe-return reserve or a properly rated charging system.