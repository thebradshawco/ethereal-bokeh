# thebradshaw.co - Ethereal Bokeh Hero

A lightweight, zero-dependency generative background featuring soft, ethereal bokeh particles, designed as a modern hero section or digital asset for [The Bradshaw Co.](https://thebradshaw.co). 

![Demo Screenshot](demo.gif)

[**View Live Demo**](https://thebradshawco.github.io/ethereal-bokeh/)

## Overview

This project bypasses heavy 3D libraries (like Three.js) in favor of a highly optimized, purely 2D HTML5 Canvas particle system. By leveraging complex CSS mix-blend-modes and radial gradients, it creates the illusion of deep, out-of-focus light refraction (bokeh) moving organically over a static silver gradient. 

A crisp, resolution-independent typographic overlay utilizing the Inter typeface creates stark contrast against the generative background.

## Features

* **Zero Dependencies:** Built entirely with Vanilla JavaScript, HTML5 Canvas, and CSS3. No external libraries or build tools required.
* **Generative Animation:** Particles are generated with randomized sizes, trajectories, and pulsing opacities, ensuring the background never repeats exactly the same way twice.
* **CSS Blend Modes:** Uses `mix-blend-mode: multiply` and global canvas filters to achieve a rich, color-burned aesthetic against the background.
* **Fully Responsive:** The canvas automatically resizes to fit any viewport window without stretching or distorting the particle density.

## Tech Stack

* **Structure:** HTML5
* **Logic & Animation:** Vanilla JavaScript (`requestAnimationFrame`)
* **Styling & Typography:** CSS3 (Flexbox/Absolute Positioning, CSS Filters)
* **Typeface:** [Inter](https://fonts.google.com/specimen/Inter) (Light 300 & Bold 700)

## Usage

Because this project has no build step, getting it running is immediate:

1. Clone or download this repository.
2. Open `index.html` in any modern web browser.

## Customization

The JavaScript file is built for easy aesthetic tweaking. To harden or soften the edges of the bokeh orbs, locate the following `addColorStop` line in `index.html` and adjust the `0.6` value:

`grad.addColorStop(0.6, ...);`

---
*Designed for thebradshaw.co*