# Horizon Solver

Recover an observer's altitude from the curvature of a horizon in an image.

**Live tool:** https://bahadur210.github.io/horizon/

Click points along the horizon, supply the camera's field of view, and the
perspective horizon conic gives back altitude, horizon distance and the ground
distance to any object on the surface.

## Method

A sightline grazes the globe when `d̂ · ô = −sin γ`, where `γ` is the horizon
half-angle and `ô` the local zenith in camera coordinates. Squaring that gives
an exact conic in the image plane:

```
−sin²γ·x² + (cos²δ − sin²γ)·y² − f·sin(2δ)·y + f²(sin²δ − sin²γ) = 0
```

with `δ` the camera depression and `f` the focal length in pixels. Altitude
follows from `cos γ = R/(R+h)`.

`B² − 4AC = 4 sin²γ (cos²δ − sin²γ)`, so the horizon is an **ellipse only when
δ > 90° − γ** (looking nearly straight down) and a **hyperbola** otherwise.
Fitting an ellipse to an ordinary oblique view is fitting the wrong curve.

Three parameters are fitted — roll, `γ`, `δ` — against five or more point
constraints, with residuals measured in pixels via the Sampson distance
`|F|/‖∇F‖`. The focal length is an **input**, not a recovered quantity: with
`f` free the conic cannot distinguish a large horizon through a wide lens from
a small one through a narrow lens.

## Accuracy

Validated against Google Earth scenes over open ocean with exactly known
camera altitude:

| truth | recovered | error |
|---|---|---|
| 300 km | 300.72 km | +0.24% |
| 1000 km | 998.71 km | −0.13% |
| 3000 km | 3005.69 km | +0.19% |
| 63,170 km | 63,170 km | −0.0000% |

Exact (−0.0000%) on synthetic pinhole renders.

## Reading the error bar

Error is governed by the arc's **sagitta** — how far the middle of the horizon
bows off the chord joining its ends, in pixels:

```
median |Δh/h| ≈  79 × (click precision / sagitta)
worst  |Δh/h| ≈ 340 × (click precision / sagitta)
```

Those constants hold across a 375× altitude range. A 5% claim needs roughly
**68 px of bow**; below ~17 px the arc carries too little curvature to pin `γ`
at all. This applies to an open arc — once the full disc is visible the closed
ellipse constrains the conic on its own.

## Things that will give you a wrong answer

- **Not cropping.** The field of view describes the rendered frame. Applying it
  to a full screenshot including browser chrome is worth a factor of two.
- **Land horizons.** A limb grazing terrain of elevation `e` reads low by
  almost exactly `e`. Fatal below ~20 km, negligible above ~400 km, and
  correctable by entering the elevation.
- **Haze.** Where atmosphere blurs the limb, the unbiased edge is the glow
  **peak**, not the half-maximum crossing — and the wrong one is the more
  precise of the two.

Everything runs in the browser; no image is uploaded anywhere.
