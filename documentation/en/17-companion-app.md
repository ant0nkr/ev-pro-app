# Companion App

The BYD EV Pro Companion app runs on your Android or iOS phone. It pairs once
with the car app via a QR code on the car screen, then gives you a live
dashboard, remote control, trip history, camera streaming, and Sentry review —
from anywhere with internet.

> [!NOTE]
> The companion app is part of the **Subscription**. Adding the optional
> **T-Box** hardware module unlocks 24/7 reachability, GPS history, keyless
> proximity unlock, and remote start with the car fully off — its features
> require an active subscription. See [Free vs Subscription](16-tiers.md) for
> the side-by-side.

---

## Install

| Platform | Where |
|---|---|
| Android | APK from the [GitHub Releases](https://github.com/ant0nkr/ev-pro-app/releases) page (look for the `ev-pro-companion-*` asset) |
| iOS | TestFlight invite — request access from the developer |

Android: download the APK on your phone, tap to install, allow installation
from unknown sources if prompted. The app updates itself in future versions.

After install, open the app. The first screen offers two options: **Pair** (use
this once you have generated a pairing QR in the car app) or **Demo Mode**
(explore the app without a car).

---

## Pair the phone — once, via QR

Pairing happens once. After it is done the phone reconnects automatically.

1. **In the car app**, open **Settings > Companion app** and tap
   **Generate pairing QR**. A QR code appears on the car screen, valid for a
   few minutes.
2. **In the phone app**, tap **Pair**, point the camera at the car screen.
3. Confirm on the car screen ("Allow this phone to control the car?").
4. The phone connects and shows the dashboard within a few seconds.

> [!NOTE]
> The QR code carries a one-time secret. It is not transmitted in plaintext
> over any network. After pairing, both devices store their own keys locally
> and use them to encrypt every future message.

If the QR expires before you scan, just generate a new one.

### What if I have no T-Box?

Pairing works without a T-Box. The phone pairs directly with the car app over
the cloud. You get the full Subscription feature set, with the caveat that
remote control commands only work while the car is on or its head unit is
reachable on Wi-Fi. See [Free vs Subscription](16-tiers.md) for the
side-by-side of with vs. without T-Box.

### What if I have a T-Box?

Pairing with a T-Box is the same one-QR flow. Behind the scenes the T-Box also
receives a pairing key, which is what enables proximity keyless unlock and
remote start with the car off.

---

## What you see — the main screens

### Dashboard

Live snapshot of the car:

- Battery state of charge and estimated range
- Charging state and live charging power (when plugged in)
- Estimated time to full charge
- Cabin and outside temperature
- Locks, doors, windows, sunroof, trunk and hood status
- Last known location with timestamp
- Last seen time ("updated 12 minutes ago")

If the car is offline, the dashboard shows the last known values with the
timestamp. Nothing goes blank or "unavailable" — the data you saw last time is
still there.

### Quick actions

One-tap remote actions from anywhere:

- Lock and unlock
- Open / close the trunk
- Close the windows
- Window ventilation (slight crack)
- Remote start (requires T-Box)

Sensitive commands can be gated behind Face ID, Touch ID, or your phone's
biometric / passcode (configurable in Settings).

### Vehicle screen

Detailed external + internal view of the car:

- Door, window, sunroof and trunk states with per-side detail
- Climate target, fan level, mode (cool / heat / vent / off)
- Front and rear defrost
- Per-seat heat and ventilation (driver / passenger)
- Steering wheel heat
- Daytime running lights

Tap any element to control it. Loading and result feedback is shown inline so
you always know whether the command reached the car.

### Phone Key

This screen exists when you have a T-Box. It shows:

- Live connection status to the T-Box
- Distance estimate (based on Bluetooth signal strength)
- Auto-unlock and auto-lock toggles
- Sensitivity sliders (lock distance and unlock distance, separately)

When you walk up with the phone in your pocket, the T-Box detects it, the car
unlocks. When you walk away, the car locks itself again. The handshake uses an
RTT (round-trip-time) check that makes signal-relay attacks ineffective.

### Trip history

A list of past trips, parking sessions, and charging sessions, with summary
statistics by period (week, month, year). Each trip shows distance, energy,
average speed and efficiency. Each charging session shows energy, duration and
cost (if you set a price per kWh).

This view is also where you compare months, see total mileage, and review
parking parking energy losses.

### Live camera

A live view from the car's cameras to your phone. Available where the car
hardware supports it. See [Live Camera](19-live-camera.md) for the details and
which cars are confirmed.

### Sentry mode

Motion detection while parked, with short clips saved on the car. Reviewed,
played, downloaded and shared from the phone. See [Sentry Mode](18-sentry-mode.md).

### Settings

- Connection status (which path the phone is currently using)
- Subscription details (tier, expiry, manage)
- Notifications (which events you want pushed)
- Language (English, Ukrainian, Russian)
- Theme (light, dark, system)
- Diagnostics (anonymous opt-in, log upload, send report)
- Biometric protection (which actions require it)
- Unpair this phone

---

## Multi-car support

If you have more than one BYD with the ecosystem set up, you can pair the
companion app to each one. Switch between them from the top of the dashboard.
Each car has its own pairing key, its own subscription state, and its own
history.

---

## Demo mode

If you want to explore the app without a car or before you decide to commit,
tap **Demo Mode** on the launch screen. Everything is simulated — no commands
are sent, but the layout, screens and flows are exactly the same.

---

## Connection status — what the indicators mean

The dashboard shows a small connection chip. It tells you which path the phone
is using right now:

| Indicator | Meaning |
|---|---|
| Green dot, "Online" | Live connection to the car (instant updates) |
| Yellow dot, "Last seen N minutes ago" | Car is offline; you see cached state |
| Grey dot, "Reconnecting..." | Path is recovering after a network change |

With a T-Box, the path will most often be the T-Box. Without one, the path
is the car's head unit on Wi-Fi. The app picks the best available
automatically — you do not need to choose.

---

## In-app updates

Open **About** in the phone app. If a new version is available you see release
notes and a download button.

> [!NOTE]
> In-app updates are **temporarily disabled** in the car app until the first
> fully stable v2.x release. The phone app updates through your phone's normal
> store / TestFlight / APK channel.

---

## Background reliability — Android tips

Android aggressively kills background apps. For the companion app to keep
proximity unlock and push notifications working, give it permission to run in
the background:

- Battery: **Don't optimize** for BYD EV Pro Companion
- Auto-start: **Allowed**
- Background activity: **Allowed**

The app shows a one-time prompt walking you through these on first launch. If
you skipped it, re-enable from **Settings > Background reliability** in the
app.

---

## Troubleshooting

### Pairing QR did not scan

- Make sure the QR is fully visible on the car screen, not partly hidden.
- Try a different angle or move the phone slightly closer.
- Generate a fresh QR — the old one may have expired.

### "Last seen 2 hours ago" but the car is at home

- Check the car's Wi-Fi or T-Box internet — has it lost connectivity?
- Without a T-Box, this is normal: the head unit goes to sleep when the
  car is off. State refreshes when you next start the car.

### Remote command spinning, no result

- Without a T-Box: the car must be on for control commands. Monitoring
  works while parked, but locks/climate need the car awake.
- With T-Box: check Phone Key shows the T-Box online. If not, the T-Box may
  have lost its 4G connection — usually self-recovers within a minute.

### Push notifications not arriving

- Android: check **Background reliability** above.
- iOS: check Notification settings for the app are enabled.
- In the phone app, **Settings > Notifications**, confirm the events you care
  about are toggled on.

---

## See also

- [How It Works](00-how-it-works.md)
- [Free vs Subscription](16-tiers.md)
- [Sentry Mode](18-sentry-mode.md)
- [Live Camera](19-live-camera.md)
- [Compatibility](12-compatibility.md)
- [Troubleshooting](13-troubleshooting.md)
