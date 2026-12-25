# gemini-desktop-intel

Public codebase intelligence hub for upstream **`bwendell/gemini-desktop`** (`v0.12.1`, MIT, pinned commit `6dae4a7e88fba61a4e17aa3a58902c7a2c4f779e`) — analyzing how the original author runs Google Gemini on Linux **before** any external bridge patch.

- **Live GitHub Pages Hub:** https://f1uxionf1uent.github.io/gemini-desktop-intel/
- **Upstream Repository:** https://github.com/bwendell/gemini-desktop
- **Clean Fork (Untouched):** https://github.com/F1uxionF1uent/gemini-desktop

## Key Finding

`bwendell/gemini-desktop` is **not** a binary port of Google's Windows executable. It is a cross-platform Electron 39 + React 19 + TypeScript 5.9 desktop wrapper that embeds `https://gemini.google.com/app` inside a frameless iframe, stripping `X-Frame-Options` and CSP `frame-ancestors` strictly for allowlisted Google/Gemini domains.

## Verified 5-Tool Metrics

| Stage / Tool | Output Type | Metrics |
| --- | --- | --- |
| **Archify CLI** (`archify/index.html`) | Official CLI (`validate` + `deliver`) | 9/9 checks passed, 0 errors, 0 warnings |
| **Graphify** (`graphify/graph.html`) | Official AST + semantic pass | 2,472 nodes, 5,056 edges (`EXTRACTED`: 4,746 / `INFERRED`: 310), 133 communities |
| **Understand Anything** (`understand-anything/index.html`) | Custom RTL view + `.ua/knowledge-graph.json` | 7 layers, 4 failure modes, 7-step onboarding tour |
| **codebase-memory-mcp 0.13.0** (`codebase-memory/index.html`) | Custom RTL view from official binary | 660 files, 5,517 nodes, 18,007 edges, 28 inbound callers on `getPlatformAdapter` |
| **Mem0 Local + Cloud** (`mem0/index.html`) | SQLite + JSON + Cloud (`user_id: gemini-desktop-repo`) | 18/18 local parity, 18 uploaded to Mem0 Cloud (0 errors) |

## External Public References

- [DeepWiki](https://deepwiki.com/bwendell/gemini-desktop)
- [Google Code Wiki](https://codewiki.google/github.com/bwendell/gemini-desktop)
- [Mem0 Cloud Dashboard](https://app.mem0.ai/dashboard) (`user_id: gemini-desktop-repo`)

## Local Preview

```bash
git clone https://github.com/F1uxionF1uent/gemini-desktop-intel.git
cd gemini-desktop-intel && python3 -m http.server 8000
```
