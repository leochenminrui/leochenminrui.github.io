# Minrui Chen · 陳 民瑞

[Japanese](https://leochenminrui.github.io/ja/) and [English](https://leochenminrui.github.io/en/) academic homepage.

The site covers research interests, publications, invited talks, education, experience, academic service and scholarships. It supports mobile layouts and light and dark themes.

## Edit and preview

The build uses the Python 3 standard library.

```sh
python3 scripts/build.py
python3 -m http.server 8000 --directory site
```

Open <http://localhost:8000/ja/> or <http://localhost:8000/en/>.

- `data/biography.json` and `data/experience.json` list degrees, research roles and internships.
- `data/publications.json` holds the records for published and accepted papers and preprints.
- `data/research.json` connects the research overview to the publication records.
- `data/talks.json` lists invited talks and seminars. Earlier poster records remain archived in `data/presentations.json`.
- [Source notes](data/SOURCES.md) document authorship, status, links and venue information.
- `scripts/build.py` renders the bilingual pages and their metadata.
- `site/assets/` contains styles, interactive controls and the profile avatar.

Rebuild after changing data or templates and commit the generated pages with the source. The website can also be served directly from `site/`.

## Publishing

GitHub Pages is configured to deploy from GitHub Actions. A push to `main` builds and publishes `site/` using `.github/workflows/pages.yml`.

The design continues the restrained academic style used in the MankeiChan homepage, originally inspired by [Kairi Furui's website](https://www.yumizsui.com/en/). All website code is an original implementation.
