# 12. 语音大模型、音频 DSP、播客制作与音乐 AI 精选大合集

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/#cat=audio-ai-awesome-lists) · [📥 待补充留空区](../BACKLOG.md)

> 系统聚合 GitHub 高星音频与语音技术权威导航仓库（Awesome Lists），全面覆盖原生语音大模型（Audio/Speech LLM）、实时 Voice Agent、零样本 TTS 与 ASR 顶会论文、C++/Rust 音频 DSP 与插件开发、WebAudio 声画可视化、现代播客后期工程、数字音乐制作及生成式音乐 AI 生态。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **27,168** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、全景架构：从底层声学 DSP 到全双工语音大模型的演进
音频与语音技术栈正经历从“传统级联数字信号处理”向“原生多模态端到端神经架构”的深刻跃迁。本专题精选的 22 个真实高价值 GitHub Awesome 导航仓库，构建了贯通底层算子到消费级商业产品的四层知识图谱：

1. **底层音频 DSP 与跨端渲染基石**：以 `BillyDM/awesome-audio-dsp` 与 `olilarkin/awesome-musicdsp` 为核心，沉淀了滤波器设计、混响合成建模、C++/Rust 无锁实时音频引擎（JUCE、iPlug2、Faust DSL）以及 VST3/CLAP 插件工业标准；前端交互侧则依托 `notthetup/awesome-webaudio` 与 `willianjusten/awesome-audio-visualization`，实现浏览器内低延迟 AudioWorklet 调度与高帧率波形频谱可视化。
2. **科学音频计算与经典语音算法脉络**：由 `sindresorhus/awesome` 官方收录的 `faroit/awesome-python-scientific-audio` 统一了 Python 时频特征提取、音源分离与 MIR 工具链；而 `zzw922cn/awesome-speech-recognition-speech-synthesis-papers`、`ai4s-research/awesome-text-to-speech` 与 `bunyaminergen/awesome-speech-dataset` 则完整勾勒出 ASR、零样本声音克隆（Zero-Shot TTS）、音色转换（VC/SVC）的顶会文献与公开语料版图。
3. **原生语音大模型与实时 Voice Agent 浪潮**：`VoxTing/Awesome-Audio-LLM`、`ddlBoJack/Awesome-Speech-Language-Model` 与 `dreamtheater123/Awesome-SpeechLM-Survey` 聚焦神经音频编解码器（Neural Audio Codecs）与离散语音 Token 联合自回归/流匹配建模；`ALLBOTSIO/awesome-voice-ai` 与 `whobot-ai/awesome-voice-agents` 则将其推向毫秒级 WebRTC/Telephony 全双工语音智能体生产管线。
4. **音乐/播客创作者工具链与商业情报**：通过 `ad-si/awesome-music-production`、`Curated-Awesome-Lists/awesome-ai-music-generation` 与 `elpem/awesome-podcasting` 连接传统宿主混音母带、AI 文生音乐与播客自动化降噪分发，并借由 `csteinmetz1/ai-audio-startups` 锚定全球商业化竞争格局。

### 二、架构师选型与研发落地洞察
在消费级音频与语音产品架构设计中，纯神经大模型往往受限于首包延迟、算力成本与声学伪影，无法脱离经典信号处理独立运转。最佳实践是在**端侧部署轻量 C++/WebAssembly 实时 DSP 管线**（负责回声消除、VAD 话轮检测、动态压缩与 LUFS 响度标准化），在**云端或边缘侧协同调度神经编解码大模型**，从而兼具声学确定性与生成表现力。

## ⚡ 实操落地路线

