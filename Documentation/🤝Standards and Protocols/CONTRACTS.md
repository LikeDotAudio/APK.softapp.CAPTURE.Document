# Contracts — CAPTURE.Document

This repository keeps one manifest. It has no topic, port, page, route handler or command.

## Manifest: `display.json`
| Key | Value | Kept by |
|---|---|---|
| `id` | `SCANALIZER_Extractor_Document` | `display.json:2` |
| `name` | `Document & Word Extractor (opens Scanalyzer)` | `display.json:3` |
| `icon` | the tile icon | `display.json:4` |
| `group`, `subGroup`, `stage` | `Ingest & Capture`, `Scanners & Classifiers`, `10` | `display.json:5`, `:6`, `:7` |
| `class` | `execution` | `display.json:8` |
| `route` | `#/scanalyzer` | `display.json:9` |
| `description` | text of the tile | `display.json:10` |
| `autostart` | `false` | `display.json:11` |

## OS side
* The OS display `Document & Word Extractor` names this folder with `launcher` (`OS/Document & Word Extractor/display.json:10`).
* The same OS file declares the window route `#/scanalyzer` (`OS/Document & Word Extractor/display.json:9`).
* The walker is `WEB.OsApi/SRC/osapi/apps.py:270`. A `display.json` in this folder wins over the mirror.

## Related server route (not owned here)
The Scanalyzer graphics server has `POST /api/docx-parse` (`Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/server.rs:181`). Its default port is 26303.

## Audit coverage
Read: `README.md`, `display.json`. This repository holds no other first-party file outside `Documentation/`.
