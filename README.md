# dotpy

Personal blog of Yash Bijlani — tech, essays, and research notes.
Live at <https://yashbijlani.github.io>. Newsletter on Substack: `substack_url` in `_config.yml`.

## Run locally

Requires Ruby 3+ and Bundler (`gem install bundler` if missing).

```bash
bundle config set --local path vendor/bundle   # Arch: system gemdir is read-only
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Write a post

Create `_posts/YYYY-MM-DD-title-slug.md`:

```markdown
---
title: "Post title"
description: "One-line summary shown on listings."
categories: [tech]        # tech | essays | research
tags: [jekyll, meta]
---

Markdown body.
```

Push to `main` — GitHub Actions (`.github/workflows/pages.yml`) builds and deploys.

## Substack

Canonical newsletter: <https://thedotpy.substack.com> (`dotpy.substack.com` is a
dormant 2022 placeholder owned by someone else). The site links out to it from the header,
footer, homepage, and every post. Publish posts on both, or link a GitHub post
from the Substack edition.
