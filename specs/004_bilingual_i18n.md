# 004 Bilingual i18n

正式书籍内容采用类似 i18n 的双语目录结构。

`spec/` 目录只写中文，不维护英文版本。

## 基本原则

- 中文和英文分目录维护。
- part 和 chapter 目录保持一致。
- 中英文文件 slug 保持一致。
- 公共图片、数据、Notebook 资源尽量复用。
- 不在同一个正文文件里混写中英文。
- Codex 只写中文源内容，英文由独立翻译流程生成。

## 推荐结构

```text
book/
├── zh/
│   ├── _config.yml
│   ├── _toc.yml
│   └── parts/
│       └── part_foundation/
│           └── chapter_basic_math/
│               ├── 001_what_are_we_calculating.ipynb
│               └── 002_input_parameter_prediction.ipynb
└── en/
    ├── _config.yml
    ├── _toc.yml
    └── parts/
        └── part_foundation/
            └── chapter_basic_math/
                ├── 001_what_are_we_calculating.ipynb
                └── 002_input_parameter_prediction.ipynb
```

## 中文优先

默认流程：

1. 先写中文章节。
2. 用户确认中文章节 OK。
3. 进入独立英文翻译流程。
4. 英文版本保持同样结构和技术含义。

## 链接规则

中英文内部链接只链接本语言目录下的文件。

例如中文版本：

```text
parts/part_foundation/chapter_basic_math/001_what_are_we_calculating
```

英文版本：

```text
parts/part_foundation/chapter_basic_math/001_what_are_we_calculating
```

路径相同，但分别位于 `book/zh/` 和 `book/en/` 下。

## 共享资源

共享资源放在根目录的 `assets/`：

```text
assets/
├── images/
├── diagrams/
├── data_samples/
└── notebooks_shared/
```

章节中引用共享资源时，应使用稳定相对路径。

## 不建议的做法

不要这样：

```text
001_overview_zh.md
001_overview_en.md
```

也不要这样：

```text
001_overview.md
```

里面一半中文、一半英文。

推荐做法是用目录区分语言，用相同文件名保持映射关系。
