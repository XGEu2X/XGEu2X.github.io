# Template examples (not published)

This folder holds the al-folio template's sample blog posts, kept as a reference for
how to use each blog feature. Jekyll ignores folders that start with `_` (unless they
are configured as collections), so nothing in here appears on the website.

## How to use an example

1. Find the feature you want in the list below and open the file to see the exact code.
2. Create your own post in `_posts/` named `YYYY-MM-DD-title.md`, copying the front matter
   flags and snippets you need.
3. To preview an example exactly as the template shows it, copy the file temporarily into
   `_posts/` and open http://127.0.0.1:4000/blog/ while the local server runs. Remove it
   again before publishing.

Some examples rely on files that are still in the site, for example images in
`assets/img/`, the notebook in `assets/jupyter/`, or the bibliography in
`assets/bibliography/`.

The template's sample **news** items (shown on the About page) are in `news/`:
`announcement_1.md` (short inline item), `announcement_2.md` (item with its own page,
`inline: false` + `title`), and `announcement_3.md` (inline item with emoji). New news
items go in `_news/`.

The blog settings that were removed from `_config.yml` (sample external posts from
Medium/Google and the sample tag list) are in `blog-config-examples.yml`.

## Sample posts

| File                                                 | Shows how to use                       |
| ---------------------------------------------------- | -------------------------------------- |
| `blog-posts/2015-03-15-formatting-and-links.md`      | Basic formatting, lists and links      |
| `blog-posts/2015-05-15-images.md`                    | Images                                 |
| `blog-posts/2015-07-15-code.md`                      | Code blocks                            |
| `blog-posts/2015-10-20-disqus-comments.md`           | Disqus comments                        |
| `blog-posts/2015-10-20-math.md`                      | Math (MathJax), numbered equations     |
| `blog-posts/2018-12-22-distill.md`                   | Distill-style article layout           |
| `blog-posts/2020-09-28-twitter.md`                   | Embedded tweets                        |
| `blog-posts/2021-07-04-diagrams.md`                  | Mermaid diagrams                       |
| `blog-posts/2022-02-01-redirect.md`                  | Post that redirects to a URL or PDF    |
| `blog-posts/2022-12-10-giscus-comments.md`           | Giscus comments (GitHub Discussions)   |
| `blog-posts/2023-03-20-table-of-contents.md`         | Table of contents                      |
| `blog-posts/2023-03-21-tables.md`                    | Bootstrap tables                       |
| `blog-posts/2023-04-24-videos.md`                    | Videos                                 |
| `blog-posts/2023-04-25-audios.md`                    | Audio                                  |
| `blog-posts/2023-04-25-sidebar-table-of-contents.md` | Table of contents in a sidebar         |
| `blog-posts/2023-05-12-custom-blockquotes.md`        | Tip / warning / danger blockquotes     |
| `blog-posts/2023-07-04-jupyter-notebook.md`          | Embedding a Jupyter notebook           |
| `blog-posts/2023-07-12-post-bibliography.md`         | Citations and a bibliography in a post |
| `blog-posts/2023-12-12-tikzjax.md`                   | TikZ drawings                          |
| `blog-posts/2024-01-26-chartjs.md`                   | Chart.js charts                        |
| `blog-posts/2024-01-26-echarts.md`                   | ECharts charts                         |
| `blog-posts/2024-01-26-geojson-map.md`               | GeoJSON maps                           |
| `blog-posts/2024-01-27-advanced-images.md`           | Image sliders and comparisons          |
| `blog-posts/2024-01-27-code-diff.md`                 | Code diffs                             |
| `blog-posts/2024-01-27-vega-lite.md`                 | Vega-Lite charts                       |
| `blog-posts/2024-04-15-pseudocode.md`                | Pseudocode (algorithm blocks)          |
| `blog-posts/2024-04-28-post-citation.md`             | Making a post citable                  |
| `blog-posts/2024-04-29-typograms.md`                 | Typograms (ASCII diagrams)             |
| `blog-posts/2024-05-01-tabs.md`                      | Tabs                                   |
| `blog-posts/2024-12-04-photo-gallery.md`             | Photo galleries                        |
| `blog-posts/2025-03-26-plotly.md`                    | Plotly charts                          |
