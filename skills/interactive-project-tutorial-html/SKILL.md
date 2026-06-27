---
name: interactive-project-tutorial-html
description: "Turn any local interactive app, game, or single-file site into a beginner-friendly HTML tutorial with exact controls, real screenshots, sticky navigation, and browser-tested steps. Use this whenever the user wants a walkthrough, how-to-play page, onboarding guide, or interactive manual for a running project."
---

# Interactive Project Tutorial HTML

Create a local-first tutorial page that teaches a beginner how to use an interactive project without guessing.

## Use this skill when

- The user wants a game, app, or single-file site turned into a browser-openable tutorial.
- The user asks for a how-to-play page, onboarding page, step-by-step guide, or interactive manual.
- The user wants exact control names, real screenshots, and a polished HTML output.

## Inputs

- the project source files
- a browser session for verification
- real screenshots of the important states

## Output contract

- one standalone HTML tutorial page
- a simple redirect entry page if the repo already uses one
- a screenshot gallery made from real captured states
- a clear control map that names exact keys and buttons

## Workflow

1. Inspect the source and identify the real interaction model.
2. Use the browser to play the project and record the exact control path.
3. Capture screenshots for the states that a beginner needs to recognize.
4. Write the tutorial HTML with:
   - a hero summary
   - a compact control table
   - a left navigation or section index
   - step-by-step sections
   - a screenshot wall
   - a preview dialog or lightbox
5. Keep the wording concrete and stateful.
6. Verify the result in desktop and mobile browser views.

## Writing rules

- Do not invent controls.
- Use the visible button labels when they exist.
- Make keyboard usage explicit and rare.
- Keep the tutorial action-oriented, not descriptive-only.
- Prefer one HTML file over a multi-step build if the project can support it.

## Verification

- The page opens locally.
- The text matches the actual UI flow.
- The screenshots load and are obviously real.
- The layout survives mobile widths.
- The page has no obvious horizontal overflow.

