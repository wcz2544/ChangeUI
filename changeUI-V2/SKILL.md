---
name: changeUI-V2
description: >-
  Generate an interactive, zero-dependency single-file HTML UI comparison lab
  only when the user explicitly invokes changeUI-V2 (or explicitly asks to
  compare/mix themes, colors, fonts, density, materials, and motion effects in
  an interactive HTML playground before changing project code). Never invoke
  automatically during standard UI edits.
---

# changeUI-V2

An **explicit opt-in interactive UI style lab**. It creates a polished, zero-dependency single-file HTML playground so the user can live-test and compare themes, palettes, neutral tints, fonts, densities, materials, concentric radii, procedural backgrounds, and **high-craft GPU motion effects** across diverse UI components and layouts, then export their chosen configuration as an **AI Delivery Pack (Brief + CSS + diff-only motion recipes)**, complete **CSS Tokens**, **Tailwind v4 `@theme`**, or a shareable **URL Hash link**.

## Trigger Rule (Strict)

- **ONLY generate the HTML lab when the user explicitly invokes `changeUI-V2`** (or specifically asks for an interactive comparison HTML page to test/pick styles).
- This is a standalone skill; do not couple its output or workflow to any other UI skill.
- Never modify the target project's production source files while running `changeUI-V2`.

## Workflow

```text
Task Progress:
- [ ] Step 1: Read target project context (name, nav items, KPIs, sample data, brand color, images if any)
- [ ] Step 2: Copy assets/lab-template.html (and assets/wallpapers/) to a preview path (.ui-lab/changeUI-lab.html + .ui-lab/wallpapers/)
- [ ] Step 3: Inject project-specific labels & sample content into the isolated `<script id="project-config">` (`window.CHANGEUI_PROJECT_CONFIG`) override block — do not edit the core engine script
- [ ] Step 4: Verify no syntax errors / broken layout and present the HTML path clearly to the user
- [ ] Step 5: When the user pastes back their exported AI Delivery Pack / Design Brief / CSS Tokens / Tailwind `@theme`, apply their exact selections verbatim
```

## What the Interactive Lab Lets the User Test

1. **Dual Modes**:
   - **四方案并排 (Compare Mode)**: 4 distinct complete presets side-by-side (`Cool Dark Workbench`, `Pure Neutral Studio`, `Warm Light Editorial`, `Crisp Light SaaS`). Clicking any preset loads it into Lab Mode.
   - **自由混搭 (Lab Mode)**: mix every dimension independently with instant live preview, URL Hash bidirectional sync, and a `重置` (Reset) button driven by `isStateDefault()`.
2. **Diverse Live Testbed (5 Switchable Preview Views)**:
   - **概览 (Overview)**: Hero, KPI cards with sparklines, dual charts (line trend + bar distribution), quick controls with inline-label scrubber, activity timeline, records table, and adaptive media card.
   - **组件 (Components)**: Button matrix (variants/sizes/states), full form kit (text, error validation, search, textarea, select, checkboxes, radios, switches, scrubber, dropzone), alert banners, chips, avatars, progress bars, stepper, accordion, tooltip, and empty state.
   - **数据 (Data & Ops)**: Live searchable/filterable table with row selection & bulk action bar, inspector detail panel, pagination, and contribution heatmap grid.
   - **排版 (Editorial & Media)**: Complete typography scale, blockquote, code block, 3-tier plan comparison cards, and adaptive vector media gallery.
   - **落地页 (Landing)**: Marketing hero with live theme/material/radius readout mock, metrics strip, Bento feature grid showing concentric radii, quotes, and CTA band.
