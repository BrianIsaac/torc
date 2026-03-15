# Torc-Agent

An open source, on-device AI agent that protects children and elderly users from digital harm — through intelligent monitoring, contextual reasoning, and educational guidance rather than blunt blocking.

## What is Torc-Agent?

Torc-Agent is a locally-hosted AI guardian that runs entirely on an Android device. It observes digital interactions — messages, notifications, app usage — and uses a fine-tuned on-device language model to detect patterns of harm such as online grooming, extreme content exposure, and financial scams.

It is not a parental control app. It is a reasoning layer that understands context, explains its findings, and treats protection as education rather than surveillance.

### Key differentiators

- **On-device AI reasoning** — Uses FunctionGemma 270M (fine-tuned) via LiteRT-LM for real-time threat classification. No cloud dependency. All data stays on the device.
- **Pattern detection over time** — Detects grooming and scam patterns that emerge over days or weeks, not just per-message keyword matching.
- **Educational, not just blocking** — When harm is detected, the agent explains why to the user in age-appropriate language, creating a teaching moment rather than a silent block.
- **Transparent by design** — The protected user always knows the agent is active. There is no stealth mode.
- **Two installation tiers** — Full system access via Magisk module (rooted devices) or elevated app access via ADB (any Android, no root).

## Installation

Torc-Agent installs on top of an existing Android OS as an add-on module.

### Tier 1: Magisk Module (Full System Access)

For technical users. Requires a rooted device (Pixel recommended).

```bash
# After installing Magisk on the device:
# Magisk app -> Modules -> Install from Storage -> torc-agent.zip
# Reboot
```

### Tier 2: ADB-Installed App (No Root)

For broader reach. Works on any Android phone including Samsung with Knox intact.

```bash
# One-time setup via USB connection:
./setup.sh  # Installs APK and grants elevated permissions via ADB
```

See [docs/installation.md](docs/installation.md) for detailed instructions.

## How It Works

```
Observed Event (SMS, notification, screen content)
        |
        v
FunctionGemma 270M (on-device, fine-tuned)
        |
        v
Threat Classification (safe / concerning / dangerous)
        |
        v
Pattern Memory (SQLite + FTS5 — tracks escalation over time)
        |
        v
Alert with Reasoning (to guardian) + Educational Nudge (to child)
```

The agent runs three fine-tuned model roles:
1. **Threat Classifier** — per-event classification of messages and content
2. **Pattern Reasoner** — temporal analysis detecting escalation across days/weeks
3. **Educational Explainer** — age-appropriate guidance explaining why something is concerning

## Documentation

| Document | Description |
|----------|-------------|
| [Problem Statement](docs/problem-statement.md) | The digital danger gap and why existing solutions fail |
| [Solution](docs/solution.md) | Architecture, core principles, and development path |
| [Installation](docs/installation.md) | Tier 1 (Magisk) and Tier 2 (ADB) installation guides |
| [Tech Stack](docs/tech-stack.md) | Full technology choices with rationale |
| [Fine-Tuning](docs/fine-tuning.md) | Model fine-tuning strategy and tooling |
| [Ethics](docs/ethics.md) | Ethics commitments hardcoded as architecture |
| [Success Metrics](docs/success-metrics.md) | How we measure whether this works |

### Implementation Phases

| Phase | Description | Timeline |
|-------|-------------|----------|
| [Phase 1](docs/phases/01-emulator-prototype.md) | Emulator prototype and core agent | Months 1-3 |
| [Phase 2](docs/phases/02-magisk-module.md) | Magisk module packaging and physical device | Months 4-5 |
| [Phase 3](docs/phases/03-tier2-and-patterns.md) | Tier 2 app variant and pattern reasoning | Months 6-8 |
| [Phase 4](docs/phases/04-dashboard-and-education.md) | Guardian dashboard and educational layer | Months 9-11 |
| [Phase 5](docs/phases/05-elderly-and-launch.md) | Elderly mode and open source launch | Months 12-14 |

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Kotlin |
| On-device LLM | LiteRT-LM + FunctionGemma 270M |
| Agent orchestration | Koog (JetBrains) or hand-rolled Kotlin loop |
| Local storage | SQLite + FTS5, sqlite-vec |
| Fine-tuning | HuggingFace Transformers + Unsloth (LoRA) |
| Tier 1 delivery | Magisk module (systemless overlay) |
| Tier 2 delivery | Standard APK + ADB setup script |

## Ethics

Torc-Agent's ethics commitments are architectural decisions, not toggleable features:

- All data stays on-device. No cloud. No telemetry.
- The protected user always knows the agent is active. No stealth mode exists.
- Guardians see reasoning summaries, not raw message transcripts.
- No action is taken on a single signal — pattern convergence is required.
- The project explicitly states who should NOT use it.

See [docs/ethics.md](docs/ethics.md) for the full ethics framework.

## Status

This project is in early development (Phase 1). Contributions and feedback are welcome.

## Licence

This project is licensed under the Apache License 2.0 — see [LICENSE](LICENSE) for details.
