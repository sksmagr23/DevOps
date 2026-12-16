---
layout: default
title: DevOps Foundations
description: Notes on DevOps culture, Agile delivery, infrastructure, CI/CD, metrics, and reliability.
---

# DevOps

A collection of practical notes on building collaborative, automated, and resilient delivery systems.

## Notes

{% assign note_pages = site.pages | sort: "path" %}
{% assign folders = note_pages | group_by_exp: "note", "note.path | split: '/' | first" %}
{% for folder in folders %}
{% if folder.name != "/" and folder.name != "index.md" %}
{% assign folder_name = folder.name | default: "Root" %}
### {{ folder_name }}
<ul class="topic-index">
{% for note in folder.items %}
{% if note.path != "index.md" and note.nav_exclude != true %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title | default: note.basename }}</a></li>
{% endif %}
{% endfor %}
</ul>
{% endif %}
{% endfor %}

