## Purpose

Performs OCR on PDF pages and regions using Tesseract with a 12-language catalog of on-demand
traineddata downloads, produces searchable PDFs with an invisible text layer, and extracts text to
TXT or Markdown.

## Requirements

### Requirement: OCR page and region to clipboard

The app SHALL rasterize the current page (or an arbitrary region) at up to a 2600px render budget
(≈300 DPI on a Letter page) and OCR the resulting pixels, honoring page rotation, then copy the
recognized text to the clipboard.

#### Scenario: OCR of a rotated scan

- **WHEN** the user OCRs a page whose rotation is 90°
- **THEN** the raster is rotated before recognition and the copied text is correctly oriented

### Requirement: Language management

The OCR catalog SHALL expose the 12 supported languages (`eng`,`ben`,`ces`,`deu`,`spa`,`fra`,`hun`,
`jpn`,`pol`,`tur`,`chi_sim`,`chi_tra`) mapped from UI locales, report install state per language,
download missing `traineddata` on demand from the fast (`tessdata_fast`) or best (`tessdata_best`)
repositories with progress, and persist a high-quality language preference. Installed-language
selection SHALL default to installed languages with an English floor.

#### Scenario: Downloading a new language

- **WHEN** the user selects Polish from the OCR language menu when it is not installed
- **THEN** the model downloads with progress and the language becomes checkable in the menu

### Requirement: Searchable PDF

The app SHALL create a searchable copy of the document by OCRing every page and writing each
recognized word as an invisible (alpha 0) text layer scaled from OCR pixel space to PDF point
space, usable from the GUI and the `--ocr` CLI command.

#### Scenario: Making a scan searchable

- **WHEN** the user runs Make Searchable PDF on an image-only scan
- **THEN** the output PDF keeps identical visuals but supports text search and copy

### Requirement: Extract text to file

The app SHALL extract OCR text from every page to a `.txt` file, or to Markdown (`.md`) with a
`## Page N` heading per page, normalizing Tesseract line breaks.

#### Scenario: Exporting OCR to Markdown

- **WHEN** the user extracts text to a `.md` file
- **THEN** each page's text appears under its own `## Page N` heading