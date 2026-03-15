# Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Language** | Kotlin | Non-negotiable for Android system-level work and app development. First-class Android support. |
| **Tier 1 delivery** | Magisk module (ZIP) | Installs priv-app + native daemon + permissions XML as a systemless overlay. No ROM modification. |
| **Tier 2 delivery** | Standard APK + ADB setup script | Cross-platform setup tool grants elevated permissions via ADB. No root needed. |
| **Observation (Tier 1)** | Priv-app with signature-level permissions | Direct SMS/MMS DB, call log, system notification listener. Bypasses runtime permission prompts. |
| **Observation (Tier 2)** | Accessibility Service + NotificationListenerService | Reads screen content and notifications. ADB pre-grants SMS/call log permissions. |
| **On-device LLM** | LiteRT-LM + FunctionGemma 270M | ~300MB on device. ~142 tokens/sec decode on CPU (Pixel 7 Pro). No foreground restriction (unlike Gemini Nano via AICore). Fine-tunable for domain-specific threat detection. |
| **Agent orchestration** | Koog (JetBrains, Kotlin Multiplatform) or hand-rolled loop | Koog provides tool-calling DSL, state persistence, and observability. Hand-rolled loop (~300 lines) is the fallback if Koog's alpha API proves unstable. |
| **Local storage** | SQLite + FTS5 (bundled in Android) | Full-text search for keyword/pattern matching. No external dependencies. Room ORM for structured data. |
| **Semantic search** (Phase 3+) | sqlite-vec extension | Vector similarity for "content like this before" queries. Pre-compiled ARM64 .so available. |
| **Fine-tuning** | HuggingFace Transformers + Unsloth (LoRA) | Lightweight fine-tuning of FunctionGemma on grooming/scam datasets. Export to LiteRT format for on-device deployment. |
| **Development environment** | Android Studio AVD (writable-system) or Cuttlefish pre-built images | All development and iteration happens in emulator. ~5-15GB disk. No AOSP source checkout needed. |
| **Target devices** | Pixel 7/7a/8 (Tier 1 primary), any Android (Tier 2) | Pixel for Magisk module dev. Any phone for ADB app variant. |

## Key Technical Constraints

- **Magisk module size.** The FunctionGemma model is ~300MB. Magisk modules are flashed as ZIPs — large modules take longer to install but work fine. The model can alternatively be downloaded post-install to keep the module ZIP smaller.
- **Rooted device trade-offs (Tier 1).** Root trips Samsung Knox (Samsung Pay disabled). Google Play Integrity fails on rooted devices (some banking apps, Netflix affected). The kid's phone is rooted, which is itself a security surface — Magisk's Zygisk DenyList mitigates app detection but is an arms race.
- **Accessibility Service fragility (Tier 2).** The child can disable it in Settings. OEM battery optimisers kill it. Google Play policy (Jan 2026) restricts autonomous action via Accessibility Service — distribute via sideload or F-Droid, not Play Store.
- **FunctionGemma 270M context window is 4,096 tokens (CPU/GPU), 1,280 tokens (NPU).** Pattern reasoning over long conversation histories requires summarisation or chunking strategies.
- **Encrypted app content access.** Both tiers can read notification content as it arrives (WhatsApp notifications contain message text). Neither tier can decrypt stored message databases from end-to-end encrypted apps. Tier 2's Accessibility Service can additionally read on-screen text from any app. This is a fundamental limitation shared by all approaches except Chirp's kernel-level filter.
- **Service persistence varies by tier.** Tier 1 (priv-app via Magisk) is robust — survives battery optimisation and cannot be easily disabled. Tier 2 requires user whitelist on aggressive OEMs (Samsung OneUI, Xiaomi MIUI, Huawei EMUI) and the child can disable the Accessibility Service.
