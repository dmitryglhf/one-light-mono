# One Light Mono

A minimal Zed theme based on [One Light](https://github.com/zed-industries/zed/tree/main/assets/themes/one) with syntax highlighting stripped away. Code reads as plain black text — like a printed manuscript — while everything else (panels, terminal, gutter, Git indicators) keeps the familiar One Light feel.

![One Light Mono preview](https://raw.githubusercontent.com/dmitryglhf/one-light-mono/main/screenshots/preview.png)

## What's different from One Light

| | One Light | One Light Mono |
|---|---|---|
| Code | Multicolor syntax | `#000000` (black) |
| Comments | Gray (light italic) | Gray (no italic) |
| Strings | Green | Green (unchanged) |
| Modified files | Mustard `#a48819` | Teal `#0184BC` |
| Italics | Used in some scopes | Disabled everywhere |
| Editor / panels / terminal / Git added | Unchanged | Unchanged |

Diff markers, inlay hints, and AI completion previews keep their distinctive colors so they remain readable.

## Install

### From the Zed extensions registry

Once published: open the command palette, run `zed: extensions`, search for **One Light Mono**, install.

### As a dev extension (local)

```sh
git clone https://github.com/dmitryglhf/one-light-mono
```

In Zed: `cmd-shift-P` → `zed: install dev extension` → select the cloned directory.

Then `cmd-shift-P` → `theme selector: toggle` → **One Light Mono**.

## Why

Some people find syntax highlighting noisy. This theme is for them — without giving up the rest of the One Light experience.

## License

MIT — see [LICENSE](./LICENSE).
