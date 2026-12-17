# Eyoatam Mulugeta Mekonnen — Portfolio

A static, dependency-free portfolio: `index.html` (HTML, CSS and JS in one file), `favicon.svg` and `images/` (hero portrait and project screenshots).
Fonts (Hanken Grotesk) load from Google Fonts; system fonts are the fallback.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server 8000` and visit http://localhost:8000.

## Deploy
- **Netlify:** drag this folder onto https://app.netlify.com/drop.
- **GitHub Pages:** push the files to a repository, then Settings > Pages > deploy from the `main` branch, root folder.

## Edit
- Text: edit the HTML in `index.html`.
- Colors: the variables at the top of the `<style>` block.
- LinkedIn and GitHub: in `index.html`, replace the two `href="#contact"` links that have `data-placeholder` with your real profile URLs.
- When a project is ready, replace its "Coming Soon" article with a real description and link.
