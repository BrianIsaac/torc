# Phase 2: Magisk Module Packaging and Physical Device (Months 4-5)

## Goal

Package Torc-Agent as a Magisk module and validate on a physical Pixel device.

## Tasks

### Magisk module structure
```
torc-agent/
├── META-INF/
│   └── com/google/android/
│       ├── update-binary
│       └── updater-script
├── module.prop              # module metadata
├── service.sh               # starts torc-inference daemon at boot
├── system/
│   ├── priv-app/
│   │   └── TorcAgent/
│   │       └── TorcAgent.apk
│   ├── etc/
│   │   └── permissions/
│   │       └── privapp-permissions-torc.xml
│   └── bin/
│       └── torc-inference    # native LiteRT-LM inference daemon
└── torc-model/
    └── functiongemma-270m.litertlm
```

### Module packaging
- Write `service.sh` to start the inference daemon with appropriate `nohup` and logging
- Write `privapp-permissions-torc.xml` granting `READ_SMS`, `READ_CALL_LOG`, `READ_PHONE_STATE`, `PACKAGE_USAGE_STATS`

### Physical device testing
- Build and test on a rooted Pixel (7/7a/8):
  - Install Magisk, flash Torc-Agent module, reboot
  - Verify priv-app is running with correct permissions
  - Verify inference daemon starts at boot and responds
  - Test full observation + classification pipeline with real SMS and notifications
- Benchmark inference latency on physical hardware (target: <500ms per classification)
- Benchmark battery impact over 24-hour period (target: <5% drain)

### Fine-tuning pipeline
- Set up HuggingFace environment with Unsloth for LoRA fine-tuning (on a separate GPU workstation)
- Collect and prepare initial training dataset from public grooming/toxicity corpora
- First fine-tuning run on threat classification task
- Export fine-tuned model to LiteRT format, swap into Magisk module, test

## Deliverable

A flashable Magisk module ZIP that installs Torc-Agent as a privileged system app on any rooted Pixel, with a fine-tuned threat classifier running on-device.

## Stack

Magisk module format, Kotlin, LiteRT-LM, HuggingFace Transformers, Unsloth
