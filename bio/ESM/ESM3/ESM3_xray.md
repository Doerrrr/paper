# 让模型“模拟进化”：ESM3 的主线、机制与 esmGFP

> **阅读范围**：bioRxiv 预印本（2024-07-02，68 页，含 SI）；正式版 Science（2025）。本笔记以预印本为主，数字与措辞以正式版为准。
> **这篇是什么**：ESM3 的论文——把蛋白的**序列、结构、功能**都变成离散 token，用一个 98B 的 masked 生成模型做“任意组合提示 → 生成缺失部分”，并生成/验证了一个远离天然序列的荧光蛋白 esmGFP。
> **同目录说明**：`ESM3.md` 是旧版笔记；本文按新版 x-ray 规范重写，主线是“它到底怎么生成一个蛋白”，不是“它有多大”。
> **配图**：Fig. 1、Fig. 4 从 PDF 300 dpi 裁切（`figs_esm3/`）。

---

## 0. 一页看懂（先读这一页）

### 0.1 三问

**① 这篇文章解决什么问题？**

蛋白设计通常要同时控制三件事：**序列、结构、功能**。过去的模型大多各管一段——序列语言模型、逆折叠、结构扩散、功能预测。能不能用**一个模型**，接受任意组合的提示（比如“这几个活性位点 + 这段骨架结构”），把剩下的序列/结构/功能补全？

**② 它怎么解决？**

一条链：

```
任意组合的 prompt（序列 / 结构 / 功能 / SS8 / SASA）
  → 每条 track 各自 tokenize
  → embedding 相加 + 第一层 geometric attention（坐标）
  → 216 层 Transformer（Pre-LN、RoPE、SwiGLU）
  → 每条 track 的 regression head → logits
  → 对 masked 位置迭代采样
  → structure token 经 VQ-VAE decoder 变坐标
  → 蛋白
```

**③ 做了什么实验？**

| 实验 | 对应主线的哪一环 | 关键数字 |
|---|---|---|
| Fig. 1D/E：scaling + 无条件生成 | 模型能不能学表示/生成 | 1.4B / 7B / 98B；98B 单序列结构 LDDT **0.895** vs ESMFold 0.865（CAMEO） |
| Prompt following（正文/补充图） | 能不能按提示生成 | 7B 已能在各 track 上 pTM > 0.8；对齐后更强 |
| Fig. 4：esmGFP | 能不能生成有功能的新蛋白 | 229 aa；58% identity 到最近已知 FP；96 个突变；荧光/光谱验证 |
| Fig. 4H：进化距离估计 | 这个设计有多“远” | 估计 >500 MY（约 554 MY，区间 298–830） |

### 0.2 主线图

```mermaid
flowchart LR
    A["prompt<br/>sequence / structure / function"] --> B["tokenize<br/>7 条 track"]
    B --> C["embedding 相加<br/>+ geometric attention"]
    C --> D["216 × Transformer<br/>Pre-LN / RoPE / SwiGLU"]
    D --> E["per-track heads<br/>logits"]
    E --> F["iterative masked sampling"]
    F --> G["structure token → VQ-VAE decoder<br/>function token → 3-layer decoder"]
    G --> H["蛋白序列 / 结构"]
```

### 0.3 一句话结论

> **ESM3 的新意不是“又一个 Transformer”，而是把结构/功能也离散成 token，用一个 all-to-all 的 masked 生成目标训练；生成不是一次前向，而是“从部分遮住的状态出发，反复采样缺失 token”。**

---

## 1. 问题：为什么要把蛋白写成“多模态语言”

蛋白设计不是“生成一条序列”那么简单：

- 你可能已经知道**活性位点**（几个关键残基）；
- 你可能已经有一段**骨架结构**（比如 GFP 的桶）；
- 你可能只想要一个**功能关键词**（“荧光”“结合某靶标”）；
- 你还可能知道**二级结构**或**溶剂暴露**的约束。

