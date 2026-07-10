# 为什么大模型需要 token

一句自然语言，比如：

> 我喜欢深度学习

人可以直接读。模型不行。

模型内部做的是矩阵计算。矩阵里装的是数字，不是汉字、英文单词或句子。所以文本进入大模型之前，必须先经过一条转换链路：

```text
自然语言 -> token -> token id -> embedding vector -> LLM
```

## 用一句话走完整流程

拿一句英文举例：

```text
I like deep learning
```

它进入模型前，大概会经历这几步：

| 步骤 | 结果 |
| --- | --- |
| 原始文本 | `I like deep learning` |
| 切成 token | `I`, `like`, `deep`, `learning` |
| 查 token id | `40`, `812`, `3245`, `6509` |
| 查 embedding | 每个 id 变成一个向量 |
| 进入 LLM | 一串向量进入 Transformer |

这里有两个容易混的点：

- token 是文本单位。
- embedding 是向量。

token 还不是向量。token id 也还不是向量。模型真正拿去做矩阵计算的是 embedding vector。

## 最朴素的想法：给每个词一个编号

如果只有三个词：

| 词 | 编号 |
| --- | ---: |
| cat | 0 |
| dog | 1 |
| apple | 2 |

那 `cat` 可以写成编号 `0`，`dog` 可以写成编号 `1`。

这一步已经把文本变成了数字，但问题还没解决。编号只是标签，本身没有距离含义。

`cat = 0`、`dog = 1`、`apple = 2` 不表示 apple 比 dog 更“大”，也不表示 dog 在语义上刚好夹在 cat 和 apple 中间。

## one-hot 可以表示类别，但不太适合语言

更常见的类别表示是 one-hot。

| 词 | one-hot |
| --- | --- |
| cat | [1, 0, 0] |
| dog | [0, 1, 0] |
| apple | [0, 0, 1] |

类别很少时，这样挺清楚。

但自然语言里，词和片段非常多。一个真实词表可能有几万、几十万甚至更多单位。one-hot 会变成很长、很稀疏的向量。

更关键的是，one-hot 看不出语义关系。

在 one-hot 里，`cat` 和 `dog` 的距离，跟 `cat` 和 `apple` 的距离没有本质区别。对语言来说，这个损失很大。

## token 是进入模型前的文本单位

token 可以先粗略理解成：

> 模型真正接收的文本小块。

它不一定等于一个词。

| 文本 | 可能的 token |
| --- | --- |
| cats | cat, s |
| playing | play, ing |
| unbelievable | un, believe, able |

这样做是为了利用语言里的重复结构。

如果 `ing`、`un`、`able` 这类片段经常出现，把它们作为可复用单位，比给每个完整单词都单独造一个编号更灵活。

## token 之后还要变成向量

token 本身还不是模型真正计算的对象。

通常会继续做两步：

```text
token -> token id -> embedding vector
```

比如：

| token | token id | embedding vector |
| --- | ---: | --- |
| cat | 17 | [0.21, -0.08, 0.44, ...] |
| dog | 42 | [0.19, -0.03, 0.39, ...] |

LLM 里真正流动的是这些向量。

tokenization 解决“文本怎么切成离散单位”。embedding 解决“离散单位怎么变成可计算的向量”。

## token 粒度会影响模型看到什么

同一句话可以有不同切法。

```text
playing
```

可能被切成：

| 切法 | token |
| --- | --- |
| 字符级 | p, l, a, y, i, n, g |
| 单词级 | playing |
| 子词级 | play, ing |

这不是纯格式问题。切法会影响序列长度、词表大小，也会影响模型能不能复用语言里的重复结构。

比如 `playing`、`played`、`player` 都含有 `play`。如果 tokenizer 能把 `play` 当成一个稳定片段，模型就更容易复用这部分信息。

## 小结

大模型需要 token，不是因为 token 这个词本身神秘，而是因为文本必须先变成模型能处理的形式。

这条链路是：

```text
自然语言 -> token -> token id -> embedding vector -> LLM
```

下一节先看 embedding 的来龙去脉：为什么 one-hot 不够用，Word2Vec 这类方法又补上了什么。
