# Classic Papers, Bilingual Guides

<div align="center">

**用中英对照的方式，读透 AI 领域最值得读的 100 篇论文。**

**进度：50 / 100** · 每篇一个 PDF · 写完检查完单独推送

</div>

## 仓库结构

```
.
├── README.md      # 本文件：总览、选文标准、清单
└── *.pdf          # 每篇一个 PDF，文件名即论文名

```

---

## 为什么要有这个仓库

读原论文是理解一个领域最快的方式，但大多数经典论文对中文读者有三道坎：

1. **语言关**——专业英文 + 隐含的领域语境，逐句啃非常慢；
2. **上下文关**——论文写作时默认你知道它在回应什么问题（比如 Transformer 默认你熟悉 RNN 的序列依赖），缺了这层背景就读成了"零件说明书"；
3. **取舍关**——论文里哪些是真正的关键创新、哪些是当时的工程补丁、哪些结论今天已经过时，没人告诉你。

这个仓库把每一篇做成一份**可以直接读、读完就能聊**的双语导读 PDF。不是机翻，不是摘要，而是带着判断的精读。

## 每篇的固定结构

> 文件名即论文名，每篇一个 PDF，顺序固定：

| 部分 | 内容 |
|---|---|
| **1. 原文链接** | arXiv / 官方发表地址，以及作者、年份、发表会议等元信息 |
| **2. 逐段翻译** | 英文原文与中文译文逐段对照（EN 灰底 / 译文跟在后面），公式、表格、超参数、引用编号全部保留 |
| **3. 总结对照导读 + 我的理解** | 这篇论文在解决什么问题、它之前的世界是什么样的、核心创新到底"新"在哪、哪些是今天仍在用的东西、哪些已经过时、常见误解、以及**它和后来的模型有什么因果关系**（例如：Transformer 本质上是把 RNN 的时间步递推换成了"所有位置一次性互看"的注意力矩阵运算——为什么这样能并行、为什么又埋下了 O(n²) 的长上下文隐患） |

导读部分不是复述摘要，而是写**真正有用的干货**：读完你应该能回答"这篇论文为什么值得读""它改变了什么""它还留下了什么问题"。

## 选文标准

我们不按引用量堆砌，而是按 **「里程碑意义 × 必读程度 × 思想含量」** 选：

- **改变了技术路线**：发布了之后，后来的工作明显分成"之前"和"之后"（AlexNet、Transformer、BERT）；
- **提出了一个被反复复用的机制**：注意力、残差、GAN 对抗训练、扩散过程等；
- **思想足够干净**：能在十几页里把一个核心想法讲透，值得逐段精读；
- **今天仍在被引用和讨论**：不是考古，是理解当下系统的必要背景。

计划 **100 篇**，按"深度学习革命 → 视觉 → 序列与注意力 → 生成模型 → 自监督与大模型 → 强化学习与多模态"的脉络编排，分批推送。

## 论文清单

状态：✅ 已推送 ｜ 🚧 撰写中 ｜ ⏳ 计划中

### 已完成（001–050）

| # | 论文 | 年份 | 领域 | 为什么必读 | 状态 |
|---:|---|---:|---|---|---|
| 001 | [Attention Is All You Need](Attention%20Is%20All%20You%20Need.pdf) | 2017 | NLP / 架构 | 去掉循环与卷积，只用注意力建模序列；今天所有大模型的骨架 | ✅ |
| 002 | [ImageNet Classification with Deep Convolutional Neural Networks](ImageNet%20Classification%20with%20Deep%20Convolutional%20Neural%20Networks.pdf) | 2012 | 视觉 | 深度学习复兴的起点：GPU + ReLU + Dropout + 数据增强 | ✅ |
| 003 | [Generative Adversarial Nets](Generative%20Adversarial%20Nets.pdf) | 2014 | 生成模型 | 生成器与判别器互相博弈，绕开显式概率建模 | ✅ |
| 004 | [Deep Residual Learning for Image Recognition](Deep%20Residual%20Learning%20for%20Image%20Recognition.pdf) | 2015 | 视觉 / 架构 | 残差连接让上百层网络可训练，现代深层网络标准件 | ✅ |
| 005 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](BERT%EF%BC%9APre-training%20of%20Deep%20Bidirectional%20Transformers%20for%20Language%20Understanding.pdf) | 2018 | NLP | Transformer 编码器双向预训练，"预训练 + 微调"范式的代表 | ✅ |
| 006 | [Long Short-Term Memory](Long%20Short-Term%20Memory.pdf) | 1997 | 序列建模 | 门控解决长依赖，预训练时代之前序列建模的默认值 | ✅ |
| 007 | [Sequence to Sequence Learning with Neural Networks](Sequence%20to%20Sequence%20Learning%20with%20Neural%20Networks.pdf) | 2014 | 序列转换 |  encoder-decoder 的开山之作，机器翻译的神经化起点 | ✅ |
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

### 规划中（051–100）

> 按里程碑价值编排，后续可能微调顺序。已完成的论文会从规划清单移入上方已完成清单。

<details>
<summary>点击展开后 50 篇规划</summary>

