# Market expectations

[Open the dashboard](https://alizarif.github.io/nyfed-market-expectations/) · [Compare two variables](https://alizarif.github.io/nyfed-market-expectations/#compare) · [Browse the source archive](https://alizarif.github.io/nyfed-market-expectations/#archive)

This independent dashboard brings together the New York Fed’s Survey of Primary Dealers, Survey of Market Participants and Survey of Market Expectations. The archive is a snapshot dated 25 December 2026. October 2026 is the latest cycle with results. December 2026 has a questionnaire only.

## Results by question

Open [About → Questionnaires](https://alizarif.github.io/nyfed-market-expectations/#questionnaire) and choose a survey. Each of the 5,077 question cards has a **Results & trend** button. Find the published answer, select a comparable measure where available, and change the survey date to inspect previous releases. When a question has no comparable time series, the dashboard shows its published results and a history of related questions. December 2026 has questions only in this archive.

- [Fed communication rating](https://alizarif.github.io/nyfed-market-expectations/#rating) shows the grades, mean, panel comparisons and explanations when published.
- [Chair’s press conference](https://alizarif.github.io/nyfed-market-expectations/#press) covers 153 New York Fed summaries across 89 survey dates. They describe expectations collected before the press conference. Choose a topic or search for a phrase, then select a year to inspect the matching releases. Each match counts one summary. Two panels often published separate summaries for the same meeting through 2024. The counts do not measure respondent shares.

## Reading the communication history

The [Trends view](https://alizarif.github.io/nyfed-market-expectations/#trends) opens with the Fed communication rating. It is the weighted mean of grades from 1 to 5 using published response counts. Select a point or move the date slider to inspect a survey. Missing ratings are left blank.

| Panel | First reading | Survey dates | October 2026 |
| --- | --- | ---: | ---: |
| Primary dealers | January 2011 | 76 | 3.28 / 5 |
| Other participants | January 2015 | 52 | 3.11 / 5 |
| Combined | July 2023 | 14 | 3.17 / 5 |

The January 2025 shift to a single survey matters for comparisons over time. Earlier standalone panels and later subgroups can differ in composition. The combined series uses published data and is never backfilled by averaging the panel means.

## Exploring the data

- **Compare** starts with dealer communication ratings and the median probability of a US recession in six months. Select a variable name to change it, or add up to six lines. Each axis uses its own unit and scale. Crossings have no numerical meaning. Use separate charts to inspect the two scales independently.
- **Trends** includes 1,682 standardized and rolling series and 6,662 series matched from recurring PDF tables. These collections can overlap. Check the original labels, units and target dates for automatically matched series. The communication export includes one-time items as well as recurring measures.
- **Data explorer** contains 21,253 observations from 27 workbooks. A fixed target and a rolling forecast horizon answer different questions.
- **About** covers questionnaires, question frequency, comparisons between PDFs and Excel, source files and the reading guide. Of 215 results PDFs, 39 have corresponding Excel releases. The comparison flags 124 differences among 25,877 comparable figures. Check flagged entries against both originals.

Use the CSV and chart export controls to save the selected data or figure. Two downloadable reports provide survey context and question frequency analysis.

## Sources and operation

The [New York Fed release index](https://www.newyorkfed.org/markets/market-intelligence/survey-of-market-expectations) is the authoritative source. The dashboard links to 216 questionnaires, 215 results PDFs and 27 Excel workbooks on the Fed website. Survey responses reflect respondents’ expectations. This project is independent of the Federal Reserve Bank of New York.

GitHub Pages serves the single self-contained `index.html` file from the root of the default branch. Download and open that file in a current browser to use the dashboard offline. JavaScript and gzip decompression support are required. Opening the original source documents requires internet access. This snapshot does not refresh automatically.
