# 📥 未来更新留空区与定时发现池 — Awesome AI Audio, Audiobooks, 24/7 Music Channels & Voice Monetization

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `AUD-01` | `ebook-to-audiobook-tools` | 长篇小说自动识别说话人性别情绪并自动混入环境音效的开源导演管线 | 🟡 待补充 | 追踪广播剧级全自动配音合成项目 |
| `AUD-02` | `audiobook-voiceover-monetization` | 主流平台（Audible/Spotify/喜马拉雅/YouTube）AI 合成语音变现政策对照表 | 🟡 待补充 | 持续跟踪各平台分成门槛与合规要求 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "flagship-tts-cloning",
  "category_title": "旗舰开源 TTS 与零样本声音克隆大模型 (Fish/CosyVoice/F5)",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. 旗舰开源 TTS 与零样本声音克隆大模型 (Fish/CosyVoice/F5)

- [ ] 无离散分词器连续潜空间语音大模型（Tokenizer-Free Continuous Speech LM，如 VoxCPM2 路线）消除 RVQ 量化音质损耗
- [ ] 基于强化学习（GRPO / DPO）的后训练对齐技术在开源 TTS 中的普及，显著降低长句跳字、复读率（WER）并提升极端情绪稳定性
- [ ] 原生双向全双工流式合成与端到端语音大模型（Speech-to-Speech Omni LLM）深度融合，首包延迟全面进入 sub-100ms 时代
- [ ] 时长严格可控的零样本配音技术（如 IndexTTS-2 时长解耦机制）推动影视译制、短视频出海口型同步（Lip-Sync）全自动化
- [ ] 端侧 NPU/CPU 超轻量级实时零样本克隆模型（100M~350M 参数级，如 Pocket TTS 与 Chatterbox Turbo）在手机与本地游戏引擎普及
- [ ] 开源语音防伪溯源与隐式神经声学水印（如 Resemble Perth Watermarker）成为商业级开源克隆模型的默认合规标配

### 02. 超轻量端侧高速 TTS (Kokoro/Piper) 与实时全双工语音引擎

- [ ] 百兆参数内端侧 CPU 零样本克隆与细粒度情绪控制融合（以 Kyutai Pocket TTS 后续多语种扩展及 Kokoro 社区微调生态为代表）
- [ ] 超低帧率神经音频编解码器演进（从 12.5Hz Mimi 向更低比特率、更高语义-声学解耦保真度的单流 Codec 迭代，降低全双工模型推理算力门槛）
- [ ] 基于原生音频语义理解的智能轮次检测（Smart Turn Detection / 呼吸与犹豫态识别），替代传统能量阈值 VAD 以消除全双工误打断
- [ ] WebGPU 与 WebAssembly 浏览器零后端语音栈普及（Kokoro.js、KittenTTS WASM 与端侧小参数 LLM 在前端直接闭环实时语音对话）
- [ ] 端到端全双工语音基础模型（Moshi / Omni 系列）的确定性 Function Calling 与外部知识库挂载能力突破，缩小与级联架构的业务可控性差距
- [ ] 面向 Apple Silicon (MLX)、高通/联发科手机 NPU 与 RISC-V 边缘芯片的 INT4/INT8 原生语音算子加速与功耗优化

### 03. 电子书 (EPUB/PDF/TXT) 一键转多角色有声书开源工厂

- [ ] 超长上下文端到端多角色语音大模型：从“LLM 拆剧本 + 单句 TTS 拼接”两阶段管线，演进为原生理解整章剧情对手戏张力、呼吸停顿与情绪递进的多说话人端到端生成架构。
- [ ] 跨卷长篇系列角色声纹持久化标准：建立开放的角色声纹选角资产协议（Voice Casting Profile），解决百万字连载小说跨卷、跨引擎重渲染时的音色漂移问题。
- [ ] 副语言表演与自动化环境音/BGM 混音编排：普及叹息、轻笑、耳语等副语言（Paralinguistic）精细控制，并由 Agent 根据场景描写在时间轴自动铺设音效（SFX）与动态配乐。
- [ ] 端侧 NPU 与 Apple Silicon MLX 极速离线量产：依托 Kokoro-82M 等轻量高自然度模型在 ONNX、MLX 与端侧 NPU 的量化加速，实现十万字书籍在轻薄本或 NAS 上分钟级纯离线转制。
- [ ] 无人值守声学质量门控（Acoustic Gating）闭环：在合成流水线内标配轻量 ASR 回听校验与音频伪影检测，自动拦截并重生成吞字、幻觉复读与尾音截断片段。
- [ ] M4B 封装与 EPUB 3 Media Overlays 零损双出：在 TTS 合成阶段直接旁路导出毫秒级词句时间戳，无需二次 Whisper 语音对齐即可同步生成 M4B 有声书与逐词高亮电子书。
- [ ] 复杂技术书与非虚构文档的口播化改写层：针对含代码块、公式与图表的 PDF/EPUB，在合成前引入多模态语义转译层，将视觉排版符号转化为自然流畅的播客式讲解文本。