传统做法是每种约束配一个专门模型，再拼起来。ESM3 的赌注是：

> **如果把序列、结构、功能都变成同一种东西——离散 token——那么一个 masked 生成模型就可以接受任意组合的提示，把剩下的部分补全。**

这和 ESM-1/ESM-2 的“表示学习”不同：ESM3 是**生成模型**，它的目标不是“读出结构”，而是“在给定约束下写出一个蛋白”。

---

## 2. 机制：ESM3 怎么从 prompt 生成蛋白

### 2.1 七条 track：先把蛋白拆成 token

ESM3 不是把结构当成连续坐标塞进网络，而是把每种模态都变成 token 序列。每条 track 都是“每个残基一个/多个 token”：

| track | 表示 | 词表大小 | 说明 |
|---|---|---|---|
| Sequence | 20 种氨基酸 + 4 种非标准 + BOS/EOS/mask/pad/unknown | **29** | 序列本身 |
| Structure tokens | VQ-VAE 编码局部原子环境 | **4096 + 4 special** | 每个残基一个 structure token |
| Structure coordinates | 主链原子坐标 | 连续 | 不 embedding，走 geometric attention |
| SS8 | 8 类二级结构 + unknown/mask | **10** | 高层结构约束 |
| SASA | 溶剂可及表面积，16 个 bin | **18** | 高层结构约束 |
| Function keywords | TF-IDF → LSH 量化 | **8 tokens/残基，每个 255** | “功能关键词”变成 token |
| Residue annotations | InterPro 多热向量 | **1478 维** | 残基级功能注释 |

**结构 token 是怎么来的**：一个 VQ-VAE 把每个残基周围的局部原子结构压成一个离散码（codebook 4096）；解码器（700M 参数）再把 token 还原成坐标。论文报告在 CAMEO 上重建 RMSD **<0.5 Å**。这一步是“结构也能当语言”的关键：**没有它，模型只能处理序列，不能处理几何**。

**功能 token 是怎么来的**：把功能关键词做 TF-IDF，再用 LSH 量化成 8 个 8-bit token；解码时用一个 3 层 Transformer 反量化。它不是“一个关键词一个 token”，而是“一个关键词集合被压成 8 个 token”。

### 2.2 网络结构：一条蛋白怎么变成 logits

> 论文 Fig. 1B 给了架构示意；下面按 Methods A.1.3–A.1.5 和 Table S1 把每一步拆开。维度取 98B 模型。

```mermaid
flowchart LR
    A["7 条 track 的 token"] --> B["各自 embedding<br/>L × 6144"]
    B --> C["相加 + pLDDT<br/>L × 6144"]
    C --> D["Block 1：MHSA + Geometric Attention + SwiGLU"]
    D --> E["Block 2..216：MHSA + SwiGLU"]
    E --> F["per-track regression head<br/>L × vocab_track"]
    F --> G["softmax / sample"]
```

| 步骤 | 操作 | 形状 | 这一步在干什么 | 为什么需要它 | 输出 |
|---|---|---|---|---|---|
| 0 输入 | 7 条 track 的 token + 可选坐标 | $L$ 个残基 | 把蛋白拆成可处理的符号 | 多模态统一 | token 序列 |
| 1 embedding | 每条 track 查表，得到 $d$ 维向量 | $L\times6144$ 每条 | 把离散 token 变成连续表示 | 可微、可相加 | 7 个 $L\times6144$ |
| 2 融合 | 7 条 track 的 embedding **相加**；坐标不 embedding，走 geometric attention | $L\times6144$ | 把多模态压进一个共享 latent space | 让不同 track 在同一空间交互 | $L\times6144$ |
| 3 Block 1 | Pre-LN → MHSA → 残差；**Geometric Attention** → 残差；Pre-LN → SwiGLU → 残差 | $L\times6144$ | 第一层额外读主链坐标 | 结构坐标作为条件 | $L\times6144$ |
| 4 Block 2–216 | Pre-LN → MHSA → 残差；Pre-LN → SwiGLU → 残差 | $L\times6144$ | 逐层混合位置/特征 | 深度换能力 | $L\times6144$ |
| 5 heads | 每条 track 一个 regression head | $L\times c_{\text{track}}$ | 把 $h_i$ 投到该 track 的词表 | 每个 track 有自己的输出 | logits |
| 6 采样 | 对 masked 位置 softmax / sample | — | 生成 token | 生成式目标 | token |
| 7 解码 | structure token → VQ-VAE decoder；function → 3 层 decoder；sequence 直接解码 | 坐标 / 关键词 / 序列 | 把 token 变回蛋白 | 可读输出 | 蛋白 |

