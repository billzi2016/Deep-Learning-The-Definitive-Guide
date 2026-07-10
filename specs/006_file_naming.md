# 006 File Naming

本项目只有最底层内容文件使用编号命名。

## 基本规则

- 文件和目录使用小写英文。
- 空格统一使用下划线 `_`。
- 不使用中文文件名。
- 不使用空格。
- 不使用特殊符号。
- 编号使用三位数字：`001`、`002`、`003`。
- `part` 和 `chapter` 目录不带编号。

## spec 文件命名

```text
spec/
├── 001_github_actions.md
├── 002_jupyter_book.md
├── 003_writing_guidelines.md
├── 004_bilingual_i18n.md
├── 005_chapter_workflow.md
├── 006_file_naming.md
```

## part 目录命名

part 目录使用 `part_` 前缀，但不带编号：

```text
part_foundation
part_neural_networks
part_training
```

## chapter 目录命名

chapter 目录使用 `chapter_` 前缀，但不带编号：

```text
part_foundation/
├── chapter_basic_math/
│   ├── 001_what_are_we_calculating.ipynb
│   ├── 002_input_parameter_prediction.ipynb
│   └── 003_what_is_loss.ipynb
└── chapter_pytorch/
    ├── 001_what_is_a_tensor.ipynb
    └── 002_what_is_shape.ipynb
```

## 内容文件命名

正文内容文件默认使用 Notebook，并且必须带编号：

```text
001_what_are_we_calculating.ipynb
002_input_parameter_prediction.ipynb
003_what_is_loss.ipynb
```

同一个 chapter 目录内按文件顺序编号：

```text
chapter_pytorch/
├── 001_what_is_a_tensor.ipynb
├── 002_what_is_shape.ipynb
└── 003_tensor_device.ipynb
```

不要在 part 或 chapter 目录名里写顺序编号，避免后续调整结构时大面积改路径。

## 图片命名

图片建议放在：

```text
assets/images/part_foundation/chapter_basic_math/
```

图片文件也使用编号：

```text
001_tensor_shape_example.png
002_computation_graph.png
003_gpu_memory_layout.png
```

## Mermaid 图

优先直接写在 Markdown 中。

如果 Mermaid 图需要单独保存，放在：

```text
assets/diagrams/part_foundation/chapter_basic_math/
```

命名方式：

```text
001_training_loop.mmd
002_forward_backward_flow.mmd
```

## 中英文一致性

中文和英文版本必须保持相同目录名和文件名。

```text
book/zh/parts/part_foundation/chapter_basic_math/001_what_are_we_calculating.ipynb
book/en/parts/part_foundation/chapter_basic_math/001_what_are_we_calculating.ipynb
```

正文标题可以不同，但文件名必须一致。
