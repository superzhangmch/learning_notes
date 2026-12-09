神经网络背后如何直接处理img 与 wav的? 

看下面这几个setting: 
1. wav: 直接切分段, 每段做一个 prj 然后对应一个 transformer 的token
2. img: 直接大size conv kernel 处理

这时候, 可以看看wav 的 prj weight, 以及 img 的 kernel weight, 把他们画出来会发现: 他们可能是有规律形状的(对wav, 整体可能会呈现波的形状), 这就是model 学出的pattern, 起的是一种滤波器的作用. 

conv filter: 

<img width="1222" height="600" alt="image" src="https://github.com/user-attachments/assets/87136f33-1dd7-440e-ba6c-5a7840da88b8" />

wav token prj weight: 

<img width="1514" height="520" alt="image" src="https://github.com/user-attachments/assets/580e44f1-9e15-4243-8911-b10d67128d57" />

这两者, 都可以归结为 Σxᵢwᵢ = w·x 计算. 它可以理解为 x 与模板 w 的匹配程度(template matching / 匹配滤波器 / 相关性), 越是匹配, 结果越大。
- w·x = ‖w‖ ‖x‖ cosθ
  - cosθ: x 的方向和 w 这个"模式"有多像(模式匹配的部分)
  - ‖w‖‖x‖:幅值,可看作信号强度或置信度. 其中 ‖w‖ 是constant
  - 加上 bias 和激活函数(如 ReLU)后,相当于**"匹配度超过阈值才触发"**:w·x + b > 0

所以: 
- 第一层卷积:w 是边缘、纹理等滤波器,输出大 = 该位置的图像块像这个滤波器
- Attention:q·k 就是匹配打分(常除以 √d 控制幅值)
- 分类头:每个类别的 wₖ 像类别原型,logit = 与原型的相似度
- wav prj: 这段wav 和这个 weight 曲线有多像
