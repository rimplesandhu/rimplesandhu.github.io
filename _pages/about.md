---
layout: about
title: about
permalink: /
subtitle: Research Scientist, Computational Science Center, <a href='https://www.nlr.gov'>National Laboratory of the Rockies (NLR)</a>

profile:
  align: right
  image: rimple.png
  image_circular: false
  more_info: >
    <div style="display:flex;flex-wrap:wrap;justify-content:center;gap:0.35rem 0.9rem;font-family:Roboto,sans-serif;font-size:0.9rem">
    <a href="mailto:rimple.sandhu@nlr.gov"><i class="fa-solid fa-envelope"></i> Email</a>
    <a href="https://scholar.google.ca/citations?user=BqcSYUYAAAAJ&hl=en"><i class="ai ai-google-scholar"></i> Scholar</a>
    <a href="https://orcid.org/0000-0003-4415-7694"><i class="ai ai-orcid"></i> ORCID</a>
    <a href="https://github.com/rimplesandhu"><i class="fa-brands fa-github"></i> GitHub</a>
    <a href="https://www.linkedin.com/in/rimplesandhu"><i class="fa-brands fa-linkedin"></i> LinkedIn</a>
    <a href="https://research-hub.nlr.gov/en/persons/rimple-sandhu/"><i class="fa-solid fa-building-columns"></i> NLR profile</a>
    <a href="/assets/pdf/cv.pdf" target="_blank" rel="noopener"><i class="ai ai-cv"></i> View CV</a>
    </div>
selected_papers: false
social: false

announcements:
  enabled: false # news is placed in the page body below
  scrollable: false

latest_posts:
  enabled: false
---

I am a Research Scientist in the Computational Science Center at the [National Laboratory of the Rockies (NLR)](https://www.nlr.gov), Golden, CO. My work sits at the intersection of **scientific machine learning**, **Bayesian inference**, and **applied mathematics**, with applications spanning renewable energy systems, wildlife ecology, and intelligent transportation.

### Research interests

- **Probabilistic ML and AI for science**: data-efficient learning methods that quantify uncertainty and incorporate physical constraints
- **Energy-efficient computing**: reservoir computing, dimensionality reduction, and sparse learning as low-power alternatives to conventional deep learning
- **Decision-making under uncertainty**: Bayesian methods, control theory, active inference, and biological computing paradigms
- **Uncertainty quantification**: inverse problems, Kalman filtering, Bayesian model selection, and global sensitivity analysis

<h2 id="news"><a href="{{ '/news/' | relative_url }}" style="color: inherit">news</a></h2>

{% include news.liquid %}

<h2 id="employment">employment</h2>

{% include employment.md %}

<h2 id="education">education</h2>

{% include education.md %}

<h2 id="media">media coverage</h2>

{% include media.md %}

<h2 id="publications">publications</h2>

Full list also on [Google Scholar](https://scholar.google.ca/citations?user=BqcSYUYAAAAJ&hl=en).

{% include publication_style.html %}

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

<h2 id="talks">talks</h2>

{% include talks.md %}

{% include one_page.html %}
