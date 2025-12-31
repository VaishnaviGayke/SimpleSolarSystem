Alive Solar System Simulation 🌌

A visually stunning, lightweight solar system simulation built entirely with HTML5 Canvas and Vanilla JavaScript. This project focuses on aesthetic realism, featuring a dynamic Milky Way background, a flowing asteroid belt, and atmospheric lighting effects—all contained within a single file.

✨ Features

Realistic Rendering:

Milky Way Background: A complex, layered CSS nebula effect using radial and linear gradients.

Glowing Sun: Multi-layered radial gradients simulate the corona and intense heat.

Atmospheric Lighting: Planets feature "day/night" sides relative to the sun position.

Dynamic Space Environment:

Asteroid Belt: 400+ individually rotating debris particles between Mars and Jupiter.

Shooting Stars: Randomized meteors with fading trails streak across the screen periodically.

Twinkling Stars: Background stars pulse slowly to simulate atmospheric interference.

Planetary Details:

Saturn's Rings: Angled, semi-transparent rings.

Earth's Moon: A small satellite orbiting Earth independently.

Orbital Paths: Subtle, glowing lines tracing planetary routes.

🚀 Getting Started

No installation, build tools, or local servers are required. This is a client-side simulation.

Prerequisites

A modern web browser (Chrome, Firefox, Edge, or Safari).

How to Run

Download the solar_system.html file (or copy the code into a file with that name).

Double-click the file to open it in your browser.

For the best experience, press F11 to enter Full Screen mode.

⚙️ Customization

You can tweak the physics and visuals by editing the const variables at the top of the <script> tag in the HTML file:

| Variable | Description |
| :--- | :--- |
| `numStars` | Controls the density of the background starfield (Default: 400). |
| `numAsteroids` | Controls how many rocks appear in the belt (Default: 450). |
| `speed` (in `planets` array) | Adjusts the orbital velocity of specific planets. |
| `asteroidBeltStart` | Distance from sun where the asteroid belt begins. |

🛠️ Built With

HTML5 Canvas - For high-performance 2D rendering.

CSS3 - For the deep-space gradient background.

JavaScript (ES6) - For physics logic and animation loops.

📄 License

This project is open source and available for free use. Feel free to modify, distribute, or use it as a screensaver!