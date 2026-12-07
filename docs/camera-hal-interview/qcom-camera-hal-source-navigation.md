# CamX 与 CHI CDK 本地源码导航

源码基线为 11se 分支的提交 36fc163a534963a5b3af52186af5efcc63401ad2。主要阅读目录为 camx 和 chi-cdk。

可在仓库根目录直接按下表检索。使用部分克隆时，可运行 git sparse-checkout set camx chi-cdk 展开两个目录。

表中行号由本地源码自动定位，GitHub 链接固定在同一提交。路径用于编辑器检索，函数名用于断点和调用链阅读。

## HAL 与配置入口

| 文件 | 函数与行号 | 固定提交源码 |
| --- | --- | --- |
| camx/src/core/hal/camxhaldevice.cpp | HALDevice::ConfigureStreams，L1002 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/hal/camxhaldevice.cpp#L1002) |
| camx/src/core/hal/camxhaldevice.cpp | HALDevice::CHIModuleInitialize，L1105 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/hal/camxhaldevice.cpp#L1105) |
| camx/src/core/hal/camxhaldevice.cpp | HALDevice::ProcessCaptureRequest，L1354 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/hal/camxhaldevice.cpp#L1354) |
| camx/src/core/hal/camxhaldevice.cpp | HALDevice::Flush，L1414 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/hal/camxhaldevice.cpp#L1414) |

## CHI override 与 Usecase

| 文件 | 函数与行号 | 固定提交源码 |
| --- | --- | --- |
| chi-cdk/core/chiframework/chxextensionmodule.cpp | ExtensionModule::InitializeOverrideSession，L2248 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiframework/chxextensionmodule.cpp#L2248) |
| chi-cdk/core/chiframework/chxextensionmodule.cpp | ExtensionModule::OverrideProcessRequest，L2845 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiframework/chxextensionmodule.cpp#L2845) |
| chi-cdk/core/chiframework/chxextensionmodule.cpp | ExtensionModule::SubmitRequest，L3483 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiframework/chxextensionmodule.cpp#L3483) |
| chi-cdk/core/chiusecase/chxusecaseutils.cpp | UsecaseSelector::GetMatchingUsecase，L711 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L711) |
| chi-cdk/core/chiusecase/chxusecaseutils.cpp | UsecaseSelector::DefaultMatchingUsecase，L1563 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L1563) |
| chi-cdk/core/chiusecase/chxusecaseutils.cpp | UsecaseSelector::IsMatchingUsecase，L1858 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L1858) |
| chi-cdk/core/chiusecase/chxusecaseutils.cpp | UsecaseSelector::PruneUsecaseByStreamConfig，L1053 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L1053) |
| chi-cdk/core/chiusecase/chxusecaseutils.cpp | UsecaseSelector::GetSensorModeInfo，L2180 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxusecaseutils.cpp#L2180) |
| chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp | AdvancedCameraUsecase::FeatureSetup，L5141 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L5141) |
| chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp | AdvancedCameraUsecase::SelectUsecaseConfig，L5164 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L5164) |
| chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp | AdvancedCameraUsecase::SelectFeatures，L5929 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L5929) |
| chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp | AdvancedCameraUsecase::BuildUsecase，L6649 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L6649) |
| chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp | AdvancedCameraUsecase::ExecuteCaptureRequest，L5408 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L5408) |
| chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp | CameraUsecaseBase::GetInputBufferFromRDIQueue，L2144 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L2144) |
| chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp | CameraUsecaseBase::WaitForBufferMetaReady，L2739 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiusecase/chxadvancedcamerausecase.cpp#L2739) |

## 描述 Sensor mode 与 Session

