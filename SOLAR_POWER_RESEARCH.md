# Solar Power Feasibility Research

**Status:** Open research topic  
**Added:** 2026-12-23  
**Implementation status:** Research only. No panel, controller, battery, charger or mounting system has been selected or purchased.

## 1. Research question

Can lightweight photovoltaic (PV) cells or flexible solar panels contribute useful energy to Patrick without making the aircraft too heavy, increasing drag, obstructing propulsion airflow, creating unsafe electrical conditions or compromising the spherical appearance?

The idea is retained for investigation. It is not yet a design decision and must not be treated as proof that Patrick can fly continuously or remain airborne all day.

## 2. Two separate solar concepts must be evaluated

### A. PV integrated onto Patrick

Investigate lightweight flexible or segmented PV cells mounted on suitable exterior surfaces.

Assess:
- usable PV surface area after allowing for the face display, cameras, vents, propeller inlets/outlets, guards, seams and service access;
- cell and encapsulation mass in g, including adhesive, flexible substrate, protective coating, wiring and mounting;
- rated power under standard test conditions versus realistic outdoor and indoor output;
- effects of curvature, orientation, self-shadowing, body rotation, propeller guards and partial shading;
- conversion efficiency, MPPT/controller mass and losses;
- heat absorption, cell temperature, durability, impact resistance and repairability;
- electrical integration, isolation, fusing, reverse-current protection and battery-charge compatibility;
- whether the PV system can safely charge the flight battery while the aircraft is operating.

Do not use the sphere's entire theoretical surface area as usable PV area. Calculate realistic coverage from a proposed layout and CAD geometry.

### B. Solar-powered docking station

Evaluate a stationary solar panel or larger PV array connected to Patrick's docking/charging station. This may offer substantially more collection area without adding airborne mass or changing the aircraft's centre of gravity.

Assess:
- available stationary panel area and orientation;
- local solar resource and seasonal variation at the intended installation site;
- PV module, mounting, charge controller, stationary storage (if needed), charger and enclosure mass/cost;
- safe charging interlocks, battery temperature monitoring and charge termination;
- whether grid power remains necessary as backup;
- daily energy harvested versus Patrick's expected daily energy use and charging losses.

Compare a PV-equipped dock against PV mounted directly on Patrick and a hybrid arrangement.

## 3. Required quantitative analysis

For each candidate PV option, report:
1. Active PV area (m²), rated power (Wp), module efficiency and total installed mass (g).
2. Expected output under clearly stated irradiance, temperature, orientation and shading assumptions.
3. Daily energy harvested (Wh/day) for representative conditions and seasons.
4. MPPT/controller and wiring losses, battery charging efficiency and usable energy delivered to the battery.
5. Added airborne mass and the resulting increase in hover power and propulsion/battery requirements.
6. Net energy benefit after accounting for the additional mass and all conversion losses.
7. Impact on centre of gravity, surface temperature, airflow, drag, noise and maintenance.
8. South African supplier availability, datasheets, cost and evidence quality.

Use measured or sourced PV specifications. Clearly distinguish standard-test-condition ratings from predicted real-world performance. Include sensitivity analysis rather than presenting a single optimistic number.

## 4. Essential comparison

Compare at least:
- no solar;
- lightweight PV on Patrick only;
- PV at the docking station only;
- PV on Patrick plus PV at the docking station.

The primary metric is not panel wattage. It is the net useful energy delivered per day and whether that energy changes Patrick's practical operating or charging schedule after all mass and conversion penalties are included.

## 5. Engineering constraints and safety

- Solar is supplemental energy, not a replacement for a properly sized flight battery or landing reserve.
- Flight-critical power must remain stable through cloud, shade, orientation changes and PV output fluctuations.
- PV must never be connected directly to cells without a compatible, protected charging architecture.
- The battery-management system, charger and any MPPT controller must be compatible with the selected battery chemistry and pack configuration.
- PV placement must not obstruct propulsion airflow, sensor fields of view, cooling paths, guards or emergency access.
- No solar energy assumption may be used to reduce the mandatory safe-return and landing reserve.
- Indoor illumination must not be assumed to provide meaningful charging power without measurements.

## 6. Evidence and decision gate

Before accepting solar as part of the design, produce:
- a dimensioned PV placement concept;
- a mass and electrical integration budget;
- sourced datasheets and South African availability/cost evidence;
- realistic energy-yield calculations for the intended location and use;
- comparison against the added aircraft mass and hover-energy penalty;
- a documented safety review.

**Current position:** Keep lightweight onboard PV as an option, but investigate a solar-powered docking station as a separate and potentially more effective route. No performance benefit is claimed until the calculations support it.

## 7. Revisit note

Reopen this topic during the next project review, approximately one month after 2026-12-23. Review new evidence before changing the architecture or selecting components.
