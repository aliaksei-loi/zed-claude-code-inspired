# Claude Paper — a Zed theme

A theme for Zed inspired by the warm paper aesthetic of Claude.ai and Claude Code. Cream surfaces and soft coral in light mode; warm charcoal in dark mode. Coral accents are reserved for things that genuinely need attention — cursor, links, syntax tags, emphasis — so the editor stays calm.

Two variants ship in this extension:

- **Claude Paper Light** — warm off-white background (`#faf9f5`), warm dark text, coral accent (`#c96442`).
- **Claude Paper Dark** — warm charcoal background (`#262624`), cream text, soft coral accent (`#d97757`).

> Not affiliated with Anthropic. "Claude" is a trademark of Anthropic, PBC. This theme is a community work inspired by their visual style.

## Install from the Zed extension store

1. Open the command palette (`⌘⇧P`) and run `zed: extensions`.
2. Search for `Claude Paper`.
3. Click **Install**.
4. Open the theme selector (`⌘K ⌘T`) and pick **Claude Paper Light** or **Claude Paper Dark**.

## Install as a dev extension

1. Clone this repo locally.
2. In Zed: `zed: install dev extension` from the command palette.
3. Select this folder.
4. Pick the theme from `⌘K ⌘T`.

## Auto-switch with system appearance

Add this to `~/.config/zed/settings.json` to follow your OS appearance:

```json
{
  "theme": {
    "mode": "system",
    "light": "Claude Paper Light",
    "dark": "Claude Paper Dark"
  }
}
```

## License

[MIT](./LICENSE)
