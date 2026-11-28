# WARP.md

This file provides guidance to WARP (warp.dev) and other coding agents working in this repository.

## Project overview

The website for the Cal State Fullerton chapter of Pi Alpha Alpha, the Global Honor Society for Public Affairs and Administration, served at https://paa.csuf.club. It is one of three sites in the POSC Honor Societies family: this one, psa.csuf.club (Pi Sigma Alpha) and the csuf.club portal. Each lives in its own repository.

## Structure

- `_config.yml`: site title, advisor contact, membership fee, Formspree endpoint.
- `_data/`: content that changes each semester (`cycle.yml`, `officers.yml`, `events.yml`, `faq.yml`). Prefer editing these over the templates.
- `_layouts/default.html`, `_layouts/page.html`: page shells.
- `_includes/`: `head.html`, `header.html`, `footer.html`, `deadline.html` (status line), `upcoming.html` (banquet and events).
- `index.html`: home page (why join, eligibility, how it works, upcoming, officers, FAQ).
- `apply/index.html`: the application form. Field `name` attributes are what Formspree emails; don't rename them.
- `members/index.md`: what new members do next (fee, banquet, cords and pin, mailed certificate).
- `privacy.html`, `tou.html`: legal text in the page layout.
- `assets/css/site.css`: all styles. CSUF web palette tokens on `:root`, dark-mode overrides under `prefers-color-scheme: dark`. CSUF orange is decorative only, never text.
- `assets/js/site.js`: deadline status text and form validation and submission.

## Development

```bash
gem install jekyll -v 3.10.0 kramdown-parser-gfm webrick
jekyll serve          # http://localhost:4000
jekyll build          # writes _site/
node test-accessibility.js   # pa11y against _site/, after npm install
```

## Deployment

`.github/workflows/pages.yml` builds with `actions/jekyll-build-pages` and deploys with `actions/deploy-pages` on every push to `main`. The custom domain is set in the repository's Pages settings and in `CNAME`.

## Conventions

- Keep the form open all year. The deadline in `_data/cycle.yml` only changes the status text.
- Keep the mailing-address fields: certificates are mailed to members who miss the banquet.
- Keep FAQ answers in the advisor's own wording.
- Check color contrast against WCAG AA in both light and dark mode when changing colors.
