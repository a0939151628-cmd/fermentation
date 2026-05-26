# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains a single self-contained HTML file (`fermentation.html`) — a bilingual (Traditional Chinese / English) lab notebook for a fermentation experiment. There is no build system, no package manager, and no external dependencies beyond Google Fonts (loaded via CDN). Open the file directly in a browser to run it.

## Architecture

Everything lives in `fermentation.html`: HTML structure, embedded `<style>`, and an inline `<script>` block. There are three logical sections:

- **Timer** — configurable countdown (40/50/60 min) with automatic 10-minute checkpoint alerts. Drives checkpoint badge rendering and auto-advances the time-point selector on each checkpoint.
- **Log Entry form** — captures observations per experimental group and time point, then persists them.
- **Records table** — displays all saved records sorted by time point then group order (水→葡萄糖→澱粉→麥芽糖), with per-row deletion and CSV export.

## Storage

Data is persisted via `window.storage.get(key)` / `window.storage.set(key, value)` — an **async**, non-standard key-value API (not `localStorage`). This is a platform-provided API; calling `window.storage` in a standard browser will fail. The storage key is `fermentation_records_v1`.

Each record object has the shape:
```js
{ id, group, timepoint, bubble, color, note, savedAt }
```

## Design System

CSS custom properties are defined on `:root`: `--paper`, `--paper-dark`, `--ink`, `--rust`, `--moss`, `--amber`, `--teal`, `--line`, `--shadow`. All colours reference these tokens. The visual style is a paper/print aesthetic with hard-offset box shadows (`6px 6px 0 var(--ink)`) and 2px offset on `:hover` for interactive elements.

## Bilingual Convention

UI labels follow the pattern `Chinese · English` or `Chinese (English)`. New UI text should maintain both languages in the same style.
