# Data dictionary

All files are UTF-8 CSV with a header row. Empty cell = not printed in the workbook.

## releases.csv
| Column | Meaning |
|---|---|
| release | 1-based order of the release in this archive |
| vintage | the data as-of date the workbook prints (sheet title), else from the file name |
| vintage_basis | `sheet-title` or `filename`: where the vintage came from |
| file_name | ERCOT's file name |
| source_url | where the file was downloaded (the posting page, or ERCOT's archive zip) |
| posted | zip entry time or HTTP Last-Modified: when ERCOT posted it |
| retrieved_at | when Substation Scout downloaded it |
| rows | project rows after collapsing exact duplicate rows |
| duplicate_rows_collapsed | exact duplicates dropped |
| sha256 | SHA-256 of the workbook file |

## observations.csv
| Column | Meaning |
|---|---|
| release | see releases.csv |
| tpit_project | ERCOT TPIT project number |
| tab | workbook tab: `future`, `planned` (current year), `completed`, `cancelled` (assigned by ERCOT from dates) |
| status | the utility's status wording, as printed |
| tsp | transmission service provider (utility) code |
| kv | voltage, kV |
| isd_projected / isd_actual | projected / actual in-service date as printed (usually YYYY-MM) |
| county_from / county_to | county of each line endpoint, as printed |
| miles_new / miles_upgraded | circuit miles |
| autotransformer_mva | autotransformer rating, MVA |
| tier | ERCOT Regional Planning Group tier |

## projects.csv
Latest printed values for each project number, plus:
| Column | Meaning |
|---|---|
| first_release / last_release / releases_listed | first and last release the project appears in, and in how many |
| isd_first_projected | first projected in-service month this archive holds for the project |
| isd_latest_projected | projected in-service month in its latest release |
| isd_actual | actual in-service month, from the release where it is first on the Completed tab |
| months_first_projected_to_actual | actual minus first projected, in months; only for projects first seen after release 1 whose actual date is not later than that release |

## events.csv
| Column | Meaning |
|---|---|
| release / previous_release | the two consecutive releases compared |
| event | `project_new_in_release`, `project_absent_from_release`, `tab_changed`, `status_changed`, `isd_changed` |
| old_value / new_value | the value before and after |
