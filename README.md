# yhc98002-bit.github.io

Personal academic homepage of **Haocun Ye (叶浩存)**. Plain HTML, CSS and JS: no frameworks, no build tools, no external requests.

Live at: https://haocunye.site/

## Structure

```
├── index.html          # main page: hero, news, publications, projects, about, contact
├── 404.html            # GitHub Pages 404 (styles inlined, self-contained)
├── favicon.svg/.ico, apple-touch-icon.png
├── css/style.css       # the only stylesheet (design tokens and all components)
├── js/main.js          # the only script (theme, nav, reveal, copy-email)
├── assets/
│   ├── fonts/          # self-hosted Instrument Serif (SIL OFL, see OFL.txt)
│   ├── images/         # portrait, og-image (social card), paper thumbnails
│   └── figures/        # figures taken from the papers (home page and blog)
└── blog/
    ├── index.html      # post list
    └── posts/          # one HTML file per post, plus template.html
```

## Local preview

1. Double-click `index.html`. Everything works over `file://` (relative paths throughout).
2. Or run a local server, which matches production:

   ```bash
   python3 -m http.server 8000
   # then open http://localhost:8000
   ```

## Writing a new blog post

1. Copy `blog/posts/template.html` within the same folder and rename it `YYYY-MM-DD-short-slug.html`.
2. Delete its `noindex` line, then update `<title>`, the meta description, the og: tags, `<h1>`, `<time>` (the `datetime` attribute and the visible text) and the tags, and write the body. Headings, lists, quotes, code and figures with captions are already styled.
3. Add an entry card at the top of the list in `blog/index.html` (a comment marks the spot) and a `<url>` entry in `sitemap.xml`.
4. Preview locally, then commit and push.

## Adding a news item, publication or project

All three live in `index.html`; copy the previous block.

- **News**: copy an `<li class="news-item">`, newest first.
- **Publications**: copy an `<article class="pub-item">`. Use `pub-item--no-thumb` for an entry without a picture, or `pub-item--feature` for a full-width figure. BibTeX goes inside `<details class="pub-bib">`.
- **Projects**: copy an `<article class="project-row">`; rows alternate sides automatically. Project figures are plain HTML (`.pfig` components in `css/style.css`), so they follow the theme and reflow on phones.

## Deploying updates

```bash
git status            # check what will be published first
git add <files> && git commit -m "Describe the change" && git push
```

GitHub Pages republishes within a minute or two. Everything in the repo is public and served, so never add private working files.

## Content rules

- Only finished work: published papers, submitted preprints, delivered projects. No unpublished experiment numbers.
- The CRAFT paper's venue is written "EMNLP 2026".
- Nothing from the hospital data: no patient images, no clinical record text, no visit or patient identifiers. Dataset work is described with aggregate numbers only.
- Internship work is described at a high level, with no internal model names, results or media.
- Internal tools (review or rebuttal workbenches, dashboards) never go on this domain.
- Résumé PDFs and raw material files are gitignored and never committed. Site copy never mentions undergraduate education or agriculture/MADA deployments.
- Commit messages carry no AI co-author lines.

## Technical notes

- **Theme**: light (warm paper) by default, follows the system, with a manual toggle saved in `localStorage`. The small inline script in each page's `<head>` prevents a light flash for dark-theme users, so keep it. If the background colours change, update them in `css/style.css` (tokens, written twice for dark mode), each page's `theme-color` metas, `THEME_COLORS` in `js/main.js`, and the inline styles of `404.html`.
- **Fonts**: Instrument Serif is self-hosted in `assets/fonts/` (latin subset, about 15 KB per file) under the SIL Open Font License (`assets/fonts/OFL.txt`).
- **Relative paths** everywhere, so the site works from `file://`, localhost and GitHub Pages alike. The two exceptions are `og:image` (crawlers need absolute URLs) and the 404 page's home link.
- **`.nojekyll`** tells GitHub Pages to serve files as they are. Keep it.
