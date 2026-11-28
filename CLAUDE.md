# easton-gibson-website

Personal site built with Eleventy (11ty). Source lives in `src/`, output in `_site/`.

- `npm start` — dev server (`eleventy --serve`)
- `npm run build` — build to `_site/`

## Portfolio cards

Project cards live in `src/portfolio.njk`. Each links to a page under `src/portfolio-pages/<name>/`, with screenshots in `src/assets/images/<name>/`.

### Cards with an image

A card that shows a screenshot must have **both**:

1. the `card--img` class on the `<a>`: `class="card card--tall card--img"`
2. an `<img class="card__bg" ...>` as the first child

```html
<a class="card card--tall card--img" href="/portfolio/example/">
  <img class="card__bg" src="/assets/images/example/01.png" alt="" loading="lazy">
  ...
</a>
```

The `card__bg` styles only apply under `card--img`. Adding the `<img>` without that class makes the image render as a page-wide background instead of inside the card, and it only appears on hover.
