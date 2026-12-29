# GapTally 1.0.0 · verification

2026-12-29 · Linux, Node v24.24.0 and cloud Chrome. Synthetic data only.

| Case | Observed outcome |
| --- | --- |
| Browser sample through real entry page | 8 bank rows, 6 books, 2 Gap, 3 Review, 1 Sign, 2 Matched, 4 Books. Export initially disabled. |
| Filter Gap, tick records 3 and 7, export both files | 2 selected, net −449.75. Downloaded draft has 2 data rows and audit has 12. Both downloads are in samples. |
| Edit files, paste the 8-row after fixture in Books and rerun | 2 of 2 now matched, 0 eligible, 4 matched, draft disabled. |
| Narrow iframe | 390px home, 375px available in results with scrollbar. Body width equals scroll width. Keyboard activated sample. No physical phone tested. |
| Node regression | 17 tests cover parsing, precision, date validation, direction, repeats, date range, eligibility, spreadsheet escaping, byte comparison, reruns and stress. |
| Stress | 20,000 identical rows on each side, 40,000 report records, no rows eligible. Evaluates engine on Node, not mobile speed. |

The file picker test was interrupted at a cloud permission prompt. File selection remains unverified. Paste and built-in sample actions were exercised. Browser tests used the local static preview. No live bank, third-party accounting import, customer records, paid transactions or end-user trials. Downloaded source has no package dependencies. Opening from a device file viewer depends on JavaScript support.
