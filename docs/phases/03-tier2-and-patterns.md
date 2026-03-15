# Phase 3: Tier 2 (ADB App) and Pattern Reasoning (Months 6-8)

## Goal

Build the non-root app variant and add temporal pattern intelligence to both tiers.

## Tasks

### Tier 2 variant
- Implement Accessibility Service for screen content capture (with event throttling, node recycling)
- Implement NotificationListenerService (same as Tier 1)
- Build ADB setup script (cross-platform: bash + PowerShell) that installs APK and grants permissions
- Test on unrooted Samsung and Pixel — validate service persistence, document OEM-specific battery whitelist steps
- Handle the child-can-disable-Accessibility-Service issue: detect when disabled, notify guardian

### Pattern reasoning layer (applies to both tiers)
- Extend SQLite schema for contact-level interaction tracking (contact_id, message_count, time_distribution, topic_summary)
- Implement rolling conversation summarisation (chunked summaries within 4,096 token context window)
- Build temporal pattern detector: flag conversations where multiple weak signals accumulate (unknown adult + late night + secrecy + location questions)
- Implement threat escalation scoring: numeric score that compounds over days/weeks
- Implement contact reputation system: unknown contacts start neutral, score adjusts based on interaction patterns
- Add FTS5 indexing for keyword-based pattern matching as a fast first-pass filter
- Add sqlite-vec for semantic similarity queries
- Build alert generation: when escalation score crosses threshold, generate structured alert with full reasoning chain

### Model work
- Fine-tune pattern reasoner on labelled conversation sequences
- Evaluate whether FunctionGemma variant or lightweight LSTM is better for sequence classification

## Deliverable

Two installation paths (Magisk module for rooted devices, ADB-installed app for unrooted devices) both capable of detecting grooming and scam patterns that emerge over days or weeks, with reasoning summaries explaining why patterns are concerning.

## Stack

Kotlin, Accessibility Service, SQLite + FTS5, sqlite-vec, LiteRT-LM
