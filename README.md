# Claude JSON to Markdown Converter

![Offline](https://img.shields.io/badge/Offline-100%25%20local-067647)
![Single File](https://img.shields.io/badge/Architecture-Single%20HTML%20File-c96442)
![License](https://img.shields.io/badge/License-Apache%202.0-blue)

A lightweight browser tool that runs completely locally and offline to convert exported Claude conversations (`conversations.json`) into clean Markdown files — no server, no external dependencies, and no tracking.
(German interface)

---

## ✨ Features

- **100% local & offline:** All processing happens directly in your browser. No data ever leaves your computer.
- **Drag & Drop:** Simply drop your `conversations.json` into the browser window or select it with a click.
- **Flexible export options:**
  - Download an individual conversation as a `.md` file
  - Export all conversations combined into a single `.md` file
  - Download all conversations individually packaged in a **ZIP archive** (no external libraries)
- **Formatting settings:**
  - Show or hide timestamps for each message
  - Optionally add YAML frontmatter (`title`, `created_at`, `updated_at`, `uuid`)
  - Include `Thinking` blocks as well as tool calls/results as collapsible `<details>` blocks
- **Preview & Search:** Full-text search across titles and message contents, plus a built-in Markdown preview with copy-to-clipboard support.
- **Filename sanitization:** Automatic, unique filenames in the format `YYYY-MM-DD_title.md` (including umlaut transliteration).
- **Automatic dark mode:** Automatically adapts to your system theme preference.

---

## 🚀 Quick Start

### 1. Export your data from Claude

1. Open Claude in your browser and go to **Settings**.
2. Select **Privacy** → **Export data**.
3. Download the `manifest.json` file using the link from your email.
4. Open `manifest.json` in a text editor, download `conversations-000.zip` via the link provided inside, and unzip it.
5. Inside, you will find the `conversations.json` file.

### 2. Launch the converter

1. Download [`claude-to-markdown.html`](./claude-to-markdown.html) from this repository.
2. Double-click it to open in any modern browser (Chrome, Firefox, Edge, Safari).
3. **No installation**, no web server, and no internet connection required.

### 3. Convert & Download

1. Drag your `conversations.json` onto the drop zone or click **Datei auswählen** (Select file).
2. Adjust the desired options if needed (timestamps, YAML frontmatter, thinking/tool blocks).
3. Use the search bar to filter conversations, or click **Vorschau** (Preview) to inspect the generated Markdown beforehand.
4. Download individual files with **.md laden** (Download .md), everything combined with **Alles als .md** (All as .md), or all individual files bundled with **Alle als ZIP** (All as ZIP).

---

## 🔧 Technical Details

- **Single-file architecture:** HTML, CSS, and JavaScript are completely contained within a single file (`claude-to-markdown.html`).
- **No external dependencies:** No CDNs, web fonts, or external scripts are loaded.
- **Built-in ZIP builder:** ZIP creation uses pure JavaScript (Store method including CRC32 checksum and UTF-8 filename flag `0x0800`).
- **Supported message formats:**
  - Classic `msg.text` fields as well as structured `msg.content` arrays (`text`, `thinking`, `tool_use`, `tool_result`).
  - Both an array of conversations (standard export) and a single conversation object with `chat_messages`.
- **Browser compatibility:** All current versions of Firefox, Chrome, Edge, and Safari.

---

## 🙏 Acknowledgments / Credits

The conversion logic is based on Simon Willison's Observable notebook [Convert Claude JSON to Markdown](https://observablehq.com/@simonw/convert-claude-json-to-markdown).

---

## 📄 License

This project is licensed under the **Apache License 2.0**.  
You can find the full license text at [apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0) (optionally, you can also include a `LICENSE` file in your repository).

```text
Copyright 2026 [Your Name / GitHub Handle]

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
