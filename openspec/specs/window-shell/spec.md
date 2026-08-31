## Purpose

Provides the application shell: four accent themes (98SE, Black, Dark, Light), twelve locale
resource dictionaries, keyboard-shortcut management, the settings panel, split-pane layouts,
sidebar outline, fullscreen, drag-and-drop and protocol-URL opening, and app scaling.

## Requirements

### Requirement: Theming

The app SHALL apply the selected accent theme (`98SE`, `Black`, `Dark`, `Light`) at startup and on
change, persist the selection, and re-apply the theme to dynamically created chrome (dialogs,
bars, overlays).

#### Scenario: Applying the 98SE accent

- **WHEN** the user selects the 98SE accent in settings
- **THEN** the window chrome, bars and dialogs restyle immediately and the setting persists for the next launch

### Requirement: Localization

The app SHALL load locale resource dictionaries from the 12 shipped locales (`bn`, `cs-CZ`,
`de-DE`, `en-US`, `es`, `fr-FR`, `hu-HU`, `ja-JP`, `pl-PL`, `tr-TR`, `zh-CN`, `zh-TW`), fall back
to `en-US` for missing keys, and keep translator parity checks in the test suite.

#### Scenario: Starting in Japanese

- **WHEN** the OS language is ja-JP and the locale is not explicitly overridden
- **THEN** the UI strings load from `ja-JP.xaml` with en-US fallback for any missing key

### Requirement: Keyboard shortcuts

The app SHALL expose a shortcut table (`ShortcutTable`/`KeyLayout`) covering viewer, editing,
annotation, search, OCR, navigation and window shortcuts, SHALL render an overlay/help map of the
active shortcuts and SHALL execute the bound command when the chord is pressed.

#### Scenario: Viewing the shortcut map

- **WHEN** the user invokes the shortcut-overlay command
- **THEN** the active shortcut map is shown as an overlay on the current pane

### Requirement: Window shell and layout

The app SHALL support split panes (each with independent view state), a sidebar with outline and
thumbnail trees, fullscreen mode, system menu, app scaling, and window chrome behaviors consistent
with the active theme.

#### Scenario: Opening a second pane

- **WHEN** the user splits the window and opens a document in the second pane
- **THEN** each pane keeps its own mode, zoom, current page and tab sessions

### Requirement: File opening

The app SHALL open files from drag-and-drop, double-click/pass-through arguments, and
`killerpdf://` protocol URLs targeting external https links (verified `%PDF-` magic before ingest).

#### Scenario: Handing off a PDF from the browser

- **WHEN** the browser extension launches `killerpdf://open?url=https://example.com/file.pdf`
- **THEN** the app downloads the file (within a size limit), verifies it is a PDF and opens it