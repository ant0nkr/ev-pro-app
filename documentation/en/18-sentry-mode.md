# Sentry Mode

Sentry Mode watches the car when it is parked and records short video clips
when something happens around it. Clips stay on the car and are reviewed,
downloaded or shared from the companion phone app.

> [!NOTE]
> Sentry Mode runs on the car. The motion detection, recording, and clip
> storage all happen locally — no live stream goes to the cloud unless you
> open it explicitly. Clip review and management require the
> [companion app](17-companion-app.md).

---

## What it does

- Continuously analyzes the car's camera feed while parked.
- Saves a clip when motion is detected. The clip includes a few seconds of
  footage **before** the trigger and a few seconds **after**, so you see the
  full event, not just the middle of it.
- Filters out animals, distant pedestrians and other non-events when you turn
  on the AI filters.
- Keeps a list of clips you can browse, play, download, share or delete from
  your phone.

---

## Turn it on

1. Open the companion app, go to **Sentry**.
2. Toggle **Enable Sentry**.
3. Adjust the settings to your preference (see below).
4. Park the car and lock it. Sentry takes over from there.

You can also start and stop Sentry from a Telegram command if you have the
Telegram bot connected.

---

## Settings

| Setting | What it does |
|---|---|
| **Sensitivity** | How small a motion needs to be to trigger a clip. Lower sensitivity in busy parking lots, higher in driveways. |
| **Clip duration** | How long each clip is, including the pre-event lead-in. |
| **AI filters** | Ignore detections that look like animals, leaves, rain, or distant passers-by. |
| **Notifications** | Get a push or Telegram message when an event is recorded. *(In development.)* |
| **Auto-delete after N days** | Automatically remove old clips so storage does not fill up. |

---

## Reviewing clips

In the companion app, **Sentry > Clips** shows the list of recorded events,
newest first. Each entry shows the time, duration, a thumbnail and a label
("motion", "person", "vehicle").

For each clip you can:

- **Play** — stream from the car straight to your phone.
- **Download** — save a copy to your phone for keepsake or evidence.
- **Share** — export to another app (chat, email, cloud).
- **Delete** — remove from the car.

You can also delete a clip by file name from a Telegram command.

---

## Compatibility

Sentry Mode is available on cars with a compatible camera setup. Camera
availability depends on:

- The car model
- The DiLink generation
- Whether AVM (around-view) cameras are physically installed
- Cabin / dashcam camera availability

If your car has the panorama / surround camera, Sentry will use it. If only the
dashcam is available, Sentry will use that instead. The companion app shows
which cameras Sentry is using on the **Sentry > Status** screen.

> [!NOTE]
> If Sentry recording fails to start, the car app reports the camera service
> state and recovers automatically when the car's camera service comes back.
> Camera glitches that happened in v1.x are mostly addressed in v2.0.

---

## What Sentry does NOT do

- It does not stream cameras live to the cloud all the time. Clips are
  recorded only on motion, and even then they stay on the car until you open
  one from the phone.
- It does not turn the car into a continuous CCTV. The pre-roll buffer is
  kept locally only.
- It does not require the T-Box. You can run Sentry without one — but you
  will only see notifications and clip lists when the head unit is on Wi-Fi
  or the car is awake.

---

## Privacy and storage

- Clips are stored on the car's internal storage.
- They are encrypted when streamed to your phone.
- They are not uploaded to any server unless **you** explicitly download or
  share one.
- The auto-delete setting keeps storage bounded.

---

## Tips

- For a driveway or private parking, use **medium sensitivity + AI filters
  on**. You will get the events that matter and skip the leaves.
- For a busy public lot, use **low sensitivity** to avoid hundreds of clips of
  passers-by.
- Disable Sentry temporarily before a car wash — the brushes will trigger
  every camera.

---

## See also

- [Companion App](17-companion-app.md)
- [Live Camera](19-live-camera.md)
- [Compatibility](12-compatibility.md)
- [Troubleshooting](13-troubleshooting.md)
