---
layout: default
title: DevOps Foundations
description: Notes on DevOps culture, Agile delivery, infrastructure, CI/CD, metrics, and reliability.
---

# DevOps

A collection of practical notes on building collaborative, automated, and resilient delivery systems.

{% assign note_pages = site.pages | sort: "path" %}
{% for note in note_pages %}
{% if note.path != "index.md" and note.nav_exclude != true %}
{% assign folder = note.dir | remove: '/' | default: 'Root' %}
{% if folder != current_folder %}
{% if current_folder != '' %}</ul>{% endif %}
{% assign current_folder = folder %}
### {{ folder }}
<ul class="topic-index">
{% endif %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title | default: note.basename }}</a></li>
{% endif %}
{% endfor %}
</ul>

