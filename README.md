# Live Face Scan

**Your webcam drives a real parametric 3D head, live on your PC.** Turn, blink, smile or open your jaw and the digital human copies you. Record the motion and export it as OpenXR blendshapes for games, VR and avatars.

![Live Face Scan showing a parametric 3D head next to the live capture panel](docs/screenshot.png)

No account and no API key. Your video never leaves your computer.

## What it does

- **Live face tracking**: follows 478 facial landmarks from your camera, or from a photo or video file
- **Parametric 3D head**: 253 identity parameters, 383 expression parameters and 17,821 vertices, with eyes, teeth and tongue
- **Identity blueprint**: calibrate from the front and both sides, and it fits the head's shape and colours to your face
- **Motion recording**: record a take, play it back on the head and scrub through it
- **Export**: motion as JSON (head pose, 68 OpenXR blendshape weights, 383 expression values and landmarks per frame), the head as an `.obj` mesh, and your identity parameters as JSON

## Run it on your PC

You need Windows, a webcam and [Node.js](https://nodejs.org) (LTS).

1. Download this repo (**Code → Download ZIP**) and unzip it, or clone it:

   ```
   git clone https://github.com/anasbalochh/live-face-scan.git
   ```

2. Double-click `run.bat`. The first run installs Electron, so it takes longer.

Or from a terminal, inside the folder:

```
npm install
npm start
```

Then press **Start camera**, look straight ahead, and press **Calibrate + build my blueprint**.

The face tracker is downloaded from a CDN when you start the camera, so you need an internet connection.

## Status

| Part | State |
| --- | --- |
| Face scan and motion following | Working |
| Desktop v2: identity blueprint, making the head recognisable as you | Built, waiting for Muhammad Anas's final review |

## Good to know

- The identity fit uses facial landmarks. It captures the shape and proportions of your face; it is not a photo-real copy.
- Tongue movement is not tracked.
- Hair and skin colour are a simple layer added on top of the head model.
- Recordings stay in the app's memory until you download them. The files you export describe your face, so think before you share them. `.gitignore` keeps them out of this repo.

## How it works

1. [MediaPipe Face Mesh](https://github.com/google-ai-edge/mediapipe) finds 478 landmarks in each camera frame, on your device.
2. Calibration lines up the head model's 68 landmarks with yours and solves for the 253 identity parameters.
3. Your expression becomes 68 OpenXR blendshape weights, which move the head. The 383 expression values are derived from them.
4. [three.js](https://threejs.org) draws the head, inside an [Electron](https://www.electronjs.org) window.

The head is [Google's GNM Head v4.0](https://github.com/google/GNM), an open parametric head model. GNM's full pipeline also has a dense 729-landmark scheme, which this app does not include.

| File | What it is |
| --- | --- |
| `index.html` | The whole app, with three.js and the head model embedded (about 12.8 MB) |
| `main.js` | Opens the app in a desktop window |
| `run.bat` | Installs what is needed and starts the app on Windows |

## Licence and credits

Built by [Muhammad Anas](https://github.com/anasbalochh). This project's own code is under the [MIT licence](LICENSE).

The parts made by others keep their own licences: the head model is by Google (Apache-2.0) and three.js is by its authors (MIT). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). This project is not affiliated with or endorsed by Google.
