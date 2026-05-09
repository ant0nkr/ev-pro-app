# BYD EV Pro — Free vs Subscription

The BYD EV Pro ecosystem has a simple commercial model:

- **Free** — the head unit app on the BYD DiLink. Everything that runs locally
  on the car. No cloud features. No account, no email, no login.
- **Subscription** — single paid tier. Adds the Telegram bot, the Home
  Assistant integration, the companion phone app and push notifications. There
  is no Lite/Pro split — it is one subscription that unlocks every cloud
  feature.
- **T-Box** — an *optional hardware add-on*, purchased separately. Brings
  24/7 always-on internet to the car, a dedicated GPS, keyless proximity
  unlock, and remote start with the car fully off. T-Box features require an
  active subscription.

> [!NOTE]
> Previous releases used four tiers (Free / TG-HA / Lite / Pro). Those are
> consolidated into **Free** and **Subscription**, with **T-Box** as an
> optional hardware purchase on top of Subscription.

A 14-day free trial of the Subscription is available — activate it from the
**About** tab in the app. No payment is required for the trial period.

---

## What you get with each

### Free — the car app on the DiLink

Everything that runs locally on the head unit. Nothing leaves the car unless
you explicitly export a diagnostic bundle.

- Live dashboard (SOC, power, range, temperatures, cells, motors)
- Charging session tracking
- Trip history
- Climate control with auto-restore
- Voice assistant (offline, bilingual)
- Quick actions floating overlay
- Automation engine
- On-vehicle Sentry mode (records to local storage)
- Diagnostic export

### Subscription — adds the cloud layer

Everything in Free, plus:

- **Companion phone app** — live dashboard, remote control, trip history,
  Sentry clip review, live camera streaming. Pairs once via QR.
- **Telegram bot** — status reports, photos, videos, command relay.
- **Home Assistant integration** — push live sensors and GPS into HA via
  webhook (HACS component included).
- **Push notifications** — charging events, gun connection, alerts.
- **Wi-Fi / 4G / Bluetooth keep-alive** — re-enables connectivity after
  ignition off.
- **Sentry push alerts** — get notified when a clip is recorded *(in
  development)*.

