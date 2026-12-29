# 06. AI 音乐生成、Lo-Fi 专注器乐与冥想氛围曲开源生态

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/#cat=ai-music-ambient-lofi) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦零版权风险的消费级助眠、冥想氛围曲与 Lo-Fi 学习专注音乐技术栈，全面覆盖 MIT/合规商用开源音乐基础模型（ACE-Step、Stable Audio Open、DiffRhythm、YuE）、算法实时合成与 Live Coding 编曲引擎（Sonic Pi、Strudel、SuperCollider、Tone.js）、Lo-Fi 声学后处理（Spotify Pedalboard）及脑波同步双耳节拍工具链。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **128,349** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、赛道商业逻辑与版权合规红线
在助眠、冥想与专注学习（Focus & Wellness）消费级音频赛道（对标 Endel、Brain.fm 及 24/7 Lo-Fi 直播流），产品的核心诉求是**低认知干扰、超长时连贯播放、边际生成成本可控以及 100% 商业无版权风险**。传统买断曲库存在高昂版税与听觉审美疲劳，而闭源商业平台（Suno/Udio）受限于 API 成本与版权归属争议。产品架构师在选型开源方案时，必须严审**“代码协议与模型权重协议分离”**：例如 Meta `AudioCraft` 代码为 MIT 但官方预训练权重为 `CC-BY-NC 4.0`（不可直接商用产出），而 `ACE-Step`（全栈 MIT 协议 + 合规训练数据）与 `Stable Audio Open`（基于免版税曲库训练，百万美元营收内免费商用）则打通了中小团队合规商业化的关键路径。

### 二、三大核心技术架构路线
1. **端到端 AI 音乐与环境音基础模型**：以 **ACE-Step**（LLM 结构规划 + DiT 极速扩散）、**DiffRhythm**、**YuE** 与 **InspireMusic** 为代表的新一代开源基础模型，已突破早期 30 秒片段限制，支持数分钟纯器乐（Pure Instrumental）结构编排、无缝续写与轻量级 LoRA 厂牌音色微调；配合 **Stable Audio Tools** 与 **TangoFlux**，可按需批量生产 44.1kHz 立体声雨声、钵音及和弦铺底 Loop。
2. **零版权风险算法实时合成（Procedural & Live Coding）**：以 **Sonic Pi**、**Strudel**、**TidalCycles**、**SuperCollider** 及 Web 端 **Tone.js** 为核心，通过概率马尔可夫链、多周期相位差（Phasing）与物理振荡器实时合成音频。该路线不依赖任何受版权保护的录音训练数据，天然实现**零版权污染、客户端无限不重复流式播放与极低服务器带宽成本**。
3. **Lo-Fi 声学质感工程与功能性脑波混音**：高口碑助眠/专注产品普遍采用“三轨动态混音架构”——底层为双耳节拍（Binaural Beats，如 `OpenBinauralBeats` 生成的 Alpha 专注波或 Delta 助眠波），中层为经 **Spotify Pedalboard** 批处理低通滤波、磁带抖动与黑胶底噪后的温暖 Lo-Fi 器乐，顶层叠加 `Moodist` 式空间自然白噪音，并通过 **MCP Server** 接入智能体实现随日程、心率与天气自适应演化的个性化声景。

## ⚡ 实操落地路线

