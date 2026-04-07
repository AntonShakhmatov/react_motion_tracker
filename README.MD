🎭 Real-Time Motion Capture (Web + VRM)

Interactive motion capture system running entirely in the browser.
Tracks face, body, and emotions in real time and applies them to a 3D VRM avatar.

✨ Demo Overview
👤 Face Tracking

Real-time facial expression detection (eyes, mouth, emotions):
![Face](./images/face.gif) 

![Face2](./images/face2.gif)


🕺 Pose Tracking

Full body movement tracking using webcam input

🧠 Holistic Tracking

Combination of face + pose tracking for full character control

🧍 VRM Avatar Animation
3D avatar fully follows user movements
Facial expressions mapped to blendshapes
Head, body, and emotions sync

🧩 Concept

The system works as a pipeline:

Camera → Landmark Detection → Motion Solving → 3D Avatar Animation
Webcam captures user movement
AI detects key points (face + body)
Motion is converted into rig/skeleton data
Avatar is animated in real time
![VRM](./images/vrm.gif)


⚙️ Technologies Used
MediaPipe — landmark detection
Kalidokit — motion solving
Three.js — rendering
React — UI layer
Docker — environment setup

🚀 Runing locally
`docker compose up -d --build`

Open in browser:
`http://localhost:5173`

🎯 Key Capabilities
🎥 Real-time webcam tracking
😀 Facial expression recognition
🧍 Full body motion capture
🎮 Live 3D avatar control
⚡ Runs entirely in browser
🧪 Use Cases
VTubing / streaming
Virtual avatars
Web-based motion capture
Interactive experiences
Prototyping ML-driven UI
📌 Notes
Requires webcam access
Works best with good lighting
Performance depends on device/browser


🎬 Purpose of This Repository

This repository is a presentation/demo version of the project.

It showcases:

system capabilities
visual results
architecture concept

⭐ Feedback

If you found this interesting — drop a ⭐ or reach out!