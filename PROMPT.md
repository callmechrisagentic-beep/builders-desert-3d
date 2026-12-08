# The Interactive 3D Scene Footer Prompt

Paste into Claude, Cursor, Lovable, Bolt, or v0. Replace the `{{ }}` fields; keep everything else.

---

Build the **last band of a website: an interactive 3D "scene footer"**. Instead of a grey link dump,
the footer ends the page on a living, full-bleed 3D world you can orbit and touch — with brand and
navigation floating cleanly in the upper sky and sculpted interactive 3D landmarks anchored in the
landscape below.

**Brand:** {{BUILDERS — Ship bold spaces, products, and interactive craft from the ground up}}
**Logo mark:** {{A sharp geometric isometric cube / modular emblem (inline SVG, 26 px, never generic circles)}}
**World:** {{Sunlit surreal desert of wind-rippled orange dunes, distant flat-topped red mesas, and a cerulean-to-powder-blue sky with drifting cumulus clouds}}
**5 Interactive 3D Sculptures (travertine stone + brushed bronze, casting real-time shadows):**
1. {{Solar Obelisk (left foreground): tapered stone shaft, bronze apex, orbiting bronze halo ring — hover aligns, click spins ring + sand burst}}
2. {{Stepped Monolith (mid-left): terraced brutalist ziggurat with a levitating bronze-trimmed capstone and sand pouring off its ledge}}
3. {{Desert Astrolabe (center): three interlocking stone & bronze rings with a suspended orb — click triggers damped gyroscopic spin}}
4. {{Travertine Cairn (mid-right): stacked balancing stones topped with a bronze orb — hover floats stones apart, click sways}}
5. {{Portal Arch (right foreground): monumental semi-circular stone arch framing a levitating rotating brushed-bronze solar disc}}
**Atmosphere moods:** {{Daylight (vivid cerulean sky), Golden (low amber sun + long shadows), Dusk (deep indigo twilight + warm bronze highlights)}}
**Links:** {{3 columns × 4–6 links — e.g. Builders / Workshop / Community}}

## Architecture — single self-contained file (Three.js + custom GLSL)

Deliver a clean static site (`index.html` + local `three.module.min.js` or CDN ESM import, zero build
step required, zero external image assets):

1. **Procedural PBR textures (generated once on offscreen canvases):**
   - Weathered cracked travertine stone (`albedo` + `bump` with sedimentary veins and branching cracks).
   - Tileable wind-rippled desert sand (`albedo` + `bump`) draped over a displaced 3D dune mesh.
   - Striated terracotta sandstone for distant flat-topped horizon mesas and foreground boulders.
   - Brushed warm bronze (`metalness: 0.82, roughness: 0.34`) for sculptural accents.
2. **Real 3D Sky Dome Shader (`THREE.BackSide`):**
   - Atmospheric vertical gradient from zenith to hazy horizon + subtle solar glow.
   - Domain-warped FBM fair-weather cumulus clouds drifting smoothly across the sky **behind** the
     mesas and sculptures, leaving 80%+ clear sky behind the white navigation links.
3. **Real-Time 3D Volumetric Sand Wind (never fake weather with flat 2D canvas dots):**
   - **Depth-staggered 3D wind curtains** (6–7 curved planes hugging the dune height at staggered Z
     depths) with a custom GLSL shader: continuous gossamer dune-crest sand ribbons + a periodic
     sweeping volumetric gust every `3.6 s` (with calm breathing room between gusts) passing **both
     behind and directly over** the 3D sculptures, fading softly at grazing camera angles.
   - **Volumetric 3D dust billows** (noise-feathered soft point sprites) riding the gust wavefront.
   - **Continuous 3D pouring sand streams** cascading off the architecture and bending downwind.
4. **True 3D Interactivity:**
   - **Drag anywhere** on the canvas to orbit the 3D camera with smooth damping (clamped safely above
     the dunes; double-click resets view).
   - **Passive pointer move:** gentle 3D camera parallax + subtle cursor-stirred 3D sand particles
     where the pointer sweeps across the dunes.
   - **Raycast every sculpture:** hover lifts/animates with spring physics and shows a minimal frosted
     floating tooltip; click imparts angular/spring velocity + bursts 3D sand grains.
   - **Whisper-minimal bottom HUD:** subtle hint pill bottom-left; frosted lighting-mood switcher
     (`Daylight` / `Golden` / `Dusk`) + manual `Wind Gust` trigger bottom-right that smoothly lerps
     sky, sun direction, shadows, fog, and sand tint in real time.

## Layout & Typography

- **Full viewport:** `height: 100svh; width: 100%; overflow: hidden`.
- **Upper ~40% sky band:** `pointer-events: none` on the wrapper and `pointer-events: auto` only on
  the brand block and link columns, so empty sky passes pointer drag straight through to the 3D world.
- **Left block (max 310 px):** crisp inline-SVG geometric mark + bold tracked wordmark, 1-line
  description (`14 px`), `Follow Us:` + 4 frosted circular social buttons (`backdrop-filter: blur(6px)`).
- **Right block:** 3 balanced link columns (`13 px` semi-bold headers, `13 px` links with `2.0`
  line-height and subtle hover shift + single warm accent `#ffd394`). Subtle text shadow so links stay
  effortlessly legible over clouds and all three lighting moods.
- **Mobile (`≤ 820 px`):** compact 3-column link grid in the upper sky with a light top gradient scrim
  for readability, wider camera FOV (`48°`) framing the central sculptures cleanly below, touch drag
  enabled.

## Guardrails & Verification

- Keep `prefers-reduced-motion: reduce` respected (render static crisp hero frame, no continuous loop).
- Pause `requestAnimationFrame` when off screen via `IntersectionObserver`.
- Never use reserved GLSL ES 3.00 identifiers (`active`, `sample`, `output`) as shader variable names.
- **Verify visually before shipping:** capture desktop (`1440×810`) across 4 timestamps of the gust
  cycle, all 3 lighting moods, and mobile (`390×844`). Confirm zero console/shader errors, zero
  sculpture/text overlap, legible links, and crisp marble detail right through every sand gust.
