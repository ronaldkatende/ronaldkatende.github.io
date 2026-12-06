# Ronald Katende — minimal academic website

A text-first, single-page academic website for GitHub Pages, redesigned in December 2026.

**Live URL:** https://ronaldkatende.github.io/

## How to install

1. **Back up** the current `ronaldkatende/ronaldkatende.github.io` repository before making changes.
2. Open this ZIP and extract the contents. **Upload the files inside the extracted folder to the ROOT of the `main` branch** of `https://github.com/ronaldkatende/ronaldkatende.github.io` (not to a new subfolder). You may do this using GitHub's **Add file → Upload files**, or by copying the contents into a local Git clone, committing, and pushing.
3. Replace existing files with matching names. **Do not delete the existing `cv/` directory**, especially `cv/Ronald_Katende_CV_2026.pdf`. This ZIP does not contain that PDF. It is linked from the website and currently exists in the repository. Keep `books/` if you want existing book resources to remain accessible. The new homepage does not rely on `assets/`.
4. Commit the changes to `main`. With GitHub Pages already configured for the repository, the new `index.html` becomes the homepage at https://ronaldkatende.github.io/.
5. Verify the homepage, all six publication links, the Google Scholar link, and **CV (PDF)**. Use a hard refresh if your browser shows a cached old design.

## What changed

- One clear page: introduction, appointments, education, six selected papers and contact details.
- No cards, badges, animations, search boxes, external frameworks or external font downloads.
- Site works without JavaScript. Responsive layout for desktop and mobile.
- Old `.html` pages (`about`, `profile`, `research`, `projects`, `publications`, `contact`) now redirect to the relevant section of the homepage so old links remain useful.
- `sitemap.xml`, `robots.txt`, and a simple 404 page are included.

## How to edit

- Edit text and links in `index.html`.
- Edit spacing, typography or colors in `style.css`.
- Paper entries are deliberately curated; the Google Scholar profile hosts the full list.

## Important

The CV PDF is **not included**. Do not replace the whole repository with *only* the ZIP contents if doing so would erase `cv/` or `books/`. An overlay update, preserving those directories, is the intended installation method.

All selected-paper URLs are DOI links. Any new paper should be added only after its bibliographic record is verified.
