<div align="center">

# Raia Scrub

**A privacy-first browser tool that removes hidden metadata from JPG, PNG and PDF files.**

Clean your files before you share them. Everything runs locally in your browser, so nothing is uploaded.

<br />

<a href="https://hajir.is-a.dev/raia-scrub/">
  <img src="https://img.shields.io/badge/Live_Demo-Open-3B82F6?style=for-the-badge" alt="Open the Raia Scrub live demo" />
</a>
<a href="https://hajir.is-a.dev/support">
  <img src="https://img.shields.io/badge/Donate-Support_Raia_Scrub-FFDD00?style=for-the-badge" alt="Donate to support Raia Scrub" />
</a>

<br />

<img src="https://img.shields.io/badge/Version-2.0.5-brightgreen?style=flat-square" alt="Version 2.0.5" />
<img src="https://img.shields.io/badge/Status-Active-success?style=flat-square" alt="Status: active" />
<img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />

<br />

<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/JavaScript-Client_Side-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Client-side JavaScript" />
<img src="https://img.shields.io/badge/Privacy_First-Local_Processing-8B5CF6?style=flat-square" alt="Privacy-first local processing" />
<img src="https://img.shields.io/badge/i18n-English_%7C_Bahasa_Indonesia-0EA5E9?style=flat-square" alt="Available in English and Bahasa Indonesia" />
<img src="https://img.shields.io/badge/No_Build_Step-Static_Files-4B0082?style=flat-square" alt="No build step, static files" />

</div>

---

## Features

### Processing

- **Local processing.** Files are read and cleaned inside your browser.
- **Privacy report.** See every metadata field before you scrub a file.
- **Sensitive-field highlighting.** Risky fields such as GPS, device model and author name are marked.
- **One-click scrubbing.** Clean one file, or the whole queue with Scrub All.
- **Before and after preview.** Compare the original image with the cleaned version.
- **Bulk processing.** Work with up to 8 files in one session.
- **ZIP download.** Download all cleaned files in one archive.

### Formats and limits

| Type | Supported |
|---|---|
| Images | `.jpg`, `.jpeg`, `.png` |
| Documents | `.pdf` |
| Queue | Up to 8 files at a time |
| File size | Up to 50 MB per file |

### Interface

- English and Bahasa Indonesia. The default language is English.
- Works on phones, tablets and desktops.
- Keyboard and screen reader friendly.
- Respects the reduced motion setting.
- No account, no sign-up, no installation.

### Privacy

Raia Scrub has no backend. There is no upload endpoint and no database. The app only:

- Reads the files you pick, in browser memory.
- Writes cleaned copies in memory, then lets you download them.
- Stores two small preferences in your browser: the cookie choice (`raia-cookie-consent`) and the language (`raia-lang`). Neither one holds file contents or metadata.

