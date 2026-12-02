# FileCompareX

**FileCompareX** is a fast, lightweight file and folder comparison tool for Windows. It compares text, tables (CSV / Excel), folders, archives, images and binary files side by side, and merges three versions of a file.

![FileCompareX](FileCompareX.png)

https://dbgridy.com/filecomparex

A single portable executable (`fcx.exe`, about 7 MB). No installer, no runtime to install.

## Download

Get the latest `FileCompareX_v<version>.zip` from the [Releases](https://github.com/BrianMSon/FileCompareX/releases) page, unzip it anywhere and run `fcx.exe`.

## Key Features

### Text Comparison
- **Side-by-side or unified view** with a difference map and synchronized scrolling
- **Edit in place:** type in either pane, copy lines or whole differences across, undo / redo, save
- **Find and replace** with case, whole-word and regular-expression options
- **Moved lines** are detected and linked to their place on the other side
- **Syntax coloring**, word wrap, folding of equal stretches, go to line
- **Encodings:** UTF-8, UTF-16, CP949 (Korean), Shift-JIS, GBK, Windows-1252 (detected, or chosen by hand)
- **Ignore options:** whitespace, case, blank lines; JSON / XML normalization; sorted comparison
- **Large files:** million-line files are aligned in well under a second

### Table Comparison (CSV / TSV / Excel)
- Cell-level highlighting, sheet tabs, key-column alignment
- Edit cells, insert and delete rows and columns
- Save CSV in place, or export an Excel workbook (values only)

### Folder and Archive Comparison
- Recursive folder comparison with exclude filters and a quick mode (size and time)
- Copy, synchronize and delete; open any file pair in its own tab
- Compare archives as folders: ZIP, 7z, TAR, GZip, BZip2, XZ

### Three-Way Merge
- Left, base and right on top, the editable result below
- Changes on one side are merged automatically; conflicts are resolved with a key press or a double-click
- Apply one side to all open conflicts, or to every difference, in one step
- Jump between open conflicts, find, go to line, full undo / redo
- Excel workbooks are merged sheet by sheet

### Image and Hex Comparison
- Pixel differences with an overlay mask and an adjustable tolerance
- Byte-level comparison with editing for binary files

### More
- **Tabs and sessions:** several comparisons at once, restored at the next start
- **Drag and drop** files or folders onto a pane or the window
- **Reports:** HTML report, CSV list of differences, unified patch
- **Customizable keyboard shortcuts**
- **Dark and light theme**, Korean and English interface
- **Command line mode** for scripts, with exit codes

## Command Line

```
fcx <left> <right>                    open a comparison
fcx <left> <base> <right> [output]    open a three-way merge
fcx -q <left> <right>                 compare without a window
```

Without a window, the exit code is `0` when the inputs are the same, `1` when they differ and `2` on an error. See the `README.md` inside the download for all options.

## System Requirements

- **OS:** Windows 10 or later (x64)
- **Installation:** none — unzip and run `fcx.exe`

## License

**FileCompareX** is released under the MIT License. See the [LICENSE](LICENSE) file for details.

---

_Copyright (c) 2026 HappySloth_
