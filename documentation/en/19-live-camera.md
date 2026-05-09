# Live Camera

Live Camera streams the car's cameras to your phone in real time. You see
exactly what the car sees, with low latency, from anywhere with internet.

> [!NOTE]
> Live Camera is part of the [companion app](17-companion-app.md). Available
> in the **Lite** and **Pro** tiers, on cars with compatible camera hardware.

---

## What it does

- Opens a live video feed from the car's camera to your phone.
- Direct connection between the car and your phone — the cloud only helps the
  two sides find each other, the video itself does not go through any server.
- Sub-second latency on a normal connection.
- Sessions start and stop on demand. Nothing streams when you are not
  looking.

---

## How to use it

1. Open the companion app, go to **Live Camera**.
2. Pick the camera (front, rear, panorama / around-view, cabin) — the list
   shows what is available on your car.
3. Tap **Start**. The first frame typically appears in 1–3 seconds.
4. Tap **Stop** when done.

Live Camera and Sentry Mode coordinate automatically. If Sentry is recording
when you open Live Camera, the car juggles the cameras so the live view works
without losing Sentry coverage.

---

## What you need

- Companion app paired to the car ([Pairing](17-companion-app.md#pair-the-phone--once-via-qr))
- Active **Lite** or **Pro** subscription
- Car powered on, **or** T-Box online with the camera service available
- A reasonable internet connection on your phone (the car uploads video to
  it; cellular and Wi-Fi both work)

---

## Compatibility notes

- Live Camera availability depends on the car model and whether the AVM /
  panorama / dashcam hardware is installed.
- The companion app shows which cameras are usable. If a camera is greyed
  out, that hardware is not available on this car or DiLink generation.
- Some older DiLink versions only expose the dashcam.

---

## What Live Camera does NOT do

- It is not a continuous always-on stream. You start it, you watch, you stop.
- It is not video calling — there is no audio from your phone to the car.
- It is not a recording feature. Use [Sentry Mode](18-sentry-mode.md) for
  recorded clips.

---

## Privacy

The video stream goes directly between the car and your phone. The relay
server in the middle helps the two sides establish the connection (NAT
traversal) and does not see, store, or process the video itself.

---

## Tips

- If the stream stutters, tap **Stop** and **Start** again — the app will
  pick a fresh path.
- Streaming is most stable on Wi-Fi. On weak cellular, the picture may
  briefly freeze; let it recover for a few seconds before restarting.
- Combine with [Sentry Mode](18-sentry-mode.md) for the best of both:
  recorded events for review, live view when you want to check on the car
  right now.

---

## See also

- [Companion App](17-companion-app.md)
- [Sentry Mode](18-sentry-mode.md)
- [Compatibility](12-compatibility.md)
- [Troubleshooting](13-troubleshooting.md)
