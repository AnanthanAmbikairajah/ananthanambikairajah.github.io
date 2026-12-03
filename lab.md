---
layout: single
title: "Ambikairajah Lab"
permalink: /lab/
author_profile: true
---

<style>
  .lab-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
    gap: 2.5rem 1.5rem;
    margin: 2rem 0 2.5rem;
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
    border-radius: 10px;
    background: #eceff1;
    margin: 0 auto;
  }
  /* For cut-out photos on a white background: blends the white into the tint */
  .lab-person img.cutout {
    mix-blend-mode: multiply;
    object-position: center 5%;
  }
  .lab-person p {
    margin: 0;
    line-height: 1.3;
  }
  /* Reserve two lines for the name so roles and icons line up across the row */
  .lab-person .lab-name {
    display: flex;
    align-items: flex-end;
    justify-content: center;
    min-height: 2.6em;
    margin-top: 0.75rem;
    font-weight: 600;
    font-size: 0.85em;
    text-wrap: balance;
  }
  .lab-person .lab-role {
    margin-top: 0.2rem;
    font-size: 0.75em;
    color: #777;
  }
  .lab-person .lab-affiliation {
    margin-top: 0.15rem;
    font-size: 0.7em;
    color: #999;
  }
  .lab-person .lab-thesis {
    margin-top: 0.4rem;
    font-size: 0.72em;
    font-style: italic;
    color: #555;
  }
  .lab-person .lab-links {
    margin-top: 0.5rem;
    font-size: 0.95em;
  }
  .lab-person .lab-links a {
    display: inline-block;
    margin: 0 0.35em;
    color: #6aa9c4;
    border-bottom: none;
    text-decoration: none;
  }
  .lab-person .lab-links a:hover {
    color: #2f6f8f;
  }
</style>


<div class="lab-grid">
{%- assign members = site.lab | sort: "order" -%}
{%- for member in members %}
<div class="lab-person">
<img src="{{ member.photo | relative_url }}" alt="{{ member.name }}"{% if member.cutout %} class="cutout"{% endif %}><p class="lab-name">{{ member.name }}</p>
<p class="lab-role">{{ member.position }}</p>
{%- if member.affiliation and member.affiliation != "" %}
<p class="lab-affiliation">{{ member.affiliation }}</p>
{%- endif %}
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
  .alumni-list .alumni-affil {
    display: block;
    color: #999;
    font-size: 0.8em;
  }
  .alumni-list .alumni-note {
    display: block;
    color: #777;
    font-size: 0.8em;
    font-style: italic;
  }
</style>

## Alumni

{%- assign levels = "Masters,Honours,Undergraduate" | split: "," %}
{%- for level in levels %}
{%- assign people = site.data.alumni | where: "level", level | sort: "year" | reverse %}
{%- if people.size > 0 %}
<h3>{{ level }}</h3>
<ul class="alumni-list">
{%- for p in people %}
{%- assign aff = p.affiliation | default: p.University %}
<li>{{ p.name }}<span class="alumni-year">{{ p.year }}</span>{% if aff %}<span class="alumni-affil">{{ aff }}</span>{% endif %}{% if p.note %}<span class="alumni-note">{{ p.note }}</span>{% endif %}</li>
{%- endfor %}
</ul>
{%- endif %}
{%- endfor %}
