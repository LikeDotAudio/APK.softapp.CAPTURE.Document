# Development ideas — CAPTURE.Document

These ideas are visible in the files and the history. This page is not a plan. Roadmap items are only in the root `roadmap.htm`.

## Route pointer instead of a page
A tile that points at an OS window uses the `route` key. The folder needs no page and no code.

## Document breakout in the analyser
The Rust server keeps the DOCX parser and the word analyser. The browser code that used them was removed with the old Scanalyzer shell. A new front end could call the same routes.

## The retired copies
Git history keeps `documentBreakout.ts`, `docx_plugin.rs` and `word_analyzer.rs` as they were here.
