# 01. 旗舰开源 TTS 与零样本声音克隆大模型 (Fish/CosyVoice/F5)

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/#cat=flagship-tts-cloning) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖 2024—2026 年 GitHub 最具代表性的旗舰开源 TTS 与零样本声音克隆大模型，囊括自回归语音 LLM（Fish Speech / Orpheus / IndexTTS / Spark-TTS）、LLM+流匹配混合双向流式架构（CosyVoice 2/3 / FireRedTTS）、非自回归流匹配 DiT 与掩码生成（F5-TTS / MaskGCT / MegaTTS 3）、少样本微调工作流（GPT-SoVITS）、副语言情感控制（Chatterbox / Zonos）、多人播客对话模型（Dia / CSM / MOSS-TTSD）及权威评测基准（Seed-TTS-Eval）。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **313,673** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、架构演进：四大生成范式齐头并进
开源语音合成（TTS）与零样本声音克隆已完成从传统声学流水线向生成式大模型的代际跨越，收敛出四大核心技术路线：
1. **自回归/双自回归语音 LLM**：以 **Fish Speech (OpenAudio)**、**Orpheus-TTS**、**IndexTTS** 与 **Spark-TTS** 为代表，利用离散语音编解码器（DAC、FSQ、BiCodec）配合 Llama/Qwen 主干建模，实现无音素（Phoneme-free）跨语种混读，并在笑声、叹息等副语言（Paralinguistics）与上下文情绪推理上展现涌现能力。
2. **LLM + 因果流匹配混合架构**：以 **CosyVoice 2/3** 与 **FireRedTTS** 为核心，前端用 LLM 预测语义韵律 Token，后端以块感知流匹配（Chunk-aware Flow Matching）重建频谱，打通双向流式管线，首包延迟低至 150ms 级。
3. **非自回归流匹配与掩码生成**：以 **F5-TTS**、**MegaTTS 3** 与 **MaskGCT** 为标杆，摒弃脆弱的强制对齐与音素时长预测，通过 Diffusion Transformer（DiT）或掩码编解码并行合成，兼具高推理吞吐与发音鲁棒性。
4. **无分词器连续表征架构**：以 **VoxCPM** 为前沿代表，绕开离散量化信息损耗，直接在连续声学潜空间自回归生成母带级音质。

### 二、工程落地与场景选型矩阵
- **实时对话智能体（Voice Agent）**：优选原生支持 `vLLM` / `TensorRT-LLM` 加速的 **CosyVoice 2** 与 **Orpheus-TTS**；无 GPU 的端侧/桌面软件优选 **Pocket TTS**。
- **影视游戏配音与虚拟 IP**：需中文多音字拼音纠偏与严格口型时长控制选 **IndexTTS-2**；拥有 1 分钟以上干声且追求极致角色还原度选 **GPT-SoVITS** 微调；戏剧化情绪夸张度调节选 **Chatterbox** 或 **Zonos**。
- **多角色 AI 播客与长对话**：推荐原生支持多说话人标签交替与自然呼吸停顿的 **Dia**、**MOSS-TTSD** 与 **CSM**。
- **商用合规与客观基准**：优先选用 MIT / Apache-2.0 授权（同时核查模型权重许可）的 **F5-TTS**、**CosyVoice**、**Zonos**，并基于 **Seed-TTS-Eval** 统一考核字错率（WER/CER）与说话人相似度（SIM）。

## ⚡ 实操落地路线

