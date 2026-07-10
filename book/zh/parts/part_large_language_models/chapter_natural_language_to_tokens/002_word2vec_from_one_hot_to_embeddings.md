# Word2Vec：从 one-hot 到 embedding

上一节说到，文本会先变成 token，再变成 token id。

但 token id 只是编号。编号不能直接表达语义。

Word2Vec 这类方法想解决的问题是：

> 能不能把词变成向量，而且让语义相近的词在向量空间里也更接近？

## one-hot 的问题在哪里

假设词表只有三个词：

| 词 | one-hot |
| --- | --- |
| cat | [1, 0, 0] |
| dog | [0, 1, 0] |
| apple | [0, 0, 1] |

one-hot 能清楚地区分类别。

但它没有告诉模型：

- `cat` 和 `dog` 都是动物。
- `apple` 更像食物。
- `cat` 和 `dog` 的关系，应该比 `cat` 和 `apple` 更近。

在 one-hot 里，每个词都是孤立的。

## embedding 是什么

embedding 可以先理解成一张可训练的查表。

| token id | embedding vector |
| ---: | --- |
| 17 | [0.21, -0.08, 0.44] |
| 42 | [0.19, -0.03, 0.39] |
| 91 | [-0.62, 0.70, 0.11] |

模型看到 token id `17`，就去表里拿出对应向量 `[0.21, -0.08, 0.44]`。

这些数字不是人工手填的。它们是在训练中慢慢学出来的。

## Word2Vec 的直觉

Word2Vec 的核心直觉很直接：

> 经常出现在相似上下文里的词，语义往往也相近。

比如：

```text
I feed my cat.
I feed my dog.
```

`cat` 和 `dog` 出现在很像的位置。训练会不断调整它们的向量，让它们对上下文预测有用。

训练久了，语义相近的词，向量通常也会更接近。

## 一个小例子

假设我们想用中间词预测上下文。

句子：

```text
I like deep learning
```

如果当前词是 `deep`，它附近的词有：

```text
like, learning
```

训练目标可以粗略理解成：

> 看到 `deep` 的向量后，模型应该更容易猜到 `like` 和 `learning` 这些上下文词。

为了做到这件事，embedding 表里的向量会被不断调整。

## 5 缺 1，和 1 填 5

Word2Vec 常见有两种训练方式。

第一种叫 CBOW，可以理解成：

> 给你周围几个词，让你猜中间缺的那个词。

如果窗口大小是 2，看这句话：

```text
I really like deep learning models
```

中间词是 `deep`，周围词是：

```text
really, like, learning, models
```

训练任务就是：

```text
really + like + learning + models -> deep
```

这就是“缺 1”：上下文里少了中心词，模型要把它补出来。

第二种叫 Skip-gram，可以理解成反过来：

> 给你中间那个词，让你猜它周围会出现什么词。

同一个例子里，训练任务变成：

```text
deep -> really
deep -> like
deep -> learning
deep -> models
```

这就是“1 填 5”的感觉：用一个中心词去预测周围的一圈词。这里不需要纠结数字一定是 5，它取决于窗口大小。窗口越大，要看的上下文越宽。

## 从一段话生成训练样本

现在拿一段很小的文本走一遍。

```text
I like deep learning models
```

先把它看成 5 个 token：

```text
[I, like, deep, learning, models]
```

设窗口大小为 2。意思是：看一个词左边最多 2 个词，右边最多 2 个词。

如果中心词是 `deep`：

```text
I   like   deep   learning   models
    左2    中心      右1       右2
左1
```

它的上下文就是：

```text
[I, like, learning, models]
```

## CBOW 样本长什么样

CBOW 是用上下文猜中心词。

所以刚才这句话可以产生这样的训练样本：

| 上下文 | 要预测的中心词 |
| --- | --- |
| like, deep | I |
| I, deep, learning | like |
| I, like, learning, models | deep |
| like, deep, models | learning |
| deep, learning | models |

边界上的词上下文会少一点。比如 `I` 左边没有词，所以只能看右边的 `like, deep`。

这就是 CBOW 的训练数据形状：

```text
多个上下文词 -> 一个中心词
```

## Skip-gram 样本长什么样

Skip-gram 反过来，用中心词猜上下文。

还是这句话：

```text
I like deep learning models
```

如果中心词是 `deep`，上下文是：

```text
[I, like, learning, models]
```

Skip-gram 会把它拆成多个训练样本：