3. **6 Core Style Dimensions & Craft Controls**:
   - **Theme & A11y**: Dark / Light with native `document.startViewTransition()` + single-key `D` hotkey, live **WCAG AA contrast readout** (button + accent text vs surface), plus `prefers-reduced-motion`, `prefers-contrast: more`, and `prefers-reduced-transparency: reduce` fallbacks.
   - **Background & Tactile Textures**: Unified **背景模板库** modal with **22 original zero-dependency procedural templates** across 5 categories (`织物纸感`: `paper`/`linen`/`parchment`/`canvas` + cursor raking light; `光影流体`: `mesh`/`horizon`/`caustics`/`clouds`/`optics`; `几何拓扑`: `dots`/`grid`/`ripple`/`hex`/`topo`; `字符粒子`: `particles`/`asciify`/`glyph-rain`/`starfield`; `复古肌理`: `grain`/`dither`/`scanlines`/`wire-grid`) **+** **11 HD local wallpapers** + custom upload (`34` total options), conditional `动态` / `遮罩` / `模糊` scrubbers, `visibilitychange` + `prefers-reduced-motion` auto-pause, and DPR/pixel-budget capping (`8192px` / `16MP`).
   - **Color & Neutral Tint**: 6 curated presets + Cool / Pure / Warm neutral tint + custom color picker, editable **Hex input**, and native **`EyeDropper` screen color picker** (auto-shown when supported). Derived `--accent-solid` and `--accent-text` use pure-JS **OKLab perceptual color mixing**.
   - **Typography & Density**: Clean Sans / Editorial Serif+Sans / Geometric Tech / Mono-Accented + `tabular-nums`, Compact / Balanced / Airy.
   - **Material & Concentric Radius**: Flat Tonal / Hairline Bordered / Subtle Elevated / Selective Translucent / Borderless Paper + optical concentric radius formula (`--radius-lg: calc(var(--radius) + var(--frame-gap))`) across Sharp (`3px`) / Balanced (`7px`) / Soft (`12px`).
   - **Premium Motion Suite (Collapsible Advanced Drawer + Intensity Slider)**:
     - Spotlight cursor-tracking border & surface glow (cached rects on `pointerenter`)
     - Restrained micro-3D tilt with cached rects
     - Fluid sliding pill indicator (segmented control & tabs)
     - Blur-lift staggered entrance + replay button
     - Magnetic CTA & diagonal sheen sweep
     - Kinetic KPI counter roll-up
     - Ambient subtle single-hue aura background
     - 6 PPT-style page transitions (push / cover / zoom / morph / wipe / fade)
     - Spring Toast, `Ctrl+K` modal, Skeleton toggle & SVG stroke-draw `Copy → Check`
4. **Precision Rail, Snapshots & Multi-Format Export Pack**:
   - Progressive scroll-fade rail mask, conditional control visibility, and custom inline-label **Scrubber** sliders (pointer capture + keyboard arrows).
   - Save up to 4 custom snapshots in `localStorage` + automatic **URL Hash state sync** (skips transient `custom`/`data:` uploads).
   - **复制 AI 交付包** (default primary button: Design Brief + complete CSS Tokens + **diff-only** recipes for currently enabled motion effects).
   - **导出下拉菜单**: Complete CSS Tokens (`:root` with typography, density, material, motion & a11y media queries), **Tailwind v4 `@theme`**, compact **Design Brief**, and **Share URL link**.

## Customization Rules

- Keep the generated HTML **single-file and zero-external-dependency** (no CDN fonts/scripts unless the user asks).
- Inject project overrides strictly inside `<script id="project-config">` (`window.CHANGEUI_PROJECT_CONFIG`) so the core engine remains untouched and error-free.
- Keep the lab clean and restrained: no cheap emoji icons, no bloated pill radii on cards, no muddy heavy drop shadows, no purple-pink AI gradients or chaotic neon vomit.
- Output path:
  - Inside a project workspace: write to `<workspace>/.ui-lab/changeUI-lab.html` (do not touch `src/` or `package.json`).
  - If no project workspace applies: write to `<Artifact Directory>/scratch/changeUI-lab.html`.
- After generating, tell the user:
  1. The clickable `file://` link to open the HTML in their browser.
  2. Remind them to click **「复制 AI 交付包」** (or choose CSS Tokens / Tailwind v4 / Design Brief from the dropdown) once satisfied and paste it back to apply their selected design tokens.
- Template file: [assets/lab-template.html](assets/lab-template.html)

## Handoff When User Returns a Selection

When the user pastes back the exported AI Delivery Pack, Design Brief, CSS Tokens, or Tailwind v4 `@theme`:
- Treat those selections as **authoritative** (do not override their chosen theme, accent, font style, density, material, radius, or motion toggles).
- Apply the chosen tokens, typography, density, material, concentric radius, a11y fallbacks, and motion settings cleanly across the target project while preserving existing functionality and verifying contrast and responsiveness.
