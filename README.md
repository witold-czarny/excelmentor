# ExcelMentor 2.1

**[Open the live application](https://witold-czarny.github.io/excelmentor/)**

An independent, bilingual learning tool for students and junior business/financial analysts. All datasets are fictional.

## Modules

- **Formula Guide:** 25 Excel functions, Polish/English formula examples, search, rule-based task matching, editable demonstration cells, instructions and formula copying.
- **Data Cleaning Lab:** 12 workbook exercises, immutable source data, editable formula cells, formula bar, live recalculation, fill down (relative and absolute references), Enter/Tab navigation, undo, reset, hints, worked formulas, cell-level feedback and source CSV downloads. Exercises range from trimming and case normalization to text-to-number conversion, splitting names, duplicate detection and multi-step sales cleaning. Correct output alone is not sufficient: each target cell must contain a supported formula yielding the expected value. Progress for the redesigned exercises starts fresh; the Business Case Academy progress is preserved.
- **Business Case Academy:** 20 practical exercises (5 each in financial analysis, sales, HR and supply chain). Enter an Excel formula or numeric answer, check your result, get hints, see a worked solution and download the original dataset as CSV.
- Three difficulty levels, category and level filters, progress stored locally on the browser and Polish/English interface available from all modules.

## Run

Open `index.html` in a modern browser or visit the GitHub Pages link. The app is self-contained HTML/CSS/JavaScript with no account, dependencies or API key. Problems, edited values and progress are not transmitted to external services.

## Implementation and limits

The formula guide uses a deterministic phrase matcher. Practice cases use an intentionally limited local parser (no dynamic code execution), covering basic arithmetic, cell references, ranges and common functions such as SUM, AVERAGE, MIN, MAX, COUNT, COUNTA, SUMIF/SUMIFS, COUNTIF/COUNTIFS, XLOOKUP, IF and ROUND using English or Polish names. The checker compares the result for the given dataset, not general formula correctness. It is not a full Excel calculation engine. Other formulas can be practiced separately in desktop Excel with the CSV download. Numeric answers are accepted. For percentage questions, enter a percentage with the % symbol or a formula that returns the corresponding decimal ratio.

Workbook exercises additionally support TRIM, UPPER, LOWER, LEN, LEFT, RIGHT, MID, FIND, SUBSTITUTE, NUMBERVALUE, text concatenation (&), and nested formulas in Polish or English. Formula errors (including circular references) are displayed in cells. The checker compares results on the provided dataset and requires formulas in the output cells; it does not prove general formula correctness. The workbook is a focused educational simulator, not a fully compatible Excel clone (no formatting, arbitrary workbook sizes, sheets, or full function library). Hints and revealed solutions do not automatically complete exercises. Progress is local; current exercise edits are temporary. Earlier repository OCR assets from the withdrawn experiment are not loaded or used.

Independent educational project, not affiliated with Microsoft. Excel is a Microsoft trademark.
