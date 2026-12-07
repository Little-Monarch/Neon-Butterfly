# Neon Butterfly

A generative art script in Python that draws a glowing, layered butterfly using a polar butterfly curve, radial-aligned strokes, and smooth color gradients rendered on a dark canvas via `turtle` and `tkinter`.

## How It Works

### 1. Canvas & Deterministic Setup
- Creates an `800x800` screen with a dark background (`#03030b`) and disables automatic screen updates (`s.tracer(0)`) for controlled frame-by-frame rendering.
- Uses a seeded random generator (`random.Random(12)`) so the stroke layout and colors remain reproducible across runs.
- Accesses the underlying `tkinter` canvas (`s.getcanvas()`) and shifts the vertical origin (`OY = -30`) to better center the butterfly.

### 2. Polar Butterfly Curve (`butterfly`)
Each point is computed from an angle `a` (in radians) and a `scale` factor:

- **Radius:**
  $$\text{radius} = \left(e^{\cos(a)} - 2\cos(4a) + \sin\left(\frac{a}{12}\right)^5\right) \times \text{scale}$$
- **Cartesian coordinates:**
  $$x = \text{radius} \cdot \sin(a), \qquad y = \text{radius} \cdot \cos(a) + \text{OY}$$

### 3. Layering & Radial Strokes (`artwork`)
- Generates **5,600** random `(a, scale)` pairs with `a` in `[0, 2π]` and `scale` in `[3, 92]`.
- Sorts points by `scale` (`key=lambda point: point[1]`) so inner regions draw before outer edges, creating natural overlap.
- Computes each stroke's direction from the angle relative to the vertical offset (`atan2(y - OY, x)`), adds slight angular jitter (`±0.18` rad), and gives each segment a random length (`3` to `8`) and width (`0.7` to `1.3`).

### 4. Color Gradient (`mix` & `hx`)
- Interpolates RGB tuples linearly with `mix(first, second, amount)` across three `scale` bands:
  - **`scale` less than `41`:** Cyan (`#52f2ff`) to electric blue (`#386bff`).
  - **`scale` from `41` to `74`:** Electric blue (`#386bff`) to bright magenta (`#e033ff`).
  - **`scale` greater than or equal to `74`:** Bright magenta (`#e033ff`) to deep violet (`#3d066b`), using a smoothstep curve (`amount² * (3 - 2 * amount)`) for a softer outer edge.
- Converts normalized RGB floats (`0.0`–`1.0`) into hex strings via `hx()`.

### 5. Incremental Animation (`draw_next`)
- Turns `artwork()` into a generator (`strokes = iter(artwork())`) and schedules `draw_next()` with `s.ontimer(draw_next, 0)`.
- Draws one line segment per tick, updates the canvas, and stops cleanly on `StopIteration` or when the window is closed (`Terminator` / `TclError`).

## Requirements

- Python 3.x (uses built-in `math`, `random`, and `turtle`/`tkinter` modules).

## Usage

```bash
python3 Butterfly.py