1. 需求定界与合规筛查：明确业务对首包延迟（实时交互 <200ms vs 离线配音）、目标语种/方言以及商用开源协议（核对代码与模型权重是否为 MIT / Apache-2.0）的硬性约束。
2. 参考干声采集与预处理：准备 3~15 秒无背景音乐与混响的高信噪比参考干声（若采用 GPT-SoVITS 少样本微调则准备 1~5 分钟干声，经 UVR5 去伴奏、响度归一化与精准文本转录对齐）。
3. 基座模型路由与细粒度控制：实时流式 Agent 接入 CosyVoice 2 或 Orpheus-TTS；快速零样本克隆采用 F5-TTS；影视口型对齐与多音字纠偏采用 IndexTTS-2；多人播客剧本采用 Dia 或 MOSS-TTSD，并注入副语言标签或情感向量。
4. 推理引擎加速与服务化封装：针对 LLM 基座启用 vLLM、TensorRT-LLM 或 PyTorch 2 `torch.compile` 加速，针对端侧启用 GGUF / 纯 CPU 流式运行时（如 Pocket TTS），封装为 WebSocket / gRPC 流式音频服务。
5. 客观基准回归与防伪水印植入：使用 Seed-TTS-Eval 自动化评测合成音频的字错率（WER/CER）与说话人余弦相似度（SIM），并在出厂音频中嵌入隐式声学水印与伦理授权校验。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["输入层：目标文本 + 3~10秒参考干声 + 情感/副语言指令"] --> B{"业务场景与生成范式路由"}
    B -->|"低延迟实时 Voice Agent"| C["双向流式 LLM 路线：CosyVoice 2 / Orpheus-TTS / Pocket TTS"]
    B -->|"高吞吐开箱零样本克隆"| D["非自回归流匹配/掩码路线：F5-TTS / MaskGCT / MegaTTS 3"]
    B -->|"影视动漫配音与极致还原"| E["可控时长与少样本微调路线：IndexTTS-2 / GPT-SoVITS / Fish Speech"]
    B -->|"多人播客与戏剧化情绪"| F["拟真对话与情感控制路线：Dia / Chatterbox / Zonos / MOSS-TTSD"]
    C --> G["推理加速与运行时：vLLM / TensorRT-LLM / torch.compile / CPU SIMD"]
    D --> G
    E --> G
    F --> G
    G --> H["声码器重构与交付质检：BigVGAN / Vocos + 声学水印 + Seed-TTS-Eval 评测"]
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Fish Speech (OpenAudio)**](https://github.com/fishaudio/fish-speech) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 必看核心 | ⭐ 34.4k<br><sub>2026-12-07</sub> | Fish Audio 开源的旗舰级多语种零样本 TTS 与声音克隆大模型（涵盖 Fish Speech 1.5 及 OpenAudio S1 系列），凭极高自然度与跨语种泛化能力长期稳居开源语音赛道第一梯队。<br><sub>💡 采用无音素（Phoneme-free）设计与 Dual-AR 双自回归架构结合高压缩声学编解码器，彻底摆脱 G2P 音素词典依赖；支持中、英、日、韩、法、德、阿、西等多语种零样本跨语种混读…</sub> | `克隆仓库后通过 `pip install -e .` 安装依赖，支持启用 `--compile`（PyTorch 2 `torch.com…` |
| 2 | [**Chatterbox**](https://github.com/resemble-ai/chatterbox) | 情感夸张控制与副语言合成大模型 (Expressive & Paralinguistic TTS) | `GitHub Repo` | 必看核心 | ⭐ 29.4k<br><sub>2026-12-26</sub> | 音频安全与语音大厂 Resemble AI 开源的生产级零样本 TTS 模型家族（MIT 协议），在盲测表现力与音色相似度上媲美 ElevenLabs，具备独特的情感夸张度滑块控制。<br><sub>💡 业内罕见提供显式情感夸张度/戏剧张力调节（Exaggeration & CFG Weight）的开源零样本模型，后续扩展出支持 23+ 语种的 Chatterbox-Multilingua…</sub> | `直接执行 `pip install chatterbox-tts` 即可在 Python 中通过 `ChatterboxTTS.from_…` |
| 3 | [**IndexTTS (IndexTTS-2 / 2.5)**](https://github.com/index-tts/index-tts) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 必看核心 | ⭐ 25.7k<br><sub>2026-09-29</sub> | Bilibili（哔哩哔哩）IndexTeam 开源的工业级可控自回归零样本语音大模型，专为影视动漫译制配音、数字人口型对齐与高表现力情感朗读打造。<br><sub>💡 支持字符与拼音混合输入以精准纠正中文多音字，通过标点精确控制停顿节奏；在 IndexTTS-2 / 2.5 中突破性地攻克了自回归 TTS 难以精确控制合成时长的痛点，同时实现音色与情感特…</sub> | `克隆 `https://github.com/index-tts/index-tts` 后使用 `uv` 或 `pip` 安装依赖，从 H…` |
| 4 | [**CosyVoice (CosyVoice 2 / 3.0)**](https://github.com/QwenAudio/CosyVoice) | LLM + 流匹配混合语音大模型 (Hybrid LLM-Flow) | `GitHub Repo` | 必看核心 | ⭐ 25.1k<br><sub>2026-12-11</sub> | 阿里通义语音团队开源的生产级多语种语音生成大模型家族，支持 3~5 秒零样本跨语种克隆、自然语言情感/方言指令控制以及超低延迟双向流式合成。<br><sub>💡 CosyVoice 2 引入有限标量量化（FSQ）提升码本利用率，直接复用 Qwen2.5 预训练语言模型主干，并设计因果块感知流匹配（Chunk-aware Causal Flow Ma…</sub> | `通过 `git clone --recursive https://github.com/FunAudioLLM/CosyVoice.gi…` |
| 5 | [**F5-TTS**](https://github.com/SWivid/F5-TTS) | 非自回归流匹配与扩散架构 (NAR Flow Matching / DiT) | `GitHub Repo` | 必看核心 | ⭐ 15.8k<br><sub>2026-12-29</sub> | 基于流匹配（Flow Matching）与 Diffusion Transformer（DiT）的全非自回归零样本语音合成系统，以架构极简、推理高速、MIT 宽松开源协议成为工业界最受欢迎的克隆基座之一。<br><sub>💡 摒弃复杂的音素时长预测器、文本编码器与强制对齐模块，直接将输入字符填充至与参考音频匹配的长度，结合 ConvNeXt V2 文本表征精炼与 Sway Sampling 推理阶段流步采样策略…</sub> | `支持直接通过 `pip install f5-tts` 安装官方 Python 包，运行 `f5-tts_infer-gradio` 启动…` |
| 6 | [**MaskGCT (Amphion)**](https://github.com/open-mmlab/Amphion) | 掩码生成式编解码架构 (Masked Generative Codec TTS) | `GitHub Repo` | 必看核心 | ⭐ 10.4k<br><sub>2026-03-25</sub> | 收录于 OpenMMLab Amphion 音频生成工具箱中的 ICLR 2025 旗舰模型（Masked Generative Codec Transformer），开创全非自回归两阶段掩码预测零样本 TTS 范式。<br><sub>💡 采用“文本→自监督语义 Token（T2S）”与“语义 Token→声学编解码 Token（S2A）”两阶段掩码预测（Mask-and-Predict）学习范式，基于 10 万小时级 Em…</sub> | `克隆 `open-mmlab/Amphion` 仓库后进入 `models/tts/maskgct/` 配置环境，通过 `huggingf…` |
| 7 | [**Orpheus-TTS**](https://github.com/canopyai/Orpheus-TTS) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 必看核心 | ⭐ 6.45k<br><sub>2025-12-05</sub> | Canopy Labs 基于 Llama-3B 主干构建的开源共情语音大模型，以类人呼吸感、极低流式延迟与成熟的 vLLM / GGUF 本地部署生态著称。<br><sub>💡 基于 Llama-3B 架构进行端到端语音-文本联合预训练与微调，充分发挥 LLM 对话语境理解优势；支持零样本声音克隆及 `<laugh>`、`<sigh>`、`<gasp>`、`<ya…</sub> | `通过 `pip install orpheus-speech` 安装（底层调用 vLLM 高速推理），使用 `OrpheusModel(m…` |
| 8 | [**GPT-SoVITS**](https://github.com/RVC-Boss/GPT-SoVITS) | 零样本与少样本微调全栈工作流 (Few-Shot & Zero-Shot WebUI) | `GitHub Repo` | 必看核心 | ⭐ 374<br><sub>2026-11-11</sub> | GitHub 星标量最高的零样本与少样本（1 分钟微调）声音克隆全栈工具链，历经 v2/v3/v4 架构升级，是虚拟主播、游戏 MOD 配音与有声读物制作领域的事实标准。<br><sub>💡 支持 5 秒参考音频零样本即时克隆，更核心的优势在于仅需 1 分钟目标人物干声即可在数分钟内完成 Few-Shot 微调，获得远超纯零样本方案的音色还原度与咬字习惯；内置 UVR5 人声伴…</sub> | `Windows 用户可直接下载官方免配置整合包运行 `go-webui.bat`，Linux/Docker 用户可通过 `docker c…` |
| 9 | [**Dia**](https://github.com/nari-labs/dia) | 多人播客与拟真对话语音模型 (Conversational & Dialogue TTS) | `GitHub Repo` | 强烈推荐 | ⭐ 19.4k<br><sub>2025-11-19</sub> | Nari Labs 开源的 1.6B 参数对话优先（Dialogue-First）语音生成模型，专为单次生成堪比 NotebookLM Audio Overview 级别的多人拟真播客与角色互动而设计。<br><sub>💡 原生围绕对话剧本设计，支持在文本中直接通过 `[S1]`、`[S2]` 标签在单次前向推理中生成多角色自然交替、语气承接的双人对话；可通过传入带剧本转录的参考音频同时固定多个角色的克隆音色…</sub> | `支持 `pip install git+https://github.com/nari-labs/dia.git` 或克隆后运行 `pyt…` |
| 10 | [**CSM (Conversational Speech Model)**](https://github.com/SesameAILabs/csm) | 多人播客与拟真对话语音模型 (Conversational & Dialogue TTS) | `GitHub Repo` | 强烈推荐 | ⭐ 14.8k<br><sub>2025-05-27</sub> | 因超拟真语音助手 Demo 轰动业界的 Sesame AI 开源的 1B 对话语音生成模型，通过联合接收文本与历史语音上下文生成极具临场感的交互回应。<br><sub>💡 采用双自回归 Transformer 协同设计（主干 Llama 建模跨模态上下文与语义第零层码本，轻量级音频解码器重建其余 Mimi RVQ 声学码本）；其最大差异化优势在于输入历史多轮…</sub> | `克隆仓库安装依赖并登录 Hugging Face 获取 `sesame/csm-1b` 与 Llama-3.2-1B 访问权限后，调用 `…` |
| 11 | [**Spark-TTS**](https://github.com/SparkAudio/Spark-TTS) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 强烈推荐 | ⭐ 11.0k<br><sub>2025-04-09</sub> | 基于 Qwen2.5 与创新单流解耦编解码器 BiCodec 的高效开源语音大模型，以单一 LLM 链路同时打通零样本克隆与细粒度属性可控捏声。<br><sub>💡 独创单流解耦语音编解码器（BiCodec），将音频分解为承载语言内容的低比特率语义 Token 与承载说话人音色属性的定长全局 Token；无需额外级联流匹配或扩散声学模型，仅凭 Qwen…</sub> | `克隆仓库并安装依赖后，下载 Hugging Face `SparkAudio/Spark-TTS-0.5B` 权重，运行 `python…` |
| 12 | [**Zonos**](https://github.com/Zyphra/Zonos) | 情感夸张控制与副语言合成大模型 (Expressive & Paralinguistic TTS) | `GitHub Repo` | 强烈推荐 | ⭐ 7.25k<br><sub>2025-03-05</sub> | Zyphra 开源的高表现力多语种条件化语音克隆大模型家族（含 Transformer / Mamba Hybrid 架构及后续 ZONOS 系列），支持 44.1kHz 超清输出与多维声学情感条件调节。<br><sub>💡 提供纯 Transformer 与 Transformer-SSM（Mamba 混合状态空间模型）双骨干架构版本，基于 20 万小时多语种语音训练（支持英、日、中、法、德等）；输入 10~…</sub> | `需系统安装 `espeak-ng` 依赖后克隆仓库执行 `uv sync`，支持运行 `uv run gradio_interface.p…` |
| 13 | [**MegaTTS 3**](https://github.com/bytedance/MegaTTS3) | 非自回归流匹配与扩散架构 (NAR Flow Matching / DiT) | `GitHub Repo` | 强烈推荐 | ⭐ 6.12k<br><sub>2026-06-15</sub> | 字节跳动与浙江大学联合开源的稀疏对齐增强型潜空间 Diffusion Transformer（DiT）零样本语音大模型，兼具轻量高速推理与中英口音强度细粒度调节能力。<br><sub>💡 以约 0.45B 参数的轻量化潜空间扩散 Transformer 主干，创新引入稀疏对齐增强引导机制，解决了非自回归模型注意力对齐不稳与精细韵律难控的问题；不仅支持极少步数采样的高清中英双…</sub> | `克隆仓库配置 Python 环境，从 Hugging Face 或 Google Drive 下载预训练 Diffusion Transf…` |
| 14 | [**VoxCPM**](https://github.com/OpenBMB/VoxCPM) | 无离散分词连续表征语音大模型 (Tokenizer-Free Continuous TTS) | `GitHub Repo` | 前沿追踪 | ⭐ 45.8k<br><sub>2026-11-09</sub> | 面壁智能与清华大学 OpenBMB 社区开源的无分词器（Tokenizer-Free）连续空间语音生成大模型，突破离散语音码本瓶颈，实现母带级自然度与创意声音设计。<br><sub>💡 摒弃传统离散 RVQ 语音 Tokenizer 带来的信息压缩损失与伪影，采用端到端扩散自回归架构直接在连续声学空间生成语音表征；支持高度拟真的零样本音色与口音韵律克隆、基于上下文语义的自…</sub> | `通过 `pip install voxcpm` 安装官方 SDK，可在 Python 中直接实例化 `VoxCPM.from_pretra…` |
| 15 | [**Pocket TTS**](https://github.com/kyutai-labs/pocket-tts) | 端侧轻量级实时流式克隆引擎 (Edge & CPU Streaming TTS) | `SDK/Library` | 前沿追踪 | ⭐ 10.8k<br><sub>2026-12-28</sub> | 法国开放科学实验室 Kyutai（Moshi 研发团队）开源的超轻量级端侧流式 TTS 与声音克隆库，无需 GPU 即可在标准 CPU 上实现实时零样本克隆。<br><sub>💡 参数量精简至约 100M 级别，完全无需独立 GPU 即可在普通笔记本或桌面 CPU 上实现数倍于实时的流式音频输出与极低首包延迟；难能可贵的是在如此极致的体积下依然保留了零样本参考音频声…</sub> | `直接运行 `pip install pocket-tts` 或 `uvx pocket-tts serve` 即可在纯 CPU 环境下启动…` |
| 16 | [**Higgs Audio**](https://github.com/boson-ai/higgs-audio) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 前沿追踪 | ⭐ 8.43k<br><sub>2026-12-11</sub> | Boson AI 开源的大规模文本-音频多模态基座大模型（Higgs Audio v2），在零样本声音克隆、长篇有声情绪起伏与多说话人剧本合成基准上表现突出。<br><sub>💡 由前 AWS AI 科学家团队创立的 Boson AI 打造（Higgs Audio v2 基于 Llama-3.2-3B 主干与自研双编码器统一音频 Tokenizer，经千万小时级音频…</sub> | `克隆仓库或使用官方 Docker 镜像部署，兼容 `vLLM` 风格 OpenAI Audio API 服务化封装，可通过 `exampl…` |
| 17 | [**MOSS-TTSD**](https://github.com/OpenMOSS/MOSS-TTSD) | 多人播客与拟真对话语音模型 (Conversational & Dialogue TTS) | `GitHub Repo` | 前沿追踪 | ⭐ 1.44k<br><sub>2026-12-01</sub> | 复旦大学 OpenMOSS 团队开源的中英多语种长时多说话人对话合成大模型，解决长篇 AI 播客合成中的音色串音与口语韵律僵硬痛点。<br><sub>💡 专为长篇口语化双人对话（Text-to-Spoken-Dialogue）设计，基于 Qwen3 主干与超低比特率 XY-Tokenizer 离散编解码技术，支持单次连续合成超长多轮播客音频…</sub> | `克隆仓库配置 Python 环境后，加载 Hugging Face `fnlp/MOSS-TTSD-v0.5`（或更新版本）权重，同时内置…` |
| 18 | [**FireRedTTS**](https://github.com/FireRedTeam/FireRedTTS) | LLM + 流匹配混合语音大模型 (Hybrid LLM-Flow) | `GitHub Repo` | 前沿追踪 | ⭐ 924<br><sub>2025-09-28</sub> | 小红书 FireRedTeam 开源的工业级基础语音生成大模型系列，针对小红书 UGC 视频配音、实时直播互动与多角色播客对话进行了深度声学优化。<br><sub>💡 采用语义感知语音 Tokenizer 将语音映射为富含上下文的离散表征，由 LLM 生成语义 Token 并经流匹配声学解码器与 BigVGAN 还原波形；家族后续迭代出支持流式实时合成的…</sub> | `克隆对应仓库并安装依赖后，从 Hugging Face `FireRedTeam` 组织拉取预训练模型检查点，通过 Python `Fir…` |
| 19 | [**OpenVoice**](https://github.com/myshell-ai/OpenVoice) | 解耦音色克隆与风格迁移组件 (Modular Timbre Cloning) | `SDK/Library` | 进阶扩展 | ⭐ 38.5k<br><sub>2025-04-19</sub> | MyShell 联合麻省理工学院开源的即时音色克隆与跨语种音色移植组件（OpenVoice v2），作为模块化后处理引擎广泛用于各类 TTS 流水线。<br><sub>💡 开创性地将“基础语音韵律/语种/情绪生成”与“目标人物音色特征克隆（Tone Color Converter）”彻底解耦；开发者可以使用任意基础 TTS（如 MeloTTS、ChatTTS…</sub> | `安装 `openvoice` 与配套多语种底模 `MeloTTS` 后，通过 `ToneColorConverter` 提取短短几秒参考音…` |
| 20 | [**Seed-TTS-Eval**](https://github.com/BytedanceSpeech/seed-tts-eval) | 零样本语音克隆权威评测基准 (Evaluation & Benchmark) | `Paper/Dataset` | 进阶扩展 | ⭐ 1.61k<br><sub>2024-06-14</sub> | 字节跳动语音团队开源的零样本 TTS 与声音克隆客观评测基准套件，已成为 CosyVoice、F5-TTS、MaskGCT、IndexTTS 等全体旗舰模型横评的行业黄金标准。<br><sub>💡 收录中英文域外真实测试集及绕口令/复杂难句硬核子集（Hard Test Set），标准化集成了基于 Whisper-large-v3（英文 WER）与 Paraformer-zh（中文 C…</sub> | `克隆仓库下载测试音频元数据清单后，将待测开源 TTS 批量合成的结果按约定目录组织，执行 `cal_wer.sh` 与 `cal_sim.…` |
| 21 | [**Step-Audio**](https://github.com/stepfun-ai/Step-Audio) | 端到端多模态语音与情感编辑系统 (End-to-End Audio LLM) | `GitHub Repo` | 进阶扩展 | ⭐ 50<br><sub>2026-03-16</sub> | 阶跃星辰开源的生产级多模态语音交互与可控语音合成系统，涵盖轻量级 3B 专属 TTS 模型及支持细粒度情绪、语速、副语言编辑的衍生生态。<br><sub>💡 开源端到端百亿/千亿级语音理解与生成框架及独立轻量级 TTS 引擎（Step-Audio-TTS-3B 与后续强化学习语音编辑模型 Step-Audio-EditX）；采用语义+声学双码本…</sub> | `克隆 `stepfun-ai/Step-Audio` 仓库，可单独加载轻量化 `Step-Audio-TTS-3B` 权重在单张消费级 G…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 无离散分词器连续潜空间语音大模型（Tokenizer-Free Continuous Speech LM，如 VoxCPM2 路线）消除 RVQ 量化音质损耗
- [ ] 基于强化学习（GRPO / DPO）的后训练对齐技术在开源 TTS 中的普及，显著降低长句跳字、复读率（WER）并提升极端情绪稳定性
- [ ] 原生双向全双工流式合成与端到端语音大模型（Speech-to-Speech Omni LLM）深度融合，首包延迟全面进入 sub-100ms 时代
- [ ] 时长严格可控的零样本配音技术（如 IndexTTS-2 时长解耦机制）推动影视译制、短视频出海口型同步（Lip-Sync）全自动化
- [ ] 端侧 NPU/CPU 超轻量级实时零样本克隆模型（100M~350M 参数级，如 Pocket TTS 与 Chatterbox Turbo）在手机与本地游戏引擎普及
- [ ] 开源语音防伪溯源与隐式神经声学水印（如 Resemble Perth Watermarker）成为商业级开源克隆模型的默认合规标配

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
