# Singularity

An interactive real-time black hole visualization rendered entirely in the browser using WebGL2 and GLSL fragment shaders. No dependencies — a single self-contained HTML file (~823 lines).

## Features

- **Raymarched black hole** with gravitational light-bending (Schwarzschild metric approximation)
- **Accretion disk** with temperature-based blackbody coloring, Doppler beaming, and spiral turbulence
- **Volumetric nebula** rendered via fractional Brownian motion (fBm) domain-warping
- **Multi-layer star field** with blackbody-accurate star colors and twinkling
- **4-pass post-processing pipeline**: scene render → brightness extraction → two-pass Gaussian bloom → composite
- Chromatic aberration, film grain, scanlines, and vignette in the composite pass
- ACES tonemapping for HDR-to-SDR conversion
- **Procedural ambient audio** synthesized via Web Audio API — drone, sub-bass, noise pad, shimmer, and harmonic layers that respond to camera proximity to the event horizon
- Interactive orbit camera: drag to rotate, scroll to zoom, auto-orbit when idle
- HUD showing proper time elapsed and distance in Schwarzschild radii (r_s)

## Tech Stack

- WebGL2 (GLSL ES 3.00)
- Web Audio API
- Vanilla JavaScript — no build tools, no frameworks

## How to Run

```bash
# Any static file server works, or just open directly in browser:
open singularity.html

# Or with Python:
python3 -m http.server 8080
# Then open http://localhost:8080/singularity.html
```

Requires a browser with WebGL2 support (Chrome, Firefox, Edge, Safari 15+).

## Controls

| Input | Action |
|---|---|
| Drag | Orbit camera |
| Scroll | Zoom in/out |
| Click "Enter the Void" | Start (also initializes audio) |

Auto-orbit resumes after you stop interacting.

## Shader Architecture

```
VERT            — fullscreen quad passthrough
SCENE_FRAG      — raymarcher: black hole gravity, accretion disk, nebula, stars
BRIGHT_FRAG     — extract pixels above brightness threshold for bloom
BLUR_FRAG       — separable Gaussian blur (horizontal + vertical passes)
COMPOSITE_FRAG  — combine scene + bloom, apply grain/vignette/aberration/tonemap
```

The raymarcher bends light rays using a Newtonian gravity approximation:
rays are deflected toward the black hole proportional to `BH_MASS / r^2`, creating the characteristic photon ring and gravitational lensing effect.
