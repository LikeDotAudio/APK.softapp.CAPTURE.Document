# Architecture — CAPTURE.Document

## Use
There is nothing to open here. The functions run inside Scanalyzer:
- **In the browser** — Scanalyzer's inspector and document modal (`Web_Front/src/shell/inspector/`, `Web_Front/src/shell/overlays/docModal.ts`) call `documentBreakout.ts` to show a DOCX's embedded images or a PDF's pages.
- **On the command line / graphics-suite server** — `graphics_suite_rs` (binary `apkaudio_graphics_suite`) calls `DocxPlugin` from `file_sorter.rs` while indexing a folder, and `WordAnalyzer::analyze_text` from `main.rs` (lines 175, 217).

## Files
| File here | Original in Scanalyzer | Entry points |
|---|---|---|
| `documentBreakout.ts` | `Web_Front/src/documentBreakout.ts` | `extractDocxImages(file)` — JSZip, every `word/media/*` as a data-URL image with its size; `extractPdfPagesAsImages(file, maxPages = 20)` — PDF.js (worker from cdnjs), scale 1.5, PNG data URLs. |
| `docx_plugin.rs` | `graphics_suite_rs/src/plugins/docx_plugin.rs` | `DocxPlugin::parse_file(path, ext)`, `parse_bytes(body, ext)` → `DocxMetadata` (word and paragraph counts, 500-char snippet, `dc:title`, `dc:creator`, tags). Legacy `.doc` is identified and tagged only. |
| `word_analyzer.rs` | `graphics_suite_rs/src/word_analyzer.rs` | `WordAnalyzer::analyze_text(text)` → totals, top 25 words, up to 15 model/part codes (tokens with a digit, ≥ 3 chars), up to 15 project names (alphabetic, ≥ 4 chars), after a stop-word filter. |
| `display.json` | — | Launch-grid manifest (Scanalyzer `1 · Scan`, stage 10); no `app`. |

## Dependencies
TypeScript: `pdfjs-dist`, `jszip` from Scanalyzer `Web_Front/package.json`. Rust: `serde`, `zip` from `graphics_suite_rs/Cargo.toml`. Nothing here compiles on its own. Also reachable as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.Document`.