### 04. AI 双人对话播客自动生成引擎 (NotebookLM 开源替代)

- [ ] 实时全双工可打断互动播客（Interactive Live Podcast）：结合 Dia2、VibeVoice-Realtime 等流式对话声学模型与语音大模型，支持听众随时插话追问并由双主播即时回应后无缝回归主线。
- [ ] 端到端文本-音频统一生成（Native Omni Any-to-Podcast）：跨越“LLM 写剧本 + TTS 读剧本”的级联信息损耗，由统一多模态基座从原始文档直接联合规划对谈逻辑、幽默梗点、重叠抢话与声学韵律。
- [ ] 90 分钟级超长上下文零漂移圆桌合成：依托 7.5Hz 级超低帧率连续语音 Tokenizer，彻底解决一小时以上 3~5 人圆桌辩论后半程常见的音色串台、语速失控与音质衰减。
- [ ] 跨语种同音色切换与细粒度副语言标准协议：实现同一克隆音色在中、英及方言（粤语、川话等）间自然切换，并统一笑声、叹息、清嗓、犹豫停顿等副语言（Paralinguistic）内联控制标签。
- [ ] 端侧 NPU / Apple Silicon 全离线私密每日简报：基于 MLX、llama.cpp 与 audio.cpp 在本地终端零云端依赖定时抓取论文、财报与个人笔记，编译每日专属通勤对谈播客。
- [ ] 对话播客拟真度与事实忠实度评测基准：围绕 TTSD-eval 等多维评测体系，建立针对话轮转换自然度、情绪感染力、重叠语音真实感及源文档防幻觉的自动化客观评估标准。

### 05. 高精度语音转录、说话人分离 (Diarization) 与播客文稿提取

- [ ] 端到端重叠语音分离（Overlapped Speech Diarization）：追踪 NVIDIA Sortformer 与 pyannote 新一代架构对播客多人同时抢话、笑声交叠场景的零聚类直出分离能力。
- [ ] 原生音频多模态大模型直出富文稿：关注 Qwen3-Omni / Qwen3-ASR 等端到端音频基座模型将角色区分、语气停顿、反讽情绪与章节摘要合并为单次推理的范式演进。
- [ ] 非自回归超高速架构普及：以 NVIDIA Parakeet-TDT、SenseVoice 与 Moonshine 为代表的帧跳跃及局部注意力架构正逐步在长音频批处理与端侧流式场景替代传统自回归 Whisper。
- [ ] AI 原生“按文剪音”与气口/水词自动精修：结合词级置信度、CTC 音素边界与声学事件标签，实现播客“嗯、啊、那个”等填充词（Filler Words）的无痕波形自动缝合剪辑。
- [ ] Apple Silicon 与 NPU 端侧零延迟创作流：依托 WhisperKit (ANE/CoreML)、MLX 与 sherpa-onnx，让创作者在轻薄本上离线实时完成多轨录制、实时分角色上屏与本地 LLM Show Notes 生成。
- [ ] 跨集持久声纹库（Persistent Speaker Profiles）：从单集匿名的 SPEAKER_00 进化为跨节目周期的常驻主播与返场嘉宾声纹注册自动认领机制。

### 06. AI 音乐生成、Lo-Fi 专注器乐与冥想氛围曲开源生态

- [ ] 端侧 NPU 超轻量实时流式音乐生成模型（如 1B 参数以下、支持手机离线零延迟无限续写的 Stable Audio Open Small 与量化版 ACE-Step 演进）
- [ ] 生物反馈闭环自适应功能音乐架构（结合 Apple Watch / 智能戒指的 HRV 心率变异性、睡眠分期与昼夜节律实时调节 Strudel / Tone.js 合成参数）
- [ ] 全栈真开源合规训练集与商业免版税权重认证体系（规避 CC-BY-NC 权重陷阱、可溯源至 CC0/授权分轨数据的 Fairly Trained 开源音乐底座）
- [ ] AI Agent 驱动的 MCP 实时算法编曲工作流（大模型作为乐理编导，通过 MCP 动态调度 Sonic Pi / Web Audio 合成器而非直接传输高带宽音频流）
- [ ] 符号乐谱中间层与声学渲染解耦架构（如 YuE2 式的可编辑乐谱规划 + 高拟真物理建模/DDSP 乐器渲染，彻底消除扩散模型长程伪影与底噪混浊）
- [ ] 空间音频（Spatial Audio / Dolby Atmos / 双耳 HRTF 3D 声场）与生成式冥想声景的开源端到端融合工具链

