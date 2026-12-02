# Minsung Cho's academic website

Personal website with a research profile, publications, and CV. [Visit the site](https://nninept.github.io/).

The site uses Jekyll and [al-folio v1.2](https://github.com/alshedivat/al-folio/releases/tag/v1.2). The theme and feature plugins are versioned in [Gemfile](Gemfile) and enabled in [_config.yml](_config.yml).

## Editing the site

| Content | Source |
| --- | --- |
| Homepage and profile | [_pages/about.md](_pages/about.md) |
| News | [_news/](_news/) |
| Publications | [_bibliography/papers.bib](_bibliography/papers.bib) |
| CV details and PDF link | [assets/json/resume.json](assets/json/resume.json) and [_pages/cv.md](_pages/cv.md) |

## Preview and deployment

With Docker running, build and preview the site locally.

```sh
docker compose up --build
```

Open [the local preview](http://localhost:8080/). For other build setups and customization options, see the [al-folio v1.2 documentation](https://github.com/alshedivat/al-folio/tree/v1.2/docs).

The [Deploy site workflow](.github/workflows/deploy.yml) builds changes to the site on `main` and publishes the output on the `gh-pages` branch. Check the [Actions tab](https://github.com/nninept/nninept.github.io/actions) for build and deployment status.
