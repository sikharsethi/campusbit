# Campusbit

Free tools for students that run entirely in your browser: merge, split and sign PDFs, compress and convert images, calculate your GPA, run focus sessions and more.

**Your files are never uploaded.** Everything is processed on your device. No sign-up, no account.

**Live:** https://YOUR-DOMAIN

![Campusbit](og.png)

## What is inside (35 tools)

| Group | Tools |
| --- | --- |
| **PDF** | Images to PDF, Merge, Split / Extract, Text to PDF, PDF to JPG / PNG, Rotate and Reorder, Watermark, Sign PDF |
| **Images** | Convert (JPG, PNG, WebP), Compress, Photo Editor (rotate, crop, resize, filters) |
| **Study** | Focus Timer, GPA Calculator, Assignment Planner, Word Counter |
| **Developer** | JSON Formatter, Base64, URL Encoder, UUID Generator, Timestamp Converter, Colour Converter, Text Diff, Regex Tester, Hash Generator |
| **Text** | Case Converter, Line Tools, Markdown Preview, Lorem Ipsum |
| **Utilities** | QR Code Maker, Unit Converter, Citation Generator (APA, MLA), Signature Maker, Password Generator, Percentage Calculator, Loan EMI Calculator |

Also: a Ctrl/Cmd + K search, favorites and recent tools, a "drop a file and we suggest what to do" box, light and dark mode, and a phone layout with a bottom tab bar.

## Privacy

- Files are read and processed in your browser. They are not sent to a server.
- Favorites, recent tools, to-dos and focus streaks are kept in your browser's localStorage, on your device only.
- The page loads libraries from cdnjs and a font from Google Fonts when it opens, so it is not an offline app.

## Run it locally

It is a single static file. No install and no build.

```bash
# option 1: just open the file
open index.html

# option 2: serve it
npx serve .
```

## Deploy

Any static host works (Vercel, Netlify, Cloudflare Pages, GitHub Pages).

```bash
npx vercel          # accept the defaults; framework "Other", no build command, output "."
npx vercel --prod   # live URL
```

After the first deploy, replace both `https://YOUR-DOMAIN/og.png` lines in `index.html` with your real address so the preview image appears when the link is shared.

## Built with

HTML, CSS and vanilla JavaScript, plus these libraries:

| Library | Used for | Licence |
| --- | --- | --- |
| [jsPDF](https://github.com/parallax/jsPDF) | Creating PDFs | MIT |
| [pdf-lib](https://github.com/Hopding/pdf-lib) | Merging, splitting, editing and signing PDFs | MIT |
| [PDF.js](https://github.com/mozilla/pdf.js) | Rendering PDF pages to images | Apache-2.0 |
| [JSZip](https://github.com/Stuk/jszip) | ZIP downloads | MIT or GPL-3.0 |
| [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) | QR codes | MIT |
| [Inter](https://rsms.me/inter/) | Font | SIL OFL |

Check each licence yourself before you redistribute or sell the product.

## Roadmap ideas

- More image tools (resize presets, crop to circle, image to Base64)
- Self-hosted copies of the libraries for better reliability
- Privacy and Terms page
- Accessibility pass and keyboard navigation checks

## Contributing

Issues and pull requests are welcome. Each tool is one function in `index.html`, so a new tool is a small change.

## Licence

<!-- Add the licence you choose here, for example MIT. Without one, others have no permission to reuse the code. -->
