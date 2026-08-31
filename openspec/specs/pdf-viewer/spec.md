## Purpose

Renders PDF documents in Continuous, Single, Grid and Two-Page view modes with zoom, fit, page
navigation, per-document session tabs and an asynchronous page-thumbnail sidebar.

## Requirements

### Requirement: View modes

The viewer SHALL support Continuous, Single, Grid and Two-Page view modes and SHALL preserve the
current page, zoom and fit when switching between them. The active view mode SHALL be part of the
per-view state (`ViewerState.Mode`, `ViewTypes.ViewMode`/`FitMode`), not a global setting, so each
pane/view can hold a different mode.

#### Scenario: Switching view mode keeps the current page

- **WHEN** the user is on page 7 in Continuous mode and selects Grid mode
- **THEN** the viewer transitions through a fade and lands on page 7 in Grid mode with the previous zoom applied

### Requirement: Zoom and fit

The viewer SHALL support Fit Width, Fit Page and manual zoom within hard minimum/maximum bounds
(`ZoomMin`..`ZoomMax`), re-rasterizing visible pages at the zoomed resolution and re-sharpening
already-rendered bitmaps when display zoom exceeds the last render zoom.

#### Scenario: Fit Width on a continuous document

- **WHEN** the user presses Fit Width while a continuous document is open
- **THEN** every page reflows to the viewport width and pages are re-rendered at the new scale

### Requirement: Page navigation

The viewer SHALL support next/previous, page-number and jumplist navigation, and SHALL keep the
active page indicator and the sidebar thumbnail selection in sync with the current page. In
Two-Page view navigation SHALL be book-spread aware (`SpreadStart`, `NavigatePageStep`).

#### Scenario: Go-to-page syncs the sidebar

- **WHEN** the user jumps to page 12
- **THEN** page 12 is rendered as the primary page and the sidebar's selected thumbnail is page 12

### Requirement: Document sessions and tabs

Each open document SHALL live in its own tab with a self-contained session that carries view state,
annotations, undo history, form values and search hits; switching tabs SHALL restore that state
without reloading the file. The tab strip SHALL support open-in-new-tab de-duplication, drag
reorder, cross-pane moves and closing with a dirty-unsaved prompt.

#### Scenario: Closing and reopening a tab restores state

- **WHEN** the user re-opens a file that was open before closing its tab
- **THEN** a new session is created and the previous session's annotations and undo history are not resurrected from the older session

### Requirement: Page thumbnails

The sidebar SHALL display page thumbnails loaded asynchronously (bounded concurrency of two),
with page rotation applied and a minimum thumbnail floor of 64px; switching focus back to a pane
SHALL restore its thumbnail cache only when the file and page count still match.

#### Scenario: Thumbnails load while the file is fresh

- **WHEN** a document first opens
- **THEN** thumbnails decode in the background and appear in order without blocking the UI thread