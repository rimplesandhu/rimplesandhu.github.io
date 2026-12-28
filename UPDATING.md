# How to update this site (for Claude)

The site is Jekyll (Academic Pages) on GitHub Pages. Each page is a plain Markdown file in `_pages/`. Edit, commit, push to `master`, and GitHub rebuilds in about a minute.

| To add | File | Where / format |
|---|---|---|
| Journal paper | `_pages/publications.md` | Top of `## Journal Articles`, newest first: `[YYYY] Authors (YYYY). [Title](https://doi.org/...). *Journal*, vol(issue), pages.` |
| Preprint | `_pages/publications.md` | `## Preprints`, same format with the arXiv link |
| Conference paper | `_pages/publications.md` | `## Conference Papers`, newest first |
| Software / data | `_pages/publications.md` | `## Data & Software`, link the DOE Code or data DOI |
| Talk | `_pages/talks.md` | `- **Title** — Venue, Month Year, City` at the top, newest first |
| News item | `_pages/about.md` | Top of `## Recent News`: `- **YYYY** — text` |
| Project | `_pages/projects.md` | Same style as the existing entries |
| CV | `files/cv.pdf` | Replace the file |

Rules
- Use a DOI link when one exists. For papers, get authors, title, volume and pages from the DOI, OSTI or arXiv record, never guess them.
- Keep the front matter (`---` block at the top of each page) untouched. Save files as UTF-8 without BOM.
- Mark unpublished work as "Accepted" or "Preprint" and update it when it appears.
- Do not push to `master` without the owner's OK. Work on a branch and show the diff first.