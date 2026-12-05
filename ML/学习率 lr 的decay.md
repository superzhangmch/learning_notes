各种衰减, 这里只说 cosine. 

同样的预算, cosine 衰减总是可以有更好的效果(同一个 epoch, decay end 的效果总是比进行中的更好). fixed LR, 本质就是非常长周期的 cosine, 它自然效果会慢的多.

总结:
- cosine 衰减为啥: 退火的核心作用: 后期降低 lr 能减小 SGD/Adam 的梯度噪声(噪声强度大致 ∝ lr/batch size), 参数不再在山谷两壁间来回震荡, 可以沿谷底下降, loss 会明显下掉一截。(这么说, 阶梯看loss变化随机应变衰减 lr 看起来也可以啊, 但是一方面没cosine 那么均匀渐变小, 另外, 阶梯lr 过于rule, 很不好控制与复现)
- 一般 ML model, 试探出比较合适的起始 lr, 可以按 2/4/8/16epoch 倍二方式用 cosine decay0 的方式, 试谈下所能得到的性能上限. 就能感觉出最佳的 train epoch 大概在哪里. 不同epoch, 最佳initial lr 可能也不同, 在 epoch 选定后, 也可能需要search下.   

最终 decay 到多少? 一般是 1/10 或 0. (AI:  近期的实验(如 Hägele et al. 2024;Bergsma et al. 2025 "Straight to Zero")发现,在固定训练预算下,LR 一路降到 0 的最终 loss 一般优于只降到 10%,尤其是线性衰减到 0; 降到 1/10 是大语言模型预训练里沿用下来的习惯)

另外: Diffusion 一般不怎么用 cosine decay,常见做法是: 常数 LR + EMA.

<img width="1012" height="708" alt="image" src="https://github.com/user-attachments/assets/1f0e1814-8b44-400b-b341-f984fbff31cb" />
