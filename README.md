# DevOps Notes

This repository is a Jekyll site ready for GitHub Pages.

Before publishing, update `url` and `baseurl` in [`_config.yml`](_config.yml)

GitHub Actions deploys the site automatically when `main` or `master` is pushed. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

## Adding notes

Add any `.md` file in any folder. Give it front matter so Jekyll renders it and the automatic sidebar can discover it:

```yaml
---
title: A useful note
---
```

The filename and folder name do not need to follow a module naming convention. Pages are listed alphabetically by path. Add `nav_exclude: true` to the front matter when a page should stay out of the sidebar and home index.
