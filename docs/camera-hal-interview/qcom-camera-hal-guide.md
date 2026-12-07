# CamX 与 CHI CDK 架构及面试讲义

本讲义以 sqliu07/vendor_qcom_proprietary 的 11se 分支为源码基线，固定提交为 **36fc163a534963a5b3af52186af5efcc63401ad2**。目标是能在 Qualcomm Camera HAL 面试中讲清架构、白板画出配置与请求链路，并根据日志分析 sensor mode、buffer negotiation、EIS 和 IPE 的问题。

源码路径均相对于仓库根目录。使用部分克隆时，可以用 git sparse-checkout set camx chi-cdk 展开相机源码。源码链接指向固定提交。

**适用边界。** 本仓库包含较早一代的 CamX/CHI、Titan 平台以及 Feature2 过渡实现。函数名、选择策略、硬件能力和拓扑会随平台及 OEM 定制变化。Android 的对外 HAL 接口与内部 CamX 对象也应分别理解；Android 13 起新增的 Camera HAL 接口开发使用 AIDL，本仓库中的 camera3/HIDL 时代入口仍有助于理解内部处理机制。[Android Camera HAL](https://source.android.com/docs/core/camera/camera3)

阅读顺序建议是：先读第 1 至 4 章建立对象和配置链路，再读第 5 至 8 章理解 negotiation 与 sensor，最后读请求、EIS、IPE、Feature 和故障分析。独立的《面试题与实战练习》用于口述和白板训练。

## 1 架构全景

### 1.1 先能说清三个层次

Android Camera Framework 定义 App 可见的 stream、request、result 和控制语义。CHI override 实现产品侧的 usecase、feature、逻辑相机与处理图选择。CamX 承担选定处理图的执行，包括节点实例、依赖调度、元数据、buffer、硬件命令与完成事件。

下图中的回调和 API 是实际需要区分的边界：

~~~text
Camera App / Camera2
        |
CameraService / Camera Provider / 对外设备会话
        |
camera3 入口 / HALDevice                          CamX HAL 外围
        | chi_initialize_override_session
        | chi_override_process_request
        v
ExtensionModule -> UsecaseSelector -> Usecase     CHI override
                            |
                     Feature / Feature2          功能编排
                            |
              CHI Pipeline / Session 包装对象
                            | CHI context API
                            v
ChiContext -> CHISession -> CamX Session          CamX 执行框架
                            |
                         Pipeline
                            |
               Node + DRQ + MetadataPool
                            |
        Sensor / IFE / BPS / IPE / JPEG / CHI Node
                            |
                   CSL / 驱动 / 固件 / 硬件
~~~

一个有价值的面试表述是：

> CHI 决定当前产品场景需要什么处理图、用哪些帧和哪些 pipeline；CamX 将图实例化，按请求和依赖推进节点，把图像数据、控制信息和硬件完成事件组织起来。HALDevice 先调用 CHI override，CHI 再通过 CHI API 进入 CamX 的执行层。

源码入口：[HALDevice 的配置入口](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/hal/camxhaldevice.cpp#L1002)、[HALDevice 的请求入口](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/hal/camxhaldevice.cpp#L1354)、[override 回调注册](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/chxextensioninterface.cpp#L433)。

### 1.2 组件地图

| 组件 | 核心职责 | 面试时应说明的关系 |
| --- | --- | --- |
| HALDevice | 校验和接入 camera3 配置、请求，跟踪 Framework 请求及错误 | 调用 CHI override，并接收返回 Framework 的结果 |
| ExtensionModule | override 总入口、相机能力与设置、usecase 创建、CHI API 包装 | 持有选定 Usecase，连接上层 HAL 与 CHI 执行 API |
| UsecaseSelector | 根据 stream 组合、operation mode、相机类型及设置选择 usecase | 选择功能场景及匹配目标 stream 的描述 |
| Usecase / AdvancedCameraUsecase | 管理场景中的 pipeline、session、内部 stream、请求与结果映射 | 一个 usecase 可以包含多个实时和离线 pipeline |
| Feature / Feature2 | 将一次功能请求组织为一个或多个处理阶段及内部请求 | MFNR、HDR、重处理等通常涉及多帧或多 pipeline |
| CHI Pipeline / Session | 上层 C++ 包装，持有描述、输入输出绑定和不透明句柄 | 与 CamX 同名类是不同对象 |
| ChiContext | CHI context API 在 CamX 侧的实现 | 转换描述、创建或复用 Pipeline、创建 Session、提交请求 |
| CHISession | CHI 会话到核心 Session 的适配 | 继续观察它如何转交到 CamX Session |
| CamX Session | 多 pipeline 请求接入、队列、同步、DRQ、结果聚合和 flush | 一个 Session 可以管理多个 pipeline |
| CamX Pipeline | 节点图、端口连接、buffer 协商、配置完成、请求 setup、事件上报 | 把本次请求分发给图中的启用节点 |
| Node | 所有处理节点的公共生命周期和请求框架 | 派生节点实现具体输入需求及 ExecuteProcessRequest |
| ChiNodeWrapper | 将插件式 CHI Node 接入 Node 框架 | 适配 QueryBufferInfo、SetBufferInfo、ProcessRequest 和依赖 |
| DRQ | 等待 property、metadata 和 fence，调度节点后续阶段 | 保存的是节点请求的待执行阶段 |
| MetadataPool / Property | 帧内、跨帧、跨节点的控制信息和发布通知 | 发布动作可能解除其他节点的 DRQ 依赖 |
| CSL | 用户态硬件抽象及设备、请求、fence 等接口 | 最终执行还依赖内核驱动和对应硬件或固件 |
| BufferManager / ImageBuffer | buffer 池、格式、内存句柄、引用及晚绑定 | 按生命周期与 fence 管理可访问性和复用 |
| IQ 与 tuning | 由模式、3A、Chromatix 和每帧数据计算模块参数 | IQ 参数随后被写入硬件或固件命令 |

### 1.3 图像通路和控制通路

图像通路的教学示意：

~~~text
实时预览：Sensor -> IFE -> IPE -> Preview / Video
离线处理：RAW input -> BPS -> IPE -> JPEG -> BLOB
防抖通路：IFE 图像及统计 + 时间信息 + Gyro -> EIS 变换 -> IPE/ICA 或 GPU
~~~

实际 XML 可能插入 CVP、FD、Memcpy、统计节点、多个 IPE 实例或其他插件。应结合选定的 Node ID、instance ID 和端口说明具体产品，而不是将示意图当成所有平台的固定拓扑。

控制通路则包括 AE/AWB/AF 控制、曝光与 SOF 信息、crop、EIS 变换、tuning、metadata/property 发布。这些信息通过依赖关系影响图像处理何时能够开始。

## 2 对象关系和生命周期

### 2.1 五个对象的回答框架

| 对象 | 回答的问题 | 常见生命周期 |
| --- | --- | --- |
| Usecase | 当前 stream 组合和产品场景使用哪种整体方案 | 通常跟随一次配置 |
| Feature | 一次拍照或功能请求要组织哪些输入、阶段和输出 | 功能实例可以复用；请求状态分别维护 |
| Session | 哪些 pipeline 作为一个执行和结果管理域组织 | 创建、激活或停流、flush、销毁 |
| Pipeline | 图中有哪些节点、端口、link 和 target | 描述创建、节点创建、finalize、stream on、处理请求 |
| Node | 当前图中的一个处理单元如何执行 | 初始化、协商、资源准备、每帧分阶段执行 |

一个 Framework request 可以对应多个 CHI 请求；一条 CHI 请求可以指定某个 pipeline；同一条 pipeline 请求中的一个 Node 还可能多次进入 DRQ。这里存在多种粒度，排查时需要同时记录它们之间的映射。

### 2.2 同名 Session 和 Pipeline

CHI CDK 的 `chxsession.cpp`、`chxpipeline.cpp` 是上层包装。它们通过 ExtensionModule 调用 CHI API，并持有返回的句柄。CamX 的 `camxsession.cpp`、`camxpipeline.cpp` 是核心实现。Android CameraCaptureSession 或对外设备 Session 又属于另一层。

在面试里说“Session 创建了 Pipeline”还不够。需要说明是上层包装、CHI 句柄，还是核心对象，以及在 descriptor、finalize、activate 中的哪个时点。

### 2.3 描述创建与运行时创建之间的细节

本仓库中：

1. CHI Pipeline::CreateDescriptor 调用 CreatePipelineDescriptor。
2. ChiContext::CreatePipelineDescriptor 进入 CamX Pipeline::Create，创建节点并进行输入需求协商。
3. 创建出的 CamX Pipeline 保存到 descriptor 的 `pPrivData`。
4. CHI 选择 sensor mode，构造 pipelineInputInfo。
5. Session 创建时，CreatePipelineFromDesc 通常从 pPrivData 复用对象，再完成与 Session、DRQ、sensor mode 等相关的初始化。

因此这个版本的 descriptor 创建过程已经涉及真实节点实例。把所有节点创建都推迟到 CreateSession 的说法，会漏掉 sensor mode 选择前的协商阶段。

源码：[CHI 描述创建](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/chxpipeline.cpp#L237)、[CamX 创建并保存 pPrivData](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/chi/camxchicontext.cpp#L3549)、[从描述复用 Pipeline](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/chi/camxchicontext.cpp#L3672)。

## 3 configure_streams 的完整主线

### 3.1 配置阶段的输入

至少观察以下内容：

- stream 的数量、方向、宽高、format、usage、dataspace、rotation；
- stream 是否对应 preview、video、JPEG/HEIC、RAW、input reprocess；
- operation mode、session 参数、EIS/HDR/高速模式和 OEM 设置；
- physical/logical camera、资源限制、并发及安全流；
- 可用 sensor modes、目标 FPS、需要的 crop 和 stabilization margin。

`IMPLEMENTATION_DEFINED` 需要结合 usage、dataspace 及平台规则解析内部格式。对 App 可见的 format 与实际的 NV12、UBWC 等内部布局存在不同抽象层次。

### 3.2 从 Framework 配置到 Usecase

~~~text
configure_streams
 -> HALDevice::ConfigureStreams
 -> HALDevice::CHIModuleInitialize
 -> chi_initialize_override_session
 -> ExtensionModule::InitializeOverrideSession
 -> UsecaseSelector::GetMatchingUsecase
 -> UsecaseFactory 创建相应 Usecase
 -> AdvancedCameraUsecase::SelectUsecaseConfig 或其他场景实现
~~~

选择输入包含逻辑相机类型、stream 组合、operation mode 和扩展设置。GetMatchingUsecase 返回的是 usecase 类型；后续仍需要匹配或构建具体的 ChiUsecase 描述及 pipeline 集合。

源码：[ExtensionModule 创建入口](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/chxextensionmodule.cpp#L2248)、[usecase 类型选择](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L711)。

### 3.3 从描述到可运行 Session

~~~text
选中 Usecase 或收集 Feature 所需的 pipeline
 -> 克隆描述、按 variant 裁剪、绑定 stream 与 target
 -> CHI Pipeline::CreateDescriptor
 -> CamX 创建节点和 link，进行反向 buffer negotiation
 -> 返回 PipelineInputOptions
 -> 构造 DesiredSensorMode，选择实际 sensor mode
 -> CHI Session::Create / ChiContext::CreateSession
 -> CamX Session 初始化 Pipeline、MetadataPool、DRQ
 -> Pipeline::FinalizePipeline
 -> 确定实际 buffer properties、资源及初始化数据
 -> ActivatePipeline / StreamOn
 -> 接受并执行请求
~~~

延迟创建、离线 Session、资源策略及平台路径会改变部分操作的时点。特别是离线 pipeline 的真实输入 stream 可能在第一次描述创建时还不完整，后续还需要重新检查。

源码：[CHI Session::Initialize](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/chxsession.cpp#L84)、[CamX Pipeline finalize](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxpipeline.cpp#L1876)。

### 3.4 面试追问

“configure 里完成了什么？”可以按五件事回答：验证输出合同；选择场景及图；将 stream 绑定到 target；通过协商和 sensor mode 形成可实现的尺寸格式；建立执行、资源及结果回调关系。具体硬件 acquire、stream on 和离线初始化是否延迟，再按本平台实现补充。

## 4 Usecase Feature 和 Pipeline 怎样挑选

### 4.1 Usecase 匹配

`UsecaseSelector::IsMatchingUsecase` 会比较 operation mode，并为 stream 匹配 target 的格式、方向和尺寸范围，记录已匹配关系，避免多个 stream 占用同一个匹配项。匹配成功后将 `pChiStream` 绑定到 target。拓扑中的 target 是外部输入输出合同，node/link 则描述内部实现。

本仓库的配置还支持按 variant prune。比如 EIS 类型、snapshot 类型可以裁剪节点、link 或 target。删除节点时必须保持剩余端口和连接关系一致。

源码：[stream 与 target 匹配](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L1858)、[按配置裁剪](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L1053)。

### 4.2 EIS 场景的选择

当前版本区分 `StreamConfigModeQTIEISRealTime` 和 `StreamConfigModeQTIEISLookAhead`，并与扩展设置一起决定 EISv2/v3 usecase。默认匹配路径能选到：

- `UsecaseVideoEIS2PreviewEIS2`；
- `UsecaseVideoEIS3PreviewEIS2`；
- 对特定视频尺寸选择的 `UsecaseVideo4kEIS3PreviewEIS2`。

这些名称揭示一个重要事实：同一个配置内，preview 可以走 EISv2，video 走 EISv3。于是 preview 流畅而 video 延迟或卡住，可能需要分别检查两个分支上的 EIS、IPE instance、target 和请求完成条件。

源码：[EIS usecase 挑选](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L1736)、[Kona 拓扑实例](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/oem/qcom/topology/kona/kona_usecase.xml#L17314)。

### 4.3 AdvancedCameraUsecase 的 Feature 路径

`FeatureSetup / SelectFeatures` 根据 usecase、stream 配置和功能 mask 创建功能实例。`BuildUsecase` 收集各 Feature 的 `GetRequiredPipelines`，去重，克隆所需的描述，再建立 pipeline、physical camera、Session 的映射。

请求到来后，`ExecuteCaptureRequest` 根据本次请求及输出目标决定执行的 Feature。于是“配置时创建了哪些能力”和“这一次拍照实际运行什么处理”是两个相关但不同的问题。

源码：[Feature 选择](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L5929)、[收集并构建 pipeline](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L6649)、[逐请求分发](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L5408)。

### 4.4 Feature Graph 与 CamX Pipeline 图

Feature Graph 的节点是功能实例，边表达功能之间的 buffer、metadata 与请求依赖。CamX Pipeline 图的节点是 Sensor、IFE、IPE、CHI Node 等执行节点。一个 Feature 可以使用多个 pipeline/session，一个功能图还可以包含多帧阶段。

Feature2 的 URO、FRO、stage 和 sequence 配置属于上层功能状态；DRQ 的 processSequenceId 属于某个 CamX Node 的请求执行阶段。调试时需要连接这两层映射。

## 5 Buffer negotiation 的两次遍历

### 5.1 它要解决什么问题

多个输出 stream 给定以后，需要确定每条内部 link 的尺寸、格式及布局约束，使所有节点都能完成处理。每个节点都有输入输出限制，例如缩放倍率、最大尺寸、图像对齐、EIS margin 和特定 profile 的要求。

面试时先明确区分三件事：

| 事情 | 解决的问题 |
| --- | --- |
| buffer negotiation | 这个端口需要什么尺寸、格式及对齐条件 |
| buffer 分配和晚绑定 | 何时创建容器、分配或绑定 backing memory |
| fence 同步 | 当前 buffer 何时能够安全读写或复用 |

### 5.2 关键结构

`BufferRequirement` 包含 min/optimal/max width 和 height、format、每个 plane 的 stride 与 scanline alignment。

`OutputPortNegotiationData` 为一个输出端口保存所有下游输入端口的要求，记录收到通知的数量，保存合并后的 output options 和最终 properties 指针。

`BufferNegotiationData` 还包含每个输入端口的要求、上游最终格式指针和已收到全部需求的输出端口数。

源码：[结构定义](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxnode.h#L305)。

### 5.3 反向遍历从 sink 到 source

~~~text
Preview target 1920x1080
                  |
                 IPE
                  |
            EIS / CHI wrapper
                  |
                 IFE
                  |
                Sensor
~~~

上述图按图像方向绘制，而反向协商沿相反方向传播：

1. sink 端口由外部 stream 或协商选项建立起点要求。
2. Pipeline 对 sink 节点调用 `TriggerBufferNegotiation`。
3. 一个节点只有收齐所有输出端口连接的下游要求，才能计算自己的输入需求。
4. `ProcessingNodeFinalizeInputRequirement` 根据节点能力合并输出需求，反推出各输入端口的 min/optimal/max、format 和 alignment。
5. 对内部输入端口，通过上游节点的 `BufferRequirementNotification` 继续向 source 通知。
6. 对 source 输入，形成返回给 CHI 的 PipelineInputOptions，或校验实际离线输入是否可满足。
7. 记录节点处理顺序，为后面的正向确定实际属性做准备。

对于一个输出连接多个消费者的 fan-out，需要先收齐该输出的所有下游通知；再等节点的所有输出都满足，才继续往前传播。因此只看线性链路的“最后一个节点通知前一个节点”还不够。

源码：[起点触发](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxpipeline.cpp#L1723)、[节点门槛和传播](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxnode.cpp#L5629)、[通知计数](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxnode.cpp#L5775)。

### 5.4 合并规则要讲出约束的含义

以 IPE 当前实现为例，同一个输出端口对多个下游要求做如下合并：

~~~text
合并后的 min     = 各下游 min 的最大值
合并后的 max     = 各下游 max 的最小值
合并后的 optimal = 各下游 optimal 的最大值
plane alignment  = 满足所有连接的对齐约束，IPE 此处使用 LCM
~~~

例如消费者 A 要求宽度范围 1280 至 4096、optimal=1920；消费者 B 要求 1600 至 3840、optimal=2560。合并得到 min=1600、max=3840、optimal=2560。若最小值大于最大值，就没有合法交集。

这只是端口需求合并。随后还要考虑 IPE 自身的上下采样限制、宽高比和硬件上限，才能计算上游需要提供的输入范围。不同节点有各自实现，不能把 IPE 的公式直接代替所有节点的算法。

源码：[IPE 合并与 alignment](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/hwl/ipe/camxipenode.cpp#L3023)。

### 5.5 正向遍历从 source 到 sink

反向得到的是需求范围，接下来要用实际 source 模式及上游输出，确定每个端口的最终属性：

1. 选择并传入实际 sensor mode，或提供离线输入格式。
2. 在 Pipeline finalize 中，按 source 到 sink 的顺序调用 `DetermineBufferProperties`。
3. 节点取得父节点输出的实际 ImageFormat。
4. 派生节点的 `FinalizeBufferProperties` 确定输出尺寸和格式属性。
5. 根据确定后的属性继续完成 buffer manager、初始化与资源配置；具体时点受节点和资源策略影响。

CHI 插件的对应接口是：反向阶段 `pQueryBufferInfo`，正向确定后 `pSetBufferInfo`。以 EIS bypass 节点为例，它仍然要把下游 buffer 要求传向上游，并接收最终 buffer 信息。

源码：[正向遍历](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxpipeline.cpp#L1985)、[DetermineBufferProperties](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxnode.cpp#L7115)、[CHI QueryBufferInfo 适配](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/chi/camxchinodewrapper.cpp#L1869)、[CHI SetBufferInfo 适配](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/chi/camxchinodewrapper.cpp#L2230)。

## 6 EIS margin 怎样影响协商和 sensor mode

### 6.1 空间预留是配置阶段的条件

EIS 需要在输入图像中预留可裁剪和变换的空间。输出为 1920x1080 时，上游图像可能需要更大。IPE 的输入需求计算会获取 EIS margin，增加 optimal input dimensions，按要求对齐，然后向上游传播。

这个尺寸影响链是：

~~~text
App 输出尺寸
 -> IPE 输出要求
 -> 缩放能力 + 宽高比 + EIS/FOVC margin + 对齐
 -> IPE 输入要求
 -> CHI/EIS、IFE 等节点的输入要求
 -> PipelineInputOptions
 -> DesiredSensorMode
 -> 实际 sensor mode
~~~

源码：[IPE 的 EIS margin 处理](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/hwl/ipe/camxipenode.cpp#L3314)。

### 6.2 必须区分 margin 的分母

设 m_in 是以输入尺寸为分母的总预留比例，则理想化地：

~~~text
Wout = Win × (1 - m_in)
Win  = Wout / (1 - m_in)

以输出为分母的扩大量 m_out = 1/(1-m_in) - 1
Win = Wout × (1 + m_out)
~~~

当前 EISv3 代码确实把 margin 从输入口径转换为输出口径，再发布 margin request。IPE 按输出口径增加输入尺寸。

教学例：输出 1920x1080、输入口径总 margin=10%，理想输入约为 2133.33x1200；再考虑该处的 4 对齐，宽度约为 2136。实际还受整数处理、FOVC、宽高比、节点和 sensor 限制影响。这里的 10% 是总预留示例，并不代表左右各 10%。

源码：[EIS margin 口径转换](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L4967)。

### 6.3 四个空间量

- sensor mode crop：当前 sensor readout 在像素阵列中的区域；
- App crop / digital zoom：请求想保留的视场；
- stabilization margin：为了防抖需要留出的空间；
- 硬件输入尺寸和坐标域：IFE、IPE、ICA 实际使用的图像区域及定义域。

最终可见 FOV 由这些处理共同决定。黑边、裁剪跳变、EIS 打开后变糊，需要检查 margin 是否足够、输入是否被放大、变换定义域是否正确，以及 crop 是否被重复应用。

## 7 Renegotiation 的实际实现

### 7.1 本仓库中的 renego 指什么

当前 `Pipeline::RenegotiateInputBufferRequirement` 是一个明确的格式回退路径：

~~~text
第一次需求协商失败
 -> 重置所有节点的协商通知计数
 -> 对 sink 节点尝试 SwitchNodeOutputFormat(NV12)
 -> 清空此前记录的 ordered nodes
 -> 从 sink 重新 TriggerBufferNegotiation
 -> 重新得到输入需求与节点顺序
~~~

其中 SwitchNodeOutputFormat 仅在适用条件下修改 stream 的内部格式：该 sink 是 IMPLEMENTATION_DEFINED，并且当前内部格式为 UBWC。它同时调整相关 gralloc usage、stream 信息及最终输出 properties 中的格式。显式指定的任意 YUV/RAW 格式不会因为这个函数调用就全部变成 NV12。

源码：[renego 主体](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxpipeline.cpp#L3569)、[格式回退条件与 usage 更新](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxnode.cpp#L7409)。

### 7.2 两个触发入口

第一处在 `Pipeline::CreateNodes`：从 sink 开始的协商返回失败，调用 renego，日志会出现 retrying with NV12。

第二处在 `CheckOfflinePipelineInputBufferRequirements`：离线图的真实输入信息后来才完整，重新检查 source input 的尺寸需求；失败后调用同一回退过程。本版本 source 检查中包含“实际输入超过 max requirement，且输出含 UBWC”的分支。

这些入口说明：本仓库里的 renego 主要发生在创建和离线输入校验阶段，不能将该函数解释成任何运行时尺寸变化都会自动调用的通用热更新机制。

源码：[创建阶段触发](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxpipeline.cpp#L1739)、[离线输入复查](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxpipeline.cpp#L1830)、[source 需求检查](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxnode.cpp#L5568)。

### 7.3 为什么格式改变可能让需求可满足

IPE 针对 UBWC 和其他格式使用不同的缩放能力限制。某个实际输入与目标输出组合在 UBWC 下可能超出支持范围，回退 NV12 后，重新计算的可行输入范围可能覆盖实际输入。

回退有代价：布局、带宽及缓存行为改变，不能只修改一个枚举。应核对 producer/consumer、usage、plane layout、stride、scanline、内存映射、硬件 IO 格式及 buffer 生命周期是否一致。

### 7.4 与其他变化的区别

| 操作 | 主要修改对象 | 是否等于本版本 renego |
| --- | --- | --- |
| 每帧 crop 更新 | 每帧控制与处理窗口 | 需要按节点支持处理 |
| sensor mode 切换 | readout、时序、尺寸、能力及模式配置 | 需要模式切换机制及上下游一致性 |
| stream reconfigure | 对外 stream 合同和整体图配置 | 通常涉及旧请求收敛和图/资源重建 |
| 此处 renego | 适用输出格式回退及需求重算 | 就是上述具体函数路径 |

回答“为什么要重置计数？”时，指出上一轮 numInputPortsNotification、numOutputPortsNotified 及 ordered nodes 已经记录过传播过程。若直接再通知，节点可能无法正确识别收齐需求，或重复加入处理顺序。sink、sink-no-buffer 和 loopback 端口还要按规则恢复通知初值。

源码：[ResetBufferNegotiationData](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxnode.cpp#L7490)。

## 8 Sensor mode 的选择和落地

### 8.1 mode 是一组物理采集条件

sensor mode 通常包含 readout/crop、宽高、FPS、bit depth、binning、HDR 能力、输出 stream 及其时序信息。选择 mode 会影响视场、采样质量、曝光/帧时长限制、滚动快门时间、MIPI 数据量和后续 ISP 负载。

App 请求 1080p 只约束最终输出，不能直接推出 sensor 必须读出 1920x1080。

### 8.2 当前主选择路径

CHI `Pipeline::CreateDescriptor` 取得 PipelineInputOptions 后，选择输入需求项，填入：

- optimal/min/max width 和 height；
- usecase 最大 FPS；
- HDR、Normal、FastShutter 等能力；
- forceMode 调试选择；
- 可选的 sensor mode pick hint，包括允许后级 upscale 时的尺寸提示。

之后调用 `ChxSensorModeSelect::FindBestSensorMode`。实时 pipeline 将选中 mode 写进 pipelineInputInfo.sensorInfo，创建 Session 时传给 CamX。

另有 `UsecaseSelector::GetSensorModeInfo` 一类辅助路径，它会从 stream 尺寸构建需求。讲解具体产品时应先确定实际命中的调用点。

源码：[主调用与 DesiredSensorMode 构造](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/chxpipeline.cpp#L305)、[辅助路径](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L2180)。

### 8.3 FindBestSensorMode 的策略

1. 取得 physical camera 的全部 modes。
2. 根据 desired FPS/caps 选择 HFR、HDR、QuadCFA、FastShutter 或普通 video/preview 的模式选择策略。
3. 依据 ModeSelectTable 决定启用哪些比较条件。
4. 倒序遍历 modes，逐项检查 FPS、宽高、宽高比、能力等条件，同时更新当前最佳分辨率和宽高比记录。
5. 没有正常匹配时，进入 FindClosestMode 回退。
6. 有合法 forceMode 时，走强制选择路径。

该策略是引用实现，不是统一打分器。当前普通 FPS 比较使用绝对差小于 0.5；宽高条件在 max 等于 optimal 时允许候选大于等于 optimal；分辨率和宽高比比较还会依赖遍历过程中保存的最佳值。HFR 门槛常量在此版本为 90，但不能据此定义所有产品的高速模式。

源码：[策略表及辅助判断](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/chxsensorselectmode.cpp#L25)、[选择循环与回退](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/chxsensorselectmode.cpp#L472)。

### 8.4 教学候选表

假设图的协商需求约为 2136x1200、30 FPS、Normal，候选如下：

| mode | 输出 | 主筛选时的考虑 |
| --- | --- | --- |
| A | 1920x1080 30 FPS | 宽高不足，不能满足上述 optimal |
| B | 2304x1296 30 FPS | 尺寸、比例及能力符合时是合理候选 |
| C | 4000x3000 30 FPS | 虽然更大，还要看比例、负载和策略条件 |
| D | 2304x1296 60 FPS | 本版本启用的 FPS 比较可能将其滤掉，后续仍有回退策略 |

这些是教学假设，不对应仓库中某个具体 sensor 的真实 mode 表。

### 8.5 模式如何落到 SensorNode

选中 mode 后，CamX 在 finalize 阶段传播 sensor mode 信息；SensorNode 使用当前 resolution index 查找分辨率配置、时序、读出、PDAF 和 tuning 等信息。在每帧执行中，SensorNode 结合控制数据准备曝光、gain、frame length 等更新并通过底层接口提交。

需要能解释以下近似关系，并强调单位和驱动定义：

~~~text
line_time ≈ line_length / 有效时序像素时钟
frame_duration ≈ frame_length_lines × line_time
exposure_lines ≈ exposure_time / line_time
~~~

readout time、frame duration 与曝光时间是不同量，long exposure、HDR 和 blanking 会改变约束。MIPI 传输时钟也不能直接代替所有 sensor timing 中的像素时钟。

源码：[SensorNode 的模式与时序数据](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/sensor/camxsensornode.cpp#L1198)、[逐请求执行](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/sensor/camxsensornode.cpp#L1877)。

## 9 Session 和请求进入 CamX 的过程

### 9.1 Session 管理什么

CamX Session 是 pipeline 请求接入、结果管理和执行资源协调的域。它管理 pipeline 集合、请求队列、线程任务、元数据池关系、结果 holder、in-flight 请求、同步、DRQ 以及 flush/recovery 状态。

一个 CHI PipelineRequest 中可以带多条 capture request，分别指向 Session 中的 pipeline handle。Session 先把 handle 转换为自己的 pipeline index，再进行请求接入。多 pipeline 的同步和 batching 会影响内部请求打包方式。

源码：[Session::ProcessCaptureRequest](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxsession.cpp#L2403)。

### 9.2 接入和执行是两个阶段

~~~text
上层 Usecase / Feature
 -> ExtensionModule::SubmitRequest
 -> CHI context SubmitRequest
 -> CHISession / CamX Session::ProcessCaptureRequest
       校验状态、处理输入元数据和 acquire fence
       分配内部 requestId、建立映射和 metadata slot
       处理 batching、同步及接入背压
       EnqueueWait + PostJob
 -> 线程池 Session::ProcessRequest
       取队列请求、建立 result holder
       OpenRequest，准备 CSL 请求关系
       SetupRequestData
 -> Pipeline::ProcessRequest
       完成启用节点的 SetupRequest
       AddDeferredNode(requestId, node, NULL)
       DispatchReadyNodes
 -> Node::ProcessRequest / 派生 ExecuteProcessRequest
~~~

Session 接入路径可以因为队列或 in-flight 限制而等待；节点等待 metadata/fence 的主要机制则是声明 DRQ 依赖。应分别测量接入背压、DRQ 等待、线程池等待及硬件处理的时间。

源码：[接入队列和 PostJob](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxsession.cpp#L3275)、[Session worker](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxsession.cpp#L3870)、[Pipeline 分发](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxpipeline.cpp#L1348)。

### 9.3 至少区分四种编号

| 编号 | 用途 |
| --- | --- |
| Framework frame_number | 对外 request/result 的匹配身份 |
| CHI frameNumber | CHI 上层提交的请求编号，可能由功能层重新组织 |
| CamX 内部 sequence / pipeline requestId | 队列、metadata slot、Node 请求及 batching 的管理 |
| CSLSyncID | 底层请求与异步事件、同步链路之间的关联 |

当前 Session 会用内部 sequence 替换接入请求中的 frameNumber，以应对上层稀疏编号；pipeline 的 requestId 还按自己的 batching 规则生成。Framework 原始编号被保存用于返回映射。

日志里两个相同数字未必表示同一层身份；不同数字也未必是错帧。需要先建立 camera、session、pipeline 和各级 frame ID 的映射，再解释 metadata/fence 对应哪一帧。

源码：[内部编号和 requestId 分配](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxsession.cpp#L2693)。

### 9.4 结果怎样返回

图像完成、metadata 完成、partial metadata、SOF/shutter 和错误事件分别从 Node/Pipeline 上报到 Session。Session 使用结果 holder 和返回条件聚合结果，通过 CHI callback 返回 Usecase/Feature；上层完成内部请求到 Framework 请求的对应及结果合并，再调用 Framework 回调。

对外一个 frame 可以有多次 result 回调。buffer、partial metadata 和最终 metadata 的到达时点可以不同。SHUTTER 提供曝光开始时间；buffer release fence 表示消费者可安全使用 buffer 的同步点。具体顺序应遵守 HAL 版本合同及每条 stream 的要求，错误路径另按状态处理。

源码：[Session 结果处理入口](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxsession.cpp#L3350)、[Usecase 结果回调](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L3786)、[Camera3 result 合同](https://source.android.com/reference/hal/structcamera3__capture__result)。

## 10 Node 生命周期和请求执行

### 10.1 初始化阶段

不同派生节点的具体工作不同，可以沿着这些接口阅读：

| 阶段 | 代表接口及工作 |
| --- | --- |
| 创建 | 根据 Node ID、instance ID、property 创建对应节点 |
| 初始化 | ProcessingNodeInitialize，识别能力、profile、端口及公共资源需求 |
| 反向协商 | ProcessingNodeFinalizeInputRequirement，计算输入要求 |
| finalize | FinalizeInitialization，接入 Session/DRQ、metadata、选定模式等数据 |
| 正向属性确定 | DetermineBufferProperties / FinalizeBufferProperties |
| 创建后的准备 | PostPipelineCreate，完成设备、命令及算法等资源准备，部分路径可异步 |
| acquire / stream on | 按节点及资源策略申请并激活所需设备和链路 |
| 请求执行 | SetupRequest、ProcessRequest、ExecuteProcessRequest |
| 结束与销毁 | fence/metadata/request done、stream off、flush、release |

初始化完成、设备 acquire 完成、stream on 完成和第一帧输出是不同的里程碑。冷启动分析应分别计时。

### 10.2 Node 基类负责的工作

`Node::ProcessRequest` 从 Pipeline 取得当前 CaptureRequest 和本帧 active ports，准备 tuning 输入，处理内部 deferred buffer 依赖，按需绑定输入输出 backing buffer，检查 flush/错误状态，再调用派生 `ExecuteProcessRequest`。

派生节点返回的 NodeProcessRequestData 可以包含多个 DependencyUnit。DRQ Worker 会逐个重新登记，恢复时传回对应 processSequenceId、bindIOBuffers 和 internal 标记。

源码：[Node::ProcessRequest](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxnode.cpp#L1681)、[DRQ Worker](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxdeferredrequestqueue.cpp#L285)。

### 10.3 四种完成信号

- 一次 ExecuteProcessRequest 返回：当前 CPU 调用结束，可能仍有后续依赖或硬件工作。
- NodeComplete property 发布：用于特定节点间或跨帧执行依赖；EIS 在算法阶段即可提前发布。
- metadata done：该节点或 pipeline 的结果元数据准备状态。
- buffer fence / request done：相应图像处理和请求资源达到完成条件。

面试追问“为什么日志显示执行完成仍然卡帧？”应从这几类完成条件的差别回答，再检查剩余输出、metadata、fence、Feature 阶段及结果 holder。

### 10.4 CHI Node 的插件接入

插件通过 CHI Node callbacks 暴露创建、查询 buffer、设置 buffer、处理请求、发布 tag 列表等接口。ChiNodeWrapper 是 CamX Node 派生类，它负责把 CamX 的数据和依赖转换成 CHI 结构，再把插件返回的依赖转换回来。

EISv2/v3 的算法节点由这条路径接入；IPE 是直接实现 ExecuteProcessRequest 的硬件节点。两者都参与同一套 pipeline、buffer 和依赖框架。

## 11 DRQ 和 metadata 的协作

### 11.1 DRQ 保存的是执行阶段

一条等待记录包含 Node 指针、pipeline 关系、requestId、processSequenceId、buffer 绑定标记，以及 property、buffer fence、CHI fence 的总数和完成计数。

同一个 dependency unit 内使用 AND 条件：各类依赖全部满足才能 ready。多个 dependency unit 分别登记，是独立的待恢复阶段。sequenceId 本身并不会自动建立任意两个阶段之间的时间顺序，节点需要声明真实依赖。

### 11.2 属性事件的索引

属性依赖的 key 主要由目标 requestId、目标 pipelineId、dataId 组成；fence 依赖以 fence 指针建立相应 key。一个 key 对应多个等待者，所以一次发布可能解除多个节点或请求阶段的条件。

DRQ 的 property offset：
~~~text
negate=false：目标请求 = 当前请求 - offset
negate=true ：目标请求 = 当前请求 + offset
~~~
小于等于零的目标会被处理到第一有效请求。阅读跨帧逻辑时还要考虑 flush 后的有效请求范围。

### 11.3 已发布数据与通知之间的竞态

AddDeferredNode 会在登记前筛掉已经发布的属性、已经 signal 的输入 fence。metadata 查询还核对 slot 的 requestId，防止把循环池里另一个请求的数据当成当前目标。

DRQ 登记和 metadata 发布通知通过锁协调，避免“查询时尚未发布、登记时事件已过去”导致永久等待。当前 Linux Mutex 使用递归 mutex，因此看到同一调用链多次 Lock 不能直接断言死锁；仍应分析不同锁之间的顺序和跨线程回调。

源码：[GetUnpublishedList](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxdeferredrequestqueue.cpp#L1145)、[订阅者发布锁](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxmetadatapool.cpp#L572)、[递归 mutex](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/osutils/camxosutilslinux.cpp#L1649)。

### 11.4 更新和 dispatch 的时点

Property/metadata 回调主要更新等待记录。常见 Node::WriteDataList 路径会在一批写入后统一 dispatch；buffer/CHI fence 回调也会触发相应调度。ready 之后还要 PostJob，线程池实际开始执行可能更晚。

如果 property 已满足但节点仍未执行，按顺序检查：
~~~text
依赖计数满足 -> 入 ready -> dispatch -> PostJob 成功 -> worker 开始 -> Node 锁/实际执行
~~~

## 12 EISv2 和 EISv3 的完整对比

### 12.1 输入 输出和职责

EIS 输入包含图像时序、曝光信息、gyro、crop、sensor/镜头参数以及相关校准和 tuning。输出通常是 perspective/grid 等变换和对齐信息，供 IPE 的 ICA 或 GPU 等模块使用。

当前两个节点都可以作为 bypass 节点，让图像 buffer 沿选定输入继续向下游流转，同时发布控制变换。插件的 CPU 回调完成，不代表后续 warping 或输出 buffer 完成。

空间上要关注 transform 的定义域、输入输出分辨率、sensor orientation、gyro 坐标、crop、margin、LDC 以及多摄 SAT。时间上要关注 camera 与 gyro 的时间基准、单位、曝光窗口和 rolling-shutter readout。

### 12.2 本版本的阶段对照

| 阶段 | EISv2 | EISv3 |
| --- | --- | --- |
| seq0 | 等时间戳、曝光、帧时长等；建立前帧顺序依赖 | 等上述 metadata 和相关输入 fence；建立前帧顺序依赖 |
| seq1 | 申请 gyro 数据，登记 CHI fence 和 crop 等依赖 | 同类动作 |
| seq2 | 执行算法并发布当前输出变换，解除顺序依赖；登记输入 buffer fence 后准备 seq3 | 执行算法并发布当前槽位的中间结果，解除顺序依赖，提前通知 metadata done；登记 N+lookahead 的结果依赖 |
| seq3 | 输入 buffer ready 后进行 bypass 收尾 | 读取 N+lookahead 中间结果，向 N 发布最终 ICA 元数据并 bypass |
| 停录特别路径 | 按本节点和上层结束机制处理 | seq=-1 处理仍等待未来结果的尾部请求 |

**EISv2 也有 seq3。** 本仓库在 seq2 后额外等待 input buffer fence，以避免 IFE delayed buffer done 带来的下游问题。它的 seq3 和 EISv3 的未来帧结果等待含义不同。

EISv2 的 m_lookahead 在此实现中初始化为 0。EISv3 的默认 frame delay 常量是 15，后续会结合 Chromatix、分辨率、FPS 和 override 设置更新。因此实际调试应读取运行时值，前文 L=2 仅为教学示例。

源码：[EISv2 阶段](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/eisv2/camxchinodeeisv2.cpp#L3231)、[EISv2 的 seq3 fence](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/eisv2/camxchinodeeisv2.cpp#L3400)、[EISv3 阶段](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L3750)。

### 12.3 Gyro 异步等待

SetGyroDependency 根据该帧的时序计算 gyro 时间窗口，创建内部 CHI fence，把窗口和 fence 交给 NCS。EIS 返回后，wrapper 将 fence 依赖传入 DRQ。数据请求完成后，CSL fence 回调解除等待；当前依赖组中的 crop 等其他条件也满足时，worker 才以 seq2 再次调用 EIS。

CHI fence callback、buffer fence 和 metadata 发布是三种事件来源。gyro 超时、输入图像未完成、未来 tag 缺失，要分别定位对应的生产者。

### 12.4 EISv3 中间槽位和最终图像编号

以 N=100、L=2 为例：
~~~text
100 seq2 -> 中间 Tag[100] 发布 -> 100 等待 Tag[102]
101 seq2 -> 中间 Tag[101] 发布
102 seq2 -> 中间 Tag[102] 发布
                         |
                         -> DRQ 唤醒 100 seq3
100 seq3 -> 读取 Tag[102] -> 发布最终 ICA 参数[100]
                         -> IPE/GPU 处理图像[100]
~~~

UpdateMetaData 使用当前执行请求号写中间 tag；PublishICAMatrix 在正常路径读取 requestId+lookahead，然后将最终参数写回当前 requestId。这个偏移是框架使用前视结果的约定，不能看到槽位不同就直接判定错帧。

源码：[中间结果写入](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L4632)、[未来结果读取和当前帧发布](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L4645)。

### 12.5 为什么没有形成前后帧互等

seq0 的 sequentialExecutionNeeded 被 wrapper 转换为对前一请求 NodeComplete 的依赖。EIS 在 seq2 设置 satisfySequentialExecutionDependency，wrapper 立即发布当前请求的 NodeComplete，后面的帧就可以继续进入算法阶段。

于是存在两条进度：
~~~text
算法顺序进度：100 seq2 -> 101 seq2 -> 102 seq2 -> ...
最终输出进度：Tag[102] -> 100 seq3；Tag[103] -> 101 seq3；...
~~~

如果错误地把释放顺序依赖推迟到 seq3，N 会等 N+L，N+1 又等 N 完成，就可能形成依赖环。当前代码通过 seq2 的提前释放打破这个环。

源码：[wrapper 建立和解除顺序依赖](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/chi/camxchinodewrapper.cpp#L2579)。

### 12.6 停录尾帧的收敛

EISv3 注册 canDRQPreemptOnStopRecording。Session 识别 EOS 后设置抢占并 dispatch；DRQ 对符合条件的等待移除依赖，将恢复 sequence 改为 -1。EIS 在该路径按条件排出算法尾部结果、复制结果或使用默认变换，再发布给下游。

代码还检查输入 fence，避免对尚未完成的输入过早做 bypass。当前 EOS 代码对后续 preview-only 请求和 stream reconfigure 有特定假设，应按实际产品调用流程验证，不能只设置一个 tag 就认为整个收尾过程已完成。

源码：[Session 停录入口](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxsession.cpp#L3024)、[DRQ 改为 seq=-1](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxdeferredrequestqueue.cpp#L1909)、[EISv3 尾帧处理](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L3450)。

## 13 IPE Node 的配置和每帧流程

### 13.1 IPE 的位置

IPE 是 YUV 域处理的重要硬件节点，按平台/profile 组合缩放、ICA 几何变换、空间/时域降噪、颜色与局部对比度、锐化等模块。实际模块顺序和能力应查对应 Titan pipeline 与 IQ 实现。

IFE、BPS 和 IPE 的常见分工：IFE 接实时 sensor 输入并产生图像和统计；BPS 用于 Bayer 输入处理等路径；IPE 接收来自 IFE、BPS 或其他节点的图像，执行后处理。JPEG 编码由对应 JPEG 节点完成。

需要区分“Feature2 的 IPE 功能描述”和“CamX 的 IPENode”。前者描述功能的 session/pipeline/port，后者实际准备并提交 IPE 硬件请求。

### 13.2 配置阶段读哪些函数

- ProcessingNodeInitialize：节点属性、profile、stabilization type 和能力。
- ProcessingNodeFinalizeInputRequirement：根据输出要求反推输入范围。
- FinalizeBufferProperties：根据实际输入确定输出属性。
- PostPipelineCreate、SetupDeviceResource、AcquireDevice：设备和相关初始化资源。
- CreateIPEIQModules、CreateFWCommandBufferManagers：IQ 模块和固件命令资源。
- GetEISMargin、GetStabilizationMargins：连接 EIS 空间要求及实际 margin。

同一个 IPE 类可以有多个 instance。日志定位需要同时包含 pipeline、instance、profile 和输入输出 port，才能区分 preview、video、snapshot 或多 pass。

### 13.3 请求阶段

在启用 IPE dependencies 的常见路径中：

~~~text
seq0:
  SetDependencies
    -> 前一个请求的 NodeComplete
    -> AEC/AWB 控制、IFE/BPS 输出控制
    -> crop、ADRC、GeoLib、多摄信息
    -> ICA/EIS/SAT/LDC 等变换依赖
    -> late binding 模式下的输入 fence
  返回，并指定 seq1 和 bindIOBuffers

seq1:
  读取 metadata、tuning、crop 和 ICA 变换
    -> 获得本请求 Packet 和 CmdBuffer
    -> 设置图像地址、输入输出 IO、fence 和 batch 数据
    -> IQ 模块计算和固件 payload 准备
    -> 配置 striping、clock/bandwidth 等参数
    -> Commit command buffers 和 Packet
    -> GetHwContext()->Submit(...)
  返回后，等待异步硬件完成及 fence/结果事件
~~~

当前 SetDependencies 即使没有普通 property 依赖，也显式登记一次 seq1，并设置 hasIOBufferAvailabilityDependency。其意图是让实际处理阶段以约定 sequence 和所需 buffer 绑定状态进入。

若配置关闭 dependencies 或存在 pending buffer，ExecuteProcessRequest 中还有路径调整，因此 seq0/seq1 的解释要带上设置条件。

源码：[IPE ExecuteProcessRequest](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/hwl/ipe/camxipenode.cpp#L6042)、[SetDependencies](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/hwl/ipe/camxipenode.cpp#L8863)、[强制登记 seq1](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/hwl/ipe/camxipenode.cpp#L9032)、[提交硬件](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/hwl/ipe/camxipenode.cpp#L6840)。

### 13.4 IPE 怎样消费 EIS 结果

SetICADependencies 会按运行配置声明 reference 相关依赖，并通过 SetPortLinkICATransformDependency 建立端口相关的 SAT/EIS/LDC 变换依赖。UpdateICADependencies 则在处理阶段读取和组织实际数据。

本版本 EIS 的 ICA 输出还使用 port-specific metadata。检查 tag 数值之外，还要检查输出端口、link 映射、发布集合、当前 instance 的 stabilization type 和 transform 定义域。某个普通 metadata dump 中存在“同名 tag”，不足以证明目标 IPE 输入端口依赖已经被满足。

源码：[ICA 依赖建立](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/hwl/ipe/camxipenode.cpp#L9908)、[EIS 发布 port-specific metadata](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L4720)。

### 13.5 Packet CmdBuffer 和硬件完成

CmdBuffer 保存命令和参数，Packet 组织命令引用、图像 IO 与同步关系，Submit 将请求交给底层执行。提交成功只说明请求被接受，图像处理结果还依赖异步执行和 fence。

IPE timeout 的定位顺序可以是：先确认是否真正 Submit，再核对输入 fence、IO 地址与布局、striping/固件参数、clock/BW、底层错误以及输出 fence。若根本没有 Submit，应回到 seq1 调度和 CPU 侧准备路径。

## 14 Feature2 如何组织多帧和多 Pipeline

### 14.1 本仓库中的接入

AdvancedCameraUsecase 可以创建 Feature2Wrapper，将旧的 Feature 接口接到 Feature2 系统。Wrapper 为上层请求准备 UsecaseRequestObject，并把功能图的结果适配回 Usecase。

FeatureGraphManager 在处理请求时调用 graph selector 的 pSelectFGD，根据请求相关信息选择功能图描述，然后创建或复用本请求的图并执行。

选择条件在 OEM graph selector 中可见，包括 capture intent、scene mode、noise reduction、camera 类型、vendor hint 和 operation mode 等。仅设置一个降噪模式并不意味着所有产品都会进入同一个 MFNR 图，仍取决于选择表和裁剪规则。

源码：[Feature2 接入](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chifeature2/chifeature2wrapper.cpp#L497)、[FGM 逐请求选图](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chifeature2/chifeature2graphmanager.cpp#L359)、[OEM selector](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/oem/qcom/feature2/chifeature2graphselector/chifeature2graphselector.cpp)。

### 14.2 组件和状态

| 概念 | 用途 |
| --- | --- |
| FGD | Feature Graph Descriptor，定义功能实例及连接 |
| FGM | 图的选择、创建、请求映射和回调协调 |
| FeaturePool | 功能实例的组织与复用 |
| URO | 上层 usecase 请求的输入输出和应用设置等上下文 |
| FRO | 某个功能处理请求的状态、阶段及依赖信息 |
| Stage descriptor | 声明本功能的阶段、session/pipeline 与端口依赖 |
| TargetBufferManager | 组织目标 buffer/metadata 的状态、引用、获取与通知 |

常见 FRO 状态包括 Initialized、InputResourcePending、ReadyToExecute、Executing、OutputResourcePending、OutputNotificationPending、Complete，错误及 flush 还有相应分支。它们用于描述功能级进度，不等同于 DRQ 的 ready/deferred 队列状态。

源码：[Feature2 请求状态推进](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chifeature2/chifeature2base.cpp#L241)。

### 14.3 MFNR 的示例

概念性处理链：
~~~text
多帧 RAW / YUV 及对应 metadata
 -> 选帧、参考帧和配准信息
 -> Prefilter
 -> Blend 初始化和循环
 -> Postfilter
 -> 后续颜色/缩放/JPEG 等处理
 -> 合并为 Framework 的拍照结果
~~~

当前 MFNR descriptor 中可以看到 Prefilter、BlendInit、BlendLoop、PostFilter 以及 full/DS4/DS16/DS64 等端口之间的依赖连接。循环阶段及图裁剪由功能实现控制，具体帧数取决于请求、能力和策略。

Feature2::IPE 的描述则是一个更小的例子：一个名为 IPE 的 stage 指向 IPEYUVTOHAL Session 和 ZSLSnapshotIPEYUVTOHAL pipeline。由此可以直接看出功能层与 CamX 节点层之间的层次关系。

源码：[MFNR descriptor](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/oem/qcom/feature2/chifeature2graphselector/chifeature2mfnrdescriptor.cpp)、[IPE feature descriptor](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/oem/qcom/feature2/chifeature2graphselector/chifeature2ipedescriptor.cpp)。

### 14.4 多帧面试必须补充的内容

一个 App still request 可能对应多帧采集和多条内部处理请求。必须保存各帧图像与当帧曝光、gain、AWB、时间戳和 tuning 等信息的关联；保留选定输入的引用直到所有消费者结束；处理失败、flush 或被跳过的阶段时释放对应依赖；最终只按 Framework 合同返回匹配该请求的输出和 metadata。

算法融合细节可以按自己的经验展开，但功能编排、buffer/metadata 配对及所有权收敛应能讲清。

## 15 Buffer Fence 和性能分析

### 15.1 三层 buffer

外部 Framework stream buffer 由对外合同管理。CHI usecase/feature 还可能维护内部 RDI、YUV、FD 和 metadata 队列。CamX 节点及 link 使用 ImageBuffer、ImageBufferManager 和相关 memory pool 管理内部数据。

同一帧在不同层可以有不同容器或视图。bypass、in-place 和共享 buffer 可以避免复制，但会增加引用及 fence 的管理要求。

### 15.2 acquire release 和内部 fence

acquire fence 表示生产者先前的使用何时结束；HAL 在安全访问该 buffer 前必须满足对应同步条件。release fence 随返回 buffer 提供给下游消费者。内部节点间 fence、CSL fence 和 CHI fence 还承担图内处理及异步数据请求的同步。

fence= -1 表示无需等待对应 fence。错误路径要正确归还 buffer 和 fence 的责任，避免 FD 泄漏、双重 close、过早复用和未等待输入就访问。buffer 的缓存操作还应服从其内存类型和访问主体的要求，mutex 或 fence 本身不能替代所有 cache coherency 操作。

来源：[Camera3 stream buffer 合同](https://source.android.com/reference/hal/structcamera3__stream__buffer)。

### 15.3 late binding 与 negotiation 的关系

negotiation 确定尺寸与格式约束；ImageBuffer 容器和 backing memory 的建立可以采用不同策略。启用 late binding 后，容器可能已经存在，但真实内存绑定延迟到节点确实需要访问时。DRQ 的 hasIOBufferAvailabilityDependency 用于要求恢复执行前完成绑定。

晚绑定有助于减少长等待期间占用的内存，尤其在 EISv3 前视、多帧和离线并发时。它也要求节点准确声明何时需要 buffer，避免过早绑定或在未绑定时访问。

### 15.4 会做三个数量级估算

以紧凑的 8-bit NV12 为教学估算，不计 stride、scanline padding、压缩元数据和额外参考帧：

~~~text
单帧 1920x1080 ≈ W×H×1.5 = 3.11 MB
单帧 3840x2160 ≈ 12.44 MB
12 个 4K buffer ≈ 149.30 MB，约 142.38 MiB

4K60 一次完整读 + 一次完整写
≈ 12.44 MB × 60 × 2
≈ 1.49 GB/s
~~~

实际还有多 pass、参考/DS buffer、多个 stream、cache、UBWC 和硬件访问模式。UBWC 的实际压缩收益依赖内容和配置，不能把示例比率当成固定常数。

稳态下，可用 in-flight 数量约为 FPS×平均停留时间的关系做第一轮估算。例如 30 FPS、平均停留 200 ms，大约对应 6 个在途帧；还要考虑突发、不同资源的持有区间和安全余量。吞吐量、单帧延迟和内存占用需要一起分析。

### 15.5 优化方案怎样回答

先量化瓶颈，再选择方案。CPU 调度慢看 worker 和锁，DRQ 等待长找生产者，硬件超时看 IO/带宽/固件，内存高看 buffer depth、引用、前视帧数、复制和晚绑定。

降低分辨率、减少 EIS lookahead、改变格式、减少 pass、缩短内部队列或降低时域降噪强度，都有图像质量、稳定性、功耗或延迟的代价。面试回答应包括测量指标、修改点和回归场景。

## 16 3A Metadata 和多摄的必要基础

### 16.1 3A 是跨帧反馈环

统计节点接收 IFE 等模块产生的统计数据，AE/AWB/AF 算法结合模式、ROI、历史状态和调校信息，生成后续控制或处理参数。SensorNode、IFE、IPE 等节点消费相应控制。统计帧号、控制发布帧号和控制真正作用的 sensor 帧号之间存在处理及生效延迟，具体看 pipeline delay 和属性 offset。

~~~text
图像/统计[N]
 -> StatsParse / StatsProcessing / AWB / AF
 -> 算法决策及控制发布
 -> Sensor / IFE / IPE 等后续请求消费
 -> 新的图像与统计
~~~

亮度振荡、曝光不生效、AF 卡住和 EIS 时序异常可能沿这个反馈环互相影响。应检查实际曝光、gain、frame duration 与 timestamp，而不仅是 App 提交的设置。

### 16.2 Metadata 的几个层次

| 数据 | 典型用途 |
| --- | --- |
| Static metadata | 对外报告能力、尺寸、格式和控制范围 |
| Session 参数或 usecase 数据 | 配置级 FPS、模式、EIS 尺寸或 margin 等 |
| Per-frame input | App/上层请求输入控制 |
| Per-frame result/internal | 节点生产的实际控制、处理结果及内部属性 |
| Vendor tag | 厂商定义的信息合同，可能用于上层控制或内部协作 |
| Port-specific metadata | 与具体图像端口/link 相关的数据，如变换链 |

vendor tag 并不等于“所有节点天然可见且无需依赖”。需要确认它在哪个 pool/section、由谁发布、对应哪个 request、哪些消费者订阅或等待，以及数值与结构体布局是否一致。

Android 的 AE、AF、AWB 还有状态与 trigger 合同。自动模式下应在结果中反馈真实应用的控制值；手动模式下需要按支持范围处理 App 控制。回答算法问题时，将算法策略、HAL 状态机和 sensor 寄存器生效过程分开说明。[3A 状态与模式](https://source.android.com/docs/core/camera/camera3_3Amodes)、[Metadata 与控制](https://source.android.com/docs/core/camera/camera3_metadata)

### 16.3 sensor modes 与对外 stream 能力

ChiContext::EnumerateSensorModes 从 ImageSensorModuleData/ImageSensorData 的 resolution 数据建立 CHI mode 信息，包括输出、crop、能力、stream 的 VC/DT、lane 等。Framework 的 available stream configurations 则是对外允许的输出合同，并不是 sensor modes 的逐项复制：图像处理和缩放允许一个 readout mode 服务多个输出尺寸，合法组合还受硬件和性能限制。

配置级目标 FPS 在 ExtensionModule 中还会结合 session 参数、operation mode 和设置得到。每帧通过 frame length 调节帧率，与配置阶段在候选 mode 中选择，属于不同机制。

源码：[mode 枚举](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/chi/camxchicontext.cpp#L240)、[配置 FPS 处理](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/chxextensionmodule.cpp#L2351)。

### 16.4 多摄至少能回答四件事

1. logical camera 如何映射到多个 physical camera，各自有哪些 mode 和 pipeline。
2. 哪个相机是当前 master，何时激活或切换其他实时链路。
3. 时间戳、曝光、FPS、3A 和请求同步怎样协调。
4. SAT/对齐、crop 和最终结果怎样对应同一目标视场。

多个 pipeline 放进同一个 Session 并不自动保证物理曝光同步和空间校准。需要结合传感器同步能力、CSL link/request、控制器策略及变换数据检查。

## 17 三个完整场景的口述方法

### 17.1 开启 EISv3 的视频与预览

以当前具有视频 EISv3、预览 EISv2 分支的描述为例：

1. App 配置 preview、video 及可能的 snapshot stream，上层传入相应 operation mode 和设置。
2. UsecaseSelector 匹配视频 EISv3 场景，选定 XML 生成的描述及变体。
3. 将外部 stream 绑定到 target，识别各 EIS、IPE 的 instance 和端口。
4. 从输出反推输入需求：IPE 的缩放、格式和 EIS margin 影响上游所需尺寸。
5. CHI 基于 PipelineInputOptions 及 FPS/caps 选择 sensor mode。
6. 创建 Session，完成 Pipeline/Node 初始化、实际格式属性和资源准备。
7. 请求进入 Session、Pipeline，再由 DRQ 调度节点各阶段。
8. preview EISv2 等当前帧所需的 gyro 和 metadata，输出当前变换并完成图像依赖收尾。
9. video EISv3 的算法顺序推进与最终输出存在 L 帧偏移；当前视频图像等待未来槽位结果。
10. 对应 IPE 获取图像及变换，准备 IQ/IO/Packet 并 Submit。
11. 异步 buffer、metadata 和 shutter 等事件回到 Session 和 Usecase，匹配 Framework 请求。
12. 停录时用 EOS、抢占和尾部变换处理收敛剩余请求。

白板上应同时画出：空间尺寸反推、逐帧执行、跨帧 EIS 依赖和结果返回。只画 Sensor->IFE->IPE 无法解释停录和延迟。

### 17.2 ZSL 拍照和离线处理

概念性主线：

~~~text
实时 pipeline
 Sensor -> IFE -> preview
              -> RDI/RAW/YUV 环形队列 + 匹配 metadata
                             |
                       拍照请求/Feature
                             |
                选择合适时间、曝光和质量的输入
                             |
           offline RAW -> BPS -> IPE -> JPEG -> BLOB
~~~

ZSL 降低的是用户触发到所选采集时刻的距离；最终 JPEG 仍需要离线处理时间。选帧时要考虑 timestamp、曝光/3A、flash、运动、队列有效性和本次功能要求。RAW 与 metadata 必须来自匹配请求，所有引用保持到离线消费者完成。

同一次 App 拍照可能派生多条内部请求，实时预览还在继续。应解释实时与离线如何分开管理资源、结果怎样映射回 App，以及离线输入晚确定为什么会触发需求复查甚至 renego。

源码导航：AdvancedCameraUsecase 中的 CreateRTSessions、CreateOfflineSessions、GetInputBufferFromRDIQueue、WaitForBufferMetaReady、ExecuteCaptureRequest 和 SessionProcessResult。

### 17.3 MFNR 或 HDR 的多帧拍照

1. 根据请求设置及能力选择功能图。
2. 确定所需帧数、参考帧和每帧曝光/metadata。
3. 从历史队列或实时采集取得输入，维护所有权及 fence。
4. 按功能 stage 推进 prefilter、blend/merge、postfilter 等阶段。
5. 每个 stage 可再提交不同 pipeline 的请求；其内部继续由 CamX Node/DRQ 执行。
6. 功能图等待所需输出和 metadata，释放输入依赖，合并最终结果。
7. 处理某个输入丢失、一个 pipeline 失败和中途 flush 时的收敛。

面试里应说明自己实际做过的功能、stage、平台和 bug。若仅有源码学习经验，可以用“我在这个快照里追到了……”描述阅读结果，避免将阅读结论表述成量产项目经历。

## 18 Flush 错误和 Recovery

### 18.1 flush 的目标

对外 flush 要使 HAL 中的在途请求和持有 buffer 得到完成或正确错误返回，并处理与请求提交的并发。正常成功、整条请求失败、仅 metadata 失败、单个 buffer 失败需要区分状态和通知。

Camera3 合同给出的性能要求包括应尽量在 100 ms 内返回、必须在 1000 ms 内返回，并有 pipeline latency 相关约束。实现还需要遵守具体版本及平台要求。[Camera3 device ops](https://source.android.com/reference/hal/structcamera3__device__ops)

### 18.2 CamX 的收敛链路

Session::SessionFlush 会设置预清理和状态，启用依赖抢占，调用 CSL flush lock，等待结果收敛，清理队列、holder 和相关状态，再解除 flush。PipelineFlush 则按指定 pipeline 协调。失败时还有 timeout、fallback 或 recovery 路径。

DRQ::Flush 只清理它自己的 map、错误记录和待处理队列。线程池任务、硬件执行、CHI fence callback 和上层结果状态需要在更完整的生命周期中协调；直接调用这个函数不能代表系统级 flush 已完成。

源码：[Session flush](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxsession.cpp#L511)、[Pipeline flush](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxsession.cpp#L401)、[DRQ 清理](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxdeferredrequestqueue.cpp#L1948)。

### 18.3 错误路径不能一概而论

普通 buffer fence error 路径会记录错误并推进有关依赖的收敛，避免生产者失败后消费者一直等。当前 CHI fence 的节点依赖回调在失败时却只记录日志，没有同样解除等待；独立 CHI fence 等待失败也存在直接返回分支。

因此 EIS 在等待 gyro CHI fence 时，如果收到失败而没有后续抢占/清理，可能留下等待记录。判断时应同时检查 fence result、DRQ dump 和上层错误状态。这是当前代码的静态风险，实际触发还取决于服务、平台和错误路径。

源码：[普通 fence error](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxdeferredrequestqueue.cpp#L1194)、[CHI fence 失败](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/camx/src/core/camxdeferredrequestqueue.cpp#L1415)。

### 18.4 recovery 的回答要包含什么

需要说明错误检测条件、如何阻止继续提交、怎样处理所有在途请求和 buffer、哪些对象需要销毁/重建、恢复后 Frame ID 和 metadata slot 如何重新对齐，以及是否向 Framework 报告致命错误。恢复的可见行为应由具体实现和 HAL 合同决定。

## 19 故障分析方法

### 19.1 先建立事件表

对一个问题帧，至少记录：
~~~text
cameraId / physicalCameraId
Usecase / Feature / Feature stage
Session / Pipeline / Node ID + instance + port
Framework frame / CHI frame / CamX requestId / CSLSyncID
processSequenceId / property target request / fence pointer + handle
请求接入、ready、PostJob、worker、Submit、fence、metadata、返回时间
~~~

先找最早偏离正常路径的位置。等待者往往只是受害者，需要沿它的依赖反查生产者。

### 19.2 典型现象和检查路线

| 现象 | 检查路线 |
| --- | --- |
| configure 失败 | stream 合法性 -> usecase/target 匹配 -> node/link -> negotiation -> mode -> finalize/acquire |
| 开 EIS 后 configure 失败 | margin 口径 -> IPE 输入范围 -> 节点/格式限制 -> 候选 sensor mode -> renego |
| DRQ 等 seq1 | 目标 metadata、前一帧 NodeComplete、输入 fence，以及所指 request/pipeline |
| EIS 执行到 seq1 后不动 | gyro 窗口/NCS 请求、CHI fence result、crop/SAT 等剩余依赖 |
| EISv3 执行到 seq2 后不动 | 当前 N+L 是否存在、是否执行 seq2、对应中间 tag 是否发布 |
| EISv2 卡 seq3 | 输入 buffer fence 和 IFE delayed buffer done |
| IPE 没 Submit | DRQ 依赖 -> worker -> buffer 绑定 -> metadata/IQ/IO/Packet 的首个失败点 |
| IPE Submit 后 timeout | 输入同步、图像地址/布局、firmware/striping、clock/BW、底层错误和输出 fence |
| 预览正常但录像卡 | 分开找 preview/video 的 EIS、IPE instance、target 和结果 holder |
| 停录很慢 | EOS request、尾部未来依赖、抢占标记、seq=-1、输入 fence、剩余结果 |
| 花屏或撕裂 | format 与 usage、plane stride/scanline、压缩布局、cache、IO 地址及过早复用 |
| 拍照偶发错帧或颜色异常 | RDI/YUV 与 metadata 配对、ID 映射、buffer 引用和 tuning 数据 |
| 内存持续增长 | 内部队列深度、buffer/metadata 引用、Feature 依赖释放、fence FD 和错误清理 |
| FPS 降低但无硬件错误 | sensor 实际曝光/帧时长、背压、gyro 等待、CPU/锁、硬件时长、热/带宽 |

### 19.3 两个可口述的根因分析

案例一：4K 视频使用 UBWC 输出，configure 报 IPE min>max。先记录输入/输出需求及格式；核对 UBWC 对应缩放上限和 EIS margin；检查是否进入 NV12 回退及 usage 更新；若回退仍失败，分析真实 sensor 输入、上下游 capability 和目标是否可实现。修复后回归 4K/1080p、EIS 开关、拍照、停录及带宽功耗。

案例二：录像偶发卡住，最后 EIS 日志是请求 100 的 seq2，DRQ 等 seq3。先读取运行时 L，计算目标 request=100+L；在同一 pipeline 上查该请求是否进入 seq2、是否发布中间 tag。若算法链停在更早帧的 gyro fence，继续查该 fence。若已经 EOS，则查抢占和尾部处理。修复应针对最早停止推进的生产者或错误收敛，而不是无条件删掉所有依赖。

### 19.4 本仓库已验证的日志开关

~~~sh
adb shell setprop persist.vendor.camera.logDRQEnable 1
~~~

在相机 Session 创建前设置并重新创建相关会话更便于复现，因为 DRQ 初始化会缓存该设置。其他日志项按本平台 camxsettings.xml 和生成设置定义核对，避免套用另一代产品的 mask 数值。

日志关键词可先看：
~~~text
Queueing Node
Adding dependencies
Dependency Node
all satisfied
Posting job
DRQ dispatching
DRQ execute complete
E.. request id
Req ID / sequenceId
Buffer Negotiation Failed
Min > Max
retrying with NV12
Selected sensor Mode
SelectedMode W=
~~~

## 20 源码阅读与面试准备

### 20.1 图描述从哪里来

拓扑常由 XML、组件和 segment 组合，经构建工具生成平台 usecase 数据及 C/C++ 描述。运行路径使用选中的描述/表并进行克隆和裁剪。理解节点创建时，应同时看原始 XML、生成输入、目标平台编译配置及最终运行日志。

本地重点目录：
~~~text
chi-cdk/oem/qcom/topology/
chi-cdk/tools/usecaseconverter/
chi-cdk/core/chiframework/
chi-cdk/core/chiusecase/
chi-cdk/core/chifeature2/
chi-cdk/oem/qcom/feature2/
camx/src/core/
camx/src/core/chi/
camx/src/swl/eisv2/
camx/src/swl/eisv3/
camx/src/swl/sensor/
camx/src/hwl/ipe/
~~~

源码：[平台拓扑组合构建](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163/chi-cdk/core/chiframework/common/build/android/Android.mk#L19)。

### 20.2 本地搜索练习

在 vendor_qcom_proprietary 根目录运行：

~~~powershell
rg -n "InitializeOverrideSession|OverrideProcessRequest" chi-cdk/core/chiframework
rg -n "GetMatchingUsecase|DefaultMatchingUsecase|IsMatchingUsecase" chi-cdk/core/chiusecase
rg -n "FindBestSensorMode|DesiredSensorMode" chi-cdk/core/chiframework
rg -n "TriggerBufferNegotiation|ProcessInputBufferRequirement|BufferRequirementNotification" camx/src/core
rg -n "RenegotiateInputBufferRequirement|SwitchNodeOutputFormat|ResetBufferNegotiationData" camx/src/core
rg -n "DetermineBufferProperties|FinalizeBufferProperties" camx/src/core camx/src/hwl/ipe
rg -n "processSequenceId|sequentialExecutionNeeded|satisfySequentialExecutionDependency" camx/src/swl/eisv2 camx/src/swl/eisv3
rg -n "SetDependencies|SetICADependencies|ExecuteProcessRequest" camx/src/hwl/ipe/camxipenode.cpp
rg -n "pSelectFGD|CreateFeatureGraph|ExecuteProcessRequest" chi-cdk/core/chifeature2
~~~

使用 nodeId+instanceId 找到运行中的实例，再向 XML 的端口和 link 反查，通常比只搜类名更有效。

### 20.3 七天准备安排

| 天 | 阅读与练习 | 必须产出的理解 |
| --- | --- | --- |
| 1 | 架构、HALDevice、ExtensionModule、Usecase | 不看资料画出两次跨越 CHI/CamX 边界的主链 |
| 2 | descriptor、target、pipeline/session 创建 | 能说明对象在哪个时点真正创建、finalize 和激活 |
| 3 | negotiation、IPE 输入需求、sensor selector | 手算 fan-out 约束及 EIS margin，指出 renego 入口 |
| 4 | Session 请求、编号、Node、DRQ、metadata | 跟踪一帧从接入到 ready、Submit 和结果返回 |
| 5 | EISv2/v3、NCS、ICA 与 IPE | 画出跨帧结果偏移和停录尾帧收敛 |
| 6 | Feature2、ZSL、多帧、buffer/fence、flush | 解释一条 App request 怎样扩展并最终合并 |
| 7 | 口述、白板及故障模拟 | 用日志证据做两次完整根因分析，复盘遗漏 |

### 20.4 自测达标标准

90 秒：讲清 CHI 与 CamX 的分工及请求主线。

5 分钟：画出 configure、反向 negotiation、sensor mode、正向 properties、Session 与请求执行的完整关系。

10 分钟：解释 EISv2/v3 的阶段差异、前视依赖为什么不形成环、IPE 怎样消费变换以及停录怎样结束。

实战：给出一个 configure 失败、一个卡帧、一个花屏或内存问题的排查树，明确首个异常、证据、修复和回归。

涉及具体项目时，准备自己真实承担的模块、平台、变更、日志、性能指标和最终影响。能解释一次真实问题的因果链，比罗列大量类名更有说服力。

## 21 常用术语速查

| 术语 | 在本讲义中的含义 |
| --- | --- |
| stream / target / port / link | 对外图像合同、描述中的目标、节点接口和内部连接 |
| realtime / offline | 与实时 sensor 采集关联的路径、以已有 buffer 重处理的路径 |
| RDI / ZSL | 原始数据接口相关通路、利用历史采集输入降低触发时差的方案 |
| IFE / BPS / IPE | 实时前端、Bayer 处理、图像后处理节点及硬件类别 |
| ICA | IPE 中使用变换数据的几何处理模块，具体版本依平台 |
| EIS / OIS / LDC / SAT | 电子防抖、光学防抖、镜头畸变校正、多摄空间对齐相关变换 |
| ANR / TF / ASF / LTM | 空间降噪、时域滤波、锐化、局部色调映射相关处理 |
| UBWC | 高通带宽压缩布局，具有独立布局和元数据等约束 |
| DRQ | DeferredRequestQueue，基于依赖事件恢复节点处理阶段 |
| NCS | EIS 等节点使用的异步传感数据服务接入 |
| FGD / FGM / URO / FRO | 功能图描述、图管理器、usecase 请求对象、功能请求对象 |
| Chromatix | 按 sensor、模式、场景及硬件组织的调校参数体系 |
| CSL | CamX 底层设备、请求、同步等操作的抽象接口 |
| SOF / shutter | 帧开始相关事件、对外曝光开始时间通知，映射及时间语义需核对 |
| stride / scanline | plane 行跨度和分配行数，可能含对齐及 padding |
| renego | 本快照特指协商失败后的 NV12 回退和重新协商路径 |

---
阅读配套《面试题与实战练习》和《本地源码导航》，将每个口述回答对应到具体函数、请求身份和事件。



