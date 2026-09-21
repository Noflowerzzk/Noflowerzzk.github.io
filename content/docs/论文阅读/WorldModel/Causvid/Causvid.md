文章：From Slow Bidirectional to Fast Autoregressive Video Diffusion Models [![arXiv](https://img.shields.io/badge/arXiv-2412.07772-b31b1b.svg)](https://arxiv.org/pdf/2412.07772)

Causal Vid: 用作快速和交互性的因果性视频生成的模型

这边主要看方法

### 相关工作

**自回归 (Autoregressive) 视频生成** 这里提到自回归的基于扩散模型的视频生成，大概就是用前一部分（可能是固定窗口）自身的去噪结果（可能是 latent）去生成下一帧，而不是基于全部视频帧（T 帧）去去噪，这样能大大降低模型计算压力

同时自回归的实现形式可以实现变长度的视频生成，而不是一般 diffusion 固定视频长度

**Diffusion Distillation**

训练一个少不是 student model，让它去模仿原长步数的 teacher model 的行为，




#### 问题分析

Causvid 复现

（其实上次就没完整复现出来，只是跑通了代码和做了一个很小规模的测试，现在在跑复现的训练，还没跑完

SV4D2.0

1. 训练和推理的去噪起点不同，训练时并没有从接近纯噪声的步上开始 （刚刚实验还是不太行，全是噪声） -> 先从低噪声去噪的开始训练，再慢慢增加噪声步数训练（例如一开始64 -> 0，效果好之后再 250 -> 64 -> 0，最后到 999 -> ... -> 0）
2. student 的去噪步数不够，不能实现 sv4d2.0 的流式复现 （刚刚实验加了一些，依旧噪声） -> 再加一些
3. 学生模型容量不够（？ -> 直接在单 case 上训练 student 模型，看看能不能过拟合 如果不能就是参数量不够

关于 LagerNVS





Todo

- Causvid 复现还在进行训练，之前训练的是 wan_bidirectional_dmd

- cover 室内（转一周）不同插值密度去测分 -> multicam 的数据集在哪里呢？
- 动态相机 frame 1 - frame 2 -frame 3，用 frame 1 + frame 3 做 input，预测 frame 2，测分（是这样吗？）或者取用更大时间间隔的帧去重建











## 加权“信息量”指标

固定 ctx 变幻 target 加权指标变化

视角差 - 时间差 

拼一个视频看看输入输出


FSM 构造 target 输入时，每个像素包含：

$$
x_{\text{target-pixel}}
=
[
r_o,\ r_d,\ r_o\times r_d,\ t
]
$$

其中：

- ray 信息：ray_o、ray_d、o_cross_d，共 9 维
- time 信息：1 维
- target RGB：设为 0

经过 8×8 patchify 后，一个 target patch 为：

$$
x_{\text{target-patch}}
=
[
x_{\text{ray}}\in\mathbb{R}^{576},
\quad
x_{\text{RGB}}=0\in\mathbb{R}^{192},
\quad
x_{\text{time}}\in\mathbb{R}^{64}
]
$$

实际维度是按每个像素的 [9 ray, 3 RGB, 1 time] 交错排列。

随后通过 input_linear：

$$
z_{\text{target}}
=
W_{\text{ray}}x_{\text{ray}}
+
W_{\text{time}}x_{\text{time}}
$$

所以正常 target token 中，ray 和 time 已经被投影并相加到同一个 hidden token 中。

“只保留 ray 输入贡献”指的是构造：

$$
z_{\text{ray}}
=
W_{\text{ray}}x_{\text{ray}}
+
W_{\text{time}}0
+
W_{\text{RGB}}0
$$

再使用 $z_{\text{ray}}$ 计算 target-context patch 相似度。

“只保留 time 输入贡献”则构造：

$$
z_{\text{time}}
=
W_{\text{ray}}0
+
W_{\text{time}}x_{\text{time}}
+
W_{\text{RGB}}0
$$

再计算相似度。

因此它们表示的是：

> input_linear 输出中分别由 ray 输入和 time 输入产生的线性贡献。

这不是模型真实 forward 中独立存在的 ray token 或 time token。正常 forward 使用的是：

$$
z_{\text{total}}
=
z_{\text{ray}}+z_{\text{time}}
$$

另外，当前 time-only 热图完全均匀，并不代表 time 没有作用。因为每个 patch 内 time 值相同，经过 cosine normalization 后，时间数值大小基本被消除，导致该相似度定义无法有效区分时间。


每张图被划分为：

$$
32\times32=1024
$$

个 patch，并按行优先顺序排列：

$$
\operatorname{token}(r,c)=32r+c
$$

因此一维 token index 每增加 32，就从当前 patch 行移动到下一行的相同列：

$$
\operatorname{token}(r+1,c)-\operatorname{token}(r,c)=32
$$

### 竖向周期纹理

横轴是 context key token。

如果某个 target patch 更偏好 context 中相同或相近的 patch 列 $c$，高相似度 key 会出现在：

$$
k=32r+c
$$

也就是每隔 32 个 key token重复一次，于是形成竖向细条纹。

这主要来自 ray 的空间结构：

- 同一图像列中的 patch ray 方向相近
- 相邻 patch 行改变 ray 的垂直方向，但保留相似水平分量
- 投影后的 ray 特征因此出现周期相似性

### 横向周期纹理

纵轴是 target query token。

相隔 32 的 query token：

$$
q,\ q+32,\ q+64,\ldots
$$

对应 target 图像中相同 patch 列、不同 patch 行。

这些 query 的 ray 特征变化具有规律，因此它们对 context key 的相似度分布也周期性重复，形成横向纹理。

### 块状结构

图中还能看到大约每 32×32 token 范围重复的块状结构，这是因为：

- 每连续 32 个 token 对应图像中的一整行 patch
- target 的 32 行与 context 的 32 行相互匹配
- 展平后二维空间关系表现为周期性网格

可以将热图理解为原始四维关系：

$$
A[r_q,c_q,r_k,c_k]
$$

被展平成：

$$
A[32r_q+c_q,\ 32r_k+c_k]
$$

所以二维图像网格天然会在热图上留下以 32 为周期的纹理。

由于 ray embedding 是逐像素计算，并且同 pose context 占据绝大多数热度，这些规则纹理尤其明显。它反映的是 target/context patch 的空间和 ray 几何对应关系，不是时
间周期。


$$
\sqrt[n]{n} \leq \dfrac{\sqrt{n} + \sqrt{n} + \underbrace{1 + 1 + \ldots + 1}_{n - 2 \text{个} 1}}{n}
$$