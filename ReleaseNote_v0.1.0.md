# FileCompareX v0.1.0 Release Notes

**Date:** 2026-12-02
**Status:** Initial Release

---

## Welcome to FileCompareX!

This is the first public release of **FileCompareX**, a fast and lightweight file and folder comparison tool for Windows with three-way merge.

---

## Key Features

### Text Comparison
- Side-by-side and unified views with a difference map
- In-place editing, copying of lines and differences, undo / redo
- Find and replace (case, whole word, regular expressions)
- Moved-line detection, syntax coloring, word wrap, folding, go to line
- Encodings: UTF-8, UTF-16, CP949, Shift-JIS, GBK, Windows-1252
- Options to ignore whitespace, case and blank lines; JSON / XML normalization
- Fast alignment of very large files

### Table Comparison
- CSV, TSV and Excel (`.xlsx`, `.xlsm`, `.xlsb`, `.xls`, `.ods`)
- Cell-level differences, sheet tabs, key-column alignment
- Cell editing, row and column insertion and deletion
- CSV saved in place; Excel exported as a new workbook (values only)

### Folder and Archive Comparison
- Recursive comparison with exclude filters and a quick mode
- Copy, synchronize, delete; open file pairs in tabs
- Archives compared as folders: ZIP, 7z, TAR, GZip, BZip2, XZ

### Three-Way Merge
- Left, base and right panes with an editable result pane
- Automatic merge of one-sided changes; conflicts resolved by key or double-click
- Apply a side to all open conflicts or to every difference
- Previous / next open conflict, find, go to line, undo / redo
- Excel workbooks merged sheet by sheet

### Image and Hex Comparison
- Pixel difference overlay with an adjustable tolerance
- Byte-level comparison and editing

### General
- Tabs, session restore, recent comparisons
- Drag and drop onto panes
- HTML report, CSV export, unified patch
- Customizable keyboard shortcuts
- Dark and light theme; Korean and English interface
- Command line mode with exit codes (`0` same, `1` different, `2` error)

---

## System Requirements

| Requirement | Specification |
|-------------|---------------|
| OS | Windows 10 or later |
| Architecture | x64 |
| Runtime | None |

---

## Installation

1. Download `FileCompareX-0.1.0-win-x64.zip`
2. Extract to your preferred location
3. Run `fcx.exe`

No installation required - fully portable application. Settings are kept in `%APPDATA%\FileCompareX\settings.txt`.

---

## Known Limitations

- RAR and password-protected archives are not supported
- Excel files are written with values only (no formatting or formulas)
- Three-way merge has no replace command
- Syntax coloring works line by line (multi-line comments and strings are colored on their first line only)

---

## Third-Party Libraries

This release uses the following open-source Rust crates, among others:

- **windows** - Win32, Direct2D and DirectWrite bindings
- **similar** - diff algorithms
- **encoding_rs** - text encodings
- **regex** - regular expressions
- **calamine** - Excel reading
- **zip**, **sevenz-rust2**, **tar**, **flate2**, **bzip2**, **lzma-rust2** - archives
- **image** - image decoding
- **pdf-extract** - text extraction from PDF

---

Thank you for using FileCompareX!

_Copyright (c) 2026 HappySloth_
