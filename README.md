# yzc-666.github.io

Personal homepage of **Zichao Yu**, PhD student at the University of Hong Kong. The site covers mechanistic interpretability and large language model post-training.

The static pages follow [Yifei Wang’s academic homepage](https://github.com/YiifeiWang/YiifeiWang.github.io) and the [jemdoc](http://jemdoc.jaboc.net/) style.

## Where things live

- `index.html` holds the profile, research interests, selected publications and contact links.
- `news.html` holds the news entries, newest first.
- `publications_topic.html` groups papers by research topic.
- `publications_date.html` lists papers in reverse chronological order within each publication type.
- `jemdoc.css` holds the styles. The profile image is in `assets/img/prof_pic.jpg`.

When adding a paper, update both publication lists and the homepage if it is a selected paper. The four pages share the same sidebar markup. The old `publications.html` and `site/` URLs forward to the new locations.

Open `index.html` in a browser to preview the site. GitHub Pages serves the root of `main` on push. The empty `.nojekyll` file keeps the HTML static. The workflow in `.github/workflows/deploy.yml` is a manual fallback.