**关键细节**：

- **Transformer**：216 层，$d=6144$，48 头（每头 128 维），context 2048；Pre-LN、RoPE、SwiGLU、无 bias。98B 模型 216 层，7B 是 96 层/2560 维/20 头，1.4B 是 48 层/1536 维/24 头。
- **Geometric Attention 只在第一层**：它直接读主链坐标，在每个残基的局部坐标系里算几何关系，再变换到全局；坐标不作为 token embedding 进入后续层。这样模型可以“看着骨架”生成。
- **输出不是坐标，是 token logits**：每个残基位置 $i$ 的最终表示 $h_i$ 是一个融合了 7 条 track 的向量；每个 track 的 head 把 $h_i$ 投到该 track 的词表，得到 logits。**预测来自 $h_i$，不是来自某个单独的“结构模块”**。

### 2.3 生成目标：任意顺序的 masked decoding

训练目标是对所有 track 的 token 做 masked 预测：

$$\mathcal{L}=-\mathbb{E}_{x,m}\left[\frac{1}{|m|}\sum_{i\in m}\log p(x_i\mid x_{\setminus m})\right]$$

和 BERT 的固定 15% mask 不同：

- mask 比例 $|m|/L$ 从**噪声 schedule** 中采样，模型见过从“几乎全遮”到“几乎不遮”的各种情况；
- 因此它学到的不是“补一个固定比例的空”，而是**任意组合、任意顺序**的条件分布；
- 生成时从全遮/部分遮开始，每一步采样一部分 masked token，直到全部解开（Fig. 1A）。

**这就是“任意 prompt”的来源**：你可以只给序列、只给结构、只给功能关键词，或者给它们的任意组合；模型把没给的部分当 masked，迭代补全。

### 2.4 解码：token 怎么变回蛋白

- **Sequence**：直接查词表，得到氨基酸序列。
- **Structure tokens**：过一个 700M 参数的 VQ-VAE decoder，输出主链坐标；论文报告 CAMEO 重建 RMSD <0.5 Å。
- **Function keywords**：过一个 3 层 Transformer，反 LSH 量化，得到关键词集合。
- **SS8 / SASA**：直接按 token 查表/分箱。

**注意**：结构 token 的“预测”与“解码”是两件事。ESM3 输出的是 structure token 的 logits；真正变坐标的是 decoder。所以“ESM3 生成结构”严格说是“ESM3 生成 structure tokens，再由 decoder 还原”。

### 2.5 规模与训练

| 模型 | 层数 | $d_{\text{model}}$ | 头数（每头维度） | context | 训练 token | FLOPs |
|---|---:|---:|---:|---:|---:|---:|
| 1.4B | 48 | 1536 | 24（64） | 2048 | ~320B | $2.7\times10^{21}$ |
| 7.7B | 96 | 2560 | 20（128） | 2048 | ~550B | $2.47\times10^{22}$ |
| **98.5B** | **216** | **6144** | **48（128）** | **2048** | **~1.8T** | **$1.07\times10^{24}$** |

