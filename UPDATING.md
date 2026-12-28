# How to update this site (for Claude)

The site uses the al-folio Jekyll template on GitHub Pages. A GitHub Action builds it and publishes the `gh-pages` branch; Pages is set to serve that branch. Content is plain files, so edits are small.

| To add | File | Format |
|---|---|---|
| Paper, preprint, conference paper, software or data | `_bibliography/papers.bib` | One BibTeX entry. Copy a nearby entry of the same type. Use `doi = {...}` (no URL), or `html`, `arxiv`, `pdf`. Authors as `Last, F. and Last, F.`. Entries group by `year` automatically. |
| News item | `_news/YYYY-MM-DD_news.md` | Copy an existing file: front matter (`layout: post`, `date`, `inline: true`, `related_posts: false`) then one Markdown line. Keep only the past 12 months; delete older files. |
| Talk | `_includes/talks.md` | `- **Title**: Venue, Month Year, City` at the top. |
| Media coverage | `_includes/media.md` | `- [Title](link), by Author, Outlet, Month Year` at the top. |
| Bio, interests | `_pages/about.md` | Body text under the front matter. |
| Education | `_includes/education.md` | Markdown. |
| CV | `assets/pdf/cv.pdf` | Replace the PDF, same name. |
| Links (Scholar, ORCID, GitHub, LinkedIn, email) | `_data/socials.yml` | |

## Rules
- Never guess authors, titles, venues or dates. Take them from the DOI, OSTI or arXiv record, or ask the owner.
- Keep each file's front matter. Save as UTF-8 without BOM.
- Work on a branch, push it, show the diff, and merge to `master` only after the owner says yes.
- After the merge, the Action takes about 2 to 4 minutes to rebuild. Check the live page.
- Google Scholar blocks automated access; use OSTI, DOI, arXiv and ORCID (0000-0003-4415-7694).

The site is one page: the home page holds news, employment, education, media coverage, publications and talks, and the top tabs scroll to them. The files in `_pages/` for those sections only redirect there.

Positions are listed in `_includes/employment.md`.