| 中心词 | 要预测的上下文词 |
| --- | --- |
| deep | I |
| deep | like |
| deep | learning |
| deep | models |

如果把整句话都展开，会得到更多样本：

| 中心词 | 上下文词 |
| --- | --- |
| I | like |
| I | deep |
| like | I |
| like | deep |
| like | learning |
| deep | I |
| deep | like |
| deep | learning |
| deep | models |
| learning | like |
| learning | deep |
| learning | models |
| models | deep |
| models | learning |

这就是 Skip-gram 的训练数据形状：

```text
一个中心词 -> 一个上下文词
```

## CBOW 和 Skip-gram 的特点

CBOW 和 Skip-gram 的方向相反，所以它们的特点也不一样。

| 方法 | 训练任务 | 直觉 | 常见特点 |
| --- | --- | --- | --- |
| CBOW | 上下文 -> 中心词 | 看周围，猜中间 | 训练通常更快，对高频词比较稳 |
| Skip-gram | 中心词 -> 上下文 | 看一个词，猜周围 | 对低频词更友好，但训练通常更慢 |

CBOW 用多个上下文词一起预测中心词。

这些上下文词会被合在一起看，所以它有点像在问：

> 这一圈词大概在描述什么？中间最可能缺哪个词？

Skip-gram 反过来，用一个中心词分别预测周围词。

它更像在问：

> 如果我看到这个词，它旁边通常会出现哪些词？

所以 Skip-gram 会给每个中心词制造更多训练样本。低频词本来出现次数少，这种方式通常更能榨出信息。

## 它到底怎么把向量学出来

先把过程压到最小。

假设当前训练样本是：

```text
deep -> learning
```

模型会做三件事：

1. 查表，拿到 `deep` 当前的向量。
2. 用这个向量去预测下一个可能的词。
3. 如果预测不像 `learning`，就调整 embedding 表里的数字。

一开始，embedding 表里的向量基本是乱的。

训练样本多了以后，经常共享上下文的词，会被反复往相似方向调整。

比如 `deep`、`machine`、`representation` 经常出现在 `learning` 附近，它们的向量就会被训练过程拉出某种结构。

这里真正重要的不是某个公式，而是这个机制：

> 向量不是人工定义出来的，是通过上下文预测任务一点点调出来的。

## 训练时到底在改什么

Word2Vec 训练的核心，其实是在改一张 embedding 表。

假设词表里有 5 个词，每个词用 3 维向量表示：

| token | 当前向量 |
| --- | --- |
| I | [0.10, -0.20, 0.05] |
| like | [0.03, 0.07, -0.11] |
| deep | [0.20, 0.01, 0.09] |
| learning | [-0.08, 0.12, 0.04] |
| models | [0.06, -0.03, 0.15] |

这些数字一开始通常接近随机。

现在有一个 Skip-gram 训练样本：

```text
deep -> learning
```

训练过程大概是：

1. 查表，拿到 `deep` 的向量。
2. 用 `deep` 的向量去预测上下文词。
3. 模型会给词表里的候选词打分，再把分数变成概率。
4. 正确答案是 `learning`。如果 `learning` 的概率低，说明这次猜得不好，loss 就大。
5. 根据 loss 调整表里的向量。

调整之后，`deep` 的向量会更有利于预测 `learning`。如果很多训练样本都显示 `deep` 和 `learning` 经常靠近，它们相关的向量就会被反复往这个方向推。

## 分数是怎么算出来的

最小版本可以这样理解：

> 用中心词向量，和每个候选词向量做一次点积。

点积就是对应位置相乘再相加。

假设 `deep` 的向量是：

```text
deep = [0.20, 0.01, 0.09]
```

候选词 `learning` 的向量是：

```text
learning = [-0.08, 0.12, 0.04]
```

那么 `deep` 对 `learning` 的分数可以手算成：

```text
score(deep, learning)
= 0.20 * (-0.08) + 0.01 * 0.12 + 0.09 * 0.04
= -0.016 + 0.0012 + 0.0036
= -0.0112
```

同样，`deep` 会和词表里的每个候选词都算一个分数：

```text
score(deep, I)
score(deep, like)
score(deep, learning)
score(deep, models)
```

这些分数再经过 softmax，变成一组概率。

分数越高，softmax 后的概率通常也越高。模型就越认为这个候选词适合出现在 `deep` 的上下文里。

## 一个训练样本怎么产生 loss

