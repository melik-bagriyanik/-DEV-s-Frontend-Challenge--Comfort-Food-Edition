# Çay & Simit — DEV Frontend Challenge: Comfort Food Edition

Two submissions for [DEV's Frontend Challenge: Comfort Food Edition](https://dev.to/challenges/frontend), both built around the same comfort food: a tulip glass of Turkish tea and a sesame bread ring.

For me, comfort food isn't a dish — it's a ritual. **Çay** (Turkish tea) brewed dark, served on a red-and-white saucer with two sugar cubes, and a **simit** from the bakery on the corner. It's breakfast, it's a work break, it's what you're handed the moment you walk into someone's home in Türkiye.

| | Prompt | Entry |
|---|---|---|
| 🎨 | **CSS Art** | [`index.html`](index.html) — an interactive tea scene painted entirely in CSS |
| 🫖 | **Perfect Landing** | [`landing/index.html`](landing/index.html) — *Demlik*, a landing page for a tea house that doesn't exist |

Both are **single HTML files**. No frameworks, no build step, no dependencies, no images — every pixel is gradients, shadows, masks and clip-paths.

---

## 🎨 CSS Art — *Çay & Simit*

![The teapot pouring tea into the glass](preview-pour.png)

A photorealistic tea break, drawn with nothing but HTML and CSS. **No images, no SVG, no data-URIs, no icon fonts.**

When the page loads, a porcelain teapot floats in, tilts, and **pours the tea in front of you** — the glass fills from empty, the level speeding up through the narrow waist and slowing in the wide bulb, exactly like a real pour. Only when the teapot leaves does the steam start to rise.

Then the scene becomes a playground. Each prop announces itself with a label and a leader line, and keeps glowing until you've tried it:

![The finished scene with its interactive call-outs](_preview.png)

| Click | What happens |
|---|---|
| 🧊 **Sugar cube** | Tumbles through a real parabolic arc, plops through the glass mouth, rings the surface, and fizzes as it dissolves |
| 🥄 **Spoon** | Lifts off the saucer, dips into the glass, stirs while the surface swirls, and settles back |
| 🥯 **Simit** | Shakes and sheds sesame seeds onto the table |
| ⟳ **Brew again** | Re-brews everything from the empty glass |

Moving the pointer tilts the whole scene in subtle 3D.

**JavaScript never animates anything.** It's a ~40-line orchestrator that toggles classes; every movement above is CSS keyframes. With JS off — or `prefers-reduced-motion` on — you simply get the finished, steaming still life.

### The techniques worth stealing

- **The glass wall is real geometry.** Two polygons sampled from Bézier curves (outer wall, inner wall) are subtracted with `clip-path: polygon(evenodd, …)`, leaving just the glass *flesh*. A second even-odd pair makes the dark band where the tea touches the wall.
- **One clock for the whole opening.** Teapot in → pour → fill → teapot out → steam up all share a **single 9-second duration**; each element encodes its own action window as keyframe percentages. Perfect sync, zero JavaScript timing code.
- **The fill obeys volume.** The tea level's keyframes are sampled from the same polygon as the silhouette, so the surface accelerates through the waist and slows in the bulb. The stream inside the glass shrinks with a synchronized `scaleY`, always ending exactly at the rising surface.
- **The simit's spiral twist.** Seven `repeating-conic-gradient` strips, each masked to a thin radial band, with the conic phase advancing as the radius grows — ridges that shift angle with radius read as a rolled, twisted dough. Plus **325 sesame seeds** and ~120 crust bubbles as layered `box-shadow`s.
- **It lies flat on the table.** A `scaleY(.54)` perspective squash, a second copy of the ring cut to its bottom half for the visible front crust, and a dark crescent inside the hole for the far inner wall.
- **Sugar physics without math.** A genuine parabola from two composed animations: linear X on the button, gravity-eased Y on the cube inside it.
- **Depth of field.** A masked `backdrop-filter` strip near the horizon blurs the café background while the subject stays sharp — the CSS version of a wide aperture.
- **The finishing pass.** A color grade (vignette + warm lift) and a faint film-grain overlay, like a photograph.

---

## 🫖 Perfect Landing — *Demlik*

![The Demlik landing page in light mode](landing/preview-light.png)

**Demlik** — the word means *teapot* — is a çay evi that exists only in my head: four tables, one wood stove, a cat named Poğaça, and Black Sea tea brewed the slow way. The page tries to feel the way those places feel: warm, unhurried, a little playful.

The hero illustration (glass, saucer, steam, bread ring) is pure CSS, and the page opens with a choreographed entrance — copy rising line by line, the glass filling with tea, steam starting only after the pour, an underline drawing itself beneath the headline.

![The same page in dark mode](landing/preview-dark.png)

### Highlights

- **Accessibility first** — landmarks, skip link, `:focus-visible` everywhere, an hours table with `caption`/`scope`, form errors in a `role="alert"` region wired with `aria-describedby` + `aria-invalid`, success in a polite `role="status"` region, `aria-pressed` on the theme toggle, `role="list"` where markers are removed, and focus returned to the toggle when Escape closes the mobile menu.
- **Contrast checked, not assumed** — button and badge foregrounds are theme tokens (`--on-brand`, `--on-accent`) so text clears WCAG AA in *both* palettes.
- **Pausable motion** — the auto-scrolling ticker pauses on keyboard focus, not just hover (WCAG 2.2.2), and every animation is disabled under `prefers-reduced-motion` with end-states baked into the base styles.
- **Three-layer theming** — system preference by default, an explicit `data-theme` override from the toggle, `localStorage` to remember it, and a smooth cross-fade between them.
- **Progressive enhancement** — scroll-driven parallax via `animation-timeline: scroll()` behind `@supports`, so Firefox and Safari simply see the static composition.
- **Bilingual by design** — every dish is named in English with its Turkish original beneath, and those originals carry `lang="tr"` so screen readers switch pronunciation instead of mangling them.

---

## Running it

No install, no build. Open either file in a browser:

```bash
git clone https://github.com/melik-bagriyanik/-DEV-s-Frontend-Challenge--Comfort-Food-Edition.git
cd -DEV-s-Frontend-Challenge--Comfort-Food-Edition

# CSS art
start index.html          # Windows   (macOS: open · Linux: xdg-open)

# Landing page
start landing/index.html
```

Or serve the folder if you prefer a local server: `npx serve .`

**Browser support:** built and verified in Chromium. Firefox and Safari get the full composition; only the hero's scroll-driven parallax (a progressive enhancement) is skipped there.

## What's in here

```
index.html              CSS art — the interactive tea scene
SUBMISSION.md           DEV post draft for the CSS Art prompt
preview-pour.png        Art: mid-pour
_preview.png            Art: finished scene with call-outs
cover.png               Art: DEV cover image (1000×420)

landing/
  index.html            Landing page — Demlik
  SUBMISSION.md         DEV post draft for the Perfect Landing prompt
  preview-light.png     Landing: light mode
  preview-dark.png      Landing: dark mode
  cover.png             Landing: DEV cover image (1000×420)
```

## Credits

Everything here is original work written for this challenge — no third-party code, assets or images. The landing page loads one webfont ([Fraunces](https://fonts.google.com/specimen/Fraunces), SIL Open Font License) from Google Fonts; the CSS art uses system fonts only.

Built with the help of [Claude Code](https://claude.com/claude-code), as permitted by the challenge rules.

## License

[MIT](LICENSE) — do what you like with it, a credit is always appreciated.

*Afiyet olsun!* 🫖
