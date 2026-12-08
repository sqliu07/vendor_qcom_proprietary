# Qualcomm Camera HAL 面试题与实战练习

配套主讲义：[CamX 与 CHI CDK 架构及面试讲义](qcom-camera-hal-guide.md)。答案以同一提交 36fc163 为源码基线；“当前实现”均指该快照。建议先自己口述，再看参考回答。每题按“原理、调用位置、边界或故障例子”三项检查。

## 01 怎样在九十秒内解释 CamX 和 CHI 的关系

CHI override 面向产品场景，负责 usecase、feature、逻辑相机、pipeline 组合和请求映射。CamX 核心负责选中图的节点实例、buffer 属性、metadata、DRQ、硬件提交和结果。HALDevice 先通过 override 回调进入 CHI；CHI 再通过 CHI API 进入 ChiContext、Session 和 Pipeline。补充一个 EIS 或多帧场景就能把分工落到实际工作。参考主讲义第 1 章。

## 02 Usecase Feature Session Pipeline Node 分别是什么

Usecase 表达当前配置的整体场景；Feature 表达功能处理和多帧阶段；Session 是 pipeline 请求及结果管理域；Pipeline 是节点和端口构成的图；Node 是一个处理单元。它们不是一对一关系，一个 Feature 可以驱动多个 pipeline，一条 App request 也可能派生多条内部请求。参考第 2、14 章。

## 03 CHI Session 与 CamX Session 有什么区别

chxsession 是上层包装，组织 pipeline info、callback 和不透明句柄；ChiContext/CHISession 将 CHI API 接到核心 CamX Session。CamX Session 才维护核心请求队列、DRQ、结果 holder 和 flush。Android 的 CameraCaptureSession 又是上层概念。先定位文件和命名空间再讨论对象。参考第 2、9 章。

## 04 从 configure_streams 到第一帧有哪些步骤

先校验 stream 和模式，调用 CHI override 选择 Usecase/Feature，构建或匹配描述，绑定 stream/target，创建节点和反向协商，选择 sensor mode，创建 Session 并 finalize，确定实际 buffer 属性及资源，激活后接收请求。实际 acquire/stream-on 和离线初始化可能有延迟策略。参考第 3 章。

## 05 pipeline descriptor 只是静态数据吗

在当前快照中，CreatePipelineDescriptor 内部会调用 CamX Pipeline::Create，创建节点并返回输入需求；对象保存到 pPrivData。Session 创建时常常复用该对象再 finalize。因此需要区分描述数据、创建描述的 API 调用和最终可运行状态。参考第 2.3 节。

## 06 Usecase 怎样匹配 App 的多个 stream

根据 operation mode、相机类型和设置选择场景，再按 target 的格式、方向及尺寸范围匹配各 stream，记录已匹配项并绑定 pChiStream。某些场景还收集 Feature 的 pipeline、克隆描述和 prune 变体。只按 stream 数量不能解释全部选择结果。参考第 4 章。

## 07 什么时候选择 sensor mode

当前 CHI Pipeline 主路径在创建描述并拿到 PipelineInputOptions 后选择。输入需求来自图的反向 buffer negotiation，结合 FPS、HDR/caps 和 hint 构造 DesiredSensorMode，再写入 pipelineInputInfo 交给 Session。辅助路径也可能直接基于 stream 需求。参考第 8 章。

## 08 为什么请求 1080p 会选择更大的 sensor mode

1080p 是最终输出尺寸。EIS margin、宽高比、多 stream、缩放能力、readout/binning、HDR 和 FPS 会影响上游需求。例如输出 1920x1080 加空间预留后，协商输入可能超过该尺寸；mode 必须满足传播后的条件。随后 IFE/IPE 再处理成目标输出。参考第 6、8 章。

## 09 sensor mode 是不是像素越大越好

要同时满足尺寸、比例、帧率、HDR/caps、视场、功耗和吞吐约束。当前 reference selector 使用策略表、遍历中的最佳状态和 fallback，没有单一“像素最大优先”的全局规则。举例时说明选中模式对 binning、readout 和 EIS 输入的影响。参考第 8 章。

## 10 60 FPS mode 能否直接作为 30 FPS mode 被挑中

硬件是否支持降低实际帧率，与 selector 如何比较 mode 是两个问题。当前启用的 IsMatchingFrameRate 使用差小于 0.5 的比较，因此 mode 描述 60、desired 30 在这项主筛选中不匹配；仍需检查策略表、其他模式和 FindClosestMode 的后续选择。参考第 8.3 节。

