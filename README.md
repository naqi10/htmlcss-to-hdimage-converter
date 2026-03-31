# HTML / CSS → HD image converter

A small browser tool that turns a full HTML page (including your CSS, Google Fonts, SVGs, etc.) into a high-resolution PNG or JPG. I built it for my own posts and client work.

## Why this exists

I kept hitting the same wall with online converters and “AI image” tools: paywalls, usage caps, or output that looked **almost** right but not quite—wrong spacing, blurry text, or fonts that didn’t match. I wanted something **predictable** that just renders **my** markup and exports a clean image. This runs locally in the browser: paste HTML, preview, scale up to 4×, download.

## Interface

![Converter UI](img.png)

## How to use

1. Open `converter.html` in a modern browser (Chrome or Edge work well).
2. Paste your complete HTML into the editor.
3. Use **Preview** to check layout, then **Convert to Image**.
4. Pick **PNG** or **JPG**, set **scale** (2× HD up to 4×), and download.

Rendering uses [html2canvas](https://html2canvas.hertzen.com/) (loaded from CDN). Give it a couple of seconds after paste so remote fonts can load.

## Files

| File | Purpose |
|------|---------|
| `converter.html` | The converter app (single file). |
| `index.html` | Example 1080×1080 layout you can paste or adapt. |

## License

Use and modify however you like for personal or commercial work. No warranty—test your own output before publishing.