| 文件 | 函数与行号 | 固定提交源码 |
| --- | --- | --- |
| chi-cdk/core/chiframework/chxpipeline.cpp | Pipeline::CreateDescriptor，L237 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiframework/chxpipeline.cpp#L237) |
| chi-cdk/core/chiframework/chxsensorselectmode.cpp | ChxSensorModeSelect::SelectUseCase，L404 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiframework/chxsensorselectmode.cpp#L404) |
| chi-cdk/core/chiframework/chxsensorselectmode.cpp | ChxSensorModeSelect::FindBestSensorMode，L472 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiframework/chxsensorselectmode.cpp#L472) |
| chi-cdk/core/chiframework/chxsensorselectmode.cpp | ChxSensorModeSelect::FindClosestMode，L257 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiframework/chxsensorselectmode.cpp#L257) |
| chi-cdk/core/chiframework/chxsession.cpp | Session::Initialize，L84 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chiframework/chxsession.cpp#L84) |
| camx/src/core/chi/camxchicontext.cpp | ChiContext::EnumerateSensorModes，L240 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/chi/camxchicontext.cpp#L240) |
| camx/src/core/chi/camxchicontext.cpp | ChiContext::CreatePipelineDescriptor，L3319 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/chi/camxchicontext.cpp#L3319) |
| camx/src/core/chi/camxchicontext.cpp | ChiContext::CreatePipelineFromDesc，L3672 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/chi/camxchicontext.cpp#L3672) |
| camx/src/core/chi/camxchicontext.cpp | ChiContext::CreateSession，L4057 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/chi/camxchicontext.cpp#L4057) |
| camx/src/core/chi/camxchicontext.cpp | ChiContext::SubmitRequest，L5094 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/chi/camxchicontext.cpp#L5094) |
| camx/src/core/camxsession.cpp | Session::InitializeNewPipelines，L2136 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxsession.cpp#L2136) |
| camx/src/core/camxsession.cpp | Session::ProcessCaptureRequest，L2403 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxsession.cpp#L2403) |
| camx/src/core/camxsession.cpp | Session::ProcessRequest，L3870 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxsession.cpp#L3870) |
| camx/src/core/camxsession.cpp | Session::ProcessResults，L3664 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxsession.cpp#L3664) |
| camx/src/core/camxsession.cpp | Session::SessionFlush，L511 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxsession.cpp#L511) |
| camx/src/core/camxsession.cpp | Session::PipelineFlush，L401 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxsession.cpp#L401) |

## Pipeline 与 Buffer negotiation

| 文件 | 函数与行号 | 固定提交源码 |
| --- | --- | --- |
| camx/src/core/camxpipeline.cpp | Pipeline::CreateNodes，L1438 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxpipeline.cpp#L1438) |
| camx/src/core/camxpipeline.cpp | Pipeline::FinalizePipeline，L1876 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxpipeline.cpp#L1876) |
| camx/src/core/camxpipeline.cpp | Pipeline::ProcessRequest，L1172 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxpipeline.cpp#L1172) |
| camx/src/core/camxpipeline.cpp | Pipeline::CheckOfflinePipelineInputBufferRequirements，L1830 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxpipeline.cpp#L1830) |
| camx/src/core/camxpipeline.cpp | Pipeline::RenegotiateInputBufferRequirement，L3569 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxpipeline.cpp#L3569) |
| camx/src/core/camxnode.cpp | Node::TriggerBufferNegotiation，L5629 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxnode.cpp#L5629) |
| camx/src/core/camxnode.cpp | Node::ProcessInputBufferRequirement，L5646 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxnode.cpp#L5646) |
| camx/src/core/camxnode.cpp | Node::BufferRequirementNotification，L5775 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxnode.cpp#L5775) |
| camx/src/core/camxnode.cpp | Node::DetermineBufferProperties，L7115 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxnode.cpp#L7115) |
| camx/src/core/camxnode.cpp | Node::ResetBufferNegotiationData，L7490 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxnode.cpp#L7490) |
| camx/src/core/camxnode.cpp | Node::SwitchNodeOutputFormat，L7409 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxnode.cpp#L7409) |
| camx/src/core/camxnode.cpp | Node::ProcessRequest，L1681 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxnode.cpp#L1681) |
| camx/src/core/camxnode.cpp | Node::CreateBufferManagers，L6777 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxnode.cpp#L6777) |
| camx/src/core/chi/camxchinodewrapper.cpp | ChiNodeWrapper::ProcessingNodeFinalizeInputRequirement，L1869 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/chi/camxchinodewrapper.cpp#L1869) |
| camx/src/core/chi/camxchinodewrapper.cpp | ChiNodeWrapper::FinalizeBufferProperties，L2079 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/chi/camxchinodewrapper.cpp#L2079) |
| camx/src/core/chi/camxchinodewrapper.cpp | ChiNodeWrapper::ExecuteProcessRequest，L2276 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/chi/camxchinodewrapper.cpp#L2276) |

