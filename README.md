# Tayara Three.js

Tayara is a browser-based 3D flight experience built with `Three.js`, focused on smooth exploration, lightweight gameplay goals, and a stylized low-poly world.

## Screenshots

<p align="center">
  <img src="./Screenshots/1.png" alt="Tayara gameplay overview" width="90%">
</p>

<p align="center">
  <img src="./Screenshots/2.png" alt="Flying across the terrain" width="48%">
  <img src="./Screenshots/3.png" alt="Level progress and mission HUD" width="48%">
</p>

<p align="center">
  <img src="./Screenshots/4.png" alt="Wide environmental view" width="48%">
  <img src="./Screenshots/5.png" alt="Stylized world details" width="48%">
</p>

## Overview

The project combines an animated bird flight system with a handcrafted hex-based world, mission targets, and an arcade-style progression loop. Players collect coins, fly through rings, and level up while moving across water, hills, forests, and fog-filled landscapes.

## Highlights

- Low-poly 3D world rendered in real time with `Three.js`
- Coin collection and ring objectives tied to score and level progression
- Third-person and bird's-eye camera perspectives
- Speed toggle, music control, info modal, and responsive HUD
- Mobile-friendly joystick support with `nipplejs`
- GLTF-based environment assets with performance-focused scene logic

## Controls

| Action | Control |
| --- | --- |
| Fly and steer | Arrow keys or on-screen joystick |
| Toggle info panel | `Space` |
| Toggle bird's-eye view | `X` |
| Toggle double speed | `Z` |
| Toggle music | `Esc` or the sound button |

## Tech Stack

- `Three.js`
- `GSAP`
- `Howler.js`
- `nipplejs`
- `three-mesh-bvh`
- `simplex-noise`
- `detect-gpu`

## Run Locally

1. Open a terminal inside the `tayara-ThreeJS/` folder.
2. Start a static server, for example `npx serve .`.
3. Open the local URL shown by the server in your browser.

Using a local server is recommended because the project loads models, audio, and other assets at runtime.

## Project Structure

```text
tayara-ThreeJS/
|-- index.html
|-- main.js
|-- style.css
`-- assets/
```

## Credits

Created for Dr. Mohamed Elmowafy by the Tayara team: Abdelrahman, Haneen, Amr, Mostafa, Amira, Renad Eid, and Doha.
