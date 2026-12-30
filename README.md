<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo.png" width="190" alt="AIX logo: a brain made of spreadsheet cells, half green and half blue, with a lambda sign, above the words AIX Spreadsheet AI">
  </picture>
</p>

# AIX: the AI toolkit that is only a spreadsheet

AIX is one workbook built from ordinary formulas. It has no macros, no scripts and no add-ins, and it never goes online. You type a question or paste your data, and the cells work out the rest, in Excel, Google Sheets, LibreOffice Calc and other spreadsheet apps.

| | |
| --- | --- |
| **Download** | [AIX.xlsx](AIX.xlsx) for Excel and Google Sheets · [AIX.ods](AIX.ods) for LibreOffice |
| **Version** | 2.0, portable edition, 29 December 2026 |
| **Size** | 63 sheets, 289,105 formulas, 111 different functions |
| **Self-check** | 819 checks inside the file. All pass in Excel, LibreOffice and Google Sheets. |
| **Licence** | MIT |

<p align="center">
  <img src="preview.png" width="860" alt="Two sheets of the workbook. Ask: the question 'Total revenue by region in 2025' in the yellow cell, the answer in a sentence and a table below it. Dashboard: ten key numbers, a line chart with a forecast and a column chart of two years.">
</p>

## Start

1. Open the file. For Google Sheets, choose *File > Import > Upload*.
2. On the **Ask** sheet, type a question in the yellow cell. The answer, a table and the way the question was read appear below it.
3. To use your own data, clear columns A to J of the **Data** sheet from row 5 down, then paste your rows there (room for 2,000 records): a date, four names (as many different ones as you like), five numbers. Rename the headings freely. Dashboard, Insights, Explore, Forecast and Ask follow by themselves, and say so in red if sample rows are left below yours or if there are more records than fit.
4. Yellow cells are yours to type in. Pale cells are formulas. The small logo at the top left of every sheet brings you back to **Home**.

Questions that were tested in all three apps:

```
total revenue by region in 2025          (and as a follow-up:  and in 2024?)
why did revenue change in 2025
show the 5 largest orders
what is 15% of 240
5 miles in km
how many days between 1 march 2026 and 15 june 2026
```

## What is inside

| Group | Sheets | What they do |
| --- | --- | --- |
| Ask and explore | Ask, Dashboard, Insights, Explore, Research | Questions in plain words. Headline numbers and trends. Findings written as sentences. Your own summary table. Answers from a text you paste, with links that open the same search on the web. |
| Find your way | Home, Jobs, Functions, Recipes | Every sheet on one page, with links. 72 jobs people do in spreadsheets and the sheet that does each. 526 functions: what each does, an example, and what to write where an app lacks it. 89 formulas to copy, with live results, and 40 how-to steps for three apps. |
| Analyse | Forecast, Stats, Experiments, Anomaly | Five forecasting methods that compete on your own months. Descriptive statistics, t-test, ANOVA, chi-square, correlation, regression. A/B tests. Unusual days and months. |
| Decide | WhatIf, Simulate, Risk, Optimize, Decide, Rules | Break-even and scenarios. 500 repeatable random runs. What a project may really cost. The best product mix (simplex) and the best set of projects. Weighted choices. Rules with their reasons. |
| AI in cells | LanguageModel, Text, Predict, Cluster, NeuralNet | A small transformer that continues your story word by word. How a text feels and what a ticket is about. A yes/no outcome learned from your table. Groups of similar rows. A network that reads a digit you draw. |
| Everyday work | KPI, Invoice, Expenses, Budget, CashFlow, Ledger, Loan, Timesheet, Attendance, Inventory, StockPolicy, Staffing, Plan, Tracker, Pipeline, Gradebook, Calendar, Units, MailMerge, Reconcile, FuzzyLookup, Clean | 238 business measures. Invoice, expense report, budget, cash flow, journal and balance sheet, loan schedule. Hours and pay, attendance. Stock cover and order quantities. People needed hour by hour. Critical path and Gantt chart. To-do list, sales pipeline, gradebook. Public holidays by rule. 339 units. One letter per row of a list. Two lists compared. Names found even when spelt differently. Messy data made tidy. |
| Repair depot | Depot, Repairs, Quality, Reliability, Parts | Key numbers of a repair depot, the repair log with due dates, control charts and a Pareto of faults, how long units last (Weibull, with units still in use counted) and how many failures and spares to expect, spare parts with irregular demand. |
| Data and working | Data, Profile, AskData, AskWords, AskSkills, AskKB, TextModel, Lexicon, LMWeights | Your records, a health check of them, and the working sheets behind Ask, Text and the language model. Everything is visible; nothing is hidden. |
| About | Check, Apps, Sources | The self-test, the apps AIX runs in, and the open-source work behind it. |

