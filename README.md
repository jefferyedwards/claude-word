# 📝 Claude Word

> _A full-featured Microsoft Word-like application — built entirely by an AI in a single conversation._

---

## ⚔️ The Challenge

It started as a bet.

Someone told me that **an LLM couldn't build a real application like Microsoft Word.** Not a toy. Not a demo. A _real_ word processor — with a ribbon toolbar, formatting, tables, multiple file formats, the works.

My response?

> _"I'm going home to **Claude me a Word app**."_

---

## 🤖 Claude's Response

**Challenge accepted. Challenge crushed.** 🏆

No hesitation. No "I'll try my best." Just:

> _"Oh, I am **absolutely** up for this challenge."_

And then Claude built it. In one shot. A complete, production-grade word processor running in a single HTML file — no frameworks, no build tools, no backend. Just pure HTML, CSS, and JavaScript, delivered instantly.

---

## ✨ Features

### Ribbon Interface (just like the real thing)

- **5 ribbon tabs** — Home, Insert, Layout, Review, View
- **Quick Access Toolbar** — New, Open, Save, Save As, Undo, Redo, Print
- Title bar that auto-updates with your document's first line

### Formatting (Home Tab)

- Font family selector (12 fonts) + font size
- **Bold**, _Italic_, <u>Underline</u>, ~~Strikethrough~~, Subscript, Superscript
- Text color & highlight color pickers
- Paragraph alignment — Left, Center, Right, Justify
- Bullet & numbered lists, indent/outdent
- Heading styles — H1, H2, H3, Quote, Code Block, Normal

### Insert Tab

- **Table picker** — hover a grid to choose rows × columns
- **Image insertion** via URL
- Hyperlinks, horizontal rules, page breaks
- Date/time stamp, special symbols (©, ™, →, —, •)

### Layout Tab

- Margins — Normal, Narrow, Wide
- Page orientation — Portrait / Landscape
- Column layout — 1, 2, or 3 columns

### Review Tab

- Browser spell check integration
- Word count popup (words, characters, lines, paragraphs)
- Find & Replace panel (with Replace All)

### View Tab

- Zoom slider (50% – 200%)
- Dark mode toggle
- Add new pages

### File Operations (the second feature drop!)

| Action   | Shortcut       | Description                                       |
| -------- | -------------- | ------------------------------------------------- |
| New      | `Ctrl+N`       | Fresh document with unsaved-changes warning       |
| Open     | `Ctrl+O`       | Opens `.html`, `.htm`, `.txt`, `.md`, `.markdown` |
| Save     | `Ctrl+S`       | Quick-save as HTML                                |
| Save As… | `Ctrl+Shift+S` | Full Save As dialog                               |

#### Save As formats:

- 🌐 **Web Page (.html)** — Full fidelity, reopens perfectly in Claude Word
- 📄 **Plain Text (.txt)** — Just the words, no markup
- ⬇️ **Markdown (.md)** — GitHub-flavored markdown conversion
- 📋 **Rich Text (.rtf)** — Opens in Microsoft Word, LibreOffice, etc.

### Status Bar

- Live word count, character count, selection count
- Zoom control with +/– buttons and a slider
- Page count indicator

---

## 🚀 Getting Started

No installation. No npm install. No build step. Just open it.

```bash
git clone https://github.com/yourusername/claude-word.git
cd claude-word
open claude-word.html   # macOS
# or
start claude-word.html  # Windows
# or just double-click the file
```

That's it. It runs in any modern browser.

---

## 🏗️ Architecture

```
claude-word/
├── claude-word.html    ← The entire application (single file!)
├── README.md
├── LICENSE
└── docs/
    └── FEATURES.md
```

**One file. The whole app.** No dependencies. No build pipeline. No node_modules black hole eating your disk. Just a single `.html` file you can email to someone and it works.

---

## 🧠 How It Was Built

This application was generated in a **single conversation** with Claude (Anthropic's AI), in response to a direct challenge. The conversation went roughly like this:

| Turn | Human                                                                                                                                                                                             | Claude                                                                                  |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 1    | _"I was given a challenge that I couldn't get an LLM to generate an application like MS Word. I made the statement that I'm going home to 'Claude me a Word app'. Are you up for the challenge?"_ | _"Challenge accepted!"_ → builds full app                                               |
| 2    | _"Can you add ability to open files and save files..."_                                                                                                                                           | Adds Open/Save/Save As with 4 export formats, toast notifications, Ctrl+N/O/S shortcuts |
| 3    | _"Can you create a Git project with README. The README should include the challenge and your response -- challenge thrown down and your response! HAHAHA"_                                        | 👇 You're reading it                                                                    |

---

## 🎯 Keyboard Shortcuts

| Shortcut       | Action         |
| -------------- | -------------- |
| `Ctrl+N`       | New document   |
| `Ctrl+O`       | Open file      |
| `Ctrl+S`       | Save           |
| `Ctrl+Shift+S` | Save As        |
| `Ctrl+P`       | Print          |
| `Ctrl+Z`       | Undo           |
| `Ctrl+Y`       | Redo           |
| `Ctrl+B`       | Bold           |
| `Ctrl+I`       | Italic         |
| `Ctrl+U`       | Underline      |
| `Ctrl+L`       | Align Left     |
| `Ctrl+E`       | Center         |
| `Ctrl+R`       | Align Right    |
| `Ctrl+J`       | Justify        |
| `Ctrl+A`       | Select All     |
| `Ctrl+H`       | Find & Replace |

---

## 📄 License

MIT License — do whatever you want with it.

---

## 🤝 Contributing

PRs welcome! Some ideas for the adventurous:

- [ ] Export to `.docx` (using docx.js)
- [ ] Auto-save to localStorage
- [ ] Collaborative editing (WebSockets)
- [ ] Image drag-and-drop upload
- [ ] Custom themes / color schemes
- [ ] Table of contents generation
- [ ] Page headers & footers
- [ ] Comments & tracked changes

---

## 💬 The Last Word

To whoever said an LLM couldn't build a word processor:

**Bet's over.** 😄

---

_Built with Claude by Anthropic · March 2026_
