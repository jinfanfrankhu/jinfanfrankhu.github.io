---
layout: page
title: Projects
permalink: /projects/
description: "Jinfan Frank Hu's projects. Look out for computational linguistics and AI projects."
redirect_from:
  - /projects/crosswalk-detection/
---

{%- comment -%}
  Newest first. Only top-level projects (display: true); sub-pages like the
  Gay Voice reading passage set display: false and stay off this list.
{%- endcomment -%}
{% assign projects = site.projects | where: "display", true | sort: "date" | reverse %}
<div class="projects-container">
  {% for project in projects %}
    <div class="project-card">
      <a href="{{ project.url | relative_url }}">
        <img src="{{ project.image | relative_url }}" alt="{{ project.title }} image" class="project-image"/>
      </a>
      <h2 class="project-title">
        <a href="{{ project.url | relative_url }}">{{ project.title }}</a>
      </h2>
      <p class="project-date"><time datetime="{{ project.date | date_to_xmlschema }}">{{ project.date | date: "%B %Y" }}</time></p>
      <p class="project-description">{{ project.description }}</p>
    </div>
    {% unless forloop.last %}<hr class="project-divider"/>{% endunless %}
  {% endfor %}
</div>

{% include subscribe-form.html %}