## DRQ 与 Metadata

| 文件 | 函数与行号 | 固定提交源码 |
| --- | --- | --- |
| camx/src/core/camxdeferredrequestqueue.cpp | DeferredRequestQueue::AddDeferredNode，L666 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxdeferredrequestqueue.cpp#L666) |
| camx/src/core/camxdeferredrequestqueue.cpp | DeferredRequestQueue::GetUnpublishedList，L1145 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxdeferredrequestqueue.cpp#L1145) |
| camx/src/core/camxdeferredrequestqueue.cpp | DeferredRequestQueue::AddDependencyEntry，L399 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxdeferredrequestqueue.cpp#L399) |
| camx/src/core/camxdeferredrequestqueue.cpp | DeferredRequestQueue::UpdateOrRemoveDependency，L1810 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxdeferredrequestqueue.cpp#L1810) |
| camx/src/core/camxdeferredrequestqueue.cpp | DeferredRequestQueue::DispatchReadyNodes，L1041 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxdeferredrequestqueue.cpp#L1041) |
| camx/src/core/camxdeferredrequestqueue.cpp | DeferredRequestQueue::DeferredWorkerCore，L285 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxdeferredrequestqueue.cpp#L285) |
| camx/src/core/camxdeferredrequestqueue.cpp | DeferredRequestQueue::DependencyFenceCallbackCSL，L1415 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxdeferredrequestqueue.cpp#L1415) |
| camx/src/core/camxmetadatapool.cpp | MetadataPool::NotifyClient，L393 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxmetadatapool.cpp#L393) |
| camx/src/core/camxmetadatapool.cpp | MetadataPool::LockMetadataSubscribers，L572 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/core/camxmetadatapool.cpp#L572) |

## EIS Sensor 与 IPE

| 文件 | 函数与行号 | 固定提交源码 |
| --- | --- | --- |
| camx/src/swl/eisv2/camxchinodeeisv2.cpp | ChiEISV2Node::ProcessRequest，L3156 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv2/camxchinodeeisv2.cpp#L3156) |
| camx/src/swl/eisv2/camxchinodeeisv2.cpp | ChiEISV2Node::SetGyroDependency，L1995 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv2/camxchinodeeisv2.cpp#L1995) |
| camx/src/swl/eisv2/camxchinodeeisv2.cpp | ChiEISV2Node::UpdateMetaData，L3888 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv2/camxchinodeeisv2.cpp#L3888) |
| camx/src/swl/eisv3/camxchinodeeisv3.cpp | ChiEISV3Node::ProcessRequest，L3397 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L3397) |
| camx/src/swl/eisv3/camxchinodeeisv3.cpp | ChiEISV3Node::SetGyroDependency，L2199 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L2199) |
| camx/src/swl/eisv3/camxchinodeeisv3.cpp | ChiEISV3Node::QueryBufferInfo，L4448 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L4448) |
| camx/src/swl/eisv3/camxchinodeeisv3.cpp | ChiEISV3Node::UpdateMetaData，L4510 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L4510) |
| camx/src/swl/eisv3/camxchinodeeisv3.cpp | ChiEISV3Node::PublishICAMatrix，L4645 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L4645) |
| camx/src/swl/eisv3/camxchinodeeisv3.cpp | ChiEISV3Node::GetTotalMarginsAndFrameDelay，L4807 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/eisv3/camxchinodeeisv3.cpp#L4807) |
| camx/src/hwl/ipe/camxipenode.cpp | IPENode::ProcessingNodeFinalizeInputRequirement，L2932 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/hwl/ipe/camxipenode.cpp#L2932) |
| camx/src/hwl/ipe/camxipenode.cpp | IPENode::FinalizeBufferProperties，L3524 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/hwl/ipe/camxipenode.cpp#L3524) |
| camx/src/hwl/ipe/camxipenode.cpp | IPENode::SetDependencies，L8863 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/hwl/ipe/camxipenode.cpp#L8863) |
| camx/src/hwl/ipe/camxipenode.cpp | IPENode::SetICADependencies，L9908 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/hwl/ipe/camxipenode.cpp#L9908) |
| camx/src/hwl/ipe/camxipenode.cpp | IPENode::UpdateICADependencies，L9997 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/hwl/ipe/camxipenode.cpp#L9997) |
| camx/src/hwl/ipe/camxipenode.cpp | IPENode::ExecuteProcessRequest，L6042 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/hwl/ipe/camxipenode.cpp#L6042) |
| camx/src/swl/sensor/camxsensornode.cpp | SensorNode::PostPipelineCreate，L736 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/sensor/camxsensornode.cpp#L736) |
| camx/src/swl/sensor/camxsensornode.cpp | SensorNode::ExecuteProcessRequest，L1877 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/camx/src/swl/sensor/camxsensornode.cpp#L1877) |

