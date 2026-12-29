# ExcelMentor 3.0

**[Open the live application](https://witold-czarny.github.io/excelmentor/)**

A focused, bilingual Excel reference assistant for students and junior analysts. This release removes the exercise and workbook modules and expands the reference from 25 to 68 functions. All demonstrations use fictitious data.

## Features
- 68 functions across nine categories: calculations, logic, lookup, conditional analysis, text, statistics, dates, finance and dynamic arrays.
- Polish and English names, formulas, explanations and examples, with live example calculations and copy buttons.
- Natural-language search in both languages: specific intent rules, synonym matching, limited typo tolerance, related functions and clarification when a request is ambiguous. Explicit function calls and names are recognized. Non-formula tasks such as PivotTables, charts and conditional formatting get relevant Excel navigation guidance.
- Filter the library by function name, use or category. Switch languages at any time.

## Run
Open index.html in a modern browser or visit the GitHub Pages link. No installation, accounts, API keys or external services are needed. Inputs and demonstration data stay in the browser.

## Limitations
The search is a deterministic local rule-based assistant, not a generative AI model. It does not inspect real workbooks, generate arbitrary formulas or guarantee an appropriate match for every wording. If unclear, rephrase the goal or choose a library function. Examples calculate the displayed preset formula on edited values; they are not a full Excel formula engine. Formula names, separators and newer function availability depend on the Excel version and locale. Example data are not persistent. Previous versions remain in Git history, and unused legacy OCR assets are not loaded.

Reference: [Microsoft Excel functions by category](https://support.microsoft.com/en-us/excel/excel-functions-by-category) and [Polish documentation](https://support.microsoft.com/pl-pl/excel/excel-functions-by-category).

Independent educational project, not affiliated with Microsoft. Excel is a Microsoft trademark.
