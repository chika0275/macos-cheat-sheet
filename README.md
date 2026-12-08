# Mac 新手操作与快捷键速查手册

按 2014 年 MacBook Air、macOS Big Sur 11、日版 JIS 键盘整理的手册，面向 Windows 转 Mac 的新手。

## 文件

| 文件 | 说明 |
|---|---|
| `manual.md` | 手册源文件（Markdown），改这里 |
| `manual.pdf` | 最新生成的 PDF，改完自动更新，直接下载就能用 |
| `.github/workflows/build-pdf.yml` | 自动生成 PDF 的 GitHub Actions 工作流 |

## 用法

1. 学会新快捷键、想改内容时，只改 `manual.md`（一行文字也行），提交并推送到 `main` 分支。
2. GitHub Actions 会自动用 pandoc（XeLaTeX + Noto Sans CJK SC）重新生成 PDF。
3. 生成的 PDF 有两处可拿：
   - 仓库里的 `manual.pdf`（工作流自动提交回仓库，始终是最新版）；
   - 每次构建的产物（Actions 页面 → 对应运行 → Artifacts → `macos-cheat-sheet-pdf`）。

也可以在 Actions 页面点 **Run workflow** 手动触发一次重新生成。

## 本地生成（可选）

装好 pandoc、XeLaTeX 和 Noto Sans CJK SC 字体后：

```bash
pandoc manual.md -o manual.pdf \
  --pdf-engine=xelatex \
  -V CJKmainfont="Noto Sans CJK SC" \
  -V mainfont="Noto Sans CJK SC" \
  -V geometry:margin=18mm \
  -V fontsize=11pt
```
