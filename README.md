# Artist portfolio

A lightweight, responsive artist website built with plain HTML, CSS, and JavaScript. No build step or dependencies are required.

## Personalize the site

Before sharing the site, update `index.html` and `styles.css`:

- Replace `Your Name` and the sample artist story with your own details.
- Replace each artwork placeholder panel with a photo of a painting, and update its title, medium, year, and category.
- Change the example email address and add your social profile.
- Update the order and shipping information to match how you sell your work.

The gallery panels are CSS illustrations for layout preview only; they are not photographs of available paintings.

## Preview locally

Open `index.html` in a browser, or serve this folder with any static file server. For example, with Python installed:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages

This public repository is configured to publish with GitHub Actions and can use Pages on the Free plan. The workflow in `.github/workflows/pages.yml` publishes the repository root whenever changes reach `main`; check the **Deploy static site to GitHub Pages** run for the published URL. In **Settings > Pages**, make sure the site's visibility is public so anyone can visit it.