1. 版权合规审计与底座选型：区分代码许可与权重许可，离线曲库生产优先选用全栈 MIT 的 ACE-Step 及免版税训练的 Stable Audio Open（或用 AudioCraft 代码在自有 CC0 采样上自训权重），端侧无限流优先选用 Tone.js / Strudel 算法实时合成。
2. 基础器乐与环境声景分轨生成：利用 ACE-Step / InspireMusic 批量生成 65-85 BPM、无刺耳高频与人声干扰的柔和爵士七和弦器乐主轨，同时使用 Stable Audio Open / TangoFlux 合成 44.1kHz 立体声雨声、篝火与颂钵环境分轨。
3. Lo-Fi 温暖质感批处理与母带标准化：通过 Spotify Pedalboard 构建自动化 DSP 流水线，对 AI 干声施加低通滤波（削减 8kHz 以上听觉疲劳频段）、微合唱磁带抖动（Wow & Flutter）、空间混响与 -14 LUFS 响度归一化，消除神经网络高频数码伪影。
4. 功能性脑波同步层耦合：参考 OpenBinauralBeats 算法，在客户端实时合成与目标状态匹配的双耳差频正弦载波或等时脉冲（专注学习注入 10-14Hz Alpha/SMR 波，深度助眠注入 1-4Hz Delta 波）以及掩蔽环境突发噪声的粉红/棕噪音底。
5. 客户端多轨自适应混音与 Agent 联动：参考 Moodist 多层混音架构与 mcp-sonic-pi 协议，在浏览器或移动端本地将“器乐层 + 自然白噪音层 + 脑波层”动态交叉淡入淡出，并与番茄钟、昼夜节律或生理指标联动实现无感长时播放。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Source["1. 无版权音源双轨生产"]
        M1["合规开源音乐大模型 (ACE-Step / DiffRhythm)"]
        M2["免版税环境音扩散模型 (Stable Audio Open / TangoFlux)"]
        M3["算法实时合成引擎 (Sonic Pi / Strudel / Tone.js)"]
    end
    subgraph Process["2. Lo-Fi 声学质感与脑波工程"]
        P1["DSP 效果链批处理 (Spotify Pedalboard 低通与磁带饱和)"]
        P2["脑波频率合成 (OpenBinauralBeats Alpha/Theta/Delta 波)"]
    end
    subgraph Delivery["3. 动态混音与消费级产品交付"]
        D1["多轨自适应混音器 (器乐主轨 + 自然白噪音 + 双耳节拍)"]
        D2["AI Agent 实时编曲控制 (mcp-sonic-pi 状态感知调度)"]
        D3["零版权风险商业交付 (助眠冥想 App / 番茄钟 / 24x7 电台)"]
    end
    M1 --> P1
    M2 --> D1
    M3 --> P1
    P1 --> D1
    P2 --> D1
    D2 --> M3
    D2 --> D1
    D1 --> D3
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**AudioCraft (MusicGen & JASCO)**](https://github.com/facebookresearch/audiocraft) | 可控器乐与环境音景生成模型 | `SDK/Library` | 必看核心 | ⭐ 24.1k<br><sub>2026-03-03</sub> | Meta 开源的旗舰级 PyTorch 生成式音频深度学习库，涵盖纯器乐生成、旋律引导编曲与自然环境音效合成，是工业界自训专属无版权 Lo-Fi 模型的标准工程底座。<br><sub>💡 集成了经典的文本/旋律条件生成模型 MusicGen、支持和弦/鼓轨/旋律时间轴精细符号控制的 JASCO 以及 EnCodec 编解码器；代码采用 MIT 协议，支持完整的本地微调与从头…</sub> | `pip install audiocraft，商业产品建议利用其 MIT 训练框架在自有版权/CC0 Lo-Fi 数据集上训练专属合规权重…` |
| 2 | [**Tone.js**](https://github.com/Tonejs/Tone.js) | 算法实时编曲与 Live Coding 引擎 | `SDK/Library` | 必看核心 | ⭐ 15.2k<br><sub>2026-12-29</sub> | 构建消费级交互式专注音乐、白噪音混音器与浏览器端自动 Lo-Fi 编曲机的事实标准 Web Audio 框架（MIT 协议，完全免版税商用）。<br><sub>💡 基于原生 Web Audio API 封装了媲美专业 DAW 的全局高精度时间轴调度器（Tone.Transport）、复音合成器（PolySynth）、磁带延迟、卷积混响、低通滤波器与…</sub> | `npm install tone，结合马尔可夫链和弦状态机与随机化力度/微时值偏移（Humanize），在浏览器或 Electron/Ta…` |
| 3 | [**YuE**](https://github.com/multimodal-art-projection/YuE) | 全曲与长程 AI 音乐基础模型 | `Model` | 必看核心 | ⭐ 14.2k<br><sub>2026-11-01</sub> | M-A-P 社区联合港科大等机构开源的大规模自回归长程音乐生成基础模型，支持精细流派标签控制与长时结构连贯性（代码 Apache-2.0，预训练权重采用 CC-BY-NC 4.0 并对个人创作者提供特定授权支持）。<br><sub>💡 开源长程全曲生成领域的标杆模型，支持多分钟完整乐曲段落编排、上下文参考音频风格迁移及双轨分轨输出；后续演进的 YuE2 引入符号乐谱可编辑中间层，便于精确控制和弦与旋律走向。</sub> | `通过 HuggingFace 下载 m-a-p/YuE 系列权重，配合官方推理脚本启用纯器乐或风格参考模式生成多分钟音频。` |
| 4 | [**Sonic Pi**](https://github.com/sonic-pi-net/sonic-pi) | 算法实时编曲与 Live Coding 引擎 | `Tool` | 必看核心 | ⭐ 12.4k<br><sub>2026-12-29</sub> | 全球最受欢迎的开源代码实时编曲（Live Coding）与算法音乐合成工作站，凭借纯粹的程序化声学合成彻底规避任何录音版权风险，是设计生成式助眠与冥想声景的殿堂级创作引擎。<br><sub>💡 底层基于工业级 SuperCollider 合成引擎，上层采用极简可读的 Ruby 领域语法；内置并发线程（in_thread）、随机种子演化、长释放包络合成器与空间混响效果器，天然契合…</sub> | `下载跨平台客户端或源码编译，通过编写数十行含概率分支与相位差循环的 Ruby 脚本，即可零成本实时流式输出永不重复且完全无版权风险的冥想音…` |
| 5 | [**ACE-Step**](https://github.com/ACE-Music/ACE-Step) | 全曲与长程 AI 音乐基础模型 | `Model` | 必看核心 | ⭐ 5.35k<br><sub>2026-12-14</sub> | 由 ACE Studio 与阶跃星辰联合开源的商业友好型音乐生成基础模型（已演进至 ACE-Step 1.5 生态），兼具极速扩散推理、长程音乐结构控制与无版权风险商用潜力，是批量生产 Lo-Fi 器乐与冥想背景乐的首选开源大模型底座。<br><sub>💡 采用全链路 MIT 宽松开源协议且基于合规数据训练；融合 LLM 结构规划与 Diffusion Transformer (DiT)，单张消费级显卡数秒内即可生成长达数分钟的高保真纯器乐与…</sub> | `git clone https://github.com/ace-step/ACE-Step.git && pip install -e…` |
| 6 | [**Stable Audio Tools (Stable Audio Open)**](https://github.com/Stability-AI/stable-audio-tools) | 可控器乐与环境音景生成模型 | `Model` | 必看核心 | ⭐ 3.95k<br><sub>2026-12-22</sub> | Stability AI 官方生成式音频训练与推理引擎，凭借纯净的免版税训练数据源与 44.1kHz 立体声高保真质感，成为制作无版权冥想音景、Foley 自然白噪音与 Lo-Fi 采样 Loop 的黄金工具。<br><sub>💡 官方模型权重（stable-audio-open-1.0 及端侧轻量版 stable-audio-open-small）完全基于 Freesound 与 Free Music Archiv…</sub> | `pip install stable-audio-tools，加载 stabilityai/stable-audio-open-1.0 权…` |
| 7 | [**DiffRhythm**](https://github.com/ASLP-lab/DiffRhythm) | 全曲与长程 AI 音乐基础模型 | `Model` | 必看核心 | ⭐ 2.41k<br><sub>2025-11-27</sub> | 主打超快推理速度与长时完整结构的端到端潜空间扩散音乐生成模型，非常适合高吞吐量生成学习伴奏与舒缓纯音乐底轨。<br><sub>💡 摒弃缓慢的自回归逐帧采样，采用非自回归潜空间扩散（Latent Diffusion + DiT）在约 10 秒内即可端到端合成长达 4 分 45 秒的完整立体声音乐，内置纯音乐（Pure…</sub> | `git clone https://github.com/ASLP-lab/DiffRhythm.git，安装依赖后使用 infer.py…` |
| 8 | [**Strudel**](https://strudel.cc) | 算法实时编曲与 Live Coding 引擎 | `Platform` | 必看核心 | —<br><sub>2025-2026 高度活跃 (Cod…</sub> | 面向现代 Web 生态的开源算法模式编曲平台与 JavaScript 库（AGPL-3.0），支持用极简代码在用户浏览器端实时合成无限演化的 Lo-Fi 鼓组、和弦琶音与冥想氛围铺底。<br><sub>💡 将传奇算法音乐语言 TidalCycles 完整移植至 JavaScript 与 Web Audio API，零安装浏览器即开即用；内置复节奏模式记谱法（Mini-notation）、内置…</sub> | `直接访问 https://strudel.cc 在线编曲，或通过 npm install @strudel/web 将算法实时生成环境乐与…` |
| 9 | [**Magenta**](https://github.com/magenta/magenta) | 可控器乐与环境音景生成模型 | `SDK/Library` | 强烈推荐 | ⭐ 19.8k<br><sub>2026-01-06</sub> | Google 经典的开源机器音乐创作工具集，在符号级 MIDI 旋律生成与轻量级 Web 端实时交互音乐合成方面依然具备极高的商业落地价值（Apache-2.0）。<br><sub>💡 提供 MusicVAE、MusicRNN 符号旋律连续插值生成以及 DDSP（可微分数字信号处理）高拟真乐器音色合成，并提供可在浏览器本地运行的 @magenta/music (Tenso…</sub> | `npm install @magenta/music 在前端实时生成随机演化的柔和钢琴/电钢琴 MIDI 序列，配合自有 CC0 采样音色…` |
| 10 | [**SuperCollider**](https://github.com/supercollider/supercollider) | 算法实时编曲与 Live Coding 引擎 | `SDK/Library` | 强烈推荐 | ⭐ 6.91k<br><sub>2026-12-27</sub> | 开源实时音频合成与算法作曲领域的工业级底层引擎（亦是 Sonic Pi 与 TidalCycles 的核心发声底座），适合打造极致细腻的冥想颗粒声场与疗愈泛音合成系统。<br><sub>💡 采用高性能实时音频合成服务端（scsynth/supernova）与面向对象音乐编程语言（sclang）分离架构，内置数百种振荡器、颗粒合成（Granular Synthesis）与物理谐…</sub> | `既可独立编写无人机持续音（Drone）与西藏颂钵泛音物理建模脚本，也可作为无头（Headless）音频微服务通过 OSC 协议被 Pyth…` |
| 11 | [**Spotify Pedalboard**](https://github.com/spotify/pedalboard) | Lo-Fi 混音 DSP、脑波助眠与专注应用参考 | `SDK/Library` | 强烈推荐 | ⭐ 6.62k<br><sub>2026-11-09</sub> | Spotify 开源的工业级 Python 音频 DSP 效果链与插件宿主库，是消除 AI 生成音乐“数码毛刺感”、规模化赋予温暖黑胶 Lo-Fi 听感的核心后处理武器。<br><sub>💡 底层由 C++/JUCE 驱动并释放 GIL 多核并行，处理速度比常规 Python 音频工具快数百倍；内置专业级低通/高通滤波器、合唱微调抖动（模拟磁带 Wow & Flutter）、空…</sub> | `pip install pedalboard，构建自动化 Python 批处理管线，将 AI 生成或 MIDI 渲染的干声一键加工为高频温…` |
| 12 | [**Moodist**](https://github.com/remvze/moodist) | Lo-Fi 混音 DSP、脑波助眠与专注应用参考 | `GitHub Repo` | 强烈推荐 | ⭐ 4.02k<br><sub>2026-09-27</sub> | GitHub 超高人气的开源专注学习与助眠环境音分层混音 Web 应用，完美示范了如何将自然白噪音、场景氛围声与脑波节拍组合成高留存消费级产品。<br><sub>💡 采用 MIT 宽松开源协议，零账号体系、支持离线 PWA 与 Docker 一键自托管；精细分类了自然雨林、城市咖啡馆、键盘敲击、粉红/棕噪音以及 Alpha/Theta/Delta 双耳…</sub> | `git clone https://github.com/remvze/moodist.git && npm install && npm…` |
| 13 | [**TidalCycles (Tidal)**](https://github.com/tidalcycles/Tidal) | 算法实时编曲与 Live Coding 引擎 | `SDK/Library` | 强烈推荐 | ⭐ 2.84k<br><sub>2025-06-13</sub> | 算法音乐与实时编程领域的奠基性开源模式语言，为复杂复节奏 Lo-Fi 律动与无尽生成式环境音乐提供了极度严密而优雅的数学表达范式。<br><sub>💡 基于纯函数式语言 Haskell 构建的高表达力时间周期与音乐模式变换 DSL，擅长通过相位偏移、随机退化算子（?）与多尺度周期叠加创造催眠般缓慢演化的环境音墙。</sub> | `通过 Haskell Cabal/GHC 安装 Tidal 并连接 SuperCollider/SuperDirt 发声引擎，通过 OSC…` |
| 14 | [**InspireMusic**](https://github.com/QwenAudio/FunMusic) | 全曲与长程 AI 音乐基础模型 | `Model` | 强烈推荐 | ⭐ 26<br><sub>2026-12-11</sub> | 阿里通义实验室开源的统一高保真长程音乐、歌曲与环境音频生成工具包，在冥想纯音乐、钢琴轻音乐与长序列连贯续写场景中表现优异。<br><sub>💡 将基于 Qwen 架构的自回归音频语言模型与高采样率超分辨率 Flow-Matching 声学解码器深度结合，支持长时段纯器乐文本生成与平滑音乐续写，高频泛音纯净自然。</sub> | `pip install inspiremusic 或克隆官方仓库使用预置 pipeline 运行 text-to-music 与 cont…` |
| 15 | [**HeartMuLa (heartlib)**](https://github.com/HeartMuLa/heartlib) | 全曲与长程 AI 音乐基础模型 | `Model` | 前沿追踪 | ⭐ 3.90k<br><sub>2026-12-08</sub> | 面向全尺寸音乐理解与创作的开源音乐基础模型库，支持基于丰富情绪、配器与场景标签的可控音乐生成与音频转写。<br><sub>💡 内置 12.5Hz 超低帧率高保真神经音乐编解码器 HeartCodec 以及文本-音乐跨模态对齐模型 HeartCLAP，大幅降低多分钟立体声音乐在消费级硬件上的显存开销。</sub> | `git clone https://github.com/HeartMuLa/heartlib.git && pip install -e…` |
| 16 | [**TangoFlux**](https://github.com/declare-lab/TangoFlux) | 可控器乐与环境音景生成模型 | `Model` | 前沿追踪 | ⭐ 896<br><sub>2026-01-28</sub> | 超高速、高文本遵循度的 44.1kHz 立体声文本转音频流匹配模型，适合为冥想与助眠应用无限扩充空间自然环境音（Soundscape）素材库。<br><sub>💡 基于整流流匹配（Flow Matching）与 CLAP 排序偏好优化（CRPO），仅需数秒即可生成长达 30 秒的 44.1kHz 立体声自然环境音效与声学纹理，且拥有丰富的 Comfy…</sub> | `pip install git+https://github.com/declare-lab/TangoFlux.git，使用 Tango…` |
| 17 | [**mcp-sonic-pi**](https://github.com/vinayak-mehta/mcp-sonic-pi) | Agent 协同编曲 MCP 与行业资源索引 | `MCP Server` | 前沿追踪 | ⭐ 19<br><sub>2025-03-22</sub> | 连接 AI 智能体与 Sonic Pi 实时合成引擎的开源 MCP Server，开创了“大模型写乐理代码 + 本地合成器零延迟发声”的新一代自适应专注音乐架构范式。<br><sub>💡 遵循标准 Model Context Protocol (MCP)，打通大模型智能体与本地 Sonic Pi OSC 实时合成服务，支持由 AI Agent 根据用户自然语言指令、工作时段…</sub> | `uvx mcp-sonic-pi 接入 Claude Desktop、Cursor 或自研 Agent 宿主（确保本地 Sonic Pi…` |
| 18 | [**BespokeSynth**](https://github.com/BespokeSynth/BespokeSynth) | 算法实时编曲与 Live Coding 引擎 | `Tool` | 进阶扩展 | ⭐ 4.82k<br><sub>2026-12-21</sub> | 开源跨平台模块化软件合成器与生成式编曲 DAW，让声音设计师无需从零写底层 DSP 代码即可拼装自演化的无版权环境音乐系统。<br><sub>💡 提供可视化模块化节点连线画布，内置随机概率音序器、欧几里得节奏生成器、颗粒采样器、Python 实时脚本模块及 VST 插件支持，非常适合快速原型化生成式冥想音景补丁。</sub> | `git clone https://github.com/BespokeSynth/BespokeSynth.git 或直接安装跨平台发行…` |
| 19 | [**awesome-ai-music-generation**](https://github.com/Curated-Awesome-Lists/awesome-ai-music-generation) | Agent 协同编曲 MCP 与行业资源索引 | `Awesome List` | 进阶扩展 | ⭐ 520<br><sub>2026-09-04</sub> | 系统汇总 AI 生成式音乐开源模型、符号作曲算法库、训练数据集与合成工具链的精选索引目录。<br><sub>💡 按波形生成模型、符号 MIDI 编曲库、数据集基准、音频编解码器及实时交互工具进行结构化归档，涵盖学术论文、开源代码库与许可概况。</sub> | `作为商业情报与技术选型的持续检索入口，结合各模型 HuggingFace Model Card 核查商用授权条款。` |
| 20 | [**Mustango**](https://github.com/AMAAI-Lab/mustango) | 可控器乐与环境音景生成模型 | `Model` | 进阶扩展 | ⭐ 400<br><sub>2025-06-02</sub> | 基于乐理知识增强的可控文本转音乐潜空间扩散模型，解决了传统通用文本生成模型难以对齐和弦走向与恒定节拍速度的编曲痛点。<br><sub>💡 首创融合乐理领域知识的 MuNet 扩散引导模块，允许通过自然语言或结构化参数精准锁定 BPM 速度（如学习专注黄金 75 BPM）、大小调式与爵士和弦进行。</sub> | `克隆仓库并加载 HuggingFace 上的 declare-lab/mustango 权重，通过精确的和弦与节拍提示词生成高度可控的伴奏…` |
| 21 | [**OpenBinauralBeats**](https://github.com/anoopengineer/OpenBinauralBeats) | Lo-Fi 混音 DSP、脑波助眠与专注应用参考 | `Tool` | 进阶扩展 | ⭐ 5<br><sub>2026-10-02</sub> | 纯 Rust 构建的开源跨平台实时双耳节拍（Binaural Beats）与脑波同步音频生成器，为助眠与冥想产品提供科学严谨的端侧声学夹带实现参考。<br><sub>💡 基于 Rust (egui + cpal) 原生音频流编写，超低 CPU 与内存占用；内置深度睡眠（Delta 0.5-4Hz）、冥想（Theta 4-8Hz）、放松（Alpha 8-13…</sub> | `cargo run --release 编译运行跨平台轻量桌面端，或参考其 Rust 相位连续正弦波与有色噪声实时合成算法移植至移动端 S…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 端侧 NPU 超轻量实时流式音乐生成模型（如 1B 参数以下、支持手机离线零延迟无限续写的 Stable Audio Open Small 与量化版 ACE-Step 演进）
- [ ] 生物反馈闭环自适应功能音乐架构（结合 Apple Watch / 智能戒指的 HRV 心率变异性、睡眠分期与昼夜节律实时调节 Strudel / Tone.js 合成参数）
- [ ] 全栈真开源合规训练集与商业免版税权重认证体系（规避 CC-BY-NC 权重陷阱、可溯源至 CC0/授权分轨数据的 Fairly Trained 开源音乐底座）
- [ ] AI Agent 驱动的 MCP 实时算法编曲工作流（大模型作为乐理编导，通过 MCP 动态调度 Sonic Pi / Web Audio 合成器而非直接传输高带宽音频流）
- [ ] 符号乐谱中间层与声学渲染解耦架构（如 YuE2 式的可编辑乐谱规划 + 高拟真物理建模/DDSP 乐器渲染，彻底消除扩散模型长程伪影与底噪混浊）
- [ ] 空间音频（Spatial Audio / Dolby Atmos / 双耳 HRTF 3D 声场）与生成式冥想声景的开源端到端融合工具链

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
