# Design DNA Analysis (14 sections)

Use short bullet points. Tag values [SEEN] / [ESTIMATED] (+ confidence) / [ASSUMED].

## Contents
1 Style identity · 2 Layout · 3 Position map · 4 UX principles · 5 Typography · 6 Color · 7 Texture/effects · 8 Imagery · 9 Components · 10 Motion · 11 Spacing · 12 Responsive · 13 Accessibility/performance · 14 Copy pattern

## 1. Style identity
- Main style and any secondary style, using proper names. Examples: Swiss / International Typographic, Editorial / Magazine, Neo-Brutalism, Brutalist, Minimalism, Bento Grid, Glassmorphism, Neumorphism, Claymorphism, Skeuomorphism, Retro / Vintage, Y2K, Vaporwave, Cyberpunk, Bauhaus, Art Deco, Memphis, Maximalism, Dark Luxury, Corporate Flat, Material, Paper Collage, Halftone / Risograph, Kinetic Typography, Aurora Gradient, Grainy Gradient.
- Mood in 3 words, and the emotion it creates in the visitor.
- Era or cultural reference (e.g. "70s print poster", "2000s CRT TV").
- What makes it feel premium, playful, serious or rebellious?

## 2. Layout and structure
- Page type and section order, top to bottom.
- Hero type: split, full-bleed, centered, asymmetric, text-only, image-led, scene-based.
- Grid: number of columns, gutters, container max-width, margins; symmetric or deliberately broken/asymmetric; which elements sit on column edges.
- Section patterns: marquee, zigzag, card stack, sticky stacking cards, bento, horizontal scroll, pinned scroll, accordion, carousel, masonry, timeline, split-screen, overlay, etc.
- Visual flow: F-pattern, Z-pattern, center-out, diagonal.
- Alignment rules (left/right/center) and anything that deliberately breaks them.

## 3. Position map (be exact)
For EVERY visible element, on a 12-column grid and in % of the viewport, desktop 1440 x 900:

| Element | Columns (start-end) | Left % | Top % | Width % | Height % | Layer (z) | Anchored to |
|---|---|---|---|---|---|---|---|

- Describe overlaps precisely, e.g. "portrait cutout overlaps the giant headline: headline behind (z=1), portrait in front (z=2), portrait's top edge 8% above the headline baseline."
- Mark anything that bleeds off screen, and by how much.
- Give the same map for mobile 390 x 844. If the reference has no mobile view, mark all of it [ASSUMED].

## 4. UX and design principles
For each principle found: name it, say where it appears, say why the designer used it. Look for: visual hierarchy, contrast, white space, Gestalt (proximity, similarity, figure-ground, continuity), Fitts's Law, Hick's Law, Von Restorff effect, rule of thirds, golden ratio, scale contrast, repetition and rhythm, progressive disclosure, scroll storytelling, affordance, consistency, social proof, anchoring, primary CTA visibility.

## 5. Typography
- Each typeface: classification (grotesk, neo-grotesque, humanist, serif, slab, mono, condensed display, script), best identification, and 2-3 free Google Fonts alternatives, tagged [ESTIMATED].
- Type scale in px for desktop and mobile per role: display, H1, H2, H3, body, caption, label, nav.
- Per role: weight, case, letter-spacing, line-height, max line width in characters, alignment.
- Special treatments: gradient text, outlined text, text over image, mix-blend-mode, oversized cropped text, rotated text, vertical rails, marquees.

## 6. Color system
- Palette in HEX with a role each: background, surface, primary text, secondary text, accent, border, overlay, hover. Tag each [SEEN] or [ESTIMATED].
- Proportions (e.g. 60-30-10).
- Gradients: type, angle, color stops with positions, opacity.
- Contrast ratios for main text/background pairs, and WCAG AA pass/fail.
- Dark or light theme; whether a single-background rule is followed.
- Image color treatment: full color, B&W, duotone, tinted, halftone, high contrast.

## 7. Texture, effects, depth
- Grain/noise (opacity, size), blur, glass (blur radius, background opacity, border), shadows (x, y, blur, spread, color, opacity), glows, strokes, borders, border-radius values, blend modes, masks, clipping shapes, gradient overlays.
- Where depth comes from: layers, shadows, scale, blur or overlap.

## 8. Imagery and assets
List every image, icon, illustration and graphic:

| Asset | What it shows | Role in layout | Aspect ratio | Treatment | Placement | Needs replacing? |
|---|---|---|---|---|---|---|

- Photography style: lighting, angle, framing, background, subject distance, mood.
- Icon style: line, filled, duotone, stroke width, corner style.

## 9. Components
For each (navigation, buttons, cards, badges, tags, inputs, accordions, footer, social links, dropdowns): shape, size, padding, border-radius, border, background, text style, and default / hover / active / focus / disabled states. Tag unseen states [ASSUMED].

## 10. Motion and interaction (mostly [ASSUMED])
State clearly what the image shows vs. what you infer.
- Page load sequence: order, delay, duration, easing.
- Scroll behavior: parallax speed per layer, pinned sections, reveal-on-scroll, scroll-linked effects, smooth scrolling.
- Hover/cursor effects, marquee speed and direction, state transitions.
- Give values: duration in ms, easing (e.g. cubic-bezier(0.22, 1, 0.36, 1)), stagger delay, distance in px.
- Respect prefers-reduced-motion.

## 11. Spacing system
Base unit (4px or 8px), section padding top/bottom, gaps between elements, card padding, container width, for desktop and mobile.

## 12. Responsive behavior
Breakpoints (mobile, tablet, desktop). How the grid collapses, what stacks, what hides, how type scales, how hero and nav change on mobile.

## 13. Accessibility and performance
Contrast problems, tap targets under 44px, missing focus states, animation risks, heavy images/effects. Suggest fixes that keep the look.

## 14. Copy and content pattern
Text per section (count lines and words), tone of voice, headline pattern, CTA wording pattern, use of numbers/labels/metadata. Describe the PATTERN only, never copy the actual words.
