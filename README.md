# ERCOT TPIT history: 39 releases of ERCOT's transmission project list, 2015–2026

Every transmission project the Texas utilities reported to ERCOT's **Transmission Project and Information Tracking (TPIT)** workbook, release by release, from 2015-02-01 to 2026-10-01, as tidy CSV files.

ERCOT posts TPIT as an Excel workbook a few times a year and replaces it each time; older releases sit in a zip of workbooks whose columns and sheet names drift over the years. This dataset lines them up: one row per project per release, so you can follow any project's status and projected in-service date across eleven years.

Compiled and maintained by [Substation Scout](https://substationscout.com/), which uses it for the [ERCOT section of the Substation Expansion Tracker](https://substationscout.com/substation-tracker/ercot/). Charts from it: [substationscout.com/grid-stats/](https://substationscout.com/grid-stats/).

## What is in it

| File | Rows | One row per |
|---|---:|---|
| `data/releases.csv` | 39 | workbook release, with ERCOT's file name, the URL it came from and its SHA-256 |
| `data/observations.csv` | 46,094 | project per release: tab, status, utility, kV, projected and actual in-service date |
| `data/projects.csv` | 5,345 | TPIT project number: latest title, description, endpoints, counties, first and last release seen |
| `data/events.csv` | 21,381 | change between consecutive releases: project added, no longer listed, tab, status or in-service date changed |
| `data/summary.json` | | the figures quoted below |

The column guide is in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## A few things it shows

- The workbook listed **2,203** projects in its 2026-10 release, up from **946** in 2015-02.
- Of 1,492 projects that first appeared after the first release and were later reported completed with an actual in-service month, **58%** finished later than the first in-service date they were listed with. The median difference across all of them is 2 months; among the late ones it is 8 months, and 255 finished more than a year later.

These are what the workbooks contain, not findings about why. A changed date is the utility's restatement; TPIT gives no cause.

## Quick start

```python
import pandas as pd
obs = pd.read_csv("data/observations.csv", dtype={"tpit_project": str})
rel = pd.read_csv("data/releases.csv")
obs = obs.merge(rel[["release", "vintage"]], on="release")
obs.groupby("vintage").size()            # projects listed per release
obs[obs.tpit_project == "4005"]          # one project across releases
```

## Caveats

- Every value is the transmission service provider's own report, compiled by ERCOT. Statuses and dates are not ERCOT determinations, and ERCOT has not reviewed or endorsed this compilation.
- TPIT lists substation work only where it changes a transmission line or autotransformer rating. It is not a complete list of new substations or of transmission spending. These files carry no costs (ERCOT posts a no-cost version).
- A project that drops out of a release is recorded as `project_absent_from_release`, not as cancelled. Cancellation is the workbook's Cancelled tab.
- Two releases share a vintage date (an ERCOT update and a re-post in 2019 and 2026); both are kept as published.
- Projected and actual dates are kept as printed (`YYYY-MM` in most rows; text in a few). Release 1 starts mid-history, so first-projected dates are only meaningful for projects first seen in release 2 or later.
- Project numbers are ERCOT's TPIT numbers. A few early rows use other identifiers (`07TPIT0069`).

## Source and license

Source: ERCOT, Transmission Project and Information Tracking workbooks, [ercot.com/gridinfo/planning](https://www.ercot.com/gridinfo/planning), including ERCOT's archive of earlier releases. Public workbook values reproduced with citations; each release's file name, URL and SHA-256 are in `releases.csv`.

ERCOT's [Terms of Use](https://www.ercot.com/help/terms) (section 5) allow raw data from public parts of ercot.com to be used, reproduced and redistributed in compilations. ERCOT does not guarantee the accuracy of compilations, including this one. "ERCOT" is used here only to name the source; this is not an ERCOT product.

The compilation (the alignment across releases, the change log and the documentation) is released under [CC BY 4.0](LICENSE) (attribution and source notice in [NOTICE](NOTICE)). Please credit **Substation Scout** and link to https://substationscout.com/grid-stats/ercot-transmission-project-list/.

## Citation

> Substation Scout (2026). *ERCOT TPIT history: 39 releases of ERCOT's Transmission Project and Information Tracking workbook, 2015–2026* [Data set]. https://substationscout.com/grid-stats/ercot-transmission-project-list/

See [CITATION.cff](CITATION.cff). Corrections and questions: https://substationscout.com/contact/

Last exported 2026-12-14; data through the 2026-10-01 release.
