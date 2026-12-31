# Quant 3D

A 3D lane-dodging racer you can steer with your finger, eyes, tongue or head, using only your webcam. Keyboard and touch work too. The whole game is one HTML file.

## Features

**Five ways to play**
- Finger: flick left or right
- Eyes: glance left or right (left eye, right eye or both)
- Tongue: stick it out left or right
- Head: turn left or right
- Keys / Touch: no camera needed

**On the road**
- 5 difficulties, from Easy to MAX
- Trucks, and orange cars that signal and switch lanes
- Gold coins (+5 points) and a shield that takes one crash
- Close-call bonuses that grow when you chain them
- 4 maps: Grassland, Desert, Snow and Night, changing every 40 points

**Make it yours**
- 6 car colours and 3 camera views (Chase, High, Driver)
- 6 music tracks plus shuffle, with engine and sound effects
- Sensitivity slider, and calibration for eyes, tongue and head
- Test Controls, Practice mode and saved best scores
- Pauses the action if the camera loses your finger or face

## How to play

1. Download the HTML file and open it in Chrome or Edge.
2. Pick a control, then a difficulty.
3. Allow the camera if asked, and dodge the traffic.

| Key | Action |
| --- | --- |
| Left / Right arrows | Change lane |
| P or Esc | Pause |
| V | Change view |
| C | Re-centre |
| Space | Play again after a crash |

## Requirements

- An internet connection (the 3D and tracking libraries load online)
- A browser with WebGL
- A webcam for the camera controls

## Privacy

Camera frames are processed in your browser. The game's code does not upload them.

## Built with

- [Three.js](https://threejs.org/) for 3D graphics
- [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/guide) for hand and face tracking
- Web Audio API for music and sound, all generated in code
