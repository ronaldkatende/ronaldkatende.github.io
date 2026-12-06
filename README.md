# Ronald Katende — minimal academic website

A single-page GitHub Pages website with a true dark background, large readable typography, and no cards, pop-ups, animation, or unnecessary navigation.

## Page order

1. Ronald Katende — research fields, university affiliation, research email, academic links.
2. Current research — the guiding research question and two numbered problems.
3. Selected publications — six paper titles linked directly to their DOI pages, plus Google Scholar for the full record.
4. Education — PhD at Makerere University with doctoral research at the University of Bergen.

Body text is 24px on desktop and 22px on smaller screens. The homepage deliberately avoids bold paragraph text and uses underlined links for paper titles. It works without JavaScript, external fonts, or a build process.

## Upload to GitHub Pages

1. **Back up the current repository** at https://github.com/ronaldkatende/ronaldkatende.github.io.
2. Extract the ZIP and upload **the files inside it** to the repository root (not the ZIP and not an enclosing directory). Replace `index.html`, `style.css` and the included legacy redirect pages.
3. **Keep your existing `cv/` and `books/` folders and other documents.** They are not included in this package. The CV hyperlink points to `cv/Ronald_Katende_CV_2026.pdf`; check that the PDF is at this exact path and adjust the hyperlink if your filename is different.
4. Commit your changes; then open https://ronaldkatende.github.io/. Use Ctrl+Shift+R if your browser continues to show the old version. Confirm that GitHub Pages deploys from the branch and folder you updated.

The CSS is also embedded in `index.html`, so a previously cached external stylesheet should not restore the old light design. Older URLs such as `/about.html`, `/publications.html` and `/research.html` have redirect pages pointing to the relevant sections.

The university email is not included in the distributed website files. The visible research email is `rkatende2024@gmail.com`. Existing PDFs left in your repository are not modified by this package.
