# Air Drawing — AI-Powered Air Canvas

Draw in the air with your hand. A real-time, gesture-controlled virtual drawing app using your webcam — no pen, mouse, or touch required.

## Gestures

| Gesture | Action |
|---|---|
| ☝️ Index finger extended | Draw smooth lines (orange brush) |
| 🖐️ Open palm | Eraser mode (thick eraser) |
| ✊ Fist / curled fingers | Stop drawing |

## How it works

The app captures your webcam feed and processes each frame with MediaPipe's HandLandmarker model (21 hand landmarks). Finger-tip positions relative to knuckles are analyzed to recognize gestures, and strokes are rendered on a virtual canvas blended with the live video. A deque-based smoothing path keeps lines steady instead of shaky.

## Tech stack

- **MediaPipe Hands** — hand landmark detection
- **OpenCV** — video capture, image processing, drawing, UI overlay
- **NumPy** — coordinate calculations
- **Python**

## Run it

```bash
pip install opencv-python mediapipe numpy
python air_dw.py
```

> `hand_landmarker.task` (the MediaPipe model) is included in this repo.

## Skills demonstrated

- Real-time computer vision and gesture recognition
- Working with pre-trained deep learning models
- Smooth trajectory interpolation / anti-shaky drawing
- Human-Computer Interaction (HCI) principles
- OpenCV drawing and blending techniques

## Author

Built by [Krishi](https://github.com/Krishi-dev02) — cybersecurity student interested in AI and computer vision.

## Educational use

A learning project for hand tracking with MediaPipe and OpenCV — a fun way to explore computer vision basics.
