# `keel-text`

Local-first structured prose editor and multi-pane native writing workspace written in Pure [Keel](https://github.com/jihuayu/keel), built on [`keel-ui`](https://github.com/jihuayu/keel-ui) and [`keel-data`](https://github.com/jihuayu/keel-data).

## Architectural Boundary

`keel-text` separates **custom-painted prose surface rendering** from **native-first workspace chrome**:

- **Custom-Painted Prose Surface (`x.text.page`)**: Renders multi-span paragraphs, inline & display math, syntax-highlighted code blocks, pipe tables, captioned figures, breathing baseline-locked carets, and gliding multi-line selections onto a single `keel-ui` `Canvas` (`CanvasTape` + `ShapedParagraph` + headless `TextInputClient` IME bridge) with zero per-paragraph native widget bloat.
- **Native-First Workspace Shell (`x.text.workspace`, `x.text.store`)**: Composes card overviews, multi-column split panes, staging trays, quick switchers, command palettes, live-preview settings, `AgentBridge` human-AI co-editing (`undo_source(.Agent)`), and SQLite FTS5 local notebooks directly from standard `keel-ui` (`x.ui`) and `keel-data` (`x.sqlite`) packages.

## Packages

| Package | Description |
| :--- | :--- |
| `x.text.doc` | Immutable persistent block & inline AST, interned `MarkSet`s, and text/node/cell-grid `Selection` models |
| `x.text.engine` | Deterministic clock-free transaction engine (`apply` / `preview`), reversible edit primitives, and `SeekableClock`-verifiable intent logs |
| `x.text.rules` | Modular zero-cross-import editing policies: live Markdown shorthands, toggleable notation ghosts, auto-pairs, UAX #29 CJK/Latin typography, and inline `#tag`s |
| `x.text.math` | Pure-Keel TeX & Typst-style math parser and OpenType `MATH` table box layout lowered to `CanvasTape` paths |
| `x.text.syntax` | Incremental lexer and highlight-group tokenizer for fenced code blocks |
| `x.text.export` | Clean Markdown (with YAML frontmatter), HTML, cell-range TSV, and vector PDF export/import pipelines |
| `x.text.page` | Viewport-windowed block sketching, spring-driven block/table/caret choreography, and `CanvasTape` + `TextInputClient` + virtual accessibility binding |
| `x.text.store` | Local-first `x.sqlite` notebook storage with `O(Δ)` block persistence, automatic verified backups, and FTS5 + structured query DSL |
| `x.text.workspace` | Card overview, multi-column split workspace, staging tray, quick switcher, command palette, customizable keymaps, and `AgentBridge` integration |

## Repository Layout

- `x/text/` — Core headless editor engine, formatting rules, math/syntax layout, page surface renderer, and workspace packages
- `cmd/keel_text/` — Desktop and Web application entry point
- `tests/` — Deterministic transaction replay, typography rule, layout sketching, and UI conformance suites
- `scripts/test.sh` — Standalone verification script
