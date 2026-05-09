# BYD EV Pro — Overview

BYD EV Pro is an Android application designed to run directly on BYD DiLink in-car head units. It provides real-time EV diagnostics, climate control, voice assistant, and programmable automation — without any external hardware. No OBD adapter, no Bluetooth dongle, no paired smartphone required. The app communicates directly with the vehicle's built-in systems.

For a friendly, top-to-bottom tour of the whole ecosystem (car app, phone companion app, optional T-Box, cloud), start with [How It Works](00-how-it-works.md).

> [!NOTE]
> ADB (Android Debug Bridge) access is required for the app to function. The app uses ADB to communicate with vehicle systems directly on the head unit.

---

## What's new in v2.0

- **Companion phone app** with one-QR pairing — see [Companion App](17-companion-app.md).
- **Sentry Mode** — motion detection and event clips while parked, with AI filters and pre-event buffer. See [Sentry Mode](18-sentry-mode.md).
- **Live Camera** — direct car-to-phone video streaming with sub-second latency. See [Live Camera](19-live-camera.md).
- **In-app updates** — release notes, download progress, and one-tap install from inside the app. *(Temporarily disabled until the first fully stable v2.x release; install the latest APK manually for now.)*
- **More reliable remote control** with per-command result feedback (loading / success / error states).
- **Better trip, charging, parking and energy tracking** including parking discharge accounting and improved trip survival across app restarts.
- **Custom vehicle name**, more dashboard metrics, vent-only climate mode where supported, half-open windows / sunshade actions.
- **Telegram bot** improvements: QR registration, structured status reports, panorama photo command, deduplication.
- **Russian** localization in addition to English and Ukrainian.

---

## Features

### On the car

- **Dashboard** — Real-time battery state-of-charge, power flow, estimated range, voltage, current, motor temperatures, cell voltage spread, and gear position.
- **Climate Control** — Full HVAC control: AC on/off, target temperature, vent-only mode (where supported), seat heating and ventilation (driver and passenger), steering wheel heat, front and rear window defrost.
- **Charging Session Tracking** — Automatic detection and logging of every charge event with start/end SOC, energy added (kWh), duration, and average charging speed.
- **Trip History** — Per-session trip records: distance, energy consumed, efficiency (kWh/100 km), and session duration. Survives app restarts mid-drive.
- **Parking energy accounting** — Tracks discharge while parked, with periodic snapshots so the data survives quickboot.
- **Climate auto-restore** — Restores cabin temperature, seats, defrost on ignition based on your last preferences.
- **Automation Engine** — IF/THEN rule system triggered on vehicle state transitions (OFF / ACC / READY). Supports per-action delays and optional auto-revert after a configurable duration.
- **Voice Assistant** — Bilingual (English/Ukrainian) voice commands using VOSK offline speech recognition with wake-word activation or push-to-talk. See [Voice Assistant](08-voice-assistant.md).
- **Quick Actions Floating Overlay** — Always-on-top draggable pill that expands into a button grid for A/C, wheel heat, defrost, and seat controls — accessible from any screen. See [Quick Actions](09-quick-actions.md).
- **Cameras** — On-vehicle snapshot and short video recording, plus the source for Sentry Mode and Live Camera.
- **Custom vehicle name** — Personalize how your car appears in the app and in notifications.
- **In-app updates** — Release notes, download progress, install button right inside the app. *(Temporarily disabled until the first fully stable v2.x release.)*
- **Debug Control Panel** — Developer tool for verifying that vehicle commands reach the car. Useful for diagnosing controls that don't seem to work. See [Diagnostics](11-diagnostics.md).
- **Diagnostic Export and Reporting** — One-tap export of a full diagnostic bundle and Telegram-based bug reporting.

### From your phone (Lite / Pro)

- **Companion App** — Live dashboard, remote control, trip history, paired with one QR scan. See [Companion App](17-companion-app.md).
- **Phone Key (Pro)** — Walk-up keyless unlock, walk-away lock, with anti-relay protection.
- **Remote start (Pro)** — Start the car from anywhere, even when fully off.
- **Sentry Mode** — Recorded event clips while parked, reviewed and downloaded from the phone. See [Sentry Mode](18-sentry-mode.md).
- **Live Camera** — Direct car-to-phone live video. See [Live Camera](19-live-camera.md).

### Cloud integrations

- **Telegram Bot** — Remote vehicle status reports, battery details, camera snapshots, and diagnostic log uploads. See [Telegram](14-telegram.md).
- **Home Assistant Integration** — Push real-time vehicle telemetry to Home Assistant via webhook. HACS custom component with sensors and GPS tracking. See [Home Assistant](15-home-assistant.md).

---

## Languages

The app is fully bilingual: **English** and **Ukrainian**. Language selection is available in Settings and persists across sessions. Voice assistant commands are also bilingual.

---

## What This App Is Not

| This app does NOT... | Why |
|---|---|
| Use an OBD-II / ELM327 adapter | Not needed — the app communicates directly with the vehicle via the head unit |
| Use Bluetooth | No BLE pairing or scanning is involved |
| Run on iOS or desktop | Android-only; designed for BYD DiLink head units |
| Run on a paired phone | The app runs on the head unit itself |
| Require a cloud account | No account, no login, no mandatory internet connection (except for Telegram and Home Assistant) |

---

## Supported Vehicles

The app is developed and tested on the **BYD Song Plus EV 2025** (Ocean series, DiLink 5.0). It is expected to be compatible with other BYD vehicles running DiLink 3.0 through 6.0. See [Compatibility](12-compatibility.md) for the full list of supported models.

| Field | Value |
|---|---|
| Primary test vehicle | BYD Song Plus EV 2025 |
| Series | Ocean |
| Default battery capacity | 87.4 kWh (user-configurable) |

---

## Documentation and Releases

Documentation and APK releases are published on GitHub:

**[github.com/ant0nkr/ev-pro-app](https://github.com/ant0nkr/ev-pro-app)**

- **[Documentation (EN)](https://github.com/ant0nkr/ev-pro-app/tree/main/documentation/en)** | **[Documentation (UA)](https://github.com/ant0nkr/ev-pro-app/tree/main/documentation/ua)**
- **[Releases and Release Notes](https://github.com/ant0nkr/ev-pro-app/releases)**

Documentation is updated alongside new releases to reflect the latest functionality.

---

## See Also

- [How It Works](00-how-it-works.md) — architecture diagram and new-user FAQ
- [Installation](02-installation.md)
- [Compatibility](12-compatibility.md)
- [Free / TG-HA / Lite / Pro — tier comparison](16-light-vs-pro.md)
- [Companion App](17-companion-app.md)
- [Sentry Mode](18-sentry-mode.md)
- [Live Camera](19-live-camera.md)
- [Telegram](14-telegram.md)
- [Home Assistant](15-home-assistant.md)
