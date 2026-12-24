<!-- ActiveMQRust by Matteo Baccan - SPDX-License-Identifier: MIT -->

# Website and Visual Assets

This directory holds the static project website published to GitHub Pages and the brand assets
used across the repository, README and social cards.

## Contents

| Path | Description |
| --- | --- |
| `index.html` | Single-page static website (semantic HTML5, zero JavaScript, Open Graph & Twitter Card tags). |
| `style.css` | Stylesheet matching the embedded admin console palette, with automatic light/dark mode via `prefers-color-scheme`. |
| `.nojekyll` | Disables Jekyll processing so files are served verbatim. |
| `assets/logo.svg` | Square hexagonal FIFO queue broker emblem (also used as the site favicon). |
| `assets/logo-wordmark.svg` | Horizontal wordmark used at the top of `README.md`. |
| `assets/social-preview.svg` | Vector source (`1280x640`) for the GitHub repository social preview and Open Graph card. |
| `assets/social-preview.png` | Rendered `1280x640` lossless PNG (~316 KB, under GitHub's 1 MB limit). |

## Activating the Website via GitHub Actions

Deployment is automated by [`.github/workflows/pages.yml`](../.github/workflows/pages.yml),
which deploys the `docs/` directory using the official GitHub Pages Actions
(`actions/configure-pages`, `actions/upload-pages-artifact`, `actions/deploy-pages`).

To enable the site once on GitHub:

1. Open the repository on GitHub and go to **Settings** &rarr; **Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Run the **Deploy Website** workflow once from the **Actions** tab (or push any change under `docs/` on `main`).

Once deployed, the site is live at:

`https://matteobaccan.github.io/ActiveMQRust/`

Subsequent pushes to `main` that modify `docs/**` or `.github/workflows/pages.yml` automatically
redeploy the website.

## Setting the GitHub Repository Social Preview

GitHub does not read repository social previews automatically from a file path; upload the
generated PNG once in repository settings:

1. Open the repository on GitHub and go to **Settings** &rarr; **General**.
2. Scroll to **Social preview** and click **Edit** &rarr; **Upload an image...**.
3. Select `docs/assets/social-preview.png` (`1280x640` px, ~316 KB, strictly below GitHub's 1 MB limit).

The same image is referenced by the website's `og:image` and `twitter:image` metadata so link
previews match on GitHub, social networks and chat apps.

## Previewing Locally

Serve `docs/` with any static HTTP server, for example:

```powershell
python -m http.server -d docs 8000
```

Then open `http://127.0.0.1:8000/` in a browser.

## Regenerating `social-preview.png`

Edit `docs/assets/social-preview.svg`, render it at `1280x640` with headless Chrome or Edge, and
losslessly compress the PNG with ImageMagick:

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless=new --disable-gpu --hide-scrollbars `
  --window-size=1280,640 --force-device-scale-factor=1 `
  --screenshot=docs/assets/social-preview-raw.png `
  "file:///D:/GitHub/ActiveMQRust/docs/assets/social-preview.svg"

magick docs/assets/social-preview-raw.png -strip `
  -define png:compression-level=9 -define png:compression-filter=5 `
  docs/assets/social-preview.png
Remove-Item docs/assets/social-preview-raw.png
```

Verify that the output stays `1280x640` and under 1,048,576 bytes (1 MB) before committing.
