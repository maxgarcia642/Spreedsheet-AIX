# Changes

## 2.0, portable edition (24 December 2026)

One workbook for every spreadsheet app. It grows out of AIX Lite 1.0 (29 sheets, 209 self-checks) and keeps all of its sheets.

| | AIX Lite 1.0 | AIX 2.0 |
| --- | --- | --- |
| Sheets | 29 | 63 |
| Self-checks inside the file | 209 | 812 |
| Formulas | 88,417 | 253,375 |
| Different functions used | 93 | 111 |

### New sheets (34)

- **Ask and explore:** Insights (findings written as sentences), Explore (your own summary table), Research (answers a question from a text you paste, and opens the same search on the web).
- **Find your way:** Jobs (72 jobs people do in spreadsheets, and the sheet that does each), Functions (526 functions: what each does, an example, and what to write where an app lacks it), Recipes (87 formulas to copy, with live results).
- **Analyse and decide:** Experiments, WhatIf, Simulate, Risk, Decide, Optimize, Rules.
- **AI in cells:** LanguageModel, a small transformer (260,032 trained weights) that continues a story word by word, with its weights on LMWeights.
- **Everyday work:** KPI (238 business measures), Expenses, CashFlow, Ledger, Attendance, StockPolicy, Staffing, Tracker, Pipeline, Gradebook, Calendar, MailMerge, Reconcile, FuzzyLookup, Clean.
- **Data and about:** Profile (a health check of your data), AskWords (spelling help for Ask), AskSkills, Sources.

### Ask

- A second layer of skills (sheet AskSkills): sums and percentages, unit conversions, date sums, the reasons for a change, and follow-up questions such as "and in 2024?".
- Spelling help (sheet AskWords), and "except" and "without" in a question.
- Numbers typed with a decimal comma are read correctly.

### Portability

- Only long-established functions (111 of them, all in Excel since 2007 or earlier); no macros, named ranges, tables, LAMBDA, LET, spilling formulas, OFFSET or INDIRECT. No formula is longer than 2,000 characters.
- Predict, Cluster and one column of Data are written so that LibreOffice works them out cell by cell: in every second row the formula has brackets around it or ends in +0, with the same result. Taken as one block of equal formulas, LibreOffice worked them out in the wrong order when cells on several sheets changed at once.
- An empty date cell leaves the results that need it empty. The apps number the days before March 1900 differently.
- Excel's green corner marks are switched off where a number is kept as text, or a formula differs from its neighbours, on purpose. Real errors stay marked.
- AIX.ods is written by LibreOffice and then repaired for Excel in four places. A redundant column setting made Excel (16.0.20625) close when it opened the file; it is removed. The drop-down lists named the wrong sheet as their place, so Excel dropped them; the names are corrected. Charts covered the tables below them; their stored heights are corrected. Most chart lines had lost their names; 30 of 44 have them back.
- The Check sheet sets the six language-model checks aside while an app is still working the model out, or cannot work out matrix formulas, instead of counting them as failing.

### Tested (24 December 2026)

| App | Result |
| --- | --- |
| Excel for Microsoft 365 on Windows (16.0.20625) | 812 of 812 checks pass; 508 of 508 test questions answered as expected, 379 of them again with a decimal comma |
| LibreOffice 24.2.8 in its browser build (ZetaOffice) | 812 of 812 checks pass on opening and after five full recalculations; 508 of 508 test questions answered as expected |
| Google Sheets (the .xlsx imported) | 812 of 812 checks pass; six test questions and a follow-up answered as expected |

Other apps were not run; the Apps sheet says what was compared for each.

### Known limits

See the README.

## AIX Lite 1.0 (24 November 2026)

The first portable workbook: 29 sheets, 209 self-checks. Not part of this repository.
