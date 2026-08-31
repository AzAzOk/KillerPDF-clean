## Purpose

Adds page-number and text/image watermark stamps over configurable page ranges with a live preview
dialog, per-document stamp spec, and burn-on-save below annotations.

## Requirements

### Requirement: Page-number stamps

The user SHALL be able to stamp page numbers with a start value, format tokens (`{n}` = page,
`{N}` = total), horizontal/vertical placement (left/center/right, top/middle/bottom or a custom
fraction), font size and color, an optional page range, and left/right mirroring so numbers sit on
the outer edge of spreads.

#### Scenario: Numbering only pages 2-5

- **WHEN** the user sets the page-number range to "2-5" and commits
- **THEN** numbers appear on pages 2 through 5 only, starting at the configured start value

### Requirement: Watermark stamps

The user SHALL be able to add text or image watermarks with configurable angle, scale, opacity,
position and page range; watermark text SHALL default to a localized value (falling back to
"DRAFT").

#### Scenario: Tiled image watermark

- **WHEN** the user picks an image watermark at 20% opacity across all pages
- **THEN** the image appears faintly on every page

### Requirement: Preview and re-open

The stamp window SHALL render a live preview scaled from page geometry; double-clicking an already
placed stamp SHALL re-open the window with the originating `StampSpec` so settings can be edited
in place.

#### Scenario: Re-opening a placed stamp

- **WHEN** the user double-clicks a visible page-number stamp
- **THEN** the stamp dialog reopens with that page number's exact settings

### Requirement: Burn on save

Stamps SHALL be burned into the saved PDF below annotations (per-page hit rectangles are kept for
hit-testing without affecting the burn order).

#### Scenario: Saving a stamped PDF

- **WHEN** the user saves a PDF with a watermark only
- **THEN** the watermark pixels are written into the file even though no other markup exists