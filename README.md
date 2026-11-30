# Dinner Table Politics

This repository has two parts for Empirical Methods (UZH, HS 2026): the replication package for Problem Set 3 and the interactive website for Problem Set 4. Both are about

> Cornelson, K. (2026). Politics at the Dinner Table: Thanksgiving and Social Influences on
> Political Polarisation. *The Economic Journal*, 136(675), 1125–1139.

The site is plain HTML, CSS and JavaScript. There is no build step, and it loads no libraries and nothing from third parties.

Live site: https://dinnertablepolitics.github.io/
Made by Julian Hasler, Lilly Schiemann and Yuhan Ye, under the team name Dinner Table Politics.

## Problem Set 3: the replication package

Everything for the PS3 report is in [`replication/`](replication/): our R code, the data we used, and the tables and figures that appear in the report. Running `Rscript 00_master.R` inside `replication/` reproduces all of them. The [README in that folder](replication/README.md) explains the folder structure, the order of the scripts and which script makes which table or figure.

The author's original replication package is not in this repository. We used its raw data file and read its Stata do-files. It is on Zenodo: Cornelson, K. (2025), replication package, https://doi.org/10.5281/zenodo.16962525 (CC BY 4.0).

| Folder | Problem set |
|---|---|
| `replication/` | PS3: replication code, data, output |
| everything else (`index.html`, `assets/`, …) | PS4: the website |

## Where to find the Problem Set 4 requirements

| Requirement | Where it is on the site |
|---|---|
| Paper summary box in non-technical language | "The short version" (`#summary`), with the question, the study, the answer and our check |
| An intuitive headline for every section | each section opens with a plain-language headline |
| Table with dynamic functionality | "How sure are we?" (`#sure`): you can switch robustness checks on and off and change the unit (share of spread or score points) |
| Chart with dynamic functionality | "More politics at the table" (`#table-talk`), with an outcome toggle and a US / Canada filter. The "Seat your family" calculator (`#try`) has two sliders as well. |
| Three exam-style questions below the charts, getting harder | "Test yourself" (`#quiz`): a multiple-choice question, a calculation and an omitted-variable-bias question, each with a hint and a model answer |
| Code | this repository. The R replication is in `replication/`, and `00_master.R` runs all of it. |

## What is where

| Path | What it is |
|---|---|
| `index.html` | the page itself: summary, design, charts, calculator, robustness table, quiz and about section |
| `privacy.html`, `terms.html`, `404.html` | the legal pages and our "not found" page |
| `assets/css/style.css` | all the styles, with the design tokens at the top |
| `assets/js/main.js` | charts, calculator, table, quiz checks and the consent-gated analytics |
| `assets/js/config.js` | public settings (analytics is off by default). Never put secrets here. |
| `assets/data/results.json` / `results.js` | every number on the site, exported by `replication/code/06_website_data.R` |
| `assets/img/` | compressed WebP pictures, favicons and the social preview |
| `assets/fonts/` | Bricolage Grotesque (SIL Open Font License), hosted with the site |
| `robots.txt`, `sitemap.xml`, `.nojekyll` | files for search engines and GitHub Pages |
| `tools/` | helper scripts that visitors never need: a local server, the link check and the URL setter |
| `replication/` | the PS3 replication package (R code, data, output), with its own README |

## Running the site locally

```
node tools/serve.mjs 8766
```

Then open http://127.0.0.1:8766/. Opening `index.html` straight from the file system works too.

## Updating the numbers

Run `Rscript 00_master.R` in `replication/`. Its last step rewrites `assets/data/results.json` and `results.js`, and the page picks up the new numbers when you reload it.

## Deployment

GitHub Pages serves the site from the root folder of the `main` branch, with HTTPS enforced. We run `node tools/check-links.mjs` before every push. If the address ever changes, `node tools/set-site-url.mjs <new-site-url> <new-repo-url>` updates it everywhere.

## Launch checklist

| # | Item | Status |
|---|---|---|
| 1 | Privacy policy page | `privacy.html` |
| 2 | Terms and conditions page | `terms.html` |
| 3 | No secrets in the frontend | There are no keys or tokens. `config.js` only holds public settings. |
| 4 | HTTPS everywhere | Every page sets the CSP `upgrade-insecure-requests`, and "Enforce HTTPS" is on in GitHub Pages. |
| 5 | Cookie consent banner | Built and tied to consent. It only shows up if analytics is switched on, because otherwise the site sets no cookies. |
| 6 | Meta titles and descriptions | On every page, together with canonical links. |
| 7 | Social preview image | `assets/img/social-preview.jpg`, 1200×630, with Open Graph and Twitter tags. |
| 8 | Favicon | SVG, a 32 px PNG and a 180 px Apple touch icon. |
| 9 | Sitemap and robots.txt | Both exist. `tools/set-site-url.mjs` fills in the real address. |
| 10 | Alt text on images | Every picture has a description, and the charts and drawings have SVG titles. |
| 11 | Compressed images | WebP files of 39 to 320 KB, with responsive `srcset` and lazy loading below the fold. |
| 12 | Page load speed | About 410 KB in total, no third-party requests, and the font is preloaded. |
| 13 | Color contrast | All text meets WCAG AA (black on mint, grey and orange, and grey text #595959 on white at 7:1). |
| 14 | Mobile friendly | The site has its own phone layout, and we checked it at 390, 768 and 1440 px. |
| 15 | Custom 404 page | `404.html` ("This seat is empty"). |
| 16 | No broken links | `node tools/check-links.mjs` checks every local link, file and anchor. |
| 17 | Form validation | The browser checks quiz answers and shows a clear message. |
| 18 | Spam protection | Nothing is ever sent to a server, so there is nothing to spam. If we add a contact form later, it needs a honeypot field or a service that filters spam. |
| 19 | Analytics | Off on purpose, so there are no analytics and no cookies. A cookieless GoatCounter setup behind the consent banner is ready in `config.js` if we ever want it. |
| 20 | One clear call to action | "Seat your family", the calculator, which is linked from the top bar, the hero and the picture board. |

## License

You may read, rerun and reuse our code for learning. If you do, please cite the site (see `terms.html`). The survey data come from the author's replication package and are licensed CC BY 4.0, and the typeface is under the SIL Open Font License 1.1.

## Credits

We built the pictures and animations ourselves as 3D scenes from simple shapes in Blender 5.3 (the script is `tools/blender-scenes.py`). The typeface is Bricolage Grotesque (SIL Open Font License 1.1). The data are from Cornelson (2025), replication package, Zenodo, doi:10.5281/zenodo.16962525, CC BY 4.0.

Our earlier design used archival photographs, cartoons and film clips from 1951. It is kept as the git tag `v1-archival` and the branch `backup/archival-design`. To put it back on the live site, run `git checkout main && git reset --hard v1-archival && git push --force-with-lease`, or `git revert` the 3D commit instead.
