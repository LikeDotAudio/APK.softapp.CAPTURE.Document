# Delivery — CAPTURE.Document

## Build and test
None in this repo: no build file, no tests, no CI. The code is built where the originals live — Scanalyzer's `Web_Front` (Vite) for `documentBreakout.ts`, `graphics_suite_rs` (`cargo build`) for the Rust. `.apk.scripts/smoke.py` (root) checks only that HEAD is on origin — see [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

## Where it lands
- **The browser half** ships inside Scanalyzer's bundle: the APK.audio root's `.github/workflows/ci.yml` builds `Web_Front` (`wasm-pack` ×2, `npm ci`, `npx vite build --base ./`) on a push to the root's `main` and uploads it with `PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/deploy.py` → `https://apk.audio/APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html`. Scanalyzer is also live at https://scanalyzer.like.audio/.
- **The Rust half** is compiled into `apkaudio_graphics_suite` only where someone runs `cargo build` in `graphics_suite_rs`; no workflow builds or ships that binary.
- The files themselves are copied with the Softapps tree into WEB.Frontend-Assets and Storage-Portal (`DATABASE.server.SQL`) images and uploaded to `https://apk.audio/APK:Softapps/CAPTURE/CAPTURE.Document/` as source; nothing loads them from there.

## Not automated
Keeping these copies identical (`SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over); any test of the extractors; building the graphics-suite binary.

Repository: `https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Document`