## 11 Buffer negotiation 的目的和方向是什么

它在输出合同和节点能力之间寻找可实现的输入输出尺寸、格式及对齐。反向 sink-to-source 聚合下游需求并推导输入范围；确定 source 后，再正向 source-to-sink 确定实际属性。它与分配内存和等待 fence 分属不同问题。参考第 5 章。

## 12 为什么要等全部下游通知才能推导输入

一个输出可能连接多个消费者，一个节点又有多个输出。必须先汇总每个输出的所有消费者，再综合节点全部输出与自身能力。当前代码用 numInputPortsNotification 和 numOutputPortsNotified 等计数判断是否收齐，否则可能只满足一个分支而破坏其他分支。参考第 5.3 节。

## 13 min optimal max 怎样合并

IPE 对同一输出的多个消费者取 max(min)、min(max)、max(optimal)，plane alignment 此处取满足全部连接的 LCM。随后再叠加节点缩放、尺寸、比例和 margin 等约束。min>max 表示无合法交集，optimal 超范围还需要按节点规则约束。参考第 5.4 节。

## 14 EIS margin 的百分比有哪些容易出错的地方

先确认以输入还是输出为分母，以及它是总 margin 还是每侧预留。若输入口径总 margin 为 m，则理想输入为 output/(1-m)，输出口径扩大量为 1/(1-m)-1。还要考虑整数、对齐、crop、FOVC 与硬件上限。参考第 6 章。

## 15 CHI 插件怎样参与 buffer negotiation

ChiNodeWrapper 把 CamX 的下游需求转换为 QueryBufferInfo，调用插件计算输入和输出选项，再转换回 CamX。正向确定实际尺寸后调用 SetBufferInfo。bypass EIS 节点仍要传播尺寸合同并接收最终格式。参考第 5.5 节。

## 16 当前 renego 的触发和动作是什么

创建阶段协商失败，或离线真实输入的复查失败，会进入 RenegotiateInputBufferRequirement。它重置计数，对适用的 IMPLEMENTATION_DEFINED/UBWC sink 尝试 NV12，更新相关 usage/格式，清空 ordered list，再从 sink 重走协商。参考第 7 章。

## 17 renego 是否等于 stream reconfigure

当前这个函数是格式回退及需求重算。stream reconfigure 修改对外 stream 合同，通常需要处理旧请求、图和资源。sensor mode 切换和每帧 crop 又有各自机制。应先明确具体函数，而不是将所有变化统一称为 renego。参考第 7.4 节。

## 18 为什么 offline pipeline 需要复查输入要求

第一次描述创建时，真实输入 stream 可能还未提供；后来得到 RAW/YUV 输入后，实际尺寸可能超过此前按输出和格式推导的允许范围。当前代码会复查，并在相应失败条件下尝试 NV12 回退。只看目标输出合法还不足以证明整条离线处理可实现。参考第 7.2 节。

## 19 Framework frame number requestId CSLSyncID 是否相同

它们分别服务不同层的请求身份和异步同步。Feature 可拆分上层请求，Session 可重映射为连续 sequence，pipeline requestId 还受 batching 影响，CSLSyncID 关联底层请求。需要记录映射表后再判断错帧。参考第 9.3 节。

## 20 process_capture_request 返回是否意味着图像完成

实际处理是异步的。返回表示接入按合同完成并能继续接受后续工作，可能经历背压；图像、metadata、shutter 和错误通过后续回调返回。内部还有 Enqueue/PostJob、DRQ 和硬件 Submit 的阶段。参考第 9 章及主讲义链接的 Camera3 合同。

## 21 DRQ 为什么会多次调度同一个节点

一次 Node 执行可能只准备下一阶段，返回 metadata/property、输入 buffer fence 或 CHI fence 依赖及恢复 sequenceId。DRQ 等满足后再次运行该节点。每条记录应按 node、request、sequence 和 pipeline 识别。参考第 10、11 章。

## 22 多个依赖是 AND 还是 OR

同一个 DependencyUnit 的 property、buffer fence、CHI fence 全部满足才 ready。多个 unit 会分别注册，表达独立的后续处理阶段。其阶段含义由节点设计，不能把多 unit 自动理解为任选一个完成即可结束请求。参考第 11.1 节。

