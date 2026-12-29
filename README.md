# ExcelMentor 2.0

**[Open the live application](https://witold-czarny.github.io/excelmentor/)**

An independent, bilingual learning tool for students and junior business/financial analysts. All datasets are fictional.

## Modules

- **Formula Guide:** 25 Excel functions, Polish/English formula examples, search, rule-based task matching, editable demonstration cells, instructions and formula copying.
- **Data Cleaning Lab:** 10 tasks with editable tables, nine cleaning operations, undo, reset, hints, worked solutions, row-level feedback and CSV export. Exercises cover whitespace, case consistency, duplicates, numeric conversion, dates, missing data, text splitting, email normalization, invalid quantities and a combined sales-cleaning case.
- **Business Case Academy:** 20 practical exercises (5 each in financial analysis, sales, HR and supply chain). Enter an Excel formula or numeric answer, check your result, get hints, see a worked solution and download the original dataset as CSV.
- Three difficulty levels, category and level filters, progress stored locally on the browser and Polish/English interface available from all modules.

## Run

Open `index.html` in a modern browser or visit the GitHub Pages link. The app is self-contained HTML/CSS/JavaScript with no account, dependencies or API key. Problems, edited values and progress are not transmitted to external services.

## Implementation and limits

The formula guide uses a deterministic phrase matcher. Practice cases use an intentionally limited local parser (no dynamic code execution), covering basic arithmetic, cell references, ranges and common functions such as SUM, AVERAGE, MIN, MAX, COUNT, COUNTA, SUMIF/SUMIFS, COUNTIF/COUNTIFS, XLOOKUP, IF and ROUND using English or Polish names. The checker compares the result for the given dataset, not general formula correctness. It is not a full Excel calculation engine. Other formulas can be practiced separately in desktop Excel with the CSV download. Numeric answers are accepted. For percentage questions, enter a percentage with the % symbol or a formula that returns the corresponding decimal ratio.

Data-cleaning grading compares the complete expected rows, independent of order; it accepts numeric equivalents for designated numeric fields. Hints and revealed solutions do not automatically mark exercises complete. Progress is local; current exercise edits are temporary. Earlier repository OCR assets from the withdrawn experiment are not loaded or used.

Independent educational project, not affiliated with Microsoft. Excel is a Microsoft trademark.
