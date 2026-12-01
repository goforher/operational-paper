# NSDI 2027 LaTeX 稿件

此目录由上一级 `paper.docx` 转换而来，保留原稿正文、3 条编号贡献、26 个待填占位符、2 条参考文献和全部 1 张图片。

## 使用

- 主文件：`main.tex`。
- 参考文献：`references.bib`，通过 BibTeX 维护；编号与 Word 的 [1]、[2] 一致。
- 原始图片：`figures/platform-overview.png`，从 Word 无损提取，1706 × 1026 像素。
- 编译结果：`main.pdf`。
- 官方样式：`usenix2019_v3.sty`，未经修改；`template/` 留存官方示例源文件。

上传完整源文件压缩包至 Overleaf 后，将 `main.tex` 设为主文件，选择 pdfLaTeX 编译。

本地编译任选一种方式：

```sh
latexmk -pdf main.tex
```

```sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

```sh
tectonic main.tex
```

源码包含 XeTeX/Tectonic 兼容设置：跳过旧的 `breakurl` 包，改用 `hyperref` 与 `xurl` 提供原生 PDF 链接和网址换行，并关闭仅 pdfTeX 支持的可选 microtype spacing/kerning 功能；官方样式文件及版心尺寸保持原样。pdfLaTeX 下保持模板原有的 microtype 设置，因引擎不同可能出现细微换行差异。

## 转换说明

采用 NSDI 2027 征稿页指定的 USENIX 通用模板。格式为 US Letter、双栏、10 pt 字体、12 pt 行距、7 × 9 英寸正文区和 0.33 英寸栏间距；保留审稿版页码。

原文没有作者、机构、摘要或显式章节标题。本版本使用匿名作者栏，将现有正文归入 Introduction，并在源码中预留摘要环境的注释位置。按本文内容及所在目录语境，在首页标注 Operational Systems Track；如需其他 track，可直接编辑作者栏。

原稿未提供图题。本版本为原图添加描述性图题 “Overview of the platform characteristics and reported implementations.”，使用 `figure*` 跨双栏排版，并设置 `fig:platform-overview` 标签。浮动体会按 LaTeX 规则移至后续页面顶部，正文顺序保持不变。原图含细小文字；投稿前建议提供文字更大的版本以提升印刷可读性。

原稿中 26 个实验数据占位符均保持原名和方括号形式，并允许自动换行。当前材料仍缺摘要和待填数据；转换未补写研究内容，也未进行文献事实核查。两条参考文献按原稿信息转换为 BibTeX，格式由 `unsrt` 输出。

## 官方来源

- [NSDI 2027 Call for Papers](https://www.usenix.org/conference/nsdi27/call-for-papers)
- [USENIX Conference Paper Templates](https://www.usenix.org/conferences/author-resources/paper-templates)
- [官方样式文件](https://files.usenix.org/s3fs-public/usenix2019_v3.sty)
- [官方示例源文件](https://files.usenix.org/s3fs-public/usenix2019_v3.2.tex)

模板获取日期：2026-12-01。

## 已完成的检查

使用 Tectonic 编译生成 3 页 PDF，并逐页检查：正文和图片占前 2 页，参考文献位于第 3 页。确认所有字体已嵌入、26 个占位符均出现在 PDF 中、原图未发生字节变化，且没有越界文本、缺失字符或未解析引用。长占位符仍会产生轻微的行间字距警告，填入实际数据后可重新排版。
