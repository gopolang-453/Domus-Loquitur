# AI, Voice and Conversational Interaction

**Status:** Proposed research direction.

## 1. User experience

Patrick should support natural spoken requests such as “Patrick, play music”, “close the curtains”, “check the weather” and “return to your charging station”. It should communicate clearly, disclose uncertainty and give concise progress and completion reports.

## 2. Audio pipeline

Investigate wake-word detection, voice activity detection, noise suppression, echo cancellation, speech recognition, dialogue/intent processing and text-to-speech. The spherical body and propulsion noise make microphone placement and acoustic testing important. Provide a visible or audible recording indicator and a physical mute control.

## 3. AI responsibilities and limits

AI may interpret requests, explain information, propose plans and summarise results. Deterministic services must validate all actions. The model must not directly issue motor, heater, kettle, lock or other actuator signals. Tool access should be allow-listed, permission-scoped, logged and constrained by schemas.

## 4. Memory

Separate short-lived conversation context, user-approved preferences, device state, mission history and long-term knowledge. Provide user controls to inspect, correct and delete stored information. Do not infer sensitive personal attributes or retain audio by default. Define retention periods and local/remote storage boundaries before implementation.

## 5. Online research and physical missions

For a request to check a shop's opening status, Patrick should first query reliable online sources and report the source and timestamp. If physical observation is requested, it must separately verify authorisation, route, distance, airspace, weather, battery reserve, communication and privacy constraints. It must not enter private premises or record people or property without lawful authority. If any precondition fails, explain the limitation and offer a non-flight alternative.

## 6. Model selection criteria

Compare local and hosted models for language support, latency, cost, privacy, reliability, tool-calling constraints, offline operation and hardware load. Compare speech engines for South African accents, background noise and language coverage. Avoid selecting a model based solely on benchmark scores.

## 7. Evaluation

Build a test corpus of authorised commands, ambiguous requests, noisy speech, spoofing attempts, prompt injection, conflicting instructions and high-risk actions. Measure transcription error, intent accuracy, false wake-ups, unsafe action rejection, response latency and user correction rate. Safety-policy tests must pass independently of conversational quality.
