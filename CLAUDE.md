# CLAUDE.md

This repo is Amirhosein Chahe's personal website (<https://amirchahe.github.io>), created from the al-folio v1.2 template. See [README.md](README.md) for where each piece of content lives.

Differences from the upstream template that override what `AGENTS.md` and `docs/` say:

- `baseurl` is **blank** (user site at the domain root), not `/al-folio`. Build with plain `bundle exec jekyll build`; the dev server is at `http://localhost:4000/`.
- Local overrides of theme files are allowed here (this is a user site, not the template repo). Current overrides: `_includes/news.liquid` (dates as `%b %Y`) and `_layouts/bib.liquid` (copied from `al_folio_core` 1.0.15; an entry's `project_page` field links its title and adds a "Project" button). When upgrading `al_folio_core`, re-copy the gem's `bib.liquid` and re-apply that change.
- Each publication has a project page in `_pages/publications/<slug>.md` using the site's own `_layouts/publication.liquid` (header, links, TL;DR, BibTeX from front matter; write-up in the body). Figures live in `assets/img/publications/<slug>/`, videos in `assets/video/publications/`, posters in `assets/pdf/posters/`, talk slides in `assets/pdf/slides/`, shown as a swipeable gallery by `_includes/slide_gallery.liquid` from `assets/img/publications/<slug>/slides/slide-NN.jpg`.
- `test/` and all CI workflows except `.github/workflows/deploy.yml` were removed, so the template's integration tests, style-contract lint and visual tests do not apply.

`AGENTS.md`, `docs/ARCHITECTURE.md` and `docs/BOUNDARIES.md` still describe how the al-folio gems fit together.
