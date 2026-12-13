<h1 align="center">Redgiant Vfx Primatte Keyer - Chroma Key Plugin on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6f42c1?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Redgiant Vfx Primatte Keyer - chroma keying, spill suppression, edge refinement, compositing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Redgiant Vfx Primatte Keyer on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://ramirezgalina44.github.io/redgiant-vfx-primatte-keyer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* A chroma keying plugin for Windows compositing, with multi-layer key extraction and spill suppression built in.
* Load a green screen clip and pull a clean key using the Primatte sample controls.
* The keyed layer exports with refined edges and no green fringe on hair or glass.

## First 3 clicks

1. Launch your compositing host, then open the plugin panel via Effects > Primatte Keyer.
2. Click the foreground color picker and sample the screen color directly from the viewer.
3. Press the Sample button to auto-extract the key, then drag the Edge slider to clean up mattes.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New key layer |
| Ctrl+S | Save project |
| Ctrl+O | Open footage |
| Ctrl+Shift+K | Open Primatte Keyer panel |
| Space | Toggle sample preview |
| F5 | Refresh viewer |
| F6 | Rebuild matte |
| Tab | Toggle edge overlay |
| Insert | Add cleanup sample point |
| Delete | Remove active sample point |

## Next steps

* **Spill suppression** - Enable the Suppress Spill checkbox and dial back green fringing on reflective surfaces.
* **Multi-layer extraction** - Stack two key instances to separate foreground from shadow pass before merging.
* **Save a preset** - Click Presets > Save Preset to reuse your cleanest sample settings on the next shot.

## FAQ

### How many sample points can I place on a single key?
​
Primatte Keyer stores dozens of cleanup sample points per instance, and each one is listed in the sample tray so you can remove or reweight them independently.

### Does the plugin key out shadows separately from the green screen?

Yes. The shadow sample control lets you hold the floor shadow while discarding the screen color, so the keyed plate keeps its contact shadow.

### Can I preview the matte without leaving the compositing timeline?

Press Tab to toggle the edge overlay, or use the viewer toggle to switch between the keyed result and the raw matte while playback continues.

## Notes

Primatte is a trademark of its respective owner. Redgiant Vfx Primatte Keyer is referenced here for identification only, and all product names belong to their registered holders.

<!-- m:aaf7875da0 -->

