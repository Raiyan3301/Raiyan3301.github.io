# Raiyan A. Malik — Personal Portfolio

A responsive, static personal portfolio for **Raiyan A. Malik (Th3BlackHol3)**. Built with plain HTML, CSS, and JavaScript so it can be hosted directly on GitHub Pages without a build step, framework, package manager, or backend.

## Features

- Responsive layout for desktop, tablet, and mobile
- Light/dark theme switch with saved visitor preference
- Mobile navigation and accessible section links
- Filterable selected-work cards
- Lightweight scroll progress indicator
- Basic SEO metadata, Open Graph metadata, and Person structured data
- No external JavaScript dependencies and no server-side components

## Deploy on GitHub Pages

### Option A — Publish at `https://th3blackhol3.github.io/`

1. Create a public GitHub repository named **`th3blackhol3.github.io`** (GitHub requires user-site repository names to use lowercase).
2. Upload the contents of this folder to the repository root. The `index.html` file must be at the root, not inside another nested folder.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **`main`** and folder **`/ (root)`**, then save.
6. Wait for GitHub Pages to publish the site. The published URL will appear in the Pages settings.

### Option B — Publish as a project site

1. Create a repository, for example `portfolio`.
2. Upload this folder's contents to the repository root.
3. Select **Settings → Pages → Deploy from a branch → `main` → `/ (root)`**.
4. Your site will be available at `https://th3blackhol3.github.io/portfolio/`.

## Local preview

No build command is needed. Open `index.html` in a browser, or run a local static server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Personalization before publishing

Please review these items before making the site public:

- **Profile photo:** The hero currently uses a custom initials/abstract illustration instead of a real portrait. Replace it with a photo you choose, if desired.
- **Project details:** Public-sector project summaries are based on descriptions visible on the LinkedIn profile and intentionally avoid non-public implementation details. Confirm the wording and whether each project can be publicly named.
- **Credentials:** Credential titles and dates are transcribed from the public LinkedIn profile. Verify status with the issuing organizations before presenting anything as currently active.
- **Contact details:** The site currently directs visitors to LinkedIn because no public email address was supplied. Add a professional email address only if you want it public.
- **Social profiles:** Update any usernames or links that have changed.
- **Domain metadata:** Add a canonical URL and update the Open Graph URL if you later connect a custom domain.

## Project structure

```text
raiyan-portfolio/
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    ├── favicon.svg
    └── social-preview.svg
```

## Accessibility and privacy notes

- Semantic HTML landmarks and a skip link are included.
- Navigation and project filters are keyboard-operable.
- The motion-heavy visual is decorative and has reduced-motion handling.
- No analytics, trackers, cookies, contact-form backend, or third-party JavaScript are included.
- Google Fonts is used for typography; the site falls back to system fonts if the font service is unavailable.

## Content sources

The portfolio content was assembled from the public LinkedIn profile and public GitHub profile/repositories for `Th3BlackHol3`. Professional project descriptions without public repository links are marked as such; they are not presented as publicly accessible source code.
