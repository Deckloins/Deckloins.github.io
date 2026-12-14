# Deckloins.github.io

Source of <https://deckloins.github.io>, my CTF and Hack The Box writeups.

The site is built with [Zola](https://www.getzola.org/), a static site
generator that turns Markdown files into HTML.

## Build locally

You need Zola 0.23.6 (the version the deploy workflow pins).

```sh
zola serve            # preview at http://127.0.0.1:1111, rebuilds on save
zola build            # write the site to public/
zola build --drafts   # include drafts, such as the edge-cases test page
zola check            # build without writing, and check links
```

## Add a writeup

Create `content/writeups/<slug>.md`. It is served at `/writeups/<slug>/`.
The front matter is TOML between `+++` lines:

```toml
+++
title = "Star Expression"
date = 2026-01-31            # day the challenge was solved
description = "One sentence, shown in the list and in link previews."
[taxonomies]
tags = ["re"]                # one or more of: pwn, re, web, crypto, forensics, steg, misc, box
[extra]
event = "UnitedCTF 2026"
toc = false                  # true adds a table of contents
+++
```

Required: `title`, `date`, `description`, at least one tag, and `event`.
Optional: `toc` (defaults to off) and `draft = true`, which keeps a page out of
a normal build.

Files under `content/writeups/` are not run through Zola's template engine
(`skip_content_templating` in `config.toml`), so payloads such as `{{7*7}}`
appear as written.

## Layout

| Path | What it holds |
| --- | --- |
| `config.toml` | Site settings, including the homepage tagline under `[extra]` |
| `content/` | Pages and writeups in Markdown |
| `templates/` | HTML templates; `base.html` holds the head, header and footer |
| `sass/site.scss` | The stylesheet, compiled to `site.css` |
| `static/` | Files copied as they are, such as the favicon |

## Deploy

Every push to `main` runs `.github/workflows/pages.yml`, which builds the site
with the official [`getzola/github-pages`](https://github.com/getzola/github-pages)
action and publishes it with `actions/deploy-pages`. In the repository
settings, Pages must use **GitHub Actions** as its source.
