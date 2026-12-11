# Copilot Instructions

## Project overview

This repository is a static, single-page restaurant website for BurgerPizza in Palermo, published by GitHub Pages.

- `index.html` is the only page entry point and contains the complete section structure.
- `assets/css/main.css` contains the site-specific styles. Vendored CSS and JavaScript in `assets/vendor/` are based on Bootstrap and the Delicious template.
- `assets/js/` contains small IIFE-based browser scripts. The scripts are loaded with `defer` by `index.html` and generally run without module/build tooling.
- `data/` contains the content loaded at runtime for dynamic sections.
- `backup/` contains legacy source assets and an earlier Excel-based menu implementation. It is not loaded by the current `index.html`.

## Running and validation

There is no package manifest, build step, automated test suite, or lint configuration.

Preview the site through an HTTP server rather than by opening `index.html` directly, because menu, gallery, and video content uses `fetch(...)`:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000/`.

Use the browser console and Network panel for validation. At minimum, check:

- the menu categories load from `data/*.csv`;
- category filters in `index.html` match the generated `filter-*` classes;
- the gallery and video sections load from `data/galleria.json` and `data/video.json`;
- lazy-loaded images and the Google Maps iframe behave correctly;
- desktop and mobile navigation, GLightbox, Isotope, AOS, and Swiper initialize;
- responsive layouts do not overflow.

GitHub Pages serves the repository root directly; no generated output directory or deployment build is used.

## Architecture and content flow

### Menu

`assets/js/prodotti.js` owns the live menu:

- `CATEGORIES` is the authoritative category list.
- Each category name is converted to a filename/class name by lowercasing and replacing spaces with `-`, for example `Pizze Gourmet` -> `pizze-gourmet` -> `data/pizze-gourmet.csv`.
- CSV files are semicolon-delimited and have four columns: `Nome;Descrizione;Prezzo;Immagine`.
- The generated menu item class is `filter-<category-slug>`.
- A missing or blank image falls back to `assets/img/menu/default.webp`.
- The `allergeni` category intentionally renders without a price.

When changing menu categories, update both `CATEGORIES` in `assets/js/prodotti.js` and the matching filter `<li data-filter="...">` in `index.html`. Add the matching CSV file and menu image where applicable.

The legacy `backup/prodotti_xlsx.js` and `backup/prodotti.xlsx` are not part of the active menu implementation.

### Gallery and video

- `assets/js/galleria.js` fetches `data/galleria.json`, builds the section title, and appends gallery items.
- `data/galleria.json` defines the title and ordered image paths.
- `assets/js/video.js` fetches `data/video.json` and builds the image and GLightbox video link.
- `assets/js/maps.js` creates the Google Maps iframe only when the map container approaches the viewport.

Keep the JSON keys in sync with the JavaScript consumers. Gallery images belong under `assets/img/gallery/`; the about image and video configuration belong under `assets/img/about/` and `data/video.json`.

### Template behavior

`assets/js/main.js` initializes and wires the shared UI:

- mobile navigation and scroll state;
- AOS;
- GLightbox;
- Isotope;
- Swiper;
- scrollspy and hash-based scrolling.

The vendor libraries are intentionally committed locally; do not introduce a package manager or replace vendored code unless the task explicitly requires it.

## Repository conventions

- Preserve the existing Italian-facing copy and labels in `index.html`; this is a customer-facing Italian website.
- Keep HTML, CSS, and JavaScript paths repository-root-relative (for example `assets/js/main.js`, `data/pizze-classiche.csv`).
- Prefer `.webp` assets and keep the image's matching entry under the existing `assets/img/<section>/` structure.
- Dynamic menu/gallery/video markup is built in JavaScript; update both the placeholder/container in `index.html` and the relevant script when changing section structure.
- Maintain accessibility attributes such as `alt`, `aria-label`, iframe titles, and keyboard-friendly navigation.
- Preserve the template and license credits in HTML/CSS/JavaScript headers and in the repository documentation.
- Treat [README.md](/README.md) licensing information as authoritative: the MIT license covers code, while the Delicious template credit, BurgerPizza brand, and images are subject to the stated exclusions.
