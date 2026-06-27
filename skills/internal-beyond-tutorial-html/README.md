# Internal Beyond Tutorial HTML

<p align="center">
  <img src="../../assets/tutorial-shots/welcome.png" width="24%" alt="Welcome">
  <img src="../../assets/tutorial-shots/room.png" width="24%" alt="Room">
  <img src="../../assets/tutorial-shots/sui-dialogue.png" width="24%" alt="Sui dialogue">
  <img src="../../assets/tutorial-shots/tea-chat.png" width="24%" alt="Tea chat">
</p>

> A project-specific Codex skill for turning the Internal Beyond repo into a polished, browser-tested tutorial page.

## What it does

This skill captures the exact workflow used to build `tutorial.html` in this repository:

- read the source HTML and module code first
- verify the real click path in a browser
- record the exact keys that matter
- use real screenshots from `assets/tutorial-shots/`
- write a single-file tutorial with sticky navigation and a screenshot viewer
- keep `index.html` as the zero-delay entry redirect

## Exact control map

| Area | What the user does | What the tutorial must say |
|---|---|---|
| Room | Click the room menu | This is a click-driven interface, not WASD movement |
| Sui | Click through the dialogue buttons | `Back` / `Next` are the important controls |
| Sleep | Confirm twice | The flow is intentionally two-step |
| Wardrobe | Pick an outfit | Show the available clothes, not a summary sentence |
| Story | Choose the story path | Explain the `Next` and start flow in order |
| Tarot | Pick a spread and reader | Keep the spread names visible |
| Tea | Pick drink and dessert, then chat | `Enter` only matters here, in the chat input |

## Output files

- `../../tutorial.html`
- `../../index.html`
- `../../assets/tutorial-shots/*.png`

## References

- [Workflow](./references/workflow.md)
- [Screenshot map](./references/screenshot-map.md)
- [README style](./references/readme-style.md)

