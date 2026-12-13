# PageRecall

**Instant Full-Text Browser History Search, Tag-Grouped Bookmarks & Local Obsidian Markdown Export**  
本地网页全文秒搜、标签分组工作台与 Obsidian 零后端本地笔记归档

[Official Page](https://visagno.com/pagerecall/) · [Privacy Policy](https://visagno.com/pagerecall/privacy/) · [Visagno Studio](https://visagno.com/) · [Report a Bug / Feature Request](https://github.com/loemkie/pagerecall/issues)

---

## Overview

Remember a sentence you read last week, but forgot the title or URL? **PageRecall** turns Chrome into a 100% local full-text knowledge workspace powered by **SQLite WASM (OPFS FTS5)**—with zero backend servers, zero accounts, and zero outbound network requests.

## Key Features

- **Sub-Millisecond Full-Text Search (`0.3 ms`)**: Automatically extracts clean article text after 3 seconds of reading and indexes it locally in OPFS SQLite FTS5. Search via the dedicated workspace or type `pr <keyword>` in the Chrome Omnibox.
- **Tag-Grouped Super Bookmarks**: Organize pages into custom tag groups and star important items; starred and tagged pages are permanently protected from automatic expiry.
- **Direct Local Obsidian Export**: Bind your local Obsidian vault once via the browser's File System Access API to write clean Markdown notes (with YAML Frontmatter) into tag-named subfolders, or 1-click Copy / Download `.md` for Notion and Logseq.
- **Privacy by Architecture**: Enforces `connect-src 'none'` in Manifest V3 CSP, automatically skips Incognito windows, password pages, and banking domains, and strips tracking/secret URL parameters (`utm_*`, `token`, `key`).
- **Trilingual Interface**: Built-in support for **English**, **简体中文**, and **Română**.

## Changelog

### v1.1.0 (2026-12)
- Local SQLite WASM + OPFS FTS5 full-text search engine with Omnibox `pr` shortcut.
- Custom tag groups, starred collections, and 1-click popup tagging.
- Direct local Obsidian folder export via File System Access API + Copy/Download Markdown.
- Full English, Simplified Chinese, and Romanian localization.

## Feedback & Support

- **Bug reports & feature requests**: Please open an issue in [GitHub Issues](https://github.com/loemkie/pagerecall/issues).
- **Privacy & compliance**: See the [PageRecall Privacy Policy](https://visagno.com/pagerecall/privacy/).
- **Contact**: `loemkie@163.com`

---

*Note: The extension source code is maintained in a private repository. This public repository serves as the official documentation, changelog, and issue tracker for PageRecall by [Visagno](https://visagno.com/).*