## 23 如何避免属性发布早于登记导致丢唤醒

DRQ 登记前查询已发布状态，核对 slot 请求号，并通过与 metadata 发布通知协调的锁保护查询/登记过程。已发布则无需再等，未发布则建立对应等待。分析时还要注意循环 slot 被复用、request/pipeline key 和 fence 生命周期。参考第 11.3 节。

## 24 NodeComplete 和 buffer done 有什么区别

NodeComplete 是可用于依赖的属性，在 EIS 中可在算法阶段提前发布以允许后帧推进。buffer done/fence 表达图像完成及可用性。一轮 ExecuteProcessRequest 返回、metadata done、整个 request done 还各有含义。应根据生产者的代码判断“complete”实际指什么。参考第 10.3 节。

## 25 EISv2 与 EISv3 有哪些源码上的差异

两者都分阶段等待图像时序、gyro 和相关 metadata。当前 v2 在 seq2 发布输出，再用 seq3 等输入 buffer 收尾；v3 在 seq2 写中间槽位，seq3 等 N+lookahead 的结果并发布到 N。v3 还有未来依赖引出的尾帧抢占路径。参考第 12 章。

## 26 EISv3 为什么不会与前一帧顺序依赖形成环

它在 seq2 就释放当前请求的 NodeComplete，后帧算法因此可以继续；当前帧的 seq3 独立等待未来结果。如果将顺序依赖释放推迟到 seq3，才可能出现前帧等后帧、后帧等前帧的环。参考第 12.5 节。

## 27 EISv3 为什么从 N 加 L 的槽位取结果

该实现将算法中间结果发布在当前执行请求的槽位上，当前图像 N 的最终输出使用 N+L 的槽位。DRQ 用负 offset 语义等待它，PublishICAMatrix 读取未来槽位后把最终 ICA 参数发布回 N。区分中间槽位号与消费图像号。参考第 12.4 节。

## 28 EISv2 是否没有 seq3

当前快照有 seq3：seq2 输出变换后登记 input buffer fence，再以 seq3 做 bypass 收尾。它是为了处理输入图像完成条件，与 v3 的未来变换结果依赖不同。此题应回答具体仓库版本，避免沿用“v2 只有两三阶段”的概括。参考第 12.2 节。

## 29 gyro 时间窗口怎样和图像对齐

先取该帧时间戳、曝光和帧时长等信息，再按算法接口计算 gyro 窗口，通过 NCS 异步请求采样。检查时要核对 timebase、ns/us/ticks 换算、rolling-shutter 时序、orientation 和校准参数。可分别验证窗口范围、采样覆盖以及 fence 成功状态。参考第 12 章。

## 30 停止录像时 EISv3 怎样完成尾帧

后续帧停止产生后，等待未来结果的请求需要收敛。Session 的 EOS 路径开启 DRQ 抢占，符合条件的等待以 seq=-1 恢复，EIS 按条件排出或补充尾部变换并发布。还必须检查输入 fence、结果返回和具体 EOS/reconfigure 假设。参考第 12.6 节。

## 31 IPE seq0 和 seq1 各做什么

在启用 dependencies 的常见路径，seq0 声明前帧、3A、crop、ICA 和必要的输入 fence 依赖，并要求 seq1 具备可用 buffer。seq1 读取参数，准备 IQ、IO、command buffers、Packet、striping 和 clock/BW，再提交硬件。硬件完成由异步事件通知。参考第 13 章。

## 32 IPE 怎样消费 EIS 变换

按 stabilization type 和端口 link 建立 ICA 相关依赖，处理阶段获取变换数据并用于 IQ/固件配置。当前 EIS 还通过 port-specific metadata 发布 ICA 数据，因此同时核对 request、port/link、instance、定义域和发布状态。普通 tag dump 中看到一个值不代表目标依赖已经满足。参考第 13.4 节。

## 33 Packet CmdBuffer Submit fence 分别是什么

CmdBuffer 保存命令和参数，Packet 组织命令引用、图像 IO 与同步关系，Submit 将请求交给底层。完成 fence 表示相关异步工作达到对应同步点。Submit 成功与输出可使用之间仍存在硬件执行时间和失败可能。参考第 13.5 节。

## 34 Feature2 的 stage 和 DRQ sequenceId 有何区别