还是这个样本：

```text
deep -> learning
```

模型拿到 `deep` 的向量后，会给词表里的每个词打一个分数：

| 候选词 | 当前分数 |
| --- | ---: |
| I | 0.2 |
| like | 0.8 |
| deep | -0.4 |
| learning | 0.5 |
| models | 0.1 |

目标是 `learning`，但现在 `like` 分数更高。

换句话说，模型现在更像是在猜：`deep` 旁边应该出现 `like`，而不是 `learning`。

但这个训练样本告诉它，正确答案是 `learning`。这就说明当前向量还不够好。训练会把 `learning` 的概率往上推，把不该高的候选词往下压。

所以 Word2Vec 不是直接把“语义”写进向量里。

它是在大量“用这个词预测上下文”或“用上下文预测这个词”的任务里，让向量逐渐变得有用。

## 为什么真实训练不能总是全词表打分

刚才的例子只有 5 个候选词，所以可以给每个词都算分数。

真实词表可能有几十万词。每来一个训练样本，都对几十万候选词算一遍分数，会很贵。

所以 Word2Vec 训练里常见一个技巧：负采样。

还是这个正样本：

```text
deep -> learning
```

`learning` 是正确上下文词，叫正样本。

训练时可以再抽几个不太可能的词，作为负样本：

| 类型 | 样本 |
| --- | --- |
| 正样本 | deep -> learning |
| 负样本 | deep -> apple |
| 负样本 | deep -> car |
| 负样本 | deep -> music |

这时模型不用每次都和整个词表比较。

它只需要学会：

```text
deep 和 learning 应该更接近
deep 和 apple / car / music 不应该被推得太近
```

这个技巧让训练便宜很多，但它也说明一件事：Word2Vec 的训练强烈依赖“词表里有哪些单位”。

## Word2Vec 的巨大 trade-off

Word2Vec 帮我们理解了 embedding，但它有一个很大的前提：先有词表。

也就是说，训练之前要先决定哪些东西算“一个词”。

这在真实 NLP 里很麻烦。

| 问题 | 为什么麻烦 |
| --- | --- |
| 词表太大 | 每个词都要一个向量，内存和训练成本会上去 |
| 低频词太多 | 很多词只出现几次，向量学不好 |
| 新词怎么办 | 没出现在词表里的词很难处理 |
| 拼写和形态变化 | `learn`, `learning`, `learned` 可能被当成不同词 |
| 多语言混合 | 不同语言、符号、数字、代码会让词边界更复杂 |

如果按完整单词建词表，词表会很大，而且很多词学不到稳定向量。

如果按字符建词表，词表很小，但序列会很长，模型读起来很累。

这就是核心 trade-off：

```text
单词级：序列短，但词表大，新词难处理
字符级：词表小，新词能处理，但序列太长
```

BPE 出现的位置就在这里。

它想找一个中间方案：常见片段合起来，不常见的词还能拆开。

## 为什么这会引出 BPE

Word2Vec 主要回答的是：

```text
已经有一个词表了，怎么把词表里的单位训练成向量？
```

BPE 要回答的是另一个更前置的问题：

```text
词表里的单位到底应该怎么来？
```

如果词表单位选得不好，后面的 embedding 再怎么训练也会别扭。

比如：

| 词表方案 | 后果 |
| --- | --- |
| 完整单词 | `unbelievable`、`unbelievably`、`believable` 可能是三个孤立词 |
| 字符 | 每个词都能表示，但一句话会变得很长 |
| BPE 子词 | 可以复用 `un`, `believ`, `able` 这类片段 |

所以这里的顺序是：

```text
BPE 决定怎么切 token
embedding 决定 token id 怎么变成向量
LLM 再处理这些向量
```

## 它和 LLM 的关系

现代 LLM 不等于 Word2Vec。

但 Word2Vec 很适合用来理解一个关键跳跃：

```text
离散 token -> 连续向量
```

LLM 也有 embedding 层。token id 进入模型后，第一步通常就是查 embedding 表，得到向量。

区别在于，LLM 的 embedding 会和整个大模型一起训练，后面还有 Transformer 层继续处理上下文。

## 小结

one-hot 能表示“这是哪个类别”，但很难表达语义关系。

embedding 把离散 token 映射成连续向量。Word2Vec 让我们看到，这些向量可以从上下文中学出来。

下一节再看另一个问题：token 本身到底怎么切出来。BPE 就是常见答案之一。