| # | 论文 | 年份 | 方向 |
|---:|---|---:|---|
| 051 | Scaling Laws for Neural Language Models | 2020 | 规模律 |
| 052 | Training Compute-Optimal Large Language Models (Chinchilla) | 2022 | 规模律 |
| 053 | Outrageously Large Neural Networks (MoE) | 2017 | 架构 |
| 054 | Switch Transformers | 2021 | 架构 |
| 055 | Retrieval-Augmented Generation for Knowledge-Intensive NLP | 2020 | 检索增强 |
| 056 | Dense Passage Retrieval for Open-Domain Question Answering | 2020 | 检索增强 |
| 057 | Deep Reinforcement Learning from Human Preferences | 2017 | 对齐 / RL |
| 058 | Masked Autoencoders Are Scalable Vision Learners (MAE) | 2021 | 视觉自监督 |
| 059 | Swin Transformer: Hierarchical Vision Transformer | 2021 | 视觉 |
| 060 | End-to-End Object Detection with Transformers (DETR) | 2020 | 检测 |
| 061 | Mask R-CNN | 2017 | 检测 / 分割 |
| 062 | Feature Pyramid Networks for Object Detection | 2017 | 检测 |
| 063 | Focal Loss for Dense Object Detection | 2017 | 检测 |
| 064 | Momentum Contrast for Unsupervised Visual Representation Learning | 2020 | 视觉自监督 |
| 065 | A Simple Framework for Contrastive Learning (SimCLR) | 2020 | 视觉自监督 |
| 066 | Bootstrap Your Own Latent (BYOL) | 2020 | 视觉自监督 |
| 067 | Emerging Properties in Self-Supervised Vision Transformers (DINO) | 2021 | 视觉自监督 |
| 068 | Zero-Shot Text-to-Image Generation (DALL·E) | 2021 | 生成 |
| 069 | High-Resolution Image Synthesis with Latent Diffusion Models | 2022 | 生成 |
| 070 | A Style-Based Generator Architecture for GANs (StyleGAN) | 2019 | 生成 |
| 071 | Wasserstein GAN | 2017 | 生成 |
| 072 | Image-to-Image Translation with Conditional Adversarial Nets | 2017 | 生成 |
| 073 | Unpaired Image-to-Image Translation (CycleGAN) | 2017 | 生成 |
| 074 | Mastering Chess and Shogi by Self-Play (AlphaZero) | 2017 | 强化学习 |
| 075 | Mastering Atari, Go, Chess and Shogi (MuZero) | 2019 | 强化学习 |
| 076 | Proximal Policy Optimization Algorithms | 2017 | 强化学习 |
| 077 | Soft Actor-Critic | 2018 | 强化学习 |
| 078 | Decision Transformer | 2021 | 强化学习 |
| 079 | Efficiently Modeling Long Sequences with Structured State Spaces | 2022 | 架构 |
| 080 | Hyena Hierarchy: Towards Larger Convolutional Language Models | 2023 | 架构 |
| 081 | Longformer: The Long-Document Transformer | 2020 | 长上下文 |
| 082 | Big Bird: Transformers for Longer Sequences | 2020 | 长上下文 |
| 083 | Reformer: The Efficient Transformer | 2020 | 长上下文 |
| 084 | Megatron-LM: Training Multi-Billion Parameter Language Models | 2019 | 大模型系统 |
| 085 | PaLM: Scaling Language Modeling with Pathways | 2022 | 大模型 |
| 086 | Prefix-Tuning: Optimizing Continuous Prompts for Generation | 2021 | 高效微调 |
| 087 | The Power of Scale for Parameter-Efficient Prompt Tuning | 2021 | 高效微调 |
| 088 | Parameter-Efficient Transfer Learning for NLP (Adapter) | 2019 | 高效微调 |
| 089 | LLM.int8(): 8-bit Matrix Multiplication for Transformers | 2022 | 量化 |
| 090 | GPTQ: Accurate Post-Training Quantization | 2022 | 量化 |
| 091 | Self-Instruct: Aligning Language Models with Self-Generated Instructions | 2022 | 对齐 / 数据 |
| 092 | Toolformer: Language Models Can Teach Themselves to Use Tools | 2023 | 工具调用 |
| 093 | Reflexion: Language Agents with Verbal Reinforcement Learning | 2023 | Agent |
| 094 | Training Verifiers to Solve Math Word Problems | 2021 | 推理 |
| 095 | Let's Verify Step by Step | 2023 | 推理 |
| 096 | Visual Instruction Tuning (LLaVA) | 2023 | 多模态 |
| 097 | DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via RL | 2025 | 推理 / RL |
| 098 | Segment Anything | 2023 | 视觉 / 分割 |
| 099 | Robust Speech Recognition via Large-Scale Weak Supervision (Whisper) | 2022 | 语音 |
| 100 | GPT-4 Technical Report | 2023 | 大模型 |

</details>

## 推荐阅读方式

- **第一次读一篇**：每篇 PDF 按「原文与出处 → 逐段翻译 → 总结对照导读 + 我的理解」排列。先看开头确认论文坐标和 TL;DR，再读逐段对照（公式和表格保留原文），最后读结尾导读——那里才会告诉你哪些是核心创新、哪些是时代补丁；
- **带着问题读**：每篇导读都回答了"它之前的世界 → 它做了什么 → 它留下了什么"三个问题，读完后试着用自己的话复述一遍；
- **串起来读**：按清单顺序读，你会发现很多论文是在直接回应前一篇的缺陷（ResNet 回应深层退化、Transformer 回应 RNN 顺序瓶颈、BERT 把 Transformer 编码器推向预训练）；
- **不要逐字死磕**：工程细节（数据集、超参数表）第一遍可以略过，重点看"为什么这样设计"。

## 关于翻译

- 论文原文、图表归原作者及其机构所有；本仓库的中文导读仅供学习研究使用，不构成对原文的替代；
- 如需引用论文，请引用 original paper；如需引用本导读，请注明本仓库地址。

## 反馈与贡献

发现翻译不准确、导读有误导、或想推荐"必读"论文？欢迎开 [Issue](https://github.com/EthanWang-cn/classic-papers-bilingual-guide/issues) 或直接提 PR。

如果这份导读帮你省了时间，给个 ⭐ 让更多人看到。

---

<p align="center">持续更新中 · 50 / 100</p>