The first page load fetches the libraries and fonts listed under [Credits](#credits). After that, the app can work offline.

> [!WARNING]
> Metadata removal does not guarantee that every hidden data structure is gone. For sensitive files, check the downloaded copy with a trusted metadata tool before you publish it.

### What's new in v2.0.5

- Motion now uses `gsap.matchMedia()`. Users who ask for reduced motion get no animation.
- Every decorative icon is hidden from screen readers.
- Footer updated: copyright line, Privacy, Terms, Connect and Donate links.
- Links moved to `hajir.is-a.dev/raia-scrub`.
- Font loading trimmed to the weights the app uses.
- Spacing uses only the 4 px scale.
- Headings use balanced line breaks.
- Added a high-contrast mode for users who ask for more contrast.
- Processing logic is unchanged from v2.0.4.

---

## Demo

Try the hosted version at **[hajir.is-a.dev/raia-scrub](https://hajir.is-a.dev/raia-scrub/)**.

---

## Installation

Raia Scrub needs no installation. You can use it in two ways.

### Option 1: Use the hosted version

Open **[hajir.is-a.dev/raia-scrub](https://hajir.is-a.dev/raia-scrub/)** in a modern browser.

### Option 2: Run it locally

Clone the repository and serve the folder with a local web server.

```bash
git clone https://github.com/haiere/raia-scrub.git
cd raia-scrub
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

You can also run `npx serve .` (Node.js) or `php -S localhost:8000` (PHP) instead.

> [!NOTE]
> Opening `index.html` straight from disk can work, but a local server gives the most consistent results.

### Requirements

- A modern browser with JavaScript on: Chrome, Firefox, Edge or Safari.
- An internet connection for the first load, because libraries and fonts come from CDNs.

---

## Usage

1. Open Raia Scrub.
2. Pick a language in the header: EN or ID.
3. Drag files into the drop zone, or click it to browse.
4. Read the privacy report for each file.
5. Click **Scrub Now** on one file, or **Scrub All** for the whole queue.
6. Compare the before and after preview, when it appears.
7. Click **Download Cleaned** to save one file, or **Download All ZIP** to save all of them.
8. Click **Clear All** to empty the queue.

> [!IMPORTANT]
> Your original files are never changed. Cleaned copies are made in memory and downloaded separately.

### Limitations

| Area | What to know |
|---|---|
| Proprietary fields | Some vendor-specific fields may not be recognized. |
| XMP and embedded data | Some structures may remain. |
| PDF content | Attachments, scripts, annotations and unusual objects may need a dedicated PDF tool. |
| Image re-encoding | PNG files are re-encoded, which can change color profiles. |
| Visible content | Text or faces inside an image are not metadata, so they stay. |
| File names | A file name can still reveal information. |

### Common problems

**A file is not processed.** Check that the format is supported, the file is under 50 MB, the file is not corrupted or password-protected, and the browser has enough memory.

**Metadata still appears after cleaning.** Some proprietary or nested metadata is not handled yet. Do not publish the file. Check it with another tool, and report the issue in the repository.

**PDF cleaning is incomplete.** PDF metadata can live in many places. The app clears common document properties and the XMP stream. Unusual objects need a dedicated PDF sanitizer.

**The language does not change.** Wait for the page to finish loading. Make sure the site can save data in your browser, and that no extension is changing the page text.

**The app does not work offline.** The first load must fetch the CDN files. After that, the browser keeps them. If you need full offline use, download the files and point `index.html` at local copies.

**The page feels slow.** Process fewer files at once, close unused tabs, and clear the queue before a new batch.

---

## Project Structure

```text
raia-scrub/
├── index.html    Page structure, SEO metadata, structured data and content
├── style.css     Design tokens, layout, components, states and motion rules
├── script.js     File handling, metadata analysis, scrubbing, ZIP and UI logic
├── i18n.js       English and Bahasa Indonesia dictionaries and language switcher
├── README.md     Project documentation
└── LICENSE       MIT License text
```

The project has no build step. Every file is served as it is.

---

## Contributing

Contributions are welcome. You can help by:

- Reporting bugs
- Improving metadata detection and removal
- Adding support for new formats
- Improving accessibility and browser support
- Improving translations
- Improving documentation
- Adding tests

### How to contribute

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature-name`
3. Make your change and test it locally.
4. Commit: `git commit -m "Describe your change"`
5. Push: `git push origin feature/your-feature-name`
6. Open a pull request.

> [!IMPORTANT]
> Keep the app private and client-side. Add new text to both `en` and `id` in `i18n.js`.

### Development

Edit the files directly:

1. Page structure: `index.html`
2. Design tokens and components: `style.css`
3. Behavior: `script.js`
4. Text in both languages: `i18n.js`

Suggested checks before a pull request:

- JPG with GPS data, JPEG with camera data, PNG with text data, PDF with author data
- Several files in one queue, and a file over the size limit
- Corrupted file, and downloaded output inspection
- Keyboard navigation and screen reader labels
- Reduced motion, and language switch in English and Bahasa Indonesia
- Layouts at 360, 768, 1024 and 1440 px wide
- Offline behavior after the first load

### Roadmap

- Support for TIFF, HEIC and HEIF files
- More complete XMP and embedded-thumbnail removal
- Better PDF sanitization
- Choose which metadata fields to remove
- Before and after comparison of the metadata
- Faster batch processing
- More languages
- An optional local installer
- Automated browser and privacy tests

---

## License

Raia Scrub is released under the MIT License. See [LICENSE](LICENSE) for the full text.

---

## Credits

Raia Scrub is made by **Haiere & Hajir Studio**.

Libraries and fonts used:

- [ExifReader](https://github.com/mattiasw/ExifReader) for reading metadata
- [piexifjs](https://github.com/hMatoba/piexifjs) for cleaning JPEG metadata
- [pdf-lib](https://github.com/Hopding/pdf-lib) for PDF processing
- [JSZip](https://stuk.github.io/jszip/) for ZIP archives
- [GSAP](https://gsap.com/) and ScrollTrigger for motion
- [Google Fonts](https://fonts.google.com/): Sora, Inter and JetBrains Mono

Support the project: **[hajir.is-a.dev/support](https://hajir.is-a.dev/support)**

---

<div align="center">

©2026 Muhaajir Made With Love

<br />

[Privacy](https://hajir.is-a.dev/raia-footer/privacy) · [Terms](https://hajir.is-a.dev/raia-footer/terms) · [Connect](https://hajir.is-a.dev/connect) · [Donate](https://hajir.is-a.dev/support)

</div>
