# Climate Housing Exposure Index dashboard guide

The [live dashboard](https://CECREH-2023.github.io/Climate-Housing-Exposure-Index-Harris-County-2020-2050-Dashboard/) explores how future precipitation extremes overlap with housing, population, social vulnerability, and land-use change in Harris County, Texas. It is a screening and research tool. Projections are scenarios and do not determine individual-property losses or eligibility.

Documentation reviewed September 6, 2026. This guide replaces the duplicated Word and PDF deployment exports so commands and access links have one maintained source.

## Access modes

| Mode | How to open it | Coverage |
|---|---|---|
| GitHub Pages | Open the live link above | Embedded analytical layers and a housing-point preview |
| Standalone | Open `index.html` in a modern browser | Same embedded data; optional basemap tiles require internet |
| Local application | Run `python server.py` | Adds viewport requests over full processed housing-point arrays |
| Container | Use the included Dockerfile on a compatible host | Local-application behavior on that host |

The compatibility file `climate_housing_exposure_index_dashboard.html` contains the same standalone dashboard as `index.html`.

## Data coverage and interpretation

The source inventory exposes 32 vector layers. Prepared assets contain 1,115 census tracts, 155 ZIP-code boundaries, four commissioner precincts, 20,344 changed parcels, 1,093,063 single-family locations, and 11,572 multifamily locations. The static point view uses a deterministic preview; the density grid summarizes all supplied housing locations.

Tract, ZIP, and precinct controls support location and screening. ZIP and precinct briefs summarize intersecting tracts and are not official estimates for those administrative boundaries. Source points, tract aggregates, and display interpolation surfaces have different meanings.

The compound-hotspot layer preserves eight combinations of high precipitation, household growth, and social vulnerability. Its supplied 80th-percentile thresholds are 203.603 mm for GMT +2.5°C precipitation, 746 additional households, and SVI 0.88386. Five tracts exceed all three cutoffs. These are relative screening categories, not observed damage outcomes.

## Local installation

Use the pinned [requirements](../requirements.txt) in a separate Python environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python server.py
```

The activation line is for macOS/Linux. On Windows, activate the same environment with `.venv\Scripts\activate`. Alternatively, create the included Conda environment:

```bash
conda env create -f environment.yml
conda activate climate-housing-dashboard
python server.py
```

Open `http://127.0.0.1:8050/`. The local `/api/health` endpoint reports service readiness, `/api/metadata` reports the prepared-data audit, and `/api/housing-points` returns capped viewport-filtered locations. These service endpoints are unavailable on GitHub Pages.

## Rebuild from prepared data

From the repository root:

```bash
python build_dashboard.py
python scripts/validate_dashboard.py
```

The builder serializes analytical layers, ZIP/precinct boundaries, legends, reports, methods, and BokehJS into the standalone HTML. The validator checks data counts, geometry and point-array consistency, layer configuration, and hotspot definitions. Browser checks are separate from data validation.

## Rebuild from the source geodatabase

The File Geodatabase is an external input and is not included in this repository. Obtain the study's source version before attempting an exact upstream rebuild; a current replacement may differ.

```bash
python preprocess_data.py --gdb /path/to/source.gdb --output data
python build_dashboard.py
python scripts/validate_dashboard.py
```

The source path is an example to replace with the acquired input. Preprocessing reads the geodatabase, joins tract metrics by GEOID, simplifies web geometry, builds housing-density and point-query assets, and derives display surfaces. Rebuilding replaces prepared files; use a working copy and compare it with the checked-in reference version.

The geodatabase reader does not expose the four source-described `gmt_*_pr_Kriging` datasets. The supplied implementation fits ordinary-kriging display surfaces from 246 climate points, using an exponential semivariogram and a masked county grid. Those derived surfaces are not the original rasters and do not add independent climate-model resolution. Two CHEI 2050 feature classes have identical values and are consolidated into one menu item.

## Using the controls

Select a map layer to update its legend, histogram, hover information, and Layer Reference. The GMT selector applies to precipitation views. Click a legend class to highlight its members and zoom to matches.

Search an 11-digit tract GEOID or five-digit ZIP code, or select a commissioner precinct. Optional boundary overlays support orientation. The four Quick Decision actions open focused screening views. The configurable two-factor overlap mode uses countywide percentile cutoffs from 60 to 95.

Generate a one-page brief for a selected tract, ZIP, or precinct and use the browser's Print / Save as PDF control. Tract briefs report tract values; ZIP and precinct briefs report medians, ranges, shares, and intersecting-tract counts. Each brief retains the geographic interpretation limits.

## Privacy and source terms

Prepared assets omit HCAD account IDs, mailing addresses, assessed values, and unused owner attributes. They retain housing locations, necessary aggregate measures, and public reference geometry. This scope is described in [attribution and data notes](../ATTRIBUTION_AND_DATA_NOTES.md).

Retain the [terms of use](../TERMS_OF_USE.md) and provider acknowledgments. Questions and feedback: Kaifa Lu, CECREH, Kaifa.Lu@ttu.edu.

## Publication checks

Inspect the standalone and local modes relevant to your changes, confirm the compatibility HTML matches `index.html`, and check the validator output. After publication, confirm the Pages build and the actual live page. [GitHub Pages deployment](../GITHUB_PAGES_DEPLOYMENT.md) describes the current publishing configuration.
