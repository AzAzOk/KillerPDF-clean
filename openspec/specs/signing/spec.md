## Purpose

Lets users create or import signatures (drawn strokes or image files), store them for reuse,
place/resize them on pages, and digitally sign the document with certificates from PFX files or
the Windows certificate store.

## Requirements

### Requirement: Signature creation and import

The user SHALL be able to draw a signature with the mouse or import an image, and either place it
on the current page as a resizable `SignatureAnnotation` or save it to the personal store for
reuse.

#### Scenario: Saving a drawn signature

- **WHEN** the user draws a signature and saves it to the store
- **THEN** it appears in the signature picker under the Signature section with its pen thickness preserved

### Requirement: Signature store

The store SHALL persist saved signatures (keyed by ID, with name, kind — `Signature` or
`Initials` — stroke data or image bytes and canvas dimensions) so they are available across
sessions.

#### Scenario: Reusing an initials stamp

- **WHEN** the user picks a saved Initials-type signature on a new document
- **THEN** it places at the default initials scale

### Requirement: Digital signing with certificates

The app SHALL sign the document using a CMS signer backed by a certificate from a PFX file or the
Windows certificate store (via a common `ICertificateProvider` contract), placing an optional
visible signature field on the page, and SHALL keep the in-memory annotation layer separate from
the signed save so saving preserves both.

#### Scenario: Signing with a Windows-store certificate

- **WHEN** the user chooses a certificate from the Windows store, places a signature and saves
- **THEN** the saved PDF carries a signature whose certificate chain originates from the chosen cert