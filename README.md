# 从 Word 到 LaTeX：打造高效、优雅的日常写作流

## 前言：为什么要“逃离” Word？

你是否经历过：
- 写长文档时 Word 卡顿崩溃？
- 改了一个一级标题的字体，全文排版全乱？
- 参考文献引用错了，手动修改几十处编号？

LaTeX 不是为了“装X”，而是为了解决这些痛点。它的核心哲学是 **“内容与样式分离”** —— 你只负责写内容，排版交给编译器。

本文将手把手带你搭建一套基于 **VS Code + LaTeX** 的现代化写作环境，让你像写代码一样高效地写文章。

---

## Part 1: 环境地基 —— TeXLive 本地部署

> **核心原则**：一次安装，终身无忧。不要使用在线安装包，请直接使用 ISO 镜像。

很多新手被 LaTeX 劝退的第一步就是环境报错（缺少宏包）。为了避免后续麻烦，我们直接安装“全功能版”。

### 下载镜像 (ISO)

不要去官网龟速下载。请前往国内镜像站，速度飞快：

- [清华大学开源软件镜像站 (TUNA)](https://mirrors.tuna.tsinghua.edu.cn/CTAN/systems/texlive/Images/)
- [中科大镜像站 (USTC)](https://mirrors.ustc.edu.cn/CTAN/systems/texlive/Images/)

> **动作**：下载 `texlive.iso` 文件（通常 4GB+）。

### 执行安装

- **Windows**：右键点击 ISO 文件 → 装载 → 以管理员身份运行 `install-tl-windows.bat`。
- **macOS**：下载 MacTeX pkg 包直接安装。

> **提示**：安装过程耗时较长（20–40分钟），建议在此期间进行 Part 2 的配置。

### 验证安装

打开终端（CMD/PowerShell），输入：

```bash
tex --version
```

如果出现了版本号，说明地基打好了 ✅。

---

## Part 2: 神兵利器 —— VS Code + LaTeX Workshop

> **核心原则**：工欲善其事，必先利其器。用写代码的舒适度来写论文。

### 1. 插件安装

在 VS Code 插件市场搜索并安装 **LaTeX Workshop**（作者 James Yu）。这是目前地表最强的 LaTeX 插件。

### 2. 关键配置 (`settings.json`)

这是最劝退的一步。为了让你开箱即用（特别是中文支持），请直接打开 VS Code 的 `settings.json`，复制并合并以下配置：

```json
// --- LaTeX Workshop 核心配置 ---
  "latex-workshop.showContextMenu": true,
  "latex-workshop.latex.tools": [
    {
      "name": "xelatexmk",
      "command": "latexmk",
      "args": [
        "-xelatex",
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "-outdir=%OUTDIR%",
        "%DOC%"
      ]
    }
  ],
  // ⭐⭐⭐ 关键：只保留一个 recipe，并设为 XeLaTeX + biber 自动处理
  "latex-workshop.latex.recipes": [
    {
      "name": "XeLaTeX + Biber (中文推荐)",
      "tools": ["xelatexmk"]
    }
  ],
  "latex-workshop.view.pdf.viewer": "tab",
  "latex-workshop.latex.autoBuild.run": "onSave",
  "latex-workshop.message.error.show": false,
  "latex-workshop.message.warning.show": false,
  // 可选：清理文件类型（方便后续 clean）
  "latex-workshop.latex.clean.fileTypes": [
    "*.aux", "*.bbl", "*.bcf", "*.log", "*.out", "*.toc", 
    "*.blg", "*.brf", "*.fls", "*.fdb_latexmk", "*.pdf"
  ],
  "files.autoGuessEncoding": true,
  "editor.mouseWheelZoom": true
```

---

## Part 3: 效率外挂 —— 用户代码片段 (Snippets)

> **核心原则**：你不需要背诵复杂的命令，只需要会按 `Tab` 键。

很多人觉得 LaTeX 麻烦是因为命令太长（比如插入图片）。在 VS Code 中，我们可以定义“快捷指令”。

### 设置方法

`文件` → `首选项` → `配置用户代码片段` → 选择 `latex.json`（或新建）。

复制以下神器代码：

```json
{
    "Insert Figure with Centered Caption and Smaller Font": {
        "prefix": "fig",
        "body": [
            "\\begin{figure}[htbp]",
            "\t\\centering",
            "\t\\includegraphics[width=${1:0.8}\\textwidth]{${2:path/to/your/image}}", 
            "\t\\captionsetup{font=small, justification=centering}", 
            "\t\\caption{${3:Figure caption}}", 
            "\t\\label{fig:${4:label}}", 
            "\\end{figure}"
        ],
        "description": "Insert a figure with centered caption and smaller font size (requires the caption package)"
    },
    "Insert Three-Line Table": {
        "prefix": "tab3",
        "body": [
            "\\begin{table}[htbp]",
            "\t\\centering",
            "\t\\captionsetup{font=small}", 
            "\t\\caption{${1:Table caption}}",
            "\t\\label{tab:${2:label}}",
            "\t\\begin{tabular}{${3:lcc}}",
            "\t\t\\toprule",
            "\t\t${4:Header 1} & ${5:Header 2} & ${6:Header 3} \\\\",
            "\t\t\\midrule",
            "\t\t${7:Data 1} & ${8:Data 2} & ${9:Data 3} \\\\",
            "\t\t\\bottomrule",
            "\t\\end{tabular}",
            "\\end{table}"
        ],
        "description": "Insert a three-line table using booktabs"
    },
    "Chinese Article Template (ctex + biblatex)": {
        "prefix": "init",
        "body": [
            "% ===================================================================",
            "%                           中文 LaTeX 模板 (Article)",
            "% ===================================================================",
            "\\documentclass[12pt, a4paper]{article}",
            "",
            "% --- 中文与基础宏包 ---",
            "\\usepackage[UTF8]{ctex}",
            "\\usepackage{geometry}",
            "\\usepackage{graphicx}",
            "\\usepackage{booktabs}",
            "\\usepackage{amsmath, amssymb}",
            "\\usepackage{xurl}",
            "\\usepackage{hyperref}",
            "\\usepackage{caption}", 
            "\\hypersetup{colorlinks=true, linkcolor=blue, citecolor=red, urlcolor=cyan}",
            "",
            "% --- 页面设置 ---",
            "\\geometry{left=2.5cm, right=2.5cm, top=3cm, bottom=3cm}",
            "",
            "% --- 参考文献（二选一）---",
            "",
            "% 方式1: 使用 biblatex + biber（推荐）",
            "\\usepackage[backend=biber, style=numeric, sorting=none]{biblatex}",
            "\\addbibresource{${5:references}.bib}",
            "",
            "% 方式2: 使用传统 BibTeX（如需，请注释掉上面两行，取消下面注释）",
            "% \\bibliographystyle{plain}",
            "",
            "% --- 文档信息 ---",
            "\\title{${1:你的论文标题}}",
            "\\author{${2:作者姓名}}",
            "\\date{\\today}",
            "",
            "\\begin{document}",
            "",
            "\\maketitle",
            "\\tableofcontents",
            "\\newpage",
            "",
            "\\section{${3:引言}}",
            "${4:在此处撰写正文内容。你可以插入图片 \\texttt{fig}、表格 \\texttt{tab3}，并引用文献 \\textbackslash cite\\{key\\}。}",
            "",
            "% --- 参考文献 ---",
            "\\newpage",
            "% 如果使用 biblatex",
            "\\printbibliography",
            "",
            "% 如果使用 BibTeX（取消下面注释并注释 \\printbibliography）",
            "% \\bibliography{${5:references}}",
            "",
            "\\end{document}"
        ],
        "description": "完整中文 article 模板：含 ctex、三线表、图片、biblatex/bibtex 双支持"
    }
}
```

### 实战效果

- 输入 `init` 按 `Tab`，瞬间生成一篇可编译的论文。
- 输入 `fig` 按 `Tab`，图片代码自动展开，光标直接跳到文件名处。

---

## Part 4: 降维打击 —— 工程化的写作思路

> **核心原则**：像管理软件项目一样管理你的论文。

Word 文档通常是一个巨大的 `.docx` 文件，越写越卡。LaTeX 允许我们把文章“拆”开来写。

### 1. 推荐的目录结构

不要把所有内容写在一个文件里！建立如下文件夹结构：

```
My-Thesis/
├── main.tex           # 主控文件（只负责引用各章节，不写具体内容）
├── sections/          # 章节文件夹
│   ├── abstract.tex   # 摘要
│   ├── intro.tex      # 引言
│   └── method.tex     # 方法
├── figures/           # 图片专门放这里，别和文字混在一起
└── refs.bib           # 参考文献数据库
```

### 2. `main.tex` 写法示例

你的主文件应该非常干净：

```latex
\documentclass[UTF8]{ctexart}
% 导言区...

\begin{document}

% 像拼积木一样组合文章
\input{sections/abstract}
\input{sections/intro}
\input{sections/method}

\end{document}
```

### 3. 这种思路的好处

- **专注**：写“引言”时，你只打开 `intro.tex`，看不到其他干扰，也不会误删其他章节。
- **流畅**：无论文章多长，编辑单个小文件永远丝滑流畅。
- **版本控制**：配合 Git，你可以清楚地看到今天到底改了哪几个字，而不是只看到一个“文件已修改”的提示。

---

## 总结

从 Word 转向 LaTeX，本质上是思维的转变：从 **“手动排版”转向“结构化写作”**。

- 用 **TeXLive** 打好地基。
- 用 **VS Code + 插件** 提供舒适的编辑环境。
- 用 **Snippets** 消除记忆命令的痛苦。
- 用 **模块化** 思路管理文档。

当你习惯了 `Ctrl+S` 后右侧预览即刻呈现出的完美排版，你可能再也回不去 Word 了。