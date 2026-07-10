# 001 GitHub Actions

本项目使用 GitHub Actions 自动构建并发布 Jupyter Book。

## 目标

- 每次推送到 `main` 分支后，自动构建中文和英文两个版本。
- 构建结果发布到 GitHub Pages。
- 读者可以在线阅读，也可以克隆仓库后在本地运行代码和 Notebook。

## 发布路径

建议发布为以下结构：

```text
/
├── zh/
└── en/
```

对应访问地址：

```text
https://<username>.github.io/Deep-Learning-The-Definitive-Guide/zh/
https://<username>.github.io/Deep-Learning-The-Definitive-Guide/en/
```

根路径 `/` 可以放一个语言选择首页。

## 推荐 workflow

workflow 文件建议放在：

```text
.github/workflows/deploy_book.yml
```

主要步骤：

1. 检出仓库。
2. 安装 Python。
3. 安装 `requirements.txt` 中的依赖。
4. 构建中文书：

   ```bash
   jupyter-book build book/zh
   ```

5. 构建英文书：

   ```bash
   jupyter-book build book/en
   ```

6. 整理构建产物到发布目录：

   ```text
   public/
   ├── zh/
   └── en/
   ```

7. 使用 GitHub Pages 官方 action 发布 `public/`。

## GitHub Pages 设置

仓库创建后，需要在 GitHub 页面中设置：

```text
Settings -> Pages -> Source -> GitHub Actions
```

## 注意事项

- 不要把大型数据集提交到仓库。
- Notebook 中的输出不要过大，避免仓库膨胀。
- 如果章节中需要 GPU，必须说明本地 CPU 也能运行的最小示例。
- Action 中只负责构建书籍，不负责训练大型模型。