## Feature2 功能图

| 文件 | 函数与行号 | 固定提交源码 |
| --- | --- | --- |
| chi-cdk/core/chifeature2/chifeature2wrapper.cpp | Feature2Wrapper::ExecuteProcessRequest，L497 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chifeature2/chifeature2wrapper.cpp#L497) |
| chi-cdk/core/chifeature2/chifeature2graphmanager.cpp | ChiFeature2GraphManager::ExecuteProcessRequest，L359 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chifeature2/chifeature2graphmanager.cpp#L359) |
| chi-cdk/core/chifeature2/chifeature2base.cpp | ChiFeature2Base::ProcessRequest，L241 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chifeature2/chifeature2base.cpp#L241) |
| chi-cdk/core/chifeature2/chifeature2base.cpp | ChiFeature2Base::HandleExecuteProcessRequest，L1577 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chifeature2/chifeature2base.cpp#L1577) |
| chi-cdk/core/chifeature2/chifeature2base.cpp | ChiFeature2Base::SubmitRequestToSession，L741 | [查看](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/core/chifeature2/chifeature2base.cpp#L741) |

## 拓扑和描述

| 文件 | 主要阅读内容 |
| --- | --- |
| chi-cdk/oem/qcom/topology/kona/kona_usecase.xml | [EISv2/v3、preview/video、节点实例和 link](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/oem/qcom/topology/kona/kona_usecase.xml#L15947) |
| chi-cdk/oem/qcom/feature2/chifeature2graphselector/chifeature2ipedescriptor.cpp | [一个简洁的 Feature2 stage/session/pipeline 描述](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/oem/qcom/feature2/chifeature2graphselector/chifeature2ipedescriptor.cpp) |
| chi-cdk/oem/qcom/feature2/chifeature2graphselector/chifeature2mfnrdescriptor.cpp | [多阶段、多端口和内部连接](https://github.com/sqliu07/vendor_qcom_proprietary/blob/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/oem/qcom/feature2/chifeature2graphselector/chifeature2mfnrdescriptor.cpp) |
| chi-cdk/tools/usecaseconverter/ | [拓扑组合和生成工具](https://github.com/sqliu07/vendor_qcom_proprietary/tree/36fc163a534963a5b3af52186af5efcc63401ad2/chi-cdk/tools/usecaseconverter) |

## 版本和范围

该仓库是 vendor 源码快照，完整 Android 编译还需要匹配的构建树、平台依赖和生成内容。学习时使用本地实际命中的分支和平台配置；本文没有将旧接口或 reference selector 当成所有产品的固定实现。
