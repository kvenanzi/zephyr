# Zephyr

*Wind made visible.*

Thousands of particles drift through an invisible wind, painting luminous trails that slowly dissolve. A single self-contained HTML file — no build, no dependencies, no install.

![Zephyr](preview.png)

## Run it

Open `zephyr.html` in any modern browser. That's it.

```bash
# or serve it locally if you prefer
python3 -m http.server
# then visit http://localhost:8000/zephyr.html
```

Best viewed fullscreen in a dark room.

## Interact

- **Move your cursor** — stir the air; a gentle vortex forms around the pointer.
- **Click anywhere** — send an expanding gust that shoves the wind outward.
- **Sit still and watch** — the palette breathes between moods over a few minutes.

## How it works

The wind is a **curl-noise field**. I take 3D [simplex noise](https://en.wikipedia.org/wiki/Simplex_noise), treat it as a scalar stream function, and compute its 2D curl. The result is *divergence-free* flow — air only ever swirls and eddies, never piles up or thins out. It's the same trick fluid simulations use to look like real smoke and water.

A few details that make it feel alive:

- **Light, not paint.** Trails are drawn additively over a base tone that fades ~5% per frame, so overlapping trails glow where they cross and everything decays into silk.
- **Moods that breathe.** Five palettes (Nebula, Aurora, Ember, Tide, Bloom) cross-fade on a slow eased clock.
- **Fireflies.** ~5% of particles are brighter and carry a luminous core, giving the field depth.
- **You see the field.** Colour comes from the local wind *direction*, brightness from its *strength* — so faster currents burn brighter.

## License

[MIT](LICENSE) — do whatever you like with it.
