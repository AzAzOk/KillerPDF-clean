## Purpose

Searches the open PDF's text layer (case-insensitive, including multi-word phrases), highlights
hits on rendered pages and lets the user step through matches in reading order.

## Requirements

### Requirement: In-document text search

The search SHALL scan every page via the PDF text layer, match case-insensitively, and also match
multi-word phrases by unioning the bounding boxes of adjacent words that collectively contain the
phrase. A blank query or an unopenable file SHALL return an empty result.

#### Scenario: Phrase that spans words

- **WHEN** the user searches for "black cat" in text laid out as "black" then "cat" on the same line
- **THEN** both words are highlighted with one union rectangle

### Requirement: Highlighting and navigation

Matches SHALL be painted on each rendered page scaled from PDF space to canvas space, the current
match distinguished from the rest (brighter fill), and Next/Prev SHALL step through a
reading-ordered list (page asc, top-to-bottom, left-to-right) with wrap-around. A query shorter
than two characters or Esc SHALL clear all highlights.

#### Scenario: Stepping through matches

- **WHEN** the user presses Enter in the search bar with 5 matches
- **THEN** the highlight cursor advances to matches 2, 3, 4, 5 then wraps back to 1