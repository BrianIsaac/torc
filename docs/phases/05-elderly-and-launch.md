# Phase 5: Elderly Mode and Open Source Launch (Months 12-14)

## Goal

Extend protection to elderly users with appropriate UX, and launch the project publicly.

## Tasks

### Elderly co-pilot mode
- Design elderly co-pilot mode: the user activates it themselves, maintaining autonomy and dignity
- Fine-tune threat classifier variant for financial scam patterns (urgency + wire transfer + impersonation + authority claims)
- Implement call transcript analysis (using Android's speech-to-text API for call audio where permitted by jurisdiction)
- Build simplified elderly UI: large text, clear alerts, one-tap "Is this a scam?" button
- Implement consent-based family sharing: elderly user chooses what summaries to share with family members

### Open source launch
- Clean up codebase, ensure consistent documentation
- Write comprehensive README with vision, architecture, and quickstart guide
- Write CONTRIBUTING.md with contribution guidelines
- Write SAFETY.md (finalised version) with ethics principles, responsible disclosure process, and explicitly stating who should NOT use this project
- Publish fine-tuning scripts, dataset preparation guides, and model evaluation benchmarks
- Set up CI/CD for automated builds
- Choose licence (AGPL-3.0 recommended — ensures forks remain open source, critical for a surveillance-adjacent tool)

### Distribution
- Publish Magisk module ZIP and APK on GitHub Releases
- Submit Tier 2 APK to F-Droid for distribution
- Community outreach: AI safety researchers, child protection organisations, open source communities, XDA community

## Deliverable

A publicly launched open source project with dual protection profiles (child + elderly), two installation tiers (Magisk module + ADB app), comprehensive documentation, and reproducible fine-tuning pipeline.

## Stack

Full stack from prior phases + Android Speech-to-Text API, F-Droid build pipeline, GitHub Releases
