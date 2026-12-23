# Flight System: Propulsion, Control, Navigation and Docking

**Status:** Feasibility study only. No build instructions or flight authorisation.

## 1. Concept under investigation

The preferred concept is a central lifting system with additional directional thrust-control mechanisms inside a spherical enclosure. This is an unvalidated architecture. The project must compare it with conventional multirotor layouts, ducted-fan arrangements and other distributed-thrust configurations before committing.

## 2. Engineering feasibility questions

A sphere does not inherently generate lift. The propulsion system must accelerate sufficient air downward to support the complete vehicle mass, with additional control margin for manoeuvres and disturbances. Ducts, grilles, curved flow paths and internal structures can reduce efficiency and introduce flow separation, recirculation, vibration and acoustic penalties.

A central lift source may provide vertical force but does not automatically provide roll, pitch, yaw or horizontal translation control. Directional actuators need enough authority, response speed and redundancy to control all relevant degrees of freedom. The location of thrust lines relative to the centre of mass and centre of gravity is fundamental.

The enclosure also creates a trade-off between protecting people from moving parts and allowing efficient airflow. A smooth exterior may conceal openings, but openings still need sufficient area and safe geometry.

## 3. Required analytical work

Before hardware selection:
- create a mass and inertia estimate with uncertainty bounds;
- estimate hover thrust and power using multiple independent methods;
- compare ducted and open-propeller efficiency at the intended scale;
- model actuator placement and control authority in six degrees of freedom;
- estimate battery energy, peak current and reserve requirements;
- assess acoustic noise, vibration, structural loads and thermal rejection;
- conduct computational fluid dynamics only after geometry and boundary assumptions are credible;
- plan restrained, instrumented experiments only after a formal hazard review.

Calculations must state assumptions and distinguish ideal estimates from measured performance.

## 4. Flight-control hierarchy

A dedicated flight controller should run deterministic stabilisation and actuator control. A higher-level mission computer may send bounded setpoints or waypoints. It must not bypass arming checks, geofences, speed/altitude limits, battery limits or emergency logic.

Required independent safety functions include manual disarm/kill, loss-of-link response, low-energy response, sensor-fault response, actuator-fault response, geofence enforcement and controlled termination/landing strategy. A “return home” command is not always safe if the home point is obstructed, inaccessible or outside remaining energy.

## 5. Navigation

Indoor navigation may require visual-inertial odometry, depth/range sensing, mapping and localisation. Outdoor navigation may add GNSS and environmental constraints. Each method has failure modes: low light, glass, textureless walls, moving people, reflective surfaces, magnetic interference, GNSS multipath and sensor occlusion.

Obstacle avoidance must include stopping distance, vehicle momentum, latency and uncertainty, not just object detection. Unknown space should be treated conservatively.

## 6. Docking

Docking is a separate robotics problem involving station detection, relative pose estimation, alignment, low-speed approach, contact detection, charge interlocks and verification. Charging must remain disabled until the vehicle is landed, stable and correctly aligned.

## 7. Thermal airflow

Propulsion airflow must never be treated as a guaranteed electronics cooling system. Cooling needs a separate thermal model, temperature sensors and independent over-temperature protection. Any duct sharing must be shown not to reduce lift, destabilise the vehicle, ingest debris or expose hot components. Flight safety takes priority over cooling.

## 8. Gate before any flight prototype

Require a documented architecture comparison, hazard analysis, regulatory review, mass/power budget, simulation evidence, bench-test plan, independent emergency stop and controlled test area. No autonomous flight near people or public spaces is assumed permissible.
