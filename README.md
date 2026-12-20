# 🧬 Design DNA

**Copy the look of any UI. Not the content.**

Design DNA is a Claude skill that reads a screenshot of a website or app and pulls out its *design DNA*: layout, grid, exact positions, fonts, colors, spacing, effects and motion. It then writes a precise, copy-paste build prompt so your AI builder (Lovable, Bolt, v0, Cursor, Gemini, Claude Code...) can recreate the same look and feel with **your** content and brand.

> Builder AIs fail on "modern, soft, big". They succeed on "72px, #0F0F0F, 12-column grid, 24px gutters". Design DNA turns what you see into exact numbers.

## What it does

1. **Intake check**: looks at your image(s), says what's clear, what's missing, and asks at most 5 questions.
2. **Design DNA analysis**: 14 sections, from style identity and grid to typography, color, effects, components, motion, spacing, responsive and accessibility.
3. **Output package**, ready to paste:
   - **A. Style Card**: the whole look in 10 lines
   - **B. Position Map**: every element on a 12-column grid, in % of the screen, desktop and mobile
   - **C. Master Build Prompt**: one structured prompt for your AI builder
   - **D. Image Prompts**: for any photos, objects or textures you need to generate
   - **E. Asset Swap Table**: what replaces each asset from the reference
   - **F. Motion Spec**: every animation with duration, easing and delay
   - **G. Questions for Me**: what's still open, each with a default
4. **Verify and fix loop**: upload a screenshot of what your builder made, and it lists every difference (ranked High / Medium / Low) plus a Fix Prompt. Repeat until it matches.

Every value is tagged honestly: `[SEEN]`, `[ESTIMATED]` (with confidence) or `[ASSUMED]`, so you know what came from the image and what's a guess (hover states, animation and mobile layout can't be seen in a static image).

## Install

**Claude.ai / Claude desktop**: download [`design-dna-prompt-builder.skill`](design-dna-prompt-builder.skill) and upload it under *Settings → Capabilities → Skills*.

**Claude Code**: copy the skill folder into your skills folder:

```powershell
git clone https://github.com/<your-username>/design-dna.git
Copy-Item -Recurse design-dna\design-dna-prompt-builder "$HOME\.claude\skills\"
```

## How to use

Drop a screenshot in the chat and say something like:

- "Recreate this hero for my portfolio, I'm using Lovable."
- "Give me the design DNA of this landing page."
- "Build something like this with my own content."
- "Here's what Bolt made vs the reference. Why doesn't it match?"

You don't need to say "prompt" or "design DNA". The skill triggers on its own.

## Ground rules it follows

- **Copies design, never content**: layout, spacing, style and motion yes; logos, brand names, copy, illustrations and owner photos no. Those get replaced with yours or placeholders.
- **Never recreates a real person's face**: you get a prompt to adapt your own photo, or a fictional person in the same pose.
- **Your brand wins**: if you give brand guidelines, they override the reference, and every conflict is listed.

## Files

```
design-dna-prompt-builder/
├── SKILL.md                         # main workflow
└── references/
    ├── design-dna-analysis.md       # the 14-section analysis
    ├── output-package.md            # sections A to G
    └── edge-cases.md                # people, logos, unknown fonts, 3D, tool limits...
design-dna-prompt-builder.skill      # packaged skill, ready to upload
```

## License

MIT
