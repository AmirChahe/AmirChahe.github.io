# amirchahe.github.io

Personal academic website of **Amirhosein Chahe**, Ph.D. student in Electrical Engineering at Drexel University.

Live at <https://amirchahe.github.io>. Built with Jekyll from the [al-folio](https://github.com/alshedivat/al-folio) template (v1.2).

## Updating the site

Every push to `main` runs the **Deploy site** GitHub Action, which builds the site and publishes it to the `gh-pages` branch (GitHub Pages serves from that branch).

| To change                       | Edit                                                                          |
| ------------------------------- | ----------------------------------------------------------------------------- |
| Bio, photo caption, home layout | `_pages/about.md`                                                             |
| Profile photo                   | `assets/img/prof_pic.jpg`                                                     |
| Publications                    | `_bibliography/papers.bib` (thumbnails in `assets/img/publication_preview/`)  |
| Publication project pages       | `_pages/publications/<slug>.md` (figures in `assets/img/publications/<slug>/`) |
| Posters                         | `assets/pdf/posters/` (linked with the `poster` field in `papers.bib`)        |
| Talk slides                     | `assets/pdf/slides/` (linked with the `slides` field in `papers.bib`)         |
| News on the home page           | add a file to `_news/` (copy an existing one and change `date` and the text)  |
| Web CV (`/cv/`)                 | `_data/cv.yml`                                                                |
| Downloadable CV PDF             | `assets/pdf/Amirhosein_Chahe_CV.pdf`                                          |
| Email / GitHub / Scholar icons  | `_data/socials.yml`                                                           |
| Venue badge colors              | `_data/venues.yml`                                                            |
| Site title, SEO, feature flags  | `_config.yml`                                                                 |

### Publication entries

Besides the usual BibTeX fields, `papers.bib` supports these al-folio fields:

- `abbr` – venue badge (colors in `_data/venues.yml`)
- `selected = {true}` – also show the paper on the home page
- `preview` – thumbnail file name in `assets/img/publication_preview/`
- `arxiv`, `pdf`, `html`, `code`, `website`, `video`, `poster`, `slides` – link buttons
- `abstract`, `bibtex_show = {true}` – expandable abstract and BibTeX
- `award`, `award_name` – award button
- `project_page` – path of the paper's project page (for example `/publications/query3d/`); links the title and adds a "Project" button

### Publication project pages

Each paper has a one-page summary in `_pages/publications/`. Copy an existing page to add one. Its front matter sets the header (`title`, `venue_abbr`, `year`, `venue`, `authors`, `affiliations`, `award`), the link buttons (`links`), the `tldr` box and the `bibtex` block; the body is the write-up in Markdown, with figures added through `{% include figure.liquid %}`. The layout is `_layouts/publication.liquid`.

## Local preview (optional)

With Docker:

```bash
docker compose up
```

then open <http://localhost:8080>. Without Docker you need Ruby 3.3, Bundler, Node.js and ImageMagick (`bundle install && npm ci && bundle exec jekyll serve`). See [docs/INSTALL.md](docs/INSTALL.md).

## Local customizations

- `_includes/news.liquid` overrides the theme's news list to show dates as month and year.
- Template demo content, the al-folio maintainers' CI workflows, and the blog/projects/teaching pages were removed. To bring a feature back, copy it from the al-folio v1.2 template.

More customization docs: [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md) and [docs/FAQ.md](docs/FAQ.md).
