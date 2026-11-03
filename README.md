# Jhonrell B. Gestupa — Digital Portfolio (Updated with real photos)

A responsive, minimal static website showcasing academic projects, technical experience, and contact details.

## The fastest way to run it (Windows)

1. Right-click the downloaded ZIP → **Extract All**.
2. Open the extracted `jhonrell-gestupa-portfolio` folder.
3. Double-click **`index.html`**. It opens in Chrome or Edge. No Node.js, npm, Python or XAMPP needed.
4. For editing, open that folder in VS Code and use the **Live Server** extension on `index.html`.

## Photos and screenshots — already included

The website now displays the files you uploaded. **You do not have to copy these files again.**

- `assets/profile.jpg` — your professional portrait, placed in the home/hero section.
- `assets/smart-parish-dashboard.png` — actual Smart Parish System user dashboard, displayed in project 01.
- `assets/lakbay-screenshot.jpg` — actual Lakbay mobile app screenshot, displayed in project 02.

Both project images can be clicked to open the full-size screenshot. The screenshots demonstrate the interface; they do not independently verify backend features or production deployment.

## Updating existing files in VS Code

If you already extracted the previous portfolio, the simplest option is to **replace the old extracted folder** with the one in this updated ZIP. Do not copy only `index.html`: the new photos must remain under `assets/`. If Windows asks whether to replace files, extract into a fresh folder first, then copy its contents over to your existing project.

In `index.html`, these are the three image references:

```html
<img class="profile-photo" src="assets/profile.jpg" ... />
<img class="project-screenshot dashboard-image" src="assets/smart-parish-dashboard.png" ... />
<img class="project-screenshot lakbay-image" src="assets/lakbay-screenshot.jpg" ... />
```

## Customize details

- Replace or update the photos in `assets/` whenever needed; if renaming, update the corresponding `src` in `index.html`.
- Verify and expand your personal backend contributions and working project features in the project descriptions.
- Add a resume PDF when available, then insert an actual download link.
- `styles.css` contains all responsive layout/design styling; `script.js` provides the mobile menu and project detail expanders.

## Publish on GitHub Pages

1. Create a new public repository on GitHub (for example `portfolio`).
2. Upload `index.html`, `styles.css`, `script.js`, and the **entire** `assets` directory to the root of the repo.
3. Open repo **Settings → Pages** and set source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After GitHub finishes publishing, use the URL displayed in the Pages settings (usually `https://jhonrell19.github.io/portfolio/`).

Google Fonts may use an internet connection; the page otherwise works locally.
