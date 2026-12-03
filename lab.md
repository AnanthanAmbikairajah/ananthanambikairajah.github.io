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

## Lab Members

<div class="lab-grid">
{% assign members = site.lab | sort: "order" %}
{% for member in members %}
  <div class="lab-person">
    <img src="{{ member.photo | relative_url }}" alt="{{ member.name }}">
    <p class="lab-name">{{ member.name }}</p>
    <p class="lab-role">{{ member.position }}</p>
  </div>
{% endfor %}
</div>
