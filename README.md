# ጦቢያ · The Hands

A scroll-cinematic showcase page for **Tobia** — an on-device AI agent that runs entirely on an Android phone. No servers. No cloud. No subscription.

**Live:** https://tobia.ai.et/the-hands/ *(or wherever this gets deployed)*

---

## What this is

A single-page visual argument that the product is real, built to be **screen-recorded for TikTok**.

```
index.html      the whole page — HTML, CSS, JS, data. Zero dependencies.
covers/         12 TikTok cover frames (1080×1920) built from the same design system
```

No build step. No npm. No framework. Open the file.

---

## The five money shots

1. **Particle typography hero** — text is sampled to pixels, each sample becomes a particle with spring physics, then it *morphs between words* every 2.4s: `ጦቢያ → TOBIA → 114 → HANDS → OFFLINE → $0`
2. **REC HUD** — corner overlays (`● REC | TOBIA.OS`, live scene label, GPS coords, running clock), SVG film grain, scanline sweep. Makes a website look like footage of a system
3. **The Wall** — 7 rows of tool names drifting at different parallax speeds in opposite directions. Every chip that crosses the vertical centre snaps to solid teal with a glow
4. **Domain spotlights** — giant ghosted Cinzel numerals, scroll-triggered reveals
5. **End card** — pulsing ጦ at 170px, gradient progress bar crawling across the top

---

## Technique notes

- **Scroll engine:** one `requestAnimationFrame` loop reading `scrollY`, eased with `current += (target-current) * 0.09`. Never a scroll listener that writes layout. Animate `transform` and `opacity` only.
- **Reveals:** native CSS `animation-timeline: view()` with `animation-range: entry 4% entry 42%` — runs on the compositor thread, so zero jank. Falls back to `IntersectionObserver` where unsupported.
- **Particles:** canvas 2D, DPR-capped at 2, sampling gap scales with screen size (roughly 1,500–2,500 particles on a phone). No WebGL, no shader compilation, no 40 MB video pretending to be a shader.
- **Reduced motion:** `prefers-reduced-motion` kills the particle morph, the scanline, and every transition — page degrades to a static readable layout.

---

## Filming it

1. Load the page once on WiFi — fonts come from Google Fonts, and offline they fall back to system fonts mid-recording.
2. Screen record at **60fps**.
3. **Slow to 0.5× in the edit.** The parallax wall at half speed is the whole shot.
4. Scroll slowly and unevenly — long pulls, small pauses. Constant speed looks like a bot.
5. Freeze ~0.4s on a morph word. `ጦቢያ` landing is your opening frame.
6. Start recording *before* you scroll, end 2s after the end card. Trim handles.

---

## Design canon

**Heritage Noir** — obsidian ground `#07080C`, velvet teal `#81D1F0`, liquid amber `#FFB77D`. Cinzel display, DM Sans body, JetBrains Mono for identifiers, Noto Sans Ethiopic for Ge'ez. Every English label carries an Amharic companion.

One deliberate deviation: the Ge'ez group labels *lead* the English rather than sitting under it in muted grey. The Amharic is the voice, not the decoration.

---

## The number

**114 tools across 8 domains**, listed honestly on the page. Older marketing copy says 142 — that figure is not backed by the current tool registry and shouldn't be reused on camera until it is.

| Domain | አማርኛ | Tools |
|---|---|---|
| MIND | አእምሮ | 14 |
| HANDS | እጆች | 16 |
| BUILD | ግንባታ | 14 |
| SENSES | ስሜት | 14 |
| VOICE | ድምጽ | 10 |
| REACH | መድረስ | 14 |
| WATCH | ጥበቃ | 15 |
| CARE | እንክብካቤ | 17 |

---

ጦቢያ — forged in Addis Ababa, on a phone.
