# Golf Swing Tracker

A browser app that tracks your body during a golf swing using your phone or computer camera. It shows joint angles live, records swings, and breaks each swing into phases with turn, sway, lift, and tempo numbers.

**Open the app:** https://guajardo23.github.io/golf-swing-tracker/

## Using it on an iPhone

1. Open the link above in Safari.
2. Tap **Start camera** and allow camera access. Pick the back camera from the camera list if someone else is filming, or keep the front camera to watch yourself.
3. Optional: tap the Share button, then **Add to Home Screen**, so it opens like an app.

You can also tap **Open video…** to analyze a swing already in your Photos. If a clip won't open, set Settings › Camera › Formats to **Most Compatible** and record again.

## Recording a swing

- **Framing matters more than anything else.** Set the camera **face-on** (facing your chest) at about waist height, far enough back that your whole swing fits in the picture: your feet at the bottom edge, and your hands at the top of the backswing still below the top edge. Your body should fill about 60% of the frame height at address. If your hands or head leave the frame, the pose tracking breaks down and the hip and shoulder points collapse, which gives turn readings that are far too high or low. The coach won't arm until there is room, and a recorded clip where your hands left the frame shows a warning and no colors.
- Leave the **Model** setting on **Full** (or Heavy). Lite is fast but gave turn readings far too high on the test swings.
- Tap **Record swing** and get into your address position before the countdown ends (7 seconds by default). Beeps mark the start and end. Change the **Countdown** and **Length** under **⚙ Settings**.
- **Hands-free start:** turn on **Start on clap or "go"** in Settings. Tap **Record swing**, walk to the ball, then clap or say "go" loudly. Recording starts about a second and a half later, after a beep. The trigger level adapts to background noise, and the status line shows the sound level it hears. Tap the button again (or press Esc) to cancel. This needs microphone access, and it listens for a loud sound rather than the word itself.
- The clip is analyzed automatically. Tap a phase (Address, Top, Impact, and so on) to jump to it, or step frame by frame.
- For slowed-down clips, set **Slow-mo** to the slow-down amount so times and speeds are in real seconds. Set **Video fps** to the clip's frame rate (for example 60 or 240).

## Coach sounds

Tap **🔔 Coach** for audio feedback on your shoulder and pelvis turn while you practice. It works with the live camera, so set it up face-on.

1. **Stand still at address.** After about a second, a short tick means the coach is armed. The turn it measures starts from this position.
2. **Swing.** A bell rings the moment your shoulder turn reaches the shoulder target, and a higher bell rings when your pelvis turn reaches the pelvis target.
3. **At the top**, a buzz means at least one target was missed.
4. **After the swing**, the app speaks your peak turns ("Shoulders 84. Pelvis 45."). Turn that off with **Speak result** in Settings.

The coach ignores movement that isn't a clean swing, so a glitch can't ding or buzz. It skips frames where your body isn't tracked or the angle is impossible (more than 125° of shoulder or 85° of pelvis turn, or a jump faster than a body can turn). It also re-arms if you step or shuffle after arming, and it doesn't count a movement where your hands didn't rise like a backswing. When it ignores something, the box says why.

The coach box at the bottom left of the video shows progress toward each target, your last swing, a dot for each of your last 10 swings (green for both targets hit), and **Camera offset**, how far your hips and shoulders are from square to the camera at address. Turn is measured by how much the shoulder and hip lines narrow, which assumes you start square to the camera. If the offset is more than about 10°, that measure reads too high, so the app switches to a 3D estimate and tells you. Aim the camera at your chest, level with your waist, for the most accurate numbers. Set the targets under **⚙ Settings** (90° shoulder and 45° pelvis by default). The same targets color the swing summary. The app tends to read turn lower than a 3D system, so if it never dings on swings your coach's numbers say are good, lower the targets until the bell matches. The coach doesn't work on a down-the-line view, which it tells you on screen. Settings are remembered on that device. iPhone Safari can't vibrate, so feedback is sound only, and Bluetooth earbuds add a short delay.

## Delayed view

Tick **Delayed view** to show the camera a few seconds late (5 seconds by default, adjustable to 3, 8, or 10). Swing, then watch yourself on screen. A small live view with the skeleton stays in the top-right corner, and the skeleton, angles, and hand path are drawn on the delayed picture. The first few seconds show a "starts in" message while the buffer fills. Use **Record swing** when you want the full analysis.

## Screen layout

