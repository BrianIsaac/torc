# Installation

Torc-Agent is an **add-on that installs on top of an existing Android OS**, not a custom ROM. Users choose between two installation tiers based on their technical comfort and the level of access they want.

## Tier 1: Magisk Module (Full System Access)

For technical users or parents comfortable with rooting a device. Torc-Agent installs as a Magisk module that overlays onto the existing OS without modifying the system partition.

### What the module contains

- Privileged app APK installed to `/system/priv-app/TorcAgent/`
- Permissions XML at `/system/etc/permissions/privapp-permissions-torc.xml`
- Native inference daemon (LiteRT-LM + FunctionGemma 270M) at `/system/bin/torc-inference`
- Init RC script that starts the inference daemon at boot via `service.sh`
- FunctionGemma model file (~300MB)

### What this gives the agent

- Direct SMS/MMS database reads (signature-level `READ_SMS` permission)
- Direct call log access (`READ_CALL_LOG`, `READ_PHONE_STATE`)
- System-level notification listener (registered via `config_defaultListenerAccessPackages`)
- App usage stats (`PACKAGE_USAGE_STATS`)
- Survives battery optimisation (priv-app + Magisk service persistence)
- Immune to Google Play policy restrictions

### Onboarding flow

```
1. Parent unlocks bootloader on kid's Pixel (fastboot flashing unlock)
2. Installs Magisk (patch boot image, flash via fastboot)
3. Opens Magisk app -> Modules -> Install from Storage -> selects torc-agent.zip
4. Reboots
5. Opens Torc-Agent companion app -> sets up guardian pairing + notification preferences
```

### Compatible devices

Any device with an unlockable bootloader. Pixel is the primary target. Samsung international/unlocked models work but Knox trips (Samsung Pay disabled).

---

## Tier 2: ADB-Installed App (Elevated App Access)

For non-technical parents. No root required. A one-time USB connection to a computer grants elevated permissions that persist after disconnecting.

### What gets installed

- Standard APK with Accessibility Service, NotificationListenerService, and UsageStatsProvider
- ADB setup tool (cross-platform script) grants permissions the user cannot grant through the Settings UI

### Setup tool

```bash
adb install torc-agent.apk
adb shell pm grant com.torc.agent android.permission.READ_SMS
adb shell pm grant com.torc.agent android.permission.READ_CALL_LOG
adb shell pm grant com.torc.agent android.permission.READ_CONTACTS
adb shell pm grant com.torc.agent android.permission.PACKAGE_USAGE_STATS
adb shell appops set com.torc.agent android.app:op_system_alert_window allow
# User must manually enable Accessibility Service + Notification Listener in Settings
```

### What this gives the agent

- SMS/call log reading (via ADB-granted permissions)
- Notification content (NotificationListenerService — user enables in Settings)
- Screen content from apps (Accessibility Service — user enables in Settings)
- App usage stats (via ADB-granted permission)

### What it loses vs Tier 1

- Vulnerable to battery optimisation kills (requires user whitelist on Samsung/Xiaomi)
- Accessibility Service can be disabled by the child in Settings
- Cannot intercept intents at framework level
- Subject to Google Play Accessibility Service policy if distributed via Play Store (sideload avoids this)

### Compatible devices

Any Android phone. Works on Samsung with Knox intact. No bootloader unlock needed.

---

## Tier Comparison

| Capability | Tier 1 (Magisk) | Tier 2 (ADB App) |
|-----------|-----------------|-------------------|
| SMS/MMS reading | Direct DB access | ADB-granted permission |
| Call log | Direct DB access | ADB-granted permission |
| Notifications | System-level listener | User-enabled NotificationListener |
| Screen content | N/A (reads data directly) | Accessibility Service |
| App usage | System-level | ADB-granted permission |
| Battery persistence | Immune (priv-app) | Requires user whitelist per OEM |
| Child can disable | No (system app) | Yes (can toggle Accessibility Service) |
| Requires root | Yes | No |
| Samsung compatible | Yes (Knox trips) | Yes (Knox intact) |
| Setup complexity | High (bootloader + Magisk) | Medium (one-time USB + ADB) |
