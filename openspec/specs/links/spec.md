## Purpose

Detects and renders hyperlinks and internal destinations on PDF pages, resolves goto/URI actions
(with a PDFium fallback when the primary parser drops annotations), supports ghost-proof link
removal and drives document-outline navigation.

## Requirements

### Requirement: Link detection and resolution

The viewer SHALL detect link rectangles on rendered pages, resolve internal (`PDFACTION_GOTO`)
and external (`PDFACTION_URI`) actions, and navigate or hand off on click. When the primary PDF
parser silently drops `/Annots` from object streams, link extraction SHALL fall back to PDFium.

#### Scenario: Clicking an internal link

- **WHEN** the user clicks a link whose target is an internal destination
- **THEN** the viewer navigates to the destination page, resolving named destinations through the name tree when needed

### Requirement: Ghost-proof link removal

Removing a link SHALL strip its `/A`, `/Dest` and `/Subtype` entries before taking it out of
`/Annots`, so cross-reference-scanning viewers cannot resurrect it, then mark the document dirty
and reload the temporary copy.

#### Scenario: Deleting a hyperlink

- **WHEN** the user removes a URI link and re-opens the saved file in an external viewer
- **THEN** no clickable remnant of the link remains

### Requirement: Outline navigation

Document outlines/bookmarks SHALL be shown in the sidebar and SHALL navigate to their resolved
destinations; degenerate/empty outlines SHALL be scrubbed on save.

#### Scenario: Jumping from an outline entry

- **WHEN** the user clicks an entry in the outline tree
- **THEN** the viewer jumps to that entry's page and selects it in the sidebar