# Chapter 04 — MS Excel for Hospital Administration: Explained Answer Key

**Programme:** Hospital Computer Operator — Beginner to Job-Ready Training Programme  
**Chapter:** 04 of 12  
**Purpose:** Explanations for lesson knowledge checks, chapter assessment and practical competency tasks.  
**Data note:** All example values are fictional and aggregated. They are for training only.

## Lesson 04.01 — Knowledge check

1. **A workbook is the Excel file; a worksheet is one sheet inside it.** A single workbook can contain several worksheets.
2. **D6 means column D, row 6.** The column letter comes first, followed by the row number.
3. **A range is a group of cells.** For example, B2:D8 includes all cells in columns B through D and rows 2 through 8.
4. **The Formula bar** displays or allows editing of the active cell's contents or formula.
5. Descriptive sheet names make the workbook easier to navigate and reduce mistakes when other people review it.

## Lesson 04.02 — Knowledge check

1. One row normally represents one record or observation so that every field in that row describes the same item, event or reporting unit.
2. A number format changes how a value is displayed. It does not necessarily change the underlying value. A value can be displayed as a date, percentage or number, but the source still needs to be correct.
3. Merged cells inside a data table can interfere with sorting, filtering, selecting ranges and other analysis. Use one heading cell per column instead.
4. Ctrl + T commonly converts a selected range into an Excel table after the range and header choice are confirmed.
5. Similar rows may represent separate valid events. Verify the record key and approved source before deleting a duplicate.

## Lesson 04.03 — Knowledge check

1. An Excel formula normally begins with `=` so the application recognises it as a calculation rather than ordinary text.
2. `=15+5*2` returns **25** because multiplication is performed before addition: 5 × 2 = 10, then 15 + 10 = 25. Parentheses can change the order, so `=(15+5)*2` returns 40.
3. A relative reference adjusts when a formula is copied. For example, `=C2+D2` copied down becomes `=C3+D3`.
4. The dollar signs in `$B$1` lock both the column B and row 1 when the formula is copied.
5. A copied formula may have shifted into an incorrect range or may reference an unintended cell. Check several rows and compare the results with the intended rule.
6. Check whether the denominator is zero or blank, whether the formula references the correct cells, and whether the defined calculation is valid. Do not hide the error without investigating it.

## Lesson 04.04 — Knowledge check

1. **SUM** adds values in a range or list of arguments.
2. COUNT counts numeric cells; COUNTA counts all non-empty cells. For example, if A1:A3 contains `12`, `Desk` and a blank, COUNT returns 1 while COUNTA returns 2.
3. Daily percentages can have different denominators. The arithmetic average gives each daily percentage equal weight, while an overall rate calculated from combined counts weights each day according to its total. They answer different questions.
4. IF tests a condition and returns one value when true and another when false.
5. SUMIF adds values for rows meeting a condition; COUNTIF counts cells or rows meeting a condition.
6. Criteria text must match the source labels. Inconsistent spelling or extra spaces may prevent a row from matching and produce an incomplete total.

## Lesson 04.05 — Knowledge check

1. Sorting changes the order of records according to selected values, such as date or department.
2. A filter normally hides rows that do not meet the selected conditions. It does not normally delete them.
3. All fields in a record belong together. Sorting only one column can move values away from their corresponding records and corrupt the table.
4. Data validation guides or restricts entries, for example by offering a list of approved category labels.
5. Conditional formatting only changes appearance when a rule is met. It does not correct a value, confirm its source or make an approval decision.
6. Similar-looking records may be legitimate. Check the record key, date, category and source before deleting a row.

## Lesson 04.06 — Knowledge check

1. Decide what question the report should answer and which source fields and reporting period are relevant.
2. A column chart is commonly useful for comparing values across categories.
3. A line chart is commonly useful for showing change over time when dates are correctly stored and ordered.
4. The source table allows the reviewer to inspect and verify the values represented by a chart.
5. A chart shows a pattern or difference but does not identify the cause. Other factors may explain the change.

## Lesson 04.07 — Knowledge check

