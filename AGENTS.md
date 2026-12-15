# Beyond the Noise: Notes for AI Agents

This repository holds the website for Beyond the Noise: Clarifying AI's
Impact on Learning, a conference at Carnegie Mellon University on May
24-25, 2027. Read [README.md](README.md) first. The rules agents most often
break here:

- This repository is the website: a Jekyll & Plaid site built with the
  theme's gem (`Gemfile`). See [README.md](README.md) to preview and build
  it.
- Pages use CMU's template and the Web Kilt, nothing else. Before writing
  markup, find the component: ask the Web Kilt MCP server
  (https://webkilt.andrew.cmu.edu/mcp) or browse the Components page
  (https://webkilt.andrew.cmu.edu/1/components.html).
- Use the template's classes first, then the Kilt's (`cmu-`). If the Kilt
  lacks something, say so and stop: most gaps get added to the Kilt. Add a
  site-specific class or stylesheet only once you and the user agree the
  need is special to this site, not a gap in the Kilt. Never add an inline
  style.
- When a request calls for substantial style changes to a component, stop
  and look for another component that already does what the user
  describes. Heavy restyling usually means the wrong component was chosen
  (e.g., centering the PreFooter's text over a faded picture and adding a
  tagline makes it a full-width section, so build a `Section--bg-image`).
- Build each page the way the template builds that kind of page: a home
  page is a `Hero` and full-width sections; a page with side navigation is
  a `ContentSidebar` with its header, `cmu/subnav.html` and sidebar
  widgets.
- Dates live in `_data/dates.yml`, and the Subscribe for Event
  Updates link is `subscribe_url` and the Submit a Proposal link is
  `proposal_url`, both in `_config.yml`. Change them
  there, not in the pages.
- The Google Forms aren't embedded in the site, so every link to one opens
  in a new tab (`target="_blank" rel="noopener"`). A button that opens one
  is still a call to action (`Buttons Buttons--alt` with a `Button`), and
  the Kilt adds its new-tab icon. A link to one in a sentence also gets
  `class="external"`.
- Write in AP style, with no serial comma and no em dashes. Use Title Case
  for headings, buttons and tabs. Follow the Web Kilt's
  [writing conventions](https://webkilt.andrew.cmu.edu/1/conventions.html).
- Before breaking a convention or best practice (the template's, the Web
  Kilt's, AP style or this file's), name it and wait for the user to
  confirm, even when the user requested the change. The same goes for
  using an element for its look instead of its meaning, which breaks how
  screen readers and other tools read the page. Examples: a button label
  with no verb ("About the Conference"), a blockquote around a list that
  quotes no one, a heading chosen for its size, a site-specific style or a
  heading level that skips one. Mention a confirmed exception in the
  commit message.
- The site is beyondthenoiseai.org; beyondthenoiseai.com redirects there.
  Both are served from the TLI fleet, which pins the `site.tar.gz`
  attached to each GitHub release.
- Made-up people only in examples and screenshots (e.g., Andrew Carnegie,
  ac00).
- Versions use semantic versioning as plain numbers (e.g., `0.1.0`).
- Use Conventional Commits for commit messages (e.g., `feat: add a page`,
  `fix: correct a link` and `docs: clarify the setup`).
