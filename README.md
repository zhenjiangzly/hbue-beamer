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

# HBUE Beamer

给湖北经济学院做的中文 LaTeX 幻灯片模板。最初做课程汇报时，我没找到合适的湖经模板，就自己写了一份。

[预览示例 PDF](./HBUE-demo.pdf) · [查看示例源码](./HBUE-demo.tex) · [下载模板和示例](https://github.com/zhenjiangzly/hbue-beamer/archive/refs/heads/master.zip)

## 从示例开始

下载后解压，打开 `HBUE-demo.tex`，先改开头的标题、姓名和学院。用不到指导教师时，删掉 `\supervisor{...}` 那一行即可。

在本地编译时，进入示例文件所在的目录，运行两遍 XeLaTeX。第二遍会更新目录、页数和章节进度条。

```sh
xelatex HBUE-demo.tex
xelatex HBUE-demo.tex
```

用 Overleaf 时，上传整个项目，保留 `figures/` 目录，将主文件设为 `HBUE-demo.tex`，用 XeLaTeX 编译。

## 更换主题

默认使用校徽红和浅色背景。要换配色或隐藏校徽，替换示例中的 `\usetheme{HBUE}` 这一行。

| 效果 | 写法 |
| --- | --- |
| 官网蓝 | `\usetheme[blue]{HBUE}` |
| 深色背景 | `\usetheme[dark]{HBUE}` |
| 隐藏校徽 | `\usetheme[nologo]{HBUE}` |
| 蓝色主题，隐藏校徽 | `\usetheme[blue,nologo]{HBUE}` |

## 常用命令

| 命令 | 用途 |
| --- | --- |
| `\supervisor{李四 教授}` | 在封面和页脚显示指导教师 |
| `\tocpage` | 生成只列出节标题的目录 |
| `\tocpagedetail` | 在目录中同时列出小节 |
| `\thankyoupage` | 生成致谢页 |

在已有文稿中使用模板、调整颜色或排查编译问题，请看[使用说明](./docs/usage.md)。

## 来源与许可

这是个人维护的非官方模板。校徽、校名和校训参考[湖北经济学院的学校标识](https://www.hbue.edu.cn/435/list.htm)，蓝色取自[学校官网](https://www.hbue.edu.cn/)。

设计和实现参考了 [SJTUBeamer](https://github.com/sjtug/SJTUBeamer)、[USTCBeamer](https://github.com/ustctug/ustcbeamer)、[University-Presentation-Beamer](https://github.com/WQT1123/University-Presentation-Beamer) 和 [Metropolis](https://github.com/matze/mtheme)。

模板源码、示例源码、转换脚本和使用说明采用 [LPPL 1.3c](./LICENSE)。校徽和校名图形素材不在授权范围内，详见[文件清单与许可范围](./MANIFEST.md)。

如有编译或排版问题，欢迎[提交 Issue](https://github.com/zhenjiangzly/hbue-beamer/issues/new)，附上报错信息或截图。