### 07. 程序化白噪音、自然雨声双耳节拍与沉浸声景合成

- [ ] 可穿戴生物特征闭环自适应声景（Bio-Adaptive Soundscapes）：结合智能手表/指环的实时心率变异性（HRV）、呼吸频率与慢波睡眠分期信号，动态驱动 DSP 引擎平滑调节粉红噪音脉冲相位与双耳节拍差频。
- [ ] 轻量神经音频合成（DDSP / RAVE）与经典物理 DSP 混合架构：利用端侧可微分数字信号处理在微瓦级算力下补充传统滤波器难以拟合的复杂有机纹理（如林间溪流碎石、树叶摩挲），兼顾真实听感与无限不重复特性。
- [ ] WebAssembly AudioWorklet 驱动零流量离线 PWA 助眠应用普及：依托 Faust 与 Elementary Audio 编译的高性能 Wasm DSP 内核，纯浏览器应用无需下载数百 MB 采样即可在后台线程实现零接缝商业级生成式声景。
- [ ] 基于 HRTF 双耳空间化与三维声场的沉浸助眠升级：从平面立体声混音演进至球面三维空间渲染，让每颗程序化合成雨滴落在屋檐不同方位、篝火在固定距离温暖跃动，显著增强心理安全感与包裹感。
- [ ] 临床循证数字声学疗法（DTx）与个性化陷波有色噪声：带精准陷波滤波（Notched Noise）的程序化粉红/白噪音与声学节律夹带正加速融入耳鸣掩蔽康复、ADHD 专注辅助及失眠认知行为疗法（CBT-I）合规产品。
- [ ] 智能睡眠硬件与新能源汽车座舱的百 KB 级嵌入式声景微内核：通过 libpd、STK 或 Faust C++ 裸机编译的程序化声景固件直接植入睡眠耳机芯片、智能助眠灯及车载小憩座舱，彻底摆脱手机蓝牙与云端流媒体依赖。

### 08. YouTube / B站 7×24 小时无人音乐电台自动化推流基建

- [ ] AI 生成式无版权音乐无限流编排：将本地轻量化音乐生成模型或批量预渲染 AI Lo-Fi/环境音曲库接入 Liquidsoap 动态队列，彻底消除商业直播的版权下架（DMCA/版权静音）风险。
- [ ] 下一代推流传输协议普及（SRT / Enhanced RTMP / WHIP）：YouTube 与主流云直播边缘节点加速支持 HEVC/AV1 Enhanced RTMP 与 WebRTC WHIP 接入，在同等画质下节省 40% 以上上行带宽成本。
- [ ] 平台反同质化审核与轻量级实时动态视觉：针对平台对纯静态/短循环画面的限流机制，基于轻量 GLSL Shader、FFmpeg 实时频谱滤镜（showcqt/showwaves）或无头 WebGL 渲染低开销昼夜天气变化场景成为标配。
- [ ] AI 虚拟电台 DJ 与弹幕智能交互闭环：结合直播间弹幕监听 API、LLM 与低延迟情感 TTS，在两首曲目 Crossfade 间隙自动播报观众点歌祝福、整点天气与陪伴式夜间电台口播。
- [ ] 单机多频道矩阵的极低功耗编排：利用预编码 TS/FLV 切片级拼接与编码缓存复用（如 KPlayer 缓存机制及 MediaMTX 零转码转发），在单台低配 VPS 上并发支撑 5~10 个垂直细分风格音乐电台。
- [ ] 边缘自托管与公域平台联播沉淀私域：通过 Restreamer 一流多推同时覆盖 YouTube、B站公域获客，并将忠实听众沉淀至 Owncast + ActivityPub 联邦宇宙独立电台社区。

### 09. AI 人声降噪、伴奏分轨与有声书/播客广播级响度母带

- [ ] 免声码器复数 STFT 域条件流匹配（Vocoder-Free Flow Matching，如 UniverSR）全面替代慢速扩散模型，实现零相位伪影的任意采样率实时语音超分
- [ ] 端侧 AI PC NPU 原生音频效果链普及（如 OpenVINO 与 CoreML 本地推理），在系统声卡层实现亚 10ms 延迟的深度降噪、去混响与防爆音限幅
- [ ] 目标说话人提取（Target Speaker Extraction）与空间声学分离融合，在多人串麦播客录制中无需独立分轨麦克风即可无损拆解单人干声
- [ ] 专门针对神经编解码器（Neural Audio Codec）与端到端大模型 TTS 高频金属底噪、呼吸断裂伪影的轻量级极速后处理模型（如 LavaSR 路线）成为语音 Agent 标配
- [ ] LLM 驱动的语义感知自动混音与母带 Agent，根据播客情绪起伏自动编排背景配乐闪避（Auto-Ducking）、停顿气口修剪与多平台差异化 LUFS 导出
- [ ] 结合心理声学掩蔽模型与瞬态相位优化的开源神经母带限制器（如 PhaseLimiter 演进方向），在高响度压限下彻底消除人声齿音刺耳感与互调失真

