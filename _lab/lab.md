
---
layout: single
title: "Ambikairajah Brain Health Lab"
permalink: /lab/
author_profile: false
classes: wide
---

## About the Lab

The Ambikairajah Brain Health Lab investigates the factors that shape brain health across the lifespan, with a particular focus on cognitive ageing, dementia and the biological, psychological and social determinants of brain health.

Our research integrates neuroscience, psychology, epidemiology, neuroimaging and statistical modelling to understand individual differences in brain health, identify risk factors and improve the prediction of cognitive and neurological outcomes.

## Research

Our research encompasses several interconnected areas:

### Brain health across the lifespan

Understanding how biological, psychological and environmental factors influence brain health and cognitive function throughout life.

### Dementia and neurodegeneration

Investigating the clinical presentation, progression and diagnosis of neurodegenerative diseases, including factors contributing to diagnostic delay and inequity.

### Sex-specific brain health

Examining differences between women and men in brain ageing, dementia risk and cognitive trajectories, including the influence of reproductive ageing and menopause.

### Prediction and precision health

Developing and evaluating statistical and predictive models to identify individuals at risk of cognitive decline and dementia.

## People

Our lab brings together researchers and students from diverse backgrounds and disciplines.

{% assign members = site.lab | sort: "order" %}

{% for member in members %}

### {{ member.name }}

{% assign members = site.lab | sort: "order" %}

{% for member in members %}
  ### {{ member.name }}

  ![{{ member.name }}]({{ member.photo | relative_url }})

  **{{ member.position }}**

  {{ member.research_interests }}

{% endfor %}
