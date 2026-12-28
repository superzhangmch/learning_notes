按一般套路: video 编码进 llm 后, video 其实就是 img list. 而 img 则是所有像素都 encode 进去(这样空白img中间有小图, 和全图很复杂, 所用 tokens一样).

还有一种思路则是就像img/video 压缩算法一样, 压缩表示, 从而token层面就比较少.

1. gpt-6.3-astra 就使用到了跨frame的压缩(从而更少tokens)
2. 有一些研究也已经尝试了 img/video 的这样压缩表示 

下面 by ai:

----

# GPT-6.3 Astra 怎么高效处理 video input的

标记：【官方】OpenAI 写明；【反推】LMMs-Lab 黑盒实验；【推测】没有直接证据。

## 1. 一句话

**model能力强能看懂内容 + 会调度tool适当抽帧 + 跨帧去重**：模型用 `video_read` 决定看哪段、看多细；服务端丢掉相邻帧的重复块；模型看剩下的图、听声音来理解。

## 2. 流程

```
模型调用 video_read(时间段, fps, size, crop, 画面/声音, compression)
  → tool 返回：带时间戳的完整图片 + 音频（不返回"视频讲了什么"）
  → OpenAI 服务端按 compression 去重
  → 模型看到剩下的，回答或再读一次
```

- tool 可由 OpenAI 托管，也可由自己的程序执行。【官方】
- 先压缩，模型后看。被丢的块它没见过，也不知道自己漏了。
- 速览再精看：靠 fps、时间段、size、crop，不是靠 compression。

## 3. 跨帧压缩

**确实存在**【官方】：公告 "encode video frames together, a form of compression"；文档说 compression 用来 "reduce the context needed for similar frames"。

**具体算法**【反推】：
1. 从前往后贪心配对相邻两帧，每帧最多配一次。
2. 切成 32×32 的块，同位置比较：RGB 三通道分别算 SSIM，再平均。
3. 第 1 帧全留；第 2 帧只留 `1 - SSIM > compression`（常见 0.05）的块，外加左上、右下两块。
4. m 块的 token 数 = `⌊1.2m⌋`。

**能省多少**：第 2 帧有比例 x 的块变了，压缩后占原来的 `(1 + x) / 2`。

| x | 0 | 1/4 | 1/2 | 1 |
|---|---|---|---|---|
| 占比 | 1/2（上限） | 5/8 | 3/4 | 1 |

x 按块数算，不按像素算：零散的小变化可能让所有块都"变了"。

**关键证据**【反推】：同样的图只换顺序，AABB 省 148 token，ABBA 省 74，ABAB 省 0，说明比较的是相邻帧。

## 4. 盲区与用法

- 均匀而轻微的变化会被丢掉：方块对齐网格时识别 0/12，移 1 像素后 12/12。【反推】
- 镜头平移时几乎每块都变，省不下来。
- 只说"逐帧仔细看"没用，4 次测试都仍选 0.05；只要求 compression=0，也有一次 fps 仍是 1。【反推，样本小】

抠细节时这样写（更费 token，也不保证全对）：
> 每次调用 video_read 都用视频的原始帧率和原始分辨率，compression 设为 0。

## 5. 同类方法

| | 去重范围 | 做法 | 备注 |
|---|---|---|---|
| Astra | 跨帧 | 每 2 帧一张完整图 | 最多省约一半 |
| GRT | 跨帧 | 每个场景一张完整图，再合并相似场景 | 1 FPS 时：丢块后剩 90%，合并后剩 14% |
| PixelPrune | 单图 | 能由邻块预测的块，进编码器前丢掉 | 适合文档、截图 |
| APT | 单图 | 空白处用大块，复杂处用小块 | |
| ToMe | 单图为主 | ViT 内逐层合并相似 token | |

- 类比传统编码：跨帧 = 帧间预测，单图 = 帧内预测，可叠加。
- GRT 总和前一帧比，缓慢变化可能累积漏掉；Astra 每组都有新的完整图，误差传不远。【推测】
- Astra 似乎没做单图去重：512×512 纯灰图仍要约 308 token。【推测，依据反推数据】

## 6. 仍不知道

- 重复块是在视觉编码器之前还是之后丢的。
- 编码器内部有没有专门的时间建模。

## 来源

- OpenAI 公告：https://openai.com/index/introducing-gpt-6-3-astra/
- OpenAI 视频文档：https://developers.openai.com/api/docs/guides/tools-video-understanding.md
- LMMs-Lab 博客：https://www.lmms-lab.com/posts/openai-visual-token-compression
- 知乎解读：https://zhuanlan.zhihu.com/p/2120438976456691825
- GRT：https://arxiv.org/abs/2509.14199
- 只看过摘要信息：PixelPrune https://arxiv.org/abs/2604.00886 ，APT https://arxiv.org/abs/2510.18091 ，ToMe https://arxiv.org/abs/2210.09461
