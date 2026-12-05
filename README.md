# A Dictionary of Color Combinations — Sanzo Wada's

[![A Dictionary of Color Combinations](docs/og-image.png)](https://asia-dev-team.github.io/a-dictionary-of-color-combinations/gallery.html)

348 color combinations (2, 3 and 4 colors) from Sanzo Wada's *A Dictionary of Color Combinations*, packaged as an **agent skill** plus a **visual gallery**.

**Gallery:** https://asia-dev-team.github.io/a-dictionary-of-color-combinations/gallery.html

## Install the skill

Only the skill folder is installed — nothing from the website.

**Claude Code** (personal skill, available in all projects):

```bash
curl -fsSL -o skill.zip https://github.com/Asia-Dev-Team/a-dictionary-of-color-combinations/releases/latest/download/a-dictionary-of-color-combinations.zip && unzip -o skill.zip -d ~/.claude/skills && rm skill.zip
```

Start a new session — skills load at session start. Invoke explicitly with `/a-dictionary-of-color-combinations`, or just ask for colors.

**Claude app (claude.ai):** download [a-dictionary-of-color-combinations.zip](https://github.com/Asia-Dev-Team/a-dictionary-of-color-combinations/releases/latest/download/a-dictionary-of-color-combinations.zip) and upload it as a skill.

**Other agents** that support the `SKILL.md` format: unzip the same archive into that agent's skills directory.

## Repository layout

```
a-dictionary-of-color-combinations/   the skill (this is what gets installed)
  SKILL.md                            instructions for the agent
  colors.md                           index of all 159 colors → combination numbers
  set-01.md … set-10.md               the 348 combinations, #1–#348, colors in original order
docs/                                 the gallery website (GitHub Pages)
```

The agent reads only `SKILL.md` up front and opens the color index or a single set on demand, so the full dictionary never has to sit in context.

## Usage examples

- "Pick a 3-color palette for a coffee shop landing page."
- "What goes with #1E90FF?"
- "Give me 3 warm 4-color options as CSS variables."
- "Make a banner using combination #154."

The agent answers with combination numbers, color names and HEX values, suggests roles (background, primary, accent, text), checks text contrast (WCAG), and outputs the format you ask for.

## Credits

- Combinations and color names: Sanzo Wada (1883–1967), *A Dictionary of Color Combinations*, published by Seigensha Art.
- Color data: compiled by Dain M. Blodorn Kim — [dblodorn/sanzo-wada](https://github.com/dblodorn/sanzo-wada), [sanzo-wada.dmbk.io](https://sanzo-wada.dmbk.io/) (MIT). All 348 combinations here were verified against that dataset.

## License

[MIT](LICENSE).
