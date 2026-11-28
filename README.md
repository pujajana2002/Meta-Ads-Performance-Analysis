# Meta Ad Performance Analysis (Power BI)
 
An interactive Power BI dashboard that tracks paid **Facebook** and **Instagram** ad campaigns across reach, engagement, conversions and budget, built from a Business Requirements Document (BRD) and a 400,000-row ad event dataset.
 
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-1877F2)
![Platforms](https://img.shields.io/badge/Platforms-Facebook%20%7C%20Instagram-C13584)
 
> **Dashboard preview:** add a screenshot of each report page to `/images` and update the paths below.
>
> `![Facebook page](images/dashboard_facebook.png)`
> `![Instagram page](images/dashboard_instagram.png)`
 
---
 
## Table of contents
 
1. [Business objective](#business-objective)
2. [Scope](#scope)
3. [Repository contents](#repository-contents)
4. [Data model](#data-model)
5. [KPIs and DAX measures](#kpis-and-dax-measures)
6. [Dashboard design](#dashboard-design)
7. [Headline results](#headline-results)
8. [Key insights](#key-insights)
9. [Recommendations](#recommendations)
10. [Data quality notes](#data-quality-notes)
11. [How to open the project](#how-to-open-the-project)
12. [Tools used](#tools-used)
13. [Acknowledgements](#acknowledgements)
---
 
## Business objective
 
The marketing team needs a performance tracking report for advertising campaigns on Facebook and Instagram that shows reach, engagement, conversions and budget utilisation, so they can:
 
- Identify the most effective platform (Facebook vs Instagram)
- Track campaign ROI and optimise budget allocation
- Understand audience engagement patterns
## Scope
 
| In scope | Out of scope |
|---|---|
| Paid campaigns on Facebook and Instagram | Messenger and Audience Network |
| | Organic engagement |
 
---
 
## Repository contents
 
```
.
├── Ads_Platfor_Data_Analysis_report.pbix      # Power BI report (data model + dashboard)
├── docs/
│   ├── Business_Requirements_Document.pdf     # BRD: objectives, KPI definitions, chart requirements
│   ├── Dashboard_Insights.pdf                 # Original dashboard commentary (Facebook page)
│   └── Meta_Ad_Performance_Insights_Report.pdf# Validated insights, overview and recommendations
├── images/                                    # Dashboard screenshots used in this README
└── README.md
```
 
---
 
## Data model
 
The report uses a star schema with `ad_events` as the fact table. All relationships are many-to-one with single-direction filtering.
 
| Table | Rows | Description |
|---|---:|---|
| `ad_events` | 400,000 | One row per event: Impression, Click, Like, Comment, Share, Purchase. Includes `timestamp`, `event_type`, `time_of_day`, plus calculated `Event Date` and `Event Hour`. |
| `ads` | 200 | `ad_platform`, `ad_type` (Stories, Image, Carousel, Video), `target_gender`, `target_age_group`, `target_interests` |
| `campaigns` | 50 | `name`, `start_date`, `end_date`, `duration_days`, `total_budget` |
| `users` | 9,841 | `user_gender`, `user_age`, `age_group`, `country`, `location`, `interests` |
| `Calender Table` | 92 days | Date table (7 May to 6 Aug 2025): month, day name, week number |
| `Select Dynamic Measure` | 6 | Field parameter that switches visuals between Impressions, Engagements, Clicks, Shares, Comments and Purchases |
 
**Relationships**
 
```
ad_events[ad_id]    ──►  ads[ad_id]
ads[campaign_id]    ──►  campaigns[campaign_id]
ad_events[user_id]  ──►  users[user_id]
```
 
> The date table (`Calender Table`) is used by the calendar heat map and weekly chart. Only the three relationships above were detected when the model was inspected, so please confirm in **Model view** that `ad_events[Event Date]` is linked to `Calender Table[Date]`.
 
> Because filtering is single-direction, a platform filter on `ads` does not filter `campaigns`. The budget cards therefore show portfolio-wide totals on both pages (see [Data quality notes](#data-quality-notes)).
 
---
 
## KPIs and DAX measures
 
| KPI | Definition | DAX |
|---|---|---|
| Impressions | Times ads were displayed | `COUNTROWS(FILTER(ad_events, ad_events[event_type] = "Impression"))` |
| Clicks | Times users clicked ads | `COUNTROWS(FILTER(ad_events, ad_events[event_type] = "Click"))` |
| Shares | Times ads were shared | `COUNTROWS(FILTER(ad_events, ad_events[event_type] = "Share"))` |
| Comments | User comments on ads | `COUNTROWS(FILTER(ad_events, ad_events[event_type] = "Comment"))` |
| Purchases | Purchases after seeing ads | `COUNTROWS(FILTER(ad_events, ad_events[event_type] = "Purchase"))` |
| Engagement | Clicks + Shares + Comments | `[Shares] + [Clicks] + [Comments]` |
| CTR | Clicks ÷ Impressions | `DIVIDE([Clicks], [Impressions], 0)` |
| Engagement Rate | Engagements ÷ Impressions | `DIVIDE([Engagement], [Impressions], 0)` |
| Conversion Rate | Purchases ÷ Clicks | `DIVIDE([Purchases], [Clicks], 0)` |
| Purchase Rate | Purchases ÷ Impressions | `DIVIDE([Purchases], [Impressions], 0)` |
| Total Budget | Sum of campaign budgets | `SUM(campaigns[total_budget])` |
| Avg. Budget per Campaign | Average campaign budget | `AVERAGE(campaigns[total_budget])` |
 
The metric selector is a **field parameter**:
 
```DAX
Select Dynamic Measure = {
    ("Impressions", NAMEOF('ad_events'[Impressions]), 0),
    ("Engagements", NAMEOF('ad_events'[Engagement]), 1),
    ("Clicks",      NAMEOF('ad_events'[Clicks]), 2),
    ("Shares",      NAMEOF('ad_events'[Shares]), 3),
    ("Comments",    NAMEOF('ad_events'[Comments]), 4),
    ("Purchases",   NAMEOF('ad_events'[Purchases]), 5)
}
```
 
Chart titles update dynamically, for example `SELECTEDVALUE('Select Dynamic Measure'[Dynamic Titile]) & " by Gender"`.
 
> Engagement follows the BRD definition and **excludes Likes**.
 
---
 
## Dashboard design
 
Two mirrored report pages, **Facebook** and **Instagram**, each with a page-level filter on `ads[ad_platform]` and a page navigator.
 
| # | Visual | Fields | Purpose |
|---|---|---|---|
| 1 | KPI cards (2 groups) | Volume metrics; rates and budget | At-a-glance performance |
| 2 | Donut chart | `ads[target_gender]` | Contribution by target gender |
| 3 | Column chart | `users[user_age]` | Engagement across ages |
| 4 | Bubble map | `users[country]` | Geographic reach and engagement |
| 5 | Calendar heat map (matrix) | Week number × day name | Seasonal and daily activity |
| 6 | Stacked column | Week number, series `ads[ad_type]` | Weekly trend by ad format |
| 7 | Area chart | `ad_events[Event Hour]` | Activity through the day |
| 8 | Matrix | `ads[ad_type]` with Impressions, Clicks, CTR, Purchase Rate, Engagement Rate, Conversion Rate | Compare ad formats |
 
**Slicers:** metric selector, month, campaign name, target interests.
 
---
 
## Headline results
 
All figures recalculated from the data model in the `.pbix` file.
 
| Metric | Facebook | Instagram | Total |
|---|---:|---:|---:|
| Impressions | 215,972 | 123,840 | 339,812 |
| Clicks | 25,389 | 14,690 | 40,079 |
| Shares | 1,275 | 682 | 1,957 |
| Comments | 2,632 | 1,476 | 4,108 |
| Engagements | 29,296 | 16,848 | 46,144 |
| Purchases | 1,323 | 708 | 2,031 |
| CTR | 11.76% | 11.86% | 11.79% |
| Engagement rate | 13.56% | 13.60% | 13.58% |
| Conversion rate | 5.21% | 4.82% | 5.07% |
| Purchase rate | 0.61% | 0.57% | 0.60% |
 
Total budget across all 50 campaigns: **2.54M** (average 50.7K per campaign; currency not specified in the dataset).
 
---
 
## Key insights
 
1. **Strong top of funnel, weak bottom.** Very high CTR and engagement rate, but only 5.1% of clicks and 0.60% of impressions become purchases. 38,048 clicks produced no purchase; +1 point of conversion rate would add roughly 400 purchases (about +20%).
2. **Facebook and Instagram are near parity.** Engagement is identical; Facebook converts slightly better (5.21% vs 4.82%, borderline significance, p = 0.09) and carries 64% of impressions.
3. **Budget size does not predict results.** Correlation between campaign budget and purchases is 0.11. The 12 largest-budget campaigns used 39% of spend for 500 purchases; the 12 smallest used 9% for 531.
4. **Ad formats are close.** Video leads CTR and engagement rate; Stories leads conversion rate (5.52% on Facebook) and reach. Differences are not statistically significant.
5. **Audience volume reflects audience composition.** Users aged 18 to 34 make up 72% of users and dominate volume; engagement *rates* are flat across adult age groups. Female-targeted ads generate more engagement mainly because there are more of them.
6. **Geography.** The US accounts for 29% of engagements. Japan (6.2%) and Mexico (5.9%) convert best; France (3.9%) converts worst; Germany and the UK convert below average.
7. **Timing is flat.** Hourly, daily and weekly engagement vary by only a few percent, with no clear peak hours or promotion spikes.
---
 
## Recommendations
 
| Priority | Action |
|---|---|
| High | **Rebalance budget on efficiency, not size.** Review the least efficient campaigns (#45, #32, #36, #50, #35), reassign budget from the two campaigns with no ads (#16, #43), and shift spend in stages. |
| High | **Fix the post-click experience.** Landing page, checkout and offer tests; retargeting for the 38K clickers who did not buy. |
| Medium | **Test geographic shifts** towards the US, Japan and Mexico; investigate France before spending more. |
| Medium | **Run structured creative tests** (Stories vs Video; re-test Instagram Image and Video). |
| Medium | **Keep the platform mix** and optimise within each platform. |
| Low | **Do not re-schedule by hour or weekday** until a day-parting test shows an effect. |
| Medium | **Audit targeting and minor exposure** (delivery does not follow target gender or age; 8.8% of events come from ages 16 to 17). |
| High | **Upgrade measurement:** add revenue, daily spend by platform, CPC, CPM, CPA and ROAS. |
 
Full evidence, charts and a claim-by-claim validation of the original dashboard commentary are in [`docs/Meta_Ad_Performance_Insights_Report.pdf`](docs/Meta_Ad_Performance_Insights_Report.pdf).
 
---
 
## Data quality notes
 
- **5.0% of events (20,046)** have a `user_id` not present in `users`, so country and age visuals exclude them.
- **55.6% of events** fall outside their campaign's start and end dates.
- **Budget cards ignore the platform filter** (single-direction relationship), so both pages show 2.5M total and 50.7K average.
- **Two campaigns (#16, #43)** have no ads or events but count towards budget.
- **Targeting fields describe intent, not audience:** about 71% of events on age-targeted ads and 58% on gender-targeted ads come from users outside the target.
- Duplicate measure `Purcheses` (typo) alongside `Purchases`, and the date table is named `Calender Table`.
- Data covers 7 May to 6 Aug 2025; August and the first and last weeks are partial.
- The event log appears to be a sample relative to the stated budget, so use budget-per-purchase only as a relative ranking.
---
 
## How to open the project
 
**Requirements:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows, free). The `.pbix` file embeds the data, so no external connection is needed.
 
1. Clone or download this repository:
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
```
2. Open `Ads_Platfor_Data_Analysis_report.pbix` in Power BI Desktop.
3. Use the **page navigator** to switch between Facebook and Instagram, and the **metric selector** to change what the charts display.
4. Open **Model view** to inspect relationships and **Report view** > **Modeling** to review the DAX measures.
---
 
## Tools used
 
- **Power BI Desktop**: data modelling, DAX, report design
- **DAX**: measures, field parameter, dynamic titles
- **Power Query**: data preparation
- **Git and GitHub**: version control and portfolio hosting
---
 
 
## Author
 
**<Puja Jana>**  
[LinkedIn]([https://www.linkedin.com/in/puja-jana-682267285/) · [GitHub](https://github.com/pujajana2002)
