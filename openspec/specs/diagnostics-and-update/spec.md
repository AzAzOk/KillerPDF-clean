## Purpose

Captures crash reports with a status ring buffer and themed crash dialog, provides opt-in startup
tracing, an About dialog with version and code-signing facts, one-click SHA-256-verified
self-update, and `killerpdf://` URL protocol registration.

## Requirements

### Requirement: Crash reporting

On any unhandled exception the app SHALL capture a structured crash log (version, time, OS, CLR,
context, inner-exception chain up to depth 5 and the last 50 status messages) into
`%LOCALAPPDATA%\KillerPDF\Logs`, rotate logs to a 20 MB cap, and show a themed dialog offering Copy
Report, Open Logs, Report on GitHub (prefilled issue) and Continue/Quit.

#### Scenario: Unhandled exception

- **WHEN** an exception escapes to the application dispatcher
- **THEN** a crash log is written, older logs rotate under the cap, and the crash dialog appears

### Requirement: Startup tracing

When the `KILLERPDF_STARTUP_TRACE` environment variable is set, the app SHALL append
`elapsedMs\tstage` timing lines for documented startup milestones; when it is unset the feature
SHALL be a no-op with no file I/O.

#### Scenario: Tracing a slow start

- **WHEN** `KILLERPDF_STARTUP_TRACE=1` and the app starts
- **THEN** a trace file with per-stage timings appears next to the log directory

### Requirement: About dialog

The About dialog SHALL show the assembly version, the baked-in release date, the publisher,
code-signing thumbprint and exe SHA-256, and SHALL show the author alias only when the exe is
signed by the expected subject.

#### Scenario: Verified signature shows alias

- **WHEN** the running exe is signed, verified, and the subject matches
- **THEN** the About dialog displays the author alias alongside the version facts

### Requirement: Self-update

The app SHALL check the latest GitHub release (4s timeout), compare versions, and when updating
SHALL download the exe and `SHA256SUMS.txt` assets, verify the SHA-256 hash, block while the
document is dirty, write a swap batch that handles portable/installed/machine-wide installs
(elevation included) and relaunch through the shell.

#### Scenario: Updating from a newer release

- **WHEN** the user clicks Update and the downloaded archive matches the published hash
- **THEN** the app swaps the executable and relaunches with the previously open file

### Requirement: Protocol registration

The app SHALL register the `killerpdf` URL scheme (`URL:killerpdf://...`) for per-user (HKCU) or
machine-wide (HKLM) installs and SHALL accept only `killerpdf://open` URLs whose target is
`https`, ignoring anything else.

#### Scenario: Machine-wide registration

- **WHEN** the app is installed machine-wide
- **THEN** the `killerpdf` handler is registered under HKLM with the installed path