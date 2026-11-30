# Tim Haley Consulting

Website refresh for Tim Haley Consulting (thermal processing consulting). Scope, audiences,
pages and features are in `documents/PRD.md`.

## Design phase (now)

The work lives in `design/`: a living style guide (`design/index.html`) and page comps, plain
HTML and CSS with no build step.

- Tokens are CSS custom properties in `design/styles.css`; every page in `design/` uses only
  that stylesheet. Show each component once in the style guide and reuse it in comps.
- Copy comes from the PRD or the plan. No lorem ipsum, and no claims about Tim or his work that
  aren't in the PRD.
- Check with `static-check design` (every local link and asset exists).

## Brand reference

`documents/brand/linkedin-banner.jpeg` is Tim's current LinkedIn banner: a mark of three
overlapping bell curves (blue to gold), the wordmark "Tim Haley Consulting" and the line
"Thermal Processing Authority : Food Safety : Regulatory Compliance". Treat the mark and
wordmark as his existing logo: use them, don't redesign them. Tim's own design answers, in
`PRODUCT.md` once it exists, take precedence over anything inferred from the banner.

## Later

The site itself will be a Prism CMS (Laravel + Filament) app at the repo root, built from the
style guide's tokens and components.