- 训练数据：2.78B 天然蛋白；加上预测结构/逆折叠合成序列后，3.15B 序列、236M 结构、539M 功能注释，总计 **771B unique tokens**。
- 98B 模型用 216 层，而不是“更宽”：论文说 depth 的收益大于 width。
- 单序列结构预测：ESM3 98B 在 CAMEO 上 LDDT **0.895**，超过 ESMFold 的 0.865（Table S8）。
- 无条件生成：pLDDT **0.84**、pTM **0.52**；序列 pairwise identity 0.155、结构 pairwise TM 0.48——多样且像天然蛋白（Fig. 1E）。

---

## 3. 实验：从 prompt 到 esmGFP

### 3.1 Prompt following：能不能按提示生成

![[figs_esm3/fig1_architecture.png]]

> **承担什么**：给出 ESM3 的生成流程、架构、结构 tokenization、scaling 和无条件生成的全景。
> **先看这里**：A 的迭代采样；B 的多 track 架构；C 的结构 tokenization；D 的 scaling；E 的无条件生成分布。
> **想让你相信**：一个模型可以同时处理三种模态，并且 scaling 带来持续收益。
> **没画**：每个 track 的具体词表；decoder 细节；prompt following 的定量指标（在正文/补充图）。

| 面板 | 画的是什么 | 轴 / 图例 | 能读出的数 | 读不出来 | 支撑的论点 |
|---|---|---|---|---|---|
| A | 从全遮到全解，迭代生成 alpha/beta hydrolase | t=0 → T | 每一步解一部分 mask | 采样顺序策略 | 生成是迭代解码 |
| B | 序列/结构/功能三条 track 输入/输出，Transformer blocks + geometric attention | 无坐标轴 | 多 track 融合；第一层有几何注意力 | 每层维度 | 多模态统一架构 |
| C | 结构 tokenization：局部原子环境 → token → decode | 无坐标轴 | 一个残基一个 structure token | codebook 大小（正文 4096） | 结构可离散化 |
| D | test NLL vs training FLOPs，按 conditioning track 分 | x=FLOPs，y=NLL | 规模越大越好；不同 track 条件都改善 | 具体每 track 的斜率 | scaling 有效 |
| E | 98B 无条件生成，UMAP + 与 UniProt 对比 | 二维嵌入；颜色=identity | 生成覆盖天然分布 | 每个点的具体序列 | 无条件生成多样 |

**Prompt following 的定量指标**（正文与补充图）：

- **cRMSD**：给定骨架坐标，生成结构与 prompt 坐标的 RMSD；
- **SS3 accuracy**：给定二级结构，生成结构与 prompt 的 3 类 SS 一致率；
- **SASA Spearman ρ**：给定 SASA，生成结构与 prompt 的相关；
- **keyword recovery**：给定功能关键词，生成序列被 InterProScan 找回的比例；
- **pTM**：生成结构的置信度。

结果：7B 模型已在各 track 上做到 pTM > 0.8；对齐（preference tuning）后，大模型对最难 prompt 的提升更大。**注意**：这些“一致性”大多由 ESMFold 评估，而 ESMFold 与 ESM3 同源，存在“自己评自己”的风险。

### 3.2 esmGFP：从 prompt 到湿实验

![[figs_esm3/fig4_esmgfp.png]]

> **承担什么**：证明 ESM3 不只是“会生成看起来像蛋白的序列”，而是能生成一个在湿实验里真的发荧光的蛋白。
> **先看这里**：B 的两块 96 孔板（第一轮 88 个设计，第二轮 96 个）；C 的亮度；D 的光谱；H 的进化距离估计。
> **想让你相信**：esmGFP 在序列上远离已知 FP（58% identity），但在功能上仍是 GFP。
> **没画**：成功率（多少设计失败）；晶体结构；体内功能；独立复现。

