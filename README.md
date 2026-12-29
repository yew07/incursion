# Incursion

**A second Earth appears in the sky. Scroll, and it comes closer. Scroll back, and it never happened.**

[![Two Earths colliding, their crusts cracking into lava](preview.jpg)](https://yew07.github.io/incursion/)

### [Open the live site →](https://yew07.github.io/incursion/)

Incursion is an interactive 3D story about two worlds colliding. Your scroll position controls everything: the approach, the impact, the black hole and the silence afterwards.

## What you can do

| | |
|---|---|
| **Scroll** | Move time forwards or backwards |
| **Drag** | Look around |
| **Tap an Earth** | Strike it with a meteor |
| **Hold them apart** | Push the planets away until you tire |
| **From the ground** | Watch from a New York avenue as traffic stops and the power fails |
| **Choose an Earth** | Mirror, Verdant, Frozen or Burnt |
| **Sound** | Turn on the soundtrack, generated live in the browser |
| **Play** | Sit back and let it run |

## Run it locally

There is nothing to install or build. The whole site is one file.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

You need WebGL 2 and an internet connection, because the 3D library, fonts and Earth maps load from the web.

## How it's made

- [Three.js](https://threejs.org) for rendering, with custom GLSL shaders for the lava, fire, atmosphere and black hole
- The Web Audio API for sound, with no audio files
- Plain HTML, CSS and JavaScript, hosted on GitHub Pages

Picture quality drops automatically on slower devices, and camera shake and flashes are reduced for visitors who prefer less motion.

## Credits

- Earth maps: [Solar System Scope](https://www.solarsystemscope.com/textures/) (CC BY 4.0), as adapted for the Three.js examples
- Typefaces: [Anybody](https://fonts.google.com/specimen/Anybody) and [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk)