The video fills as much of the screen as it can. **Metrics** toggles the live numbers over the left side of the video (hidden by default on phones so they don't cover the golfer). The size menu next to it scales the numbers with the video:

- **Small:** every number, compact.
- **Large** (default): the ten key numbers, about twice the size.
- **Extra large:** the six that matter most (chest turn, pelvis turn, X-factor, chest sway, pelvis sway, spine tilt) at a size meant to be read from across the room, such as an iPad on a stand 8 feet away.

Sway and lift appear once a swing has been analyzed, because they are measured from the address position the analysis finds.

## What it measures

| Group | Metrics |
|---|---|
| Arms and legs | Lead and trail elbow, lead and trail knee |
| Posture | Spine tilt, shoulder tilt, hip tilt |
| Turn | Chest turn, pelvis turn, X-factor, max backswing turn |
| Sway, thrust, and lift | Chest, pelvis, head, and mid-hand sway since address on a face-on clip; pelvis thrust (toward or away from the ball) on a down-the-line clip; lift, including mid-hand lift, on either (inches) |
| Timing | Backswing time, downswing time, tempo ratio, kinematic sequence |

Turn and sway numbers are designed for a face-on camera and are estimates. Pelvis thrust needs a down-the-line camera, because a face-on camera can't see movement toward the ball, so measuring all five training targets takes one face-on clip and one down-the-line clip. Phase detection works on both views. At 30 fps, downswing timing and the kinematic sequence are coarse; 60 fps or slow motion helps.

**BCH** (club horizontal going back) is found from hand height: the club is level when the hands pass about hip height on the way back. On two sample swings checked against club detection, that rule landed within the window where the shaft was level, with some spread.

## Targets and colors

The swing summary colors each value: green is in target, amber is close, and red is outside.

**Training targets** (BCH and Top):

| Metric | Target |
|---|---|
| Pelvic sway at BCH | −1.5 in to −3 in (away from the target) |
| Pelvic sway at Top | 0 in (green within ±0.5 in, amber within ±1.25 in) |
| Pelvic turn at Top | 45° or more |
| Shoulder turn at Top | 90° or more |
| Pelvic thrust at Top | +1 in to −0.5 in (+ is toward the ball) |
| Mid-hand sway at BCH | −23 in to −28 in (away from the target) |
| Mid-hand lift at Top | 44 in or more (height the hands have gained since address) |

**Mid-hand** is the point halfway between your two wrists. Sway and lift are measured from where it was at address.

The max backswing chest and pelvis turn use the same 90°+ and 45°+ targets.

## Inches and your height

Sway, lift, and mid-hand numbers are in inches. Set **Your height** under **⚙ Settings** (it starts at 69 in). The app turns pixels into inches using your leg length, which is about half of standing height and doesn't shrink when you bend forward at address. On a 5'9" test clip, the pose model's own body size read about 9% low, while the leg-based scale agreed with a second height-based check. Expect inch values to be good to roughly 5–10%.

Mid-hand lift at Top needs your hands inside the frame at the top of the swing. If they leave the picture, the app shows a warning and doesn't color those numbers. Mid-hand sway at BCH depends on where the app finds BCH, so one or two frames of timing can move it by a few inches.

## Left-handed golfers and mirrored cameras

A backswing always moves your hands away from the target. If the app sees them go toward it, the **Golfer** setting has lead and trail swapped, either because you swing left-handed or because your webcam feed is already mirrored. The app switches the setting and says so in the summary (or the coach box), and it remembers your choice on that device. Use the **Golfer** menu to switch it back.

**Other rows** use published tour ranges:

| Metric | Target | Source |
|---|---|---|
| X-factor at top | 35° to 55° (40° to 60° at transition) | [TPI](https://cdn.site.mytpi.com/articles/swing/x-factor-why-more-isn't-always-better) |
| Chest turn at impact | +20° to +40° open | [summary of 3D tour data](https://golfworldtrips.com/shoulder-turn-vs-hip-turn-in-backswing/) |
| Pelvis turn at impact | +30° to +45° open (tour ≈ 36°) | [GOLFTEC SwingTRU](https://www.golftec.ca/swingtru) |
| Pelvis sway at impact | +2.8 to +6.2 in | [MyGolfSpy tour data](https://mygolfspy.com/news-opinion/dont-sway-off-the-ball-myth-or-fact-heres-what-tour-players-do/) |
| Chest and pelvis lift | slightly down at top, near address height at impact | [GEARS tour averages](https://note.com/keipro27/n/n8049d15499b3?hl=en) |
| Tempo / downswing time | 2.7–3.3 : 1 / 0.20–0.35 s | [Tour Tempo ratios](https://www.golfbpm.com/blog/golf-swing-tempo) |
| Kinematic sequence | Pelvis → Chest → Arms | [kinematic sequence research](https://www.ecoach360.com/blog/foundation-of-power-kinematic-sequence-ground-reaction-forces-part-1) |

These are tour numbers, so most golfers improve by moving toward them. Don't force more turn than your flexibility allows. This app tends to read turn lower than 3D motion-capture systems. Down-the-line clips skip colors for turn and sway, and face-on clips skip thrust.

## Privacy

Pose tracking runs on your device. Video stays in your browser unless you tap **Save clip**. The page downloads the pose model from Google's MediaPipe servers when it loads.

## Built with

[MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) for body tracking. The whole app is one file, `index.html`, with no build step.
