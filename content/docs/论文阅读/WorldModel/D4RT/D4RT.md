

## Tracking 和 Flow

**Flow** 一般要求某个点（二维为例）$(u_t, v_t)$ 经过时间单位后变成 $(u_{t + 1}, v_{t + 1})$ 的位置，回答“当前像素/点在下一帧会去哪里”，更倾向于速度的描述
**Tracking** 则要求某个指定点在长时段 $\{t_1, \ldots, t_n\}$ 的时间中每个时间点的位置，在 2D 中也会引入 `visibility` 的参数描述视频中该点的可见性

### Dense 3D Tracking

**DELTA: Dense Efficient Long-range 3D Tracking for Any Video**

[![arXiv](https://img.shields.io/badge/arXiv-2410.24211-b31b1b.svg)](https://arxiv.org/pdf/2410.24211)

该工作将每个 3D 像素都做 Tracking，且能够长序列追踪。

特点是做了 **Global + Local Attention**，具体而言，Global attention 用于在锚点轨迹（anchor tracks）间做 attention，Local attention 用于在局部空间邻域内，降低复杂度的同时恢复刚体内的运动关系。


!!! remarks ""
    不难发现，只要能做到每个点的全时间 tracking，其结果等价于 4D reconstruction.

## D4RT

**Efficiently Reconstructing Dynamic Scenes One D4RT at a Time**

[![arXiv](https://img.shields.io/badge/arXiv-2512.08924-b31b1b.svg)](https://arxiv.org/pdf/2512.08924) (CVPR2026)

**统一表示（模型）+ 查询式解码** 的工作，它把 Depth、Optical/Scene Flow、Point Tracking、Camera Pose 和 3D Reconstruction 结合起来，通过不同的 query 输入即可解决不同的问题。

D4RT 的 query 形式:

$$
q = (u, v, t_\mathrm{src}, t_\mathrm{tgt}, t_\mathrm{cam})
$$

表示在时间帧 $t_\mathrm{src}$ 中的点 $(u, v)$，想知道在相机坐标轨迹运行到 $t_\mathrm{cam}$，场景变化到 $t_\mathrm{tgt}$ 时的目标点坐标请求。