| 面板 | 画的是什么 | 能读出的数 | 读不出来 | 支撑的论点 |
|---|---|---|---|---|
| A | prompt：6 个 chromophore 残基 + 1QY3 的 58–71 骨架 | 229 aa | 为什么选这些残基 | 条件生成 |
| B | 两轮 96 孔板：荧光照片 + 定量 | 第一轮 88 个；B8 57% identity；第二轮 C10 58% | 失败率；亮度分布 | 湿实验验证 |
| C | 亮度（0/2/7 天） | esmGFP 2 天后接近天然 GFP | 误差；重复数 | 功能可比 |
| D | 激发/发射光谱 | 496/512 nm；FWHM 39 vs 56 nm | 量子产率 | 光谱像 GFP |
| E | 预测结构 + 与最近蛋白的差异 | 96 个突变，22 个在内部 | 实验结构 | 序列远但结构仍是桶 |
| F/G/H | 序列 identity 分布、系统发生、时间估计 | 58%；估计 554 MY（298–830） | 估计模型的不确定性 | “500M 年”是估计 |

**生成过程（chain of thought）**：

1. 用 **7B 预训练 ESM3**（不是 98B）作为 base；
2. prompt：chromophore 关键残基 **Thr62、Thr65、Tyr66、Gly67、Arg96、Glu222** 的序列/结构 + **1QY3 的 58–71 骨架**；
3. 先让模型生成 **structure tokens**（骨架）；过滤“活性位点配位好、但整体骨架与 1QY3 不同”的；
4. 把生成的结构加回 prompt，生成 **sequence**；
5. 交替优化 sequence/structure（iterative joint optimization），丢掉失去活性位点配位的链；
6. 从中间/最终点抽 **数万个**候选，按与已知 FP 的 identity 分桶、排序；
7. 第一轮合成 **88** 个：B8 是 57% identity、36% 到 1QY3、亮度比天然 GFP 低 50 倍、成熟要一周；
8. 从 B8 继续 chain of thought，第二轮 **96** 个：C10 是 **esmGFP**，58% identity 到 tagRFP，96 个突变（22 个在内部），53% 到最近的野生型 eqFP578（107 个位置）。

**湿实验**：

- 在大肠杆菌裂解液中测荧光；阳性对照是已知 GFP，阴性对照是无 GFP/无细菌；
- esmGFP 成熟比天然 GFP 慢，但 **2 天后亮度进入天然 GFP 的范围**；
- 把 Thr65/Tyr66 突变成 Gly，荧光消失——说明荧光来自预期的 chromophore；
- 激发峰 496 nm（EGFP 489 nm），发射峰 512 nm（两者相同）；激发 FWHM 39 nm vs EGFP 56 nm。

**“500 万/亿年”怎么来的**：不是测出来的，是用 6 个 anthozoan GFP 的“序列 identity vs 物种分化时间”做校准，估 esmGFP 到最近已知蛋白的进化距离。论文给的点估计约 **554 MY**，区间 **298–830 MY**；所以“over 500 million years”是一个**基于系统发生的估计**，不是实验测量。

---

## 4. 承重判定：拆掉哪个会塌

| 设计 | 判定 | 证据 | 白话：拔掉会怎样 |
|---|---|---|---|
| **多模态 tokenization** | **承重** | 没有 structure/function token，就无法用这些 track 提示 | 退化成序列 LM，不能“给骨架/功能”生成 |
| **All-to-all masked 生成目标** | **承重** | 噪声 schedule + 任意顺序采样 | 只能补固定比例的空，不能任意组合 prompt |
| **98B 规模** | **承重（对表示/难 prompt）** | 1.4B→7B→98B，test NLL 持续下降；98B 单序列 LDDT 0.895 | 小模型能生成，但难 prompt/表示更弱 |
| **Geometric attention** | 贡献（对坐标条件） | 第一层读主链坐标 | 拔掉仍能用 structure token，但不能直接“看着骨架” |
| **结构 VQ-VAE + decoder** | **承重（对结构）** | codebook 4096；CAMEO <0.5 Å | 没有它，structure token 变不回坐标 |
| **Chain-of-thought** | 贡献（对 esmGFP） | 结构→序列→联合优化 | 拔掉仍能生成，但 GFP 的成功率/亮度可能下降 |
| **Alignment / preference tuning** | 贡献 | 正文报告：对齐后难 prompt 提升 | 拔掉基础模型仍可用，但可控性下降 |
| **湿实验** | **承重（对“功能”主张）** | 88+96 个设计，荧光/光谱/敲除 | 拔掉就只是“计算设计”，不能声称功能 |

