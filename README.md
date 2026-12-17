# ericescalante.github.io

Personal tech blog for [Eric Escalante](https://ericescalante.com) — full-stack and platform engineering notes on Ruby, Go, Python and BigQuery.

## About the site

- **Stack:** [Jekyll](https://jekyllrb.com/) with the remote [Cayman theme](https://github.com/pages-themes/cayman) (`pages-themes/cayman@v0.2.0`)
- **Hosting:** GitHub Pages, served from `ericescalante.com` (custom domain via `CNAME`)
- **Posts:** Markdown files in `_posts/`, published at `/:categories/:title/`
- **Homepage:** the 5 most recent posts, paginated via `jekyll-paginate`
- **Extras:** tag pages (`/tags/`), Atom feed (`/feed/`), sitemap, 404 page

## Repository layout

```
├── _config.yml          # Site config, theme, plugins, author info
├── index.md             # Homepage (about-me + recent posts)
├── _posts/              # Blog posts (Markdown, YYYY-MM-DD-title.md)
├── about/index.md       # About page
├── posts/index.html     # Archive of all posts
├── tags/                # Tag index pages
├── feed/                # Atom feed template
├── images/              # Profile, avatar and post images
├── CNAME                # Custom domain: ericescalante.com
└── 404.md               # Not-found page
```

## Local development

The `github-pages` gem provides the Cayman theme for local preview (on GitHub Pages it is bundled and needs no Gemfile entry):

```sh
bundle install
bundle exec jekyll serve        # http://localhost:4000
```

## Writing a new post

Create a Markdown file in `_posts/` named `YYYY-MM-DD-slug.md`:

```yaml
---
layout: post
title: "My new post"
date: 2026-12-17
categories: [engineering]
tags: [go, bigquery]
---

Post content here.
```

The post will automatically appear on the homepage, in the archive, and (if it has tags) on the tag pages.

## Deploying

Push to `main` and GitHub Pages builds and publishes the site — no manual deploy step required.
