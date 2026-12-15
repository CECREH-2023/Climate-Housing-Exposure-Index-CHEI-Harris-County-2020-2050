# GitHub Pages deployment

The dashboard is published at [the CECREH dashboard site](https://CECREH-2023.github.io/Climate-Housing-Exposure-Index-Harris-County-2020-2050-Dashboard/). The repository uses branch `main` and the repository root as its GitHub Pages source.

## Update the existing site

Commit the complete, validated changes to the publishing branch. Keep `index.html`, `.nojekyll`, the compatibility HTML, source files, and documentation together in the repository. After pushing, check the Pages build in Actions and open the live site to confirm the new version.

The analytical data and BokehJS are embedded in `index.html`. Viewing the static site needs no Python service; optional CARTO/OpenStreetMap basemap tiles use the network. The separate local application provides viewport queries over the full housing-point arrays.

## Rebuild and preview

See [the reproducibility guide](docs/REPRODUCING.md) for local installation, processed-data rebuilding, and the separate source-geodatabase requirement.

```bash
python build_dashboard.py
python scripts/validate_dashboard.py
```

Run those commands from the repository root in the documented Python environment. Inspect both HTML files and confirm their contents agree. A successful local build does not by itself confirm GitHub Pages deployment.

## Deploy a fork

In the fork's **Settings → Pages**, choose **Deploy from a branch**, the intended branch, and **/(root)**. Retain `.nojekyll`. GitHub supplies the fork's own public URL after deployment; the CECREH URL above belongs to this repository.

Use the included Docker configuration only for a separately configured application host. GitHub Pages does not run the Python viewport-query service.