**一句话**：撑住 ESM3 的是“**多模态 tokenization + all-to-all masked 生成 + 规模**”；structure decoder 是结构模态的地基，chain-of-thought 和 alignment 是让 esmGFP 成功的工程手段，不是模型本体。

---

## 5. 公式与指标：两个可手算的量

### 5.1 Masked 生成损失

$$\mathcal{L}=-\mathbb{E}_{x,m}\left[\frac{1}{|m|}\sum_{i\in m}\log p_\theta(x_i\mid x_{\setminus m})\right]$$

$m$ 是随机 mask，比例由噪声 schedule 采样；$x_i$ 可以是序列 token、structure token、function token……每个 track 有自己的词表和 head。

### 5.2 cRMSD

给定 prompt 的主链坐标 $X^{\text{prompt}}$ 和生成结构的对应坐标 $X^{\text{gen}}$：

$$\text{cRMSD}=\sqrt{\frac{1}{N}\sum_{i=1}^{N}\left\|X_i^{\text{prompt}}-X_i^{\text{gen}}\right\|^2}$$

**手算**：3 个原子，偏差 1 Å、1 Å、1 Å → cRMSD = 1 Å。论文用 cRMSD 衡量“生成结构是否遵守骨架 prompt”。

### 5.3 其它指标

- **SS3 accuracy**：3 类二级结构一致率；
- **SASA Spearman ρ**：SASA prompt 与生成结构的相关；
- **keyword recovery**：生成序列被 InterProScan 找回的 prompt 关键词比例；
- **pTM / pLDDT**：结构置信度（由 ESMFold 预测）。

---

## 6. 证据边界

### 站得住的

1. **多模态 tokenization 是可行的**：序列/结构/功能都能变成 token，且结构 token 重建 <0.5 Å RMSD（CAMEO）。
2. **一个模型可以按不同 track 的 prompt 生成**：7B 已在各 track 上 pTM > 0.8；98B 更好。
3. **scaling 有效**：1.4B→7B→98B，test NLL 持续下降；98B 单序列结构 LDDT 0.895，超过 ESMFold 0.865。
4. **esmGFP 是真的发荧光**：88+96 个设计，B8→C10；亮度、光谱、敲除实验都支持“这是 GFP”。
5. **序列上确实远**：58% identity 到最近已知 FP，96 个突变，22 个在内部；不是“改几个点”。

### 没建立 / 被夸大的

1. **只有一个蛋白**：esmGFP 是一个成功案例；论文没有报告“多少设计里有多少个发荧光”的成功率，不能外推成“通用设计器”。
2. **没有实验结构**：esmGFP 的结构是预测的；没有晶体/冷冻电镜验证 96 个突变后的真实折叠。
3. **没有体内功能**：荧光是在大肠杆菌裂解液里测的；没有 in vivo 折叠/毒性/稳定性。
4. **“500M 年”是估计**：用 6 个 anthozoan GFP 校准的 identity-time 关系，点估计 554 MY、区间 298–830；不是直接测量，依赖系统发生模型。
5. **base 是 7B，不是 98B**：esmGFP 用的是 7B 预训练模型；98B 的 scaling 结论是另一组实验。不要把“98B 的能力”直接归给 esmGFP。
6. **评估有同源偏差**：prompt following 的结构一致性多用 ESMFold 评，而 ESMFold 与 ESM3 同源；“自己评自己”可能偏乐观。
7. **功能 token 是关键词，不是定量功能**：keyword recovery 用 InterProScan，不等于“真的具备该功能”。
8. **预印本 vs Science**：这份 PDF 是 2024-07 预印本，正式版可能改了数字/措辞；引用以正式版为准。
9. **算力不可复现**：1.07×10²⁴ FLOPs、98B 参数；大多数实验室无法重训，只能用小模型/API。

