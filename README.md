# 🖐 GestureLab — Hand Gesture Controller + Asteroid Game

Control your browser with hand gestures using your webcam. Built with MediaPipe Hands.

## Features
- 🖱 **Virtual Cursor** — move your hand to control a cursor on screen
- 🔊 **Volume Control** — pinch to adjust volume
- 🚀 **Asteroid Dodge Game** — play a game entirely with hand gestures

## Gestures
| Gesture | Action |
|---|---|
| 🖐 Open Palm | Move virtual cursor / control ship |
| 🤌 Pinch | Adjust volume |
| ✊ Fist | Click / Shoot laser |
| ☝️ Point Up | Max volume |
| ✌️ Peace Sign | Activate shield |

## How to Run
Just open `index.html` in Chrome or Edge — no install needed!

Or serve locally:
```bash
npx serve .
# or use VS Code Live Server
```

## Tech Stack
- MediaPipe Hands (hand tracking)
- Vanilla JS + HTML5 Canvas
- No frameworks, no build step

## Browser Support
Chrome / Edge recommended. Camera permission required.