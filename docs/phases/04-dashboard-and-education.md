# Phase 4: Guardian Dashboard and Educational Layer (Months 9-11)

## Goal

Provide guardians with actionable intelligence and children with educational guidance.

## Tasks

### Guardian companion app (installs on parent's phone)
- Local pairing with child's device (Bluetooth/Wi-Fi Direct — no cloud server)
- Weekly digest generation: "Nothing concerning this week" or structured threat summary with reasoning
- Guided conversation starters: when a threat is flagged, suggest how the parent can discuss it with their child
- Alert priority system: "worth a conversation" vs "immediate attention needed"
- Guardian notification channel with configurable urgency levels
- False positive feedback loop: guardian marks incorrect alerts, fed back into model calibration

### Child-facing UI (on the monitored device)
- "Agent is active" settings indicator — visible, non-dismissible (Tier 1: system-level, cannot be hidden; Tier 2: persistent notification)
- Subtle, non-intrusive educational nudge notifications
- Implement educational explainer: age-appropriate messages explaining why a detected pattern is concerning

### Validation
- User testing with families — iterate on tone, frequency, and helpfulness of alerts and educational messages
- Write SAFETY.md with ethics commitments, data handling policy, and responsible use guidelines

## Deliverable

A complete two-sided product: guardians receive weekly intelligence digests with reasoning summaries and conversation guides. Children see the agent is active and receive gentle educational nudges when concerning patterns are detected.

## Stack

Kotlin, Jetpack Compose (dashboard UI), Android Notification API, Bluetooth/Wi-Fi Direct for local pairing
