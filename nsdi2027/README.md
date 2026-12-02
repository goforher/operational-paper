# NSDI 2027 LaTeX 稿件

此目录最初由上一级 `paper.docx` 转换而来。当前引言已更新为 2026-12-02 提供的修订文本：10 段正文、3 条编号贡献、23 个待填占位符，并采用同次提供的 `di-ps-framework-simple.pdf`。标题及 2 条参考文献沿用原稿。

## 使用

- 主文件：`main.tex`。
- 参考文献：`references.bib`，通过 BibTeX 维护；编号与修订稿的 [1]、[2] 一致。
- 当前插图：`figures/di-ps-framework-simple.pdf`，由同名原始 PDF 无损复制，按矢量图嵌入。
- 编译结果：`main.pdf`。
- 官方样式：`usenix2019_v3.sty`，未经修改；`template/` 留存官方示例源文件。

使用 Overleaf 时上传本目录的 `.tex`、`.bib`、`.sty` 文件及 `figures/`，将 `main.tex` 设为主文件，选择 pdfLaTeX 编译。GitHub 可直接管理这些源文件。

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

提供的修订文本没有标题、作者、机构、摘要或显式章节标题。本版本沿用既有标题、匿名作者栏及 Operational Systems Track 标记，将修订正文归入 Introduction，并在源码中预留摘要环境的注释位置。

当前版本使用新版 PDF 框架图替换初版 PNG 总览图，沿用描述性图题 “Overview of the platform characteristics and reported implementations.”，通过 `figure*` 跨双栏排版，并设置 `fig:platform-overview` 标签。浮动体会按 LaTeX 规则移至后续页面顶部，正文顺序保持不变。旧 `platform-overview.png` 留作历史素材，当前稿件不引用它。

修订稿中 23 个实验数据占位符均保持原名和方括号形式，并允许自动换行。旧稿中的 `PARTICIPATION_CONDITION`、`DATA_EXPOSURE_FINDING`、`DOMAIN_QUALITY_EFFECT` 已随对应旧文删除。当前材料仍缺摘要和待填数据；转换未补写研究内容，也未进行文献事实核查。两条参考文献沿用原稿信息，格式由 `unsrt` 输出。

## 官方来源

- [NSDI 2027 Call for Papers](https://www.usenix.org/conference/nsdi27/call-for-papers)
- [USENIX Conference Paper Templates](https://www.usenix.org/conferences/author-resources/paper-templates)
- [官方样式文件](https://files.usenix.org/s3fs-public/usenix2019_v3.sty)
- [官方示例源文件](https://files.usenix.org/s3fs-public/usenix2019_v3.2.tex)

模板获取日期：2026-12-01。

## 已完成的检查

修订稿使用 Tectonic 编译生成 3 页 PDF：框架图位于第 2 页，正文延续至第 3 页，随后是参考文献。已逐段比对全部修订文本、23 个占位符及 3 处引用，并逐页检查排版；当前插图副本与用户提供的 PDF 字节一致，保持矢量格式。最终编译没有越界文本、缺失字符或未解析引用。评价段落与各条贡献保持在单栏内，末页使用自然段间距。
