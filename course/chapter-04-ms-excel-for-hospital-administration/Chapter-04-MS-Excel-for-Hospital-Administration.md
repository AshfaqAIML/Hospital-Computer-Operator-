# Chapter 04 — MS Excel for Hospital Administration

**Programme:** Hospital Computer Operator — Beginner to Job-Ready Training Programme  
**Chapter:** 04 of 12  
**Estimated duration:** 14 hours  
**Level:** Beginner to workplace-ready  
**Prerequisite:** Chapter 02 — Computer Fundamentals and Operating System Skills; Chapter 03 — MS Word is recommended  
**Separate answer key:** [Open the explained answer key](../answer-keys/Chapter-04-MS-Excel-for-Hospital-Administration-Answer-Key.md)  

> **Learning focus:** Create and maintain structured spreadsheets, enter and check data, use formulas and common functions, sort and filter records, prepare simple summaries and charts, and produce readable administrative reports.

![An Excel workbook can contain several related worksheets](../../assets/images/excel-workbook-structure.svg)

## Chapter introduction

Microsoft Excel is a spreadsheet application. A spreadsheet organises information in rows and columns and allows a user to calculate, compare, sort, filter, summarise and present data. Hospital administration teams may use spreadsheets for approved non-clinical tasks such as office-supply tracking, staff-training attendance summaries, equipment-maintenance schedules, meeting action lists, administrative activity counts and other operational reports.

An Excel workbook is the file. Inside it are worksheets. Each worksheet contains a grid made of rows, columns and cells. A cell can contain text, a number, a date, or a formula. Formulas allow a result to be calculated again when the source values change.

A spreadsheet can save time, but it can also spread an error quickly. A wrong formula, inconsistent department name, incorrect date, hidden row or accidental sort can produce a misleading report. The operator must therefore understand the structure of the data, check the source, test calculations and follow the facility's authorisation process.

This chapter teaches Excel through fictional and aggregated training information. The sample workbook supplied with the chapter contains only fabricated counts and office-supply examples. It does not contain patient names, contact details, hospital numbers, diagnoses, test results or real transactions.

## Why this chapter matters for employment

A hospital computer operator may be asked to prepare a daily administrative summary, update a stock sheet for stationery, count training attendance, list pending maintenance requests or prepare a departmental report from an approved source. Employers may expect the operator to enter information accurately, use a formula rather than calculate every row manually, organise a table, filter information, create a simple chart and print or export a clean report.

The purpose is not to make every operator an advanced analyst. The immediate goal is to use common spreadsheet features reliably, explain what a formula does, recognise an incorrect result and know when the task belongs in the hospital's approved information system rather than in a separate workbook.

## Important scope and safety boundary

**Use Excel only for work that the hospital has authorised.** The examples in this chapter are training exercises, not official hospital forms or mandatory reporting formats.

- Use synthetic information in personal practice and public learning files.
- Do not enter real patient names, phone numbers, addresses, hospital identifiers, diagnoses, prescriptions, laboratory findings, radiology findings or other identifiable or sensitive health information into the practice workbook.
- Do not create a parallel patient register, clinical record, medication chart, diagnostic-result register or billing ledger in a personal spreadsheet.
- A workbook is not automatically an approved medical-record or HMIS system. Use the system and permissions designated by the facility.
- Do not change a clinical value, official financial entry, approved report or source record to make a spreadsheet appear correct. Escalate a discrepancy to the responsible person.
- Do not send a workbook to a personal email account, public file-sharing site or unauthorised recipient.
- A password or hidden worksheet does not make an unauthorised spreadsheet safe for patient information.

A computer operator prepares and checks assigned administrative information. The operator does not interpret clinical findings, decide treatment, approve a clinical report, authorise expenditure or change official records without permission.

## Prerequisites

Before starting, learners should be able to:

- use a keyboard and mouse and open a Windows application;
- create folders and save files with meaningful names;
- open, save and close a document;
- identify common file types and locate a saved file;
- perform basic addition, subtraction, multiplication and division;
- understand that dates, numbers and text are different types of information.

Review Chapter 02 if file management is unfamiliar. Chapter 03 explains when Word is more suitable than a spreadsheet for a long notice or formal letter.

## Learning objectives

After completing this chapter, learners should be able to:

1. Explain the purpose of Microsoft Excel and distinguish a workbook from a worksheet.
2. Identify rows, columns, cells, ranges, the formula bar, the Name Box, sheet tabs and the Ribbon.
3. Create, save, rename, open and organise an Excel workbook.
4. Enter text, numbers and dates in a consistent format.
5. Format a data range as a readable table with clear headings.
6. Use arithmetic operators and write simple formulas.
7. Distinguish relative, absolute and mixed cell references.
8. Use SUM, AVERAGE, COUNT, COUNTA, MIN, MAX, IF, SUMIF and COUNTIF for simple administrative calculations.
9. Sort and filter a table without separating related values from their rows.
10. Use data validation and conditional formatting as supporting data-quality tools.
11. Prepare a simple summary and select an appropriate chart.
12. Check common spreadsheet errors and verify totals against source information.
13. Set print areas, page orientation, scaling and headings, then inspect a PDF or printed report.
14. Follow approved procedures for access, storage, sharing and correction of administrative data.
15. Recognise when information must remain in an authorised HMIS or other controlled system.

## Software and training environment

Use Microsoft Excel desktop where available. Microsoft Excel for the web and other spreadsheet applications may have different menus or may not support every feature in exactly the same way. LibreOffice Calc can be used for many basic exercises, but menu names and some functions may differ. Follow the version installed by the training centre or facility.

Excel uses formula names such as `SUM` and `AVERAGE`. In most English-language installations, a comma separates function arguments. Some regional settings use a semicolon instead. When a formula copied from a lesson is rejected, check the list separator and decimal settings configured on the training computer.

Create a practice folder such as:

```text
Hospital-Computer-Training/
└── Chapter-04-Excel/
    ├── Source-Workbook/
    ├── Working-Copies/
    ├── Reports/
    └── Practice-Notes/
```

Open the supplied workbook from the chapter folder. Keep an untouched copy as the original practice file. Complete exercises in a duplicate or a clearly named working copy.

---

# Lesson 04.01 — Understanding Excel and the Workbook Environment

**Estimated time:** 90 minutes  
**Focus:** Workbooks, worksheets, rows, columns, cells, ranges and the Excel interface

## What is Microsoft Excel?

Microsoft Excel is a spreadsheet application used to organise data in a grid and perform calculations. Each workbook can contain one or more worksheets. A worksheet can contain text, numbers, dates, formulas, tables, charts and other objects.

Examples of suitable spreadsheet tasks, when authorised, include:

- maintaining a list of office supplies and calculating closing stock;
- preparing an equipment-maintenance schedule;
- summarising the number of administrative requests received each day;
- recording staff training attendance using approved staff codes;
- comparing monthly totals from approved non-clinical source reports;
- preparing a chart from verified summary values.

Excel is not a replacement for every application. Word is usually better for a long notice or formal letter. An approved HMIS or electronic record system is usually the correct location for authorised patient and clinical records. A spreadsheet should be used only when the task, data and storage location are approved.

## Workbook, worksheet and cells

![A workbook contains related worksheets](../../assets/images/excel-workbook-structure.svg)

