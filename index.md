---
layout: default
title: DevOps
eyebrow: A practical learning path
description: Notes on DevOps culture, Agile delivery, infrastructure, CI/CD, metrics, and reliability.
---

Welcome. Notes on DevOps

## Explore the notes

{% assign note_pages = site.pages | sort: "path" %}
{% for note in note_pages %}
{% if note.path != "index.md" and note.nav_exclude != true %}
### [{{ note.title | default: note.basename }}]({{ note.url | relative_url }})

Open this note from the sidebar or continue browsing the collection.
{% endif %}
{% endfor %}

