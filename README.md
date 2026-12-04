# Browser tools

Four file tools that do their work in the browser tab. Nothing is uploaded: there is no
backend, no account and no API key. Each tool is its own React app with its own build,
deployed as a static site on its own subdomain.

| Tool | What it does | Live | Source |
| --- | --- | --- | --- |
| **QUIRE** | Markdown editor with a typeset preview. Exports a real PDF with selectable text and working links, laid out with pdf-lib instead of a screenshot of the page. | [quire.madebygio.dev](https://quire.madebygio.dev) | [`quire/`](./quire) |
| **Folio** | PDF toolkit: merge, split, compress, images to PDF and PDF pages to images, with pdf-lib and pdf.js. | [folio.madebygio.dev](https://folio.madebygio.dev) | [`folio/`](./folio) |
| **Transmute** | File converter: PDF and Word, images between PNG, JPG, WebP, GIF and PDF, and CSV, TSV and JSON. | [convert.madebygio.dev](https://convert.madebygio.dev) | [`transmute/`](./transmute) |
| **SIGNAL** | QR codes for links, Wi-Fi and contact cards, with a logo and styling, plus nine barcode formats. Exports PNG and SVG. | [qr.madebygio.dev](https://qr.madebygio.dev) | [`signal/`](./signal) |

<table>
  <tr>
    <td width="50%"><a href="./quire"><img src="quire/docs/screenshot.png" alt="QUIRE: Markdown on the left, the typeset preview on the right"></a><br><b>QUIRE</b></td>
    <td width="50%"><a href="./folio"><img src="folio/docs/screenshot.png" alt="Folio: the PDF toolkit with a list of files to merge"></a><br><b>Folio</b></td>
  </tr>
  <tr>
    <td width="50%"><a href="./transmute"><img src="transmute/docs/screenshot.png" alt="Transmute: a queue of files with their target formats"></a><br><b>Transmute</b></td>
    <td width="50%"><a href="./signal"><img src="signal/docs/screenshot.png" alt="SIGNAL: a styled QR code with a logo in the middle"></a><br><b>SIGNAL</b></td>
  </tr>
</table>

## Run one locally

```bash
cd quire
npm install
npm run dev
```

`npm run build` writes static files to `dist/`, which any static host can serve. Each
folder's README covers its libraries, limits and deployment.

## Shared conventions

- React 19, Vite and Tailwind CSS v4
- `lucide-react` icons
- Self-hosted variable fonts, so type looks the same offline and on first paint
- Heavy libraries (pdf-lib, pdf.js, the Word converters) load only when a feature needs them

Built by [Giorgi Giorgashvili](https://madebygio.dev).