| Term | Meaning | Example |
|---|---|---|
| Workbook | The Excel file containing worksheets | `OPD-Training.xlsx` |
| Worksheet | One sheet inside the workbook | `Daily Log` |
| Row | A horizontal line of cells, identified by a number | Row 5 |
| Column | A vertical line of cells, identified by a letter | Column C |
| Cell | The box at the intersection of a row and column | C5 |
| Range | A selected group of cells | A2:D20 |
| Active cell | The currently selected cell | The cell with a visible selection border |
| Formula bar | The area that displays or allows editing of a cell's content | Shows `=SUM(C2:C10)` |
| Name Box | Shows the active cell address and can navigate to a range | Type `B2` to select B2 |

![A worksheet is a grid of rows, columns and cells](../../assets/images/excel-worksheet-cell-anatomy.svg)

A cell address combines the column letter and row number. For example:

- A1 means column A, row 1.
- C5 means column C, row 5.
- D12 means column D, row 12.
- B2:D8 means a rectangular range from B2 to D8.

A range includes every cell between its first and last addresses. The range B2:D4 includes nine cells: B2, C2, D2, B3, C3, D3, B4, C4 and D4.

## Common areas of the Excel window

| Area | Purpose |
|---|---|
| Title bar | Shows the workbook name and application information |
| Quick Access Toolbar | May contain Save, Undo and Redo shortcuts |
| Ribbon | Organises commands into tabs and groups |
| File tab | Provides actions such as New, Open, Save As, Print and Export |
| Name Box | Displays the active cell address or selected range |
| Formula bar | Displays or edits cell content and formulas |
| Worksheet grid | Main area for entering and working with data |
| Sheet tabs | Switch between worksheets and add or rename sheets |
| Status bar | Shows information such as selected-cell summaries and view controls |
| Scroll bars | Move around the worksheet |

Common Ribbon tabs include Home, Insert, Page Layout, Formulas, Data, Review and View. The exact arrangement can change with the software version, screen size and customisation.

## Create and save a workbook

1. Open Microsoft Excel from the Start menu or approved shortcut.
2. Choose **Blank workbook** or an authorised template.
3. Select **File → Save As**.
4. Select the approved practice folder.
5. Enter a meaningful name, such as `Chapter-04-Excel-Practice-Draft-01.xlsx`.
6. Confirm that the workbook type is Excel Workbook (`.xlsx`).
7. Select Save and confirm that the file name appears in the title bar.
8. Press **Ctrl + S** after important changes.

Do not use a file name such as `Final.xlsx` for every working copy. A clear name helps distinguish the original, a working draft and an approved report. Follow the facility's actual naming and version rules in a real workplace.

## Enter, rename and move between worksheets

At the bottom of a workbook, sheet tabs identify the worksheets. Common actions include:

- double-click a sheet tab to rename it;
- use the plus button to add a worksheet;
- right-click a tab to view commands such as Move or Copy, Rename and Delete;
- use the sheet navigation arrows when many tabs are present.

Use short, descriptive names such as `Daily Log`, `Summary` or `Supplies`. Avoid ambiguous names such as `Sheet2` or `New Final`. Before deleting or moving a worksheet, check whether another sheet contains formulas or charts that refer to it.

## Select cells and ranges

- Click a cell to select it.
- Drag across cells to select a range.
- Click a column letter to select a column.
- Click a row number to select a row.
- Enter an address in the Name Box to move directly to a cell or range.
- Hold Ctrl while selecting separate non-adjacent ranges when required.

## Worked example — create a simple office-supply sheet

Create a blank worksheet and enter the following headings in row 1:

| A1 | B1 | C1 | D1 |
|---|---|---|---|
| Item Code | Office Supply | Opening Stock | Received |

Enter two fictional example rows:

| Item Code | Office Supply | Opening Stock | Received |
|---|---|---:|---:|
| OS-101 | Printer paper | 10 | 4 |
| OS-102 | File folders | 8 | 3 |

Save the workbook. Notice that the item code is text, the description is text and the stock values are numbers. The format of a cell does not change the meaning of a value; it only changes how Excel displays it.

## Common mistakes

- Confusing the workbook file with one worksheet inside it.
- Typing headings in several rows and leaving the data table without a single header row.
- Saving the workbook in Downloads or on the desktop when a controlled folder is required.
- Deleting a sheet without checking references to it.
- Entering a number with an unnecessary space or apostrophe so that Excel treats it as text.

## Professional tips

- Save a new working copy before making major changes.
- Use one clear header row for a data table.
- Give worksheets descriptive names.
- Keep related information together and avoid completely blank rows inside a data table.
- Do not merge cells inside a data table; merged headings can interfere with sorting and filtering.
- Never create a real patient workbook in a personal practice folder.

## Hands-on activity 04.01

Create a workbook called `Chapter-04-Practice-YourName.xlsx` using a fictional name or learner number, not real patient information. Rename the first worksheet `Supplies`, create a second sheet named `Notes`, enter the four headings shown in the worked example and save the workbook.

### Knowledge check

1. What is the difference between a workbook and a worksheet?
2. What does the cell address D6 identify?
3. What is a range?
4. Which area displays the content or formula of the active cell?
5. Why should a worksheet have a descriptive name?

---

# Lesson 04.02 — Entering, Formatting and Structuring Spreadsheet Data

**Estimated time:** 120 minutes  
**Focus:** Text, numbers, dates, data layout, number formats, tables and basic data quality

## Plan the table before entering information

A good spreadsheet begins with a good structure. Before typing, identify:

1. What question should the table answer?
2. What does one row represent?
3. What does each column represent?
4. Which columns are required?
5. What type of value belongs in each column?
6. Which source will be used to verify the information?

For example, a fictional daily OPD activity table might use one row for one department on one date. It may contain a date, department name, appointments booked, walk-ins, appointments attended, cancellations and no-shows. It does not need patient names or clinical details to teach spreadsheet formulas.

## Understand common data types

| Data type | Example | Notes |
|---|---|---|
| Text | `General OPD` | Used for descriptions, labels and codes |
| Number | `42` | Used for arithmetic and numeric functions |
| Date | `19-Dec-2026` | Should be a real date value, not merely text that looks like a date |
| Time | `09:30` | May be stored as a time value and displayed with a time format |
| Percentage | `84.6%` | Commonly stored as a decimal value such as 0.846 and displayed as a percentage |
| Formula | `=C2+D2` | Calculates a value from other cells |

A value may look correct and still have the wrong type. For example, the text `'42` is not the same as the number 42 for every calculation. A date typed in an ambiguous format can also be interpreted differently by different regional settings.

## Enter data accurately

1. Select the cell where the entry should begin.
2. Type the value.
3. Press Enter to move to the next cell in the normal direction.
4. Use Tab to move across a row.
5. Check the entry before continuing to the next record.
6. Compare the source and the final table rather than relying on memory.

For large tables, use a consistent method and check the first few rows before entering the rest. Do not use spaces to align columns. Use separate cells for separate fields.

## Build a clear data table

A structured table should generally have:

- one row of unique, meaningful headings;
- one record or observation per row;
- one field or variable per column;
- consistent formats for dates and numbers;
- no merged cells inside the data region;
- no blank rows or subtotal lines inserted in the middle of the records;
- no notes typed over data values;
- clear units in headings where relevant.

