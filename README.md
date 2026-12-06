# Ronald Katende — dark, minimal academic website

The homepage is a single HTML file with embedded CSS. Its layout uses a **dark charcoal background** and **24px body text on desktop (22px on mobile)**. Paper titles are standard-weight hyperlinks to their DOI pages. The current research section has two numbered problems and no bold emphasis.

## How to upload to GitHub Pages

1. Back up your current `ronaldkatende.github.io` repository.
2. Extract the ZIP on your computer.
3. Upload **the extracted files**, not the ZIP and not an extra enclosing folder, into the repository root on GitHub. Replace files with matching names, including `index.html` and `style.css`.
4. **Do not delete your existing `cv/` and `books/` folders**. This ZIP does not include any PDFs or books. Its CV link references `cv/Ronald_Katende_CV_2026.pdf` as in the previous version; verify that this PDF is still at that exact location.
5. Commit, then check https://ronaldkatende.github.io/. If an older design remains in your browser, use Ctrl+Shift+R to refresh without cache. If it still looks unchanged, check that GitHub Pages is deploying the root branch you updated.

The dark CSS is included **inside `index.html`**, so old cached stylesheets cannot override the homepage colors or text size. A standalone `style.css` is also provided. These are static files and need no build step, dependencies, JavaScript, or external fonts.

## Homepage content

- Name, research fields, Kabale University affiliation, and visible research email (`rkatende2024@gmail.com`).
- Google Scholar, ORCID, GitHub, and CV links.
- PhD (Makerere University; doctoral research at University of Bergen).
- Six selected publications linked by DOI, with Google Scholar for the full list.
- Guiding question and two numbered current research problems.

The old university email is absent from all files in this ZIP. Existing documents retained separately in the repository, such as the CV PDF, are not changed by this update.
