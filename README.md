# Golf Swing Tracker

A browser app that tracks your body during a golf swing using your phone or computer camera. It shows joint angles live, records swings, and breaks each swing into phases with turn, sway, lift, and tempo numbers.

**Open the app:** https://guajardo23.github.io/golf-swing-tracker/

## Using it on an iPhone

1. Open the link above in Safari.
2. Tap **Start camera** and allow camera access. Pick the back camera from the camera list if someone else is filming, or keep the front camera to watch yourself.
3. Optional: tap the Share button, then **Add to Home Screen**, so it opens like an app.

You can also tap **Open video…** to analyze a swing already in your Photos. If a clip won't open, set Settings › Camera › Formats to **Most Compatible** and record again.

## Recording a swing

- Set the camera **face-on** (facing your chest) at about waist height, 8–10 feet away, with your whole body and club in frame.
- Pick a **Delay** and **Length**, tap **Record swing**, and get into your address position before the countdown ends. Beeps mark the start and end.
- The clip is analyzed automatically. Tap a phase (Address, Top, Impact, and so on) to jump to it, or step frame by frame.
- For slowed-down clips, set **Slow-mo** to the slow-down amount so times and speeds are in real seconds. Set **Video fps** to the clip's frame rate (for example 60 or 240).

## What it measures

| Group | Metrics |
|---|---|
| Arms and legs | Lead and trail elbow, lead and trail knee |
| Posture | Spine tilt, shoulder tilt, hip tilt |
| Turn | Chest turn, pelvis turn, X-factor, max backswing turn |
| Sway and lift | Chest, pelvis, and head movement since address (approximate inches) |
| Timing | Backswing time, downswing time, tempo ratio, kinematic sequence |

Turn and sway numbers are designed for a face-on camera and are estimates. Phase detection also works on down-the-line clips. At 30 fps, downswing timing and the kinematic sequence are coarse; 60 fps or slow motion helps.

## Privacy

Pose tracking runs on your device. Video stays in your browser unless you tap **Save clip**. The page downloads the pose model from Google's MediaPipe servers when it loads.

## Built with

[MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) for body tracking. The whole app is one file, `index.html`, with no build step.