A heading such as `Duration (minutes)` is clearer than `Duration`. A heading such as `Issued (packs)` is better than simply `Issued` when quantities have a unit.

## Format cells without changing the underlying data

The Home tab commonly contains number-format commands. Useful number formats include:

| Format | When useful |
|---|---|
| General | Default format for many cells |
| Number | Counts or quantities that need a consistent decimal display |
| Date | Dates displayed in a consistent pattern |
| Time | Times such as appointment start times |
| Percentage | Rates and proportions |
| Currency | Financial information only when the user is authorised to prepare that report |
| Text | Codes or identifiers that must retain leading zeroes or exact characters |

Formatting affects display. It does not prove that the stored value is correct. For example, changing a cell to Percentage may display `0.85` as `85%`, but it does not prove that the numerator and denominator were selected correctly.

### Adjust columns and rows

- Double-click the boundary between column letters to AutoFit the column width.
- Drag the boundary to set a width manually.
- Use Wrap Text for longer headings.
- Set a suitable row height when text wraps.
- Keep table headings readable without making every column excessively wide.

## Format a range as an Excel table

In desktop Excel, a common method is:

1. Click inside the data range.
2. Select **Insert → Table** or press **Ctrl + T**.
3. Check the proposed range.
4. Confirm that **My table has headers** is selected when the first row contains headings.
5. Choose a readable table style.
6. Check the filter arrows shown in the headings.

An Excel table can make a dataset easier to filter and can expand when new rows are added directly below it. It also gives the table a name that can be used in formulas. Table features may differ in other spreadsheet applications.

![A spreadsheet is easier to analyse when records are structured consistently](../../assets/images/excel-sort-filter-table.svg)

## Data quality checks before calculating

Use a short checklist:

- Are all required headings present and understandable?
- Are department labels written consistently?
- Are dates stored in a consistent format?
- Are number fields actually numeric?
- Are required cells blank?
- Are there duplicate records that need investigation?
- Are any counts negative or impossible for the defined task?
- Does the total reconcile with the approved source?
- Has the reporting period been clearly identified?

Do not automatically delete a duplicate. Two similar rows may represent two legitimate activities. Verify the meaning and source before removing a record.

## Worked example — format the training OPD log

Open `Hospital-Excel-Practice-Workbook.xlsx` and select the `OPD_Daily_Log` worksheet. Inspect the headings and sample rows. The information is synthetic and aggregated.

1. Confirm that Date is a date field.
2. Set the Date column to a readable date format such as `dd-mmm-yyyy`.
3. Confirm that appointment and visit columns are numeric.
4. Format Attendance_Rate as a percentage with one decimal place.
5. Wrap the heading row if required.
6. Keep the header row visible while scrolling, using Freeze Top Row or the equivalent command.
7. Save a copy in the Working-Copies folder.

## Common mistakes

- Typing two different pieces of information in one cell, such as a date and a department name.
- Using different spellings for the same department, which can split a summary into separate categories.
- Typing totals inside the middle of the source table.
- Treating an identifier as a number and losing leading zeroes.
- Applying a percentage format to a whole number such as 85 rather than a decimal such as 0.85.
- Deleting blank-looking rows without checking whether a formula or note is present.

## Hands-on activity 04.02

In a copy of the supplied workbook, inspect `OPD_Daily_Log`. Format its date and percentage columns, adjust widths, freeze the header row and convert the data range into a table if it is not already one. Record three data-quality observations in the Exercises sheet.

### Knowledge check

1. Why should one row normally represent one record or observation?
2. What is the difference between a number format and the stored value?
3. Why should a data table avoid merged cells?
4. What does Ctrl + T commonly do in Excel?
5. Why should a possible duplicate be checked before deletion?

---

# Lesson 04.03 — Formulas, Arithmetic and Cell References

**Estimated time:** 150 minutes  
**Focus:** Formula syntax, arithmetic operators, order of operations, relative, absolute and mixed references

## What is a formula?

A formula is an instruction that tells Excel how to calculate a result. A formula normally begins with an equals sign (`=`). It may use numbers, cell references, operators and functions.

For example:

```excel
=C2+D2
```

This adds the values in C2 and D2. If C2 contains 12 and D2 contains 8, the formula returns 20. If either value changes, Excel can recalculate the result.

A formula is different from a manually typed answer. A manually typed total may become wrong when the source figures change. A formula can update automatically, provided that the formula and its source data are correct.

## Common arithmetic operators

| Operator | Meaning | Example | Result |
|---|---|---|---:|
| `+` | Addition | `=12+8` | 20 |
| `-` | Subtraction | `=12-8` | 4 |
| `*` | Multiplication | `=12*8` | 96 |
| `/` | Division | `=12/4` | 3 |
| `^` | Power | `=3^2` | 9 |
| `()` | Controls the order of calculation | `=(12+8)/4` | 5 |

Use parentheses when they make the intended calculation clearer. Excel follows mathematical calculation order, but a formula should be readable by another person who may review it later.

## Worked example — calculate total visits

In the sample OPD log:

- Column D contains Walk_Ins.
- Column E contains Appointments_Attended.
- Column H contains Total_Visits.

The first total can be calculated with:

```excel
=E2+D2
```

If 35 booked appointments were attended and there were 18 walk-ins, total visits in this training example are 53. The formula can then be copied down for other rows.

This example counts only the defined categories. Do not change the formula to include cancellations or no-shows, because those are not visits under this example's definition.

## Enter a formula step by step

1. Select the cell where the result should appear.
2. Type `=`.
3. Select the first source cell or type its address.
4. Enter the operator, such as `+` or `*`.
5. Select the next source cell.
6. Press Enter.
7. Select the result cell and inspect the formula bar.
8. Compare the result with a manual calculation for the first record.

To copy a formula down, select the cell containing the correct formula and use the fill handle, or copy and paste into the required range. Always inspect formulas in more than one row after copying.

## Understand cell references

When a formula is copied, cell references may adjust. This is useful in many tables, but not every reference should move.

### Relative reference

A relative reference changes according to the new position of the formula.

If E2 contains:

```excel
=C2+D2
```

copying it one row down normally changes it to:

```excel
=C3+D3
```

This behaviour is suitable when every row has its own source values.

### Absolute reference

An absolute reference uses dollar signs to keep both the column and row fixed.

For example:

```excel
=$B$1*C2
```

When copied down one row, it becomes:

```excel
=$B$1*C3
```

The reference to B1 remains fixed. This is useful when many rows use one common rate or threshold stored in a fixed cell. Only use a rate or threshold supplied and approved for the task; do not invent official hospital charges or policy values.

### Mixed reference

A mixed reference locks either the column or the row:

- `$B2` locks column B while allowing the row to change.
- `B$2` locks row 2 while allowing the column to change.

Mixed references are useful in some calculation grids, but beginners should first become confident with relative and absolute references.

![Compare relative, absolute and mixed references](../../assets/images/excel-formula-references.svg)

## Example — apply a fixed training factor

Assume cell B1 contains a fictional practice factor of 1.05. In C2, enter a base quantity of 20. To calculate the adjusted training value in D2, use:

```excel
=$B$1*C2
```

Copy the formula down to the next rows. The factor remains in B1 while the source quantity changes by row. This is a formula practice exercise only, not a hospital billing or tariff example.

## Use AutoSum carefully

