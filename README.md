# Beyond the Noise

The website for Beyond the Noise: Clarifying AI's Impact on Learning, a
conference at Carnegie Mellon University on May 24-25, 2027. It's a
[Jekyll & Plaid](https://themes.andrew.cmu.edu/jekyll-and-plaid/) site,
built with Jekyll 4 and the theme's gem, and served from the TLI fleet at
https://beyondthenoiseai.org/ (beyondthenoiseai.com redirects there).

| File                    | What                                                             |
| ----------------------- | ---------------------------------------------------------------- |
| `index.html`            | Home page: hero, intro, conference days, call for proposals      |
| `call-for-proposals.md` | Call for Proposals, at `/call-for-proposals/`                    |
| `program.html`          | Program, at `/program/` (to be announced for now)                |
| `about.md`              | About and Who Should Attend, at `/about/`                        |
| `faq.html`              | FAQ, at `/faq/`                                                  |
| `_data/dates.yml`       | The Important Dates and conference days                          |
| `_config.yml`           | Site name, footer, and the Subscribe and Submit a Proposal links |

## Preview

    bundle install
    bundle exec jekyll serve    # http://127.0.0.1:4000/

To preview with a local copy of the Web Kilt's line 1, served on port 3101
by its docs server, add `--config _config.yml,_config.dev.yml`.

Each push to `main` also publishes a preview copy on GitHub Pages, at
https://www-dev.beyondthenoiseai.org/. It asks search engines not to index
it; beyondthenoiseai.org is the real site.

## Build

    bundle exec jekyll build          # into _site/

## Dates

Fill in a milestone's `date` in `_data/dates.yml` in AP style (e.g.,
"Feb. 1, 2027"). A milestone without one shows "To Be Announced."

## Releases

Tags are bare version numbers (e.g., `0.1.0`). Pushing a tag and making its
GitHub release attaches the built website as `site.tar.gz`, which the TLI
fleet pins and serves.
