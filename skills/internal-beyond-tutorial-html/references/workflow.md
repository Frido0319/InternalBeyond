# Internal Beyond tutorial workflow

This is the reproducible process the skill should follow.

## 1. Inspect the project

Read the finished project sources first.

- `InternalBeyond.html`
- `IB整合版.html`
- `IB压缩版.html`
- `game/game_module.js`

Use the source files to confirm names, labels, and module order. Do not rely on memory.

## 2. Play the flow in a browser

Walk through the interactive project and record the exact sequence that a beginner must follow.

Capture:

- visible button labels
- modal order
- which controls are click-only
- where `Enter` actually matters
- any places that need `Back` / `Next` / `Send`

If a control is not visible in the browser, do not teach it.

## 3. Collect screenshots

Use real screenshots from the repo’s own screenshot set.

Recommended states:

- welcome / landing
- room overview
- Sui dialogue
- Sleep confirmation
- Wardrobe selection
- Story choice
- Tarot reading
- Tea setup
- Tea chat

Keep the filenames stable. The skill should not invent alternate names unless the page itself changes.

## 4. Write the HTML

The tutorial page should stay single-file and local-first.

Use:

- a sticky left navigation
- a top summary that explains the page in one pass
- a compact control table
- one section per module
- a real screenshot gallery
- a click-to-enlarge preview for the screenshots

Keep the language concrete. The tutorial is supposed to tell a user what to click and what button to press next.

## 5. Keep the guidance honest

Prefer the exact control label over a paraphrase.

Examples:

- write `Enter` for Tea chat, not “submit with the keyboard”
- write `Back` / `Next`, not “navigate the dialogue”
- write the actual outfit names and spread names

If the project changes, update the tutorial to match the current UI rather than leaving stale prose.

## 6. Verify

Open the result in a browser and check:

- the table of contents jumps correctly
- screenshots load
- image preview opens and closes
- the page fits desktop and mobile widths
- `index.html` redirects into `tutorial.html`