Feature2 stage 表达功能级阶段，可组织多个 pipeline/session、输入输出和依赖；DRQ sequenceId 表达一个 CamX Node 请求内部的恢复阶段。调试时可以从 URO/FRO、stage、pipeline request 继续定位到 node/seq，逐层建立映射。参考第 14 章。

## 35 ZSL 为什么仍然有拍照延迟

ZSL 从历史队列选择合适采集时刻，降低触发到取帧的时差。所选帧仍需离线处理、融合、编码和结果返回。输入 metadata 配对、flash/3A、buffer 是否有效和引用生命周期都影响能否选到预期帧。参考第 17.2 节。

## 36 怎么解释 late binding 的价值与风险

它把 ImageBuffer 容器与真实 backing memory 的绑定时点分开，延迟到实际访问前，有助于降低长等待和并发时的内存占用。节点必须声明何时需要绑定、保证输入 fence 和数据生命周期，否则会访问无效内存或过早释放。参考第 15.3 节。

## 37 acquire fence release fence 和 cache 操作能否互相替代

acquire/release fence 管理 buffer 使用的先后和责任移交；cache 操作管理不同访问主体对数据的可见性。应按内存类型与平台合同分别处理。还需正确管理 FD、错误归还和引用，防止 fence 泄漏或 signal 后继续使用。参考第 15.2 节。

## 38 为什么 4K60 很容易出现带宽和内存压力

紧凑 NV12 单帧约 12.44 MB，60 FPS 一读一写就约 1.49 GB/s，还未计多 pass、reference、DS、其他流和压缩布局。多帧和 EIS 前视增加持有 buffer 数。回答优化方案时同时说明质量、延迟、功耗和带宽代价。参考第 15.4 节。

## 39 怎么分析 flush 卡住

先看是否阻止或正确取消新增请求，再看 DRQ pending、硬件未完成、CHI fence、Feature 依赖、buffer/metadata 引用和 Session result holder。按最早未收敛条件找生产者。DRQ::Flush 只是局部队列清理，系统级收敛要协调 worker、硬件、回调和对外结果。参考第 18 章。

## 40 面试官问你解决过什么问题时怎样组织回答

用真实经历说明场景和影响、最初现象、可复现条件、请求及事件证据、排除的方向、根因、修改点、回归及性能结果。没有量产经验时清楚区分阅读和模拟分析。可以用本练习的依赖链做白板推演，但不要把模拟日志说成真实项目。参考第 19、20 章。

# 实战练习

以下数据和日志均为教学构造。完成后按参考分析检查自己的推理，重点看是否定位最早的异常和必要的回归。

## 练习一 合并端口要求和 EIS margin

已知同一输出有两个消费者：

| 消费者 | min width | optimal width | max width | stride alignment |
| --- | --- | --- | --- | --- |
| A | 1280 | 1920 | 4096 | 64 |
| B | 1600 | 2560 | 3840 | 128 |

另有视频输出 1920x1080，输入口径的总 EIS margin 为 10%，本题使用最终 4 对齐的理想模型。

请回答：合并后的三个宽度和 alignment；视频理想输入尺寸；为什么这还不能直接决定 sensor mode。

参考分析：宽度 min=1600、optimal=2560、max=3840；alignment=LCM(64,128)=128。EIS 理想输入约 2133.33x1200，最终按本题模型对齐为约 2136x1200。之后仍需考虑各节点缩放和尺寸能力、宽高比、候选 mode、FPS/caps、实际 source 和整数规则。还应检查所有输出是否有共同可行解。

## 练习二 离线输入为什么触发 renego

假设离线实际输入为 4096x2160，目标输出为 1280x720。本题设某格式下最大下采样倍率为 2，NV12 为 8，其他限制暂时满足。首次协商使用 IMPLEMENTATION_DEFINED 对应的 UBWC 输出。

请回答：为什么实际输入可能超出首次 max requirement；本版本会走哪条复查和回退路径；需要一起更新什么。

参考分析：按本题固定输出模型，倍率 2 仅允许最多约 2560x1440 的输入，覆盖不了 4096x2160；倍率 8 则可能使该尺寸落入范围。需要追 CheckOfflinePipelineInputBufferRequirements -> CheckSourcePortBufferRequirements -> RenegotiateInputBufferRequirement -> SwitchNodeOutputFormat。还要核对 usage、内部格式、stream 信息、协商计数和 ordered list。教学倍率不代表真实硬件常量，真实问题必须查 capability。

