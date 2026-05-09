# How It Works

A plain-language tour of the BYD EV Pro ecosystem — what the parts are, how they
talk to each other, and what you actually need to use it. Read this first if you
are new to the project or you are trying to decide which tier fits you.

If you already know the basics and want a feature list, jump to
[Overview](01-overview.md). If you want a side-by-side of what is included in
Free vs Subscription (and what the optional T-Box adds), see
[Free vs Subscription](16-tiers.md).

---

## The big picture

BYD EV Pro is not a single app — it is a small ecosystem. You pick the parts
you actually need. At minimum you only need the **car app**. Everything else is
optional.

```
                  +---------------------------+
                  |                           |
                  |        Your phone         |
                  |    (Companion app)        |
                  |                           |
                  +-------------+-------------+
                                |
                                |  Internet (encrypted)
                                |
                  +-------------+-------------+
                  |                           |
                  |       Secure cloud        |
                  |     (relay servers)       |
                  |                           |
                  +------+--------------+-----+
                         |              |
                Internet |              |  Internet
                         |              |
       +-----------------+--+        +--+-----------------+
       |                    |        |                    |
       |   Car head unit    |        |       T-Box        |
       |   (BYD EV Pro)     |<--BLE--|  (small device     |
       |                    |        |   in the car)      |
       |   Talks to the     |        |                    |
       |   car directly     |        |   24/7 internet,   |
       |                    |        |   GPS, key-fob     |
       +--------------------+        +--------------------+
                |
                | Direct connection to the car
                |
       +--------+-----------+
       |   Your BYD car     |
       +--------------------+

         ( Optional ) <-------> Telegram bot, Home Assistant
```

**Read the diagram top to bottom.** Your phone talks to the cloud. The cloud
talks to your car (either to the car app on the screen, or to the T-Box). The
car app talks directly to the vehicle. The T-Box gives the car its own always-on
internet and GPS, even when the car is fully off.

---

## What each piece does

### The car head unit app — "BYD EV Pro"

Runs on the touch screen inside your BYD car. It is the heart of the system. It
reads live data from the car (battery, charging, doors, climate, motors, GPS),
controls climate and seats, records trips and charging sessions, runs the voice
assistant, and exposes everything you see on the screen.

**You always need this.** It is the only required component.

> Installs on BYD DiLink head units (3.0 through 6.0). See
> [Installation](02-installation.md) and [Compatibility](12-compatibility.md).

### The companion app — phone app

Runs on your Android or iOS phone. Pairs with the car app once via a QR code on
the car screen, then gives you a live dashboard, remote control, trip history,
camera streaming, and Sentry mode review — from anywhere with internet.

**Optional.** Skip it if you just want a better in-car experience.

> See [Companion App](17-companion-app.md). Pairing is one QR scan and is
> covered there.

### The T-Box — small device installed in the car

A small box that plugs into the car's **OBD port** through a dedicated adapter.
No cutting or splicing into the car's wiring is needed for a standard install —
the OBD adapter provides power and the data link. Hard-wiring directly to the
car's wires is supported as an optional install for users who want the OBD port
free.

It gives the car its own always-on 4G internet and a dedicated GPS. It also
relays the factory key fob, so your phone can lock, unlock, open the trunk and
remote-start the car even when the car is fully off and the head unit is
asleep. It runs the keyless proximity unlock too.

**Optional but powerful.** Without a T-Box you can still use the companion app,
but only while the car is on (or while the head unit is awake on Wi-Fi).

> See [Free vs Subscription](16-tiers.md) for a feature-by-feature comparison
> of with vs. without T-Box.

### Telegram bot

You add the bot to your Telegram, link it once, then ask the car for status,
photos, videos, or detailed reports — straight from a chat. Useful if you do not
want a dedicated phone app, or as an alternative channel.

> See [Telegram](14-telegram.md).

### Home Assistant

If you run Home Assistant at home, the integration pushes live car sensors into
HA so you can build automations ("when the car arrives home, open the gate"),
dashboards, and notifications.

> See [Home Assistant](15-home-assistant.md).

### The "secure cloud" (relay servers)

A small set of servers in the middle. Your phone, your Telegram bot and your
Home Assistant never connect to the car directly — they go through the relay.
This is what makes remote access work over the internet without exposing the
car. It also means commands can wait safely if the car is briefly offline.

You do not have to do anything to use the cloud — it is included. There is no
account to create, no password to remember, no email to verify.

---

## How a typical action flows

### "I tap Unlock on my phone"

1. Companion app encrypts the command on your phone.
2. The cloud forwards the encrypted command to the car.
3. The T-Box receives it (or the car app, if you have no T-Box and the car is
   on). The command is decrypted and executed.
4. The result ("unlocked OK" or an error) flows back the same way and your
   phone shows it within a second or two.

You never see any of this. You see a button, a spinner, a checkmark.

### "The car is parked and I open the phone app"

The companion app shows the **last known** state immediately, with a timestamp
("updated 12 minutes ago"). It then refreshes in the background. If the car is
on or has a T-Box, the refresh is instant. If not, you keep seeing the last
known values until the car next wakes up — never an empty screen.

### "I drive into my parking spot"

If you have a T-Box, the car can detect your phone is nearby (Bluetooth) and
unlock automatically. The keyless system uses an instant ping-pong challenge so
that an attacker cannot record and replay your phone's signal from far away.

---

## What do I actually need?