AutoSum is a quick way to insert a SUM formula. Excel usually suggests a nearby range, but the suggested range must be checked. A total can be wrong if the range excludes the last row or includes a subtotal twice.

For example:

```excel
=SUM(C2:C19)
```

adds the values from C2 through C19. After creating a total, verify the first and last cells in the range and compare the result with an independent check.

## Common formula errors

| Error or symptom | Possible cause | First check |
|---|---|---|
| `#DIV/0!` | A formula divides by zero or an empty denominator | Check the denominator and the intended rule for blank values |
| `#VALUE!` | A formula uses a value of an unsuitable type | Check for text in a numeric field |
| `#REF!` | A formula refers to a cell or range that is no longer valid | Check whether rows, columns or sheets were deleted or moved |
| `#NAME?` | Excel does not recognise a function name or text reference | Check spelling, quotation marks and function availability |
| `####` | Column is too narrow or date/time display is unsuitable | Widen the column and check the value |
| A formula displays as text | Cell may be formatted as Text or the formula may start with an apostrophe | Check the cell format and formula entry |
| A total is unexpectedly low or high | Range may omit rows, include duplicates or use the wrong column | Inspect the formula range and source table |

Do not hide an error simply to make a sheet look tidy. Find and correct the cause, or clearly report that the value is unavailable pending review.

## Hands-on activity 04.03

In the `OPD_Daily_Log` sheet, inspect the formulas in Total_Visits and Attendance_Rate. Select at least three rows and confirm that the formulas use the correct row. In a separate blank practice area, create one relative-reference formula and one absolute-reference formula using a clearly labelled fictional value.

### Knowledge check

1. Why does a formula begin with an equals sign?
2. What is the result of `=15+5*2`? Why?
3. What is a relative reference?
4. What do the dollar signs do in `$B$1`?
5. Why should the formula be checked after copying it down?
6. What should you investigate when a formula returns `#DIV/0!`?

---

# Lesson 04.04 — Essential Excel Functions for Administrative Work

**Estimated time:** 150 minutes  
**Focus:** SUM, AVERAGE, COUNT, COUNTA, MIN, MAX, IF, SUMIF and COUNTIF

## What is a function?

A function is a built-in formula that performs a defined calculation. A function usually has a name followed by parentheses. The values or cell ranges inside the parentheses are called arguments.

For example:

```excel
=SUM(C2:C10)
```

SUM adds the numeric values in the range C2:C10. It is shorter and easier to review than a long formula that manually adds each cell.

![Common Excel functions and their purposes](../../assets/images/excel-common-functions.svg)

## SUM — add a range of values

Syntax:

```excel
=SUM(number1, [number2], ...)
```

Example:

```excel
=SUM(C2:C19)
```

This calculates the total of the numeric values in C2 through C19. It is useful for adding counts or quantities from an approved administrative table.

**Check:** Confirm that the selected range contains only the intended data rows. If a subtotal is already included inside the range, adding the subtotal again can inflate the result.

## AVERAGE — calculate the arithmetic mean

Syntax:

```excel
=AVERAGE(number1, [number2], ...)
```

Example:

```excel
=AVERAGE(I2:I19)
```

This calculates the arithmetic mean of the numeric percentages in I2:I19. Blank cells are normally ignored, while a zero is included as a numeric value.

Averages need careful interpretation. The average of daily percentages is not necessarily the same as the overall percentage calculated from total counts. For an overall attendance rate in the sample, use total appointments attended divided by total appointments booked. Do not use an average of percentages when the question requires a combined rate.

## COUNT and COUNTA — count different things

`COUNT` counts numeric cells:

```excel
=COUNT(C2:C19)
```

`COUNTA` counts non-empty cells:

```excel
=COUNTA(B2:B19)
```

If a range contains numbers, text, blanks and dates, COUNT and COUNTA may return different results. A date stored as a real Excel date is a numeric serial value and can be counted by COUNT.

## MIN and MAX — find the smallest or largest value

```excel
=MIN(C2:C19)
=MAX(C2:C19)
```

MIN returns the smallest numeric value. MAX returns the largest numeric value. These functions can help identify low or high activity counts for further review. An unusually high or low value is a prompt to check the source, not proof that the entry is wrong.

## IF — return a result based on a condition

IF tests a condition and returns one result when the condition is true and another when it is false.

Syntax:

```excel
=IF(logical_test, value_if_true, value_if_false)
```

Example from the supply tracker:

```excel
=IF(F2<=G2,"Reorder review","Sufficient")
```

If the closing stock in F2 is less than or equal to the minimum level in G2, the cell displays `Reorder review`. Otherwise, it displays `Sufficient`.

This flag is a reminder for an authorised person to review the supply level. It does not itself approve a purchase or place an order.

## SUMIF — add values that meet one condition

Syntax:

```excel
=SUMIF(range, criteria, [sum_range])
```

Example:

```excel
=SUMIF(B2:B19,"General OPD",C2:C19)
```

This adds the values in C2:C19 only for rows where the matching department in B2:B19 is `General OPD`.

The criteria text must match the data. Extra spaces, inconsistent spelling or different department names can produce a smaller total than expected.

## COUNTIF — count cells that meet one condition

Syntax:

```excel
=COUNTIF(range, criteria)
```

Example:

```excel
=COUNTIF(B2:B19,"Dental OPD")
```

This counts how many cells in B2:B19 match `Dental OPD`. It does not add the appointment values; it counts matching rows.

## Summary functions compared

| Function | Question answered | Example |
|---|---|---|
| SUM | What is the total? | `=SUM(C2:C19)` |
| AVERAGE | What is the mean? | `=AVERAGE(C2:C19)` |
| COUNT | How many numeric cells are present? | `=COUNT(C2:C19)` |
| COUNTA | How many cells are not empty? | `=COUNTA(B2:B19)` |
| MIN | What is the smallest numeric value? | `=MIN(C2:C19)` |
| MAX | What is the largest numeric value? | `=MAX(C2:C19)` |
| IF | Which result should display for a condition? | `=IF(F2<=G2,"Review","Sufficient")` |
| SUMIF | What is the total for one matching category? | `=SUMIF(B2:B19,"General OPD",C2:C19)` |
| COUNTIF | How many rows match one category? | `=COUNTIF(B2:B19,"General OPD")` |

## Worked example — calculate the department summary

Open the `OPD_Summary` worksheet in the practice workbook. It shows a separate summary for General OPD, Dental OPD and Eye OPD.

The summary formulas use SUMIF to add the values for one department. For example, the total booked appointments for General OPD is calculated from the source table using:

```excel
=SUMIF(OPD_Daily_Log!$B$2:$B$19,A4,OPD_Daily_Log!$C$2:$C$19)
```

The formula means:

- look in the department range B2:B19 on the OPD_Daily_Log sheet;
- find rows that match the department name in A4;
- add the corresponding values from C2:C19.

The summary workbook calculates the following fictional totals:

| Department | Appointments booked | Walk-ins | Appointments attended | Total visits |
|---|---:|---:|---:|---:|
| General OPD | 271 | 119 | 228 | 347 |
| Dental OPD | 108 | 36 | 90 | 126 |
| Eye OPD | 135 | 55 | 117 | 172 |

These are teaching figures only. They are not hospital performance benchmarks or real patient counts.

### Check the meaning of a percentage

For General OPD, the attendance rate in this example is:

```excel
=228/271
```

