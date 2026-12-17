# Planet – Space Tour Slider

An animated space-themed slider through the Sun, Earth, Mars and Jupiter.

**Live demo:** https://itzsomnath.github.io/Planet-Space-Tour/

## Overview

A landing page for an imaginary space tour. Arrow buttons rotate the current planet out of view and bring in the next one, while the galaxy background turns the other way and the facts panel updates.

## Features

- Four slides: Sun, Earth, Mars and Jupiter
- Counter-rotating planet and galaxy transitions
- Planet facts: description, age, type and radius

## How it works

The slides live in a `model` array. Each click changes the index, rotates the planet by 60° and the galaxy by −60°, swaps the text, and swaps the images halfway through the turn.

## Controls

Use the **←** and **→** buttons.

## Built with

- HTML
- CSS
- JavaScript

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
Planet-Space-Tour/
├── index.html
├── style.css
├── script.js
├── images/
└── README.md
```

## Credits

- Design based on the “Planet” slider by codingminku.
- Planet and galaxy images are used for learning purposes only and belong to their respective owners.

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