> [!NOTE]
> Without a T-Box, the cloud channel uses the head unit's own Wi-Fi. For 24/7
> monitoring while parked, a **USB Wi-Fi dongle** in the car (paired with a
> portable 4G router or your phone's hotspot) is recommended. Vehicle control
> commands only work while the car is on — for example, after using the
> factory key fob with remote start. Monitoring continues to work as long as
> the head unit has Wi-Fi.

### Subscription + T-Box — full remote control, anytime

Everything in Subscription, plus:

- **24/7 reachability** — T-Box has its own 4G connection, so the car is
  always reachable, no Wi-Fi dongle needed.
- **Dedicated GPS** — accurate location, parking history.
- **Keyless proximity unlock** — walk-up unlock and walk-away lock from the
  phone, with RTT anti-relay protection.
- **Remote start** — start the car from anywhere, even when fully off.
- **Remote climate / lock / windows** — control commands work even with the
  car fully shut off.

---

## Security

All tiers use the same high security standards. There are no compromises.

- **AES-256-GCM encryption** of every payload between devices.
- **HMAC-SHA256** authentication on every message.
- **Biometric confirmation** of sensitive commands in the companion app
  (Face ID / Touch ID / Android Biometric) — Subscription.
- **One-time QR pairing** — the secret is never transmitted in plaintext.
- **Per-vehicle and per-phone keys.** Compromising one device does not
  affect the others.
- **RTT anti-relay protection** for proximity unlock — instant ping-pong
  challenges block attacks where an attacker amplifies the BLE signal between
  phone and car — T-Box.
- **Local secret storage** in Android Keystore and iOS Keychain.
- **No server-held passwords** — all keys are generated on user devices.

---

## Feature comparison

Legend:
- **Yes** — feature available
- **TG** — available via the Telegram bot
- **Yes\*** — requires an active Wi-Fi connection on the head unit (dongle).
  Control commands additionally require the car to be started (for example,
  via the factory key fob with remote start)
- **—** — not available

### On-vehicle features

(All of these run locally on the BYD DiLink head unit)

| # | Feature | Free | Subscription | + T-Box |
|---|---------|:----:|:------------:|:-------:|
| 1 | Dashboard (SOC, power, range) | Yes | Yes | Yes |
| 2 | Battery temperature, SOH | Yes | Yes | Yes |
| 3 | Tire pressure (TPMS) | Yes | Yes | Yes |
| 4 | 12V auxiliary battery voltage | Yes | Yes | Yes |
| 5 | Odometer, average consumption | Yes | Yes | Yes |
| 6 | Cell voltages and delta | Yes | Yes | Yes |
| 7 | Charging state and live power | Yes | Yes | Yes |
| 8 | On-vehicle climate control | Yes | Yes | Yes |
| 9 | Automatic charging session tracking | Yes | Yes | Yes |
| 10 | Trip history (local) | Yes | Yes | Yes |
| 11 | Auto-restore climate on ignition | Yes | Yes | Yes |
| 12 | Voice assistant | Yes | Yes | Yes |
| 13 | On-vehicle automation rules | Yes | Yes | Yes |
| 14 | Quick Actions floating panel | Yes | Yes | Yes |
| 15 | Cameras (local snapshot/video on car) | Yes | Yes | Yes |
| 16 | Local alarm (door/hood monitoring) | Yes | Yes | Yes |
| 17 | OTA app updates | Yes | Yes | Yes |
| 18 | Diagnostic bundle export | Yes | Yes | Yes |

### Cloud integrations

| # | Feature | Free | Subscription | + T-Box |
|---|---------|:----:|:------------:|:-------:|
| 19 | Telegram bot (status, photos, commands) | — | Yes | Yes |
| 20 | Home Assistant integration (HACS) | — | Yes | Yes |
| 21 | Wi-Fi / 4G / Bluetooth keep-alive | — | Yes | Yes |
| 22 | Telegram alerts (charging, trips) | — | Yes | Yes |
| 23 | Charging-gun connection alert | — | Yes | Yes |

### Companion app — monitoring

| # | Feature | Free | Subscription | + T-Box |
|---|---------|:----:|:------------:|:-------:|
| 24 | Car on/off status | — | Yes\* | Yes |
| 25 | Door open/close status | — | Yes\* | Yes |
| 26 | Window and sunroof status | — | Yes\* | Yes |
| 27 | Lock state | — | Yes\* | Yes |
| 28 | Trunk and hood state | — | Yes\* | Yes |
| 29 | SOC in the app | — | Yes\* | Yes |
| 30 | Range in the app | — | Yes\* | Yes |
| 31 | Tire pressure in the app | — | Yes\* | Yes |
| 32 | Battery voltages / temperatures in the app | — | Yes\* | Yes |
| 33 | Vehicle location (GPS) | — | Yes\* | Yes (24/7) |

### Companion app — control

| # | Feature | Free | Subscription | + T-Box |
|---|---------|:----:|:------------:|:-------:|
| 34 | Lock / unlock doors | — | Yes\* | Yes |
| 35 | Open / close trunk | — | Yes\* | Yes |
| 36 | Close windows | — | Yes\* | Yes |
| 37 | Window ventilation | — | Yes\* | Yes |
| 38 | A/C on/off | — | Yes\* | Yes |
| 39 | Climate target temperature | — | Yes\* | Yes |
| 40 | Seat heat / ventilation | — | Yes\* | Yes |
| 41 | Steering wheel heat | — | Yes\* | Yes |
| 42 | Front / rear defrost | — | Yes\* | Yes |
| 43 | Biometric command confirmation | — | Yes | Yes |
| 44 | Remote start | — | — | Yes |

### Cameras (from phone)

| # | Feature | Free | Subscription | + T-Box |
|---|---------|:----:|:------------:|:-------:|
| 45 | Cabin camera snapshot | — | Yes\* | Yes |
| 46 | Dashcam snapshot / video | — | Yes\* | Yes |
| 47 | Live camera streaming to phone | — | Yes\* | Yes |
| 48 | Sentry mode (motion detection on car) | Yes | Yes | Yes |
| 49 | Sentry push alerts *(in development)* | — | Yes\* | Yes |

### Security (T-Box only)

| # | Feature | Free | Subscription | + T-Box |
|---|---------|:----:|:------------:|:-------:|
| 50 | Proximity keyless unlock | — | — | Yes |
| 51 | RTT anti-relay protection | — | — | Yes |
| 52 | Auto-arm alarm on leaving | — | — | Yes |

### Notifications

| # | Feature | Free | Subscription | + T-Box |
|---|---------|:----:|:------------:|:-------:|
| 53 | "Charging complete" | — | Yes\* | Yes |
| 54 | Low 12V battery | — | Yes\* | Yes |
| 55 | Phone push notifications | — | Yes\* | Yes |
| 56 | Telegram alerts | — | Yes | Yes |

### History and statistics

| # | Feature | Free | Subscription | + T-Box |
|---|---------|:----:|:------------:|:-------:|
| 57 | Trip history (local on car) | Yes | Yes | Yes |
| 58 | Trip history sync to phone | — | Yes\* | Yes |
| 59 | Statistics (mileage, energy, efficiency) | Yes | Yes | Yes |
| 60 | Parking history | — | — | Yes |

---

**Notes:**

- **Yes\*** means the feature requires an active Wi-Fi connection on the
  head unit. Without a T-Box, a **USB Wi-Fi dongle** is recommended for 24/7
  connectivity (paired with a portable 4G router or your phone's hotspot).
  With a T-Box, the module brings its own connection, so a dongle is not
  required.
- **Without T-Box, control commands work only while the car is started.**
  Locks, climate, windows, trunk, and other control actions go through the
  DiLink head unit, which forwards them to the vehicle ECU. While the car is
  shut off, the ECU does not accept commands. The car must first be started
  — for example with the factory key fob's remote start. Monitoring (SOC,
  temperatures, GPS, door status, etc.) keeps working with the car off, as
  long as the head unit has Wi-Fi.
- **With T-Box this limitation is gone:** the T-Box has its own key-fob
  relay, so the phone can start the car even when it is fully shut off.
- **TG** means the feature is available via the Telegram bot. The user
  interacts with the bot in Telegram rather than through a separate app.
- The built-in DiLink 4G modem currently does not work reliably — Wi-Fi is
  required for remote connectivity without a T-Box.
- Encryption, biometric checks, and anti-relay mechanisms work with the same
  level of security in all configurations.

The T-Box hardware module adds:

- its own independent connection (no Wi-Fi dongle needed),
- a dedicated GPS receiver for accurate positioning,
- proximity-based keyless access with relay-attack protection (RTT),
- reliable 24/7 push notifications,
- remote start.

T-Box features require an active subscription.
