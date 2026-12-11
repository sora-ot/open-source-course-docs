---
title: "63 · PPO、GRPO 与 GiGPO：逐 Token 训练示例"
description: "minimind · PPO 采样与训练 · 课程讲义"
project: "minimind"
sourcePath: "PPO_GRPO_GiGPO逐Token训练示例.md"
originalUrl: "/resources/minimind/%E8%AE%B2%E4%B9%89/PPO%20%E9%87%87%E6%A0%B7%E4%B8%8E%E8%AE%AD%E7%BB%83/PPO_GRPO_GiGPO%E9%80%90Token%E8%AE%AD%E7%BB%83%E7%A4%BA%E4%BE%8B.md"
outline: [2, 3]
downloadLabel: "下载原始 Markdown"
---

# 63 · PPO、GRPO 与 GiGPO：逐 Token 训练示例

<a id="origin-3"></a>
## 1. 统一的训练场景

假设同一个任务采样了三条轨迹，每条轨迹包含四个 Token，并且为了简化说明，假设每个 Token 就是一个 Step。

| 轨迹 | Token 1 | Token 2 | Token 3 | Token 4 | 最终奖励 |
|---|---|---|---|---|---:|
| 轨迹 1 | A | B | C | D | 1 |
| 轨迹 2 | E | F | G | H | 0 |
| 轨迹 3 | I | J | K | L | 2 |

Batch Size = 3，序列长度 = 4，共 12 个生成 Token。假设没有 Padding，忽略 KL 惩罚，并且整个 Batch 只进行一次参数更新。

**核心问题：究竟是每个 Token 分别训练，还是将所有 Token 的 Loss 汇总后统一训练？**

**答案是：逐 Token 计算 Loss，再聚合成一个标量 Loss，统一反向传播。**

<a id="origin-19"></a>
## 2. 三种算法共享的 Actor Loss

定义第 $i$ 条轨迹的第 $t$ 个 Token 的新旧策略概率比：

$$
\rho_{it}(\theta)=
\frac{\pi_\theta(a_{it}\mid s_{it})}
{\pi_{\theta_{\mathrm{old}}}(a_{it}\mid s_{it})}
$$

该 Token 的 Clipped Policy Loss 为：

$$
L_{it}=-\min\left(
\rho_{it}A_{it},
\operatorname{clip}(\rho_{it},1-\epsilon,1+\epsilon)A_{it}
\right)
$$

整个 Batch 的 Actor Loss 为：

$$
L_{\mathrm{actor}} = \frac{1}{12}
\sum_{i=1}^{3}\sum_{t=1}^{4} L_{it}
$$

| 公式部分 | 对应含义 | 三种算法的区别 |
|---|---|---|
| $\rho_{it}$ | 当前策略和旧策略生成该 Token 的概率比 | 基本相同 |
| $A_{it}$ | 当前 Token 对应的优势值（Advantage） | **核心区别** |
| $\operatorname{clip}$ | 限制策略更新幅度 | 基本相同 |
| $\sum_{i,t}$ | 汇总所有有效 Token 的 Loss | 本例统一取平均 |

> 这里只比较三者的 Actor 策略损失。实际实现还可能包含 KL 惩罚、熵正则化等；PPO 还需要额外训练 Critic。不同实现也可能采用不同的 Loss 聚合权重。

<a id="origin-54"></a>
## 3. 三种算法如何生成 Advantage 矩阵？

<a id="origin-56"></a>
### 3.1 GRPO：整条轨迹共享一个 Advantage

先计算组内奖励的均值和总体标准差：

$$
\mu_R=1,\qquad \sigma_R=\sqrt{\frac{2}{3}}
$$

对每条轨迹计算优势值：

$$
A_i=\frac{R_i-\mu_R}{\sigma_R+\varepsilon}
$$

然后将该轨迹的优势值广播给每一个生成 Token，即 $A_{it}=A_i$。

$$
A^{\mathrm{GRPO}}=
\begin{bmatrix}
0&0&0&0\\
-1.2247&-1.2247&-1.2247&-1.2247\\
1.2247&1.2247&1.2247&1.2247
\end{bmatrix}
$$

| 轨迹 | Token 1 | Token 2 | Token 3 | Token 4 |
|---|---:|---:|---:|---:|
| 1 | 0 | 0 | 0 | 0 |
| 2 | -1.2247 | -1.2247 | -1.2247 | -1.2247 |
| 3 | +1.2247 | +1.2247 | +1.2247 | +1.2247 |

