# CAPTURE.Document

> 🔍 **Document & Word Extractor** — the document-breakout and word-analysis pieces of Scanalyzer, kept as their own repository in the APK.audio Softapps suite.

---

## 🧩 Architectural Role
* **Family**: CAPTURE (Scanalyzer extractors)
* **Category**: Extractor — documents (DOCX/DOC, PDF) and free text
* **Pipeline Stage**: Scanalyzer `1 · Scan`, stage `10` (from `display.json`)

---

## ⚙️ Repository Overview
Three source files, no build file. Each is a byte-identical copy of a file that is compiled and run inside **Scanalyzer.Like.audio** (`APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/`):

| File here | Runs from | What it does |
|---|---|---|
| `documentBreakout.ts` | `Web_Front/src/documentBreakout.ts` (used by `Web_Front/src/shell/inspector/`) | `extractDocxImages(file)` unzips a `.docx` with JSZip and returns every file under `word/media/` as a data-URL image with its size. `extractPdfPagesAsImages(file, maxPages = 20)` renders PDF pages at scale 1.5 through PDF.js (worker loaded from cdnjs) to PNG data URLs. |
| `docx_plugin.rs` | `graphics_suite_rs/src/plugins/docx_plugin.rs` (called by `file_sorter.rs`) | `DocxPlugin::parse_file(path, ext)` / `parse_bytes(body, ext)`: for OpenXML (`PK` header) reads `word/document.xml` (word count, `<w:p` paragraph count, 500-char text snippet) and `docProps/core.xml` (`dc:title`, `dc:creator`); a legacy OLE `.doc` is identified and tagged only. Returns `DocxMetadata` with `#ms_word`, `#docx_document`, `#word_count_<n>`… tags. |
| `word_analyzer.rs` | `graphics_suite_rs/src/word_analyzer.rs` (called by `graphics_suite_rs/src/main.rs`) | `WordAnalyzer::analyze_text(text)`: lower-cases and tokenises (splitting on `_` and `-` too), drops a small stop-word list, and reports totals, the 25 most frequent words, up to 15 model/part codes (tokens with a digit, ≥3 chars) and up to 15 candidate project names (alphabetic, ≥4 chars). |

Nothing in this repository builds or runs on its own: the TypeScript needs `pdfjs-dist` and `jszip` from the Scanalyzer `Web_Front` package, the Rust needs `serde` and `zip` from `graphics_suite_rs/Cargo.toml`. To change behaviour, edit the Scanalyzer copies, then run `python3 01_CAPTURES/sync_copies.py --write` there (the root `scanalyzer.yml` runs `--check`).

`display.json` declares the window topic `APK.audio/Gui/Display/SCANALIZER_Extractor_Document` and no `app`; none of these files publishes on the bus.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: none of its own (no `app` key in `display.json`); the functions are reached through Scanalyzer.Like.audio.
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Document
* **Also linked as**: `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.Document` (symlink to this folder).

---

## 🧭 Philosophy
1. **Never throw on a bad document.** Every extractor returns an empty or partial result instead of failing: the TS functions catch and `console.warn`, an unreadable image measures 0 × 0, and `DocxPlugin` returns `empty()` when the file will not open and simply skips a missing XML part (`documentBreakout.ts`, `docx_plugin.rs`).
2. **Read the container, not a library's idea of it.** DOCX is treated as what it is — a ZIP of XML — and read with a plain archive and string scanning, no Office dependency (`docx_plugin.rs` `strip_xml_tags`, `extract_xml_element_text`; `documentBreakout.ts` `word/media/`).
3. **Identify by bytes as well as by name.** OpenXML is recognised by the `PK\x03\x04` magic and legacy Word by the OLE compound header, so a misnamed file is still classified (`docx_plugin.rs`).
4. **Bounded output.** Snippets stop at 500 characters, frequency lists at 25, code/name lists at 15, PDF breakout at 20 pages (`docx_plugin.rs`, `word_analyzer.rs`, `documentBreakout.ts`).
5. **Results are tags.** Findings come back as `#hashtags` for the `.PEAK` / search index rather than as a new schema (`docx_plugin.rs`).

Against the soft-app doctrine (`APK:Documentation/🏛Philosophy/Soft Apps/`): this folder declares a display but holds no entry point (Law 1), and its files are second copies of Scanalyzer source (Law 3).

## 📚 Documentation
The wiki — principles, architecture, delivery — starts at [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
