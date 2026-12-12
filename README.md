# Robotics portfolio: EECS 367 (AutoRob) Projects 1–4

Live site: https://harryfang30.github.io/autorob-portfolio/

Open `index.html` in a browser (double-click it). The pages, videos and figures are all in this folder, so the site works without a server. The fonts come from Google Fonts when online and fall back to system fonts offline.

## Contents

- `index.html`: the portfolio. Projects 1–4, the architecture, the evidence section and the pitch. Each project shows its videos and three key numbers; "How it works" opens the details and a code excerpt. The arm in the Project 4 section is a live JavaScript demo of the same inverse-kinematics method.
- `pitch.html`: the pitch slides. ← and → move between slides, N shows the speaker script, F toggles full screen and H hides the help line.
- `media/`: H.264 MP4 videos with JPEG posters and one figure.

Where the assignment's videos are:

| Requirement | File | Section of `index.html` |
|---|---|---|
| Project 1 navigation on the MBot Omni | `media/p1_mbot.mp4` | A* + MBot |
| Project 3 code on the RX200 arm (FK) | `media/p3_rx200.mp4` | FK + RX200 |
| Pitch video (extra credit) | `media/pitch.mp4` | Pitch |

`p1_mbot.mp4` and `p3_rx200.mp4` are complete, real-time recordings. They were compressed for the web, their audio was removed, and the camera metadata was stripped. The two loops at the top of the page are excerpts from them. Every simulator clip is labelled as one.

## The pitch video

`media/pitch.mp4` is narrated by a text-to-speech voice (macOS "Samantha"). It uses the slides from `pitch.html` with real RX200 footage and the Project 3 simulator. Its captions are embedded in `index.html` (the `<track>` element under the video), so they also work when the page is opened from disk.

To replace the narration with your own voice:

1. Open `pitch.html` and press F. The script is in the speaker notes (press N). Read it from a second screen or a printout so that the notes panel stays out of the recording.
2. In QuickTime Player, choose File > New Screen Recording, and under Options pick your microphone. Record while you move through the slides.
3. Save the recording as `media/pitch.mp4`, replacing the current file. Then, in `index.html`, delete the `<track>` element and the line about the text-to-speech voice under the video.

## Hosting

The site is published with GitHub Pages from the `main` branch of [HarryFang30/autorob-portfolio](https://github.com/HarryFang30/autorob-portfolio). To update it, edit the files, then commit and push. Pages republishes within a minute or two.
