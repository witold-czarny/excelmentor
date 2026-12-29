# ExcelMentor 1.2.1

**[Open the live application](https://witold-czarny.github.io/excelmentor/)**

An independent spreadsheet learning assistant for students and junior business or financial analysts.

## Features
- A bilingual Polish/English formula guide with 25 functions, editable live examples and rule-based task matching.
- Screenshot Assistant: upload, paste or drag a PNG/JPEG/WebP screenshot, then perform local OCR.
- Suggest column letters and first/last data rows from visible Excel headers. Review and correct the references before generating a formula.
- Screenshot-specific formula generation for common calculations: profit, margin, growth, share of total, sum, average, minimum, maximum, counts, conditional sum/count, lookup, a threshold, text cleanup/concatenation and distinct values.
- Copy formulas in Polish or English and see instructions for applying them in Excel.
- If a task is outside the supported rules, suggest relevant lessons rather than fabricate a tailored formula.

## Run
The formula guide is self-contained; for OCR, serve all repository files over HTTP(S) (for example via GitHub Pages or a local static web server). No paid AI API, account or backend is needed. The OCR engine, WebAssembly core and English recognition model are distributed alongside the app; screenshots and descriptions are processed in the browser, not uploaded. The first OCR run loads approximately 7 MB of assets from the same origin. 

## Limitations
Tesseract OCR uses an English model; Polish diacritics may be imperfect. Clear, cropped screenshots with Excel letters and row numbers work best. Automatic extraction may fail on complex layouts, merged cells, clipped headers or small text. Always confirm source references and column assignments. Manually entered references are supported when extraction fails. The formula generator is deterministic, not a generative AI model; only listed operations are supported. Formula separators depend on Excel's regional settings; XLOOKUP and UNIQUE require recent Excel versions. Calculations are not an Excel workbook engine. Sample data and screenshots remain local; hosting providers may log ordinary asset requests.

## Third-party software
Tesseract.js 7.0.0, Tesseract.js-core and the English tessdata-fast model are distributed under their licenses; see OCR-LICENSE.md and the bundled license notices.

Independent educational project, not affiliated with Microsoft. Excel is a Microsoft trademark.
