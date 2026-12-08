# Fold-X

[中文版](README.md) | [English](en/README.md)

**Fold-X，低成本训练的多模态实时分析模型，更准、更快、更省。**

Fold-X 支持自然语言视频搜索、以图搜图和视觉质检。用一句话描述要找的画面，就能跳到匹配的视频片段。在交通和机器人仿真中，Fold-X 也能根据路况调整交通信号，或帮助机器人选择下一步动作。

**Flash 能力进展 · 12 月 1 日**　给 Flash 一张图，它可以逐项判断多个条件，也可以按文字描述定位目标。找到多个匹配目标时可分别标框，未找到时可返回空结果。

- **[选择与协调行动](https://skywalkerhm.github.io/Fold-X/#01-go)** · 01–04　从判断下一手棋，到根据实时车流协调 62 个仿真路口。
- **[检索与解读画面](https://skywalkerhm.github.io/Fold-X/#05-visual)** · 05–08　用文字或参考图寻找画面，再到解读艺术细节、检查床品上的细小异物。
- **[生成影像与重建空间](https://skywalkerhm.github.io/Fold-X/#video-generation)** · 09–10　观察生成视频的跨镜头衔接，判断照片中的远近，旋转查看重建的三维物体。

[查看完整案例展示](https://skywalkerhm.github.io/Fold-X/) · [API 接入说明](docs/api.md)

## 十个案例中的 Fold-X

### 01 · 策略判断｜围棋对弈

Fold-X Flash 执白，与 DeepSeek 执黑进行 19×19 围棋对弈。通过连续落子，展示对局面、候选选择与后续影响的判断。

[![围棋对弈](assets/cases/go/result.jpg)](assets/cases/go/fold-x-go-5x.mp4)

[观看视频与关键截图](cases/01-go.md) · [打开播放器](https://skywalkerhm.github.io/Fold-X/cases/01-go.html)

### 02 · 快速准确决策｜超级玛丽

面对移动的敌人、变化的地形与有限的行动时机，Fold-X 根据当前游戏状态持续选择前进、跳跃或等待。左侧看行动效果，右侧看当时的状态、所选动作与候选分数。

[![超级玛丽](assets/cases/mario/jump.jpg)](assets/cases/mario/fold-x-mario-5x.mp4)

[观看视频与关键截图](cases/02-mario.md) · [打开播放器](https://skywalkerhm.github.io/Fold-X/cases/02-mario.html)

### 03 · 变化环境中的连续决策｜机器人配送与跟随

在城市仿真中，Fold-X 随天气、车流和行人变化调整动作，完成三次配送，每次送达后返回站点。另一段演示展示机器人跟随领路人，在目标短暂被遮挡后继续完成投递。


**5 倍速播放 · 约 4 分钟 · UE 仿真**

[![机器人快递员](assets/cases/robot/returned.jpg)](assets/cases/robot/foldx_three_orders_return_dynamic_20261117_v3_5x.mp4)

[观看视频与关键截图](cases/03-robot.md) · [打开播放器](https://skywalkerhm.github.io/Fold-X/cases/03-robot.html)

**跟随目标，持续判断，完成投递**

在 UE 城市仿真中，Fold-X 支持机器人识别并跟随指定领路对象，在目标暂时被遮挡时保持任务连续性，并根据现场情况选择继续、减速或等待观察，直至完成投递。

[观看完整场景与结果 →](https://skywalkerhm.github.io/Fold-X/cases/03-robot.html#follow-delivery)

### 04 · 多点协同决策｜交通信号调度

Fold-X 根据仿真中不断更新的车流，参与 62 个路口的信号决策。一个路口的放行会影响后续路段，局部选择需要放到整个路网中观察。

[![交通信号调度](assets/cases/traffic/overview.jpg)](assets/cases/traffic/fold-x-traffic-62.mp4)

[观看视频与关键截图](cases/04-traffic.md) · [打开播放器](https://skywalkerhm.github.io/Fold-X/cases/04-traffic.html)

### 05 · 自然语言画面检索｜监控与视频搜索

用一句话描述要找的画面，Flash 判断抽取的视频帧是否符合条件。查录像时，可以在客户端跳到命中时间、预览并导出片段。看直播流时，监控扩展服务可以在条件触发后回传截图。

[![画面监控与视频搜索](assets/cases/visual/monitor-results.jpg)](cases/05-visual.md)

[观看视频与关键截图](cases/05-visual.md) · [打开播放器](https://skywalkerhm.github.io/Fold-X/cases/05-visual.html)

### 06 · 以图检索｜参考图片匹配

用一张参考图片表达要找的内容，再在图片集合与视频画面中比较、识别和判断。应用展示候选、分数与对应的视频时间位置。

[![参考图片检索](assets/cases/image-search/processing-speed.jpg)](assets/cases/image-search/fold-x-image-search.mp4)

[观看视频与关键截图](cases/06-image-search.md) · [打开播放器](https://skywalkerhm.github.io/Fold-X/cases/06-image-search.html)

### 07 · 视觉细节解读｜艺术鉴赏与古董观察

从绘画与摄影中的线条、色彩、构图和空间关系出发，尝试解释画面氛围；把细致观察延伸到器物图片，整理可见线索与需要继续核验的问题。

[![艺术鉴赏与古董观察](assets/cases/art/interpretation.jpg)](cases/07-art.md)

[观看视频与关键截图](cases/07-art.md) · [打开播放器](https://skywalkerhm.github.io/Fold-X/cases/07-art.html)

### 08 · 精细视觉质检｜床品发丝检测

在有纹理、褶皱的床品上，应用标出疑似发丝的位置，并提供局部放大图供质检人员复核。

把需要人工逐帧寻找的细节整理为候选位置，辅助复核与留档，为布草检查、纺织品异物筛查等场景提供试点方向。

[![精细视觉质检](assets/cases/fine-detail/candidates.jpg)](assets/cases/fine-detail/fold-x-fine-detail.mp4)

[视频、关键截图与应用范围](cases/08-fine-detail.md) · [打开播放器](https://skywalkerhm.github.io/Fold-X/cases/08-fine-detail.html)



### 09 · 视频生成与跨镜头一致性

通过一段 50 秒科幻样片，展示一键视频生成的应用探索，重点观察跨镜头的人物外观、环境、光照与色彩衔接。

![一键视频生成 ·《静默载荷》](assets/cases/video-generation/ship.png)

[一键视频生成 ·《静默载荷》](cases/09-video-generation.md) · [Video](https://skywalkerhm.github.io/Fold-X/cases/09-video-generation.html)

### 10 · 深度估算与三维重建

从一张厨房照片中看出前后景的远近，或用一段绕积木拍摄的视频，生成可旋转查看的三维模型。

![积木的三维重建表面，展示各部分的形状与相对大小。](assets/cases/depth-workbench/blocks-surface.jpg)


[案例详情](cases/10-depth-workbench.md) · [打开深度工作台，试用内置示例](https://121.41.214.107:8880/)

## 如何接入 API

文字任务可用于分类、证据核验和评分，包括需要结合中文语境、指代与行业用语的判断。

**一份订单，一次回答五个问题**　在一次 Flash 接口实测中，应用只提交了一份订单记录：顾客已付款、已收到发票，包裹仍在仓库。一次请求里，Flash 分别判断了付款、收票和发货状态，并选出下一步动作“发货”和当前阶段“待发货”。

Flash-1.3 提供文字与图像接口。应用提交任务与可选项，收到判断后执行相应操作，并负责权限控制、异常回退与人工复核。Fold-X Max 已完成训练，各型号的接入安排可向团队咨询。

[接入说明](docs/api.md) · [申请试用](docs/contact.md) · [常见问题](docs/faq.md)

## 支撑能力探索的公开研究

三篇公开预印本，记录团队在推理质量、效率评估与数学任务表现方面的研究积累。它们提供研究依据与探索背景，不作为当前 Fold-X API 或十个演示的直接性能认证。

- **[Virtual MoE：推理质量与可靠性](https://arxiv.org/abs/2504.03739)**：研究小模型场景中的推理质量与幻觉缓解；结论限于论文所测模型和任务。
- **[SemanticFold：同时考察效率与能力](https://arxiv.org/abs/2610.10304)**：考察压缩条件下不同能力指标是否得到保留。不同指标可能朝不同方向变化，单项改善不能代表所有能力同时提升。
- **[任务呈现与执行路径如何影响大模型数学表现](https://arxiv.org/abs/2611.11102)**：通过配对实验，研究任务呈现和可用信息对数学作答的影响，说明不同条件对结果的贡献与适用边界。

以上为 arXiv 预印本，不表示已通过同行评审或取得独立产品认证；实验条件与限制以各论文为准。此处不展开未公开的内部实现。

## 基准测试附件

基准测试验证了 Fold-X 在文本决策、图像定位和视觉数值判断上的硬实力。

[查看基准测试附件](appendices/benchmarks.md)

## 试用与联系

申请 API 试用或讨论业务场景，请联系 [刘先生 — msfocus@gmail.com](mailto:msfocus@gmail.com) 或 [黄先生 — huangminl4@hotmail.com](mailto:huangminl4@hotmail.com)。

[完整联系方式与电话](docs/contact.md) · [API能力与接入](docs/api.md) · [精简FAQ](docs/faq.md)

普通产品问题可在本仓库启用后的 **Issues** 标签页留言。密钥、客户资料与非公开商务信息请通过邮件沟通。

---

本仓库发布产品说明、评测引用与展示素材，核心实现和模型权重不在此发布。视频中的第三方素材署名见对应案例。
