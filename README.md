# PDF Markup

A free website for drawing, highlighting and writing on PDFs. Everything happens in the visitor's browser: files are never uploaded, so the site needs no server and no database.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole app: page, styles and code |
| `favicon.svg` | The browser-tab icon |
| `vendor/pdfjs/` | PDF.js 3.11.174 (Mozilla), which shows the PDF pages. Apache-2.0 licence |
| `vendor/pdf-lib/` | pdf-lib 1.17.1, which writes the marked-up PDF. MIT licence |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |

## Put it online with GitHub Pages (free, about 10 minutes)

1. **Create a GitHub account** at github.com if you don't have one.
2. **Create a repository.** Click **+** (top right), then **New repository**. Name it `pdf-markup`, set it to **Public**, and click **Create repository**.
3. **Upload the files.** On the new repository's page, click **uploading an existing file**. Drag in *everything inside this folder* (including the `vendor` folder), then click **Commit changes**.
   - `.nojekyll` is a hidden file. If your computer hides it, skip it; the site still works.
4. **Turn on Pages.** Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main**, folder to **/ (root)**, then click **Save**.
5. **Wait a minute or two**, then refresh that page. It will show your address, such as `https://YOUR-USERNAME.github.io/pdf-markup/`.

To update the site later, upload the changed file to the repository the same way. Pages republishes automatically within a minute or two.

## Optional: your own domain name

1. Buy a domain from a registrar (roughly A$15–30 a year for a `.com`).
2. In the repository, go to **Settings → Pages → Custom domain**, enter the domain, and click **Save**.
3. At your registrar, add the DNS records GitHub shows in its guide: search "GitHub Pages managing a custom domain".
4. Once it's working, tick **Enforce HTTPS**.

## Try it on your own computer first

Opening `index.html` by double-clicking works in most browsers. If the PDF doesn't appear, run a tiny local server from this folder instead:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Looking after it

- **Costs:** hosting is free. The only optional cost is a domain.
- **Library updates:** about once a year, check for new releases of PDF.js and pdf-lib. Moving PDF.js to version 4 or later needs code changes (it switched to modules), so 3.11 is fine to keep.
- **Testing:** after any change, try a phone, an iPad, and Chrome, Safari and Firefox.
- **Privacy:** the footer says files never leave the device. If you add analytics or ads, that stays true for the PDFs, but you'll need a privacy policy for the analytics.
- **Known limits:** marks are saved as an image layer on each page, so they can't be edited after saving. Password-protected PDFs can't be opened.
