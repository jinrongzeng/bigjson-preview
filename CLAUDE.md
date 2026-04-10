# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Vue 2 + Vite project demonstrating large JSON data visualization with truncation and modal expansion.

**Tech Stack:**
- Vue 2.7
- Vite 5.x with @vitejs/plugin-vue2
- vue-json-pretty - JSON tree visualization with lazy loading
- ant-design-vue@1.x - UI components (modal, button)

## Commands

```bash
npm install    # Install dependencies
npm run dev    # Start dev server (http://localhost:5173)
npm run build  # Production build
npm run preview # Preview production build
```

## Architecture

**Single Component App** - All logic resides in `src/App.vue`:
- `cloneAndTruncate()` - Deep clones data, truncates strings >150 chars to preview, stores originals in module-level `ORIGINAL_DATA` Map
- `handleNativeClick()` - Click handler on vue-json-pretty DOM, matches clicked text against `ORIGINAL_DATA` using quote-stripped comparison
- `getFormattedContent()` - If modal content is valid JSON string, formats it with indentation

**Key Implementation Notes:**
- vue-json-pretty renders JSON keys without quotes (e.g., `{id:1}` vs `{"id":1}`), so click matching strips quotes from both display text and stored original data
- Original data stored as-is (with quotes), matching done by comparing stripped versions
- Modal auto-detects JSON strings and formats them via `JSON.parse`/`JSON.stringify`
- Copy uses `navigator.clipboard.writeText()` (not `this.$copyText` which doesn't exist in Vue/Ant Design)

## Data Structure

```javascript
[
  { name: '近三月', default: true, value: 100 },
  { name: '广东省', default: false, value: '{"type":"Feature",...}' }, // large GeoJSON string
  // ...
]
```

Large string values (>150 chars) are stored in `ORIGINAL_DATA` Map, displayed as truncated preview in the tree.
