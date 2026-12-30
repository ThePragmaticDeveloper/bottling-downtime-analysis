# Bottling Line Downtime Analysis (Power BI)

An interactive dashboard that shows how much production time a soda bottling line loses to downtime, what causes it, and what to check first.

![Downtime overview](images/downtime-overview.png)

![Machine adjustment](images/machine-adjustment.png)

## The question

How much time is the line losing, which causes matter most, and where should the production team start?

## Key findings

1. **Downtime took 23 of 64 production hours (36%)**, leaving line efficiency at 64%.
2. **Five of 12 causes make up 80% of downtime.** Machine adjustment is the largest: 332 minutes across 12 batches and all four operators.
3. **77% of machine adjustment downtime came on one day, 2 September.** All three operators on duty were affected, which points to the process rather than one person.

## Recommendation

Check the standard machine settings for each product first. Root Beer and the 2 L bottle both ran for the first time on 2 September. That is a possible link, not proof, so the first step is to confirm with production what was adjusted.

**What it could be worth:** halving machine adjustment time would save 166 minutes and lift line efficiency from 64% to about 67%. This is a what-if, not a forecast.

## Data

Source: Manufacturing Downtime dataset, Maven Analytics Data Playground. It covers 38 batches between 29 August and 3 September 2024.

| Table | One row is | Used for |
|---|---|---|
| Line productivity | One batch | Date, product, operator, start and end time |
| Line downtime | One cause of downtime in one batch | Minutes lost |
| Products | One product | Flavor, size, minimum batch time |
| Downtime factors | One cause | Description, operator error (yes/no) |

## Method

**Cleaning (Power Query).** Line downtime arrived with one column per cause. I unpivoted it into one row per batch and cause, so a single measure can total, rank and filter every cause.

**Model.** Each batch can have several downtime rows, so batches filter downtime, not the other way round:

```
Products (1) → (*) Line productivity (1) → (*) Line downtime (*) ← (1) Downtime factors
```

**Main measures (DAX).**

| Measure | Definition |
|---|---|
| Total Downtime | Sum of downtime minutes |
| Total Batch Time | Sum of actual batch minutes |
| Downtime % | Total Downtime ÷ Total Batch Time |
| Line Efficiency % | Total minimum batch time ÷ Total Batch Time |
| Cumulative Downtime % | Running share of downtime, largest cause first |

Rates are calculated from totals, not by averaging each batch's percentage, so long batches count for more than short ones.

## Data checks

- **Downtime reconciles.** Actual time (3,858 min) − minimum time (2,470 min) = 1,388 min, which equals the logged downtime. This also holds for every single batch.
- **Batch 422148 looks misdated.** It is dated 3 September but starts exactly when the 2 September run ends. I left it unchanged and noted it here.
- **Three batches had no downtime:** 422116, 422132 and 422136.

## Limits

- Five production days is a short period, so these are patterns to investigate, not long-term trends.
- Orange has the highest downtime rate (55.6%), but it ran only one batch.
- The data has no quality counts or planned production time, so it cannot give a true OEE score.
- The data shows when and where downtime happened, not why.

## How to open it

Download the `.pbix` file and open it in Power BI Desktop. To refresh the data, point the source to your own copy of the Excel file.

## Author

Ademola Olabakare · [LinkedIn](https://linkedin.com/in/olabakare-ademola-david) · [GitHub](https://github.com/ThePragmaticDeveloper)
