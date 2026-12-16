# SSW Warehouse PRO

An independent, mobile-first Progressive Web App prototype for SSW warehouse and forklift skills practice.

## Current prototype

- Real-time 3D warehouse scene rendered with Three.js.
- Programmatically modelled forklift, warehouse racking, pallets, safety lanes and a target marker.
- Third-person chase camera and first-person operator camera.
- Keyboard and touch controls for driving, steering, braking and fork lift/lower.
- Basic mission flow and safety/speed indicators.
- PWA shell registration.

## Run locally

Serve this folder over HTTP (ES modules and service workers do not work from `file://`):

```bash
python -m http.server 8080
```

Open http://localhost:8080.

Three.js is currently loaded from jsDelivr, so the first prototype requires an internet connection. Self-hosting and offline caching of the 3D engine is a follow-up task.

## Controls

- W / S or ↑ / ↓: drive forward / reverse
- A / D or ← / →: steer
- E / Q: raise / lower forks
- Space: brake
- C: switch camera
- On-screen touch buttons are available on mobile.

## Important

This is a learning prototype, not an accredited forklift operator qualification or a substitute for supervised practical training. Vehicle dynamics, load stability, collision detection, and mission scoring still need engineering and validation against the official syllabus and applicable safety standards.

## Project isolation

This repository is dedicated to SSW Warehouse PRO. It does not share content databases or deployment configuration with the user's other study-app projects.
