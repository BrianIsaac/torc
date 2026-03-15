# Solution

## Torc-Agent — An On-Device Reasoning Safety Layer

Torc-Agent is a persistent, intelligent agent that observes a user's digital environment, detects patterns of harm through contextual reasoning, and responds with a combination of alerts to guardians and educational guidance to the protected user.

It is not a parental control app. It is a reasoning layer that understands context, explains its findings, and treats protection as education rather than surveillance.

## Core Principles

1. **Privacy by architecture** — All data stays on-device. No cloud. No telemetry. The code is open source and auditable.
2. **Transparency** — The protected user knows the agent is active. It appears in Settings. There is no hidden surveillance.
3. **Education over enforcement** — When harm is detected, the agent explains why to the user in age-appropriate language, creating a teaching moment rather than a silent block.
4. **Precision over recall** — False positives destroy family trust. The system is calibrated to flag only high-confidence threats, with reasoning summaries that let guardians make informed decisions.
5. **Consent-respecting design** — The elderly mode is a co-pilot the user activates, not something imposed on them.

## Architecture

```
+------------------------------------------------------------------+
|                        TORC-AGENT                                |
|                                                                  |
|  Tier 1: Magisk priv-app          Tier 2: ADB-installed app     |
|  (system-level access)            (elevated app-level access)    |
|                                                                  |
|  +--------------------+    +-------------------------------+     |
|  |  Observation Layer  |    |    Inference Engine           |     |
|  |                    |    |                               |     |
|  |  Tier 1:           |    |  FunctionGemma 270M           |     |
|  |  - SMS/MMS DB      |    |  (fine-tuned, via LiteRT-LM) |     |
|  |  - NotificationMgr |--->|                               |     |
|  |  - Call log DB      |    |  Threat classifier           |     |
|  |  Tier 2:           |    |  Context reasoner             |     |
|  |  - AccessibilitySvc |    |  Educational explainer       |     |
|  |  - NotificationLsnr |    |                               |     |
|  +--------------------+    +---------------+---------------+     |
|                                            |                     |
|  +--------------------+    +---------------v---------------+     |
|  | Agent Orchestration |    |    Memory & Pattern Layer     |     |
|  |                    |    |                               |     |
|  |  Koog / custom     |    |  SQLite + FTS5               |     |
|  |  Kotlin loop       |<-->|  - Event log                 |     |
|  |  - Tool dispatch   |    |  - Contact patterns          |     |
|  |  - Alert routing   |    |  - Temporal escalation       |     |
|  |  - State machine   |    |  - Threat scoring            |     |
|  +--------------------+    +-------------------------------+     |
|                                            |                     |
|  +--------------------+    +---------------v---------------+     |
|  |  Child-Facing UI   |    |    Guardian Dashboard         |     |
|  |                    |    |  (companion app on parent's   |     |
|  |  Gentle nudges     |    |   phone, paired locally)      |     |
|  |  Educational tips  |    |  Weekly digest               |     |
|  |  "Agent is active" |    |  Reasoning summaries         |     |
|  +--------------------+    +-------------------------------+     |
+------------------------------------------------------------------+
```

## Development & Experimentation Path

Development uses lightweight environments — no full AOSP build required.

| Stage | Environment | Disk | Purpose |
|-------|------------|------|---------|
| **1. Emulator prototype** | Android Studio AVD with `-writable-system` or Cuttlefish with pre-built images from `ci.android.com` | ~5-15GB | Develop the priv-app, test system-level permissions, iterate on inference pipeline. `adb root` + `adb remount` gives writable `/system`. |
| **2. Physical prototype** | Google Pixel (7/7a/8) with Magisk | ~1GB (module) | Validate real-world performance: inference latency, battery impact, service persistence. Package as Magisk module. |
| **3. Tier 2 variant** | Any Android phone (no root) | ~500MB (APK + model) | Build and test the ADB-installed app variant. Validate on Samsung + Pixel. |

> **Why Pixel for Tier 1 development?** Officially unlockable bootloader, well-documented Magisk installation, and the widest community support for system-level work. Samsung works but Knox trips — acceptable for end users who choose it, but Pixel is the smoother dev experience.
