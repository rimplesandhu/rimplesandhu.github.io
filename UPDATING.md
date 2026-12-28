# How to update this site (for Claude)

The site uses the al-folio Jekyll template on GitHub Pages. A GitHub Action builds it and publishes the `gh-pages` branch; Pages is set to serve that branch. Content is plain files, so edits are small.

| To add | File | Format |
|---|---|---|
| Paper, preprint, conference paper, software or data | `_bibliography/papers.bib` | One BibTeX entry. Copy a nearby entry of the same type. Use `doi = {...}` (no URL), or `html`, `arxiv`, `pdf`. Authors as `Last, F. and Last, F.`. Add `selected = {true}` to show it on the home page. Entries group by `year` automatically. |
| News item | `_news/YYYY-MM-DD_news.md` | Copy an existing file: front matter (`layout: post`, `date`, `inline: true`, `related_posts: false`) then one Markdown line. Newest 6 show on the home page. |
| Talk | `_pages/talks.md` | `- **Title**: Venue, Month Year, City` at the top. |
| Project | `_projects/N_project.md` | Copy an existing file; `importance` sets the order. |
| Bio, interests | `_pages/about.md` | Body text under the front matter. |
| Education | `_pages/education.md` | Markdown. |
| CV | `assets/pdf/cv.pdf` | Replace the PDF, same name. |
| Links (Scholar, ORCID, GitHub, LinkedIn, email) | `_data/socials.yml` | |

## Rules
- Never guess authors, titles, venues or dates. Take them from the DOI, OSTI or arXiv record, or ask the owner.
- Keep each file's front matter. Save as UTF-8 without BOM.
- Work on a branch, push it, show the diff, and merge to `master` only after the owner says yes.
- After the merge, the Action takes about 2 to 4 minutes to rebuild. Check the live page.
- Google Scholar blocks automated access; use OSTI, DOI, arXiv and ORCID (0000-0003-4415-7694).