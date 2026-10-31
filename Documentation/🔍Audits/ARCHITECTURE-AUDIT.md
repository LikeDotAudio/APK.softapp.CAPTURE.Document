# 🔍 Architecture audit — CAPTURE.Document (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A pointer repo: a `display.json` menu entry ("Document & Word Extractor", Scanalyzer `1 · Scan`) and a README mapping the retired files to their originals in SCANALYZER.Like.audio (`documentBreakout.ts`, `docx_plugin.rs`, `word_analyzer.rs`). No code since 2026-10-30.

Sampled: every tracked file (`display.json`, README).

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| OS launch grid (WEB.OsApi walker) | `display.json` with `"route": "#/scanalyzer"` — a launcher pointer that opens the OS Scanalyzer window | Conformist |
| SCANALYZER.Like.audio | README links to `Web_Front/src/documentBreakout.ts`, `graphics_suite_rs/src/{plugins/docx_plugin.rs,word_analyzer.rs}`; Scanalyzer symlinks `01_CAPTURES/CAPTURE.Document` to this folder (removal handed off) | — (pointer; symlinked into) |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 2 | Owns no behaviour by design (a launcher alias). Only tie left is Scanalyzer's inbound symlink (handoff filed). |
| Boundary Integrity | 3 | Nothing to wrap. |
| Duplication Control | 3 | One source of truth in Scanalyzer. |
| Testing & Contracts | 3 | Nothing executable; `display.json` names only a live route. |
| Change management | 3 | Manifest says it is a pointer; end state (launcher alias) recorded. |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — single source.** The [README](../../README.md) explains the copies drifted twice and points at the originals; nothing is duplicated now.
2. **Inbound symlink — waiting on SCANALYZER.Like.audio (handoff filed).** `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.Document` still links this folder in. This repo's side is done (README/ARCHITECTURE name it as Scanalyzer's to drop, the end state is recorded); the link itself is Scanalyzer's change.
