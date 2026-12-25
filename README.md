# CAPTURE.Document

> 🔍 **Document & Word Extractor** — retired to a pointer. The code this repository used to carry lives, and is built, in **Scanalyzer.Like.audio**; there is no second copy here any more.

📚 **Wiki:** [Documentation/README.md](Documentation/README.md) — [principles](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md), [architecture](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md), [delivery](Documentation/%F0%9F%8C%8DPublishing/DELIVERY.md).

---

## Where the code is
Until 2026-10-30 this repository held byte-identical copies of Scanalyzer source with no build of its own, kept in step by a sync script; copies drifted twice (`ocr.ts`, `svgConverter.ts`). The copies were removed (LOOSE-capture-capture-document). Edit, build and test the originals — paths under `PODS/POD.THIN/Softapps/`:

| Was here | Lives at | How it runs |
|---|---|---|
| `documentBreakout.ts` | retired: deleted with the old Scanalyzer web shell (SCANALYZER.Like.audio `5532d3c`) | not in any build |
| `docx_plugin.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/plugins/docx_plugin.rs`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/plugins/docx_plugin.rs) | compiled into `apkaudio_graphics_suite` (`cargo build` / `cargo test` in `graphics_suite_rs`; server default `127.0.0.1:26303`) |
| `word_analyzer.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/word_analyzer.rs`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/word_analyzer.rs) | compiled into `apkaudio_graphics_suite` (`cargo build` / `cargo test` in `graphics_suite_rs`; server default `127.0.0.1:26303`) |

### What is still here
| File | What it is |
|---|---|
| `display.json` | Launcher pointer (Scanalyzer `1 · Scan`, stage 10): `"route": "#/scanalyzer"`, so the Launch Pad opens the OS Scanalyzer window (`OS/Window Manager/launch-app`) instead of this folder. No `topic`, `entry` or `app` — nothing here publishes or serves a page. |

Nothing here publishes on the bus; the dead `topic` this manifest used to declare was dropped (2026-10-30 audit).

* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Document

## End state (decided 2026-10-30)
This repo stays as a **launcher alias**: one `display.json` with a `route` into the OS Scanalyzer window, plus this wiki. It is not archived — the tile keeps its place in Scanalyzer `1 · Scan` and the history of the retired copies stays reachable. No other repo links to this folder's path (Scanalyzer's `01_CAPTURES` symlink was removed 2026-10-30, SCANALYZER 1dc4f43).

## 📚 Documentation
The wiki — principles, architecture, delivery — starts at [Documentation/README.md](Documentation/README.md).

## Manual and references
* [User manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md)
* [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md)
* [Character of the code](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md)
* [Development ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
