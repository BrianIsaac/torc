# Phase 1: Emulator Prototype and Core Agent (Months 1-3)

## Goal

Build a working Torc-Agent prototype in an emulator that can observe device data and run on-device inference.

## Tasks

### Development environment setup
- Android Studio with AOSP system image (no Google Play) for AVD
- Alternatively: download Cuttlefish host tools + pre-built `userdebug` image from `ci.android.com` (~4GB)
- Launch emulator with `-writable-system`, confirm `adb root` and `adb remount` work

### Core agent app (Kotlin, targets priv-app installation)
- Implement SMS/MMS content provider reader
- Implement NotificationListenerService for notification capture
- Implement call log reader
- Implement UsageStatsManager for app usage tracking
- Build SQLite schema for raw event storage (timestamp, source, content, metadata)

### System integration
- Push APK to `/system/priv-app/` in emulator, grant privileged permissions via XML
- Validate observation pipeline: send test SMS, trigger notifications, verify events captured in SQLite

### Inference pipeline
- Integrate LiteRT-LM and bundle FunctionGemma 270M model
- Build inference pipeline: observed event -> prompt template -> model inference -> structured JSON output
- Define threat classification schema (safe / concerning / dangerous + category + confidence score)
- Implement coroutine-based inference dispatcher (off main thread with queue management)
- Test full loop: simulated SMS -> capture -> classify -> log result with threat assessment

## Deliverable

A working prototype running in emulator that captures SMS, notifications, call logs, and app usage, classifies content using FunctionGemma 270M, and logs structured threat assessments to SQLite.

## Stack

Kotlin, Android Studio AVD / Cuttlefish, LiteRT-LM, FunctionGemma 270M, SQLite, Room ORM
