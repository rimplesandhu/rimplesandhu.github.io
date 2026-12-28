---
layout: page
permalink: /publications/
title: publications
description: Journal articles, preprints, conference papers, software, and theses, newest first.
nav: true
nav_order: 2
---

Full list also on [Google Scholar](https://scholar.google.ca/citations?user=BqcSYUYAAAAJ&hl=en).

{% include bib_search.liquid %}

<style>
  /* compact publication list */
  .publications h2.bibliography { margin: 0.5rem 0 0.25rem; padding-top: 0.25rem; font-size: 1.4rem; }
  .publications ol.bibliography { margin-bottom: 0.5rem; }
  .publications ol.bibliography li { margin-bottom: 0.6rem; }
  .publications ol.bibliography li .title { font-size: 0.95rem; line-height: 1.3; }
  .publications ol.bibliography li .author { font-size: 0.85rem; line-height: 1.35; }
  .publications ol.bibliography li .periodical { display: inline; font-size: 0.85rem; line-height: 1.35; }
  .publications ol.bibliography li .links { display: inline-block; margin-left: 0.5rem; vertical-align: baseline; }
  .publications ol.bibliography li .links a.btn { margin-top: 0; margin-bottom: 0; padding: 0 0.45rem; }
</style>

<div class="publications">

{% bibliography %}

</div>