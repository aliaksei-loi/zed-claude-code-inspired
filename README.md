# Claude Code Inspired — Zed Theme

A Zed theme inspired by the warm, restrained look of Claude.ai and Claude Code. Cream paper and soft coral in light mode; warm charcoal in dark mode. Coral accents are reserved for things that genuinely need attention (cursor, links, syntax tags, emphasis) so the editor stays calm.

Two variants:

- **Claude Code Inspired Light** — warm off-white background (`#faf9f5`), warm dark text, Anthropic coral (`#c96442`) accents.
- **Claude Code Inspired Dark** — warm charcoal background (`#262624`), cream text, soft coral (`#d97757`) accents.

> Not affiliated with Anthropic. "Claude" and "Claude Code" are trademarks of their respective owners; this theme is a community work inspired by their visual style.

## Install (from the Zed extension store)

1. Open the command palette and run `zed: extensions`.
2. Search for `Claude Code Inspired`.
3. Click **Install**.
4. Open the theme selector (`⌘K ⌘T` on macOS) and pick **Claude Code Inspired Light** or **Claude Code Inspired Dark**.

## Install as a dev extension

If you'd rather run it locally before installing from the store:

1. Clone this repo somewhere stable.
2. In Zed, run `zed: install dev extension` from the command palette.
3. Select this folder.
4. Pick the theme from `⌘K ⌘T`.

## Auto-switch with system appearance

Add this to `~/.config/zed/settings.json` to follow macOS light/dark mode:

```json
{
  "theme": {
    "mode": "system",
    "light": "Claude Code Inspired Light",
    "dark": "Claude Code Inspired Dark"
  }
}
```

## License

[MIT](./LICENSE)
