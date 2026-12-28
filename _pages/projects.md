---
layout: page
title: projects
permalink: /projects/
description: Current and past research projects.
nav: true
nav_order: 3
display_categories: [research]
horizontal: false
---

<div class="projects">
  {% assign categorized_projects = site.projects | where: "category", "research" %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-1">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>