**同一条轨迹上的所有 Token 使用相同的 Advantage，但每个 Token 的概率比仍然分别计算。**

<a id="origin-89"></a>
### 3.2 GiGPO：轨迹级优势 + 步骤级优势

GiGPO 首先计算整条轨迹的相对优势 $A_E(\tau_i)$，然后按照相同环境状态（Anchor State）对动作进行分组，比较各动作的折扣累计回报：

$$
G_{it}=\sum_{k=t}^{T_i}\gamma^{k-t}r_{ik}
$$

$$
A_S(a_{it}) =
\frac{G_{it}-\mu_{s_{it}}}{\sigma_{s_{it}}+\varepsilon}
$$

其中，均值和标准差在相同环境状态构成的小组内计算。GiGPO 也可以采用仅减均值的归一化方式。

最后：

$$
A_{it}^{\mathrm{GiGPO}} =
A_E(\tau_i)+\omega A_S(a_{it})
$$

在本例中，每个 Token 就是一个 Step，因此得到的矩阵可能具有如下形式（数值仅用于说明分配方式，而非由本例最终奖励直接计算所得）：

$$
A^{\mathrm{GiGPO}}=
\begin{bmatrix}
0.8&0.3&-0.5&1.2\\
-0.8&0.2&-1.3&-0.9\\
0.4&0.6&0.9&1.3
\end{bmatrix}
$$

| 轨迹 | Token 1 | Token 2 | Token 3 | Token 4 |
|---|---:|---:|---:|---:|
| 1 | +0.8 | +0.3 | -0.5 | +1.2 |
| 2 | -0.8 | +0.2 | -1.3 | -0.9 |
| 3 | +0.4 | +0.6 | +0.9 | +1.3 |

**不同 Step 可以使用不同的 Advantage。** 在真实的多步 Agent 中，一个 Step 可能包含多个 Token；通常将该 Step 的 Advantage 分配给它生成的所有有效 Token。

注意：GiGPO 不要求每一步都有独立的非零即时奖励。它可以根据最终奖励计算每一步的折扣累计回报，再进行步骤级比较。

<a id="origin-132"></a>
### 3.3 PPO：Critic + GAE

Critic 对每个状态给出价值估计 $V(s_{it})$。

先计算 TD Error：

$$
\delta_{it}=r_{it}+\gamma V(s_{i,t+1})-V(s_{it})
$$

终止状态的后续价值设为 0。再通过 GAE 计算每个 Token 的 Advantage：

$$
A_{it}^{\mathrm{PPO}}=
\sum_{k=t}^{T_i}(\gamma\lambda)^{k-t}\delta_{ik}
$$

可能得到如下矩阵（示意值）：

$$
A^{\mathrm{PPO}}=
\begin{bmatrix}
0.7&0.5&-0.2&0.9\\
-0.3&-0.6&0.2&-0.8\\
0.5&0.8&1.1&1.4
\end{bmatrix}
$$

| 轨迹 | Token 1 | Token 2 | Token 3 | Token 4 |
|---|---:|---:|---:|---:|
| 1 | +0.7 | +0.5 | -0.2 | +0.9 |
| 2 | -0.3 | -0.6 | +0.2 | -0.8 |
| 3 | +0.5 | +0.8 | +1.1 | +1.4 |

**即使只有最后一个 Token 获得外部奖励，前面的 Token 也可以通过 GAE 获得各自的 Advantage。**

<a id="origin-168"></a>
## 4. 共享的训练流程图

```mermaid
flowchart TD
    G["GRPO：组内奖励归一化"] --> A["Advantage 矩阵 [3, 4]"]
    H["GiGPO：轨迹级 + 步骤级分组"] --> A
    P["PPO：Critic + GAE"] --> A
    A --> L["逐 Token 计算 Clipped Loss"]
    R["新旧策略概率比 [3, 4]"] --> L
    L --> M["Loss 矩阵 [3, 4]"]
    M --> S["12 个 Loss 取平均"]
    S --> B["标量 Loss"]
    B --> U["Backward + Optimizer Step"]
```

三种算法的主要区别集中在 Advantage 矩阵的生成方式。得到这个矩阵后，Actor 的计算流程基本相同。

<a id="origin-185"></a>
## 5. 以 GRPO 为例：实际计算 12 个 Token 的 Loss

假设新旧策略概率比为：

$$
\rho=
\begin{bmatrix}
1.1&0.9&1.0&1.2\\
0.8&1.1&1.2&0.9\\
1.2&1.0&0.9&1.1
\end{bmatrix}
$$

