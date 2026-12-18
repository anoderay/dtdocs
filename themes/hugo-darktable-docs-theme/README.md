# hugo-darktable-docs-theme

The theme of darktable's documentation website.

It needs only Hugo (0.158 or newer): no Node, no npm, no Sass. Hugo bundles the
plain CSS in `assets/css/` with `css.Build` (entry point `main.css`, design values
in `tokens.css`) and the JavaScript in `assets/js/` with `js.Build` (entry point
`main.js`, one module per feature).

## Naming

- Theme components: `dt-component`, their parts `dt-component__part`, variants
  `dt-component--variant` (e.g. `dt-switcher`, `dt-switcher__menu`, `dt-switcher--up`).
- States: `is-state` (`is-open`, `is-current`, `is-menu-open`). Where an ARIA attribute
  already says it (`aria-expanded`, `aria-current`), the CSS styles that attribute.
- Without a prefix: classes set by the content (`w50`, `icon`, `inline` from image
  paths, `technical-info` from the details shortcode) and the helpers `visually-hidden`
  and `visually-hidden-focusable`.
- JavaScript finds elements by `data-` attributes only, never by these classes.
- IDs: `dt-…` in kebab-case. Custom properties: see `tokens.css` (`--color-…`, `--z-…`, …).

## Third-party files

Copied into the theme, unchanged, with their licenses:

- `assets/icons/`: a few [Bootstrap Icons](https://icons.getbootstrap.com) (MIT), inlined by `layouts/_partials/icon.html`
- `assets/js/vendor/lunr.js`: [lunr](https://lunrjs.com) (MIT), the site search

## Site search

`js/search.js` builds a lunr index from `index.json`, which `layouts/home.json`
generates for every language (`outputs: home: [HTML, JSON]` in the site config).
