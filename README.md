# Iván Zamorano — Personal Website

Personal academic / professional website, modeled after [woomora.github.io](https://woomora.github.io/).
Built with Jekyll using the `pages-themes/minimal` remote theme, hosted on GitHub Pages.

## Structure

```
.
├── _config.yml          # Site configuration (title, theme, plugins)
├── Gemfile              # Ruby dependencies (only needed for local preview)
├── index.md             # English: About page
├── research.md          # English: Research
├── teaching.md          # English: Teaching
├── publicgoods.md       # English: Public Goods
├── photo.md             # English: Photo
├── es/
│   ├── index.md         # Spanish: Sobre mí
│   ├── research.md      # Spanish: Investigación
│   ├── teaching.md      # Spanish: Docencia
│   ├── publicgoods.md   # Spanish: Bienes Públicos
│   └── photo.md         # Spanish: Foto
└── images/
    └── profile_picture.jpg
```

## Deploying to GitHub Pages

1. Create a new public repository on GitHub named exactly `YOUR-USERNAME.github.io`
   (replace `YOUR-USERNAME` with your actual GitHub username).
2. Upload all the files in this folder to that repository:
   - Web UI: drag and drop everything into the repo's "Add file → Upload files" page.
   - Or via git: `git init`, `git add .`, `git commit -m "Initial site"`,
     `git remote add origin git@github.com:YOUR-USERNAME/YOUR-USERNAME.github.io.git`,
     `git push -u origin main`.
3. In the repo's **Settings → Pages**, confirm "Source" is set to "Deploy from a branch",
   branch `main` / folder `/ (root)`.
4. Wait 1–3 minutes. The site will be live at `https://YOUR-USERNAME.github.io/`.

## Editing content

All page content lives in `.md` (Markdown) files. Edit them directly on GitHub
(pencil icon on each file) or locally.

Each page starts with a YAML front-matter block:

```yaml
---
layout: default
title: Research
---
```

Don't delete that block — it tells Jekyll how to render the page.

## Local preview (optional)

If you want to preview the site on your computer before pushing:

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

Requires Ruby 3.x. Skip this if you'd rather just push and view the result on
GitHub Pages.

## Theme reference

Theme: [pages-themes/minimal](https://github.com/pages-themes/minimal).
To customize CSS, create `assets/css/style.scss` — see the theme repo for
override instructions.