The shortest answer is: **start with just the car app**. Add other parts later
if you want more.

| If you want to... | You need |
|---|---|
| See live battery, range, charging on the car screen | Car app only |
| Get climate ready before you sit in the car | Car app only (automation rules) |
| Use voice commands inside the car | Car app only |
| Get notifications and reports on Telegram | Car app + Telegram bot |
| Push data into Home Assistant | Car app + HA integration |
| Check status from your phone while at home | Car app + companion app (Wi-Fi or T-Box helps) |
| Lock / unlock / climate from anywhere | Car app + companion app + ideally T-Box |
| Always-on tracking, GPS history, parking history | Car app + companion app + T-Box |
| Keyless proximity unlock | Car app + companion app + T-Box |
| Remote start the car when it is fully off | Car app + companion app + T-Box |
| Sentry mode (motion detection clips) | Car app (events recorded locally; reviewed on phone) |
| Live camera streaming to your phone | Car app + companion app |

The commercial model is intentionally simple:

- **Free** — car app only. Everything that runs locally on the head unit.
- **Subscription** — single paid tier. Adds the Telegram bot, Home Assistant
  integration, the companion phone app, and push notifications.
- **+ T-Box** — optional hardware add-on, purchased separately. Adds 24/7
  reachability, dedicated GPS, keyless proximity unlock, and remote start
  with the car fully off. T-Box features require an active subscription.

Detail: [Free vs Subscription](16-tiers.md).

---

## New-user FAQ

### Do I have to install anything in the car other than the app?

No. The car app is enough on its own. T-Box is optional hardware for the Pro
tier.

### Do I need a phone to use the car app?

No. The car app runs on the head unit and is fully usable without a phone. The
companion phone app is optional.

### Does it need internet?

The car app works offline. Internet is only needed for cloud features — phone
companion app, Telegram, Home Assistant, in-app updates. Voice commands and
on-vehicle automation work without internet.

### Does it need an account, signup, or email?

No. There is no account system. Pairing the phone uses a QR code shown on the
car screen — that is the only setup step.

### Will it work with my BYD?

Probably yes. The app supports DiLink 3.0 through 6.0, which covers most BYD
models from the last few years (Atto 3, Dolphin, Seal, Song Plus, Tang, Han,
Yuan Plus, Sea Lion, Denza, Leopard and others). The full table is in
[Compatibility](12-compatibility.md).

### What is a T-Box exactly? Is it a SIM card?

It is a small electronics box installed once in the car. It plugs into the
**OBD port** through a dedicated adapter (no wire-cutting needed); hard-wiring
to the car's wires is an optional alternative install. It contains its own 4G
modem (with a SIM), its own GPS receiver, and a relay that mimics the factory
key fob. It is what makes the car reachable when it is fully shut off and
parked — and what makes the keyless phone unlock work.

### Do I need a T-Box?

No, only if you want any of: 24/7 reachability, live GPS tracking, keyless
proximity unlock, remote start with the car fully off. Without a T-Box you can
still monitor and control the car, but only while it is awake. T-Box is a
one-off hardware purchase; its features require an active subscription.

### Is my data safe?

Yes. Every command and every sensor message is encrypted end-to-end with
AES-256-GCM and signed with HMAC-SHA256. The encryption keys live on your
devices, not on any server. The cloud relay sees encrypted blobs only — never
plaintext locks, locations, or commands. Sensitive actions in the phone app
require Face ID / Touch ID / Android biometrics. For the keyless unlock, an
RTT (round-trip-time) check makes signal-relay attacks ineffective.

### Will it drain my 12V battery?

No. The car app is paused when the car is off. The T-Box has a tiny idle draw
and is sized to be safe over many days of parking; it steps down to a
low-power mode automatically. The T-Box itself does **not** contain any
internal battery — it draws only from the car. It is designed to be fully
fire-protected: any voltage or power abnormality (over-voltage, under-voltage,
short, surge) disables the T-Box immediately, so a fault in the T-Box cannot
damage the car or its electrics. If anything in the ecosystem looks like it
is keeping the car awake, that is a bug — please send a diagnostic bundle.

### Can BYD update break it?

Possible in theory, but rare in practice. The app does not modify the car. If
a BYD firmware update changes a sensor ID, the app picks that up via a remote
config and adjusts — without you having to update the APK. See
[Compatibility](12-compatibility.md) for known cases.

### What happens if the cloud goes down?

The car keeps working. The car app keeps working on the screen. The companion
app shows last-known state with timestamps. T-Box keeps queuing commands and
sends them when the cloud is back. Nothing breaks permanently.

### How do I update the app?

In-app updates are coming in v2.0 (an **Update** button on the About screen
with release notes and a progress bar), but they are **temporarily disabled**
until the first fully stable v2.x release. For now, install updates manually —
see [Installation](02-installation.md).

### What if my car is not in the supported list?

The app will still try to run and most things should work. If sensors look
wrong (or as dashes), please export a diagnostic bundle from the **About** tab
and send it via Telegram. New models are added frequently from such reports.

---

## See also

- [Overview](01-overview.md)
- [Installation](02-installation.md)
- [Companion App](17-companion-app.md)
- [Sentry Mode](18-sentry-mode.md)
- [Live Camera](19-live-camera.md)
- [Free vs Subscription](16-tiers.md)
- [Telegram](14-telegram.md)
- [Home Assistant](15-home-assistant.md)
- [Compatibility](12-compatibility.md)
