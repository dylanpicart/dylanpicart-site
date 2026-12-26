---
title: "Which NYC School Buildings Would I Audit First?"
description: "P.S. 273 ranked 27th on my audit list but never appeared on the map. I used dbt and Python to rank NYC school buildings and see what 50 more inspections could tell us."
date: 2026-12-22
langs: [Python, SQL, JavaScript, YAML]
tags: ["Analytics Engineering", "Data Science", "Data Engineering", "Machine Learning", "GIS", "Energy", "Open Data", "Education"]
published: true
featured: true
section: professional
---

**Stack · DuckDB · dbt · Jinja · pandas · Shapely · scikit-learn · XGBoost**

One of the more interesting buildings in my NYC School Energy Atlas is one you won’t find on the map.

P.S. 273 in Queens came in 27th out of 884 buildings when I ranked them for an energy review. Search for its building code, `Q273`, and you’ll come up empty. The explanation is in rows 3,745 and 3,746 of the city’s 2023 workbook.

Imagine you’re on the facilities team. You have time to review 100 buildings, and I’ve just handed you a list and a map that disagree about number 27.

I approached this project the way I would as a data scientist on an analytics engineering team. I wanted to be able to sit down with you, pull up the records for your school and explain how it got on the list. And if I went to the trouble of building a predictive model, I wanted to know whether it would help us make better use of those 100 visits.