### 10. 开源播客托管系统、Podcasting 2.0 RSS 与多平台分发

- [ ] 客户端动态广告与时间戳解耦标准（Client-Side Ad Insertion & RSS VAST）：追踪 Podcasting 2.0 社区将广告提示点与正片分离的协议演进，解决服务端 DAI 音频拼接破坏外挂逐字稿与 JSON 章节时间轴同步的行业痛点。
- [ ] 联邦宇宙去中心化播客社交（ActivityPub & Fediverse Podcasting）：追踪 Castopod 等开源平台将播客频道映射为 ActivityPub 联邦节点的落地普及，打通跨泛用型客户端与 Mastodon 的开放评论互动。
- [ ] 音视频多源同发协议（<podcast:alternateEnclosure> 与 HLS 流式播客）：关注单一开放 RSS 源同时承载纯音频 MP3 与高清视频流（Video Podcast）的多平台兼容进展，打破视频播客对封闭平台的上传绑定。
- [ ] AI Agent 原生播客检索与秒级知识引用（Podcast MCP & 结构化逐字稿）：依托 Podcast Index MCP Server 与标准化同步字幕标签，播客音频正升级为大模型可跨节目检索并精确引用时间戳的结构化知识库。
- [ ] 隐私优先与公开可审计下载归因（OP3 开放测量生态）：随着广告主对商业播客数据透明度的要求提升，零原始 IP 存储、第三方公开可验证的开源前缀统计正成为独立播客商业化询价的新信任标准。
- [ ] 边缘计算 Serverless 动态音频拼接与实时 ID3 重写：利用 Cloudflare Workers 与 R2 等边缘设施按请求动态拼装前中贴片并实时修正二进制 ID3v2 CHAP 偏移量，使独立创作者低成本拥有企业级 DAI 能力。

### 11. 有声书出海 (ACX/Spotify/Google Play)、商业配音与音频变现指南

- [ ] Audible ACX Voice Replica 与 KDP Virtual Voice 向非美国本土作者、多语种市场及第三方工作室授权接口的开放进程
- [ ] Spotify Premium Audiobooks 订阅时长池（Listening Hours Pool）跨国扩张后的单小时流媒体分账费率波动与多角色戏剧化有声书权重变化
- [ ] 欧盟《人工智能法案》（EU AI Act）与美国各州数字分身法案（如加州 AB 2602 / ELVIS Act）对商业配音合同中 AI 声纹克隆知情同意及二次转授权的强制约束
- [ ] SAG-AFTRA 数字声纹复制品（Digital Voice Replica）工会最低保障费率向非工会（Non-Union / GVAA）企业多语种广告与游戏配音市场的传导效应
- [ ] 端侧开源多角色情感对话大模型（如 Kokoro 演进生态与零样本跨语种韵律迁移）对长篇有声书制作成本趋零化的冲击与平台反垃圾审核升级
- [ ] EPUB 3 Media Overlays（音文逐句同步高亮有声电子书）在海外教育出版、语言学习及短视频联动引流变现中的规模化商业落地

### 12. 语音大模型、音频 DSP、播客制作与音乐 AI 精选大合集

- [ ] 端到端原生全双工语音大模型（Full-Duplex Native SpeechLMs）与超低比特率语义-声学解耦神经音频编解码器（Neural Audio Codecs）演进
- [ ] 可微分数字信号处理（DDSP / Differentiable DSP）与神经网络音效器在 VST3/CLAP 宿主插件中的端侧实时推理落地
- [ ] 毫秒级端到端延迟的 Voice AI Agent 实时通信栈（WebRTC + 端侧语义级话轮转换 Turn-taking 与情绪感知反馈）
- [ ] 面向分轨可控创作（Stem-level Controllable Generation）与 MIDI/符号协同编辑的新一代开源生成式音乐大模型
- [ ] 基于 WebGPU 与 AudioWorklet 的浏览器原生零安装 DAW、空间音频渲染引擎及高帧率声画交互可视化管线
- [ ] 播客与长音频生产的 AI 原生工作流：基于文本转录的非破坏性多轨剪辑、说话人日志（Speaker Diarization）与自动响度母带标准化
