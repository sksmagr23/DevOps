---
layout: default
title: DevOps Foundations
description: Notes on DevOps culture, Agile delivery, infrastructure, CI/CD, metrics, and reliability.
---

# DevOps

A collection of practical notes on building collaborative, automated, and resilient delivery systems.

## Notes

<ul class="topic-index">
{% assign note_pages = site.pages | sort: "path" %}
{% for note in note_pages %}
{% if note.path != "index.md" and note.nav_exclude != true %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title | default: note.basename }}</a></li>
{% endif %}
{% endfor %}
</ul>