1. Print Preview shows page breaks, missing columns, scaling, margins and readability before the document is printed.
2. Compare the source and formula ranges, investigate the discrepancy, and report it to the responsible person. Do not change a source value just to force the totals to agree.
3. No. Worksheet protection may reduce accidental editing, but it does not replace approved access control, secure storage or permission management.
4. Export may produce cut-off columns, blank pages or unreadable scaling. Open and inspect the PDF to verify the actual output.
5. Do not interpret or change the clinical value. Refer it to the authorised clinical professional or designated correction process.

## Chapter assessment — Part A: Multiple-choice answers

| No. | Answer | Explanation |
|---:|:---:|---|
| 1 | B | A workbook is the Excel file and may contain several worksheets. |
| 2 | A | C7 identifies column C and row 7. |
| 3 | C | Excel formulas normally begin with the equals sign. |
| 4 | B | SUM adds the numeric values in the selected range. |
| 5 | C | AVERAGE calculates the arithmetic mean. |
| 6 | B | COUNT counts numeric cells; COUNTA counts non-empty cells. |
| 7 | D | `$B$2` fixes both the column and row. |
| 8 | B | IF checks the comparison and returns one of the two text values. |
| 9 | B | SUMIF adds values for matching rows. |
| 10 | B | The whole table must be sorted so related fields remain with their record. |
| 11 | B | A filter normally hides non-matching rows rather than deleting them. |
| 12 | A | Data validation supports controlled or guided entry. It does not prove a source is true or encrypt data. |
| 13 | A | Column charts are commonly used to compare categories. |
| 14 | C | `#DIV/0!` commonly means the denominator is zero or blank. |
| 15 | B | The exported PDF must be opened and checked, and the approved sharing process must be followed. |

## Chapter assessment — Part B: True or false

1. **True.** A workbook can contain multiple worksheets.
2. **True.** A cell reference uses the column label followed by the row number.
3. **True.** A valid formula recalculates when referenced values change.
4. **False.** Relative references normally adjust when copied; absolute references are fixed with dollar signs.
5. **True.** COUNTA counts cells that are not empty.
6. **True.** Sorting one column independently can break the relationship between fields in a row.
7. **True.** A filter normally hides rows that do not meet the criteria.
8. **False.** Conditional formatting highlights a value; it does not correct it.
9. **True.** A chart must be checked against its underlying values and source.
10. **False.** Practice workbooks must use synthetic information, not real patient information.

## Chapter assessment — Part C: Short-answer guidance

**1. Explain workbook, worksheet, cell and range.**  
A workbook is the Excel file. A worksheet is one sheet inside the file. A cell is one box at the intersection of a row and column. A range is a selected group of cells, such as A1:C5.

**2. Explain COUNT and COUNTA.**  
COUNT returns the number of numeric cells in a range. COUNTA returns the number of non-empty cells. If a range contains `25`, `General OPD` and a blank, COUNT returns 1 and COUNTA returns 2.

**3. Explain relative and absolute references.**  
A relative reference such as C2 changes when the formula is copied to another row or column. An absolute reference such as `$C$2` locks both the column and row, so it remains fixed when copied.

**4. Describe how to sort a multi-column table safely.**  
Click inside the full table, choose the sort field and direction, confirm that the complete table is selected or expanded, then inspect the rows and confirm that each record's values remain together.

**5. Explain average percentages versus an overall percentage.**  
A daily percentage may be based on a different number of events each day. A simple average weights each day equally. An overall percentage calculated from combined totals uses the combined numerator and denominator. The two values can differ and answer different questions.

**6. Give three checks before PDF export.**  
Any three of: source and reporting period; formula ranges; filters and hidden rows; totals compared with source; correct chart labels and units; print area; page orientation; scaling; page breaks; approval and destination.

**7. Explain why workbook passwords and hidden sheets are not enough.**  
A password or hidden sheet does not establish an authorised recipient, secure storage location, correct permissions or approved retention. Facility access controls and procedures still apply.

