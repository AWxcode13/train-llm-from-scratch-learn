![主图](https://cdn-images-1.medium.com/max/5200/1*r99Hq3YBd5FTTWLNYKKvPw.png)

<div align="center">

<!-- omit in toc -->
# 从零开始训练大语言模型
  
![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![License](https://img.shields.io/badge/License-MIT-green) ![Contributions](https://img.shields.io/badge/Contributions-Welcome-blue) [![Docs](https://img.shields.io/badge/Docs-Available-success)](#逐步代码讲解)

**我正在寻找 AI 方向的博士职位**。[GitHub](https://github.com/FareedKhan-dev)

</div>

我使用 PyTorch 从零开始实现了一个 Transformer 模型，基于论文 [Attention is All You Need](https://arxiv.org/abs/1706.03762)。你可以使用我的脚本，仅用**单个 GPU** 训练你自己的**数十亿**或**数百万**参数的大语言模型。

> **新功能：从零开始的后训练套件（SFT · 奖励模型 · PPO · DPO · GRPO/RLVR）。**
> 本仓库现在不仅包含预训练，还涵盖了通往现代对齐推理模型的完整流程 —
> `基础模型 → SFT → 奖励模型 → {PPO, DPO} → GRPO` — 每个算法都用纯
> PyTorch 手写（不使用 `trl`/`peft`/`transformers`），在本仓库自己的 `Transformer` 上训练，使用真实
> 公开数据集（Alpaca、Dolly、Anthropic HH-RLHF、UltraFeedback、GSM8K），并为
> 多 GPU（DDP + bf16）构建。完整指南请参见 **[POST_TRAINING.md](POST_TRAINING.md)**。

> **新功能：基础优先的教程文档。**
> 如果你想在运行完整训练流程之前理解代码库，请从
> **[LLM 基础教程](docs/foundations/README.md)** 开始。它解释了分词、数据形状、
> 纯解码器 Transformer、注意力、损失、优化和生成，配有图表、公式，
> 并链接回源代码。完整的 MkDocs 网站从 **[docs/README.md](docs/README.md)** 开始。

以下是训练的 1300 万参数大语言模型的输出：

```
In ***1978, The park was returned to the factory-plate that 
the public share to the lower of the electronic fence that 
follow from the Station's cities. The Canal of ancient Western 
nations were confined to the city spot. The villages were directly 
linked to cities in China that revolt that the US budget and in
Odambinais is uncertain and fortune established in rural areas.
```
