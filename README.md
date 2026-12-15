# Climate–Housing Exposure Index: Harris County

Explore how projected precipitation extremes overlap with housing, population, social vulnerability, and land-use change in Harris County, Texas.

[Open the dashboard](https://CECREH-2023.github.io/Climate-Housing-Exposure-Index-Harris-County-2020-2050-Dashboard/)

## What you can explore

- Compare climate and community layers across warming levels and exposure scenarios.
- Locate census tracts, ZIP-code areas, and commissioner precincts.
- Review each layer's source, reference period, meaning, and limitations.
- Prepare a one-page screening brief for a selected area.

ZIP and precinct reports summarize intersecting census tracts; they are not official estimates for those reporting boundaries. Projected values are scenarios, and the dashboard does not estimate individual-property losses.

## Coverage and screening results

The bundled dashboard contains **1,115 census tracts, 155 ZIP-code areas, four commissioner precincts, and 32 source vector layers**. Its compound-hotspot classification retains all eight combinations of high precipitation, household growth, and social vulnerability. At the supplied 80th-percentile thresholds, **five tracts are high on all three dimensions**.

The hotspot count is a screening result under the included scenario and threshold definitions. It does not identify observed damage or predict individual losses. The validator independently reconstructs the categories from the supplied tract attributes; the dashboard's Layer Reference explains the source periods and scenario meanings.

## Run locally

Open `index.html` in a modern browser. Analytical data are embedded; optional map tiles require an internet connection. The compatibility HTML file provides the same standalone dashboard.

The full-data local application is launched with `python server.py` after installing `requirements.txt`. Its deployment and rebuild instructions are in [GITHUB_PAGES_DEPLOYMENT.md](GITHUB_PAGES_DEPLOYMENT.md).

## Data, methods, and attribution

- [Reproducibility and user guide](docs/REPRODUCING.md)
- [Source attribution and data notes](ATTRIBUTION_AND_DATA_NOTES.md)
- [Terms of use](TERMS_OF_USE.md)
- Layer Reference and Data & Methods panels inside the dashboard
- `preprocess_data.py` and `build_dashboard.py` for data preparation and application generation
- `scripts/` for package and browser checks

Developed by Kaifa Lu through CECREH at Texas Tech University. Retain the source acknowledgments and terms when reusing the dashboard or its data.
