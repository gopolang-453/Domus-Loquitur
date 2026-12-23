# Smart-Home Automation

**Status:** Proposed integration plan.

## 1. Goal

Patrick should act as a permission-aware coordinator for connected household devices. Device integrations should remain modular so appliances can be developed or replaced independently.

## 2. Candidate architecture

Investigate Home Assistant as the home automation hub and MQTT as a lightweight messaging protocol for custom ESP32-based devices. A device adapter should translate a common Patrick capability into each device's native protocol. Patrick should not need appliance-specific logic embedded in its conversational layer.

## 3. Device categories

- Lighting and dimmers.
- Curtains and blinds.
- Speakers and music playback.
- Air conditioning and thermostats.
- Humidifiers and fragrance diffusers.
- Smart kettles and other custom appliances.
- Sensors for temperature, humidity, occupancy and energy use.

Each device needs a capability profile, status feedback, supported commands, safe operating limits and a manual override.

## 4. Safety and permissions

Treat mains voltage, heating elements, water, motors, locks and unattended appliances as higher-risk categories. Use appropriately rated hardware, electrical enclosures, fusing, isolation, thermal cut-outs and independent safety interlocks. Voice or AI software must not defeat manufacturer safety controls. A kettle, heater, cooker or similar device should not be activated when its physical state or safe operating conditions are unknown.

Require explicit approval for actions that could create fire, flood, injury, security or significant energy risks. Provide local manual control and a clear emergency isolation method.

## 5. Environmental scenes

Scenes such as “relaxing evening” should be user-configurable bundles of device settings, for example dimmed purple lighting, curtains closed, selected music, preferred fragrance and a chosen temperature range. They are automation presets, not diagnoses or assumptions about a person's emotional state. Each scene should show the intended changes and allow cancellation.

## 6. Interoperability and reliability

Define device identity, unique credentials, topic naming, message schema, command expiry, acknowledgement, state freshness and offline behaviour. Separate guest, household and administrator permissions. Never expose a broker or device dashboard directly to the public internet without a properly reviewed secure access design.

## 7. Initial research questions

Which Home Assistant deployment is practical? Which devices support local control? How should MQTT credentials and certificates be provisioned? Which appliance classes require physical interlocks? How should Patrick handle conflicting commands, stale state and manual overrides?
