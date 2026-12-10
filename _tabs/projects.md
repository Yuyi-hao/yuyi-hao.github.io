---
layout: page
title: Projects
icon: fas fa-briefcase
order: 1
---

{%- assign visible = site.data.projects_list | where_exp: "p", "p.hidden != true" -%}
{%- assign featured = visible | where: "featured", true | sort: "featured_order" -%}
{%- assign others = visible | where_exp: "p", "p.featured != true" -%}

Jump to: [Featured](#featured)
{%- for section in site.data.project_categories %} · [{{ section.name }}](#{{ section.id }}){% endfor %}

<h2 id="featured" class="mt-5"><i class="fas fa-star fa-fw me-1"></i> Featured</h2>

<div class="row row-cols-1 row-cols-md-2 g-4 mb-4">
  {% for project in featured %}
  <div class="col">
    {% include project_card.html project=project %}
  </div>
  {% endfor %}
</div>

{% for section in site.data.project_categories %}
<h2 id="{{ section.id }}" class="mt-5"><i class="{{ section.icon }} fa-fw me-1"></i> {{ section.name }}</h2>
<p class="text-muted">{{ section.description }}</p>

{% if section.subsections %}
{% for sub in section.subsections %}
{% assign items = others | where: "category", sub.id %}
{% if items.size > 0 %}
<h3 id="{{ sub.id }}" class="mt-4">{{ sub.name }}</h3>
<p class="text-muted">{{ sub.description }}{% if sub.id == "extensions" %} <a href="{{ '/extensions/' | relative_url }}">Go to downloads →</a>{% endif %}</p>

<div class="row row-cols-1 row-cols-md-2 g-4 mb-4">
  {% for project in items %}
  <div class="col">
    {% include project_card.html project=project %}
  </div>
  {% endfor %}
</div>
{% endif %}
{% endfor %}
{% else %}
{% assign items = others | where_exp: "p", "section.categories contains p.category" %}
<div class="row row-cols-1 row-cols-md-2 g-4 mb-4">
  {% for project in items %}
  <div class="col">
    {% include project_card.html project=project %}
  </div>
  {% endfor %}
</div>
{% endif %}
{% endfor %}

<p class="mt-4">
  More on <a href="https://github.com/yuyi-hao?tab=repositories" target="_blank" rel="noopener noreferrer">GitHub →</a>
</p>