## 练习三 找到真正停止推进的请求

假设运行时 lookahead=2，日志状态如下：

~~~text
EIS req100 seq2 已结束，并发布 NodeComplete[100]
DRQ req100 等待 seq3，依赖 TransformTag[102]
EIS req101 seq1 发起 GyroFence G101
G101 回调 result=failed
EIS req101 没有 seq2 记录
req102 已建立对 NodeComplete[101] 的顺序依赖
IPE/video 的 req100 尚未 Submit
~~~

请回答：首先查哪个模块；为什么没有 TransformTag[102]；为什么不能先归因为 IPE；应验证什么错误收敛路径。

参考分析：从 G101 失败及 req101 无法进入 seq2 追起。NodeComplete[101] 未释放，req102 的算法阶段不能正常推进，因而 TransformTag[102] 未发布，最终 req100 的 seq3 与下游 IPE 都在等待。当前 DRQ 的 CHI fence 失败回调只记录日志的分支是明确检查点。还要确认 NCS 的失败原因、上层请求错误、抢占/flush 和引用清理，避免用无条件解除依赖掩盖坏数据。

## 练习四 录像卡而预览正常

一个配置选中了 UsecaseVideoEIS3PreviewEIS2。preview 持续输出，video 停在某帧。视频 IPE 的最后记录是 seq0 返回，未见 Submit。

请给出逐层排查树。

参考分析：先在 XML 和日志中区分两个分支的 EIS/IPE instance、port 和 target；确定内部请求与 App frame 映射。检查视频 IPE 等待的具体属性或 port-specific ICA 依赖，反查 EISv3 当前 seq 和 N+L 的 tag。若 EISv3 已发布最终变换，继续查 link/port 发布关系、其他 property、输入 fence、dispatch/PostJob 和绑定。只有真正 Submit 后再进入硬件超时方向。

## 练习五 二十分钟白板模拟面试

题目：设计支持 1080p30 预览、EISv3 录像、ZSL 多帧拍照的处理方案，并解释停录后切换配置和中途 flush。

分配时间：

1. 四分钟：画出对外入口、CHI 编排、CamX 执行、实时与离线图。
2. 四分钟：解释 stream 匹配、反向协商、EIS margin、sensor mode、正向属性及 renego。
3. 四分钟：跟踪一个视频请求，写出 EIS 顺序释放和 N+L 输出。
4. 四分钟：描述拍照选帧、metadata 配对、Feature stage 和结果映射。
5. 四分钟：说明 flush、fence/引用清理、性能测量及回归。

评分表：

| 能力 | 达标表现 |
| --- | --- |
| 对象和边界 | 正确区分 Usecase/Feature/Session/Pipeline/Node 及同名包装 |
| 创建时点 | 解释 descriptor 阶段节点创建与后续 finalize |
| 尺寸与格式 | 能合并需求，解释 margin 与格式回退 |
| 请求调度 | 能追 request ID、依赖、worker、Submit 和结果 |
| EIS 和 IPE | 正确区分 v2/v3 seq3，解释未来结果和下游消费 |
| 多帧和内存 | 能说明图像/metadata 配对、引用和异步同步 |
| 错误收敛 | 能覆盖生产者失败、尾帧、在途请求及对外错误 |
| 工程证据 | 能提出日志、dump、时间线、性能指标和回归场景 |

# 临场复习卡

- 创建顺序：选图 -> descriptor 内创建节点和反向协商 -> mode -> Session/finalize -> 正向 properties -> 资源/激活。
- 反向协商：收齐下游 -> 合并范围/对齐 -> 节点能力反推 -> 通知上游。
- renego：本版本的适用 UBWC sink 回退 NV12，重置状态再重走。
- 请求执行：上层请求映射 -> Session 入队 -> Pipeline setup -> DRQ -> Node -> Submit -> 异步完成。
- EISv2 seq3：输入 buffer 收尾；EISv3 seq3：未来帧变换结果。
- EISv3 的关键：seq2 释放后帧顺序，seq3 等未来结果，结果最终发布回当前图像。
- IPE：配置约束决定输入；逐帧 dependencies、IQ、IO、Packet、Submit 分开看。
- 编号：App/CHI/CamX/CSL 分层映射。
- 完成：CPU 回调、NodeComplete、metadata done、buffer fence、request done 分开看。
- 根因：从最早停止推进的生产者出发，用证据闭合因果链。

