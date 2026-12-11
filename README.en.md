<div align="center">

<img src="images/logo.svg" width="128" alt="paper-craft-skills logo"/>

# paper-craft-skills

**Turn academic papers into polished method figures, visual slide decks, and in-depth articles — zero config, one command.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

[中文](./README.md) | English

<img src="examples/paper-illustrated/attention-is-all-you-need/transformer-overview-paper-figure.png" width="700" alt="Transformer architecture — generated from Attention Is All You Need"/>

<p>
  From arxiv link to publication-ready visuals, AIGC slide decks, and deep-dive articles.<br/>
  Drop a paper, pick a style, get output that looks like a human expert made it.
</p>

</div>

> [!NOTE]
> This repository is a fork of [zsyggg/paper-craft-skills](https://github.com/zsyggg/paper-craft-skills), with security hardening and other changes. All credit for the original project goes to its author.

<p align="center">
  <a href="#how-to-install">Install</a> ·
  <a href="#whats-inside">What's inside</a> ·
  <a href="#paper-deck--visual-slide-decks-that-dont-look-like-templates">paper-deck</a> ·
  <a href="#paper-comic--how-it-works">paper-comic</a> ·
  <a href="#paper-analyzer--deep-articles-that-read-like-a-human-expert-wrote-them">paper-analyzer</a> ·
  <a href="#wechat-article--publish-to-a-wechat-official-account">wechat-article</a> ·
  <a href="#license">License</a>
</p>

---

## How to install

**Copy this into Codex or Claude Code:**

```text
Please install EarthWind/paper-craft-skills for me.
GitHub: https://github.com/EarthWind/paper-craft-skills
```

That's it. The agent handles clone, symlink, and registration. **No API keys. No accounts.** If you prefer a terminal:

```bash
npx skills add EarthWind/paper-craft-skills
```

**Works with:** Codex · Claude Code · Cursor · Windsurf

---

## What's inside

<table>
<tr>
<td width="50%" align="center" valign="top">

### 🎨 paper-comic
**Paper → Method Figures**

<img src="examples/paper-illustrated/attention-is-all-you-need/transformer-overview-paper-figure.png" width="380"/><br/>
<sub>Transformer architecture — generated from <i>Attention Is All You Need</i></sub>

<br/>

Reads your paper → proposes what to draw → you confirm → generates.

| Style | Vibe |
|-------|------|
| **paper-figure** | Publication-grade diagrams |
| **sketchnote** | Bright, warm hand-drawn study notes |
| **editorial** | Parchment-and-ink-blue report figures, matching editorial articles |

</td>
<td width="50%" align="center" valign="top">

### 📄 paper-analyzer
**Paper → Deep Articles**

<img src="images/hero_banner.png" width="380"/><br/>
<sub>Paper → polished HTML article with formulas, code cross-reference, and choice of style</sub>

<br/>

Reads the full paper → searches GitHub for code → writes in your chosen style.

| Feature | |
|---------|--|
| 🌐 Output | **HTML** — share anywhere, read on mobile |
| 📐 Formulas | **KaTeX** rendering |
| 📊 Diagrams | **Mermaid** architecture charts |
| ⚡ Setup | **Zero config** — no API keys |

</td>
</tr>
<tr>
<td colspan="2" align="center" valign="top">

### 🖼️ paper-deck
**Paper → Visual Slide Deck**

<img src="images/paper_deck_intro.png" width="380"/><br/>
<sub>Paper/article → analysis → outline → visual prompts → PPTX/PDF</sub>

<br/>

Reads your paper → plans the deck → generates slide images → exports PPTX/PDF.

| Output | |
|--------|--|
| 🎞️ Slides | 16:9 visual pages |
| 📦 Export | `.pptx` + `.pdf` |
| 🛠️ Edits | Regenerate any page |

</td>
</tr>
</table>

---

## paper-deck — Visual slide decks that don't look like templates

`paper-deck` turns a paper, article, or technical note into a designed slide deck. It first builds a deck brief and slide-by-slide outline, then writes reproducible visual prompts, generates polished 16:9 slide images, and merges them into `.pptx` and `.pdf`.

It is built for iteration: every page has its own prompt, so you can ask for precise changes like “make slide 5 more journal-like”, “replace slide 8 with a real benchmark chart”, or “keep the layout but switch the cover to liquid glass”.

<p align="center">
  <img src="images/paper_deck_styles.png" width="640"/>
  <br/><sub>Four compact style presets for the same paper topic</sub>
</p>

| Style | Best for |
|-------|----------|
| **journal-minimal** | Nature/IEEE-inspired academic decks and thesis defenses |
| **business-research** | Strategy memos, industry research, investor/client briefings |
| **warm-notes** | Study-note explanations, teaching, approachable paper walkthroughs |
| **liquid-glass** | Apple-inspired visual chapters, covers, and high-impact section pages |

It also supports real source visuals. When a PDF contains strong figures, tables, plots, or screenshots, the skill plans which slides should use them, where they should be cropped, and how they should be framed. Real visuals can be mounted into clean academic panels, evidence blocks, or glass-style layouts instead of being hallucinated from scratch.

```bash
/paper-deck https://arxiv.org/abs/1706.03762
/paper-deck /path/to/paper.pdf --style journal-minimal --slides 12
/paper-deck notes.md --style liquid-glass
```

---

## paper-comic — How it works

```text
/paper-comic https://arxiv.org/abs/1706.03762

Reads the paper, then recommends:

  I suggest 6 figures:
  1. Cover: one-line contribution + visual anchor
  2. Transformer architecture overview
  3. Self-attention mechanism
  4. Multi-head attention detail
  5. Encoder / Decoder Block
  6. Key results

  Or generate only 1 overview figure, or expand to 8 detailed mechanism figures.
  Language? [Chinese / English]  Style? [sketchnote / paper-figure / editorial]  Scope and count?
```

### Example outputs

<p align="center">
  <img src="examples/paper-illustrated/attention-is-all-you-need/transformer-overview-paper-figure.png" width="550"/>
  <br/><b>paper-figure</b> — clean, publication-grade
</p>

<p align="center">
  <img src="examples/paper-illustrated/attention-is-all-you-need/self-attention-sketchnote.png" width="350"/>
  <br/><b>sketchnote</b> — bright, warm, approachable
</p>

> Full walkthrough: [examples/paper-illustrated/attention-is-all-you-need](./examples/paper-illustrated/attention-is-all-you-need)

---

## paper-analyzer — Deep articles that read like a human expert wrote them

**Not a paper translator — a re-interpreter.** It reads the full paper, searches GitHub for open-source implementations, cross-references code with the paper, and writes in your chosen style.

### Four writing styles

<p align="center">
  <img src="images/styles_comparison.png" width="700"/>
</p>

| Style | Reads like | Use it for |
|-------|-----------|------------|
| **storytelling** | A viral blog post — hooks, analogies, golden takeaway | WeChat, Twitter, blogs |
| **academic** | A peer-reviewed deep dive — KaTeX formulas, comparison tables | Lab meetings, lit reviews |
| **concise** | A cheat sheet — Mermaid diagram + key data table | Quick understanding |
| **editorial** | A research brief — parchment-and-ink-blue print layout, conclusion first, key numbers, captions that state a judgment | Lab handouts, white papers, print / PDF, formal sharing |

The **editorial** layout follows [tw93/Kami](https://github.com/tw93/Kami) (MIT): warm parchment page, a single ink-blue accent, serif type, no shadows or gradients. Pair it with paper-comic's `editorial` style so the illustrations share the same paper and ink.

<p align="center">
  <img src="images/styles_editorial.png" width="860" alt="editorial style sample: Attention Is All You Need"/>
  <br/><sub>editorial sample: <i>Attention Is All You Need</i> (header and key numbers · method and figures · experimental evidence). Full page: <a href="examples/editorial/attention-is-all-you-need.html">examples/editorial/attention-is-all-you-need.html</a></sub>
</p>

### Features

<table>
<tr>
<td width="50%" align="center">
<img src="images/formula_feature.png" width="360"/><br/>
<b>Formula Explanation</b><br/>
Extracted paper formulas with symbol-by-symbol breakdown
</td>
<td width="50%" align="center">
<img src="images/code_feature.png" width="360"/><br/>
<b>Code Analysis</b><br/>
Aligns paper concepts with the GitHub source code
</td>
</tr>
</table>

```bash
/paper-analyzer https://arxiv.org/abs/1706.03762   # arxiv link
/paper-analyzer /path/to/paper.pdf                  # local PDF
/paper-analyzer                                     # then paste text
```

---

## wechat-article — Publish to a WeChat Official Account

Turns an article HTML written by paper-analyzer into a **copy-and-paste** WeChat Official Account post, plus a minimal cover.

```text
/wechat-article path/to/storytelling.html
```

| Problem | Fix |
|---------|-----|
| The WeChat editor strips `<style>` and `class` | Every element gets inline styles |
| Local images break after pasting | Re-encoded as JPEG and embedded as base64: one self-contained file |
| KaTeX and Mermaid do not render | Formulas become plain text (overridable per formula); Mermaid is dropped or replaced by a PNG |
| External links are not allowed in the body | URLs move to a numbered reference list at the end |

The resulting `wechat.html` shows the title, digest and a "copy article" button at the top; paste into the WeChat editor and you are done. The cover follows "one visual metaphor, at most one word", and `make_cover.py` locates the subject and crops a 2.35:1 banner and a 1:1 thumbnail.

---

## License

[MIT](./LICENSE)

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=zsyggg/paper-craft-skills&type=Date)](https://star-history.com/#zsyggg/paper-craft-skills&Date)
