# Beyond the Noise Website

The website for Beyond the Noise: Clarifying AI's Impact on Learning, a
conference at Carnegie Mellon University on May 24-25, 2027. It's a
[Jekyll & Plaid](https://themes.andrew.cmu.edu/jekyll-and-plaid/) site,
built with Jekyll 4 and the theme's gem, and served from the TLI fleet at
https://beyondthenoiseai.org/ (beyondthenoiseai.com redirects there).

| File                    | What                                                      |
| ----------------------- | --------------------------------------------------------- |
| `index.html`            | Home page: hero, intro, conference days, Important Dates  |
| `call-for-proposals.md` | Call for Proposals, at `/call-for-proposals/`             |
| `program.html`          | Program, at `/program/` (to be announced for now)         |
| `about.md`              | About and Who Should Attend, at `/about/`                 |
| `_data/dates.yml`       | The Important Dates and conference days, used by both pages |
| `_config.yml`           | Site name, footer and the Subscribe for Event Updates link |

## Preview

    cd website
    bundle install
    bundle exec jekyll serve --config _config.yml,_config.dev.yml   # http://127.0.0.1:4000/

`_config.dev.yml` loads the Web Kilt from a local copy at
http://127.0.0.1:3101 (the kit's line 1 docs server) until the kit's line 1
has a release.

Each push to `main` also publishes a preview copy on GitHub Pages, at
https://www-dev.beyondthenoiseai.org/. It asks search engines
not to index it; beyondthenoiseai.org is the real site.

## Build

    bundle exec jekyll build          # into website/_site/

## Dates

Fill in a milestone's `date` in `_data/dates.yml` in AP style (e.g.,
"Feb. 1, 2027"). A milestone without one shows "To Be Announced."
