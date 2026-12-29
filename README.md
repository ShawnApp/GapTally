# GapTally 1.0.0

Check a bank feed backfill before importing it. Compare the posted rows from **one bank account** with a CSV of that same account in your books. Review repeated values, timing differences and reversed signs. Export only manually selected gap candidates. Repeat with a fresh ledger export after the feed returns.

![GapTally home](home.jpg)

## Run

Open **GapTally.html** in a modern browser, even offline. No package installation, login, API keys or bank connection. On mobile, open the hosted app in a browser if your file viewer disables JavaScript.

1. Try the sample files, or choose/paste UTF-8 CSVs including headers. Export the same period, with extra days before and after. Omit pending items, totals, preambles and split allocations. Compare only one currency with at most two decimals.
2. Check each column mapping. Select DMY or MDY for non-year-first dates. Check the decimal mark and use Reverse signs only when necessary. Use a known purchase and deposit to verify the preview.
3. Set the optional backfill period. Posting tolerance of 0, 1, 3 or 7 days applies to overlap checks, including rows outside the backfill period.
4. Compare. Only **Gap** rows inside the backfill window are selectable. Verify each one against the originals, including pending or manually entered items. Review the selected net across all filters. Export selected creates a Date, Description, Amount CSV. Audit CSV records every bank decision and every unpaired book row, even when the view is filtered.
5. Save the audit before changing files. Check regional dates, signs and field mapping in your importer's preview, especially for credit cards. Use a backup and test a small batch. After import, use Edit files to replace the books export, keeping the original bank file in the same tab. The comparison reports how many rows from the latest draft match exactly. Do not import a file twice.

## Synthetic walkthrough

Run Try the sample files. Eight bank rows meet six book rows. Expect two unique matches, two gaps, three review rows, one sign concern and four unpaired book rows. Select bank records 3 and 7. Their combined net is −449.75. Compare your outputs with samples/draft.csv and samples/audit.csv. Replace Books with samples/after.csv and compare again. The two rows become exact matches. Review and sign concerns still require a decision.

![Selected rows](review.jpg)

## Rules and limits

- Amounts are integer cents. Individual amounts are capped at 1 billion. Comma, semicolon and tab separators, quoted fields, BOM, parentheses negatives and separate nonnegative outgoing/incoming columns are supported. Limit each file to 4 MB, 150 columns and 20,000 posted rows. No PDFs, OFX or direct vendor APIs.
- A pair matches only if the same calendar date, signed amount and normalized description occur exactly once on each side. Descriptions use trimmed, collapsed whitespace, Unicode NFC and lowercase. Other same-day repeated signed bank values require review. Near dates or different payees for the same value are held for review, as are opposite signs. Evidence is capped at four counterpart rows plus a count. Books counts unpaired ledger records, including possible counterparts. These counts do not represent distinct losses.
- Outside the window, changed amounts, combined deposits, fees and split payments can produce false gaps. Identical-looking real payments can match accidentally. Shared amounts may hide real gaps. No proof of completeness, check of running balances, account identity or currency. A bank register can omit pending feed items. Check those separately.
- Formula-like descriptions are prefixed with an apostrophe on export. This can change later exact matching. Review CSVs as text before opening them in spreadsheets. Blank and zero amounts or invalid rows stop comparison. Records refer to nonblank CSV records including the header, not physical line numbers.
- File contents stay in the current page. No application telemetry or network data submission. Hosting receives normal page requests. Keep downloads private. Reload to start over. No automatic corrections, accounting certification, tax or investment advice. Independent of any accounting vendor.

## Rebuild from the source folder

Extract GapTally-source.zip first. [Try online](https://gaptally.makhotanighalo.chatgpt.site)

Use Node 20+ with its built-in test runner. No install step or external packages. In the folder containing build.js run

    node build.js
    node --test tests/engine.test.js

The build inlines src/engine.js, src/ui.js, src/style.css and the two input samples into src/page.html. dist/index.html and dist/GapTally.html have identical bytes. The tests compare generated CSVs to saved browser downloads. See docs/TESTS.md for coverage and limitations. To report a problem to the maker, use fabricated rows and describe the expected outcome. Never post customer financial records.
