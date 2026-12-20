# Output package (Step 3)

Deliver these sections with these exact headings, in this order.

## A. STYLE CARD (10 lines max)
Style name, mood words, palette (hex), fonts, grid, key effects, motion level, and the 3 things that make this reference special.

## B. POSITION MAP
The full table from analysis section 3, for desktop and mobile.

## C. MASTER BUILD PROMPT
One structured prompt, ready to paste into the user's AI builder, written as direct instructions, in a code block. Skeleton:
1. Goal and context (what we're building, for whom)
2. Design language and brand rules (style name, mood, what to avoid)
3. Tech and tools (framework, CSS approach, libraries, fonts to load)
4. Layout and grid (columns, container, breakpoints)
5. Section-by-section build: for each section, content slots, exact positions, sizes, type roles, colors, effects, component details
6. Layering and z-index order
7. Motion and interaction spec with numbers
8. Responsive rules for tablet and mobile
9. Assets: what to use, where each goes, placeholders to use until real ones arrive
10. Accessibility and performance rules
11. "Do not" list (do not center text, do not add colors outside the palette, do not change the layout, do not add extra sections, do not use default purple gradients, etc.)
12. Acceptance checklist the builder must confirm at the end

Use exact numbers (px, %, hex, ms) instead of "big", "soft", "modern". Use the user's content wherever given, clearly marked placeholders elsewhere.

## D. IMAGE PROMPTS
Only for assets that need to be created or replaced. For each, give a ready-to-use image-generation prompt covering: subject, pose, framing and crop, camera angle and lens feel, lighting, background (for cutouts use a flat chroma-key color not used anywhere else on the site, and state its hex), color treatment, grain/texture, aspect ratio, resolution, and a negative list (no text, no watermark, no extra fingers, no distorted hands, no logos). Also give file name, format (PNG with transparency, JPG, SVG) and size per asset.

Include when relevant:
- **AI Person Prompt**: a fictional, non-real person matching the reference's photography style and pose. Never based on a real individual.
- **Photo Adaptation Prompt** (user uploads their own photo): must state: keep my face, features, skin tone and identity exactly unchanged; only adjust lighting, color treatment, crop and background; output a clean cutout on a flat chroma-key background; match the reference's lighting direction and contrast.
- **Object and Scene Prompts**: props, textures, backgrounds, icons or layered scene elements, each as a separate image with a fixed canvas size and fixed anchor position so layers line up when stacked.
- **Texture Prompts**: grain, paper, halftone overlays.

## E. ASSET SWAP TABLE

| Reference asset | Replace with | Source (my photo / AI-generated / placeholder / stock) | Prompt or file needed | Status |
|---|---|---|---|---|

## F. MOTION SPEC
Separate from the build prompt so the user can paste it second. A numbered list of every animation with trigger, target, properties, duration, easing, delay and stagger.

## G. QUESTIONS FOR ME
Only still-unanswered questions, max 5, each with a suggested default so the user can reply "go with defaults".
