# Problem Statement

## The Digital Danger Gap

Children and elderly users face three categories of digital harm that existing tools fail to address:

1. **Online grooming** — Predatory adults who build trust with children over weeks through messaging apps, using patterns of secrecy, isolation, and escalating intimacy that keyword filters cannot detect.

2. **Extreme content exposure** — Algorithmic feeds (TikTok, YouTube Shorts, Instagram Reels) that surface violent, self-harm, or sexually explicit content to minors. The content is visual and contextual — no keyword to match.

3. **Financial scams targeting the elderly** — Voice cloning, impersonation calls, urgency-based wire transfer fraud, and romance scams that exploit trust and cognitive decline.

## Why Existing Solutions Fail

| Solution | What It Does | Critical Gap |
|----------|-------------|--------------|
| **Chirp** | Kernel-level OS filter, works inside encrypted apps | Requires purchasing a Chirp-enabled phone via carrier deal. Not sideloadable. |
| **Google Scam Detection** | On-device Gemini Nano call analysis | Pixel-only. Calls only. No message/screen monitoring. |
| **Phonely CallGuard** | AI keyword monitoring on calls with human response | Landline/call only. No screen, message, or app monitoring. |
| **Bark** | App-layer message scanning | Cannot see inside encrypted apps. Rule-based, no contextual reasoning. Trivially bypassed. |
| **Google Family Link** | App blocking, screen time limits | No content analysis. No threat detection. Blunt control, not intelligence. |
| **KidSafe (OSS)** | Accessibility Service app blocking | Rule-based. No AI. No content understanding. |

## The Unsolved Problem

No existing solution — commercial or open source — provides all of these simultaneously:

- **Installs on top of existing Android** — an add-on module, not a separate ROM the user must flash
- **Multimodal** — analyses text, screen content, and conversation patterns together
- **Contextual reasoning** — understands intent and escalation, not just keywords
- **Fully on-device** — all data stays local, no cloud dependency
- **Educational** — teaches the child why something is dangerous, not just blocks it
- **Dual-profile** — protects both children and elderly with appropriate UX for each
- **Open source** — auditable code for a product that reads sensitive data
