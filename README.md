# 本地文库收件

选一个装有 TXT、Markdown 或 EPUB 的文件夹，程序会把原件逐字节复制到新目录，再从支持的文件中提取可读文本。完成后打开 `index.html`，就能看到哪些文件可以阅读、哪些需要检查。

[查看结果页](demo/delivery/index.html) · [带文件哈希的清单](demo/delivery/manifest.json) · [EPUB 抽出的文本示例](demo/delivery/text/0001-garden.epub.txt)

想先看样例，可以下载仓库，在浏览器打开本地的 `demo/delivery/index.html`。上面的 GitHub 链接也能用来查看 HTML 源码和清单。

## 在自己电脑上运行

需要 Python 3.10 或更新版本。不额外装包，也不联网、不调模型。

```text
python intake.py path/to/input path/to/new-output
```

打开新建的输出目录，你会看到这些文件：

- `originals/`：按字节原样保存的副本
- `text/`：抽出的 UTF-8 文本
- `manifest.json`：SHA-256 哈希和每个文件的处理结果
- `index.html`：逐个文件查看结果，或打开提取出的文本

`manifest.json` 用相对于输入文件夹的路径标记来源。处理结果分三种：

- `converted` 表示已提取文本。UTF-8 的 TXT 和 Markdown 会统一换行、去掉开头的编码标记（如有），保留 Markdown 标记。未加密的文本 EPUB 按书中声明的阅读顺序提取章节，跳过图片、脚本、样式和文首元数据，也不会访问书中链接。
- `unsupported` 表示文件已归档，但没有可读文本副本，例如 PDF 或 DOCX。
- `error` 表示归档、校验或提取文本时出错，结果页会显示原因。程序不做 OCR，也不能解除 EPUB 的数字版权保护。

每次请指定一个尚不存在的输出目录，和输入目录分开放置，两者不能互相包含。文件或目录链接也不接受。中途打断可能留下部分结果，重跑时请换一个新目录。

一次最多接收 100 个文件、合计 100 MiB，单个输入上限为 20 MiB。单本 EPUB 展开后最多 100 MiB，最多 5,000 个条目。

## 验收

```text
python -m unittest -v
python build_demo.py
```

第二条会在 `demo-run/` 下生成新的示例输入和输出；目录已存在就会拒绝。仓库里现成的示例在 `demo/`。

测试检查 EPUB 的阅读顺序、非文本资源过滤、原件哈希、重复运行的结果、重复文件名、HTML 转义、大小限制和防覆盖，另有不支持格式与转换失败的用例。在 Windows、Python 3.12.14 上，8 项测试全部通过。详见 [VALIDATION.txt](VALIDATION.txt)。

MIT 许可。

<details>
<summary>English</summary>

Archive a folder of TXT, Markdown, or EPUB files and extract readable text where possible. A local report lists each source file with a link to its text or an explanation of what happened. The archive keeps a byte-for-byte copy of each successfully archived original.

Open `demo/delivery/index.html` locally after downloading the repository. GitHub will show the HTML source rather than a rendered page.

Requires Python 3.10 or newer. No extra packages or network access:

```text
python intake.py path/to/input path/to/new-output
```

Use a new output folder outside the input tree. Open `index.html` to read the results, `originals/` for the archived files, or `text/` for the UTF-8 copies. `manifest.json` records the source paths, SHA-256 hashes and results. Each run accepts up to 100 files totaling 100 MiB, with a 20 MiB limit per input file. The [validation record](VALIDATION.txt) covers eight tests on Windows with Python 3.12.14.

</details>
