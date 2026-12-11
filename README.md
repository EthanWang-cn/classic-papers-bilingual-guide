# Classic Papers, Bilingual Guides

<div align="center">

**用中英逐段对照 + 深度导读，把 AI 领域最值得读的 100 篇论文变成可以离线精读的 PDF。**

![papers](https://img.shields.io/badge/papers-95%2F100-brightgreen)
![format](https://img.shields.io/badge/format-PDF-blue)
![language](https://img.shields.io/badge/language-%E4%B8%AD%E8%8B%B1%E5%AF%B9%E7%85%A7-orange)
![status](https://img.shields.io/badge/status-active-success)

[为什么做这个仓库](#为什么做这个仓库) · [每篇 PDF 长什么样](#每篇-pdf-长什么样) · [从哪里开始读](#从哪里开始读) · [完整目录](#完整目录)

</div>

---

## 为什么做这个仓库

读经典论文时，最耗时的往往不是论文本身，而是反复在几件事之间切换：查术语、对照原文、找图表解释、猜作者省略的前提、再自己去连「这篇和后来那篇有什么关系」。

这个仓库把这件事一次性做完：

- **不机翻摘要**：每篇都是英文原文 + 中文译文逐段对照，公式、表格、超参数、引用编号尽量保留；
- **不复述原文**：导读部分回答「它解决了什么、之前的世界是什么、创新到底新在哪、哪些今天还在用、常见误解是什么」；
- **不做孤立笔记**：每篇都放进技术因果链里，例如 Transformer 为什么能并行、又为什么埋下长上下文的算力隐患；
- **全部离线可读**：一个论文一个 PDF，下载后不用开网页、不用装插件；
- **按里程碑选文**：只收录改变过技术路线、提出被反复复用机制、或理解当下系统绕不开的论文。

如果这个仓库帮你少走了一次弯路，欢迎点一个 ⭐，让更多中文读者看到。

---

## 每篇 PDF 长什么样

> 文件名即论文名。每篇固定顺序：

| 部分 | 内容 |
|---|---|
| **1. 原文链接** | arXiv / 官方地址、作者、年份、方向、一句话 TL;DR、阅读提示 |
| **2. 逐段翻译** | EN 原文与中文译文逐段对照；关键术语、公式、表格、图注一并处理 |
| **3. 总结对照导读 + 我的理解** | 问题背景、核心创新、配套贡献、常见误解、前后因果链、工程类比、怎么用、自测题 |

导读刻意写成**能带走的判断**，而不是摘要的中文版。例如：

- Transformer = 把 RNN 的时间步递推换成「所有位置一次性互看」的注意力矩阵运算，因此好并行，但代价是 O(n²)；
- GSM8K 验证器 = 多生成几个答案再让裁判挑，相当于把训练时算力挪到推理时；
- Let's Verify Step by Step = 裁判不要只看最终答案，还要指出错在第几步。

---

## 从哪里开始读

### 路线 A：只想快速建立大模型全貌（10 篇）

| 顺序 | 论文 | 读完你能回答 |
|---:|---|---|
| 1 | [001 Attention Is All You Need](Attention%20Is%20All%20You%20Need.pdf) | 为什么 Transformer 取代 RNN |
| 2 | [005 BERT](BERT%EF%BC%9APre-training%20of%20Deep%20Bidirectional%20Transformers%20for%20Language%20Understanding.pdf) | 预训练 + 微调为什么会爆发 |
| 3 | [025 GPT-1](Improving%20Language%20Understanding%20by%20Generative%20Pre-Training.pdf) | 自回归预训练的起点 |
| 4 | [027 GPT-3](Language%20Models%20are%20Few-Shot%20Learners.pdf) | 为什么 prompt 成了新界面 |
| 5 | [038 LLaMA](LLaMA%EF%BC%9AOpen%20and%20Efficient%20Foundation%20Language%20Models.pdf) | 开源基座模型为什么重要 |
| 6 | [050 InstructGPT](InstructGPT%EF%BC%9A%E7%94%A8%E4%BA%BA%E7%B1%BB%E5%8F%8D%E9%A6%88%E8%AE%AD%E7%BB%83%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E9%81%B5%E5%BE%AA%E6%8C%87%E4%BB%A4.pdf) | ChatGPT 之前的对齐配方 |
| 7 | [051 Scaling Laws](Scaling%20Laws%20for%20Neural%20Language%20Models%EF%BC%9A%E7%A5%9E%E7%BB%8F%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E7%9A%84%E7%BC%A9%E6%94%BE%E5%AE%9A%E5%BE%8B.pdf) | 模型变大为什么可预测 |
| 8 | [052 Chinchilla](Chinchilla%EF%BC%9A%E8%AE%AD%E7%BB%83%E7%AE%97%E5%8A%9B%E6%9C%80%E4%BC%98%E7%9A%84%E5%A4%A7%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B.pdf) | 参数和 token 该怎么配 |
| 9 | [094 Training Verifiers](Training%20Verifiers%EF%BC%9A%E8%AE%AD%E7%BB%83%E9%AA%8C%E8%AF%81%E5%99%A8%E8%A7%A3%E5%86%B3%E6%95%B0%E5%AD%A6%E5%BA%94%E7%94%A8%E9%A2%98GSM8K.pdf) | 为什么推理时能靠「多试几次 + 验证」提升能力 |
| 10 | [095 Let's Verify Step by Step](Let%27s%20Verify%20Step%20by%20Step%EF%BC%9A%E9%80%90%E6%AD%A5%E9%AA%8C%E8%AF%81.pdf) | 为什么验证要看过程，而不只是结果 |

### 路线 B：LLM infra / 系统方向

[001 Transformer](Attention%20Is%20All%20You%20Need.pdf) → [044 FlashAttention](FlashAttention%EF%BC%9AFast%20and%20Memory-Efficient%20Exact%20Attention%20with%20IO-Awareness.pdf) → [045 QLoRA](QLoRA%EF%BC%9AEfficient%20Finetuning%20of%20Quantized%20LLMs.pdf) → [051 Scaling Laws](Scaling%20Laws%20for%20Neural%20Language%20Models%EF%BC%9A%E7%A5%9E%E7%BB%8F%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E7%9A%84%E7%BC%A9%E6%94%BE%E5%AE%9A%E5%BE%8B.pdf) → [052 Chinchilla](Chinchilla%EF%BC%9A%E8%AE%AD%E7%BB%83%E7%AE%97%E5%8A%9B%E6%9C%80%E4%BC%98%E7%9A%84%E5%A4%A7%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B.pdf) → [053 MoE](Outrageously%20Large%20Neural%20Networks%EF%BC%9A%E7%A8%80%E7%96%8F%E9%97%A8%E6%8E%A7%E6%B7%B7%E5%90%88%E4%B8%93%E5%AE%B6%E5%B1%82%20MoE.pdf) → [054 Switch Transformer](Switch%20Transformer%EF%BC%9A%E7%94%A8%E7%AE%80%E5%8D%95%E9%AB%98%E6%95%88%E7%9A%84%E7%A8%80%E7%96%8F%E6%80%A7%E6%89%A9%E5%B1%95%E5%88%B0%E4%B8%87%E4%BA%BF%E5%8F%82%E6%95%B0%E6%A8%A1%E5%9E%8B.pdf) → [084 Megatron-LM](Megatron-LM%EF%BC%9A%E7%94%A8%E5%BC%A0%E9%87%8F%E5%B9%B6%E8%A1%8C%E8%AE%AD%E7%BB%83%E5%8D%81%E4%BA%BF%E5%8F%82%E6%95%B0%E6%A8%A1%E5%9E%8B.pdf) → [089 LLM.int8()](LLM.int8%28%29%EF%BC%9A%E6%8A%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%9D%83%E9%87%8D%E5%8E%8B%E5%88%B08%E4%BD%8D%E6%8E%A8%E7%90%86%E4%B8%8D%E6%8E%89%E7%82%B9.pdf) → [090 GPTQ](GPTQ%EF%BC%9A%E4%B8%80%E6%AC%A1%E9%87%8F%E5%8C%96%E6%8A%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%8E%8B%E5%88%B03-4%E4%BD%8D%E5%8D%95%E5%8D%A1%E8%B7%91175B.pdf)

这条线解释今天推理引擎为什么要支持 best-of-N、共享前缀 KV cache、并行采样、低比特权重、张量并行与专家路由。

### 路线 C：推理 / Agent

[040 CoT](Chain-of-Thought%20Prompting%EF%BC%9AElicits%20Reasoning%20in%20Large%20Language%20Models.pdf) → [041 Self-Consistency](Self-Consistency%EF%BC%9AImproves%20Chain%20of%20Thought%20Reasoning%20in%20Language%20Models.pdf) → [042 Tree of Thoughts](Tree%20of%20Thoughts%EF%BC%9ADeliberate%20Problem%20Solving%20with%20Large%20Language%20Models.pdf) → [043 ReAct](ReAct%EF%BC%9ASynergizing%20Reasoning%20and%20Acting%20in%20Language%20Models.pdf) → [091 Self-Instruct](Self-Instruct%EF%BC%9A%E7%94%A8%E6%A8%A1%E5%9E%8B%E8%87%AA%E7%94%9F%E6%88%90%E6%8C%87%E4%BB%A4%E5%AF%B9%E9%BD%90%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B.pdf) → [092 Toolformer](Toolformer%EF%BC%9A%E8%AE%A9%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E8%87%AA%E5%B7%B1%E5%AD%A6%E4%BC%9A%E7%94%A8%E5%B7%A5%E5%85%B7.pdf) → [093 Reflexion](Reflexion%EF%BC%9A%E7%94%A8%E8%AF%AD%E8%A8%80%E5%8F%8D%E9%A6%88%E5%81%9A%E5%BC%BA%E5%8C%96%E7%9A%84%E8%AF%AD%E8%A8%80%E6%99%BA%E8%83%BD%E4%BD%93.pdf) → [094 Verifiers](Training%20Verifiers%EF%BC%9A%E8%AE%AD%E7%BB%83%E9%AA%8C%E8%AF%81%E5%99%A8%E8%A7%A3%E5%86%B3%E6%95%B0%E5%AD%A6%E5%BA%94%E7%94%A8%E9%A2%98GSM8K.pdf) → [095 Process Supervision](Let%27s%20Verify%20Step%20by%20Step%EF%BC%9A%E9%80%90%E6%AD%A5%E9%AA%8C%E8%AF%81.pdf)

这条线从「让模型写出过程」一路走到「让模型检查过程」，是理解今天长思维链系统的最短路径。

---

## 选文标准

- **改变了技术路线**：发布之后，相关工作明显分成「之前」和「之后」（AlexNet、Transformer、BERT）；
- **提出了被反复复用的机制**：注意力、残差、对抗训练、扩散过程、验证器、过程奖励；
- **思想足够干净**：能在十几页里把一个核心想法讲透，值得逐段精读；
- **今天仍在被引用和讨论**：不为了凑数考古，只收录理解当下系统必需的背景。

编排顺序按「深度学习革命 → 视觉 → 序列与注意力 → 生成模型 → 自监督与大模型 → 系统 / 规模律 → 推理 / Agent」展开。

---

## 完整目录

状态：✅ 已推送 ｜ 🚧 撰写中 ｜ ⏳ 计划中

<details>
<summary><b>001–030 · 深度学习革命与通用骨架（30 篇，点击展开）</b></summary>

| # | 论文 | 年份 | 领域 | 为什么必读 | 状态 |
|---:|---|---:|---|---|---|
| 001 | [Attention Is All You Need](Attention%20Is%20All%20You%20Need.pdf) | 2017 | NLP / 架构 | 去掉循环与卷积，只用注意力建模序列；今天所有大模型的骨架 | ✅ |
| 002 | [ImageNet Classification with Deep Convolutional Neural Networks](ImageNet%20Classification%20with%20Deep%20Convolutional%20Neural%20Networks.pdf) | 2012 | 视觉 | 深度学习复兴的起点：GPU + ReLU + Dropout + 数据增强 | ✅ |
| 003 | [Generative Adversarial Nets](Generative%20Adversarial%20Nets.pdf) | 2014 | 生成模型 | 生成器与判别器互相博弈，绕开显式概率建模 | ✅ |
| 004 | [Deep Residual Learning for Image Recognition](Deep%20Residual%20Learning%20for%20Image%20Recognition.pdf) | 2015 | 视觉 / 架构 | 残差连接让上百层网络可训练，现代深层网络标准件 | ✅ |
| 005 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](BERT%EF%BC%9APre-training%20of%20Deep%20Bidirectional%20Transformers%20for%20Language%20Understanding.pdf) | 2018 | NLP | Transformer 编码器双向预训练，"预训练 + 微调"范式的代表 | ✅ |
| 006 | [Long Short-Term Memory](Long%20Short-Term%20Memory.pdf) | 1997 | 序列建模 | 门控解决长依赖，预训练时代之前序列建模的默认值 | ✅ |
| 007 | [Sequence to Sequence Learning with Neural Networks](Sequence%20to%20Sequence%20Learning%20with%20Neural%20Networks.pdf) | 2014 | 序列转换 | encoder-decoder 的开山之作，机器翻译的神经化起点 | ✅ |
| 008 | [Neural Machine Translation by Jointly Learning to Align and Translate](Neural%20Machine%20Translation%20by%20Jointly%20Learning%20to%20Align%20and%20Translate.pdf) | 2014 | 注意力 | 注意力机制首次系统化落地，直接通向 Transformer | ✅ |
| 009 | [Very Deep Convolutional Networks for Large-Scale Image Recognition](Very%20Deep%20Convolutional%20Networks%20for%20Large-Scale%20Image%20Recognition.pdf) | 2014 | 视觉 | VGG：用连续 3×3 卷积换深度，证明"深而窄"的有效性 | ✅ |
| 010 | [Going Deeper with Convolutions](Going%20Deeper%20with%20Convolutions.pdf) | 2014 | 视觉 | GoogLeNet / Inception：多尺度并行 + 1×1 降维 | ✅ |
| 011 | [Efficient Estimation of Word Representations in Vector Space](Efficient%20Estimation%20of%20Word%20Representations%20in%20Vector%20Space.pdf) | 2013 | NLP | Word2Vec：把词变成可运算的向量，NLP 深度学习的入口 | ✅ |
| 012 | [Auto-Encoding Variational Bayes](Auto-Encoding%20Variational%20Bayes.pdf) | 2013 | 生成模型 | VAE：变分推断 + 重参数化，生成模型两条主干之一 | ✅ |
| 013 | [Batch Normalization](Batch%20Normalization.pdf) | 2015 | 训练技巧 | 让深层网络训练稳定可控，几乎成为卷积网络标配 | ✅ |
| 014 | [Rich Feature Hierarchies for Accurate Object Detection and Semantic Segmentation](Rich%20Feature%20Hierarchies%20for%20Accurate%20Object%20Detection%20and%20Semantic%20Segmentation.pdf) | 2013 | 检测 | R-CNN：深度学习攻入目标检测，two-stage 路线开端 | ✅ |
| 015 | [U-Net: Convolutional Networks for Biomedical Image Segmentation](U-Net%EF%BC%9AConvolutional%20Networks%20for%20Biomedical%20Image%20Segmentation.pdf) | 2015 | 分割 | 编码器-解码器 + 跳跃连接，小数据也能做像素级分割 | ✅ |
| 016 | [Fully Convolutional Networks for Semantic Segmentation](Fully%20Convolutional%20Networks%20for%20Semantic%20Segmentation.pdf) | 2015 | 分割 | 把全连接换成卷积，端到端语义分割的起点 | ✅ |
| 017 | [Fast R-CNN](Fast%20R-CNN.pdf) | 2015 | 检测 | 共享卷积计算 + RoI Pooling，检测从"逐候选框算"变成"一次算" | ✅ |
| 018 | [Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks](Faster%20R-CNN%EF%BC%9ATowards%20Real-Time%20Object%20Detection%20with%20Region%20Proposal%20Networks.pdf) | 2015 | 检测 | RPN 让候选框也由网络生成，two-stage 检测成熟形态 | ✅ |
| 019 | [Playing Atari with Deep Reinforcement Learning](Playing%20Atari%20with%20Deep%20Reinforcement%20Learning.pdf) | 2013 | 强化学习 | DQN：经验回放 + 目标网络，深度强化学习爆发起点 | ✅ |
| 020 | [You Only Look Once: Unified, Real-Time Object Detection](You%20Only%20Look%20Once%EF%BC%9AUnified%2C%20Real-Time%20Object%20Detection.pdf) | 2015 | 检测 | YOLO：把检测变成一次回归，one-stage 实时检测开端 | ✅ |
| 021 | [Dropout: A Simple Way to Prevent Neural Networks from Overfitting](Dropout%EF%BC%9AA%20Simple%20Way%20to%20Prevent%20Neural%20Networks%20from%20Overfitting.pdf) | 2014 | 正则化 | 随机失活等价于廉价集成，深度学习最重要正则化之一 | ✅ |
| 022 | [Adam: A Method for Stochastic Optimization](Adam%EF%BC%9AA%20Method%20for%20Stochastic%20Optimization.pdf) | 2014 | 优化 | 动量 + 自适应学习率，至今最常用的默认优化器 | ✅ |
| 023 | [Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks](Unsupervised%20Representation%20Learning%20with%20Deep%20Convolutional%20Generative%20Adversarial%20Networks.pdf) | 2015 | 生成模型 | DCGAN：把 GAN 稳定训练的结构经验固定下来 | ✅ |
| 024 | [Mastering the game of Go with deep neural networks and tree search](Mastering%20the%20game%20of%20Go%20with%20deep%20neural%20networks%20and%20tree%20search.pdf) | 2016 | 强化学习 | AlphaGo：搜索 + 深度网络首次战胜人类顶尖棋手 | ✅ |
| 025 | [Improving Language Understanding by Generative Pre-Training](Improving%20Language%20Understanding%20by%20Generative%20Pre-Training.pdf) | 2018 | NLP | GPT-1：自回归生成式预训练 + 判别式微调 | ✅ |
| 026 | [Layer Normalization](Layer%20Normalization.pdf) | 2016 | 训练技巧 | 不依赖 batch 的归一化，Transformer / 大模型标配 | ✅ |
| 027 | [Language Models are Few-Shot Learners](Language%20Models%20are%20Few-Shot%20Learners.pdf) | 2020 | NLP | GPT-3：规模带来上下文学习，prompt 成为新界面 | ✅ |
| 028 | [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](An%20Image%20is%20Worth%2016x16%20Words%EF%BC%9ATransformers%20for%20Image%20Recognition%20at%20Scale.pdf) | 2020 | 视觉 | ViT：把图像切成 patch 序列，Transformer 跨进视觉 | ✅ |
| 029 | [Learning Transferable Visual Models From Natural Language Supervision](Learning%20Transferable%20Visual%20Models%20From%20Natural%20Language%20Supervision.pdf) | 2021 | 多模态 | CLIP：图文对比学习，零样本分类与多模态时代入口 | ✅ |
| 030 | [Denoising Diffusion Probabilistic Models](Denoising%20Diffusion%20Probabilistic%20Models.pdf) | 2020 | 生成模型 | DDPM：扩散模型实用化，图像生成新主线 | ✅ |

</details>

<details>
<summary><b>031–050 · 语言模型、高效微调与对齐（20 篇，点击展开）</b></summary>

| # | 论文 | 年份 | 领域 | 为什么必读 | 状态 |
|---:|---|---:|---|---|---|
| 031 | [Language Models are Unsupervised Multitask Learners](Language%20Models%20are%20Unsupervised%20Multitask%20Learners.pdf) | 2019 | NLP | GPT-2：WebText + 零样本任务迁移，规模律初现 | ✅ |
| 032 | [Transformer-XL: Attentive Language Models Beyond a Fixed-Length Context](Transformer-XL%EF%BC%9AAttentive%20Language%20Models%20Beyond%20a%20Fixed-Length%20Context.pdf) | 2019 | NLP / 架构 | 段级循环 + 相对位置编码，第一次认真处理长上下文 | ✅ |
| 033 | [Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer](Exploring%20the%20Limits%20of%20Transfer%20Learning%20with%20a%20Unified%20Text-to-Text%20Transformer.pdf) | 2019 | NLP | T5：text-to-text 统一框架 + C4 + 系统消融，预训练配方集大成 | ✅ |
| 034 | [BART：Denoising Sequence-to-Sequence Pre-training for Natural Language Generation, Translation, and Comprehension](BART%EF%BC%9ADenoising%20Sequence-to-Sequence%20Pre-training%20for%20Natural%20Language%20Generation%2C%20Translation%2C%20and%20Comprehension.pdf) | 2019 | NLP / 生成 | 去噪自编码预训练，把 BERT 的理解力与 GPT 的生成力合到一个框架 | ✅ |
| 035 | [RoBERTa：A Robustly Optimized BERT Pretraining Approach](RoBERTa%EF%BC%9AA%20Robustly%20Optimized%20BERT%20Pretraining%20Approach.pdf) | 2019 | NLP | 更大批量、更多数据、去掉 NSP——证明 BERT 的配方还能再榨一大截 | ✅ |
| 036 | [XLNet：Generalized Autoregressive Pretraining for Language Understanding](XLNet%EF%BC%9AGeneralized%20Autoregressive%20Pretraining%20for%20Language%20Understanding.pdf) | 2019 | NLP | 排列语言建模，把自回归与双向上下文统一，补足 BERT 的掩码偏差 | ✅ |
| 037 | [ELECTRA：Pre-training Text Encoders as Discriminators Rather Than Generators](ELECTRA%EF%BC%9APre-training%20Text%20Encoders%20as%20Discriminators%20Rather%20Than%20Generators.pdf) | 2020 | NLP | 判别式预训练：让模型当「找茬评委」，算力效率远超掩码语言模型 | ✅ |
| 038 | [LLaMA：Open and Efficient Foundation Language Models](LLaMA%EF%BC%9AOpen%20and%20Efficient%20Foundation%20Language%20Models.pdf) | 2023 | 大模型 | 开源基座模型起点：用更多 token 训更小模型，把大模型带回研究社区 | ✅ |
| 039 | [LoRA：Low-Rank Adaptation of Large Language Models](LoRA%EF%BC%9ALow-Rank%20Adaptation%20of%20Large%20Language%20Models.pdf) | 2021 | 高效微调 | 冻结原权重、只训低秩增量，微调成本下降几个数量级 | ✅ |
| 040 | [Chain-of-Thought Prompting：Elicits Reasoning in Large Language Models](Chain-of-Thought%20Prompting%EF%BC%9AElicits%20Reasoning%20in%20Large%20Language%20Models.pdf) | 2022 | 推理 | 在提示里写「让我们一步步思考」，大模型推理能力被瞬间解锁 | ✅ |
| 041 | [Self-Consistency：Improves Chain of Thought Reasoning in Language Models](Self-Consistency%EF%BC%9AImproves%20Chain%20of%20Thought%20Reasoning%20in%20Language%20Models.pdf) | 2022 | 推理 | 采样多条推理路径再投票：一致性本身就是置信度 | ✅ |
| 042 | [Tree of Thoughts：Deliberate Problem Solving with Large Language Models](Tree%20of%20Thoughts%EF%BC%9ADeliberate%20Problem%20Solving%20with%20Large%20Language%20Models.pdf) | 2023 | 推理 | 把线性思维链扩展成可搜索的树，引入 BFS/DFS、评估与回溯 | ✅ |
| 043 | [ReAct：Synergizing Reasoning and Acting in Language Models](ReAct%EF%BC%9ASynergizing%20Reasoning%20and%20Acting%20in%20Language%20Models.pdf) | 2022 | Agent | 推理与行动交替进行，现代 Agent 范式的开篇 | ✅ |
| 044 | [FlashAttention：Fast and Memory-Efficient Exact Attention with IO-Awareness](FlashAttention%EF%BC%9AFast%20and%20Memory-Efficient%20Exact%20Attention%20with%20IO-Awareness.pdf) | 2022 | 系统 / 架构 | 把注意力看成显存搬运问题：分块、融合、重计算，精确注意力也能飞快 | ✅ |
| 045 | [QLoRA：Efficient Finetuning of Quantized LLMs](QLoRA%EF%BC%9AEfficient%20Finetuning%20of%20Quantized%20LLMs.pdf) | 2023 | 高效微调 | 4-bit 量化基座 + LoRA，单张消费级显卡微调 65B 模型 | ✅ |
| 046 | [Llama 2：Open Foundation and Fine-Tuned Chat Models](Llama%202%EF%BC%9AOpen%20Foundation%20and%20Fine-Tuned%20Chat%20Models.pdf) | 2023 | 大模型 | 开源可商用对话模型 + 完整 RLHF 配方，工业级对齐实践手册 | ✅ |
| 047 | [Mamba：Linear-Time Sequence Modeling with Selective State Spaces](Mamba%EF%BC%9ALinear-Time%20Sequence%20Modeling%20with%20Selective%20State%20Spaces.pdf) | 2023 | 架构 | 让状态空间的参数随输入变化，线性时间建模序列，Transformer 之外的强力候选 | ✅ |
| 048 | [Mixtral of Experts：稀疏专家混合大模型](Mixtral%20of%20Experts%EF%BC%9A%E7%A8%80%E7%96%8F%E4%B8%93%E5%AE%B6%E6%B7%B7%E5%90%88%E5%A4%A7%E6%A8%A1%E5%9E%8B.pdf) | 2024 | 架构 | 每层 8 个专家只激活 2 个：参数量很大、每次计算很小，开源 MoE 代表 | ✅ |
| 049 | [Direct Preference Optimization：你的语言模型其实就是一个奖励模型](Direct%20Preference%20Optimization%EF%BC%9A%E4%BD%A0%E7%9A%84%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E5%85%B6%E5%AE%9E%E5%B0%B1%E6%98%AF%E4%B8%80%E4%B8%AA%E5%A5%96%E5%8A%B1%E6%A8%A1%E5%9E%8B.pdf) | 2023 | 对齐 | 把 RLHF 的奖励与策略合并，用分类损失直接做偏好优化 | ✅ |
| 050 | [InstructGPT：用人类反馈训练语言模型遵循指令](InstructGPT%EF%BC%9A%E7%94%A8%E4%BA%BA%E7%B1%BB%E5%8F%8D%E9%A6%88%E8%AE%AD%E7%BB%83%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E9%81%B5%E5%BE%AA%E6%8C%87%E4%BB%A4.pdf) | 2022 | 对齐 | SFT + 奖励模型 + PPO 三阶段，ChatGPT 之前最重要的对齐 blueprint | ✅ |

</details>

<details>
<summary><b>051–080 · 规模律、系统、视觉自监督与生成（30 篇，点击展开）</b></summary>

| # | 论文 | 年份 | 领域 | 为什么必读 | 状态 |
|---:|---|---:|---|---|---|
| 051 | [Scaling Laws for Neural Language Models：神经语言模型的缩放定律](Scaling%20Laws%20for%20Neural%20Language%20Models%EF%BC%9A%E7%A5%9E%E7%BB%8F%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E7%9A%84%E7%BC%A9%E6%94%BE%E5%AE%9A%E5%BE%8B.pdf) | 2020 | 规模律 | 模型越大损失越低且服从幂律，把「堆规模」变成可预测的工程 | ✅ |
| 052 | [Chinchilla：训练算力最优的大语言模型](Chinchilla%EF%BC%9A%E8%AE%AD%E7%BB%83%E7%AE%97%E5%8A%9B%E6%9C%80%E4%BC%98%E7%9A%84%E5%A4%A7%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B.pdf) | 2022 | 规模律 | 参数与 token 应同比例增长，纠正「只堆参数」的训练配方 | ✅ |
| 053 | [Outrageously Large Neural Networks：稀疏门控混合专家层 MoE](Outrageously%20Large%20Neural%20Networks%EF%BC%9A%E7%A8%80%E7%96%8F%E9%97%A8%E6%8E%A7%E6%B7%B7%E5%90%88%E4%B8%93%E5%AE%B6%E5%B1%82%20MoE.pdf) | 2017 | 架构 | 稀疏门控专家层：参数量极大、单次计算很小，MoE 的开山 | ✅ |
| 054 | [Switch Transformer：用简单高效的稀疏性扩展到万亿参数模型](Switch%20Transformer%EF%BC%9A%E7%94%A8%E7%AE%80%E5%8D%95%E9%AB%98%E6%95%88%E7%9A%84%E7%A8%80%E7%96%8F%E6%80%A7%E6%89%A9%E5%B1%95%E5%88%B0%E4%B8%87%E4%BA%BF%E5%8F%82%E6%95%B0%E6%A8%A1%E5%9E%8B.pdf) | 2021 | 架构 | 每个 token 只路由到一个专家，把 MoE 简化到可大规模训练 | ✅ |
| 055 | [RAG：为知识密集型任务给语言模型接上外部记忆](RAG%EF%BC%9A%E4%B8%BA%E7%9F%A5%E8%AF%86%E5%AF%86%E9%9B%86%E5%9E%8B%E4%BB%BB%E5%8A%A1%E7%BB%99%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E6%8E%A5%E4%B8%8A%E5%A4%96%E9%83%A8%E8%AE%B0%E5%BF%86.pdf) | 2020 | 检索增强 | 参数化记忆 + 非参数化检索，知识可更新、可溯源 | ✅ |
| 056 | [DPR：用稠密向量检索替代 BM25 做开放域问答](DPR%EF%BC%9A%E7%94%A8%E7%A8%A0%E5%AF%86%E5%90%91%E9%87%8F%E6%A3%80%E7%B4%A2%E6%9B%BF%E4%BB%A3%20BM25%20%E5%81%9A%E5%BC%80%E6%94%BE%E5%9F%9F%E9%97%AE%E7%AD%94.pdf) | 2020 | 检索增强 | 用双编码器稠密检索取代关键词匹配，RAG 的检索支柱 | ✅ |
| 057 | [Deep RL from Human Preferences：从人类偏好中做深度强化学习](Deep%20RL%20from%20Human%20Preferences%EF%BC%9A%E4%BB%8E%E4%BA%BA%E7%B1%BB%E5%81%8F%E5%A5%BD%E4%B8%AD%E5%81%9A%E6%B7%B1%E5%BA%A6%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0.pdf) | 2017 | 对齐 / RL | 让人类比较轨迹而非写奖励函数，RLHF 的思想源头 | ✅ |
| 058 | [MAE：遮住 75% 图片让模型自己补全](MAE%EF%BC%9A%E9%81%AE%E4%BD%8F%2075%25%20%E5%9B%BE%E7%89%87%E8%AE%A9%E6%A8%A1%E5%9E%8B%E8%87%AA%E5%B7%B1%E8%A1%A5%E5%85%A8.pdf) | 2021 | 视觉自监督 | 高掩码率 + 非对称编解码，视觉自监督的简洁高效范式 | ✅ |
| 059 | [Swin Transformer：把窗口挪一挪Transformer成了通用视觉骨干](Swin%20Transformer%EF%BC%9A%E6%8A%8A%E7%AA%97%E5%8F%A3%E6%8C%AA%E4%B8%80%E6%8C%AATransformer%E6%88%90%E4%BA%86%E9%80%9A%E7%94%A8%E8%A7%86%E8%A7%89%E9%AA%A8%E5%B9%B2.pdf) | 2021 | 视觉 | 移动窗口 + 层级结构，让 Transformer 成为通用视觉骨干 | ✅ |
| 060 | [DETR：把目标检测变成集合预测扔掉锚框和NMS](DETR%EF%BC%9A%E6%8A%8A%E7%9B%AE%E6%A0%87%E6%A3%80%E6%B5%8B%E5%8F%98%E6%88%90%E9%9B%86%E5%90%88%E9%A2%84%E6%B5%8B%E6%89%94%E6%8E%89%E9%94%9A%E6%A1%86%E5%92%8CNMS.pdf) | 2020 | 检测 | 二分图匹配 + Transformer，端到端检测无需锚框与 NMS | ✅ |
| 061 | [Mask R-CNN：给Faster R-CNN加一根mask分支](Mask%20R-CNN%EF%BC%9A%E7%BB%99Faster%20R-CNN%E5%8A%A0%E4%B8%80%E6%A0%B9mask%E5%88%86%E6%94%AF.pdf) | 2017 | 检测 / 分割 | RoIAlign + 并行 mask 分支，实例分割的标准框架 | ✅ |
| 062 | [FPN：花一份计算的钱拿到多尺度特征金字塔](FPN%EF%BC%9A%E8%8A%B1%E4%B8%80%E4%BB%BD%E8%AE%A1%E7%AE%97%E7%9A%84%E9%92%B1%E6%8B%BF%E5%88%B0%E5%A4%9A%E5%B0%BA%E5%BA%A6%E7%89%B9%E5%BE%81%E9%87%91%E5%AD%97%E5%A1%94.pdf) | 2017 | 检测 | 自顶向下 + 横向连接，一份计算换来多尺度特征 | ✅ |
| 063 | [Focal Loss：一个损失函数让单阶段追平两阶段](Focal%20Loss%EF%BC%9A%E4%B8%80%E4%B8%AA%E6%8D%9F%E5%A4%B1%E5%87%BD%E6%95%B0%E8%AE%A9%E5%8D%95%E9%98%B6%E6%AE%B5%E8%BF%BD%E5%B9%B3%E4%B8%A4%E9%98%B6%E6%AE%B5.pdf) | 2017 | 检测 | 下调易分样本权重，解决正负样本极度不平衡 | ✅ |
| 064 | [MoCo：把对比学习看成查字典](MoCo%EF%BC%9A%E6%8A%8A%E5%AF%B9%E6%AF%94%E5%AD%A6%E4%B9%A0%E7%9C%8B%E6%88%90%E6%9F%A5%E5%AD%97%E5%85%B8.pdf) | 2020 | 视觉自监督 | 队列 + 动量编码器维护大负样本字典，无监督视觉预训练起飞 | ✅ |
| 065 | [SimCLR：极简对比学习框架](SimCLR%EF%BC%9A%E6%9E%81%E7%AE%80%E5%AF%B9%E6%AF%94%E5%AD%A6%E4%B9%A0%E6%A1%86%E6%9E%B6.pdf) | 2020 | 视觉自监督 | 数据增强 + 大 batch + 投影头，证明「简单」也能很强 | ✅ |
| 066 | [BYOL：不要负样本的两个网络互预测](BYOL%EF%BC%9A%E4%B8%8D%E8%A6%81%E8%B4%9F%E6%A0%B7%E6%9C%AC%E7%9A%84%E4%B8%A4%E4%B8%AA%E7%BD%91%E7%BB%9C%E4%BA%92%E9%A2%84%E6%B5%8B.pdf) | 2020 | 视觉自监督 | 无负样本也能学到表示，打破对比学习的必需假设 | ✅ |
| 067 | [DINO：无标签自蒸馏让ViT自己学会分割](DINO%EF%BC%9A%E6%97%A0%E6%A0%87%E7%AD%BE%E8%87%AA%E8%92%B8%E9%A6%8F%E8%AE%A9ViT%E8%87%AA%E5%B7%B1%E5%AD%A6%E4%BC%9A%E5%88%86%E5%89%B2.pdf) | 2021 | 视觉自监督 | 自蒸馏产生涌现的语义分割与注意力图，无监督 ViT 的里程碑 | ✅ |
| 068 | [DALL·E：把文本和图像当一条数据流自回归建模](DALL%C2%B7E%EF%BC%9A%E6%8A%8A%E6%96%87%E6%9C%AC%E5%92%8C%E5%9B%BE%E5%83%8F%E5%BD%93%E4%B8%80%E6%9D%A1%E6%95%B0%E6%8D%AE%E6%B5%81%E8%87%AA%E5%9B%9E%E5%BD%92%E5%BB%BA%E6%A8%A1.pdf) | 2021 | 生成 | 文本与图像 token 统一成序列，开启大规模文生图时代 | ✅ |
| 069 | [Latent Diffusion：把扩散搬到潜空间的高效高分辨率生成](Latent%20Diffusion%EF%BC%9A%E6%8A%8A%E6%89%A9%E6%95%A3%E6%90%AC%E5%88%B0%E6%BD%9C%E7%A9%BA%E9%97%B4%E7%9A%84%E9%AB%98%E6%95%88%E9%AB%98%E5%88%86%E8%BE%A8%E7%8E%87%E7%94%9F%E6%88%90.pdf) | 2022 | 生成 | 先压缩到潜空间再扩散，高分辨率生成的算力门槛被打下来 | ✅ |
| 070 | [StyleGAN：把风格注入每一层的可控照片级生成](StyleGAN%EF%BC%9A%E6%8A%8A%E9%A3%8E%E6%A0%BC%E6%B3%A8%E5%85%A5%E6%AF%8F%E4%B8%80%E5%B1%82%E7%9A%84%E5%8F%AF%E6%8E%A7%E7%85%A7%E7%89%87%E7%BA%A7%E7%94%9F%E6%88%90.pdf) | 2019 | 生成 | 风格分层注入 + 解耦潜空间，让 GAN 生成可精细控制 | ✅ |
| 071 | [WGAN：换个距离度量让GAN训练稳定](WGAN%EF%BC%9A%E6%8D%A2%E4%B8%AA%E8%B7%9D%E7%A6%BB%E5%BA%A6%E9%87%8F%E8%AE%A9GAN%E8%AE%AD%E7%BB%83%E7%A8%B3%E5%AE%9A.pdf) | 2017 | 生成 | Wasserstein 距离替掉 JS 散度，GAN 训练首次有了稳定理论 | ✅ |
| 072 | [pix2pix：一个条件GAN通吃图到图转换](pix2pix%EF%BC%9A%E4%B8%80%E4%B8%AA%E6%9D%A1%E4%BB%B6GAN%E9%80%9A%E5%90%83%E5%9B%BE%E5%88%B0%E5%9B%BE%E8%BD%AC%E6%8D%A2.pdf) | 2017 | 生成 | 条件 GAN + L1 重建，图像转换任务的统一框架 | ✅ |
| 073 | [CycleGAN：没有配对数据也能转换图像](CycleGAN%EF%BC%9A%E6%B2%A1%E6%9C%89%E9%85%8D%E5%AF%B9%E6%95%B0%E6%8D%AE%E4%B9%9F%E8%83%BD%E8%BD%AC%E6%8D%A2%E5%9B%BE%E5%83%8F.pdf) | 2017 | 生成 | 循环一致性损失实现无配对域转换，极大放宽数据要求 | ✅ |
| 074 | [AlphaZero：同一套算法从零自学三种棋全部超越人类](AlphaZero%EF%BC%9A%E5%90%8C%E4%B8%80%E5%A5%97%E7%AE%97%E6%B3%95%E4%BB%8E%E9%9B%B6%E8%87%AA%E5%AD%A6%E4%B8%89%E7%A7%8D%E6%A3%8B%E5%85%A8%E9%83%A8%E8%B6%85%E8%B6%8A%E4%BA%BA%E7%B1%BB.pdf) | 2017 | 强化学习 | 单一算法从零自博弈征服国际象棋/将棋/围棋，搜索与学习融合的巅峰 | ✅ |
| 075 | [MuZero：不告诉规则自己学世界模型来规划](MuZero%EF%BC%9A%E4%B8%8D%E5%91%8A%E8%AF%89%E8%A7%84%E5%88%99%E8%87%AA%E5%B7%B1%E5%AD%A6%E4%B8%96%E7%95%8C%E6%A8%A1%E5%9E%8B%E6%9D%A5%E8%A7%84%E5%88%92.pdf) | 2019 | 强化学习 | 不预测观测只预测奖励/价值/策略，学到的隐模型足以规划 | ✅ |
| 076 | [PPO：靠裁剪把策略更新关进笼子的默认强化学习算法](PPO%EF%BC%9A%E9%9D%A0%E8%A3%81%E5%89%AA%E6%8A%8A%E7%AD%96%E7%95%A5%E6%9B%B4%E6%96%B0%E5%85%B3%E8%BF%9B%E7%AC%BC%E5%AD%90%E7%9A%84%E9%BB%98%E8%AE%A4%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0%E7%AE%97%E6%B3%95.pdf) | 2017 | 强化学习 | 裁剪概率比实现稳定小步更新，on-policy 的默认基线 | ✅ |
| 077 | [SAC：熵也要最大化的稳定高效强化学习](SAC%EF%BC%9A%E7%86%B5%E4%B9%9F%E8%A6%81%E6%9C%80%E5%A4%A7%E5%8C%96%E7%9A%84%E7%A8%B3%E5%AE%9A%E9%AB%98%E6%95%88%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0.pdf) | 2018 | 强化学习 | off-policy + 最大熵 + 双 Q，样本效率与稳定性兼得 | ✅ |
| 078 | [Decision Transformer：把强化学习变成序列生成问题](Decision%20Transformer%EF%BC%9A%E6%8A%8A%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0%E5%8F%98%E6%88%90%E5%BA%8F%E5%88%97%E7%94%9F%E6%88%90%E9%97%AE%E9%A2%98.pdf) | 2021 | 强化学习 | 把回报当 prompt、动作当 token，决策变成条件序列生成 | ✅ |
| 079 | [S4：用结构化状态空间高效建模长序列](S4%EF%BC%9A%E7%94%A8%E7%BB%93%E6%9E%84%E5%8C%96%E7%8A%B6%E6%80%81%E7%A9%BA%E9%97%B4%E9%AB%98%E6%95%88%E5%BB%BA%E6%A8%A1%E9%95%BF%E5%BA%8F%E5%88%97.pdf) | 2021 | 架构 | HiPPO + NPLR + Cauchy 核，长卷积训练/推理两全，Mamba 的地基 | ✅ |
| 080 | [Hyena：用长卷积与门控替代注意力](Hyena%EF%BC%9A%E7%94%A8%E9%95%BF%E5%8D%B7%E7%A7%AF%E4%B8%8E%E9%97%A8%E6%8E%A7%E6%9B%BF%E4%BB%A3%E6%B3%A8%E6%84%8F%E5%8A%9B.pdf) | 2023 | 架构 | 隐式长卷积 + 门控递推复现注意力的关键能力，无注意力也能上下文学习 | ✅ |

</details>

<details open>
<summary><b>081–095 · 长上下文、高效微调、推理与 Agent（15 篇，点击收起）</b></summary>

| # | 论文 | 年份 | 领域 | 为什么必读 | 状态 |
|---:|---|---:|---|---|---|
| 081 | [Longformer：用局部窗口与全局注意力处理长文档](Longformer%EF%BC%9A%E7%94%A8%E5%B1%80%E9%83%A8%E7%AA%97%E5%8F%A3%E4%B8%8E%E5%85%A8%E5%B1%80%E6%B3%A8%E6%84%8F%E5%8A%9B%E5%A4%84%E7%90%86%E9%95%BF%E6%96%87%E6%A1%A3.pdf) | 2020 | 长上下文 | 滑动窗口 + 少量全局 token，把注意力从全连接变成可控稀疏 | ✅ |
| 082 | [Big Bird：用随机与全局注意力扩展序列长度](Big%20Bird%EF%BC%9A%E7%94%A8%E9%9A%8F%E6%9C%BA%E4%B8%8E%E5%85%A8%E5%B1%80%E6%B3%A8%E6%84%8F%E5%8A%9B%E6%89%A9%E5%B1%95%E5%BA%8F%E5%88%97%E9%95%BF%E5%BA%A6.pdf) | 2020 | 长上下文 | 窗口 + 随机 + 全局三种连接，给出稀疏注意力的理论保证 | ✅ |
| 083 | [Reformer：用哈希注意力与可逆网络高效训练长序列](Reformer%EF%BC%9A%E7%94%A8%E5%93%88%E5%B8%8C%E6%B3%A8%E6%84%8F%E5%8A%9B%E4%B8%8E%E5%8F%AF%E9%80%86%E7%BD%91%E7%BB%9C%E9%AB%98%E6%95%88%E8%AE%AD%E7%BB%83%E9%95%BF%E5%BA%8F%E5%88%97.pdf) | 2020 | 长上下文 | LSH 近似注意力 + 可逆残差，降低长序列显存与计算 | ✅ |
| 084 | [Megatron-LM：用张量并行训练十亿参数模型](Megatron-LM%EF%BC%9A%E7%94%A8%E5%BC%A0%E9%87%8F%E5%B9%B6%E8%A1%8C%E8%AE%AD%E7%BB%83%E5%8D%81%E4%BA%BF%E5%8F%82%E6%95%B0%E6%A8%A1%E5%9E%8B.pdf) | 2019 | 大模型系统 | 把矩阵乘法切到多卡上，是理解Tensor并行与大模型训练的起点 | ✅ |
| 085 | [PaLM：5400亿参数与涌现能力的大规模展示](PaLM%EF%BC%9A5400%E4%BA%BF%E5%8F%82%E6%95%B0%E4%B8%8E%E6%B6%8C%E7%8E%B0%E8%83%BD%E5%8A%9B%E7%9A%84%E5%A4%A7%E8%A7%84%E6%A8%A1%E5%B1%95%E7%A4%BA.pdf) | 2022 | 大模型 | Pathways 训练栈 + 540B 模型，系统展示规模带来的能力跃迁 | ✅ |
| 086 | [Prefix-Tuning：冻结大模型只学一段虚拟前缀](Prefix-Tuning%EF%BC%9A%E5%86%BB%E7%BB%93%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%8F%AA%E5%AD%A6%E4%B8%80%E6%AE%B5%E8%99%9A%E6%8B%9F%E5%89%8D%E7%BC%80.pdf) | 2021 | 高效微调 | 不改权重，只优化每层注意力前缀，是软提示路线的开端 | ✅ |
| 087 | [Prompt Tuning：模型够大时只调输入层软token就够了](Prompt%20Tuning%EF%BC%9A%E6%A8%A1%E5%9E%8B%E5%A4%9F%E5%A4%A7%E6%97%B6%E5%8F%AA%E8%B0%83%E8%BE%93%E5%85%A5%E5%B1%82%E8%BD%AFtoken%E5%B0%B1%E5%A4%9F%E4%BA%86.pdf) | 2021 | 高效微调 | 证明模型规模足够大时，只学输入层软 token 就能追平全量微调 | ✅ |
| 088 | [Adapter：冻结BERT在层间插入极小瓶颈模块](Adapter%EF%BC%9A%E5%86%BB%E7%BB%93BERT%E5%9C%A8%E5%B1%82%E9%97%B4%E6%8F%92%E5%85%A5%E6%9E%81%E5%B0%8F%E7%93%B6%E9%A2%88%E6%A8%A1%E5%9D%97.pdf) | 2019 | 高效微调 | 每层只插入少量可训练参数，多任务复用一个基座 | ✅ |
| 089 | [LLM.int8()：把大模型权重压到8位推理不掉点](LLM.int8%28%29%EF%BC%9A%E6%8A%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%9D%83%E9%87%8D%E5%8E%8B%E5%88%B08%E4%BD%8D%E6%8E%A8%E7%90%86%E4%B8%8D%E6%8E%89%E7%82%B9.pdf) | 2022 | 量化 | 识别并单独处理异常值通道，让 8-bit 推理近乎无损 | ✅ |
| 090 | [GPTQ：一次量化把大模型压到3-4位单卡跑175B](GPTQ%EF%BC%9A%E4%B8%80%E6%AC%A1%E9%87%8F%E5%8C%96%E6%8A%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%8E%8B%E5%88%B03-4%E4%BD%8D%E5%8D%95%E5%8D%A1%E8%B7%91175B.pdf) | 2022 | 量化 | 逐层误差补偿的后训练量化，成为大模型低成本部署标配 | ✅ |
| 091 | [Self-Instruct：用模型自生成指令对齐语言模型](Self-Instruct%EF%BC%9A%E7%94%A8%E6%A8%A1%E5%9E%8B%E8%87%AA%E7%94%9F%E6%88%90%E6%8C%87%E4%BB%A4%E5%AF%B9%E9%BD%90%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B.pdf) | 2022 | 对齐 / 数据 | 175 条种子任务自造 5 万指令，Alpaca / Vicuna 路线的起点 | ✅ |
| 092 | [Toolformer：让语言模型自己学会用工具](Toolformer%EF%BC%9A%E8%AE%A9%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E8%87%AA%E5%B7%B1%E5%AD%A6%E4%BC%9A%E7%94%A8%E5%B7%A5%E5%85%B7.pdf) | 2023 | 工具调用 | 自监督地学会插入 API 调用，并用困惑度下降过滤有效调用 | ✅ |
| 093 | [Reflexion：用语言反馈做强化的语言智能体](Reflexion%EF%BC%9A%E7%94%A8%E8%AF%AD%E8%A8%80%E5%8F%8D%E9%A6%88%E5%81%9A%E5%BC%BA%E5%8C%96%E7%9A%84%E8%AF%AD%E8%A8%80%E6%99%BA%E8%83%BD%E4%BD%93.pdf) | 2023 | Agent | 不更新权重，把失败反思写进记忆，下一轮重试时直接用 | ✅ |
| 094 | [Training Verifiers：训练验证器解决数学应用题GSM8K](Training%20Verifiers%EF%BC%9A%E8%AE%AD%E7%BB%83%E9%AA%8C%E8%AF%81%E5%99%A8%E8%A7%A3%E5%86%B3%E6%95%B0%E5%AD%A6%E5%BA%94%E7%94%A8%E9%A2%98GSM8K.pdf) | 2021 | 推理 | 多生成 + 验证，6B 验证约等于 175B 微调（≈30× 模型放大） | ✅ |
| 095 | [Let's Verify Step by Step：逐步验证](Let%27s%20Verify%20Step%20by%20Step%EF%BC%9A%E9%80%90%E6%AD%A5%E9%AA%8C%E8%AF%81.pdf) | 2023 | 推理 | 用 PRM800K 做逐步监督，PRM 78.2% 明显超过 ORM 72.4% | ✅ |

</details>

### 计划中（096–100）

| # | 论文 | 年份 | 方向 | 状态 |
|---:|---|---:|---|---|
| 096 | Visual Instruction Tuning (LLaVA) | 2023 | 多模态 | 🚧 |
| 097 | DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via RL | 2025 | 推理 / RL | 🚧 |
| 098 | Segment Anything | 2023 | 视觉 / 分割 | 🚧 |
| 099 | Robust Speech Recognition via Large-Scale Weak Supervision (Whisper) | 2022 | 语音 | 🚧 |
| 100 | GPT-4 Technical Report | 2023 | 大模型 | 🚧 |

> 后续篇目以里程碑价值为准，可能微调顺序；完成后会从规划表移入完整目录。

---

## 维护原则

- 仓库只保留 **README + 成品 PDF**；
- 每篇 PDF 写完、检查完后**单独提交、单独推送**；
- 不提交构建脚本、原文、图片或中间文件；
- 不为了凑数字收录「只是有意思但没有改变路线」的论文；
- README 只在篇目状态发生重要变化时更新。

最近更新：092 Toolformer、093 Reflexion、094 Training Verifiers (GSM8K)、095 Let's Verify Step by Step 已完成并推送。

---

## 关于版权与使用

论文原文、图表归原作者及其机构所有。本仓库的中文导读与对照仅供个人学习与研究使用，不替代原文。引用论文时请引用 original paper；引用本导读时请注明本仓库地址。

## 反馈与贡献

发现翻译不准确、导读有误导，或想推荐「必读」论文？欢迎开 [Issue](https://github.com/EthanWang-cn/classic-papers-bilingual-guide/issues) 或直接提 PR。

如果这份导读帮你省了时间，给个 ⭐ 让更多人看到。

---

<p align="center">持续更新中 · 95 / 100</p>