The result is approximately 84.1%. The denominator is booked appointments, and the numerator is appointments attended. Walk-ins are not part of that particular rate. Always name a metric clearly and state its denominator. A different formula would be needed for a different operational question.

## Common mistakes

- Using COUNT when the task asks for the number of non-empty text entries.
- Using AVERAGE when the task asks for a combined rate.
- Selecting a range that misses the first or last row.
- Using SUMIF with an incorrect criteria range or sum range.
- Treating a zero as the same as a blank cell.
- Creating a conditional label such as `Sufficient` without checking whether the threshold was actually authorised.

## Hands-on activity 04.04

Use the `OPD_Summary` worksheet. Identify the formula for the General OPD total. Use the Formula bar to inspect the SUMIF arguments. In a blank practice area, calculate one SUM, one AVERAGE, one COUNT, one COUNTA, one MIN and one MAX value from the sample log. Write one sentence explaining what each result means.

### Knowledge check

1. Which function adds a range?
2. What is the difference between COUNT and COUNTA?
3. Why can the average of percentages differ from an overall rate?
4. What does the IF function do?
5. What is the difference between SUMIF and COUNTIF?
6. Why must criteria text be consistent?

---

# Lesson 04.05 — Tables, Sorting, Filtering, Validation and Conditional Formatting

**Estimated time:** 120 minutes  
**Focus:** Organising data, finding records, checking entries and drawing attention to exceptions

## Use an Excel table

A table keeps related records together and provides tools such as filter arrows, structured headings and automatic range expansion in many common workflows. It is generally easier to manage than a loose block of unrelated cells.

To create a table:

1. Click inside the data range.
2. Select **Insert → Table** or press Ctrl + T.
3. Confirm the proposed cell range.
4. Check the header option.
5. Apply a simple, readable table style.
6. Give the table a meaningful name when required.

Avoid merged cells, blank separator rows and manual subtotals inside the table. Keep explanatory notes outside the data region.

## Sort a table

Sorting changes the order of records according to a selected field. For example, a supply list can be sorted by item name or a maintenance list can be sorted by due date.

A safe sorting process is:

1. Click inside the complete table.
2. Select the column and sort direction.
3. If Excel asks, confirm that the whole table should be expanded or selected.
4. Check that each row's values remain together.
5. Compare the row count before and after sorting.

**Never sort only one column of a multi-column record table.** Doing so can separate a value from the rest of its row and corrupt the relationship between fields.

## Filter a table

A filter temporarily displays only rows that meet selected conditions. For example, you may filter the training log to show `General OPD` only.

1. Select the filter arrow in the Department heading.
2. Clear Select All if needed.
3. Select General OPD.
4. Apply the filter.
5. Check which records remain visible.
6. Clear the filter before making a full-table summary or sharing the workbook, unless the report is intentionally filtered and clearly labelled.

A filter hides non-matching rows from view; it does not delete them. Always check filter indicators when totals appear unexpectedly low.

![Sorting and filtering operate on complete rows in a structured table](../../assets/images/excel-sort-filter-table.svg)

## Data validation

Data validation can guide the user by restricting or prompting certain entries. It can be used to create a dropdown list of approved category names, set a number range or provide an input message.

Example: a training sheet may offer the categories `General OPD`, `Dental OPD` and `Eye OPD` in a dropdown list. This reduces spelling variations.

Important limitations:

- validation can be bypassed or removed;
- pasted data may not always behave as expected;
- validation does not verify that the source information is true;
- validation is not an access-control or privacy mechanism.

Use it to support consistency, not as a substitute for checking the source or following approved procedures.

## Conditional formatting

Conditional formatting changes a cell's appearance when a rule is met. For example, a stock sheet can highlight office supplies whose closing quantity is at or below a defined minimum level.

A typical workflow is:

1. Select the numeric range.
2. Choose **Home → Conditional Formatting**.
3. Choose a suitable rule, such as Less Than or Equal To.
4. Enter the authorised threshold.
5. Choose a clear, readable format.
6. Test one value above and one value below the threshold.

![Validation and conditional formatting support better data entry and review](../../assets/images/excel-validation-conditional-formatting.svg)

Conditional formatting does not fix a wrong value. A red fill is only a signal that a rule has been triggered. A human must verify the record and decide what action is authorised.

## Remove duplicates carefully

Excel may offer a Remove Duplicates command. Before using it:

- make a working copy;
- identify what makes a record unique;
- compare the suspected duplicate with the approved source;
- confirm with the responsible person if the meaning is uncertain;
- document the correction according to the approved workflow.

Two rows with the same date and department may be duplicates in one table, but may be valid if they represent different shifts or categories. Do not remove records merely because two rows look similar.

## Common mistakes

- Sorting only one column rather than the entire table.
- Forgetting that a filter is still active.
- Treating a dropdown as proof that the chosen entry is correct.
- Using bright conditional formats that make a report difficult to read.
- Deleting duplicate-looking rows without understanding the record key.
- Applying a filter and then copying only the visible rows without realising some information is hidden.

## Hands-on activity 04.05

In the practice workbook:

1. Filter the OPD log to show General OPD.
2. Clear the filter and sort the complete table by Date.
3. Filter the supply tracker to show rows marked `Reorder review` if any are present, and explain what an empty result means.
4. Add a dropdown for a practice category in a blank area.
5. Create conditional formatting for one fictional numeric threshold.

### Knowledge check

1. What does sorting change?
2. What does a filter do to rows that do not match?
3. Why must a complete table be selected when sorting?
4. What is the purpose of data validation?
5. Why is conditional formatting not a replacement for checking data?
6. Why should duplicate rows be investigated before deletion?

---

# Lesson 04.06 — Summaries, Charts and Simple Administrative Reports

**Estimated time:** 90 minutes  
**Focus:** Asking a reporting question, summarising verified information and selecting a suitable chart

## Start with a clear reporting question

A useful report answers a specific question. Examples include:

- How many appointments were booked in the selected training period?
- How many total visits were recorded by each department in the synthetic practice table?
- Which office-supply items are at or below their minimum level?
- How many equipment-maintenance requests are still open in an approved summary?

The reporting question determines which source fields, calculations and chart type are appropriate. Do not create a chart first and then try to find a meaning for it.

## Build a summary table

A summary table usually contains a small number of categories and calculated totals. It should include:

- a clear title;
- the reporting period;
- the category or department names;
- the calculated values;
- units or definitions where needed;
- the source or preparation note required by the facility.

The practice workbook uses SUMIF to summarise appointments booked, walk-ins and attended appointments by department. It also calculates total visits and a clearly defined attendance rate. The table is useful because it turns many daily rows into a small comparison.

## Select a suitable chart

| Chart type | Good use | Caution |
|---|---|---|
| Column chart | Compare values across a small number of categories | Use a clear category axis and value axis |
| Bar chart | Compare categories when labels are long | Keep category order meaningful |
| Line chart | Show a value changing over time | Use dates in correct chronological order |
| Pie chart | Show parts of one whole with a small number of categories | Avoid many slices; the total should represent one whole |
| Scatter chart | Explore the relationship between two numeric variables | Requires two meaningful numeric measures |

For a beginner hospital-admin report, a column chart comparing aggregate totals by department is often easier to read than a complicated chart. A line chart may be appropriate for a time series if dates are correctly stored and ordered.

