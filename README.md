# Bo Hu's Personal Homepage

Source code of my academic homepage: https://hubo1231.github.io

Built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template.

## Local preview

```bash
cd ~/Hubo1231.github.io
docker compose up -d
docker compose exec jekyll-site jekyll serve -H 0.0.0.0 -w --config _config.yml,_config_docker.yml
# Open http://localhost:4000
```

## Editing guide

- `_config.yml` — site title, sidebar author info, links, publications categories
- `_data/navigation.yml` — top navigation bar
- `_pages/about.md` — homepage content
- `_pages/cv.md` — CV page
- `_pages/publications.html` — publications page; add a paper as a Markdown file in `_publications/`
- `_portfolio/` — one Markdown file per project
- `images/profile.png` — sidebar avatar (replace with your photo)
- `files/` — PDFs (e.g. CV PDF), available at `/files/<filename>`
