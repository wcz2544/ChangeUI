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

An **explicit opt-in interactive UI style lab**. It creates a polished, zero-dependency single-file HTML playground so the user can live-test and compare themes, palettes, neutral tints, fonts, densities, materials, radii, and **high-craft GPU motion effects** across diverse UI components and layouts, then export their chosen configuration as a standalone Design Brief or CSS Tokens.

## Trigger Rule (Strict)

- **ONLY generate the HTML lab when the user explicitly invokes `changeUI-V2`** (or specifically asks for an interactive comparison HTML page to test/pick styles).
- This is a standalone skill; do not couple its output or workflow to any other UI skill.
- Never modify the target project's production source files while running `changeUI-V2`.

## Workflow

```text
Task Progress:
- [ ] Step 1: Read target project context (name, nav items, KPIs, sample data, brand color, images if any)
- [ ] Step 2: Copy assets/lab-template.html (and assets/wallpapers/) to a preview path (.ui-lab/changeUI-lab.html + .ui-lab/wallpapers/)
- [ ] Step 3: Inject project-specific labels & sample content into PROJECT_CONFIG (keep template zero-dependency)
- [ ] Step 4: Verify no syntax errors / broken layout and present the HTML path clearly to the user
- [ ] Step 5: When the user pastes back their exported Design Brief / CSS Tokens, apply their exact selections verbatim
```

## What the Interactive Lab Lets the User Test

1. **Dual Modes**:
   - **四方案并排 (Compare Mode)**: 4 distinct complete presets side-by-side (`Cool Dark Workbench`, `Pure Neutral Studio`, `Warm Light Editorial`, `Crisp Light SaaS`). Clicking any preset loads it into Lab Mode.
   - **自由混搭 (Lab Mode)**: mix every dimension independently with instant live preview.
2. **Diverse Live Testbed (4 Switchable Preview Views)**:
   - **概览 (Overview)**: Hero, KPI cards with sparklines, dual charts (line trend + bar distribution), quick controls, activity timeline, records table, and adaptive media card.
   - **组件 (Components)**: Button matrix (variants/sizes/states), full form kit (text, error validation, search, textarea, select, checkboxes, radios, switches, slider, dropzone), alert banners, chips, avatars, progress bars, stepper, accordion, tooltip, and empty state.
   - **数据 (Data & Ops)**: Live searchable/filterable table with row selection & bulk action bar, inspector detail panel, pagination, horizontal breakdown bars, and contribution heatmap grid.
   - **排版 (Editorial & Media)**: Complete typography scale, blockquote, code block, 3-tier plan comparison cards, and adaptive vector media gallery.
3. **6 Core Style Dimensions**:
   - **Theme**: Dark / Light with live **WCAG AA contrast readout**.
   - **Color & Neutral Tint**: 6 curated presets + Cool / Pure / Warm neutral tint + custom accent color picker (auto-deriving `--accent-solid`, `--accent-text`, and `--accent-soft`).
   - **Typography**: Clean Sans / Editorial Serif+Sans / Geometric Tech / Mono-Accented + `tabular-nums` toggle.
   - **Density**: Compact / Balanced / Airy (updates type sizes, padding, spacing, control heights).
   - **Material & Radius**: Flat Tonal / Hairline Bordered / Subtle Elevated / Selective Translucent / Borderless Paper + Sharp (`3px`) / Balanced (`7px`) / Soft (`12px`).
   - **Premium Motion Suite (Individual Toggles + Intensity Slider)**:
     - Spotlight cursor-tracking border & surface glow
     - Restrained micro-3D tilt with specular sheen
     - Fluid sliding pill indicator (segmented control & tabs)
     - Blur-lift staggered entrance + replay button
     - Magnetic CTA & diagonal sheen sweep
     - Kinetic KPI counter roll-up
     - Ambient subtle single-hue aura background
     - Spring Toast, `Ctrl+K` modal, Skeleton toggle & SVG stroke-draw `Copy → Check`
4. **Snapshots & One-Click Export**:
   - Save up to 4 custom snapshots in `localStorage` to flip back and forth.
   - **复制 Design Brief** (standalone compact structured spec ready to paste back into chat).
   - **复制 CSS Tokens** (ready-to-drop `:root` variables).

## Customization Rules

- Keep the generated HTML **single-file and zero-external-dependency** (no CDN fonts/scripts unless the user asks).
- Keep the lab clean and restrained: no cheap emoji icons, no bloated pill radii on cards, no muddy heavy drop shadows, no purple-pink AI gradients or chaotic neon vomit.
- Output path:
  - Inside a project workspace: write to `<workspace>/.ui-lab/changeUI-lab.html` (do not touch `src/` or `package.json`).
  - If no project workspace applies: write to `<Artifact Directory>/scratch/changeUI-lab.html`.
- After generating, tell the user:
  1. The clickable `file://` link to open the HTML in their browser.
  2. Remind them to click **「复制 Design Brief」** (or **「复制 CSS Tokens」**) once satisfied and paste it back to apply their selected design tokens.
- Template file: [assets/lab-template.html](assets/lab-template.html)

## Handoff When User Returns a Selection

When the user pastes back the exported Design Brief or CSS Tokens:
- Treat those selections as **authoritative** (do not override their chosen theme, accent, font style, density, material, radius, or motion toggles).
- Apply the chosen tokens, typography, density, material, radius, and motion settings cleanly across the target project while preserving existing functionality and verifying contrast and responsiveness.