**[Explore the NYC School Energy Atlas](/nyc-school-energy-atlas/)** · [Try the inspection slider](#inspection-capacity)

---

## 1. Six Schools, One Reading

New York City publishes [annual energy reports for municipal buildings](https://www.nyc.gov/site/finance/property/nyc-energy-benchmarking-report.page). I pulled the workbooks from 2017 through 2025 and loaded them into DuckDB. Column K caught my attention. It reports source energy use intensity, or EUI.

If I compared total energy consumption, a high school with a few thousand students would have a pretty good chance of making my list on size alone. EUI gives me annual energy use per square foot. The [source](https://www.energystar.gov/buildings/benchmark/understand-metrics/source-site-difference) part accounts for the energy it takes to produce and deliver what the building uses. The units throughout this project are kBtu per square foot per year.

How many schools can share a single reading? Try looking up `M460` on the map. You’ll find the Academy for Software Engineering, Gramercy Arts High School and four other schools. The 2025 workbook gives me one reading for that building, 103.9. A straightforward join to the school directory would give me six copies of it.

If I trained a model on that join, I’d give M460 six times the weight of a building that houses one school. And I could end up sending you to the same address six times.

That’s the first decision I’d want to agree on with the team. One spot on the list goes to one building. On the map, you can still search for any of the six schools.

---

## 2. The Two Rows in Queens

Here’s what I found in the [2023 workbook](https://www.nyc.gov/assets/finance/downloads/pdf/23pdf/2023-annual-ll84-municipal-report.xlsx) on the LL84 sheet. Both entries are on block 9288, lot 101 in Queens.

| Row | Code | Building ID | EUI |
|---:|---|---|---:|
| 3,745 | QA05 | Missing | 223.4 |
| 3,746 | Q273 | 4539360 | 223.4 |

Drop the first row because it’s missing a building ID and Q273 looks like the only building on the lot. Keep it for a moment and you have a good reason to ask whether the full reading belongs to P.S. 273.

The [city’s reporting notes](https://www.nyc.gov/assets/finance/downloads/pdf/25pdf/2025-annual-ll84-municipal-report.pdf#page=2) explain how buildings can be benchmarked together. In dbt I counted the entries on each tax lot **before** filtering out incomplete records or selecting Department of Education buildings. This is the window function in the staging model.

```sql
COUNT(*) OVER (
    PARTITION BY report_year, boro, tax_block, tax_lot
) AS lot_rows
```

I kept the spreadsheet row numbers and gave each entry a status in `stg_energy_benchmarks`. QA05 got `invalid_id` and Q273 got `shared_lot`. Now if someone familiar with the building can clear up the meter coverage, I know exactly which records to revisit.

In 2024, Q273 had a single entry and an EUI of 214.6. That’s enough to put it on my review list. I still couldn’t draw a three-year trend for it.

---

## 3. Who Belongs on the Map?

If I’d used the map’s data to make the audit list, I’d have lost P.S. 273 from both.

For the map, I wanted to see which buildings consistently used more energy per square foot than their peers. In `mart_school_screening` I kept one row per building with the same ID, code and tax lot from 2023 through 2025. I used [school locations](https://data.cityofnewyork.us/Education/School-Point-Locations/jfju-ynrr/about_data) and [borough boundaries](https://data.cityofnewyork.us/City-Government/Borough-Boundaries/gthc-hcne) to check that each point fell inside the reported borough. That left me with 708 buildings.

For each year I calculated the 75th percentile of EUI across those buildings. I wanted to know how many stayed above it all three years.

[![NYC school energy map. Of 708 matched buildings, 138 stayed above the annual cutoff for all three years. Queens had the highest share.](/nyc-school-energy-atlas/schools.png)](/nyc-school-energy-atlas/)

**In Queens, it was one in three.** Of the 153 Queens buildings I could match, 51 cleared all three cutoffs. Across the other four boroughs it was 87 out of 555, or about one in six.

Would knowing a building was in Queens help me predict its next reading? To test that, I needed to reconstruct who was eligible *before* the next report came out.

In `mart_annual_pairs`, each row represents one building and one forecast year. I start with the previous year’s report. I use a `LEFT JOIN` to look back one more year for extra history and another to look ahead for the result I’ll use to score the forecast. A short Jinja loop applies the same checks on building ID, code, borough, block and lot in both directions.

If either match fails, the building stays. I wrote a dbt test that compares the buildings in this table with the eligible ones in the previous report. If a change to a join drops P.S. 273, I want to find out when I run the tests.

---

## 4. What Would I Have Known on October 1?

The city published its [2025 results](https://www.nyc.gov/assets/finance/downloads/pdf/25pdf/2025-annual-ll84-municipal-report.pdf) in September 2026. Say I needed to put together a list on October 1, 2025. I’d have the 2024 report and most of a year’s worth of weather data. Waiting for the 2025 report would take another eleven months.

I replayed that decision using the previous report and [Central Park temperatures](https://www.ncei.noaa.gov/cdo-web/datasets/GHCND/stations/GHCND%3AUSW00094728/detail) through August, allowing a month for the weather data to arrive. The public files may have been revised since then.

I ranked all 884 eligible buildings. I could measure forecast error for the 812 I later matched to a 2025 result. The other 72 still belonged on the original list of candidates.

My first estimate was the previous year’s reading. My second adjusted that number for changes in heating and cooling degree days. I used [national estimates for education buildings](https://www.eia.gov/consumption/commercial/pba/education.php) to approximate how much consumption went to heating and cooling.

On the 812 buildings I could score, the weather adjustment brought mean absolute error down from 12.355 to 11.652, a **5.7% improvement**.

How many new buildings made it onto my list of 100? Zero.

I’d multiplied every building’s reading by the same positive number. If I increase 100 and 200 by 3.14%, I get 103.14 and 206.28. I could have worked that part out before writing a line of Python.

---

## 5. Would a Second Reading Help?

My assumption was that a second reading would help distinguish a spike from a pattern. If two buildings both came in at 180 last year and one had been at 90 the year before, I’d have very different questions for the people running those buildings. Would that distinction help a model?

Here’s where a request I might make of an analytics engineer gets tricky. “Can you give me just the buildings with two readings?” makes sense for my experiment. Put that filter in the shared dbt table and I’ve also decided who qualifies for an audit.

I applied the filter in Python. I tested quadratic Ridge, Random Forest and XGBoost with and without the weather adjustment, then gave each model the older reading as a separate input. I trained on earlier years and moved the test forward one year at a time. I scored all six pairs on the same 1,524 observations from 791 buildings in 2024 and 2025.

![Annual change in mean absolute error by model. A second reading helped five of six models in 2023 and hurt all six in 2024.](/nyc-school-energy-atlas/history.png)

Pooling those two years, the older reading increased average error in all six comparisons. Since a building can appear twice, I kept its observations together when I resampled the data. Three of the six 95% intervals for the change in error included zero.

What did help was going back further for **training examples**. Moving the first training year from 2023 back to 2019 improved all three weather-adjusted models using a single reading.

Weather-adjusted linear regression had the lowest mean absolute error of the 20 methods I compared on those buildings, at 11.225. Among buildings with two prior readings in 2025, it picked 98 of the same 100 I got by sorting on last year’s reading alone.

And Queens? I let a quadratic Lasso model learn a different relationship between last year’s EUI and this year’s for Queens buildings. Then I took that term out. Including it helped in 2025 and hurt in 2024. The average improvement was 0.027, with a 95% interval from −0.022 to 0.079. It changed one place on the 2025 list. I’d use the map to ask about operating conditions in Queens before giving a Queens address any extra weight in the forecast.

---

## 6. What I’d Look For in a Code Review

If you sent me a pull request that changed who qualified for an audit, I’d want to see the two lists side by side. I tried that with the query below. I ran it first with both filters commented out, then turned them on one at a time.

I kept the definition of a high reading fixed. In October I could have calculated the 75th percentile of the 884 prior readings, which was 123.725. When the next report came out, I counted how many of my 100 picks exceeded that value.

```sql
SELECT ROW_NUMBER() OVER (
           ORDER BY previous_eui DESC, building_id
       ) AS priority,
       code, previous_eui, older_eui
FROM analytics.mart_annual_pairs
WHERE target_year = 2025
-- AND older_eui IS NOT NULL
-- AND target_eui IS NOT NULL
ORDER BY priority
LIMIT 100;
```

**With one reading required**, 84 of the 100 buildings later cleared the cutoff, four were at or below it and 12 had no usable match.

**Requiring a second reading** (`older_eui`) cut the eligible group from 884 to 806. Sixteen places changed. P.S. 273 dropped out. Its 2025 reading came in at 238.5.

![Of the 16 buildings that left the list, nine had high readings and six were unknown. Of the 16 replacements, 14 had high readings and two were unknown.](/nyc-school-energy-atlas/shortlist.png)

Fourteen of the replacements cleared the cutoff, compared with nine of the buildings they replaced. That brought the confirmed count up to 89. But six departures and two arrivals had unknown outcomes. Depending on those readings, the stricter rule could have cost me one high reading or gained me seven.

**The other filter gave me 96 confirmed high readings.** All I did was require a usable 2025 result (`target_eui`) before ranking the buildings.

I hadn’t improved a single prediction. I’d replaced all 12 buildings with unknown outcomes using information I wouldn’t have had in October. That’s why I keep the full list in dbt, save the ranking and only then set aside missing results when I calculate forecast error.

---

## 7. What If I Asked the Model a Different Question?

Up to this point I’d been asking, “How much energy per square foot will this building use?” But if you’re the person scheduling the visits, you might reasonably ask me, “How many of the buildings you’re sending me to will actually have high readings?”

I went back to the 884 buildings. I kept the same 100 slots and the same cutoff of 123.725. This time I asked a logistic regression model to estimate the probability of clearing it. I also tried a random forest and XGBoost to see whether the relationship changed at different levels of energy use.

I added a small dbt model, `mart_audit_outcomes`, on top of the annual pairs. It calculates the cutoff using everyone who qualified that year. It also leaves the answer blank if I can’t match the next report. I’d have a hard time explaining to a facilities manager why I counted a building as low-use simply because its reading was missing.

**Remember the map of Queens?** One in three of the Queens buildings I mapped had high readings all three years. I was curious whether knowing the borough would help me pick a better 100.

I first gave logistic regression just the distance between the last reading and the cutoff. It picked the same 100 as sorting the readings myself. Once I added borough, four Queens buildings made their way onto the 2025 list. All four went on to clear the cutoff.

Then I looked at the four buildings I’d taken off.

![The four Queens buildings added by logistic regression and all four buildings they replaced exceeded the 2025 cutoff.](/nyc-school-energy-atlas/queens-audits.png)

All four of those cleared it, too. In fact, the buildings I’d taken off averaged **54.0** above the cutoff. The ones I’d added averaged **42.3**. You can [look up the buildings that changed places](/nyc-school-energy-atlas/#audit-swaps) in the Atlas.

I was still curious about Queens. If two buildings had readings ten points above the cutoff, would those ten points tell me something different in Queens? I let the model learn a separate relationship for Queens by multiplying the gap by a Queens indicator. That gave me the same number of confirmed high readings as the original logistic model in each of the four years.

## 8. How Far Above the Cutoff?

Consider Q042 in Queens and R058 on Staten Island. My model gave Q042 about a 90% chance of exceeding the cutoff and R058 about an 86% chance. If I had one spot left and went by probability alone, I’d take Q042.

But by how much would each building exceed it? I fit a second regression using only earlier cases that had cleared their own cutoffs. Then I multiplied each probability by the estimated gap if the building crossed. That gave me its **expected excess EUI**.

| Code | Chance × gap if high | Expected excess |
|---|---:|---:|
| Q042 | 90.0% × 43.1 | 38.8 |
| R058 | 85.9% × 49.9 | 42.9 |

Now I’d take R058. When the report came out, Q042 had an EUI of 156.3 and R058 came in at 176.0. Both were high. The question I asked changed which building I’d call first.

I tested each October decision in order. For 2022, I trained on the 2019 through 2021 outcomes. For 2023, I added the 2022 results. I kept going through 2025. A building could come back the following year, but its future reading could never help me pick it.

Across four years at 100 slots a year, the last report found **351 confirmed high readings**. Both logistic models found **352**, with the extra case in 2023. Linear regression, random forest and XGBoost each found 350. Expected excess found 351. I also added up the observed gaps above the cutoff. The last report edged out expected excess all four years, with the same missing cases on both lists.

I checked the probabilities, too. Logistic regression and XGBoost had almost identical average squared probability errors. Look at just the 116 cases where XGBoost gave a building between a 40% and 60% chance of going over, though. The average prediction was **45.2%**. Only **27.6%** went over. I’d want to know that before quoting a probability to a principal.

<a id="inspection-capacity"></a>

## 9. What Would We Get From 50 More Inspections?

Somewhere along the way I realized I’d spent quite a bit of time debating which schools should make the first 100. I hadn’t asked what we’d find at number 101.

Suppose you found the funding to review 150 buildings. I’d already ranked all 884. I could keep the first 100 names in place and pull up the next 50. In 2025, going by the last report, **44 of those 50** came in high. One came in at or below the cutoff. Five had no usable result.

Try moving the slider to 150. Then switch the year to 2023.

<iframe title="Compare 25 to 200 school inspections across four years and seven rankings" src="/nyc-school-energy-atlas/?view=capacity" loading="lazy" style="display:block;width:100%;height:686px;border:0;margin:1.2rem 0;background:transparent"></iframe>

[Open the full comparison and download the results](/nyc-school-energy-atlas/#audits)

**In 2023, the same 50 extra places turned up 25 high readings.** Across all eligible buildings, I could confirm 120 high readings that year, compared with 223 in 2025. I’d show a facilities director both years before asking for a bigger budget.

The slider also helped me explain two numbers that can sound contradictory. In 2025, 84 of the 88 buildings I could check on the first list came in high. That’s **95.5% precision**. Those same 84 buildings accounted for **37.7%** of the 223 known high readings. That’s recall. At 150 slots, recall rose to **57.4%** while precision stayed around 96%.

There’s a reason I let you change the ranking, too. At 50 reviews per year, XGBoost found 179 confirmed high readings across four years against 175 for the last report. The two lists had 13 and 16 unknowns, respectively. At 100 reviews a year, XGBoost came in one behind. I’d settle on a rule before the next report arrives and see how it holds up.

---

## 10. What I’d Send the Facilities Team

I’d sort the previous report from highest to lowest EUI and draw the line where the team runs out of time for visits. I’d flag any gaps in each building’s history. I’d use the pattern in Queens to ask about operating hours across the borough. I’d keep the same selection rule citywide. Here’s what I’d put next to number 27.

> **P.S. 273, Queens · Q273**
>
> The 2024 reading was 214.6 kBtu/ft². In 2023, two entries on the same lot reported identical readings. What did the meter cover in 2023, and did that change in 2024?

I’d ask the facilities team to check the meter records, floor area and operating hours before estimating savings. A school that runs an evening program has a different schedule from one that closes at three.

Of my 100 picks in 2025, 84 came in high, four came in at or below the cutoff, and 12 had no usable result. I’d bring those 12 back to the team, too. I’d be especially interested in what they found at P.S. 273. Their answer could change how I handle every shared lot in the next round.

[Explore the interactive map](/nyc-school-energy-atlas/) · [Compare the forecasts](/nyc-school-energy-atlas/#history) · [Try the lighting calculator with fictional school budgets](/nyc-school-energy-atlas/#funding)
