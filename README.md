# Happy New Year 2027 — Interactive Fireworks & Dot-Pixel Showcase

A self-contained, responsive **HTML5 Canvas** animation celebrating **New Year 2027**. It features a 12.6-second choreographed fireworks show with physics-based particles, dot-pixel spark typography, a midnight clock tower skyline, real-time water reflections, and interactive tap-to-launch rockets—with zero external dependencies.

---

## Features

* **12.6-Second Choreographed Show:**
  * **0.0s – 2.25s:** Center rocket launch with a dot-pixel countdown (`3, 2, 1`) and a clock tower approaching midnight.
  * **2.25s – 4.1s:** Main golden burst surrounded by 6 satellite rings.
  * **4.1s – 9.5s:** Dot-pixel spark-matrix typography forming **"Happy New Year 2027"** accompanied by side fireworks.
  * **9.0s – 12.6s:** Golden willow finale salvo with drifting embers and water reflections.
* **Dot-Pixel Spark Typography:** Text is sampled onto a pixel grid and animated with smooth assembly, subtle shimmer waves, and drifting fade-outs.
* **Natural Midnight Aesthetic:** Matte charcoal skyline, warm tungsten window lights, calm twilight haze, and three switchable non-neon palettes (**Champagne Gold**, **Warm Ember**, and **Silver Night**).
* **Interactive Controls:** Click or tap anywhere in the sky to launch custom fireworks, scrub the timeline, pause/play, replay, or toggle synthesized Web Audio API sound effects.
* **Fully Responsive:** Adapts to mobile phones, tablets, laptops, and ultra-wide desktops using `100dvh`, safe-area insets, a debounced `ResizeObserver`, and adaptive particle budgets.

---

## How to Run

1. Save the HTML file as **`index.html`**.
2. Double-click **`index.html`** to open it in any modern web browser (Chrome, Edge, Safari, Firefox).
3. No build step, server, or external libraries are required.

---

## Controls & Shortcuts

| Control | Action | Keyboard Shortcut |
| :--- | :--- | :--- |
| **Tap / Click Sky** | Launch a custom firework rocket | — |
| **⏸ Pause / ▶ Play** | Toggle animation playback | `Space` |
| **↻ Replay** | Restart the 12.6s show from the beginning | `R` |
| **🔇 / 🔊 Sound** | Toggle synthesized firework audio (Web Audio API) | `M` |
| **Palette** | Cycle between Champagne Gold, Warm Ember, and Silver Night | — |
| **Scrubber** | Jump to any timestamp in the 12.6s timeline | — |

---

## Customization

You can easily customize the animation by editing the JavaScript constants inside `index.html`:

* **Change the Year or Message:** Update the strings inside `buildPixelWords()` (`"Happy New Year"` and `"2027"`).
* **Modify Color Palettes:** Edit the `THEMES` array (`bgTop`, `bgMid`, `textPalette`, `burstColors`).
* **Adjust Loop Duration:** Change the `CYCLE` constant (default: `12.6` seconds).

---

## Browser Support

Works smoothly in all modern desktop and mobile browsers supporting:
* HTML5 `<canvas>`
* `ResizeObserver`
* Web Audio API *(optional, user-triggered)*
* CSS `backdrop-filter` and `100dvh`

---

## License

Free to use, modify, and share for personal and educational projects.
