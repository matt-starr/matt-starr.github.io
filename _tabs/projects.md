---
layout: page
icon: fas fa-screwdriver-wrench
order: 2
---

Things I've built, from a fan car in Year 7 to what I'm working on today.

{% assign projects = site.projects | sort: 'date' | reverse %}

<div class="project-grid">
{% for project in projects %}
  {%- assign project_year = project.date | date: '%Y' -%}
  {%- if project.year -%}{%- assign project_year = project.year -%}{%- endif -%}
  <a class="project-card" href="{{ project.url | relative_url }}">
    {% if project.image %}
      {%- comment -%} A background image, not <img>: the theme wraps every <img> in a lightbox link, which can't sit inside the card link. {%- endcomment -%}
      <div class="project-card-img" role="img" aria-label="{{ project.image_alt | default: project.title | escape }}" style="background-image: url('{{ project.image | relative_url }}')"></div>
    {% else %}
      <div class="project-card-img project-card-img-empty"><i class="fas fa-screwdriver-wrench"></i></div>
    {% endif %}
    <div class="project-card-body">
      <h3 class="project-card-title">{{ project.title }}</h3>
      <span class="project-card-year">{{ project_year }}</span>
      {% if project.summary %}<p class="project-card-summary">{{ project.summary }}</p>{% endif %}
    </div>
  </a>
{% endfor %}
</div>

{% if projects.size == 0 %}
*Write-ups are on their way.*
{% endif %}
