# Circuit Coin

A 3D coin reconstructed from a single photograph, viewable in the browser.

**→ https://bryantharpe.github.io/coin/**

Generated with [TRELLIS.2-4B](https://github.com/microsoft/TRELLIS.2) on an
NVIDIA DGX Spark (GB10, sm_121, aarch64). One source image, 423 seconds, no scan
and no turntable — which is also why the reverse is a mirror of the obverse: a
single photograph carries no information about the other side.

| | |
|---|---|
| `index.html` | viewer — no build step, no external dependency |
| `coin.glb` | 150,000 faces, 1024² baseColor + 512² metallic-roughness |
| `model-viewer.min.js` | vendored [`<model-viewer>`](https://modelviewer.dev) |

The mesh here is decimated from a 470,909-face master with 4096² maps so it loads
quickly on a phone.

As generated, verdigris sat in the coin's recesses. The finish remaps only the
non-warm hues to bronze and leaves brightness untouched, so the rim-to-recess
material variation survives rather than flattening onto a single gold ramp.
