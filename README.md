# JuliaGeophysics Website

Website for the JuliaGeophysics organization, built with [Quarto](https://quarto.org/).

## Building Locally

### Requirements

- [Quarto](https://quarto.org/docs/get-started/) (v1.4+)

### Build

```bash
quarto render
```

This generates the site in the `docs/` directory.

### Preview

```bash
quarto preview
```

This starts a local development server at `http://localhost:3000/` with hot-reload.

## Structure

- `index.qmd` — Home page
- `magnetotellurics/` — MT methods and packages
- `gravity/` — Gravity methods and packages
- `publications/` — Research publications
- `gallery/` — Visualizations and case studies
- `styles.scss` — Custom styling
- `_quarto.yml` — Quarto configuration

## Deploying to GitHub Pages

After pushing changes to `main`, the `docs/` folder is served automatically.

## Contributing

See [JuliaGeophysics](https://github.com/JuliaGeophysics) for more information on contributing to our packages.

---

# JuliaGeophysics.github.io
Homepage for JuliaGeophysics 
