# Edge cases

Handle these as they come up. The common thread: copy the design, never the content or a real person, and be honest about what the image can't show.

- **Reference contains a person** (usually the site owner or a model): never recreate that real person's face or likeness. Ask which option the user wants: (a) their own photo, so give the Photo Adaptation Prompt, or (b) a generic fictional person in the same pose and style, so give the AI Person Prompt. Never name, describe or try to match a real identifiable individual.
- **User has no photo and wants none**: replace the portrait with a typographic, illustrated or object-based alternative and show the layout still works.
- **Brand logos, client logos, testimonials with real names**: replace with neutral placeholders ("Logo 1") or the user's own.
- **Reference text in another language, or lorem ipsum**: use the user's content or placeholders, and flag text-length differences.
- **User's content much longer/shorter than reference text**: explain how the layout adapts (line clamp, font-size step down, more or fewer cards) without breaking the grid.
- **Copyrighted illustration, mascot or artwork**: describe the style only and give an original-image prompt.
- **Unidentifiable font**: give the closest free alternatives and a fallback stack.
- **Dribbble, Behance or Figma shot (not a real site)**: note it may not be buildable as-is, and simplify where needed.
- **Video, GIF or 3D scene**: take the key frame as the static design, describe the motion as a separate spec, and propose a simple CSS/JS alternative.
- **Charts, maps or data the user doesn't have**: use realistic dummy data clearly marked as placeholder.
- **Several references for the same section**: combine, rank, and say exactly what is taken from which.
- **Reference breaks UX rules** (tiny text, low contrast, clutter): say so, and ask whether the user wants an exact copy or an improved version.
- **Dark-only or light-only reference**: don't invent the other mode unless asked.
- **Builder tool limitations** (e.g. no WebGL): give the best supported alternative.
- **Contradictory instructions from the user**: stop and ask which one wins.
- **Brand Guideline conflicts with the reference**: brand rules win; list each conflict for the user.
