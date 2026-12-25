# Manual — Document & Word Extractor

This manual uses ASD-STE100 Simplified Technical English.

## Purpose
The tile **Document & Word Extractor** opens the Scanalyzer window of the OS. This repository holds only the tile.

![The Scanalyzer application](../%F0%9F%93%B8Shots/scanalyzer.png)

*The Scanalyzer web application, which the window frames. There is no scanned folder yet.*

## Before you start
* Use a current Chrome or Edge browser.
* Open the OS page of the portal.

## Start
1. Open the Launch Pad.
2. Select the tile **Document & Word Extractor (opens Scanalyzer)**.
3. Wait for the Scanalyzer window.

## Screen
The Scanalyzer has the tabs SCANALYZE, SONG, DEVICES, 3D, 4D, 2D, Examiner, Favorites, Extractor and Rename. The main button is **Scan a New Directory**.

## Operation
1. Select **Scan a New Directory** and choose a folder.
2. Wait for the scan to finish.
3. Open the tab that you need.
4. See the Scanalyzer documentation for each tab.

**CAUTION:** The notice on the screen says that the application writes small `.PEAK` files beside your audio files.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| No DOCX or PDF page view is visible | The page script for the document breakout was removed from the web app | Read the limits below. |
| A sign-in dialog shows | The bus needs an operator identity | Fill in the dialog, or select Cancel. |
| The tile does nothing | The OS page is not served | Start the portal and reload. |

## Limits
* This repository has no code.
* The Scanalyzer web app does not call the DOCX server route. The server code still has it.
