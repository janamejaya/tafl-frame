# TAFL-FRAME

Research page for **A Constraints-based Framework for Transformer Positional Encodings** by **Janamejaya Chowdhary**.

[Read the website](https://janamejaya.github.io/tafl-frame/) · [Read the PDF](https://janamejaya.github.io/tafl-frame/preprint.pdf) · [Zenodo record](https://zenodo.org/records/23789136) · [DOI: 10.5281/zenodo.23789136](https://doi.org/10.5281/zenodo.23789136)

Preprint posted **29 October 2026**.

The webpage presents the original abstract, an overview of the constraint framework, the derivation of positional representation structure from affine maps and the stated requirements, a reading guide, and citation information.

## Update the webpage

The webpage content is maintained directly in [index.md](index.md). GitHub Pages converts this Markdown into the published site using Jekyll.

1. Open `index.md` and select the pencil icon to edit.
2. Change the page text. Keep the YAML settings between the opening `---` lines at the top.
3. Select **Commit changes** and commit to `main`.
4. Check the **Actions** tab for the Pages build and deployment. The live website updates after the deployment succeeds.

No local website software is needed for these edits.

## Repository files

| File | Purpose |
| --- | --- |
| `index.md` | Website text, abstract, reading guide, and citation. |
| `_config.yml` | Website address, author, DOI, dates, and optional search verification values. |
| `_layouts/paper.html` | Page layout, styling, and scholarly metadata. |
| `preprint.pdf` | The 108-page preprint, unchanged from the supplied PDF. |
| `README.md` | These repository instructions; excluded from the website build. |

When replacing the PDF with a later version, review the abstract, results summary, citation metadata, and reading-guide page numbers together.

## Publishing configuration

GitHub Pages is configured under **Settings → Pages → Deploy from a branch**, using **main** and **/(root)**. The configured address is `https://janamejaya.github.io/tafl-frame/`.

This site uses Jekyll processing and the `paper` layout. Do not add a `.nojekyll` file.

## Search metadata

The published HTML includes scholarly citation metadata for the title, author, publication year, online posting date, DOI, abstract page, and PDF. The full abstract is visible without JavaScript.

For Google Search Console verification, the HTML verification value can be added to `google_site_verification` in `_config.yml`; `bing_site_verification` is available for Bing. Publishing does not guarantee search indexing or ranking. See [Google's indexing guidance](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl).
