# Tim Haley Consulting

Website refresh for Tim Haley Consulting (thermal processing consulting). Scope, audiences,
pages and features are in `documents/PRD.md`; Tim's own brief, `PRODUCT.md`, overrides it
where they differ.

## Design phase (now)

The work lives in `design/`: a living style guide (`design/index.html`) and page comps, plain
HTML and CSS with no build step.

- Tokens are CSS custom properties in `design/styles.css`; every page in `design/` uses only
  that stylesheet. Show each component once in the style guide and reuse it in comps.
- Copy comes from `PRODUCT.md`, the PRD or the plan. No lorem ipsum, and no claims about Tim or
  his work that aren't in them.
- Check with `static-check design` (every local link and asset exists).

## Brief and brand

`PRODUCT.md` is the design and content brief from Tim's discovery answers, notably: warm
colours, not blue; real photography, no drawings; no testimonials, video or chatbot in the first
release.

`documents/brand/logo.svg` is Tim's logo (three overlapping curves above "TIM HALEY /
CONSULTING"): use it, don't redesign it. Its colour is still open (see `PRODUCT.md`).
`documents/brand/linkedin-banner.jpeg` is his LinkedIn banner, a reference only.

## Later

The site itself will be a Prism CMS (Laravel + Filament) app at the repo root, built from the
style guide's tokens and components.