![A clean table can be summarised and then visualised](../../assets/images/excel-summary-chart-workflow.svg)

## Create a column chart

1. Select the summary categories and the numeric values to compare.
2. Select **Insert → Recommended Charts** or the Column Chart option.
3. Choose a simple column chart.
4. Add a descriptive title.
5. Confirm that categories appear on the horizontal axis.
6. Confirm that the vertical axis shows the intended quantity.
7. Add data labels only when they improve readability.
8. Check that the chart uses the same reporting period as the summary table.
9. Compare each bar with the underlying summary value.

A chart should not hide the source table. Keep the supporting values available so another person can verify the visual.

## Interpret a chart responsibly

A chart can show a difference, but it does not automatically explain why the difference occurred. A chart of daily counts does not prove that a particular policy caused a change. A chart of attendance rates needs a defined denominator. A chart that uses different reporting periods for different departments is misleading.

Before sharing, check:

- the title and reporting period;
- the category labels;
- the units and scale;
- the source data;
- whether filters are active;
- whether zero and blank values have been treated correctly;
- whether the chart is appropriate for the question.

## Print and present a report

A report can be shared as an Excel workbook or exported to PDF according to the facility's instructions. The source workbook should remain intact when a PDF is created. A PDF is a convenient fixed-layout output, but it does not replace the editable workbook or the original authorised system.

## Hands-on activity 04.06

Open `OPD_Summary`. Create or inspect the column chart that compares appointments booked by department. Check the title, category labels and plotted values. Write one careful sentence describing the comparison without inventing a cause or a performance target.

### Knowledge check

1. What should be decided before creating a chart?
2. Which chart is commonly useful for comparing categories?
3. Which chart is commonly useful for showing change over time?
4. Why should the source table remain available?
5. Why does a chart not prove the cause of a difference?

---

# Lesson 04.07 — Formula Checking, Printing, PDF Export and Safe Workbook Handling

**Estimated time:** 120 minutes  
**Focus:** Formula verification, error checking, page layout, print preview, storage and sharing controls

## Verify the workbook before reporting

A correct-looking result is not always a correct result. Review the source and formula range before relying on a spreadsheet.

Use this verification sequence:

1. Confirm the reporting period.
2. Confirm that the source data is approved for this task.
3. Check that all required rows and columns are present.
4. Check for blanks, unexpected duplicates and inconsistent labels.
5. Inspect formula ranges and copied formulas.
6. Compare key totals with the source or an independent calculation.
7. Check whether filters or hidden rows are affecting what is visible.
8. Confirm that the summary and chart use the same period and definitions.
9. Save the working file with the correct version name.
10. Ask the designated reviewer to check or approve the report where required.

## Useful methods for reviewing formulas

- Select a formula cell and read the formula bar.
- Double-click or use F2 to inspect the formula in the cell.
- Use Show Formulas where available to see formulas instead of calculated values.
- Check precedent cells or formula auditing commands where available.
- Test a formula in a small copy of the data before applying it to the full table.
- Compare totals using an independent manual or approved-system check.

Do not replace a formula error with zero unless zero is the genuine result and the rule supports it. Do not use an IFERROR wrapper merely to hide a formula problem.

## Prepare a worksheet for printing

A wide worksheet may not fit neatly on a printed page. Use Page Layout and Print Preview to control the output.

1. Select the worksheet or the required report range.
2. Set the paper size used by the facility, commonly A4 in many Indian office settings.
3. Select Portrait or Landscape based on the table width.
4. Choose suitable margins.
5. Set a print area if only part of the sheet should be printed.
6. Use scaling cautiously. Fit to one page wide may help, but fitting a very large table to one page can make the text too small to read.
7. Repeat the heading row on each page when supported and useful.
8. Add a clear title, reporting period and page numbers if required by the approved report template.
9. Check page breaks and every page in Print Preview.
10. Confirm the selected printer or PDF destination before output.

![Review, page layout, preview and output form one safe reporting workflow](../../assets/images/excel-print-share-workflow.svg)

## Export a spreadsheet report to PDF

1. Save the workbook first.
2. Select the correct worksheet or report area.
3. Open File → Export or Save As and choose PDF, depending on the Excel version.
4. Select the correct output scope, such as the active sheet or selected range.
5. Open the PDF after export.
6. Check every page for missing columns, cut-off text, blank pages, tiny print, repeated headings and correct totals.
7. Save the PDF in the approved folder using a meaningful name.

Exporting a PDF does not remove the need to check the result. A PDF can preserve an error as easily as it can preserve a correct table.

## Save, version and protect the workbook

Follow the facility's approved rules for:

- who may view or edit the workbook;
- where the workbook should be stored;
- whether a shared folder or approved document system is required;
- how versions and corrections are recorded;
- who reviews and approves a report;
- whether an exported copy may be emailed or printed;
- retention and disposal of old copies.

Use worksheet protection only as a way to reduce accidental editing where appropriate. It is not a substitute for access control, secure storage or permission management. Hidden rows, hidden sheets and workbook passwords do not make sensitive information safe to disclose.

## Troubleshoot common problems

| Problem | Possible reason | Safe first step |
|---|---|---|
| Formula displays instead of result | Cell is formatted as Text or formula entry is incorrect | Check the cell format and re-enter the formula correctly |
| `#DIV/0!` | Denominator is zero or blank | Review the denominator and report the missing value correctly |
| `#VALUE!` | Text is used where a number is expected | Check the source cell type and any extra spaces |
| `#REF!` | A referenced cell, range or sheet is no longer valid | Review recent deletions or moves and restore the correct reference |
| Total is incorrect | Wrong range, hidden data, duplicate, or wrong field definition | Review the source rows, filters and formula arguments |
| Dates appear as numbers | Cell is displaying the date serial value | Apply a date format and verify the date itself |
| `####` appears | Column is too narrow or the displayed value cannot fit | Widen the column and inspect the value |
| A chart is blank | The selected range or series is incorrect, or no usable values exist | Check the chart data selection and source values |
| PDF cuts off columns | Page orientation, scaling or print area is unsuitable | Adjust Page Layout and inspect Print Preview again |

If the problem concerns an official source record, financial discrepancy or clinical information, stop and report it through the authorised route. Do not silently edit the source record.

## Workplace exercise — prepare a one-page activity summary

Use the synthetic data supplied in the practice workbook.

1. Inspect the `OPD_Daily_Log` source table.
2. Check that dates and counts use suitable formats.
3. Confirm the formula for Total_Visits.
4. Confirm the formula for Attendance_Rate.
5. Review the `OPD_Summary` department totals.
6. Create or inspect a column chart of appointments booked by department.
7. Add a clear report title and the training reporting period.
8. Set the print area and orientation.
9. Export the report worksheet to PDF.
10. Open the PDF and inspect every page.

The report should be clearly labelled **Fictional training data — not for operational use**.

## Common mistakes

- Printing a filtered table without realising that some rows are hidden.
- Fitting a wide table to one page and making the text unreadable.
- Sharing the whole workbook when only an approved summary is needed.
- Forgetting to include the reporting period or units.
- Trusting a chart without checking the underlying values.
- Using passwords or hidden sheets as a substitute for secure storage.
- Leaving temporary files in a public or shared location.

## Hands-on activity 04.07

