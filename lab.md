---
layout: single
title: "Ambikairajah Lab"
permalink: /lab/
author_profile: true
---

<style>
  .lab-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    gap: 2rem 1.25rem;
    margin: 1.5rem 0 2rem;
  }
  .lab-person {
    text-align: center;
  }
  .lab-person img {
    display: block;
    width: 100%;
    aspect-ratio: 1 / 1;
    object-fit: cover;
    object-position: center 20%;
    border-radius: 8px;
    background: #e8e8e8;
    margin: 0 auto;
  }
  .lab-person .lab-name {
    margin: 0.7rem 0 0;
    font-weight: 600;
    font-size: 0.95em;
    line-height: 1.25;
  }
  .lab-person .lab-role {
    margin: 0.15rem 0 0;
    font-size: 0.8em;
    color: #777;
    line-height: 1.25;
  }
</style>

<div class="lab-grid">
{%- assign members = site.lab | sort: "order" -%}
{%- for member in members %}
<div class="lab-person">
<img src="{{ member.photo | relative_url }}" alt="{{ member.name }}">
<p class="lab-name">{{ member.name }}</p>
<p class="lab-role">{{ member.position }}</p>
{%- if member.thesis and member.thesis != "" %}
<p class="lab-thesis">{{ member.thesis }}</p>
{%- endif %}
{%- if member.email or member.scholar %}
<p class="lab-links">
{%- if member.email %}<a href="mailto:{{ member.email }}" title="Email" aria-label="Email {{ member.name }}"><i class="fas fa-envelope"></i></a>{% endif -%}
{%- if member.scholar %}<a href="{{ member.scholar }}" target="_blank" rel="noopener" title="Google Scholar" aria-label="Google Scholar profile of {{ member.name }}"><i class="ai ai-google-scholar"></i></a>{% endif -%}
</p>
{%- endif %}
</div>
{%- endfor %}
</div>

<style>
  .alumni-list {
    list-style: none;
    margin: 0 0 1.5rem;
    padding: 0;
    columns: 2 220px;
    column-gap: 2rem;
  }
  .alumni-list li {
    break-inside: avoid;
    padding: 0.15rem 0;
    font-size: 0.95em;
  }
  .alumni-list .alumni-year {
    color: #999;
    font-size: 0.85em;
    margin-left: 0.5em;
  }
  .alumni-list .alumni-note {
    display: block;
    color: #777;
    font-size: 0.8em;
    font-style: italic;
  }
</style>

## Alumni

{%- assign levels = "Masters,Honours" | split: "," %}
{%- for level in levels %}
{%- assign people = site.data.alumni | where: "level", level | sort: "year" | reverse %}
{%- if people.size > 0 %}
<h3>{{ level }}</h3>
<ul class="alumni-list">
{%- for p in people %}
<li>{{ p.name }}<span class="alumni-year">{{ p.year }}</span>{% if p.note %}<span class="alumni-note">{{ p.note }}</span>{% endif %}</li>
{%- endfor %}
</ul>
{%- endif %}
{%- endfor %}

