# Third-party notices

SPDX-License-Identifier: MIT

AIX is released under the MIT licence (see [LICENSE](LICENSE)). Its formulas were written for this workbook. Two parts of the workbook are data taken from other projects, and one part was made from a public data set. Their notices are kept here, as their licences ask. The same list, with every project whose method was followed or whose results were used as a check, is on the **Sources** sheet of the workbook.

## Data inside the workbook

### VADER: the word list and its scores (sheets Text, Lexicon)

Source: <https://github.com/cjhutto/vaderSentiment>. MIT licence.

> Copyright (c) 2016 C.J. Hutto
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

### llama2.c: the weights and word pieces of the stories260K model (sheets LanguageModel, LMWeights)

Source: <https://github.com/karpathy/llama2.c>. MIT licence; the copyright line is copied as it stands in its LICENSE file, first name only. The weights are stored as whole numbers with a scale per block; the story the model writes was compared with the original for nine openings, and seven came out the same.

> Copyright (c) 2023 Andrej
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

### Optical Recognition of Handwritten Digits (sheet NeuralNet)

E. Alpaydin and C. Kaynak (1998), UCI Machine Learning Repository, <https://doi.org/10.24432/C50P49>. Used under the Creative Commons Attribution 4.0 licence (<https://creativecommons.org/licenses/by/4.0/>). The digits themselves are unchanged: they are used in the form published, 8 by 8 cells with values from 0 to 16. A small network was trained on them, and 60 of them are kept in the workbook to test it.

## Methods followed and results used as a check

No code or data of these projects is in the workbook. A method was written again as formulas, or the project's results were used to check the workbook's own.

| Project | What it was used for | Licence |
| --- | --- | --- |
| [symspellpy](https://github.com/mammothb/symspellpy), a port of SymSpell by Wolf Garbe | The idea of finding a misspelt word by leaving letters out (Ask, AskWords) | MIT |
| [statsforecast](https://github.com/Nixtla/statsforecast) (Nixtla) | How the Theta and exponential-smoothing forecasts are set up and compared (Forecast) | Apache 2.0 |
| [NHSRplotthedots](https://github.com/nhs-r-community/NHSRplotthedots) (NHS-R Community) | The run rules that decide when a control chart gives a signal (Anomaly, Quality) | MIT |
| [pyworkforce](https://github.com/rodrigo-arenas/pyworkforce) (Rodrigo Arenas) | The staffing sum: waiting time, busy limit and absence together (Staffing) | MIT |
| [pint](https://github.com/hgrecco/pint) (Hernan E. Grecco and contributors) | A check of the conversion factors (Units) | BSD 3-Clause |
| [stockpyl](https://github.com/LarrySnyder/stockpyl) (Lawrence V. Snyder) | A check of the order quantities (StockPolicy) | MIT |
| [negspacy](https://github.com/jenojp/negspacy), a port of NegEx by W. Chapman and others (2001) | The idea that "except" or "without" covers the names that follow it (Ask) | MIT |
| [chrono](https://github.com/wanasit/chrono) (Wanasit Tanakitrungruang) | The ways people write dates (Ask) | MIT |
| [frictionless-py](https://github.com/frictionlessdata/frictionless-py) (Open Knowledge Foundation) | Two of the data checks (Profile) | MIT |
| [holidays](https://github.com/vacanza/holidays) (Vacanza team) | A check of the holiday rules for 2024 to 2034 (Calendar) | MIT |

Publications: A. Likas, N. Vlassis and J. Verbeek (2003), *The global k-means clustering algorithm*, <https://doi.org/10.1016/S0031-3203(02)00060-2>; T. Calinski and J. Harabasz (1974), *A dendrite method for cluster analysis*, <https://doi.org/10.1080/03610927408827101>; J. Meeus (1991), *Astronomical Algorithms*, Willmann-Bell, Richmond.

## Names

The names of companies and products belong to their owners. AIX is not affiliated with or endorsed by Microsoft, Google, The Document Foundation, Apple or any other maker of the apps it names, and it uses none of their logos. The sample records, tickets and repair orders in the workbook are invented.
