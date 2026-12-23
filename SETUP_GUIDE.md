# Construction Project Performance — PBIP

A self-contained Power BI Project for learning construction / EPC project controls
reporting: schedule, production, quality, HSE, and supplier data governance.

Everything is generated sample data, so it refreshes with no connection to a real
ATS, ERP or scheduling tool.

## Open it

1. Copy the folder somewhere stable.
2. Edit `Construction_Performance.SemanticModel/definition/expressions.tmdl` and
   point `DataFolderPath` at the `DataFiles` folder on your machine:

   ```
   expression DataFolderPath = "C:\path\to\Construction_Performance_PBIP\DataFiles\" meta [...]
   ```

   Single backslashes, keep the trailing one.
3. Open `Construction_Performance.pbip` in Power BI Desktop. You need
   **Options > Preview features > Power BI Project (.pbip) save option** and
   **Store semantic model using TMDL** enabled.
4. Refresh.
5. If Desktop does not do it automatically, mark `DimDate` as a date table on
   `DimDate[FullDate]`.

## The project it describes

A 152-week topside modules EPC programme. Five modules fabricated across four
yards plus offshore hook-up, with five subcontractors. **Data date is
2026-10-04 — week 91**, so roughly 60% of the programme has elapsed.

At that date: about 75% planned against 70% actual complete, SPI near 0.94, and
on-time submission around 86% against a 95% governance threshold.

The data is seeded with a deliberate story. Module 3 is behind, its yard
(Jurong Fab Co) has stopped submitting weekly templates, and two subcontractors
are weak submitters. Page 1 makes Jurong look bad; page 4 shows its figures are
stale. Reading the two together is the point of the model.

## Model

| Table | Grain | Rows |
|---|---|---|
| `FactProgress` | week x WBS x commodity, cumulative snapshot | ~9,400 |
| `FactManhours` | week x entity x discipline | ~3,800 |
| `FactObservation` | one safety observation card | ~6,300 |
| `FactNCR` | one non-conformance | ~560 |
| `FactSubmission` | one weekly template per entity | 910 |
| `FactSubmissionReject` | rejected rows by validation rule | ~780 |
| `FactSlippageCause` | week x WBS coded slippage | ~690 |
| `FactWeldInspection` | week x entity NDT results | ~410 |
| `FactMilestone` | one milestone | 15 |
| `FactIncident` | one HSE incident | ~20 |

Seven conformed dimensions: `DimDate`, `DimEntity`, `DimWBS`, `DimDiscipline`,
`DimCommodity`, `DimCause`, `DimValidationRule`.

**79 measures** in a `_Measures` table across eight display folders: Project,
Earned Value, Production, Schedule, Quality, HSE, Data Governance, and
Conditional Formatting.

## Report

| Page | Covers |
|---|---|
| 1 Overview | Percent complete, SPI, CPI, variance by module and discipline, entity scorecard |
| 2 Schedule & Production | Weekly quantity against required rate, slippage causes, milestone look-ahead |
| 3 Quality & HSE | NCR ageing, weld repair rate, observations against incidents |
| 4 Data Governance | Submission scorecard, validation reject reasons, data staleness |
| 5 Learn This Model | Annotated explanation of the grain, weighting and period-movement decisions |

Page 5 is the one to read first if you are using this to learn.

## The three ideas worth taking away

**Grain.** `FactProgress` stores cumulative quantity per week. Every "to date"
measure filters to the latest week in context:

```dax
Earned Manhours =
VAR wk = MAX ( FactProgress[WeekEndingKey] )
RETURN
    SUMX (
        FILTER ( FactProgress, FactProgress[WeekEndingKey] = wk ),
        FactProgress[QtyCompleteCum] * RELATED ( DimCommodity[BudgetMhrsPerUnit] )
    )
```

Remove the `FILTER` and progress exceeds 100%, because it sums every snapshot.

**Weighting.** A tonne of steel and a dia-inch of weld are not the same work.
`DimCommodity[BudgetMhrsPerUnit]` converts every quantity into budgeted manhours
so they can be added. Unweighted percent-complete flatters the project.

**Period movement is derived, never stored.**

```dax
Qty This Week = [Qty Complete] - [Qty Prior Week]
Qty Prior Week = CALCULATE ( [Qty Complete], DATEADD ( DimDate[FullDate], -7, DAY ) )
```

Store the weekly delta instead and a supplier restating last week's cumulative
figure silently corrupts every period after it — which is what validation rule
R02 exists to catch.

## Suggested exercises

1. Remove the `FILTER` from `Earned Manhours` and explain what happens.
2. Build an unweighted percent-complete and compare it to the weighted one.
3. Add RLS on `DimEntity` so a contractor sees only its own scope.
4. Build a forecast measure extrapolating the last 8 weeks of earned manhours.
5. Split one commodity into weighted rules-of-credit sub-steps.
6. Add a field parameter switching the entity scorecard between SPI, CPI and On Time Rate.

## Replacing the data

Keep the file names and column headers and swap the CSVs. The expected columns
are visible in each table's `Table.TransformColumnTypes` step in its partition.
