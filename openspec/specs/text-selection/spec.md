## Purpose

Lets users select text on rendered pages — flowing word-level selection or an arbitrary marquee
region — copy it to the clipboard, and commit a selection flow as highlight annotations.

## Requirements

### Requirement: Flowing text selection and copy

The viewer SHALL select text word-by-word on the rendered page, highlight the selection as
per-word quads, and copy the selected text to the clipboard. Select-all SHALL grab all text on the
current page.

#### Scenario: Copying a selection

- **WHEN** the user drags across a sentence and presses Ctrl+C
- **THEN** the sentence text is placed on the clipboard with the text-order preserved

### Requirement: Region text extraction

The user SHALL be able to marquee a rectangular region on the page and extract the text inside it;
coordinates map from canvas space to PDF space (Y-flip) and only words whose centroids fall
inside the region are returned.

#### Scenario: Extracting a scan region

- **WHEN** the user draws a region box over a text block and triggers extract
- **THEN** the words enclosed by the box are copied as text

### Requirement: Selection to annotation

A completed text selection SHALL be committable as a Fill, Strikethrough or Underline highlight
using the current highlight color, and the whole gesture SHALL be recorded as a single undo entry
regardless of how many pages it touches.

#### Scenario: Highlighting across pages

- **WHEN** the user commits a selection that spans pages 2 and 3
- **THEN** one undo entry undoes both pages' highlight rectangles