---
name: internal-beyond-tutorial-html
description: "Turn Internal Beyond into a beginner-friendly HTML tutorial with real screenshots, exact click paths, and exact keys. Use this whenever the user wants this repo documented as a local walkthrough, how-to-play page, or browser-tested tutorial, especially for Room, Sui, Sleep, Wardrobe, Story, Tarot, and Tea."
---

# Internal Beyond Tutorial HTML

Build or refresh the project’s standalone tutorial page so a new player can open it locally and learn the real interaction flow without guessing.

## Use this skill when

- The user wants `InternalBeyond.html`, `IB整合版.html`, or `IB压缩版.html` turned into a tutorial page.
- The user asks for a walkthrough, beginner guide, how-to-play page, or screenshot-backed manual for this repo.
- The user wants the final result as a local HTML file with a browser-tested screenshot gallery.

## Source of truth

Read these first:

- `../../InternalBeyond.html`
- `../../IB整合版.html`
- `../../IB压缩版.html`
- `../../game/game_module.js`
- `../../assets/tutorial-shots/`

When the source files disagree, prefer the current finished tutorial behavior and confirm it in a browser.

## Output contract

Produce or update:

- `../../tutorial.html`
- `../../index.html` as a zero-delay redirect into `tutorial.html`
- `../../assets/tutorial-shots/*.png` as real screenshot evidence
- `README.md` or a sibling showcase README if the skill is being published to GitHub

## Workflow

1. Inspect the source files and identify the actual interactive surface.
2. Play through the project in a real browser and record the exact labels, click order, and key presses.
3. Capture real screenshots for each state worth teaching.
4. Write a single-file HTML tutorial with:
   - a sticky left navigation
   - a strong opening summary
   - a compact control table
   - module sections for Room, Sui, Sleep, Wardrobe, Story, Tarot, and Tea
   - a screenshot wall and click-to-enlarge viewer
   - explicit callouts for the one keyboard action that matters: `Enter` in Tea chat
5. Keep the tutorial honest. If a state was not observed in the browser, do not describe it as if it was.
6. Verify the page at desktop and mobile widths before you call it done.

## Project-specific interaction map

- Room: point to the right-side menu buttons and the room scene.
- Sui: document the dialogue layer and the visible `Back` / `Next` buttons.
- Sleep: explain the two-step confirmation flow.
- Wardrobe: list the outfit choices and the click path.
- Story: describe the `Next` flow and the story start path.
- Tarot: name the spread options and the reader / guide-card flow.
- Tea: show drink + dessert selection first, then `Start`, then typing and `Enter` or `Send`.

## Writing rules

- Do not describe this as a WASD game. The main interaction is clicking.
- Use the exact button labels the UI shows.
- Keep the tutorial readable on mobile.
- Use real screenshots only. No mock screenshots, stock imagery, or invented states.
- Keep the HTML self-contained so it can be opened directly from the repo.

## Verification

- Open `tutorial.html` locally.
- Confirm the nav jumps, screenshot previews, and closeable image dialog work.
- Confirm `index.html` lands on the tutorial page.
- Confirm the page has no horizontal overflow at common desktop and mobile widths.
- Confirm the screenshot gallery uses the real files from `assets/tutorial-shots/`.

