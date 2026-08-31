## Purpose

Lets users place new text on a page, cover and replace existing PDF text via paired cover-and-text
annotations, format text boxes with fonts and bold/italic/underline/strike, and receive a
glyph-coverage warning before saving.

## Requirements

### Requirement: Insert text annotations

The user SHALL be able to place a text box on a page at any position with a chosen font family,
point size, color, bold/italic/strike/underline flags and an optional background fill. The box has
a fixed width that text wraps to; committing the box turns it into a `TextAnnotation` clamped to
the page bounds.

#### Scenario: Placing and committing a text box

- **WHEN** the user types "Hello" in a text box and commits it
- **THEN** a `TextAnnotation` with the typed content appears at that position and is part of the undo history

### Requirement: Cover-based re-editing of existing text

The user SHALL be able to edit existing PDF text by sampling the page background, drawing an
opaque cover over the old text (`CoverAnnotation`, fill forced to alpha 255 so old text never
ghosts through) and placing replacement text on top. The cover and the replacement SHALL be
paired (same `PairId`) so deleting either clears pairing; a cover commit SHALL be a single grouped
undo entry.

#### Scenario: Replacing printed text

- **WHEN** the user cover-edits "old" into "new" and then deletes the replacement text
- **THEN** the cover loses its paired appearance (renders as a solid box) and the original text remains hidden

### Requirement: Formatting chords while typing

While a text edit box is open, Ctrl+B, Ctrl+I and Ctrl+U SHALL apply bold, italic and underline to
the selection, and Enter (without Shift) SHALL commit the box while Esc cancels it.

#### Scenario: Formatting a phrase

- **WHEN** the user selects "note" inside the edit box and presses Ctrl+B
- **THEN** "note" becomes bold and the text-settings bar appears

### Requirement: Glyph-coverage warning

Before saving a document that contains edited text, the app SHALL warn when the chosen font
family lacks glyphs for characters used in any text annotation so the user can swap the font before
the glyphs are lost.

#### Scenario: Font without the needed glyphs

- **WHEN** the user types Cyrillic text into a box whose font coverage is Latin-only and saves
- **THEN** a warning is shown before the save proceeds