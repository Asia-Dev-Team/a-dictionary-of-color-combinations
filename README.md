# A Dictionary of Color Combinations — Sanzo Wada's

[![A Dictionary of Color Combinations](og-image.png)](https://asia-dev-team.github.io/a-dictionary-of-color-combinations/gallery.html)

348 color combinations (2, 3 and 4 colors) from Sanzo Wada's *A Dictionary of Color Combinations*, packaged as an **agent skill** plus a **visual gallery**.

**Gallery:** https://asia-dev-team.github.io/a-dictionary-of-color-combinations/gallery.html

## What's inside

| File | Purpose |
|---|---|
| `SKILL.md` | Instructions for the agent: how to pick, combine and deliver colors |
| `colors.md` | Index of all 159 colors: name, HEX, and the combinations each appears in |
| `set-01.md` … `set-10.md` | The 348 combinations, numbered #1–#348, colors in original order (left → right) |
| `index.html`, `favicon.svg`, `apple-touch-icon.png`, `og-image.png` | Site root redirect, icons and link preview image for the gallery |
| `gallery.html` | Standalone page: search by number, name or HEX, filter by color count, find combinations nearest to any color, click a swatch to copy its HEX |

The agent reads only `SKILL.md` up front and opens the color index or a single set on demand, so the full dictionary never has to sit in context.

## Install

**Claude Code** (personal skill, available in all projects):

```bash
git clone https://github.com/Asia-Dev-Team/a-dictionary-of-color-combinations.git ~/.claude/skills/a-dictionary-of-color-combinations
```

Start a new session — the skill loads at session start. Invoke it explicitly with `/a-dictionary-of-color-combinations`, or just ask for colors.

**Other agents** that support the `SKILL.md` format: clone the folder into that agent's skills directory.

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
