# Starlight Leviathan

A whale made of 90,000 stars. It forms from a spiral galaxy, grows a skin that looks like night sky, swims past a tiny freediver, and rises until the sea turns into the sky.

There is no 3D model, no texture and no skeleton rig. Every vertex comes from a curve written in code.

**VISHESH AI & CODE** | BUILD BEYOND LIMITS. | Vishesh_Ai_Code

## Concept

The piece runs as one 18-second journey in four stages, then keeps swimming with a slow orbiting camera.

| Stage | Starts at | What happens |
|---|---|---|
| Stardust | 0.0 s | A spiral galaxy turns around the diver's lamp and starts folding into a shape |
| Body | 4.0 s | Constellations map the body, then the skin grows from nose to tail |
| Awaken | 8.4 s | The whale swims close to the camera and a gold pulse runs down its throat |
| Ascend | 12.6 s | It climbs toward the moon while the ocean opens into a field of stars |

## Features

- Humpback anatomy built from profile curves: throat pleats, bumpy flippers, dorsal fin and flukes
- One travelling sine wave, evaluated on the GPU, bends the body, skin, stars and constellations together
- 90,000 area-weighted star particles that move from galaxy to skin to wake
- Procedural nebula and stars inside the skin, with parallax
- Procedural ocean: moving caustics, light shafts and a cratered moon
- HDR rendering with 4x MSAA, five-level bloom and filmic tone mapping
- Deterministic timeline, so any moment can be rendered exactly

## Technologies

JavaScript, WebGL 2, GLSL ES 3.00, HTML and CSS.

## Dependencies

None. You need a current desktop or mobile browser with WebGL 2 and float render targets (Chrome, Edge, Firefox or Safari). A dedicated or recent integrated GPU is recommended.

## Installation

Unzip the folder. There is nothing to install.

## Run

Double-click `index.html`.

Or serve it locally, if you have Python:

```bash
cd Starlight_Leviathan
python -m http.server 8080
```

Then open http://localhost:8080

## Controls

| Input | Action |
|---|---|
| Drag | Orbit the camera |
| Scroll | Zoom |
| Click or tap | Send a gold sonar pulse along the whale |
| 1, 2, 3, 4 | Jump to a stage |
| Space | Pause or resume |
| R | Restart |
| H | Hide or show the text |
| S | Save the current frame as PNG |

Slow device? Lower the star count: `http://localhost:8080/?stars=30000`

## Project structure

```
Starlight_Leviathan/
├── index.html        page and script order
├── style.css         text overlay and layout
├── preview.jpg       a real frame from the project
├── README.md
└── js/
    ├── whale.js      anatomy curves, mesh builder, star scatter, constellations
    ├── shaders.js    swim motion, skin, stars, ocean, bloom and grading
    └── main.js       timeline, camera, controls and draw loop
```

## Easy things to change

- Body shape: the `TOP`, `LOW` and `WID` tables in `js/whale.js`
- Swim style: `wave()` in `js/shaders.js`
- Timing: `director()` and `SHOTS` in `js/main.js`
