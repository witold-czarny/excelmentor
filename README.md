# ExcelMentor 1.3

**[Open the live application](https://witold-czarny.github.io/excelmentor/)**

An independent spreadsheet learning assistant for students and junior business or financial analysts. Describe your spreadsheet task in plain language, discover a suitable Excel function, copy its formula and practice on editable sample data.

## Features
- A bilingual Polish/English interface and Excel formulas with typical local separators.
- Rule-based task recognition in both languages and direct function-name search.
- A searchable library of 25 functions: SUM, AVERAGE, MIN, MAX, COUNT, COUNTA, ROUND, IF, AND, OR, IFERROR, XLOOKUP, VLOOKUP, INDEX, MATCH, SUMIF, SUMIFS, COUNTIF, COUNTIFS, LEFT, RIGHT, MID, TRIM, CONCAT, UNIQUE.
- Interactive examples with editable cells and instant recalculation.
- Practical step-by-step explanations, formula copying, reset, and alternative choices for ambiguous requests.

## Run
Open `index.html` in a modern browser or visit the GitHub Pages link. The current application is self-contained: no account, dependencies or API key are needed.

## How it works
HTML, CSS and native JavaScript power the formula guide. The local matcher uses phrase rules and a ranking heuristic. It is not a generative AI model. The site does not send entered problems or sample data to an external service.

## Limitations
Recognition is limited to the supported functions and phrases. Examples use fixed ranges and criteria which must be adapted to a real spreadsheet. The live calculators demonstrate specific Excel operations rather than reproduce the entire Excel calculation engine. Formula names and separators depend on the Excel language and regional settings, and newer functions require compatible Excel versions. Clipboard access depends on browser permission.

The experimental screenshot OCR mode from versions 1.2–1.2.2 has been withdrawn; any previously bundled OCR assets are no longer loaded or used by the app.

Independent educational project, not affiliated with Microsoft. Excel is a Microsoft trademark.
