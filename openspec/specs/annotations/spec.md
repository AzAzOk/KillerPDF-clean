## Purpose

Provides annotation tools — highlight, strikethrough, underline, ink, lines, shapes, signatures and
images — with color styling, grouping, brush-eraser refinement and burn-on-save.

## Requirements

### Requirement: Annotation drawing tools

The viewer SHALL provide draw tools for Highlight, Strikethrough, Underline, Ink/Draw, Line and
Shapes (rectangle, ellipse, free-form polygon), each with configurable stroke and fill colors
drawn from the annotation bars' swatches (including user-defined CSV swatches). Polygon shapes
SHALL support vertex-by-vertex placement with rubber-band preview, Esc cancel and Backspace to
remove the last vertex.

#### Scenario: Drawing a filled ellipse

- **WHEN** the user selects the Shapes tool with Ellipse kind and drags a bounding box
- **THEN** an ellipse ink annotation with the chosen fill is committed

### Requirement: Placed annotations

Signatures and images SHALL be placeable as resizable, movable annotations with aspect-preserving
resize handles, uniform scaling, and a minimum handle size so they stay grabbable even when
small.

#### Scenario: Resizing a placed signature

- **WHEN** the user grabs a corner of a placed signature and drags inward
- **THEN** the signature scales uniformly without distortion

### Requirement: Annotation selection and grouping

Annotations SHALL be selectable, groupable (same `GroupId` selects and moves its members
together) and individually movable. A completed multi-object gesture SHALL produce one undo entry.

#### Scenario: Moving a grouped pair

- **WHEN** the user groups two annotations and drags one
- **THEN** both move together and one undo entry reverts the move

### Requirement: Eraser refinement

A Fill highlight SHALL support brush-eraser passes that carve the highlight geometry into one
anti-aliased shape (rectangle minus widened stroke paths), keeping erased edges smooth.

#### Scenario: Carving a highlight

- **WHEN** the user runs the eraser across part of a highlight
- **THEN** the carved region stays transparent with smooth edges after re-render

### Requirement: Burn annotations on save

The app SHALL burn all annotations into the page content when the document is saved, so the
markup survives outside the app. Stamp images SHALL burn underneath annotations.

#### Scenario: Saving an annotated PDF

- **WHEN** the user saves a PDF containing highlights and a page-number stamp
- **THEN** the saved file renders the highlights above and the stamp below the rest of the content