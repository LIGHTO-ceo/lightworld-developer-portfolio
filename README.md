# lightworld-developer-portfolio
Official portfolio website for Lightworld Developers

The header and footer use the original circular Lightworld mark cropped from the supplied flyer (`assets/lightworld-mark.png`). The Lighto card uses the supplied app screenshot (`assets/lighto-screenshot.jpeg`), displayed in full and linked for a larger view. The LIGHTRIDE card has a manually controlled carousel of three optimized concept illustrations from its onboarding assets. The interface pairs a charcoal base with emerald-to-lime accents and Manrope headings to match that identity.

## Run locally

Open `index.html` in a browser, or serve this folder with any static file server. For example, with Python installed:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Before publishing

- Add a preferred LinkedIn or other contact link in the contact section if desired. The project enquiry button opens a pre-addressed email to the published contact address.
- Confirm project descriptions and status labels remain accurate.
- Add a canonical website URL and social sharing image when a domain is available.
- The Google Fonts stylesheet uses a remote font service; system sans-serif fallbacks remain in place.

## Publish with GitHub Pages

This site is plain static HTML, CSS and JavaScript, so it needs no build command.

1. Push the repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.
5. GitHub Pages will show the published site address in the same settings page after deployment finishes.

No secrets or API keys are used. Add a canonical URL and social sharing image after choosing a domain.

## Project demonstrations

The `lighto.html` and `lightride.html` pages provide project details and browser-only interactions linked from Selected Work. These previews use scripted sample responses and mock ride data; they do not connect to the desktop apps, production APIs, payment systems or live users. Light Ride artwork is identified as concept art rather than finished app screenshots.

Lighto's demo page uses `assets/lighto-demo.mov` for its desktop recording. The supplied MOV is HEVC encoded; playback depends on the visitor's browser and device codec support, with a download link provided as a fallback.
