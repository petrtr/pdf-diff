# PDF Diff Browser Only

A simple browser-only tool for comparing two PDF files visually.

The app renders PDF pages directly in the browser and highlights visual differences using color-coded overlays. It works without a backend: PDF files are processed locally in the user's browser and are not uploaded to any server.

## Features

- Compare two PDF files directly in the browser
- No backend required
- Page-by-page comparison
- Compare all pages automatically: `1 ↔ 1`, `2 ↔ 2`, `3 ↔ 3`
- Custom page mapping, for example: `1:1, 2:5, 3:6`
- Color-coded differences:
  - content only in the first PDF
  - content only in the second PDF
  - modified content
- Adjustable diff sensitivity
- Adjustable render scale
- Works with text, images, scans, drawings, and mixed PDF content

## Demo

If hosted with GitHub Pages, the app will be available at:

```text
https://petrtr.github.io/pdf-diff/