# Dinner Table Politics

A replication of

> Cornelson, K. (2026). Politics at the Dinner Table: Thanksgiving and Social Influences on
> Political Polarisation. *The Economic Journal*, 136(675), 1125–1139. https://doi.org/10.1093/ej/ueaf085

by Julian Hasler, Lilly Schiemann and Yuhan Ye for Empirical Methods (University of Zurich, HS 2026). The repository holds both problem sets:

| | Problem set | Where |
|---|---|---|
| Replication package | PS3 | [`replication/`](replication/), with its own [README](replication/README.md) |
| Interactive website | PS4 | live at **https://dinnertablepolitics.github.io/**, source in the repository root |

## Reproducing the PS3 results

You need R 4.3 or newer with `haven`, `data.table`, `fixest`, `ggplot2` and `jsonlite`. Then:

```
cd replication
Rscript 00_master.R
```

This runs everything from the author's raw survey file to the tables and figures in our report, in about two and a half minutes. [`replication/README.md`](replication/README.md) says which script makes which table or figure and where our code differs from the author's Stata code. The last script also writes every number the website shows (`assets/data/results.json`), so the site and the report always come from the same run.

The raw data are the author's, from her replication package on Zenodo: Cornelson, K. (2025), https://doi.org/10.5281/zenodo.16962525 (CC BY 4.0). We copied only the raw survey file, not her Stata code.

## Where to find the PS4 requirements on the site

| Requirement | Where it is |
|---|---|
| Paper summary in non-technical language | "The short version" ([`#summary`](https://dinnertablepolitics.github.io/#summary)): the question, the study, the answer and our check |
| An intuitive headline for every section | every section opens with a plain-language headline |
| Table with dynamic functionality | "How sure are we?" ([`#sure`](https://dinnertablepolitics.github.io/#sure)): switch robustness checks on and off and change the unit (share of spread or score points) |
| Chart with dynamic functionality | "More politics at the table" ([`#table-talk`](https://dinnertablepolitics.github.io/#table-talk)): outcome toggle and a both / US / Canada filter. The "Seat your family" calculator ([`#try`](https://dinnertablepolitics.github.io/#try)) has two sliders as well. |
| Three exam-style questions below the charts, getting harder | "Test yourself" ([`#quiz`](https://dinnertablepolitics.github.io/#quiz)): a multiple-choice question, a calculation and an omitted-variable-bias question, each with a hint and a model answer |
| Code | this repository |

## What is where

| Path | What it is |
|---|---|
| `index.html` | the page: summary, design, charts, calculator, robustness table, quiz and about section |
| `privacy.html`, `terms.html`, `404.html` | privacy policy, terms of use and the "not found" page |
| `assets/css/style.css` | all styles, with the design tokens at the top |
| `assets/js/main.js` | charts, calculator, robustness table, quiz checks and the consent-gated analytics |
| `assets/js/config.js` | public settings (analytics is off). No secrets. |
| `assets/data/results.json`, `results.js` | every number on the site, written by `replication/code/06_website_data.R` |
| `assets/img/`, `assets/seq/`, `assets/video/` | pictures, the 72 frames of the scroll-driven hero animation, and the quiz loop |
| `assets/fonts/` | Bricolage Grotesque (SIL Open Font License 1.1), hosted with the site |
| `robots.txt`, `sitemap.xml`, `.nojekyll` | files for search engines and GitHub Pages |
| `tools/` | helpers visitors never load: local server, link check, URL setter, the Blender script for all 3D scenes, and the social-preview template |
| `replication/` | the PS3 replication package |

The site is plain HTML, CSS and JavaScript, with no build step, no libraries and no requests to third parties.

## Running the site locally

```
node tools/serve.mjs 8766
```

Then open http://127.0.0.1:8766/. Opening `index.html` straight from the file system works too. GitHub Pages serves the `main` branch from the root folder, and we run `node tools/check-links.mjs` before every push.

## Launch checklist

| # | Item | Status |
|---|---|---|
| 1 | Privacy policy | `privacy.html` |
| 2 | Terms and conditions | `terms.html` |
| 3 | No secrets in the frontend | no keys or tokens, `config.js` holds only public settings |
| 4 | HTTPS everywhere | "Enforce HTTPS" is on, and every page sets the CSP `upgrade-insecure-requests` |
| 5 | Cookie consent banner | built and tied to consent. It only appears if analytics is switched on, because otherwise the site sets no cookies. |
| 6 | Meta titles and descriptions | on every page, with canonical links |
| 7 | Social preview image | `assets/img/social-preview.jpg`, 1200×630, with Open Graph and Twitter tags |
| 8 | Favicon | SVG, a 32 px PNG and a 180 px Apple touch icon |
| 9 | Sitemap and robots.txt | both present |
| 10 | Alt text | every picture has a description, and the charts have SVG titles and a text version |
| 11 | Compressed images | WebP, 12 to 240 KB each, with responsive `srcset` and lazy loading below the fold |
| 12 | Page load speed | about 1.2 MB on first load, most of it the hero animation frames, which load after the first frame is shown. No third-party requests. |
| 13 | Color contrast | all text meets WCAG AA |
| 14 | Mobile friendly | own phone layout, checked at 375, 768 and 1440 px |
| 15 | Custom 404 page | `404.html` ("This seat is empty") |
| 16 | No broken links | `node tools/check-links.mjs` checks every local link, file and anchor |
| 17 | Form validation | quiz answers are checked in the browser, with a clear message |
| 18 | Spam protection | nothing is ever sent to a server, so there is nothing to spam |
| 19 | Analytics | off on purpose. A cookieless GoatCounter setup behind the consent banner is ready in `config.js`. |
| 20 | One clear call to action | "Seat your family" (the calculator), linked from the top bar and the hero |

## License and credits

You may read, rerun and reuse our code for learning. If you do, please cite the site (see `terms.html`). The survey data are from Cornelson (2025), CC BY 4.0. The typeface is Bricolage Grotesque (SIL Open Font License 1.1). We built all pictures and animations ourselves as 3D scenes in Blender 5.3 (`tools/blender-scenes.py`).
