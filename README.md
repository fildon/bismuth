# Bismuth

Generative art: bismuth hopper crystals growing from scattered seeds, seen from above.

One HTML file, no build step or dependencies. Open `index.html` in a browser that supports WebGL 2. Click, or press Enter or Space with the canvas focused, to grow a new set.

## Tuning

The settings are in `T` at the top of the script. From the browser console:

- `bismuth.skip(60)` jumps ahead 60 seconds
- `bismuth.T.creepStart = 0.005` changes a setting while it runs
- `bismuth.reset()` starts a new set