Prepare a one-page PDF from the synthetic OPD summary. Before export, inspect formula ranges, filters, labels and totals. After export, inspect all pages and record at least three checks completed. Do not add any real patient or staff information.

### Knowledge check

1. Why should Print Preview be checked before printing?
2. What should be done when a total does not match the approved source?
3. Does worksheet protection replace access control?
4. Why should a PDF be opened after export?
5. What should an operator do if a clinical value in a source record appears incorrect?

---

## Practical laboratory — Excel for hospital administration

The practical laboratory uses the supplied `Hospital-Excel-Practice-Workbook.xlsx`. All data is invented and aggregated. The workbook is designed to practise features, not to serve as a real hospital operating tool.

### Laboratory task A — OPD activity table

- Open the `OPD_Daily_Log` worksheet.
- Check the headings, date format, numeric columns and formula columns.
- Convert the data range to a table if required.
- Freeze the top heading row.
- Filter to one department, inspect the records and clear the filter.
- Sort the complete table by date without separating values from their rows.

### Laboratory task B — formulas and department summary

- Inspect the Total_Visits and Attendance_Rate formulas.
- Use SUM to calculate total appointments booked.
- Use AVERAGE to calculate the mean of the daily attendance percentages.
- Use COUNT and COUNTA to compare numeric and non-empty cells.
- Use SUMIF to calculate bookings for a selected department.
- Explain why the average of daily attendance rates may not equal the overall rate calculated from totals.

### Laboratory task C — office-supplies tracker

- Open the `Supply_Tracker` sheet.
- Check the Closing_Stock formula.
- Confirm that the Action column is driven by IF.
- Change one sample value in a working copy and check whether the formula result updates.
- Restore the supplied example values after testing.
- Explain why an alert does not authorise a purchase by itself.

### Laboratory task D — summary chart and report

- Inspect the summary table.
- Create a column chart comparing appointments booked by department.
- Add a clear title and check the category labels.
- Set the report's print area, page orientation and scaling.
- Export a PDF and inspect the result.

## Workplace templates — illustrative training copies

The following tables are educational examples. A real facility may require different fields, approval, retention or software. Do not copy them into operational use without authorisation.

### Template — non-clinical daily activity summary

| Reporting date | Department | Appointments booked | Walk-ins | Appointments attended | Prepared by (approved code) | Checked by |
|---|---|---:|---:|---:|---|---|
| 02-Nov-2026 | General OPD | 42 | 18 | 35 | TRAIN-01 | TRAIN-SUP |
| 02-Nov-2026 | Dental OPD | 16 | 5 | 13 | TRAIN-01 | TRAIN-SUP |
| 02-Nov-2026 | Eye OPD | 20 | 8 | 17 | TRAIN-01 | TRAIN-SUP |

**Training note:** These numbers are fictional. This summary contains no patient-level fields and is not an official clinical or operational report.

### Template — office-supplies tracker

| Item code | Office supply | Opening stock | Received | Issued | Closing stock | Minimum level | Action |
|---|---|---:|---:|---:|---:|---:|---|
| OS-001 | A4 printer paper (reams) | 12 | 8 | 9 | 11 | 5 | Sufficient |
| OS-002 | Printer toner cartridges | 6 | 2 | 3 | 5 | 2 | Sufficient |
| OS-003 | OPD form pads (packs) | 15 | 5 | 12 | 8 | 4 | Sufficient |

Closing stock = Opening stock + Received − Issued. The Action field is a prompt for review, not an order authorisation.

### Template — report verification checklist

| Check | Completed? | Note |
|---|---|---|
| Reporting period is clearly stated | [ ] | |
| Source file or approved source is identified | [ ] | |
| Required rows and columns are present | [ ] | |
| Formula ranges have been checked | [ ] | |
| Filters and hidden rows have been reviewed | [ ] | |
| Key totals reconcile with the source | [ ] | |
| Chart labels and units are correct | [ ] | |
| PDF/print preview has been inspected | [ ] | |
| Output is saved in the approved location | [ ] | |
| Reviewer/approval process has been followed | [ ] | |

## Chapter assessment

### Part A — Multiple-choice questions

Choose the best answer.

1. An Excel file that can contain several worksheets is called a:
   - A. Cell
   - B. Workbook
   - C. Formula bar
   - D. Range

2. The cell address C7 means:
   - A. Column C, row 7
   - B. Column 7, row C
   - C. Sheet C, page 7
   - D. Formula C multiplied by 7

3. Which symbol normally begins an Excel formula?
   - A. `#`
   - B. `@`
   - C. `=`
   - D. `%`

4. Which formula adds the values from B2 through B10?
   - A. `=ADD(B2:B10)`
   - B. `=SUM(B2:B10)`
   - C. `=TOTAL(B2:B10)`
   - D. `=COUNT(B2:B10)`

5. Which function calculates the arithmetic mean?
   - A. MIN
   - B. COUNT
   - C. AVERAGE
   - D. MAX

6. Which function counts numeric cells?
   - A. COUNTA
   - B. COUNT
   - C. SUM
   - D. IF

7. Which reference keeps both the column and row fixed when copied?
   - A. B2
   - B. B$2
   - C. $B2
   - D. $B$2

8. What does `=IF(F2<=G2,"Review","Sufficient")` do?
   - A. Adds F2 and G2
   - B. Compares F2 with G2 and returns one of two text results
   - C. Counts all cells in the row
   - D. Sorts the table

9. Which function adds values only for rows that meet a condition?
   - A. COUNTIF
   - B. SUMIF
   - C. AVERAGE
   - D. MAX

10. What is the safest way to sort a multi-column record table?
    - A. Select one column and sort it separately
    - B. Select the whole table or let Excel expand the selection to the full table
    - C. Delete all rows that are not needed
    - D. Copy the selected column to another sheet

11. A filter normally:
    - A. Deletes rows that do not match
    - B. Hides rows that do not match the criteria
    - C. Replaces all values with zero
    - D. Converts numbers into text

12. Data validation is mainly used to:
    - A. Guide or restrict certain entries
    - B. Approve clinical findings
    - C. Guarantee that every source value is true
    - D. Encrypt the workbook

13. A column chart is commonly useful for:
    - A. Comparing values across categories
    - B. Writing a long formal letter
    - C. Storing images of patients
    - D. Replacing the source data

14. `#DIV/0!` usually indicates:
    - A. A spelling error in a heading
    - B. An invalid sheet colour
    - C. Division by zero or a blank denominator
    - D. A printer error

15. Before sharing a PDF report, the operator should:
    - A. Assume it is correct because it exported successfully
    - B. Open and inspect the output and follow the approval process
    - C. Delete the source workbook
    - D. Hide all source sheets

### Part B — True or false

Write True or False.

1. A workbook may contain more than one worksheet.
2. A cell address combines a column label and a row number.
3. A formula can recalculate when a referenced value changes.
4. A relative reference always remains fixed when copied.
5. COUNTA counts non-empty cells.
6. Sorting one column independently can separate values from their original rows.
7. A filter normally hides non-matching rows rather than deleting them.
8. Conditional formatting automatically corrects an incorrect number.
9. A chart should be checked against its source values.
10. A practice workbook should contain real patient details to make the exercise realistic.

### Part C — Short-answer questions

