# TAFL-FRAME — GitHub Pages starter

This package contains a research page for **A Constraints-based Framework for Transformer Positional Encodings** by **Janamejaya Chowdhary**.

The website content is in `index.md`. GitHub Pages' built-in Jekyll build converts it into the public home page using the included layout. No local Ruby installation is needed for publishing through GitHub's branch build.

## Prepared configuration

| Setting | Value |
| --- | --- |
| Author profile | [github.com/janamejaya](https://github.com/janamejaya) |
| Intended project repository | `janamejaya/tafl-frame` |
| Intended website address | `https://janamejaya.github.io/tafl-frame/` |
| Preprint posting date, supplied by the author | 29 October 2026 |
| Bibliographic year | 2026 |
| DOI, supplied by the author | [10.5281/zenodo.23789136](https://doi.org/10.5281/zenodo.23789136) |
| Zenodo record | [zenodo.org/records/23789136](https://zenodo.org/records/23789136) |

The repository and website addresses are the prepared destinations, not confirmation that either has been created or published. If a different repository name is chosen, update `baseurl` in `_config.yml` before deployment.

## Included files

| File | Purpose |
| --- | --- |
| `index.md` | Main page: original abstract, contribution overview, derivation outline, reading guide, and citation. |
| `_layouts/paper.html` | Responsive page layout, accessible HTML equations, and scholarly metadata. |
| `_config.yml` | Site settings, publication metadata, and optional search-engine verification values. |
| `preprint.pdf` | Byte-for-byte copy of the uploaded preprint, renamed for a stable and short public URL. |
| `README.md` | These setup instructions; excluded from the public site build. |

## Publish through GitHub Pages

1. Sign into [GitHub](https://github.com/janamejaya) and create a public repository named `tafl-frame`, provided that name is available. Check any existing repository before reusing it.
2. Extract the ZIP on your computer. Upload **the files and the `_layouts` folder inside it** to the repository root. Do not upload only the ZIP or nest the entire extracted folder under another directory.
3. Commit the files to `main`. The configuration is already set to:

   ```yaml
   url: "https://janamejaya.github.io"
   baseurl: "/tafl-frame"
   ```

4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, then select **main** and **/(root)**. Save.
6. Wait for the Pages deployment to finish, then open the exact URL GitHub reports. Check the abstract, the PDF link, and the reading-guide links.

This package requires Jekyll processing. Do **not** add a `.nojekyll` file. A Gemfile is not required for this native branch-build setup. If GitHub changes the deployment options, use its current Pages instructions linked below.

If adding this content to an existing Jekyll site, merge the configuration carefully and include `_layouts/paper.html`. The supplied front matter selects that layout. Do not overwrite an existing site's configuration without reviewing it.

## Search and scholarly metadata

- The complete author-written abstract is displayed directly in HTML, near the top of the page.
- Title and author tags use the exact bibliographic title and author.
- `citation_publication_date` records the preprint's release year, `2026`. The exact author-supplied online posting date is recorded separately as `citation_online_date: 2026/10/29`.
- The PDF sits next to the home page. For the configured destination, `citation_pdf_url` will be `https://janamejaya.github.io/tafl-frame/preprint.pdf`.
- The canonical URL points to this research page. Zenodo and the DOI remain prominent links.
- The page uses no JavaScript to reveal its content or render its equations. The equations are readable HTML with subscripts and superscripts.
- The PDF is unchanged from the uploaded copy (892,616 bytes, 108 pages).
- After publication, the site can be verified in Google Search Console. Its HTML verification value can be entered in `google_site_verification`; the Bing equivalent has a separate optional field.

Publishing a page does not guarantee search-engine indexing or ranking. Verify the deployed HTML and PDF after the Pages build completes.

## Maintaining the page

Edit `index.md` to change the visible text. Keep the title, author, citation, and PDF version consistent. When replacing the PDF with a later preprint, review the abstract, results summary, and page-number links as well. The present reading guide refers to the supplied 108-page document.

The original abstract is preserved with line-break hyphenation removed. The surrounding explanatory text is a website draft based on that manuscript. It emphasizes the derived discrete representation and the separate continuous-extension hypothesis, without claiming that every other method assumes a group representation.

## Official setup references

- [GitHub Pages and Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll)
- [Configure the GitHub Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Google Scholar inclusion guidelines](https://scholar.google.com/intl/en/scholar/inclusion.html)
- [Request indexing in Google Search](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)
