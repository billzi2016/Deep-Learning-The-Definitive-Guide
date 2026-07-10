# 002 Jupyter Book

本项目使用 Jupyter Book 组织书籍内容。

## 为什么使用 Jupyter Book

这本书不是普通项目文档，而是一本包含公式、图示、代码、Notebook 和实验的深度学习教材。Jupyter Book 更适合这种形式。

它支持：

- Markdown 章节。
- Jupyter Notebook 章节。
- 数学公式。
- Mermaid 流程图。
- 交叉引用。
- 本地构建。
- GitHub Pages 发布。

## 推荐目录结构

```text
book/
├── zh/
│   ├── _config.yml
│   ├── _toc.yml
│   └── parts/
└── en/
    ├── _config.yml
    ├── _toc.yml
    └── parts/
```

公共资源建议放在：

```text
assets/
├── images/
├── diagrams/
└── data_samples/
```

## 本地运行

读者可以克隆仓库后安装依赖：

```bash
pip install -r requirements.txt
```

本地构建中文版本：

```bash
jupyter-book build book/zh
```

本地构建英文版本：

```bash
jupyter-book build book/en
```

打开生成结果：

```text
book/zh/_build/html/index.html
book/en/_build/html/index.html
```

## Notebook 运行要求

每个 Notebook 应该满足：

- 可以从上到下顺序运行。
- 示例尽量小，默认不依赖大规模数据集。
- 如果需要 GPU，必须说明 CPU 替代运行方式。
- 代码变量名要直观。
- 关键步骤要有注释。
- 不写为了炫技而难懂的代码。

## 内容层级

`part` 是最大主题目录，`chapter` 是 `part` 下的主题目录。

`part` 和 `chapter` 目录不带编号，方便后续调整顺序。只有最底层内容文件带编号。

推荐结构：

```text
parts/
└── part_foundation/
    └── chapter_basic_math/
        ├── 001_what_are_we_calculating.ipynb
        ├── 002_input_parameter_prediction.ipynb
        └── 003_what_is_loss.ipynb
```

正文内容文件默认使用 `.ipynb`。

`.md` 主要用于：

- README。
- part 首页。
- 索引页。
- 少量不需要运行代码的说明页。

这样读者阅读时可以直接运行本地代码，不需要在 Markdown 和 Notebook 之间来回切换。
