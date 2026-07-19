# simple-hub

A personal browser start-page in one HTML file. No build, no server, no
dependencies, no config format. Fork it, edit the HTML, bookmark it.

- **Single file.** `index.html` — everything is in there.
- **No JavaScript framework.** ~15 lines of vanilla JS to stamp the date.
- **Dark mode.** Follows your system.
- **Playful.** Glyphs spin on hover.
- **Respects reduced-motion.**

## Use it

1. Download `index.html` (or clone this repo).
2. Open it in your browser — `file://` works fine.
3. `⌘D` / `Ctrl+D` to bookmark. Drag the tab to your bookmarks bar.

## Customize it

Open `index.html` in any editor. You're looking for four things:

**1. The accent color** — top of the `<style>` block:

```css
--accent: #dc9814;
```

Change to whatever hex you want. It drives hover borders, section headers,
and the glyph tint.

**2. The tiles** — each is a link with a glyph + name + subtitle:

```html
<a class="tile" href="https://example.com/" target="_blank" rel="noopener">
  <span class="glyph">◆</span>
  <span class="label">
    <span class="name">Example</span>
    <span class="sub">Short label</span>
  </span>
</a>
```

Duplicate, edit the URL / name / sub, done.

**3. The sections** — group tiles under `<h2>` headers:

```html
<section>
  <h2>Your Section Name</h2>
  <div class="grid">
    ... tiles here ...
  </div>
</section>
```

Rename freely: `Work`, `Read`, `Watch`, `Ship`, `Personal`, whatever.

**4. Icons** — two flavors, both live at the bottom of `index.html` in a
big HTML comment (search for `TILE LIBRARY`):

- **Unicode glyphs** — `◆ ✦ ▲ ▤ ✎ ✉ ★ ⌂ ⌘ ☁` etc. Fastest to type.
- **Brand SVGs** — copy path data from [simpleicons.org](https://simpleicons.org/).
  Search a brand, click "View SVG", copy the `<path d="...">` attribute,
  paste into the SVG template in the tile library.

## Deploy it (optional)

Drop `index.html` on any static host: Netlify, GitHub Pages, Vercel, an
S3 bucket, a Raspberry Pi. Or just leave it as a local file — that's what
it's designed for.

## Why not [insert other dashboard tool]?

Homepage, Dashy, Homer, Heimdall, Flame — they're all richer than this.
They have configs, drag-and-drop, service integrations, API polling.
`simple-hub` is intentionally the opposite: one file, no config, no
runtime editor, no server. Edit the HTML the same way you'd edit a Word
doc. That's the entire pitch.

## License

MIT — see `LICENSE`.