## What "AI" means here

Every result is worked out by formulas you can click on and read. The language model is a real transformer with 260,032 trained weights (the stories260K model of llama2.c): it writes short children's stories, and nothing else. Ask reads a question with word lists and rules; it is not a chat assistant, and it answers questions about your table, sums, units, dates, spreadsheet functions and the workbook itself. When a question names something your table does not hold, such as targets or stock, the answer says so. Predict is a logistic regression, Cluster is k-means, NeuralNet is a small network trained on handwritten digits, and Text scores feeling with the VADER word list.

## Where it runs

Tested with this version on 29 December 2026:

| App | Tested | Result | Good to know |
| --- | --- | --- | --- |
| Microsoft Excel | Excel for Microsoft 365 on Windows (16.0.20625) | 819 of 819 checks pass. 508 of 508 test questions answered as expected; 379 of them again in an Excel that writes a decimal comma. With other data in place of the sample (up to 120 names in a column, empty cells, codes as names), 1,703 of 1,703 results are right. | Opens with every result in place and recalculates in about three seconds. AIX.ods opens there too and passes the same checks, but AIX.xlsx looks better: from an .ods, Excel leaves out the small logos. |
| LibreOffice Calc | LibreOffice 24.2.8 in its browser build (ZetaOffice) | 819 of 819 checks pass, on opening and after five full recalculations. 508 of 508 test questions answered as expected. With the same other data as in Excel, 1,703 of 1,703 results are right. | Shows the results stored in the file at once. AIX.ods is AIX.xlsx saved by LibreOffice itself, with two repairs so that Excel opens it too, and two so that its charts look right there. |
| Google Sheets | The .xlsx imported into Google Sheets | 819 of 819 checks pass. Six test questions and a follow-up answered as expected. With other data (1,500 records, up to 120 names in a column) every check that applies passes as well. | Works everything out again after the import: most sheets within a minute, the language model in 3 to 30 minutes (it moves on only while the sheet is in use). Until then its six checks are set aside. |
| ONLYOFFICE | Only its calculation engine (ONLYOFFICE Docs 9.4.0 and 10.0.0), without the app around it | 9.4.0: 819 of 819 checks pass when everything is worked out from nothing. 10.0.0: the same, but only after six full recalculations. | Shows the stored results on opening. Version 10.0.0 has a [known fault](https://github.com/ONLYOFFICE/DocumentServer/issues/4037), which its makers have repaired for a coming version: after a change, counts and sums with conditions still use the values from before. Ask and the sheets that read Data notice it and ask for F9. On the other sheets, press F9 until nothing changes any more. |

Not tested here, only compared with the app's own documentation:

| App | What was compared | Good to know |
| --- | --- | --- |
| Apple Numbers | Its function list has everything used here except MMULT, which only the language model needs. | The language model stays at its message. Numbers does not take over drop-down lists: type into the yellow cells instead. |
| Gnumeric | All functions found in the manual of version 1.12, except COUNTBLANK and FIXED, whose pages could not be read. | Links made by a formula (Research, MailMerge) may show as plain text. Save your work as .ods. |
| Zoho Sheet | FREQUENCY, TINV, POISSON and WEIBULL are not on its statistics pages; a few others could not be verified. | If they are missing, parts of Profile, Stats, Experiments, Risk, KPI, Staffing and Depot show errors. |
| WPS Office | No public function list was found to compare with. | The workbook uses no formulas that spill and no newer functions, the two things WPS is known to lack. |
| Claude (sheet artifact) | Does not fit: the workbook fills about 730,000 cells and the limit there is 100,000. | Use one of the apps above. |

In any app, open the **Check** sheet: it says ALL PASS, or names the first result that differs. Each of its 749 result checks compares a cell with the value worked out in Python beforehand, and 70 more check that the app computes every function the way the others do. The checks belong to the sample data: where you have typed your own, a check says "your inputs" or "skipped" and is left out of ALL PASS.

## How it stays portable

- 111 functions, all of them in Excel since 2007 or earlier. The list is on the Apps sheet; the table above says where an app may lack one.
- Left out on purpose: macros, scripts, add-ins, links to other files, named ranges, tables, LAMBDA, LET, formulas that spill, functions that change by themselves (TODAY, RAND, OFFSET, INDIRECT) and functions that some apps lack or work out differently.
- The longest formula has 1,999 characters. No formula names a range in which it stands itself: some apps take that for a circle.
- Random numbers come from a small generator written in formulas, so every app shows the same runs. "Today" means the date of the newest record.

## Limits

- **Text in number cells.** A number cell that receives text (such as "n/a") shows an error in the results that use it. Leave such cells empty instead.
- **Nothing is locked.** Typing over a pale cell removes its formula. The Check sheet notices many such losses, not all of them, so keep a fresh copy of the file.
- **2,000 records.** The Data sheet has room for 2,000 rows and ten columns in a fixed order: a date, four names, five numbers. A red line says when there are more. The number of different names is free: tables show the 20 names with the most revenue and add the rest up as "All others", and Ask finds those too when a question names them.
- **Rows without a date.** A row on the Data sheet counts as a record only when it has a date. No warning says so.
- **Search signs in names.** Spreadsheet apps read `*`, `?` and `~` in a name, and `<`, `>` or `=` at its beginning, as a search pattern. The totals of such a name can be wrong, so leave these signs out of names.
- **Google Sheets is slow on the language model.** Its story appears 3 to 30 minutes after the import, and the work moves on only while the sheet is in use. Everything else is ready within a minute.
- **No live web access.** Research answers from the text you paste. For the web it offers links, and three formulas you can copy into a cell yourself.
- **From LibreOffice to Excel: save as .xlsx.** Excel (16.0.20625) can close without a message on an .ods that LibreOffice has written from this workbook. AIX.ods as it is here is freed of the cause, but saving it again in LibreOffice brings it back. Saved there as .xlsx, the workbook opens in Excel with every check passing.
- **Ask** understands English questions about the columns of the Data sheet. It does not hold a conversation beyond one follow-up. It takes one measure and one grouping at a time; Explore takes two. Of 180 everyday questions written by another AI model that had not seen the workbook, 147 answers were right at the first try, 5 half right and 28 wrong. Those 33 have been corrected since, but a question worded in a new way can still be misread: "How it was read", under the answer, shows what Ask understood.
- **Not tested:** the apps in the second table, the ONLYOFFICE app itself (opening the file and how it looks), the desktop edition of LibreOffice, Excel on the Mac and on the web, and older versions of Excel.

## Files

| File | Size | SHA-256 |
| --- | --- | --- |
| AIX.xlsx | 8.6 MB (8,645,458 bytes) | `209e8ddb78a3135074152ef4d315f6fb8b0a30441ce12335e31159e6ee7c4256` |
| AIX.ods | 9.0 MB (8,993,423 bytes) | `d2950d7e6e5cfff29a8be778f75a4a6b45aae621200cb0b28652d5e96e255ec0` |

The sums are also in [SHA256SUMS.txt](SHA256SUMS.txt). The dated list of changes is in [CHANGELOG.md](CHANGELOG.md).

## Editions

This repository holds the portable edition. The full edition for Excel 365 is a separate workbook: a macro-free Excel workbook built only from formulas, with 554 named LAMBDA functions, an Ask assistant, a small language model that runs in cells, and 1,338 self-checks. It needs LAMBDA and runs only in Excel for Microsoft 365 or Excel 2024, and it is not part of this release.

## Credits and licence

AIX is released under the [MIT licence](LICENSE). The word list of VADER (C.J. Hutto) and the stories260K model of llama2.c (Andrej Karpathy) are inside the workbook under the same licence; the handwritten digits (E. Alpaydin and C. Kaynak) are used under CC BY 4.0. The full list, with the projects whose methods were followed or whose results served as a check, is in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and on the Sources sheet.

AIX is not affiliated with or endorsed by the makers of the apps it names, and it uses none of their logos.
