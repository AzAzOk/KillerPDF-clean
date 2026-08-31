## Purpose

Provides a headless command-line interface for batch PDF operations — merge, extract pages, split,
decrypt, to-image, flatten, print and OCR — plus a recursive batch-resave harness, with a
documented exit-code contract.

## Requirements

### Requirement: CLI commands

The CLI SHALL support the commands `--help|-h|/?`, `--version|-v`, `--merge`, `--extract-pages`,
`--split`, `--decrypt`, `--to-image`, `--flatten`, `--print`, `--ocr` and `--batch-resave`, each
with value options (`--log`, `--dpi`, `--format`, `--pages`, `--printer`, `--lang`, `--password`,
`--copies`) and documented usage text. The CLI SHALL run headless before the single-instance
window, without showing a UI.

#### Scenario: Rendering pages to PNG

- **WHEN** the user runs `KillerPDF.exe --to-image in.pdf outdir --dpi 150 --format png --pages 1-3`
- **THEN** three PNG files are written at 150 dpi for pages 1 through 3

### Requirement: Exit-code contract

The CLI SHALL exit `0` on success, `1` when an operation fails, and `2` on invalid usage.

#### Scenario: Bad usage exit code

- **WHEN** the user passes an unknown flag
- **THEN** the process exits with code 2 and prints usage

### Requirement: Batch resave

`--batch-resave` SHALL resave one PDF or every `*.pdf` under a directory tree (mirroring relative
structure), applying outline/crop-box/dead-signature/link-border scrubbing on each rewrite, and
SHALL write a machine-readable CSV log (exit `0` when every file is OK or SKIP, `1` when any file
FAILs, `2` on bad usage).

#### Scenario: Resaving a folder tree

- **WHEN** the user runs `--batch-resave in-tree out-tree --log report.csv`
- **THEN** each PDF is resaved to the mirrored path and one CSV line per file records its outcome