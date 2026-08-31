## Purpose

Provides document-level PDF operations: merge and page extraction, image-based import and ZIP
import, metadata scrubbing, font handling with glyph-coverage checks, page rasterization,
perspective/transform correction and printing.

## Requirements

### Requirement: Merge and page extraction

The app SHALL merge multiple PDFs and images into one document (rewriting named destinations) and
SHALL extract arbitrary page ranges (`1-3,5,9-12`) into a new PDF.

#### Scenario: Merging two PDFs with an image

- **WHEN** the user merges a.pdf, image.png and b.pdf into out.pdf
- **THEN** out.pdf contains the three inputs in order and its internal named destinations still resolve

### Requirement: Import

The app SHALL import pages from image files and from ZIP archives of images/PDFs, rebuilding a
document from the unpacked content.

#### Scenario: Importing a ZIP of scans

- **WHEN** the user imports a ZIP containing numbered page images
- **THEN** the images become pages in document order

### Requirement: Metadata and structure scrubbing

On save the app SHALL scrub degenerate structures: empty outlines, degenerate crop boxes, dead
signatures and link annotation borders, and SHALL be able to strip document metadata (scrub).

#### Scenario: Saving with empty outlines

- **WHEN** a loaded PDF has an empty outline tree and is saved
- **THEN** the saved file no longer carries the empty outline

### Requirement: Fonts and glyph coverage

Font selection SHALL resolve an available font family for the input text, expose the computed
point size and style for re-editing, and detect characters the chosen family cannot display so the
glyph-loss warning can fire before save.

#### Scenario: Missing glyph detection

- **WHEN** a text edit uses a font lacking a character the box contains
- **THEN** the uncovered characters are reported to the caller for the pre-save warning

### Requirement: Rasterization and print

The app SHALL rasterize pages at a requested DPI (CLI default 150) to PNG/JPEG with
transparency support, and SHALL print by rasterizing at 300 dpi into a fixed document handed to the
XPS print pipeline with page ranges and copy counts, auto-landscape when needed.

#### Scenario: Printing a landscape page

- **WHEN** a page wider than tall is sent to print with 2 copies
- **THEN** two landscape-oriented copies are printed

### Requirement: Perspective and transform correction

The user SHALL be able to apply a perspective warp (four-corner correction typical of scan
photos) and geometric transforms to the current page via the transform dialog.

#### Scenario: Straightening a skewed scan

- **WHEN** the user drags the four corners of a photographed page onto its margins
- **THEN** the page is re-rendered as a flat, perspective-corrected rectangle