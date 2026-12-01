<img src="./docs/images/lura-logo-header.svg" width="300" />

# The Lura Project website

The source of [luraproject.org](https://luraproject.org): a single static page with no build step.

## Editing

Everything the site serves is in `docs/`:

- `docs/index.html`: the page
- `docs/assets/site.css`: the styles (the palette is at the top, as CSS variables)
- `docs/images/`, `docs/pdf/`: images and the Technical Charter

Two files are embedded by the [Lura repository README](https://github.com/luraproject/lura), so keep them at their paths: `docs/images/lura-logo-header.svg` and `docs/images/docs/lura-gateway.png`.

## Preview

```shell
python3 -m http.server -d docs 8080
```

Then open http://localhost:8080.

## Publishing

GitHub Pages serves the `docs/` folder of the `master` branch. Push to `master` and the site updates.
