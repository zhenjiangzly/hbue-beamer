<!--
Copyright (C) 2026 zhenjiangzly
SPDX-License-Identifier: LPPL-1.3c
This file may be distributed and/or modified under the conditions
of the LaTeX Project Public License version 1.3c (see LICENSE).
LPPL maintenance status: maintained
Current Maintainer: zhenjiangzly
This work consists of the files listed in MANIFEST.md.
Report issues: https://github.com/zhenjiangzly/hbue-beamer/issues
-->

# HBUE Beamer 使用说明

[返回首页](../README.md) · [完整示例](../HBUE-demo.tex) · [主题源码](../beamerthemeHBUE.sty)

## 在已有文稿中使用

将 `beamerthemeHBUE.sty` 和 `figures/` 复制到主文件所在的目录。封面使用 `figures/hbue-logo-full.pdf`，页脚使用 `figures/hbue-logo.pdf`。如果不需要校徽，可以只复制主题文件，改用 `\usetheme[nologo]{HBUE}`。

下面是一份可单独保存为 `main.tex` 的示例。使用 XeLaTeX 编译两遍。

```tex
\documentclass[aspectratio=169,10pt,UTF8]{ctexbeamer}
\usetheme{HBUE}

\title[课程汇报]{课程汇报标题}
\author{张三}
\institute[HBUE]{湖北经济学院会计学院}
\date{\today}

\begin{document}
\begin{frame}[plain,noframenumbering]
  \titlepage
\end{frame}

\tocpage
\section{研究问题}
\begin{frame}{研究问题}
  在这里写正文。
\end{frame}

\thankyoupage
\end{document}
```

`aspectratio=169` 对应 16∶9。使用 4∶3 投影时可以改为 `aspectratio=43`。如果页脚放不下完整标题或单位名称，在方括号里填简称即可。

## 文字和配色

用 `\hl{文字}` 和 `\hlg{文字}` 分别以主题色和强调色突出正文。`\hbue` 和 `\HBUE` 分别输出中文和英文校名。

默认配色定义在主题文件开头。只想改某一份文稿的标题文字，可以在加载主题后设置 Beamer 颜色。

```tex
\usetheme{HBUE}
\setbeamercolor{frametitle}{fg=teal}
```

要统一调整整套主题的颜色，可以在项目内的主题文件副本中修改相应的 `\definecolor`。主题加载时会定义这些颜色，因此在加载前写入的同名设置可能被覆盖。

| 名称 | 色值 | 用途 |
| --- | --- | --- |
| `HBUEred` | `#CA001D` | 默认主色 |
| `HBUEyellow` | `#FFF100` | 凤凰图案配色 |
| `HBUEblue` | `#084B9D` | 蓝色主题 |
| `HBUEgold` | `#C08A00` | 金色强调 |

如需重新生成校徽 PDF，安装 Inkscape 后在项目根目录运行 `pwsh ./figures/convert-logo.ps1`。通常直接使用仓库里的 PDF 即可。

## 编译问题

- **找不到 `ctexbeamer.cls`**。检查是否安装了 `ctex`。TeX Live 用户可运行 `tlmgr install ctex`，MiKTeX 用户可在 MiKTeX Console 中安装。
- **中文缺字或乱码**。确认源文件保存为 UTF-8，使用 XeLaTeX 编译，并检查日志中提示缺失的中文字体。
- **目录为空或进度条不准**。添加或调整章节后，再编译一次，让 LaTeX 读入更新后的章节信息。
- **找不到主题或校徽**。检查主文件和主题文件是否在同一目录，以及 `figures/` 下的 PDF 文件名和大小写是否一致。

如果自己的文稿使用 BibTeX，假设主文件名为 `main.tex`，在主文件所在目录依次运行以下命令。

```sh
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```
