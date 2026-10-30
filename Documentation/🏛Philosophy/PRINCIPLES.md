# Principles — CAPTURE.Document

The three files here are byte-identical copies of Scanalyzer source (`SCANALYZER_SUITE/SCANALYZER.Like.audio/`), where they are compiled and run; line numbers below hold for both. Ecosystem rules live in the APK.audio root's `Documentation/🏛Philosophy/` (Soft Apps laws in `Soft Apps/`).

| Principle | Kept by |
|---|---|
| **Never throw on a bad document.** Each extractor returns an empty or partial result: the TS functions catch and `console.warn`; `DocxPlugin` returns `empty()` when the file will not open and skips a missing XML part. | `documentBreakout.ts:20`, `:60`; `docx_plugin.rs:22`, `:173` |
| **Read the container, not a library's idea of it.** DOCX is a ZIP of XML, read with a plain archive and string scanning — no Office dependency. | `docx_plugin.rs:145` `strip_xml_tags`, `:161` `extract_xml_element_text`; `documentBreakout.ts` (`word/media/`) |
| **Identify by bytes as well as by name.** OpenXML by the `PK\x03\x04` magic, legacy Word by the OLE header, so a misnamed file is still classified. | `docx_plugin.rs:39`, `:101` |
| **Bounded output.** 500-char snippets, top 25 words, 15 codes / names, 20 PDF pages. | `docx_plugin.rs:54`, `word_analyzer.rs:73`, `:80–81`, `documentBreakout.ts:60` |
| **Results are tags.** Findings go out as `#hashtags` (`#ms_word`, `#docx_document`, `#word_count_<n>`) for the search index, not a new schema. | `docx_plugin.rs` (`DocxMetadata.tags`) |

## Where it falls short
- Soft Apps Law 1: `display.json` declares a display with no `app` — the folder is not an entry point.
- Soft Apps Law 3: the files are second copies; `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over.
- `display.json` declares `APK.audio/Gui/Display/SCANALIZER_Extractor_Document`; nothing publishes on it.
