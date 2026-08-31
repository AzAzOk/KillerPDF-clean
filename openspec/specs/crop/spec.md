## Purpose

Lets users define a crop rectangle on one or more pages, commit it into the page's `/CropBox` and
`/TrimBox`, and remove the crop again, with proportional scaling across mixed page sizes.

## Requirements

### Requirement: Defining the crop rectangle

The user SHALL be able to draw a crop rectangle on the page (including from the margin overlay)
with four corner resize handles in the outer unscaled panel; while defining it the render uses a
separate overlay so the existing crop box and its controls are never wiped.

#### Scenario: Drawing a new crop box

- **WHEN** the user drags the crop tool across the visible page
- **THEN** a resizeable box with NW/NE/SE/SW handles appears without losing an already-committed crop

### Requirement: Committing the crop

Committing a crop SHALL write `/CropBox` and `/TrimBox` into the page dictionary, honoring page
rotation (`CanvasToPdfRect`), clamping to the MediaBox (minimum 1 pt). When the selection covers
mixed-size pages the crop SHALL scale proportionally per page.

#### Scenario: Cropping two differently sized pages

- **WHEN** the user commits the same crop rectangle on two pages of different dimensions
- **THEN** each page stores a proportionally equivalent CropBox within its own MediaBox

### Requirement: Removing the crop

The user SHALL be able to remove a crop from a page, which deletes the `/CropBox` and `/TrimBox`
keys from the page dictionary.

#### Scenario: Clearing a crop

- **WHEN** the user removes the crop on a page and saves
- **THEN** the saved page no longer carries CropBox or TrimBox entries