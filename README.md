# yzc-666.github.io

Personal homepage of **Zichao Yu**, PhD student at the University of Hong Kong. The site covers mechanistic interpretability and large language model post-training.

The layout follows the classic [jemdoc](http://jemdoc.jaboc.net/) academic style: a menu on the left and plain HTML pages on the right.

## Where things live

- `site/index.html` holds the bio, research interests, selected publications and contact links.
- `site/news.html` holds the news entries, newest first.
- `site/publications.html` holds the full publication list, grouped by year.
- `site/jemdoc.css` holds all styles. Link badges use `<a class="badge arxiv|pdf|code|website|...">`.
- `site/assets/img/prof_pic.jpg` is the photo.

The menu is repeated in each page. If you add a page, add it to the menu in every page.

Open `site/index.html` in a browser for a local preview. GitHub Pages publishes the contents of `site/` through `.github/workflows/deploy.yml` on pushes to `main`. The workflow can also be run manually from the Actions tab.