1. Explain the difference between a workbook, worksheet, cell and range.
2. Explain the difference between COUNT and COUNTA with one example.
3. What is the difference between relative and absolute cell references?
4. Describe how you would safely sort a multi-column table.
5. Explain why the average of several daily percentages may differ from an overall percentage calculated from combined totals.
6. Give three checks you would complete before exporting a report to PDF.
7. Explain why a workbook password or hidden worksheet is not a substitute for approved storage and access control.
8. What should you do when a spreadsheet total does not match the approved source?

### Part D — Practical computer tasks

1. Create a workbook with a clear name, add and rename two worksheets, enter a small office-supplies table and save it.
2. Format the table with headings, appropriate number formats, readable widths and a freeze header row.
3. Write formulas for closing stock and use IF to display a review message.
4. Use SUM, AVERAGE, COUNT, COUNTA, MIN and MAX on a sample numeric range.
5. Create a filtered view, sort the full table and clear the filter.
6. Create a column chart from a small summary table and export a readable PDF.

### Part E — Workplace scenario

A supervisor asks you to prepare a weekly summary from an approved administrative report. You notice that one department appears twice because its name is spelt in two different ways. The total also differs from the source report. A colleague suggests changing one value until the totals match and sending the workbook to a personal email account so the supervisor can check it at home.

Explain what you should do. Your answer should address source verification, naming consistency, unauthorised changes, secure storage, approval and how you would report the discrepancy.

## Interview preparation

### Common hospital computer operator interview questions

**1. What is Microsoft Excel?**  
Excel is a spreadsheet application used to organise data, calculate values, sort and filter tables, prepare summaries and create charts.

**2. What is the difference between a workbook and a worksheet?**  
A workbook is the Excel file. A worksheet is one sheet inside that file.

**3. What is a formula?**  
A formula is an instruction that begins with an equals sign and calculates a result using values, cell references, operators or functions.

**4. What is the difference between SUM and AVERAGE?**  
SUM adds values. AVERAGE calculates the arithmetic mean of numeric values.

**5. What is the difference between COUNT and COUNTA?**  
COUNT counts numeric cells. COUNTA counts cells that are not empty.

**6. What is an absolute cell reference?**  
An absolute reference uses dollar signs, such as `$B$2`, to keep the row and column fixed when a formula is copied.

**7. How do you sort information safely?**  
I select the complete table or confirm that Excel expands the selected range to the entire table. I then check that all values remain with their original rows.

**8. What is filtering?**  
Filtering temporarily displays rows that meet selected conditions. Other rows are hidden from view, not normally deleted.

**9. What is the use of IF?**  
IF checks a condition and returns one result if it is true and another if it is false.

**10. How would you prepare a simple departmental report?**  
I would confirm the approved source and reporting period, check the data structure, use suitable formulas, verify the totals, prepare a clear summary and chart if helpful, then follow the review and output procedure.

**11. What would you do if a formula produced an error?**  
I would inspect the formula, referenced cells, data types and denominator or range. I would not simply hide the error or replace it with a guessed value.

**12. Can you keep patient records in your personal Excel file?**  
No. I would use only the facility's authorised information system and approved storage. The practice workbooks in this course use fictional information only.

**13. What should you check before printing an Excel report?**  
I would check the reporting period, values, formulas, filters, print area, orientation, scaling, page breaks and Print Preview.

**14. What would you do if a supervisor requested a change that conflicts with the source report?**  
I would explain the discrepancy, verify the source and follow the authorised correction or approval process. I would not change the value merely to force a match.

## Chapter summary

- Excel is a spreadsheet application for structured data, calculations, summaries and charts.
- A workbook is a file; a worksheet is one sheet inside that file.
- A cell is identified by a column letter and row number; a range is a group of cells.
- A good data table has one heading row, one field per column and one record per row.
- Data types matter. Text, numbers, dates and percentages should be entered and formatted consistently.
- A formula normally begins with `=` and can update when source values change.
- Relative references adjust when copied; absolute references such as `$B$1` remain fixed.
- SUM, AVERAGE, COUNT, COUNTA, MIN, MAX, IF, SUMIF and COUNTIF answer different questions.
- Sorting must keep complete records together. Filters hide non-matching rows but do not normally delete them.
- Data validation and conditional formatting support data quality but do not guarantee correctness.
- A report should begin with a clear question and use a summary and chart that match that question.
- Check formula ranges, filters, totals, chart labels and reporting periods before sharing.
- Inspect Print Preview and open the PDF after export.
- Use synthetic information for practice and follow the facility's approved systems, permissions and procedures.
- An Excel workbook is not automatically a suitable patient-record or clinical system.

## Chapter competency checklist

A learner should be able to demonstrate that they can:

- [ ] Create, save, rename and reopen an Excel workbook.
- [ ] Add, rename and move between worksheets.
- [ ] Identify rows, columns, cells, ranges, the Name Box and formula bar.
- [ ] Enter text, numbers and dates consistently.
- [ ] Format headings, columns, rows, dates, numbers and percentages.
- [ ] Convert a data range into a structured table.
- [ ] Write and copy a basic arithmetic formula.
- [ ] Explain relative, absolute and mixed references.
- [ ] Use SUM, AVERAGE, COUNT, COUNTA, MIN and MAX.
- [ ] Use IF, SUMIF and COUNTIF in a simple exercise.
- [ ] Sort a complete multi-column table safely.
- [ ] Apply and clear filters.
- [ ] Create a simple dropdown using data validation.
- [ ] Apply conditional formatting for a defined training condition.
- [ ] Prepare a summary table and a suitable chart.
- [ ] Check formula ranges, errors, filters and source totals.
- [ ] Set a print area, orientation and readable scaling.
- [ ] Export and inspect a PDF report.
- [ ] Use synthetic data and follow approved data-handling procedures.
- [ ] Escalate discrepancies and requests outside assigned authority.

## Instructor's practical assessment rubric

| Practical competency | Marks |
|---|---:|
| Workbook creation, saving and worksheet organisation | 5 |
| Data entry, structure and formatting | 5 |
| Formula writing and correct cell references | 8 |
| Correct use of common functions | 8 |
| Table creation, sort, filter and data-quality checks | 5 |
| Summary table and chart | 4 |
| Print/PDF preparation and output inspection | 3 |
| **Total** | **38** |

Suggested training benchmark: at least 27 out of 38 (approximately 71%) and successful completion of all critical data-handling checks. This is an instructional benchmark, not an official hospital certification or recruitment standard. A learner who enters real patient information into an unauthorised practice workbook or deliberately changes a source value to hide a discrepancy must repeat the relevant safety assessment, even if the numerical score is above the benchmark.

## Instructor's quality-control checklist

Before marking this chapter as fully quality-assured:

- [ ] Confirm the instructions match the Excel version used in the training laboratory.
- [ ] Check formulas and expected results independently.
- [ ] Confirm all spreadsheet examples use synthetic aggregate information.
- [ ] Confirm the chapter does not recommend Excel as an unauthorised patient or clinical record system.
- [ ] Check that the workbook's practice data, formulas and labels agree with the chapter.
- [ ] Verify relative image links and alternative text.
- [ ] Check the answer key against all assessment questions and practical tasks.
- [ ] Inspect PDF page breaks, tables, diagrams, footers and text size.
- [ ] Confirm the manuscript contains no proposed next-chapter section.

**Chapter manuscript status:** Initial complete manuscript prepared. Independent educational and technical audit remains separate from the local manuscript and PDF checks.