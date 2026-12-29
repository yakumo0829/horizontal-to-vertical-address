# Horizontal-to-Vertical Address Tool

[中文](README.md) | **English**

Converts horizontal addresses in Word (.docx) tables into Chinese vertical typesetting: the table layout direction stays completely unchanged (0° rotation) — only the text inside the cells becomes vertical, while numbers and symbols remain horizontal ("horizontal in vertical").

Live demo: <https://horizontal-to-vertical-address.ylcia32.workers.dev>

## Features

- Before/after comparison (same table, same cell positions — only the text direction changes)
- Numbers in addresses (street numbers, postal codes) and floor numbers stay horizontal
- Optional "prepend postal code to the address (remove the line break)"
- Processing results list: numbers inside 【 】 are the horizontally arranged ones
- Fully client-side: files are never uploaded or stored; closing the page clears everything

## How to use

1. Select your `.docx` Word file on the page above.
2. Optionally check "郵遞區號接到地址前面（刪除斷行）" (prepend the postal code to the address).
3. Check the "處理結果" (results) list, then click "下載處理後的 DOCX" (download).

The downloaded file name automatically gets a `_橫向` suffix. Keep a backup of the original file before processing.

## Privacy & security

- All processing happens in your browser (the embedded JSZip opens the .docx, rewrites it, and re-packages it).
- A strict Content-Security-Policy (`default-src 'none'`) is applied — no network requests, no file collection.

## Deploy to Cloudflare

This is a purely static site (`index.html` + `demo.jpeg` + `_headers`), and a `wrangler.jsonc` is included for deploying as Workers static assets:

```powershell
npm install -g wrangler   # or use npx wrangler
wrangler login
wrangler deploy
```

You can also upload the whole folder to Cloudflare Pages. Keep the `_headers` file — it sets the CSP, `Referrer-Policy`, and `X-Content-Type-Options` headers.

## Project structure

| File | Description |
| --- | --- |
| `index.html` | Single-page tool (bundled JSZip v3.10.1 + conversion logic) |
| `demo.jpeg` | Before/after illustration |
| `_headers` | Cloudflare security headers |
| `wrangler.jsonc` | Example Cloudflare Workers deployment config |
| `.assetsignore` | Files excluded at deploy time |

## Notes

- Only `.docx` is supported (not legacy `.doc` or PDF).
- The conversion only adjusts numeric runs inside address paragraphs (marked with 【 】); table grid lines and cell positions are unchanged.
- If processing fails, make sure the file is really `.docx` and try re-saving it with Microsoft Word first.

## License

MIT License (see [LICENSE](LICENSE)). The bundled JSZip is dual-licensed under MIT / GPLv3 — see the notice inside `index.html`.