1. 商业定位与竞品扫描：通过 csteinmetz1/ai-audio-startups 梳理目标细分赛道（语音 Agent、AI 编曲或智能播客工具）的全球初创产品矩阵与差异化切入点。
2. 学术溯源与基座选型：检索 Awesome-Audio-LLM、Awesome-Speech-Language-Model 与 awesome-text-to-speech，锁定适配延迟与音质指标的神经音频编解码器及开源基座模型，并从 awesome-speech-dataset 筛选合规微调语料。
3. 科学音频特征与分离管线搭建：依托 awesome-python-scientific-audio 与 awesome-deep-learning-music 选取成熟的 Python 音源分离、时频分析及客观评测库完成离线算法验证。
4. 实时低延迟 DSP 与端侧引擎工程化：参考 awesome-audio-dsp 与 awesome-musicdsp 选用 C++/Rust 无锁音频处理库或 JUCE/iPlug2/Faust 构建端侧实时滤波、动态控制与宿主插件封装。
5. 交互界面与创作者工作流闭环：结合 awesome-webaudio、awesome-audio-visualization 与 awesome-podcasting/awesome-voice-ai，集成 WebRTC 流式传输、交互式波形频谱编辑器及自动化响度母带导出交付。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph L1["底层声学与信号处理层"]
        DSP["音频 DSP 与插件框架 (awesome-audio-dsp / musicdsp)"]
        WEB["WebAudio 与音频可视化 (awesome-webaudio / visualization)"]
        SCI["Python 科学音频与 MIR (awesome-python-scientific-audio)"]
    end
    subgraph L2["神经语音与声学模型层"]
        PAPER["ASR/TTS 经典论文与语料 (speech-papers / dataset)"]
        TTS["零样本 TTS 与音色转换 (awesome-text-to-speech / ai-voice / vc)"]
        SLM["原生语音大模型与编解码 (Awesome-Audio-LLM / SpeechLM)"]
    end
    subgraph L3["消费级产品与创作者生态层"]
        AGENT["实时全双工 Voice Agent (awesome-voice-ai / voice-agents)"]
        MUSIC["音乐制作与生成式音乐 AI (music-production / ai-music)"]
        POD["播客制作、母带与商业图谱 (awesome-podcasting / startups)"]
    end
    DSP --> SCI
    DSP --> MUSIC
    WEB --> AGENT
    WEB --> POD
    SCI --> PAPER
    PAPER --> TTS
    PAPER --> SLM
    TTS --> AGENT
    TTS --> POD
    SLM --> AGENT
    SCI --> MUSIC
    MUSIC --> POD
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**awesome-speech-recognition-speech-synthesis-papers**](https://github.com/zzw922cn/awesome-speech-recognition-speech-synthesis-papers) | 语音识别与语音合成 (ASR & TTS) | `Awesome List` | 必看核心 | ⭐ 3.13k<br><sub>2023-10-19</sub> | GitHub 语音技术领域高星经典论文合集，完整记录深度学习在自动语音识别、语音合成、声纹识别与歌声合成领域的技术演进脉络。<br><sub>💡 按任务与发表年份系统归档 ICASSP、Interspeech、NeurIPS 等顶会里程碑论文，覆盖 ASR、TTS、说话人验证、音色转换（VC）与歌声合成（SVS）。</sub> | `作为语音算法研发的文献检索主索引，按技术演进时间轴查阅经典声学模型、端到端架构与声码器原始论文 PDF 链接。` |
| 2 | [**awesome-musicdsp**](https://github.com/olilarkin/awesome-musicdsp) | 音频 DSP、科学计算与可视化 | `Awesome List` | 必看核心 | ⭐ 3.08k<br><sub>2026-05-30</sub> | 由知名音频开发者 Oli Larkin 维护的音乐 DSP 与音频编程精选宝库，聚焦高性能合成器算法、插件开发框架与音频专用编译语言。<br><sub>💡 由 iPlug2 框架作者亲自筛选，深度覆盖 JUCE/iPlug 框架生态、Faust/Cmajor/Max Gen~ 音频 DSL、虚拟模拟合成器建模、空间音频（Ambisonics）…</sub> | `在规划商业级虚拟乐器、宿主插件或跨端 DSP 引擎架构时，用作技术栈对比与底层 C++ 音频库选型基准。` |
| 3 | [**awesome-python-scientific-audio**](https://github.com/faroit/awesome-python-scientific-audio) | 音频 DSP、科学计算与可视化 | `Awesome List` | 必看核心 | ⭐ 1.73k<br><sub>2026-09-11</sub> | 科学音频与音乐研究领域的 Python 生态官方级 Awesome 清单，全方位覆盖声学特征工程、音源分离、空间声学仿真与 MIR 评估工具。<br><sub>💡 被 sindresorhus/awesome 主仓官方认证收录；系统梳理音频 I/O、重采样、时频特征提取（如 Librosa/Essentia）、音源分离、节拍跟踪与声学仿真 Pytho…</sub> | `构建音频机器学习预处理管线或音乐信息检索（MIR）实验前，在此检索经过学术界验证的标准化 Python 库。` |
| 4 | [**awesome-audio-dsp**](https://github.com/BillyDM/awesome-audio-dsp) | 音频 DSP、科学计算与可视化 | `Awesome List` | 必看核心 | ⭐ 1.50k<br><sub>2026-10-08</sub> | 数字音频信号处理（Audio DSP）与现代音频插件开发权威导航，贯穿声学数学理论、跨平台实时音频编程库与开源效果器实战。<br><sub>💡 囊括滤波器与混响算法数学推导手册（DSP Cookbooks）、C++/Rust/Zig 实时无锁音频库、频谱测量工具以及高质量开源 VST/LV2/CLAP 效果器源码。</sub> | `音频算法工程师必查手册，按 Libraries、DSP Books & Cookbooks、Open Source Plugins 章节查…` |
| 5 | [**Awesome-Speech-Language-Model**](https://github.com/ddlBoJack/Awesome-Speech-Language-Model) | 语音大模型与 Voice Agent | `Awesome List` | 必看核心 | ⭐ 205<br><sub>2026-06-07</sub> | 专注于端到端语音语言模型（SpeechLMs）的学术与开源导航，梳理从级联 ASR+LLM+TTS 向原生语音生成范式演进的核心文献与代码。<br><sub>💡 深度聚焦离散语音表征（Speech Tokenizers）、神经音频编解码器（Codecs）、单流/多流自回归语音生成及全双工实时对话系统。</sub> | `在线查阅分类目录，按 Speech Tokenizer、Text-Speech Joint LM、Full-Duplex Dialogue…` |
| 6 | [**awesome-text-to-speech**](https://github.com/ai4s-research/awesome-text-to-speech) | 语音识别与语音合成 (ASR & TTS) | `Awesome List` | 必看核心 | ⭐ 14<br><sub>2026-12-29</sub> | 高时效性的现代文本转语音（TTS）与声音克隆精选列表，聚焦新一代生成式语音合成模型、开源推理框架与客观评测基准。<br><sub>💡 紧跟现代 Zero-Shot 零样本语音克隆、Flow Matching 流匹配、扩散声学模型与 LLM 驱动 TTS 架构，同步整理评测指标与开源工具包。</sub> | `浏览 Models、Papers、Benchmarks 与 Toolkits 四大板块，快速筛选支持跨语种情感控制与流式合成的最新开源 T…` |
| 7 | [**Awesome-Audio-LLM**](https://github.com/VoxTing/Awesome-Audio-LLM) | 语音大模型与 Voice Agent | `Awesome List` | 必看核心 | ⭐ 0<br><sub>2025-03-09</sub> | 全面追踪音频大语言模型（Audio-LLM）前沿进展的精选导航仓库，覆盖广义声学事件理解、语音交互及跨模态音频推理架构。<br><sub>💡 系统划分音频理解、语音对话与多模态联合推理模型分类；同步追踪主流开源模型权重、训练数据集与音频幻觉评测基准。</sub> | `浏览器直接访问仓库 README 按年份与任务检索论文和开源代码库，或通过 git clone 本地归档跟进 PR 更新。` |
| 8 | [**awesome-audio-visualization**](https://github.com/willianjusten/awesome-audio-visualization) | 音频 DSP、科学计算与可视化 | `Awesome List` | 强烈推荐 | ⭐ 5.13k<br><sub>2026-08-13</sub> | 专注于音频可视化与声画交互技术的精选资源集，覆盖 Web 端波形编辑器渲染、实时频谱分析及生成式声学视觉艺术。<br><sub>💡 汇总波形渲染组件（如 WaveSurfer.js 生态）、实时 FFT 频谱仪、WebGL/Three.js 3D 音频驱动动效实验、创意编程教程与专业书籍。</sub> | `前端与创意视觉开发者可按 Libraries、Experiments 和 Tutorials 检索音频驱动图形渲染的开源组件与在线 Dem…` |
| 9 | [**awesome-music-production**](https://github.com/ad-si/awesome-music-production) | 音乐制作、音乐 AI 与播客创作 | `Awesome List` | 强烈推荐 | ⭐ 1.60k<br><sub>2026-11-08</sub> | 贯穿现代数字音乐创作全生命周期的软件与服务索引，连接宿主工作站、虚拟乐器插件、采样资产与独立音乐全球分发渠道。<br><sub>💡 覆盖跨平台数字音频工作站（DAW）、开源与商业合成器、混音母带插件、打谱制谱软件、免版税采样音源库以及云端编曲协作与音乐发行服务。</sub> | `音乐制作人与音频工具产品经理可按创作工作流阶段（录制、编曲、混音、母带、分发）检索对应的工具矩阵与竞品生态。` |
| 10 | [**awesome-webaudio**](https://github.com/notthetup/awesome-webaudio) | 音频 DSP、科学计算与可视化 | `Awesome List` | 强烈推荐 | ⭐ 1.43k<br><sub>2026-11-30</sub> | 浏览器端 Web Audio API 生态高星导航仓库，聚合前端音频合成框架、WebMIDI 接口库、浏览器内混音器及技术演讲资源。<br><sub>💡 全面整理基于浏览器原生 Web Audio API 的合成器引擎、Tone.js 等高级封装库、WebMIDI 硬件控制器桥接工具、在线协作 DAW 与规范文档。</sub> | `开发在线播客剪辑器、Web 端云音乐工作站或交互式网页音效引擎时，查阅对应 WebAudio 节点库与 AudioWorklet 实践案例。` |
| 11 | [**awesome-ai-voice**](https://github.com/wildminder/awesome-ai-voice) | 语音识别与语音合成 (ASR & TTS) | `Awesome List` | 强烈推荐 | ⭐ 596<br><sub>2026-12-21</sub> | 面向开源社区的 AI 语音技术追踪列表，涵盖本地化 TTS、即时声音克隆、高准确率 ASR 以及底层神经音频编解码器。<br><sub>💡 强调开源可本地部署属性，除主流 TTS 与 ASR 引擎外，专门开辟 Audio Codecs 与 Tokenizers 板块追踪底层神经编解码组件。</sub> | `适合开发者按许可证类型与功能模块检索可私有化部署的开源语音合成、实时变声及语音转写项目。` |
| 12 | [**awesome-speech-dataset**](https://github.com/bunyaminergen/awesome-speech-dataset) | 语音识别与语音合成 (ASR & TTS) | `Paper/Dataset` | 强烈推荐 | ⭐ 28<br><sub>2025-07-04</sub> | 开源语音数据集全景索引仓库，覆盖多语种语音识别、高保真语音合成、情感计算与语音深伪检测等核心训练语料。<br><sub>💡 按 ASR、TTS、说话人识别、语音情感识别（SER）、反欺诈鉴伪（ Spoofing/Deepfake Detection）分类整理开源语音数据集与下载入口。</sub> | `在模型训练与微调立项阶段，按目标任务、语种与采样率规格在目录中快速定位合规公开语料库。` |
| 13 | [**awesome-voice-ai**](https://github.com/ALLBOTSIO/awesome-voice-ai) | 语音大模型与 Voice Agent | `Awesome List` | 强烈推荐 | ⭐ 17<br><sub>2026-11-26</sub> | 面向生产级语音交互应用的工程化全景目录，打通从底层模型推理到 WebRTC/Telephony 实时语音通信的全栈工具链。<br><sub>💡 收录超过 150 款语音 AI 工程工具，涵盖实时流式编排框架（如 Pipecat/LiveKit 生态）、SIP/电话语音网关、低延迟 STT/TTS 与端到端语音 API。</sub> | `面向产品架构师的工程选型名录，按基础设施层、模型层、电话通信层与评测监控层检索开源项目及商用服务。` |
| 14 | [**awesome-podcasting**](https://github.com/elpem/awesome-podcasting) | 音乐制作、音乐 AI 与播客创作 | `Awesome List` | 强烈推荐 | ⭐ 0<br><sub>2026-12-21</sub> | 面向播客创作者与长音频工程团队的全流程实战工具指南，串联远程录音、人声降噪混音、自动响度母带处理与托管分发平台。<br><sub>💡 涵盖远程多轨高清对谈录制工具、REAPER 播客专用降噪/动态均衡效果器链（ReaPlugs）、Auphonic 自动响度标准化母带及主流 RSS 托管与分析平台。</sub> | `播客制作团队与音频 SaaS 架构师可参考其采集、剪辑降噪、响度合规（LUFS）与 RSS 分发四段式清单搭建标准化播客生产线。` |
| 15 | [**ai-audio-startups**](https://github.com/csteinmetz1/ai-audio-startups) | 音乐制作、音乐 AI 与播客创作 | `Guide` | 前沿追踪 | ⭐ 1.78k<br><sub>2025-01-22</sub> | 全球 AI 音频与音乐科技初创企业商业情报目录，全景呈现智能混音、生成式音乐、神经语音及声学创作工具的市场竞争格局。<br><sub>💡 由知名音频 AI 学者持续维护，收录全球上百家 AI 音频与音乐科技初创企业，覆盖智能混音母带、生成式配乐、语音克隆、实时降噪与智能乐器赛道，标注总部所在地与核心业务。</sub> | `商业情报研究与产品立项必读图谱，直接检索细分赛道初创公司官网与产品定位，快速洞察全球消费级与专业级 AI 音频商业化格局。` |
| 16 | [**awesome-large-audio-models**](https://github.com/EmulationAI/awesome-large-audio-models) | 语音大模型与 Voice Agent | `Awesome List` | 前沿追踪 | ⭐ 747<br><sub>2026-11-02</sub> | 聚焦大型音频模型（Large Audio Models）在声学信号处理、语音理解与生成领域落地的精选文献与模型索引。<br><sub>💡 覆盖大模型在语音识别、神经语音合成、环境音理解与音频推理中的交叉应用，兼顾学术论文与工业界开源权重索引。</sub> | `通过仓库分类章节检索特定音频子任务的 LLM 适配方案与开源推理仓库链接。` |
| 17 | [**Awesome-SpeechLM-Survey**](https://github.com/dreamtheater123/Awesome-SpeechLM-Survey) | 语音大模型与 Voice Agent | `Guide` | 前沿追踪 | ⭐ 227<br><sub>2026-10-19</sub> | 《Recent Advances in Speech Language Models》学术综述官方配套知识库，全景式梳理语音-文本联合建模的架构设计与评测体系。<br><sub>💡 提供严谨的学术分类体系树，系统对比语义 Token 与声学 Token 构建方式、预训练对齐策略、下游评测集及安全性挑战。</sub> | `结合配套综述论文阅读仓库结构化对比表格，用于快速构建语音大模型技术调研框架与实验基线选型。` |
| 18 | [**awesome-voice-agents**](https://github.com/whobot-ai/awesome-voice-agents) | 语音大模型与 Voice Agent | `Awesome List` | 前沿追踪 | ⭐ 82<br><sub>2026-11-01</sub> | 专注于对话式语音智能体（Voice AI Agents）生态的精选合集，聚合实时多轮交互框架、通信中间件与垂直场景落地工具。<br><sub>💡 重点整理多轮语音对话管理、VAD 语音活动检测、自然打断处理（Barge-in）、智能硬件集成及开源语音助手项目。</sub> | `直接查阅 README 中的开源框架与商业平台对比列表，快速搭建低延迟对话式 Voice Agent 原型。` |
| 19 | [**awesome-deep-learning-music**](https://github.com/ybayle/awesome-deep-learning-music) | 音乐制作、音乐 AI 与播客创作 | `Awesome List` | 进阶扩展 | ⭐ 3.01k<br><sub>2023-12-15</sub> | 深度学习在音乐分析与音乐信息检索（MIR）领域应用的经典文献知识库，系统汇总学术论文、公开数据集与可复现研究代码。<br><sub>💡 结构化整理音乐信息检索（MIR）与音乐深度学习领域的博士论文、综述、可复现代码及公开基准数据集，强调学术可复现性。</sub> | `用于查阅自动扒谱（AMT）、和弦识别、流派情绪分类及早期神经音乐生成的学术脉络与标准评测集。` |
| 20 | [**awesome-music**](https://github.com/noteflakes/awesome-music) | 音乐制作、音乐 AI 与播客创作 | `Awesome List` | 进阶扩展 | ⭐ 2.58k<br><sub>2026-05-27</sub> | 面向程序员与算法音乐家的代码级音乐工具大合集，深度覆盖音乐专用编程语言、现场编码（Live Coding）、MIDI 处理库与乐谱渲染框架。<br><sub>💡 重点聚焦以代码驱动音乐的开发者生态，涵盖 SuperCollider、Sonic Pi、Csound 等现场算法作曲（Live Coding）环境、MIDI 解析库及乐理计算 SDK。</sub> | `在构建符号音乐处理工具、自动伴奏算法或算法作曲应用时，按编程语言检索 MIDI/OSC 协议库与音频合成语言。` |
| 21 | [**awesome-voice-conversion**](https://github.com/JeffC0628/awesome-voice-conversion) | 语音识别与语音合成 (ASR & TTS) | `Awesome List` | 进阶扩展 | ⭐ 275<br><sub>2026-10-11</sub> | 专注于音色转换（Voice Conversion）与歌声转换（SVC）垂直领域的论文、预训练特征提取器与开源项目导航。<br><sub>💡 系统涵盖 Any-to-Any 任意说话人音色转换、实时低延迟变声、歌声转换（SVC）以及解耦表征学习（内容/音高/音色分离）相关文献与开源实现。</sub> | `通过仓库论文列表与开源代码索引查找实时变声器或 AI 翻唱管线的底层声学转换架构与客观评估工具。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 端到端原生全双工语音大模型（Full-Duplex Native SpeechLMs）与超低比特率语义-声学解耦神经音频编解码器（Neural Audio Codecs）演进
- [ ] 可微分数字信号处理（DDSP / Differentiable DSP）与神经网络音效器在 VST3/CLAP 宿主插件中的端侧实时推理落地
- [ ] 毫秒级端到端延迟的 Voice AI Agent 实时通信栈（WebRTC + 端侧语义级话轮转换 Turn-taking 与情绪感知反馈）
- [ ] 面向分轨可控创作（Stem-level Controllable Generation）与 MIDI/符号协同编辑的新一代开源生成式音乐大模型
- [ ] 基于 WebGPU 与 AudioWorklet 的浏览器原生零安装 DAW、空间音频渲染引擎及高帧率声画交互可视化管线
- [ ] 播客与长音频生产的 AI 原生工作流：基于文本转录的非破坏性多轨剪辑、说话人日志（Speaker Diarization）与自动响度母带标准化

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
