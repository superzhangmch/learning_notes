# score based 生成: Score =  ∇ₓ log p(x) 做生成

开宗明义. 所有奥秘都在 tweedie 公式. 
1. MSE 回归的最优解是条件期望。 所以强行训练 f(x_t) → x₀，学到的必然是 E[x₀ | x_t]。这是普通的监督学习，标签 x₀ 就在手上。
2. Tweedie 公式。 噪声是自己加的高斯噪声，所以 E[x₀ | x_t] 恰好等于"x_t 加上 σ² 倍的 score"。

下面正文

-----

score = ∇ₓ log p(x), 是**对数据 x 求导**得到的向量场，指向"更像真实数据"的方向。实际中真值算不出来，由训练好的网络估计（直接或间接输出）。采样时，每一步都靠它决定带噪图 x_t 往哪走。
- ∇, 但是并不代表某种train 过程. 只是代表的是方向.
  - score 不是训练 loss 的梯度。
- p(x)：数据分布的概率密度。score 说的在**某个概率分布下** x 怎么走——假设 x 是p的一个采样, 那么下一步怎么走?
  - 只要知道 p，score s(x) = ∇ₓ log p(x) 就是一个确定的函数; 甚至只知道未归一化的 p(x) = p̃(x)/Z, 也能精确算, 这是 score 最大的优点.
- 结果是一个和 x 同形状的向量，比如一张图对应一张"方向图"。
- 不需要知道归一化常数：log p = log p̃ − log Z，其中 Z 和 x 无关，求导后就消失了。这正是 score 好用的原因之一。

**能量视角**：令 E(x) = −log p(x)，图越不像真实数据，能量越高。那么 s(x) = -∇ₓ E(x)

可以把它理解成"以图像 x 为变量的某个 loss"的负梯度，也就是在图像空间里往低能量、高概率的地方下坡。Langevin 采样就是沿着 score 走，再加一点噪声。

只用 score 特性来做生成, 就是 score matching/ Langevin 采样的做法. 

### 概念来源

| 时间 | 谁 | 内容 |
|---|---|---|
| 1920s | Fisher | 统计学里的 score 是**参数 score** ∇_θ log p(x; θ)，用于最大似然和 Fisher 信息 |
| 1956 / 2011 | Robbins / Efron | Tweedie 公式：带噪观测的后验均值可以用 score 表示 |
| 2005 | Hyvärinen | Score matching：直接拟合**数据 score** ∇ₓ log p，绕开归一化常数 |
| 2011 | Vincent | 去噪 score matching：拟合 score 等价于做去噪 |
| 2019 | Song & Ermon | NCSN：在多个噪声级别上学 score，再用 Langevin 采样生成图像 |
| 2021 | Song et al. | Score SDE：把 DDPM 和 NCSN 统一成"学 score + 解 SDE/ODE" |

所以 score 这个词是统计学的固有概念。扩散模型用的是它的"数据版"（对 x 求导），而不是 Fisher 原来的"参数版"（对 θ 求导）。

### 网络怎么学会"输出" score：通过去噪来学 score

只要知道 p(甚至未归一化的 p̃(x)/Z)，score s(x) = ∇ₓ log p(x) 就是一个确定的函数，直接求导就行，没有任何需要学的东西。难点在于不知道 p, 真实 score 算不出来。手上只有样本集合，没有 p_data 的公式，所以才需要用设法去学一个近似, 训练网络去估计它。

关键是 **Tweedie 公式**：对 `xₜ  = α·x₀ + σ·ε`，有 `𝔼[x₀|xₜ] = (xₜ + σ² ∇ log pₜ(xₜ))/α = (xₜ + σ² score)/α` ⟹  `score = (α·E[x₀|xₜ] − xₜ) / σ²`, 去噪器学到的 E[x₀|xₜ](强行训练 f(x_t, t) → x₀; MSE loss)，代入公式就能得到 score。所以整条链是：
- 有原图 x₀（标签）→ MSE 训练去噪器 → 得到 E[x₀|xₜ] → Tweedie → score
- note: Tweedie 只有在 p(xₜ|x₀) 是正态分布的时候, 𝔼[x₀|xₜ] = (xₜ + σ² ∇ log pₜ(xₜ))/α 才严格成立. 而我们可以严格控制p(xₜ|x₀)是正态.

总结下要点:
- "强行 f(x_t) → x₀ 训出来的是 E[x₀|x_t]"：这一步靠的是 MSE 回归的性质，最优解就是条件期望。它对任何噪声都成立，和 Tweedie 无关。
- "E[x₀|x_t] 能精确换成 score"：这一步才是 Tweedie 的贡献，要求噪声是高斯的。

两步合起来，在噪声是高斯、网络容量足够、训练到最优的理论条件下，score = (α·f*(x_t) − x_t)/σ² 是精确的。

另外, 网络输出的可以是 ε、x₀ 或 v，三者都能换算成 score：

| 网络输出 | 换算成 score |
|---|---|
| ε̂（噪声） | s = −ε̂ / σ |
| x̂₀（干净图） | s = (α·x̂₀ − x_t) / σ² |
| v̂（FM 速度，线性路径） | 见下一节 |

### Score 在几个方法里的角色

| 方法 | score 怎么用 |
|---|---|
| 扩散 / FM 采样 | 每一步沿 score（或换算出的 v）挪 x_t |
| Langevin | x ← x + η·s(x) + √(2η)·噪声 |
| DMD | 生成器沿 s_real − s_fake 改图，两个 score 分别来自老师和 fake 网络；再乘 ∂G/∂θ 传给参数 |
| Drifting | 不显式用 score。但均值漂移向量 ∝ 核密度估计（KDE）的 score，所以 V ≈ s_data,KDE − s_gen,KDE，可以看成"现场估计的 score 差"。这是我的类比，不是论文原话 |

共同结构：**先在数据空间里得到"图该往哪走"（对 x 的梯度），再通过 ∂x/∂θ 翻译成参数更新。**

特别: diffusion / CM 的写法是 x_t = x₀ + t·z（α = 1，σ = t），此时 score = (x̂₀ − x_t) / t², 其中 x̂₀ 是预测。DMD 方法里的 (μ − x_t)/t² 就是这个式子。

- **扩散模型**：是 score-based。DDPM 预测的 ε 和 score 只差一个系数。
- **FM**：形式上学的是速度 v，不是 score。但在高斯路径下二者等价(也就是source noise 分布是正态)。以线性路径 x_t = (1−t)x₀ + t·ε 为例：v(xₜ) = -(xₜ + t s(xₜ))/(1-t), 所以学到 v 就等于学到了 score，只是参数化方式不同。
  - 源分布不是高斯时（比如数据到数据，或者最优传输配对），路径上没有"加噪"结构，也就谈不上 score。

diffusion / FM 都是 score based model. 所以除了当作 ODE 解方程来生成, 还可以根据 score 指引, 以 **Langevin 采样**的方法来生成.

### 总结

score = "从这张图出发，往哪改更像真实数据"。它是数据分布的属性，实际中由去噪网络估计。采样时一步步跟着它走（扩散、FM、Langevin），蒸馏时拿两个 score 的差来推生成器（DMD）。
