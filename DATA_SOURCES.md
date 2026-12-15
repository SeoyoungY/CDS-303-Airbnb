# NYC Airbnb data sources and integration

This page documents how the team built the Project 2 table used by Project 3. The unit of analysis is one Airbnb listing. The base is the September 14, 2026 New York City detailed listing snapshot from Inside Airbnb. The original listing file has 29,918 rows and 90 columns. The integrated export has 29,918 unique listing IDs and 30 columns. [Project 2 report](Project2.md) · [Integration and PCA notebook](Projects/Project2/CDS303_Final_Project2_Final_Demo06.ipynb)

## Where the data came from

| Source | Original records and coverage | Fields attached to each listing and how |
|---|---|---|
| **Inside Airbnb NYC detailed listings** | One listing per row. September 14, 2026 snapshot. | Base table with price, coordinates, availability, rules, room type, host fields, and review measures. Counted other listings within 500 m from the same table and subtracted the listing itself. [Inside Airbnb data](https://insideairbnb.com/get-the-data/) |
| **1. Inside Airbnb Calendar** | One listing-date per row, from the same scrape. | Counted open and total dates per listing for weekdays (Mon–Fri) and weekends (Sat–Sun). Joined one summary row on listing ID. The PCA feature is weekday open rate minus weekend open rate. [Inside Airbnb data](https://insideairbnb.com/get-the-data/) |
| **2. NYC CommonPlace** | One facility record per row after deduplicating `PLACEID`. November 9, 2026 extract. | Filtered the facility codes used in the notebook for parks and museums. Counted each separately within 1 km. [CommonPlace](https://data.cityofnewyork.us/d/t95h-5fsr) |
| **3. MTA subway stations** | Subway station complexes. November 17, 2026 extract. | Deduplicated `Complex ID` and attached the nearest complex's distance in kilometers. [MTA subway data](https://data.ny.gov/d/5f5g-n3cz) |
| **4. MTA bus stops** | MTA stop locations, with a team-prepared listing-level summary. | Attached the number of stops within 500 m using the precomputed `BUS_Airbnb_Reduced.csv`, joined by listing ID. [MTA bus data](https://data.ny.gov/d/2ucp-7wg5) · [Project 2 inputs](Project2.md) |
| **5. Regional airports** | Three coordinate records for JFK, LGA and EWR in the team-prepared `nyc_airports.csv`. | Attached the distance to the nearest of the three. The team file records the coordinates. Its upstream download vintage is undocumented. [Project 2 inputs](Project2.md) |
| **6. NYC DOHMH restaurant inspections** | Inspection records. Kept records dated through September 14, 2026 and the latest eligible record per `CAMIS`. | Counted restaurants within 500 m after coordinate cleaning. Inclusion indicates an eligible inspection record. [Inspection data](https://data.cityofnewyork.us/d/43nn-pn8j) |
| **7. NYPD complaints** | Reported events during January–August 2026, deduplicated by `CMPLNT_NUM`. | Counted reported events within 1 km. [NYPD complaint data](https://data.cityofnewyork.us/d/5uac-w243) |
| **8. NYC 311 service requests** | Extract filtered to residential noise, then restricted to January–August 2026 and deduplicated by `Unique Key`. | Counted residential noise complaints within 1 km. The export's `service_requests_1km` refers to this specific subset. [NYC 311 data](https://data.cityofnewyork.us/d/erm2-nwe9) |
| **9. NYC PLUTO** | Tax lots in the November 22, 2026 extract. Used the reduced team file and deduplicated Borough-Block-Lot (`bbl`). | Used the median of positive floor counts and the median of construction years after 1800 for lots within 200 m. An area summary gives building context even when the public listing position is approximate. [PLUTO](https://data.cityofnewyork.us/d/64uk-42ks) |
| **10. ACS median gross rent** | One census-tract estimate in the 2020–2024 five-year ACS, table B25064. | Matched listing points to 2024 TIGER/Line census-tract polygons, then joined tract estimates by the 11-digit GEOID. Gross rent includes rent plus applicable utilities. The export codes `3,500+` as 3,500 and unavailable estimates as missing. [ACS B25064](https://data.census.gov/table/ACSDT5Y2024.B25064) · [TIGER/Line tract boundaries](https://www2.census.gov/geo/tiger/TIGER2024/TRACT/tl_2024_36_tract.zip) |

TIGER/Line provides the join geography for ACS. The nearby-Airbnb count is derived from the base table. Neither is counted as an additional subject-matter dataset in the ten above.

## How the joins preserved one row per listing

1. **Listing IDs.** The base listing ID uniquely identifies a row. The calendar was summarized before joining because it has many dates per listing. The calendar summary and the precomputed bus counts used one-to-one left joins.
2. **Coordinate distances.** Project 2 removed invalid or out-of-area coordinates from location records, converted coordinates to radians, and used BallTree with Haversine distance. The neighborhood counts use a fixed radius from each public listing point. Nearest distances are straight-line coordinate distances. Counts describe what is recorded within a radius, which can include some of the same facilities or events for neighboring listings.
3. **Tract rent.** A point-in-polygon query assigned the listing to a tract. The one-row-per-listing tract mapping was joined by listing ID, followed by a many-to-one join of rent by tract GEOID.
4. **Checks.** The export retained 29,918 listing IDs with zero duplicates. Calendar rates and bus counts had no missing values in the export. The two PLUTO variables each were missing for 17 listings, and rent was missing for 266. In the priced subset the corresponding counts were 14, 14, and 189. For a nearby count, zero means no matching record was found in that source within the radius. The Project 3 notebook verifies the listing IDs in the PCA score file match the positive-price subset and reconstructs the original preprocessing from the integrated export.

Price was missing for 10,512 listings (35.1%). Of 7,018 listings with zero open days in the next year, 7,009 had no recorded price. Price missingness is related to calendar availability in this snapshot. The 19,406 priced listings therefore define the scope of the PCA and profiles.

## Basic descriptive statistics

These are observed data among the 19,406 priced listings, before caps, logs, imputation, or standardization. The middle 50% runs from the 25th to the 75th percentile. The linked table includes all 20 inputs, their units, missing values in both samples, zero shares, and tails.

| Measurement | Median | Middle 50% | Why it matters |
|---|---:|---:|---|
| Listed price per night, USD | 182.45 | 103.68–337.00 | The raw maximum exceeds USD 31,500. The PCA caps price at its 99th percentile, USD 2,000, before `log1p`. |
| Minimum stay, nights | 30 | 4–30 | Stay rules are concentrated at a few values. Seven are missing in the priced sample. The PCA cap is 60 nights. |
| Open days in next 30 | 10 | 0–27 | A calendar can be closed either because it is booked or because the host blocked dates. |
| Reviews in past year | 0 | 0–3 | 52.2% have zero. Booked-night estimates partly reuse this booking-activity signal. |
| Estimated booked nights, past year | 0 | 0–120 | 52.2% are zero and 2,744 listings (14.1%) reach the observed ceiling of 255. |
| Museums within 1 km | 1 | 0–3 | 47.9% have zero and the maximum is 14. The PCA uses `log1p` and the notebook checks what happens if this variable is omitted. |
| Restaurants within 500 m | 79 | 32–240 | The right tail extends to 914. The PCA uses `log1p`. |
| Distance to nearest subway complex, km | 0.336 | 0.213–0.542 | This describes proximity; corresponding travel times may differ. |
| Median building floors within 200 m | 3 | 2–5 | A neighborhood summary across nearby lots. |
| Tract median gross rent, USD per month | 2,197 | 1,758–2,957 | A local residential rent estimate. These quantiles use the 19,217 priced listings with a recorded tract rent. |

The reported license categories in the priced sample were **2,107 with a reported OSE number**, **2,476 with a reported exemption**, and **14,823 other or unreported**. After trimming whitespace, the rule first checks for a case-insensitive OSE prefix, then for the word fragment “exempt.” Remaining and blank text goes into other or unreported. The grouping describes listing text, with official verification outside its scope. The categories are used for describing groups and as one-hot forest inputs. PCA and clustering use none of them. [All 20 variables and basic statistics](Projects/Project3/tables/pca_input_summary.csv)

## Access and reproducibility

For Project 3, use the published `airbnb_integrated_part1.csv`, `pca_scores.csv`, and `pca_explained_variance.csv`. These preserve the input snapshot and are sufficient to reproduce the final-stage results. For raw Project 2 rebuilds, start with the dated listings and calendar files and the supplementary provider extracts, then use the raw filenames and preparation notes in the Project 2 notebook and report. Provider links for changing datasets give access to the source, and later downloads can differ from the archived extracts. [Published Project 2 CSVs](Projects/Project2/data/) · [Repository data folder](data/) · [Project 2 notebook](Projects/Project2/CDS303_Final_Project2_Final_Demo06.ipynb)
