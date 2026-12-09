# Beyond the Noise: Notes for AI Agents

This repository holds the materials for Beyond the Noise: Clarifying AI's
Impact on Learning, a conference at Carnegie Mellon University on May
24-25, 2027. Read [README.md](README.md) first. The rules agents most often
break here:

- Each kind of material gets its own top-level folder. The website is in
  `website/`; posters, signs, QR codes and the like go in folders of their
  own, never inside `website/`.
- The website is a Jekyll & Plaid site built with the theme's gem
  (`website/Gemfile`); see [website/README.md](website/README.md) to
  preview and build it.
- Pages use CMU's template and the Web Kilt, nothing else. Before writing
  markup, find the component: ask the Web Kilt MCP server
  (https://webkilt.andrew.cmu.edu/mcp) or browse the Components page
  (https://webkilt.andrew.cmu.edu/1/components.html).
- Use the template's classes first, then the Kilt's (`cmu-`). If the Kilt
  lacks something, say so and stop: most gaps get added to the Kilt. Add a
  site-specific class or stylesheet only once you and the user agree the
  need is special to this site, not a gap in the Kilt. Never add an inline
  style.
- Build each page the way the template builds that kind of page: a home
  page is a `Hero` and full-width sections; a page with side navigation is
  a `ContentSidebar` with its header, `cmu/subnav.html` and sidebar
  widgets.
- Dates live in `website/_data/dates.yml`, and the Subscribe for Event
  Updates link is `subscribe_url` and the Submit a Proposal link is
  `proposal_url`, both in `website/_config.yml`. Change them
  there, not in the pages.
- Write in AP style, with no serial comma and no em dashes. Use Title Case
  for headings, buttons and tabs. Follow the Web Kilt's
  [writing conventions](https://webkilt.andrew.cmu.edu/1/conventions.html).
- The site is beyondthenoiseai.org; beyondthenoiseai.com redirects there.
  Both are served from the TLI fleet, which pins the `site.tar.gz`
  attached to each GitHub release.
- Made-up people only in examples and screenshots (e.g., Andrew Carnegie,
  ac00).
- Versions use semantic versioning as plain numbers (e.g., `0.1.0`).