**一句话**：它证明了“**多模态 tokenization + masked 生成可以设计出远离天然序列的功能蛋白**”；它没有证明“这是一个通用、可规模化、成功率高的设计器”，也没有证明“500M 年”是实测。

---

## 7. 读完带走的五句话

1. **ESM3 的核心不是 Transformer，而是“把结构/功能也变成 token”**：结构 VQ-VAE、功能 LSH、序列词表，三条路都通向同一个 masked 生成目标。
2. **生成是迭代解码，不是一次前向**：从部分遮住的状态开始，任意顺序采样缺失 token；这是“任意 prompt”的来源。
3. **esmGFP 是 proof of concept，不是产品**：一个 229 aa 的蛋白、两轮 96 孔板、一个湿实验；成功率、体内功能、实验结构都还没建立。
4. **“500M 年”是进化距离的估计**：用少量天然 GFP 校准 identity-time 关系，点估计 554 MY；它是一个有说服力的比喻，不是测量。
5. **ESM3 把 ESM 系列从“读”推到“写”**：ESM-1 证明表示里有结构，ESM-2/ESMFold 把表示读成 3D，ESM3 直接用多模态 prompt 写新蛋白。

## 还开着的问题

- **成功率是多少？** 数万个候选里，多少个设计真的折叠/发荧光？论文没有给分母。
- **能不能生成非 GFP 的功能？** 目前只展示了一个荧光蛋白；酶、结合蛋白、多聚体呢？
- **实验结构呢？** 96 个突变后的真实折叠，需要晶体/冷冻电镜。
- **in vivo 呢？** 裂解液里的荧光不等于细胞内的稳定性/毒性。
- **“500M 年”有多稳？** 换一套物种/校准，区间会变；这是一个模型依赖的估计。
- **7B 与 98B 的差距有多大？** esmGFP 用 7B；98B 的生成能力是否显著更好，需要同任务对比。

---

## 附：图表索引

| 文件 | 原文位置 | 内容 | 本文解码处 |
|---|---|---|---|
| `figs_esm3/fig1_architecture.png` | Fig. 1（第 3 页） | 迭代采样、架构、结构 tokenization、scaling、无条件生成 | §2、§3.1 |
| `figs_esm3/fig4_esmgfp.png` | Fig. 4（第 8 页） | esmGFP 的生成、湿实验、光谱、进化距离 | §3.2 |

## 附：术语速查（忘了再查）

> 不是要求先读的表，只是索引。正文里每个词第一次出现时都有解释。

| 术语 | 一句话 | 解释位置 |
|---|---|---|
| track | 一条模态的 token 序列（序列/结构/功能/SS8/SASA…） | §2.1 |
| structure token | VQ-VAE 把局部原子环境压成的离散码 | §2.1 |
| VQ-VAE | 把连续结构编码到 codebook 的离散自编码器 | §2.1、§2.4 |
| geometric attention | 直接读主链坐标、在局部坐标系算几何的注意力 | §2.2 |
| masked 生成 | 遮住任意比例/组合的 token，让模型补 | §2.3 |
| chain of thought | 先结构、再序列、再联合优化的多步生成 | §3.2 |
| cRMSD | 生成结构与 prompt 骨架的 RMSD | §5.2 |
| pTM / pLDDT | 结构置信度 | §3.1 |
