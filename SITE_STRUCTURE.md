# www.loomsci.com — site structure

Updated: 2026-11-28

## Role

`www.loomsci.com` is the public product home for LoomReport by LoomSci.
The application itself stays at `bob.loomsci.com`.

The old LoomSci article pages remain as a public research library and SEO
archive. They are not deleted or rewritten by the product homepage change.

## Current structure

```text
/
  index.html                     LoomReport product homepage
  assets/css/main.css            shared site styles
  assets/images/loomreport/      product homepage assets (hero screenshot)
  library/index.html             Research Library page 1 (30 stories)
  pages/YYYY/MM/DD/...           published article archive
  cats/<category>/               category archive
  page/N.html                    Research Library pagination, pages 2–12
  about.html                     about page
  policy.html                    policy page
  latest.rss                     legacy archive feed
```

## Rules

- `index.html` is the product homepage and may be maintained directly.
- Do not delete or rewrite article pages just because the homepage changes.
- Product images go under `assets/images/loomreport/`; article images stay under
  `images/YYYY/MM/DD/`.
- GitHub Pages caches CSS for 4 hours. When homepage CSS changes, bump the query
  string on the homepage stylesheet link (`main.css?v=YYYYMMDD-name`).
- Shared nav and footer live in the page HTML. A future template refactor should
  move them into one source, but the first launch changes the homepage only.
- The legacy generator must not overwrite the product homepage. If the archive is
  regenerated later, preserve the product hero and CTA block explicitly.

## Future pages

Only add these when there is enough content to justify them:

```text
/loomreport/       product detail, sample report, FAQ
/pricing/          pricing and credits
```

The archive entry point is now `/library/`; pages 2–12 remain at
`/page/2.html` … `/page/12.html`.

Until then, keep the homepage as a single page:

```text
Hero → 3-step explanation → Research Library
```

## Deploy

- Repository: `jiyanjiang/loomsci_com`
- Branch: `main`
- Host: GitHub Pages + `CNAME` (`www.loomsci.com`)
- Preview locally with a static server before pushing.
