# UK Road Safety Analysis: DfT STATS19, Great Britain 2016–2025

**Power Query · Power BI (star schema, DAX) · SQLite (planned)**

> 🚧 **Status: in progress.** The data pipeline and model are built and reconcile to official Department for Transport (DfT) statistics for every year from 2016 to 2025. Finding 1 is complete; the remaining questions are on the Roadmap.

## Business questions

1. Are Britain's roads getting safer since 2016?
2. Which local authorities have the highest fatal and serious casualty rates, and are they improving?
3. Did Wales's default 20mph limit (17 September 2023) change fatal and serious casualties compared with England? (difference-in-differences)
4. Which road and environmental conditions are linked to fatal and serious collisions?
5. Which road users carry the most harm, and what changed after the Highway Code revision (29 January 2022)?

The analysis starts in 2016 because DfT changed how injury severity is recorded around that time; DfT's adjusted severity figures make years comparable.

## Key findings so far

### Finding 1: Deaths are falling, serious injuries are not

![Are Britain's roads getting safer?](images/finding1_are_roads_safer.png)

- **Deaths fell 14%** between 2016 and 2025 (1,792 → 1,538), but **killed or seriously injured (KSI) fell only 4%** (31,119 → 29,918). In 2025, KSI was slightly higher than in 2019 (+0.6%).
- **Pedestrians, cyclists and motorcyclists make up 57% of KSI casualties every year**, more than car occupants. The cyclist share rose in 2020, during the COVID-19 lockdowns.
- **So what:** progress on road deaths hasn't carried over to serious injuries, and vulnerable road users carry most of the harm. That makes them the obvious focus for the next questions: where is it worst (local authorities) and do interventions such as Wales's 20mph limit work?

*Notes: counts, not rates (traffic volume isn't accounted for yet). KSI uses DfT adjusted severity. 64 casualties with unknown road user type (2020–2025) are excluded from the road-user chart only.*

## What's done so far

### 1. Reconciled to official statistics, every year 2016–2025
Before any analysis, I built a **Validation page** in Power BI that compares the model with DfT's published figures (RAS0101, final results 2025) year by year:

- **Collisions, casualties, fatalities and adjusted KSI match DfT in all 10 years** (1,111,774 collisions and 1,434,537 casualties in total; sources: DfT tables RAS0101 and RAS0102).
- Internal checks pass every year: no collisions without a local authority, no casualties without a matching collision, fatal collisions never more than fatalities, and a stable 1.26–1.33 casualties per collision.

![Validation Page](images/validation_page.png)

**Why KSI needs adjusted severity.** KSI only matches DfT when using its **adjusted severity** field. Police forces moved to injury-based reporting (e.g. CRASH) at different times, which inflates serious-injury counts, so DfT publishes the probability that each casualty would be recorded as serious under the new system. For 2025:

| 2025 | My model | DfT published |
|---|---|---|
| Fatalities | 1,538 | 1,538 |
| Serious (adjusted) | 28,380.4 | |
| **KSI (adjusted)** | **29,918** | **29,918** |
| KSI using raw "serious" counts | 29,296 | (not comparable) |
| **Casualties of all severities** | **127,883** | **127,883** |

**Decision:** all serious and KSI measures use adjusted severity.

### 2. Fixed 49,415 collisions with no local authority
49,415 collision records didn't match any local authority. I traced this to STATS19 keeping the council code that was in force on the date of the collision, while several councils merged or changed codes between 2019 and 2023.

- Built a legacy-to-successor mapping table from ONS code-change lookups: 50 rows, 44 of which appear in the data.
- Cross-checked it against the DfT data guide (43 of 44 names matched) and added the non-ONS code `EHEATHROW`.
- Handled two-step changes: e.g. Taunton Deane and West Somerset merged into Somerset West and Taunton (2019), which then became part of Somerset (2023). All three codes now point to the current council.
- After reloading, no collisions were left without a local authority.

### 3. Power Query pipeline
Built on DfT's **1979–latest bulk files** for collisions, casualties and vehicles, filtered to 2016–2025 (for scale, 2025 alone has 101,525 collisions, 127,883 casualties and 183,948 vehicles):

- Year filter applied first, so 1979–2015 rows never reach the model
- `-1` and `99` ("missing" / "unknown" codes) converted to null, so they can't be counted as real values
- Explicit column types (fixed a type-inference error on the ONS local authority code column)
- Date and time conversion, readable label columns (sex, age band, casualty class, propulsion), e-scooter flag
- Unused columns removed; staging queries not loaded into the model

### 4. Star schema data model
- **3 fact tables:** collisions, casualties, vehicles
- **6 dimension tables:** date, geography, severity, speed limit, casualty type, vehicle type
- `dim_date` includes policy-period flags for the Highway Code revision and the Wales 20mph limit
- A role-playing relationship: `dim_severity` filters collisions by collision severity (active) and casualties by their own severity (inactive, switched on with `USERELATIONSHIP` in the measure `Casualties by Own Severity`). Without it, a passenger slightly hurt in a fatal collision would be counted as "Fatal"

![Data Model](images/data_model.png)

## Roadmap

- [x] Power Query pipeline for collisions, casualties and vehicles
- [x] Star schema with date, geography, severity, speed limit, casualty and vehicle type dimensions
- [x] Local authority code mapping (49,415 records fixed)
- [x] Validation page: collisions, casualties, fatalities and adjusted KSI match DfT for every year 2016–2025
- [x] Finding 1: are roads getting safer, and who is hurt? (index measures, road user grouping with `SWITCH`, dashboard page 1)
- [ ] Rates per population and local authority ranking
- [ ] SQLite layer and SQL queries
- [ ] Wales 20mph difference-in-differences analysis
- [ ] Dashboard page 2 (where, and Wales 20mph) and one-page insight summary
- [ ] Walkthrough video

## Data

- **Source:** [DfT road safety open data (STATS19)](https://www.data.gov.uk/dataset/cb7ae6f0-4be6-4935-9277-47e5ce24a11f/road-safety-data): collisions, casualties and vehicles (1979–latest bulk files, filtered to 2016–2025). Contains public sector information licensed under the Open Government Licence v3.0.
- **Local authority lookups:** ONS code-change lookups.
- Raw files are not stored in this repository because of their size. Download them from the link above to reproduce.

## Notes and limitations

- STATS19 only covers collisions **reported to the police** that involve personal injury. Many non-fatal injuries are never reported, so these figures undercount real harm.
- Serious and KSI figures use DfT's adjusted severity, which is a statistical estimate. That's why adjusted serious counts can be fractional (e.g. 28,380.4).
- Fatal *collisions* and fatal *casualties* are different counts: one collision can kill more than one person (2025: 1,453 fatal collisions, 1,538 fatalities).
