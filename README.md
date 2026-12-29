# ExcelMentor 1.1

A lightweight, independent spreadsheet assistant for students and junior business or financial analysts.

Describe a spreadsheet task in plain language, discover a suitable Excel function, copy its formula in English or Polish, and learn by editing live sample data.

## Live demo

[Open ExcelMentor](https://witold-czarny.github.io/excelmentor/)

## Try it locally

Open `index.html` in a modern browser. No installation, build, account, external JavaScript dependency, or API key is required. The entire app is self-contained.

## Publish on GitHub Pages

1. Create a new GitHub repository, for example `excelmentor`.
2. Upload `index.html`, `README.md` and `.nojekyll` to the root of the repository's `main` branch. The optional `tests/` folder may also be uploaded.
3. In repository **Settings → Pages**, select **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After the deployment succeeds, GitHub Pages will show your public site URL, usually `https://<username>.github.io/excelmentor/`.

The repository and live site may be linked from a CV or LinkedIn profile. This project is not automatically deployed by downloading the package.

## Features

- A single responsive page with a global Polish/English language switch. The complete interface, examples, instructions, Excel formulas and number formatting follow the selected language.
- Rule-based task recognition with English and Polish phrases for all 25 supported functions; direct function names and explicit calls also work.
- Searchable library of 25 functions: SUM, AVERAGE, MIN, MAX, COUNT, COUNTA, ROUND, IF, AND, OR, IFERROR, XLOOKUP, VLOOKUP, INDEX, MATCH, SUMIF, SUMIFS, COUNTIF, COUNTIFS, LEFT, RIGHT, MID, TRIM, CONCAT, UNIQUE.
- English and Polish Excel formula examples with appropriate typical separators.
- Editable demonstration cells and immediate recalculation for every example.
- Copy formula, reset sample data, instructions, compatibility guidance, and alternative choices for ambiguous requests.

## How it works

The site uses HTML, CSS and native JavaScript. A small knowledge base defines functions, sample data, formulas, instructions, aliases, and a JavaScript calculator for each fixed example. The local matcher uses exact function names, selected phrase patterns, category rules and a phrase-ranking heuristic. It is deterministic, not a generative AI model.

No workbook or query is transmitted by the application; there are no external scripts, API calls or tracking code. Hosting providers may still log ordinary page requests.

## Limitations

- Recognition is limited to the supported functions and phrases. The app does not understand arbitrary natural-language instructions, invent custom formulas, or extract custom cell references or criteria from the request.
- Formula output is a worked example with fixed ranges and criteria. Adapt those values to your workbook. The examples can be edited but the formula itself is not a general-purpose Excel evaluator.
- The JavaScript calculators approximate the specific demonstrated Excel operations, not the complete Microsoft Excel calculation engine. Numeric-looking inputs are treated as numbers; specialized Excel behavior (wildcards, locale-specific parsing, typed errors, floating-point edge cases, etc.) is not implemented.
- English and Polish Excel versions often use different separators. Local Excel settings may vary. Example text criteria and output labels follow the selected language; new functions require compatible Excel versions.
- No workbook import/export, courses, user accounts, recruitment tests, or paid AI API.
- Clipboard access depends on browser permissions; manual copying remains available.
- Sample edits are temporary and reset when switching functions or reloading the page. The language preference is stored locally; switching languages preserves manually edited cells and localizes the untouched example data.

This is an independent educational project, not a Microsoft product. Excel is a Microsoft trademark.

## Verification

Run the dependency-free core tests with Node.js:

```bash
node tests/core.test.cjs
```

The optional browser test in `tests/smoke_test.py` checks the default output of all 25 examples, recognition, editable data, language switching, copy, library search, error handling and layout at desktop/mobile sizes. It requires Python, Playwright and a Chromium browser installed locally. Run:

```bash
python tests/smoke_test.py
```

The test uses the installed Playwright Chromium by default, or a `CHROMIUM_PATH` environment variable if you have a system Chromium.
