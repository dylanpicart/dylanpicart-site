---
title: "Which NYC School Buildings Would I Audit First?"
description: "P.S. 273 ranked 27th on my energy audit list. It never made the map. I traced the discrepancy to two rows in a city spreadsheet and tested how often a data cleaning decision changed who got a review."
date: 2026-12-22
langs: [Python, SQL, JavaScript, YAML]
tags: ["Data Engineering", "Data Science", "Machine Learning", "GIS", "Energy", "Open Data", "Education"]
published: true
featured: true
section: professional
---

**Stack · DuckDB · dbt · Jinja · pandas · Shapely · scikit-learn · XGBoost**

One of the more interesting buildings in my NYC School Energy Atlas is one you won’t find on the map.

P.S. 273 in Queens came in 27th out of 884 buildings when I ranked them for an energy review. Search for its building code, `Q273`, and you’ll come up empty. The explanation is in rows 3,745 and 3,746 of the city’s 2023 workbook.

I started this project with a question. If I were working with a facilities team that had time to review 100 school buildings, which buildings would make the cut? My first instinct was to compare models. The part I kept coming back to was how a building qualified for a prediction in the first place.

**[Explore the NYC School Energy Atlas](/nyc-school-energy-atlas/)**

---

## 1. What Exactly Am I Measuring?

