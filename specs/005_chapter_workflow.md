# 005 Chapter Workflow

本项目采用“一次写一个最底层编号文件，确认后再继续”的流程。

`part` 是最大主题目录，`chapter` 是 `part` 下的主题目录。真正 3 分钟左右能读完的是 `chapter` 目录里的编号 `.ipynb` 文件。

## 工作流程

每个编号文件按以下流程推进：

1. 先确认当前 part 和 chapter。
2. 写一个中文编号 `.ipynb` 文件。
3. 用户阅读并确认。
4. 根据反馈修改中文文件。
5. 中文文件确认 OK 后，交给独立翻译流程同步英文。
6. 更新 Jupyter Book 目录。
7. 进入下一个编号文件。

## 不能跳过确认

不要一次性连续写多个编号文件。

每次最多推进一个 3 分钟编号文件。用户确认前，不继续写下一个文件。

## 每个编号文件的交付物

每个编号文件至少包含：

- 一个明确问题。
- 一个小例子。
- 一个手算或一个最小代码片段。
- 一个短小结。

如果该文件涉及实践，还需要：

- 可运行 Notebook。
- 环境说明。
- CPU 和 GPU 的差异说明。

## 内容粒度

一个编号文件只回答一个问题。

合适的文件：

```text
001_what_are_we_calculating.ipynb
002_input_parameter_prediction.ipynb
003_what_is_loss.ipynb
```

不合适的文件：

```text
001_everything_about_math.ipynb
002_everything_about_pytorch.ipynb
003_training_deep_neural_networks.ipynb
```

过大的内容应该拆到多个编号文件，或者提升为 chapter / part。

## Notebook-first

正文内容文件默认写成 `.ipynb`。

Markdown 只用于索引、part 首页和少量说明页。

## 反馈处理

用户反馈后，优先处理：

1. 概念是否讲清楚。
2. 例子是否足够直观。
3. 手算是否能跟上。
4. 代码是否容易读。
5. 是否满足后续英文同步要求。

不要为了追求内容多而牺牲清晰度。
