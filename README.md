<div align="center">

<img src="images/logo.svg" width="128" alt="paper-craft-skills logo"/>

# paper-craft-skills

**把学术论文变成精美的方法图解、高质感 AIGC 幻灯片和深度长文。零配置，一行命令。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

中文 | [English](./README.en.md)

<img src="examples/paper-illustrated/attention-is-all-you-need/transformer-overview-paper-figure.png" width="700" alt="基于 Attention Is All You Need 生成的 Transformer 架构图"/>

<p>
  输入 arxiv 链接，选择风格，输出像人类专家手笔的图解、PPT 和文章。
</p>

</div>

> [!NOTE]
> 本仓库 fork 自 [zsyggg/paper-craft-skills](https://github.com/zsyggg/paper-craft-skills)，在原项目基础上做了安全加固等修改。原项目版权归原作者所有。

<p align="center">
  <a href="#怎么安装">怎么安装</a> ·
  <a href="#三个技能">三个技能</a> ·
  <a href="#paper-deck--不像模板的视觉幻灯片">paper-deck</a> ·
  <a href="#paper-comic--怎么用的">paper-comic</a> ·
  <a href="#paper-analyzer--一篇论文四种写法">paper-analyzer</a> ·
  <a href="#wechat-article--转成公众号图文">wechat-article</a> ·
  <a href="#许可证">许可证</a>
</p>

---

## 怎么安装

**把这段话复制到 Codex 或 Claude Code 里：**

```text
请帮我安装 EarthWind/paper-craft-skills
GitHub：https://github.com/EarthWind/paper-craft-skills
```

AI agent 会自动克隆、配置、注册 skill。**不需要 API key，不需要注册账号。** 如果想用终端：

```bash
npx skills add EarthWind/paper-craft-skills
```

**支持：** Codex · Claude Code · Cursor · Windsurf

---

## 三个技能

<table>
<tr>
<td width="50%" align="center" valign="top">

### 🎨 paper-comic
**论文 → 方法图解**

<img src="examples/paper-illustrated/attention-is-all-you-need/transformer-overview-paper-figure.png" width="380"/><br/>
<sub>Transformer 架构图 — 基于 <i>Attention Is All You Need</i> 生成</sub>

<br/>

读完论文 → 推荐画什么 → 你确认 → 生成。

| 风格 | 效果 |
|------|------|
| **paper-figure** | 论文级别专业图表 |
| **sketchnote** | 明亮温暖的手抄报式研究笔记 |
| **editorial** | 暖纸墨蓝的纸刊插图，与 editorial 长文配套 |

</td>
<td width="50%" align="center" valign="top">

### 📄 paper-analyzer
**论文 → 深度长文**

<img src="images/hero_banner.png" width="380"/><br/>
<sub>论文 → 精美排版 HTML 文章，含公式、代码对照、多种风格</sub>

<br/>

读完论文全文 → 搜索 GitHub 源码 → 按你选的风格写作。

| 特性 | |
|------|--|
| 🌐 输出 | **HTML** — 手机/桌面都能看 |
| 📐 公式 | **KaTeX** 渲染 |
| 📊 图表 | **Mermaid** 架构图 |
| ⚡ 配置 | **零配置** — 不需要任何 API key |

</td>
</tr>
<tr>
<td colspan="2" align="center" valign="top">

### 🖼️ paper-deck
**论文 → 视觉幻灯片**

<img src="images/paper_deck_intro.png" width="380"/><br/>
<sub>论文/文章 → 分析 → 大纲 → 视觉提示词 → PPTX/PDF</sub>

<br/>

读完论文 → 规划 deck → 生成 slide image → 导出 PPTX/PDF。

| 输出 | |
|------|--|
| 🎞️ 幻灯片 | 16:9 视觉页面 |
| 📦 导出 | `.pptx` + `.pdf` |
| 🛠️ 返修 | 任意页可重生成 |

</td>
</tr>
</table>

---

## paper-deck — 不像模板的视觉幻灯片

`paper-deck` 可以把论文、文章或技术笔记变成一套有设计感的幻灯片。它会先生成 deck brief 和逐页大纲，再写可复现的视觉提示词，逐页生成 16:9 slide image，最后合成为 `.pptx` 和 `.pdf`。

它很适合细节返修：每一页都有独立 prompt，所以你可以继续要求“第 5 页更像论文图”“第 8 页换成真实 benchmark 图”“保留布局但把封面换成玻璃质感”。

<p align="center">
  <img src="images/paper_deck_styles.png" width="640"/>
  <br/><sub>同一个论文主题的四种紧凑风格预览</sub>
</p>

| 风格 | 适合 |
|------|------|
| **journal-minimal** | Nature/IEEE 风学术汇报、答辩、组会 |
| **business-research** | 商业研究、行业分析、投资人/客户汇报 |
| **warm-notes** | 温暖手记风讲解、课程、论文学习笔记 |
| **liquid-glass** | Apple 式玻璃质感封面、章节页和高冲击视觉页 |

它也支持真实素材。如果 PDF 里有好的论文图、表格、实验曲线或截图，skill 会先规划哪些页面应该使用真实素材、怎么裁切、放在第几页、用什么框架承载。真实图片可以被放进干净学术面板、证据区块或玻璃质感布局里，比完全凭空生成更可信。

```bash
/paper-deck https://arxiv.org/abs/1706.03762
/paper-deck /path/to/paper.pdf --style journal-minimal --slides 12
/paper-deck notes.md --style liquid-glass
```

---

## paper-comic — 怎么用的

```text
/paper-comic https://arxiv.org/abs/1706.03762

读完论文，会推荐：

  建议生成 6 张图：
  1. 封面图：一句话贡献 + 视觉锚点
  2. Transformer 架构总览
  3. Self-attention 机制
  4. Multi-head attention 细节
  5. Encoder / Decoder Block
  6. 关键结果

  也可以只生成 1 张总览图，或扩展到 8 张把机制讲更细。
  语言？[中文 / English]  风格？[sketchnote / paper-figure / editorial]  范围和张数？
```

### 实际效果

<p align="center">
  <img src="examples/paper-illustrated/attention-is-all-you-need/transformer-overview-paper-figure.png" width="550"/>
  <br/><b>paper-figure</b> — 论文级别专业图表
</p>

<p align="center">
  <img src="examples/paper-illustrated/attention-is-all-you-need/self-attention-sketchnote.png" width="350"/>
  <br/><b>sketchnote</b> — 明亮温暖的手抄报风格
</p>

> 完整示例：[examples/paper-illustrated/attention-is-all-you-need](./examples/paper-illustrated/attention-is-all-you-need)

---

## paper-analyzer — 一篇论文，四种写法

**不是翻译论文，是重新讲给你听。** 读完论文全文、搜索 GitHub 开源代码、对照论文讲解，按你选的风格写成高质量文章。

### 四种写作风格

<p align="center">
  <img src="images/styles_comparison.png" width="700"/>
</p>

| 风格 | 读起来像 | 适合 |
|------|---------|------|
| **storytelling** | 公众号爆文 — 钩子开头、类比贯穿、金句收尾 | 公众号、推特、技术博客 |
| **academic** | 学术综述 — KaTeX 公式、对比表格、深度分析 | 组会分享、文献综述 |
| **concise** | 速查表 — Mermaid 流程图 + 关键数据表 | 快速了解、预读梳理 |
| **editorial** | 研究简报 — 暖纸墨蓝的纸刊排版、结论先行、关键数字、判断式图注 | 组会讲义、白皮书、打印 / PDF、正式对外分享 |

**editorial（纸刊型）** 的排版参考 [tw93/Kami](https://github.com/tw93/Kami)（MIT）：暖羊皮纸底、墨蓝单一强调色、衬线字体、无阴影无渐变。配图可用 paper-comic 的 `editorial` 风格生成，和页面同一套纸张与墨色。

<p align="center">
  <img src="images/styles_editorial.png" width="860" alt="editorial 风格示例：Attention Is All You Need 解读"/>
  <br/><sub>editorial 示例：<i>Attention Is All You Need</i> 解读（页头与关键数字 · 方法与配图 · 实验证据）。完整页面见 <a href="examples/editorial/attention-is-all-you-need.html">examples/editorial/attention-is-all-you-need.html</a></sub>
</p>

### 功能展示

<table>
<tr>
<td width="50%" align="center">
<img src="images/formula_feature.png" width="360"/><br/>
<b>公式讲解</b><br/>
提取论文公式，逐个符号拆解含义
</td>
<td width="50%" align="center">
<img src="images/code_feature.png" width="360"/><br/>
<b>代码对照</b><br/>
论文方法 + GitHub 源码，一一对应讲解
</td>
</tr>
</table>

```bash
/paper-analyzer https://arxiv.org/abs/1706.03762   # arxiv 链接
/paper-analyzer /path/to/paper.pdf                  # 本地 PDF
/paper-analyzer                                     # 然后粘贴文本
```

---

## wechat-article — 转成公众号图文

把 paper-analyzer 写好的 HTML 长文变成**复制即可发布**的微信公众号图文，并配一张简洁封面。

```text
/wechat-article path/to/storytelling.html
```

| 问题 | 处理 |
|------|------|
| 公众号编辑器丢掉 `<style>` 和 `class` | 每个元素写成行内样式 |
| 本地图片粘贴后裂图 | 转 JPEG 后 base64 内嵌，整页一个文件 |
| KaTeX 公式、Mermaid 图无法渲染 | 公式转纯文本（可逐条覆盖）；Mermaid 去掉或换成 PNG |
| 正文不允许外部链接 | 网址收进文末"参考资料"，正文加角标 |

输出的 `wechat.html` 顶部给出标题、摘要和"复制正文"按钮，粘贴进公众号后台即可。封面按"一个视觉隐喻 + 最多一个词"生成，再由 `make_cover.py` 自动找主体、裁成 2.35:1 头条封面和 1:1 转发缩略图。

---

## 许可证

[MIT](./LICENSE)
