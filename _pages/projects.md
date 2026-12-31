---
layout: page
permalink: /projects/
title: research
description: Research on mobile robot navigation, human comfort, and path tracking.
nav: true
nav_order: 1
_styles: |
  .projects .card-img-top {
    width: 100%;
    height: 180px;
    object-fit: contain;
    padding: 0.75rem;
    background: #fff;
  }
  .projects .card-title {
    font-size: 1.25rem;
  }
  .projects .col {
    margin-bottom: 1.5rem;
  }
  .projects .col > a {
    display: block;
    height: 100%;
  }
---

<div class="projects">
  <div class="row row-cols-1 row-cols-md-3">
    {% assign sorted_projects = site.projects | sort: "importance" %}
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>

See [publications]({{ '/publications/' | relative_url }}) for the full list of papers and presentations.