设 $\epsilon=0.2$。将每个位置的概率比与对应的 Advantage 代入 Clipped Loss 公式，得到：

$$
L=
\begin{bmatrix}
0&0&0&0\\
0.9798&1.3472&1.4697&1.1023\\
-1.4697&-1.2247&-1.1023&-1.3472
\end{bmatrix}
$$

对 12 个 Token Loss 取平均：

$$
L_{\mathrm{total}}=\frac{1}{12}\sum_{i,t}L_{it}
\approx -0.0204
$$

反向传播时：

$$
\nabla_\theta L_{\mathrm{total}}
=\frac{1}{12}\sum_{i,t}\nabla_\theta L_{it}
$$

虽然只调用一次 `loss.backward()`，但全部有效 Token 的梯度贡献都会被汇总。个别 Token 可能因为 Advantage 为零或 Clip 截断而没有策略梯度。

> 概率比矩阵是用于手算的示例。真正训练时必须通过当前模型的前向传播计算概率，保留其梯度计算图，不能直接使用不依赖模型参数的常量矩阵进行训练。

<a id="origin-227"></a>
## 6. PyTorch 核心代码

下面假设 `new_log_probs` 是当前模型前向传播得到的、可求导的 Token log probability，`old_log_probs` 是采样时保存的旧策略 Token log probability。

```python
import torch

# 第 1 步：计算轨迹级 Advantage
rewards = torch.tensor([1.0, 0.0, 2.0],
                       device=new_log_probs.device)

advantages = (
    (rewards - rewards.mean())
    / (rewards.std(unbiased=False) + 1e-8)
)  # [3]

# 第 2 步：广播到每个 Token
advantages = advantages[:, None].expand(-1, 4)  # [3, 4]

# 第 3 步：计算新旧策略概率比
ratio = torch.exp(
    new_log_probs - old_log_probs.detach()
)  # [3, 4]

# 第 4 步：逐 Token 计算 Clipped Loss
epsilon = 0.2
surr1 = ratio * advantages
surr2 = ratio.clamp(1 - epsilon, 1 + epsilon) * advantages
loss_matrix = -torch.minimum(surr1, surr2)  # [3, 4]

# 第 5 步：聚合全部有效 Token 的 Loss
loss = loss_matrix.mean()  # 标量

# 第 6 步：统一更新模型
optimizer.zero_grad()
loss.backward()
optimizer.step()
```

如果换成 GiGPO 或 PPO，主要替换的是第 1、2 步（计算 Advantage 矩阵）的逻辑：

```python
# 不同算法计算 Advantage 的方式
if algorithm == "GRPO":
    advantages = compute_grpo_adv(...)  # 轨迹级归一化并广播
elif algorithm == "GiGPO":
    advantages = compute_gigpo_adv(...)  # 两级分组
elif algorithm == "PPO":
    advantages = compute_gae_adv(...)  # Critic + GAE

advantages = advantages.detach()  # Actor 更新时视为固定目标

# 共享的 Actor 训练过程
ratio = torch.exp(new_log_probs - old_log_probs.detach())
surr1 = ratio * advantages
surr2 = ratio.clamp(0.8, 1.2) * advantages
loss_matrix = -torch.minimum(surr1, surr2)
loss = loss_matrix.mean()

optimizer.zero_grad()
loss.backward()
optimizer.step()
```

实际使用 Padding、Prompt 或工具返回内容时，应通过 Mask 只聚合有效的、由策略生成的 Token。实际训练也可以将 Batch 划分为多个 Mini-Batch，并进行多个 PPO epoch，所以不必然每个 Rollout Batch 只更新一次。

<a id="origin-293"></a>
## 7. 核心对比

| 对比项 | GRPO（结果奖励版） | GiGPO | PPO（Token 级 GAE） |
|---|---|---|---|
| Advantage 计算依据 | 组内轨迹总奖励 | 轨迹级与相同状态的步骤级比较 | Critic + TD Error + GAE |
| Advantage 粒度 | 轨迹级 | Agent Step 级 | Token 级 |
| 同一条轨迹的 Advantage | 所有 Token 相同 | 不同步骤可不同 | 不同 Token 可不同 |
| 是否需要 Critic | 否 | 否 | 是 |
| Actor Loss 粒度 | Token | Token | Token |
| 本例反向传播次数 | 1 | 1 | 1（Actor） |

**总结：三种方法都逐 Token 计算 Actor Loss，再按照 Batch 聚合并进行反向传播；最核心的区别是如何计算公式中的 $A_{it}$。**

PPO 还要额外计算 Critic Loss 并训练价值模型。
