🎆 Happy New Year 2027 — Cinema Edition

An interactive, single-file HTML5 Canvas fireworks celebration featuring a 12.6-second choreographed show, pure dot-pixel spark-matrix typography, a multi-layered city skyline with real-time water reflections, physics-based firework bursts, and synthesized Web Audio sound effects.

✨ Features

12.6-Second Choreographed Show:

0.0s – 2.25s: Center golden rocket launch paired with a dot-pixel countdown (3, 2, 1) in the upper sky.

2.25s – 4.8s: Massive golden chrysanthemum burst surrounded by 6 jewel-toned satellite fireworks, smoke clouds, and shockwave rings.

4.6s – 9.2s: Pure dot-pixel spark-matrix "Happy New Year" and "2027" text that swirls in, twinkles with glow halos, and drifts away as falling embers alongside side bursts.

9.0s – 12.6s: Grand golden willow finale salvo across the skyline.

Pure Dot-Pixel Typography: Samples text onto an offscreen canvas to render every letter and digit as individual glowing sparks with subtle hover jitter and cross-flare sparkles.

Atmospheric Night Scene:

High-DPI responsive canvas rendering with twinkling stars, subtle nebula wash, drifting backlit clouds, and occasional shooting stars.

Dynamic sky illumination flashes reacting to every explosion.

Two-layer city skyline featuring blinking aviation beacons, lit windows, and an illuminated midnight clock tower (12:00).

Real-time rippling water reflections mirroring the city lights, fireworks, sky flashes, and dot-pixel text.

Realistic Physics & Audio:

Gravity, air drag, spark trails, strobes, secondary crackles, internally lit smoke puffs, and expanding shockwave rings.

Optional synthesized Web Audio API booms and crackles (no external audio files needed).

Interactive Controls:

Click / Tap anywhere in the sky to launch custom firework rockets.

Minimal glassmorphic control pill with Pause / Play, Replay, and Sound: On / Off toggles.

🚀 Getting Started

No installation, build tools, or external dependencies are required.

Save the HTML code as index.html.

Double-click index.html to open it in any modern web browser (Chrome, Edge, Safari, Firefox).

(Optional) Click Sound: Off in the bottom-right control pill to enable Web Audio firework effects.

Click or tap anywhere above the skyline to launch your own fireworks at any time.

📁 Project Structure

.
├── index.html   # Complete self-contained HTML, CSS, and Canvas animation
└── README.md    # Project documentation


🛠️ Customization

You can easily customize the animation directly inside index.html:

Change the year or greeting: Locate buildMainTextDots() and update "Happy New Year" and "2027".

Adjust the show duration: Modify the CYCLE constant (default: 12.6 seconds).

Edit firework colors: Update the hex and RGB values inside the PALETTE array.

Tune dot density: Adjust the step value in buildMainTextDots() and buildCountdownDots().

🌐 Browser Compatibility

Works on all modern desktop and mobile browsers supporting HTML5 Canvas, requestAnimationFrame, and the Web Audio API.
