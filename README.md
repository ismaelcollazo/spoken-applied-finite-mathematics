# Applied Finite Mathematics — Spoken Edition

This repository holds the complete spoken edition of *Applied Finite
Mathematics* by Rupinder Sekhon and Roberta Bloom: the whole book as
accessible text, one verified recording for every print page, spoken
narrations for the book's figures, and an offline player. It was built
so a blind student who needs this book can have it tomorrow, not next
semester.

**Listen online:** every recording can be played right in your browser,
chapter by chapter and page by page — no download needed:
https://ismaelcollazo.github.io/spoken-applied-finite-mathematics/

## What's here

- `book/` — the whole book: the accessible text and embedded edition,
  the offline player, and the text chapter by chapter.
- `audit-receipts/` — the proof: the independent auditor's summary, the
  start-to-finish production timeline, and the hash of every delivered
  file.
- The audio itself is in this repository's **Releases**: one zip per
  chapter (front matter and back matter have their own zips), plus one
  full-book zip with everything.

## How a blind student uses it

Start with `START-HERE.md`. Short version: download a chapter zip,
unzip it, open the player file in any browser — no internet needed —
pick a start and end page, and listen. Every recording opens by naming
its print page, and the text carries the same "Print page N" markers,
so when a professor says "turn to page 214," the student goes to
page 214.

## The audit receipt, in plain words

Every recording in this edition was verified against the text, and the
finished book was examined end to end by an independent auditor who
built none of it. This book publishes only because that audit closed
at zero errors. The auditor's summary — including the three findings
the first audit raised and how each one was closed — is in
`audit-receipts/AUDIT.md`. `audit-receipts/PAGE_AUDIO_MANIFEST.csv`
lists every print page's recording, its file, and its duration, and
`audit-receipts/COLLECTION_SHA256.csv` carries the SHA-256 hash of
every audio file, so anyone can re-verify any file against the
receipt. How long the book took, start to finish, is in
`audit-receipts/PRODUCTION_TIMELINE.md`. On December 9, 2026, the
edition was corrected in one respect (Chapter 6, below) and the whole
corrected book was re-audited end to end; the auditor's summary covers
that correction and re-audit as well. The book's front matter also
tells readers how to report an error if they find one.

Final count, from the auditor's own recount: 267 worked examples,
990 exercises (every one answered, except three the book itself prints
incomplete — see Known limits), 129 figures, 415 page recordings, and
19 figure recordings.

## License and attribution

Applied Finite Mathematics by Rupinder Sekhon and Roberta Bloom, licensed under a Creative Commons Attribution 4.0 International License (CC BY 4.0). Spoken edition produced by Accessible Diabetes Technology Consulting (ADTC): accessible text, per-page audio, and figure narration added; original text unaltered apart from disclosed apparatus.

Full license terms are in `LICENSE`. About 95.6 percent of the book's
pages carry the license declaration in the book itself; the pages that
do not are front and back matter — stated here so nothing is hidden.

## What is NOT here

This repository holds a finished book and its receipts — the product
of a service, not a download. Institutions that need *their own*
textbook converted the same way can reach Accessible Diabetes
Technology Consulting through its website: https://accessibledtc.com

## Known limits, honestly

- Chapter 5's four figure narrations are text-only: they are in the
  text and the embedded edition, but no recordings were made for those
  four figures. The other 19 figure narrations are recorded.
- Three exercises are marked UNAVAILABLE in the book, because their
  problem statements are cut off in the printed source itself
  (§9.1 Problem 6, Chapter 4 Review Problem 7, Chapter 11 Review
  Problem 12). No answers were invented for them.
- Chapter 6 is carried exactly as printed: the print book prints
  every Chapter 6 problem set twice — once in a collected block on
  folios 171–178, the sets flowing one after another, and once at
  its own section's exercises pages — and this edition reproduces
  that duplication in full, so every page marker in the chapter
  stands in strict folio order at the content its print page
  carries. The first release of this edition carried each set once,
  at its section, with the collected block's markers anchored inside
  the section copies; that divergence was corrected on
  December 9, 2026, and the corrected book passed a full re-audit
  before this release (see `audit-receipts/AUDIT.md`).
- The back matter carries the book's index twice and its glossary
  placeholder exactly as printed.
