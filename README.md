# COMTIP website

COMTIP (Computational Modelling of Social Tipping Points) is a collaboration between RIVM and the University of Amsterdam. The project studies when changes in individual behaviour spread through a population, with a focus on healthy food choices and the energy transition.

## Editing the site

- Edit [`index.html`](index.html) for the landing page’s research summaries, team, outputs, and contact information.
- Edit [`assets/css/landing.css`](assets/css/landing.css) for the page styles. The animated Netherlands map and tipping-point illustration use [`dual.js`](assets/js/dual.js), [`nl-data.js`](assets/js/nl-data.js), and [`tipping-model.js`](assets/js/tipping-model.js).
- See [`_config.yml`](_config.yml) for Jekyll settings and the list of files excluded from the published site.

## Preview locally

With Ruby 3.3 and Bundler installed, run these commands from the repository root. They use the same GitHub Pages dependencies as the [site checks](.github/workflows/site-checks.yml).

```sh
export BUNDLE_GEMFILE="$PWD/.github/ci/Gemfile"
bundle install
bundle exec jekyll serve --baseurl ''
```

Open <http://localhost:4000/> to preview the site. The project uses [Jekyll](https://jekyllrb.com/) and includes the [Beautiful Jekyll](https://beautifuljekyll.com/) theme by Dean Attali; see [LICENSE](LICENSE).
