# Research and Open Questions

**Status:** Active question register. Items are deliberately unresolved.

## A. Five highest-priority research areas

1. **Propulsion architecture and control authority:** Can a spherical body with central lift and additional directional thrust achieve stable six-degree-of-freedom control at a feasible mass, power and noise level?
2. **Mass, energy and endurance:** What all-up mass, battery capacity, peak current, hover power and safe reserve are realistic after accounting for shell, guards, sensors, compute and payload?
3. **South African regulatory classification:** How will SACAA classify this autonomous vehicle and each proposed operation, including indoor testing, private outdoor use and any mission involving public locations?
4. **Human safety and failure handling:** What guarding, impact limits, emergency stop, redundant sensing, geofencing, lost-link and battery-failure measures are necessary?
5. **Thermal and airflow integration:** Can electronics be cooled without disturbing lift or control, and is a separate cooling path required?

## B. Propulsion and aerodynamics

- What is the preferred propulsion topology: central ducted fan, multiple ducts, distributed lift, or another configuration?
- How do duct geometry, inlet/outlet area, grilles and shell curvature affect thrust and efficiency?
- What actuator arrangement provides yaw, pitch, roll and translation without unacceptable complexity?
- What are the stability implications of a spherical outer shape and moving internal masses?
- What noise and vibration levels are acceptable indoors?
- What happens after partial actuator failure?

## C. Power and thermal

- What battery chemistry and pack configuration meet peak current and safety needs?
- What is the energy reserve policy for return and landing?
- How will battery state-of-health and temperature be monitored?
- Can propulsion airflow be shared with electronics cooling without compromising flight?
- Which components need independent heatsinks or cooling paths?
- Can lightweight flexible or segmented photovoltaic cells provide a net energy benefit when their mass, mounting, MPPT electronics, shading and charging losses are included?
- Would a solar-powered docking station deliver more useful daily energy than PV carried by the aircraft?
- What realistic solar energy yield is available at the intended South African location and across seasons?

## D. Perception and autonomy

- Which sensors work reliably in glass-heavy, low-texture and low-light homes?
- How will localisation recover after occlusion or drift?
- What obstacle clearance and stopping distance are needed?
- How should the system behave around pets, children and moving people?
- What is the safe response to GNSS loss, camera failure or conflicting sensors?

## E. Smart-home and AI

- Which Home Assistant integrations support fully local control?
- What MQTT topic and permission model is appropriate?
- Which speech systems perform well with South African accents and household noise?
- What functions must work offline?
- What user data should be retained, for how long and where?
- Which actions require confirmation or multi-factor authorisation?

## F. Docking and service

- What landing geometry and visual/infrared markers are robust?
- How will charging contacts be protected from debris, moisture and misalignment?
- How can docking failure leave the vehicle in a safe state?
- What modules should be replaceable without dismantling the full sphere?
- Can the docking station incorporate stationary PV, and what storage, charge-control and grid-backup arrangement is appropriate?

## G. Legal, ethical and operational

- What written SACAA guidance is needed for the proposed autonomous aircraft?
- Which municipal, property, privacy, radio-frequency and electrical requirements apply?
- How will consent and recording notices work during missions?
- What are the rules for operating near roads, shops, people and neighbouring properties?
- What mission types should be permanently disallowed?

## H. Evidence standard

Every research answer should record the question, source, date accessed, assumptions, uncertainty, test method and resulting decision. Distinguish manufacturer claims, independent measurements, simulations and verified test results. Do not convert a promising concept into a design decision without evidence.

See [Solar Power Research](SOLAR_POWER_RESEARCH.md) for the dedicated PV feasibility study.