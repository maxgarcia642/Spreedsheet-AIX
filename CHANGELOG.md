# Changes

## 2.0, portable edition (29 December 2026)

One workbook for every spreadsheet app. It grows out of AIX Lite 1.0 (29 sheets, 209 self-checks) and keeps all of its sheets.

| | AIX Lite 1.0 | AIX 2.0 |
| --- | --- | --- |
| Sheets | 29 | 63 |
| Self-checks inside the file | 209 | 819 |
| Formulas | 88,417 | 289,105 |
| Different functions used | 93 | 111 |

### New sheets (34)

- **Ask and explore:** Insights (findings written as sentences), Explore (your own summary table), Research (answers a question from a text you paste, and opens the same search on the web).
- **Find your way:** Jobs (72 jobs people do in spreadsheets, and the sheet that does each), Functions (526 functions: what each does, an example, and what to write where an app lacks it), Recipes (89 formulas to copy, with live results, and 40 how-to steps).
- **Analyse and decide:** Experiments, WhatIf, Simulate, Risk, Decide, Optimize, Rules.
- **AI in cells:** LanguageModel, a small transformer (260,032 trained weights) that continues a story word by word, with its weights on LMWeights.
- **Everyday work:** KPI (238 business measures), Expenses, CashFlow, Ledger, Attendance, StockPolicy, Staffing, Tracker, Pipeline, Gradebook, Calendar, MailMerge, Reconcile, FuzzyLookup, Clean.
- **Data and about:** Profile (a health check of your data), AskWords (spelling help for Ask), AskSkills, Sources.

### Ask

- A second layer of skills (sheet AskSkills): sums and percentages, unit conversions, date sums, the reasons for a change, and follow-up questions such as "and in 2024?".
- Spelling help (sheet AskWords), and "except" and "without" in a question.
- Numbers typed with a decimal comma are read correctly.
- Everyday wording, for example "the last router sale", "on how many days did we sell something", "weekends or during the week", "this year so far against the same time last year", "orders where we made a loss", a tip split between friends, the price before a discount.
- Two spans of time against each other ("March to May 2025 vs June to August 2025", "winter 2024/25 vs winter 2025/26"), several months, quarters or years in a row, and the month, quarter or season that is usually best.
- "At this rate" and "by the end of the year" add the forecast to what the year has so far; "how long since the last tablet sale" counts the days before the newest record.
- Amounts per unit, such as "revenue per unit", divide by the units. Before, Ask gave the average per record.
- When a question names something the data does not hold (targets, staff, stock), the answer says so first.
- The best and worst weeks, days, months and quarters are looked for in all records: "top 5 weeks by revenue", "what was the best day ever for sales".

### Your own data and the depot

- Reliability counts units that are still in use (Johnson's ranks, Weibull by regression) and says how many failures and spares to expect in the days ahead.
- A column may hold any number of different names (tried with up to 120). Tables show the 20 with the most revenue and add the rest up as "All others"; Ask finds each name that a question holds. Records without a name count as a group of their own, and empty number cells are left out of averages.
- Dates may hold a time of day: every sheet goes by the day.
- Lists that cannot show everything say so or add the rest up: groups on Expenses, Tracker, Pipeline, Rules and Experiments, orders on Inventory, rows on Reconcile, units and technicians on Depot.
- Data, Ask, Dashboard and six more sheets say in red when sample rows are left below your own records, and when there are more than 2,000 records. One record of your own is enough for the first; a sample that is only sorted or edited is not.
- Printing leaves the working columns out: a sheet prints only what people read.

### Portability

- Only long-established functions (111 of them, all in Excel since 2007 or earlier); no macros, named ranges, tables, LAMBDA, LET, spilling formulas, OFFSET or INDIRECT. No formula is longer than 2,000 characters, and none names a range in which it stands itself.
- Predict, Cluster and one column of Data are written so that LibreOffice works them out cell by cell: in every second row the formula has brackets around it or ends in +0, with the same result. Taken as one block of equal formulas, LibreOffice worked them out in the wrong order when cells on several sheets changed at once.
- An empty date cell leaves the results that need it empty. The apps number the days before March 1900 differently.
- Excel's green corner marks are switched off where a number is kept as text, or a formula differs from its neighbours, on purpose. Real errors stay marked.
- AIX.ods is written by LibreOffice and then repaired for Excel in four places. A redundant column setting made Excel (16.0.20625) close when it opened the file; it is removed. The drop-down lists named the wrong sheet as their place, so Excel dropped them; the names are corrected. Charts covered the tables below them; their stored heights are corrected. The lines of the charts had lost their names; they have them back.
- Five kinds of formula were rewritten because ONLYOFFICE works them out differently: a matrix formula that applies EXP to a longer row than it fills, conditions with an exponent such as ">-1E+300", QUARTILE with empty cells, CORREL over columns with holes, and a condition that compares a decimal number with itself.
- An app can go on counting with the values from before your last change. ONLYOFFICE 10.0.0 does, a fault that its makers list as fixed for a coming version. Ask and the sheets that read Data notice it after a change of the question, a record, a heading or a setting, and ask for F9 instead of showing the old answer.
- Some numbers could lose or double their minus sign: LibreOffice showed -0.6 as 0.6, Google Sheets showed -1,500 as --1,500, on Ask, Anomaly, Decide, Experiments, Optimize, Risk, Simulate and Stats. They now have a number format that shows the same in every app, and every number format of the workbook was compared across the apps.
- Yellow percent cells show what was typed, up to three decimals: 4.25% no longer reads 4.3%.
- Every sheet that people read was looked at page by page, in Excel, LibreOffice and Google Sheets. LibreOffice showed three more things badly, now corrected: black bars on Explore, ### for a number on Experiments, and cut-off formulas on Research. Google Sheets cut off headings on Cluster and Predict and some holiday names on Calendar: they now wrap or have room.
- All 20 charts were compared side by side in Excel and LibreOffice, and looked at in Google Sheets. In LibreOffice one customer on Cluster had the colour of a group that is not there, a name in the legend of Predict was lost, and the years on Loan ran into each other: corrected.
- The chart on Budget left out every expense after the twelfth. When there are more, its last column now adds up all from the twelfth on.
- The Check sheet sets the six language-model checks aside while an app is still working the model out, or cannot work out matrix formulas, instead of counting them as failing.

### Tested (29 December 2026)

| App | Result |
| --- | --- |
| Excel for Microsoft 365 on Windows (16.0.20625) | 819 of 819 checks pass; 508 of 508 test questions answered as expected, 379 of them again with a decimal comma; with other data in place of the sample, 1,703 of 1,703 results are right, and 981 of 981 with signs and everyday words in the names |
| LibreOffice 24.2.8 in its browser build (ZetaOffice) | 819 of 819 checks pass on opening and after five full recalculations; 508 of 508 test questions answered as expected; with the same other data as in Excel all 2,684 results are right |
| Google Sheets (the .xlsx imported) | 819 of 819 checks pass; six test questions and a follow-up answered as expected; with 1,500 other records every check that applies passes as well |
| The calculation engine of ONLYOFFICE Docs 9.4.0 and 10.0.0, without the app | 9.4.0: 819 of 819 checks pass when everything is worked out from nothing; 10.0.0: the same, but only after six full recalculations, because of a [known fault](https://github.com/ONLYOFFICE/DocumentServer/issues/4037) |

Other apps were not run; the Apps sheet says what was compared for each.

### Known limits

See the README.

## AIX Lite 1.0 (24 November 2026)

The first portable workbook: 29 sheets, 209 self-checks. Not part of this repository.
