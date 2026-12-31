# Lesson 01 — Direct the AI, Don't Just Prompt It (Cheek Pull with MJ)

A text prompt can describe a cheek pull. A short 3D clip can *show* the timing: when the fingers pinch, how far the cheeks stretch, when the second tug lands, and when the smile settles. This lesson uses the free FaceStudio cheek-pull rig as a driving clip, then asks an AI video model to follow that motion with **MJ**.

MJ is an **AI avatar on the Honey Bloom Digital team**. MJ is not a real person and is separate from any likeness-based digital twin. Label any MJ clip you share as AI-generated.

The rig, example scene, and shot file come from [OMGstacks/facestudio-blender](https://github.com/OMGstacks/facestudio-blender) (MIT License, Copyright (c) 2026 OMGstacks and FaceStudio contributors). This lesson adds a beginner walkthrough for The Bloom Room. It does not replace the upstream [cheek-pull notes](https://github.com/OMGstacks/facestudio-blender/blob/main/docs/cheek-pull.md).

## 1. What you'll learn

- Play a finished Blender cheek pull and see the grip, the stretch, and the release as separate beats.
- Render a five-second driving clip at 24 fps.
- Use that clip as a motion reference for MJ in Higgsfield, instead of hoping a text prompt invents the same timing.
- Review the AI result against the rig at frames **25, 46, 60, 85, and 110**.
- Turn the comparison into a short vertical teaching clip.

Generated motion can differ from the rig. The point of the lesson is to *see* the difference, not to promise a perfect match.

## 2. Quick setup

You need **Blender 4.5 LTS** and, for the command-line steps, **Python 3**. No extra Python packages, add-ons, or accounts are required to play or render the Blender examples.

1. Download [Blender 4.5 LTS](https://download.blender.org/release/Blender4.5/).
2. Download the [FaceStudio project ZIP](https://github.com/OMGstacks/facestudio-blender/archive/refs/heads/main.zip) (or clone [OMGstacks/facestudio-blender](https://github.com/OMGstacks/facestudio-blender)). Extract the whole folder and keep `run.py`, the master `.blend` files, and the `examples/`, `source/`, `tools/`, and `shots/` folders together.

### Play the elastic cheek pull

1. In Blender, open [`examples/CheekExtreme.blend`](https://github.com/OMGstacks/facestudio-blender/blob/main/examples/CheekExtreme.blend).
2. Put the pointer over the 3D View and press **Space**. If you changed the spacebar shortcut, use the timeline play button.
3. Scrub frames **35**, **41**, and **46**. The grip stays closed while the cheeks relax slightly, then stretch a second time.
4. Pause at **85**. The hands press the cheeks inward and up.
5. Use **File → Save As** before you edit anything, so the example stays intact.

[`examples/CheekTest.blend`](https://github.com/OMGstacks/facestudio-blender/blob/main/examples/CheekTest.blend) is the gentler practice version of the same gesture. The extreme scene is the one this lesson uses as the driving clip, because the double tug is easier to spot.

### Or direct a take from the prompt panel

1. Open a terminal in the extracted folder.
2. Run `python3 run.py` on macOS or Linux, or `py -3 run.py` in Windows PowerShell.
3. In the 3D View, press **N** if the sidebar is hidden, then open the **FaceStudio** tab.
4. Try a short prompt, then click **Create take** and press **Space**:

   > Pull both cheeks outward, squish my face, release, smile

The panel is useful for a first pose. For the exact elastic double tug, use the shot file below.

### Headless render of the driving clip

From the project folder, on macOS or Linux:

```sh
python3 run.py take BigStretch --shot shots/cheek-extreme.json --preview
```

On Windows PowerShell:

```powershell
py -3 run.py take BigStretch --shot "shots\cheek-extreme.json" --preview
```

Pick a fresh take name if `BigStretch` is already used. The command writes an editable `.blend` and a copy of the shot JSON under `output/`. `--preview` also renders the MP4. The shot is five seconds, 24 fps, 120 frames. [`shots/cheek-extreme.json`](https://github.com/OMGstacks/facestudio-blender/blob/main/shots/cheek-extreme.json) sets `"cheek_style": "elastic"`, which increases cheek travel and widens the camera.

If the launcher cannot find Blender, set `BLENDER` to the executable for that terminal session. See [Run FaceStudio](https://github.com/OMGstacks/facestudio-blender/blob/main/docs/running.md).

A full-resolution preview of this shot renders at its native **1080×1440** framing. Keep that framing for the driving clip so the hands and the stretch are not cropped. You can letterbox or stack it later for a vertical edit.

## 3. Turn the driving clip into an MJ shot in Higgsfield

This step is optional, and it can spend credits. Use an **approved MJ portrait** only. Do not upload a private photo, and do not substitute a likeness-based twin for MJ.

1. Open Higgsfield and choose the reference-to-video workflow (References mode) with **HappyWan** or **Happy Wan Prime**.
2. Set the approved MJ portrait as **Image 1**.
3. Set the five-second Blender MP4 as **Video 1**.
4. Read the credit cost shown on the generate control **before** you generate. Prices change, and the in-app cost is the one that applies. Check the service's privacy options before uploading.
5. Use a direction close to the upstream transfer prompt, adjusted so the character is MJ:

   > Lock the camera on MJ from Image 1. Use Video 1 for timing and both hands. Pinch each cheek, pull it past the ear, ease back and pull again without losing the grip. Release, press both cheeks inward and up, pucker, drop the hands and grin. Keep MJ's identity, hands and background consistent.

6. Generate one take. Watch it next to the Blender clip before you generate another.
7. When you share the result, label it as AI-generated, and say that MJ is an AI avatar.

The model may add, drop, or delay a movement. That is the teaching moment.

## 4. Frame-Review Checklist

Export the same frame numbers from the Blender driving clip and from the MJ result, then compare them side by side. At 24 fps, frame 1 is the start of the clip.

| Frame | Time | What the Blender rig is doing | What to check on MJ |
| ---: | --- | --- | --- |
| **25** | 1.00 s | **Pinch.** Both hands are at the cheeks. The fingers make the pinch before the cheeks travel sideways. | Did the fingers arrive and pinch before the cheeks moved? Look for a grip that misses the cheek, or cheeks that stretch before contact. |
| **46** | 1.88 s | **Full stretch.** This is the second tug. The cheeks are pulled wide, past the sides of the face, and the mouth opens. | Did MJ reach a full stretch, and did the hands stay closed on the cheeks? Compare with frames 35 and 41 if the stretch looks like only one pull. |
| **60** | 2.46 s | **Return, just before the hands open.** The cheeks have snapped back. The fingers are still at the cheeks. The hands open a few frames later, around frame 63. | Is this a release, or is MJ still stretched? Use this frame, together with 41 and 46, to **spot the extra tug**: the elastic shot eases after the first stretch and pulls again. An AI take may skip that second tug or add a tug the rig never did. |
| **85** | 3.50 s | **Inward press and pucker.** The palms press the cheeks inward and up, the eyes close, and the mouth puckers. | Are the palms pressing rather than pinching? Did the pucker and closed eyes arrive together, or did a leftover stretch remain? |
| **110** | 4.54 s | **Smile settle.** The hands are down and out of frame, and the face is in a grin. | Have the hands actually left? Does the smile settle, or does the face keep a pucker, a squish, or an open mouth? |

Also watch the frames between these marks:

- Fingers losing contact while the cheek is still stretched.
- Cheeks moving before the grip.
- A second tug that disappears, or an extra tug that was never in Video 1.
- An expression that does not settle by the end.

Write down what you see. "MJ's cheeks stretched before the pinch at frame 25" is more useful than "it looks off."

Upstream review marks for the transfer are frames **25, 46, 85, and 110**. Frame **60** is included here so the return after the double tug is easy to compare. The simpler practice keys in [the cheek-pull notes](https://github.com/OMGstacks/facestudio-blender/blob/main/docs/cheek-pull.md) release the grip at frame 60; on the elastic `CheekExtreme` shot, the hands are still at the cheeks at frame 60 and open just after.

## 5. Episode 1 vertical split-screen script and shot guide

**Format:** 1080×1920, about 16 seconds. **MJ on top**, the gray Blender rig **below**. Keep MJ labeled as an AI avatar.

**Hook, on screen:** Which movement did the AI add?

| Time | Picture | On-screen text / voice |
| --- | --- | --- |
| 0.0–2.0 s | Split screen starts. MJ above, Blender cheek pull below. Both at the pinch. | Which movement did the AI add? |
| 2.0–6.0 s | Let both clips play through the stretch and the second tug. | Direct the AI. Don't just prompt it. |
| 6.0–8.0 s | Freeze **1** at the pinch, frame **25**. | 1 · Pinch. Did the grip land before the cheeks moved? |
| 8.0–10.0 s | Freeze **2** at the full stretch, frame **46**. | 2 · Full stretch. Is the second tug still there? |
| 10.0–12.0 s | Freeze **3** at frame **60**, then cut to the inward press at frame **85** if you need the pucker in the same beat. Prefer frame 60 for the release check, and show 85 if the press is the difference you found. | 3 · Spot the extra tug. |
| 12.0–14.0 s | Freeze **4** at the smile, frame **110**. | 4 · Smile settle. Did the hands leave, and did the grin hold? |
| 14.0–16.0 s | End card. Small credit line. | Learn this free in The Bloom Room. Rig by OMGstacks/facestudio-blender. MJ is an AI avatar. |

Keep the four numbered callouts readable on a phone: large numerals, one question each, and no tiny UI text.

**CTA:** Invite viewers to The Bloom Room, Honey Bloom Digital's free Skool community, for the setup steps and the frame-review checklist. Do not promise income, views, or a perfect AI result.

**Credits to keep on the end card or in the caption:**

- FaceStudio rig: [OMGstacks/facestudio-blender](https://github.com/OMGstacks/facestudio-blender), MIT License.
- MJ is an AI avatar on the Honey Bloom Digital team. The MJ footage is AI-generated.

## Next

Open [`examples/CheekExtreme.blend`](https://github.com/OMGstacks/facestudio-blender/blob/main/examples/CheekExtreme.blend), scrub frames 25, 46, 60, 85, and 110, and write one sentence about the beat you want MJ to follow. Then render the driving clip and compare.