New York City publishes [annual energy reports for municipal buildings](https://www.nyc.gov/site/finance/property/nyc-energy-benchmarking-report.page). I pulled the workbooks from 2017 through 2025 and loaded them into DuckDB. The column I was interested in was K, source energy use intensity, or EUI.

If I compared total energy consumption, a high school with a few thousand students would have a pretty good chance of making my list on size alone. EUI gives me annual energy use per square foot. The [source](https://www.energystar.gov/buildings/benchmark/understand-metrics/source-site-difference) part accounts for the energy it takes to produce and deliver what the building uses. The units throughout this project are kBtu per square foot per year.

Then there’s the question of what constitutes a school. Try looking up `M460` on the map. You’ll find the Academy for Software Engineering, Gramercy Arts High School and four other schools. The 2025 workbook gives me one reading for that building, 103.9. A straightforward join to the school directory would give me six copies of it.

So I kept the school names searchable and counted the building once.

---

## 2. The Two Rows in Queens

Here’s what I found in the [2023 workbook](https://www.nyc.gov/assets/finance/downloads/pdf/23pdf/2023-annual-ll84-municipal-report.xlsx) on the LL84 sheet. Both entries are on block 9288, lot 101 in Queens.

| Row | Code | Building ID | EUI |
|---:|---|---|---:|
| 3,745 | QA05 | Missing | 223.4 |
| 3,746 | Q273 | 4539360 | 223.4 |

It would be easy enough to drop the first row because it’s missing a building ID. At that point Q273 looks like the only building on the lot. I’d have thrown away the very piece of information that would have made me question whether I could attribute the full reading to P.S. 273.

The [city’s reporting notes](https://www.nyc.gov/assets/finance/downloads/pdf/25pdf/2025-annual-ll84-municipal-report.pdf#page=2) explain how buildings can be benchmarked together. In dbt I counted the entries on each tax lot **before** filtering out incomplete records or selecting Department of Education buildings. This is the window function in the staging model.

```sql
COUNT(*) OVER (
    PARTITION BY report_year, boro, tax_block, tax_lot
) AS lot_rows
```

That gave me a reason to set aside the 2023 reading. The following year, Q273 had a single entry and an EUI of 214.6. I could use that number to put the building on a review list. I still couldn’t draw a three-year trend for it.

---

## 3. What Stood Out on the Map

I used [school locations](https://data.cityofnewyork.us/Education/School-Point-Locations/jfju-ynrr/about_data) and [borough boundaries](https://data.cityofnewyork.us/City-Government/Borough-Boundaries/gthc-hcne) to check that each point fell inside the reported borough. I also needed a consistent building ID, code and tax lot from 2023 through 2025. That left me with 708 buildings.

For each year I calculated the 75th percentile of EUI across those buildings. I wanted to know how many stayed above it all three years.

[![NYC school energy map. Of 708 matched buildings, 138 stayed above the annual cutoff for all three years. Queens had the highest share.](/nyc-school-energy-atlas/schools.png)](/nyc-school-energy-atlas/)

**In Queens, it was one in three.** Of the 153 Queens buildings I could match, 51 cleared all three cutoffs. Across the other four boroughs it was 87 out of 555, or about one in six.

I was curious whether knowing a building was in Queens would help predict its next reading once I already knew how much energy it used. I’ll come back to that.

---

## 4. What Would I Have Known on October 1?

The city published its [2025 results](https://www.nyc.gov/assets/finance/downloads/pdf/25pdf/2025-annual-ll84-municipal-report.pdf) in September 2026. Say I needed to put together a list on October 1, 2025. I’d have the 2024 report and most of a year’s worth of weather data. Waiting for the 2025 report would take another eleven months.

I replayed that decision using the previous report and [Central Park temperatures](https://www.ncei.noaa.gov/cdo-web/datasets/GHCND/stations/GHCND%3AUSW00094728/detail) through August, allowing a month for the weather data to arrive. I used the later report to score the estimates, keeping buildings with missing outcomes on the review list. This was a retrospective exercise with public files that may have been revised.

My first estimate was whatever the city reported the year before. My second adjusted that number for changes in heating and cooling degree days. I used [national estimates for education buildings](https://www.eia.gov/consumption/commercial/pba/education.php) to approximate how much consumption went to heating and cooling.

On the 812 buildings I could score, the weather adjustment brought mean absolute error down from 12.355 to 11.652, a **5.7% improvement**.

How many buildings changed places on my list of 100? Zero.

I’d multiplied every building’s reading by the same positive number. If I increase 100 and 200 by 3.14%, I get 103.14 and 206.28. I could have worked that part out before writing a line of Python.

---

## 5. Two Ways to Give a Model More History

My assumption was that a second reading would help distinguish a spike from a pattern. If two buildings both came in at 180 last year and one had been at 90 the year before, I’d have very different questions for the people running those buildings. Would that distinction help a model?

I tested quadratic Ridge, Random Forest and XGBoost with and without the weather adjustment. For each comparison, I kept the buildings and training years the same. Then I gave each model the older EUI as a separate input. I trained on earlier years and moved the test forward one year at a time.

![Annual change in mean absolute error by model. A second reading helped five of six models in 2023 and hurt all six in 2024.](/nyc-school-energy-atlas/history.png)

Across 2024 and 2025, the older reading increased average error in all six comparisons. The results were more mixed in individual years. Since buildings can appear twice, I resampled all the observations for each building together. Three of the six 95% intervals included zero.

What did help was going back further for **training examples**. Moving the first training year from 2023 back to 2019 improved all three weather-adjusted models using a single reading.

Of the 20 methods I compared on the same buildings, linear regression with the weather adjustment had the lowest average error over those two years. In 2025 it picked 98 of the same 100 buildings I got by sorting on last year’s reading alone.

As for Queens, I let a quadratic Lasso model learn a different relationship between last year’s EUI and this year’s for buildings in the borough. I removed that term and ran the comparison again. The extra term reduced error in 2025 and increased it in 2024. Keeping it changed one spot on the 2025 list. I’d want to understand the operating conditions in those buildings before giving a Queens address any additional weight.

---

## 6. The Line of SQL That Changed the List

For the model comparison I needed buildings with two usable readings. For the facilities team I could include any building with one. I went back to the original ranking and ran this query twice, once with the last condition commented out and once with it enabled.

```sql
SELECT ROW_NUMBER() OVER (
           ORDER BY previous_eui DESC, building_id
       ) AS priority,
       code, previous_eui, older_eui
FROM analytics.mart_annual_pairs
WHERE target_year = 2025
-- AND older_eui IS NOT NULL
ORDER BY priority
LIMIT 100;
```

The extra condition took the eligible group from 884 buildings down to 806. **Sixteen of the 100 places changed.** P.S. 273 was one of the buildings that dropped out. Its 2025 reading came in at 238.5.

![Of the 16 buildings that left the list, nine had high readings and six were unknown. Of the 16 replacements, 14 had high readings and two were unknown.](/nyc-school-energy-atlas/shortlist.png)

To judge both lists, I used the same cutoff I could have set in October. The 75th percentile of the 884 prior readings was 123.725. Fourteen of the buildings that came onto the list exceeded that value in 2025. Nine of the ones that left did too.

That looks like a gain of five until you account for the missing reports. Six departures and two arrivals had unknown outcomes. Depending on how those turned out, requiring another year of history could have cost me one high reading or gained me seven.

---

## 7. What I’d Send the Facilities Team

I’d start with the 100 highest readings from the latest usable report and flag any gaps in the building history alongside them. I’d also ask for the floor area used in the calculation, the meter records and the hours each building is actually open. A school that runs an evening program is going to have a different operating schedule from one that closes at three.

For P.S. 273, my first question would be pretty specific. **What did the meter cover in 2023, and did that change in 2024?**

That’s a question I can take to someone who knows the building. If I’d required a complete history up front, P.S. 273 would have disappeared from the review list as quietly as it did from the map.

[Explore the interactive map](/nyc-school-energy-atlas/) · [Compare the forecasts](/nyc-school-energy-atlas/#history) · [Try the lighting calculator with fictional school budgets](/nyc-school-energy-atlas/#funding)