**8. What should you do when a total does not match the approved source?**  
Stop before distribution, inspect the formula and source range, check filters, hidden rows, duplicates and labels, and refer the discrepancy to the designated reviewer. Do not alter a source value to make the report look correct.

## Chapter assessment — Part D: Practical computer tasks

1. **Workbook organisation:** Create and save a workbook with a meaningful name, two descriptive worksheet names and a small synthetic office-supplies table.
2. **Formatting:** Use a header row, suitable date/number formats, readable widths, a table and a frozen heading row.
3. **Formula and IF:** For example, `=C2+D2-E2` calculates closing stock when C is opening stock, D received and E issued. `=IF(F2<=G2,"Reorder review","Sufficient")` flags the defined condition.
4. **Functions:** Use functions on a numeric range, then explain what each result measures. Check that the selected range is correct.
5. **Sort and filter:** Sort the full table; do not separate one field from its related row. Apply a filter and then clear it.
6. **Chart and PDF:** Prepare a summary, create a column chart with a title, set print layout, export and inspect the PDF.

The instructor should check correctness, not merely whether a formula appears in the cell. The learner should be able to explain each formula and show that its range matches the task.

## Chapter assessment — Part E: Workplace scenario

A strong answer should include the following steps:

1. Keep the original source unchanged.
2. Confirm the reporting period and the approved source report.
3. Investigate the two spellings and verify whether they represent the same department or distinct categories.
4. Do not combine or rename records without checking the approved source or receiving authorised confirmation.
5. Inspect the formula ranges, filters, hidden rows and any duplicated data.
6. Record or report the discrepancy through the designated supervisor or review process.
7. Do not change a value solely to make totals match.
8. Do not send the workbook to a personal email account.
9. Store and share the working file only through an approved location and with authorised recipients.
10. Prepare a corrected version only after the source or category correction has been authorised, then label and submit it for review.

An operator's responsibility is to identify, check and report the discrepancy. The operator should not invent a correction or bypass the facility's information-handling process.

## Practical assessment marking guidance

| Competency | Marks | Evidence |
|---|---:|---|
| Workbook creation, saving and worksheet organisation | 5 | Meaningful file name, correct save location and descriptive sheet names |
| Data entry, structure and formatting | 5 | Clear headings, consistent data types, readable widths and formats |
| Formula writing and correct cell references | 8 | Correct arithmetic formula, references and copied formulas |
| Correct use of common functions | 8 | Correct SUM, AVERAGE, COUNT, COUNTA, MIN, MAX and conditional function use |
| Table creation, sort, filter and data-quality checks | 5 | Complete-row sorting, correct filter use and cleared filters |
| Summary table and chart | 4 | Accurate category totals, suitable chart and readable labels |
| Print/PDF preparation and output inspection | 3 | Readable print layout and checked PDF |
| **Total** | **38** | |

Critical safety item: the learner must use fictional data, keep original data intact and avoid unauthorised sharing. Any violation requires reassessment of that safety component.

## Practice workbook — reference results

The companion workbook uses 18 fictional aggregate department/day rows. The following department totals are calculated from that data:

| Department | Appointments booked | Walk-ins | Appointments attended | Total visits |
|---|---:|---:|---:|---:|
| General OPD | 271 | 119 | 228 | 347 |
| Dental OPD | 108 | 36 | 90 | 126 |
| Eye OPD | 135 | 55 | 117 | 172 |
| **All departments** | **514** | **210** | **435** | **645** |

Additional formula checks:

- Average of the 18 daily attendance percentages in the sample log: approximately **84.6338%**.
- Overall appointment attendance rate using total attended ÷ total booked: 435 ÷ 514 ≈ **84.6304%**. Both display as **84.63%** when rounded to two decimal places, but the unrounded values are different. In another dataset, the difference can be larger because a simple average gives each row equal weight, while the combined rate uses the totals.
- Highest appointments-booked count in any one row: **50**.
- For the office-supplies sample, closing stock equals opening stock + received − issued. The eight sample closing quantities are **11, 5, 8, 13, 5, 4, 13 and 4**.

**End of Chapter 04 answer key.**