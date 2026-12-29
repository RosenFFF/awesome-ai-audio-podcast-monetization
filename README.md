# Awesome AI Audio, Audiobooks, 24/7 Music Channels & Voice Monetization

> 声音经济全景变现库：AI 多角色有声书生成、播客自动化制作与笔记、声音克隆与商业配音、AI 音乐/白噪音助眠频道 24h 无人推流、音频后期母带与版权变现

[![Interactive Portal](https://img.shields.io/badge/🌐_在线交互式可视化门户-GitHub_Pages-1B4DFF?style=for-the-badge)](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/) [![Items](https://img.shields.io/badge/精选收录-234_条-0D9488?style=for-the-badge)](#完整分类索引表) [![Stars](https://img.shields.io/badge/覆盖_GitHub_Stars-1,465,447-D97706?style=for-the-badge)](INDEX.md) [![Auto Update](https://img.shields.io/github/actions/workflow/status/RosenFFF/awesome-ai-audio-podcast-monetization/scheduled-update.yml?style=for-the-badge&label=定时自动更新)](https://github.com/RosenFFF/awesome-ai-audio-podcast-monetization/actions/workflows/scheduled-update.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](LICENSE)

**最后同步日期**：`2026-12-29` ｜ **GitHub 已核验开源项目**：`213` 个 ｜ **未来追踪留空槽位**：`73` 个 ｜ **自动更新频率**：每周一 10:00 (UTC+8) 自动同步

## 🌐 快速入口

- **交互式可视化门户**：👉 [https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/)（支持全文搜索、多维筛选、统计图表、索引表/卡片/架构视图切换与一键复制；本地 clone 后直接双击 `docs/index.html` 同样可用）
- **一页全量索引大表**：👉 [INDEX.md](INDEX.md)（全部条目扁平汇总，方便 `Ctrl+F` 极速检索）
- **未来留空扩展与定时发现池**：👉 [BACKLOG.md](BACKLOG.md)（预留更新槽位 + 定时巡检候选队列）
- **更新日志与贡献指南**：👉 [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

## 🗺️ 知识体系全景架构

```mermaid
flowchart LR
    V["01 顶级语音与克隆<br>开源 TTS / 情感多角色配音"] --> B["02 有声书与 AI 播客<br>EPUB转有声书 / 双人对话播客"] --> M["03 AI 音乐与 24/7 频道<br>Lo-Fi 助眠音乐 / 无人直播推流"] --> R["04 母带后期与多渠道变现<br>降噪分轨 / Audible / 配音商单"]
```

## 🗂️ 12 大核心方向分类总览

| 编号 | 分类方向 | 精选数 | 累计 Stars | 核心定位 | 深度专题文档 | 留空槽位 |
| :-: | :--- | :-: | :-: | :--- | :-: | :-: |
| 01 | [**旗舰开源 TTS 与零样本声音克隆大模型 (Fish/CosyVoice/F5)**](#cat-01-flagship-tts-cloning) | **21** | ⭐ 313.7k | 全面覆盖 2024—2026 年 GitHub 最具代表性的旗舰开源 TTS 与零样本声音克隆大模型，囊括自回归语音 LLM（Fish Speech / Orpheus /… | [专题指南 →](categories/01-flagship-tts-cloning.md) | 6 项 |
| 02 | [**超轻量端侧高速 TTS (Kokoro/Piper) 与实时全双工语音引擎**](#cat-02-realtime-edge-voice) | **18** | ⭐ 186.5k | 聚焦无需昂贵独立显卡即可在消费级 CPU、树莓派、移动端与浏览器中极速合成长篇有声书的超轻量 TTS 引擎（Kokoro-82M、Piper、MeloTTS、Pocket T… | [专题指南 →](categories/02-realtime-edge-voice.md) | 6 项 |
| 03 | [**电子书 (EPUB/PDF/TXT) 一键转多角色有声书开源工厂**](#cat-03-ebook-to-audiobook-tools) | **18** | ⭐ 37.5k | 聚焦将 EPUB、PDF、TXT 等整本电子书自动清洗分章、利用 NLP/LLM 识别对话角色与情感归属、调度本地高拟真 TTS 与零样本声音克隆引擎分轨配音，并封装为带原生… | [专题指南 →](categories/03-ebook-to-audiobook-tools.md) | 7 项 |
| 04 | [**AI 双人对话播客自动生成引擎 (NotebookLM 开源替代)**](#cat-04-ai-podcast-generators) | **18** | ⭐ 197.7k | 全面覆盖对标 Google NotebookLM Audio Overviews 的开源 AI 双人/多人对话播客自动生成技术栈，涵盖多模态文档转播客 Python SDK、… | [专题指南 →](categories/04-ai-podcast-generators.md) | 6 项 |
| 05 | [**高精度语音转录、说话人分离 (Diarization) 与播客文稿提取**](#cat-05-asr-diarization-transcription) | **21** | ⭐ 271.8k | 面向播客后期“按文剪音”（Text-Based Editing）、多嘉宾访谈分角色归档与短视频高光二创的开源语音技术栈全景，涵盖高性能推理引擎（faster-whisper/… | [专题指南 →](categories/05-asr-diarization-transcription.md) | 6 项 |
| 06 | [**AI 音乐生成、Lo-Fi 专注器乐与冥想氛围曲开源生态**](#cat-06-ai-music-ambient-lofi) | **21** | ⭐ 128.3k | 聚焦零版权风险的消费级助眠、冥想氛围曲与 Lo-Fi 学习专注音乐技术栈，全面覆盖 MIT/合规商用开源音乐基础模型（ACE-Step、Stable Audio Open、D… | [专题指南 →](categories/06-ai-music-ambient-lofi.md) | 6 项 |
| 07 | [**程序化白噪音、自然雨声双耳节拍与沉浸声景合成**](#cat-07-procedural-soundscape-white-noise) | **17** | ⭐ 26.6k | 围绕无限不重复助眠雨声、篝火、海浪等自然声景物理建模、白/粉红/棕有色噪声谱塑形及双耳节拍（Binaural Beats）脑波夹带合成，系统梳理消费级开源混音应用、Web/跨… | [专题指南 →](categories/07-procedural-soundscape-white-noise.md) | 6 项 |
| 08 | [**YouTube / B站 7×24 小时无人音乐电台自动化推流基建**](#cat-08-unattended-24x7-streaming) | **21** | ⭐ 155.4k | 聚焦低成本云服务器（VPS）实现 YouTube Live 与 B站（Bilibili）7×24 小时不间断循环推流 Lo-Fi、助眠白噪音及电子音乐电台的全栈开源基建。涵盖… | [专题指南 →](categories/08-unattended-24x7-streaming.md) | 6 项 |
| 09 | [**AI 人声降噪、伴奏分轨与有声书/播客广播级响度母带**](#cat-09-vocal-separation-mastering) | **20** | ⭐ 108.1k | 聚焦居家非声学录音与 AI 生成语音（TTS/VC）迈向商业发行级音质的开源后处理全栈生态，系统覆盖伴奏与混响剥离（UVR5、Demucs、BS-RoFormer）、实时低延… | [专题指南 →](categories/09-vocal-separation-mastering.md) | 6 项 |
| 10 | [**开源播客托管系统、Podcasting 2.0 RSS 与多平台分发**](#cat-10-podcast-hosting-rss) | **21** | ⭐ 6.16k | 全面覆盖开源播客自托管平台（Castopod、Podlove 等）、Podcasting 2.0 RSS 扩展规范与 Podcast Index 开放 API、OP3 与 I… | [专题指南 →](categories/10-podcast-hosting-rss.md) | 6 项 |
| 11 | [**有声书出海 (ACX/Spotify/Google Play)、商业配音与音频变现指南**](#cat-11-audiobook-voiceover-monetization) | **17** | ⭐ 6.51k | 全面解析有声书出海平台（Audible ACX、Spotify for Authors、Voices by INaudio、Google Play Books、Apple B… | [专题指南 →](categories/11-audiobook-voiceover-monetization.md) | 6 项 |
| 12 | [**语音大模型、音频 DSP、播客制作与音乐 AI 精选大合集**](#cat-12-audio-ai-awesome-lists) | **21** | ⭐ 27.2k | 系统聚合 GitHub 高星音频与语音技术权威导航仓库（Awesome Lists），全面覆盖原生语音大模型（Audio/Speech LLM）、实时 Voice Agent… | [专题指南 →](categories/12-audio-ai-awesome-lists.md) | 6 项 |

## 📑 完整分类索引表

> 💡 提示：点击每个分类标题后的 **「深度综述与图谱」** 可阅读该方向的系统方法论、选型对比、实操路线与专属 Mermaid 图。

<a id="cat-01-flagship-tts-cloning"></a>

### 01. 旗舰开源 TTS 与零样本声音克隆大模型 (Fish/CosyVoice/F5)（21 条）

> 全面覆盖 2024—2026 年 GitHub 最具代表性的旗舰开源 TTS 与零样本声音克隆大模型，囊括自回归语音 LLM（Fish Speech / Orpheus / IndexTTS / Spark-TTS）、LLM+流匹配混合双向流式架构（CosyVoice 2/3 / FireRedTTS）、非自回归流匹配 DiT 与掩码生成（F5-TTS / MaskGCT / MegaTTS 3）、少样本微调工作流（GPT-SoVITS）、副语言情感控制（Chatterbox / Zonos）、多人播客对话模型（Dia / CSM / MOSS-TTSD）及权威评测基准（Seed-TTS-Eval）。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/01-flagship-tts-cloning.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Fish Speech (OpenAudio)**](https://github.com/fishaudio/fish-speech) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 必看核心 | ⭐ 34.4k | Fish Audio 开源的旗舰级多语种零样本 TTS 与声音克隆大模型（涵盖 Fish Speech 1.5 及 OpenAudio S1 系列），凭极高自然度与跨语种泛化能力长期稳居开源语音赛道第一梯队。 |
| [**Chatterbox**](https://github.com/resemble-ai/chatterbox) | 情感夸张控制与副语言合成大模型 (Expressive & Paralinguistic TTS) | `GitHub Repo` | 必看核心 | ⭐ 29.4k | 音频安全与语音大厂 Resemble AI 开源的生产级零样本 TTS 模型家族（MIT 协议），在盲测表现力与音色相似度上媲美 ElevenLabs，具备独特的情感夸张度滑块控制。 |
| [**IndexTTS (IndexTTS-2 / 2.5)**](https://github.com/index-tts/index-tts) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 必看核心 | ⭐ 25.7k | Bilibili（哔哩哔哩）IndexTeam 开源的工业级可控自回归零样本语音大模型，专为影视动漫译制配音、数字人口型对齐与高表现力情感朗读打造。 |
| [**CosyVoice (CosyVoice 2 / 3.0)**](https://github.com/QwenAudio/CosyVoice) | LLM + 流匹配混合语音大模型 (Hybrid LLM-Flow) | `GitHub Repo` | 必看核心 | ⭐ 25.1k | 阿里通义语音团队开源的生产级多语种语音生成大模型家族，支持 3~5 秒零样本跨语种克隆、自然语言情感/方言指令控制以及超低延迟双向流式合成。 |
| [**F5-TTS**](https://github.com/SWivid/F5-TTS) | 非自回归流匹配与扩散架构 (NAR Flow Matching / DiT) | `GitHub Repo` | 必看核心 | ⭐ 15.8k | 基于流匹配（Flow Matching）与 Diffusion Transformer（DiT）的全非自回归零样本语音合成系统，以架构极简、推理高速、MIT 宽松开源协议成为工业界最受欢迎的克隆基座之一。 |
| [**MaskGCT (Amphion)**](https://github.com/open-mmlab/Amphion) | 掩码生成式编解码架构 (Masked Generative Codec TTS) | `GitHub Repo` | 必看核心 | ⭐ 10.4k | 收录于 OpenMMLab Amphion 音频生成工具箱中的 ICLR 2025 旗舰模型（Masked Generative Codec Transformer），开创全非自回归两阶段掩码预测零样本 TTS 范式。 |
| [**Orpheus-TTS**](https://github.com/canopyai/Orpheus-TTS) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 必看核心 | ⭐ 6.45k | Canopy Labs 基于 Llama-3B 主干构建的开源共情语音大模型，以类人呼吸感、极低流式延迟与成熟的 vLLM / GGUF 本地部署生态著称。 |
| [**GPT-SoVITS**](https://github.com/RVC-Boss/GPT-SoVITS) | 零样本与少样本微调全栈工作流 (Few-Shot & Zero-Shot WebUI) | `GitHub Repo` | 必看核心 | ⭐ 374 | GitHub 星标量最高的零样本与少样本（1 分钟微调）声音克隆全栈工具链，历经 v2/v3/v4 架构升级，是虚拟主播、游戏 MOD 配音与有声读物制作领域的事实标准。 |
| [**Dia**](https://github.com/nari-labs/dia) | 多人播客与拟真对话语音模型 (Conversational & Dialogue TTS) | `GitHub Repo` | 强烈推荐 | ⭐ 19.4k | Nari Labs 开源的 1.6B 参数对话优先（Dialogue-First）语音生成模型，专为单次生成堪比 NotebookLM Audio Overview 级别的多人拟真播客与角色互动而设计。 |
| [**CSM (Conversational Speech Model)**](https://github.com/SesameAILabs/csm) | 多人播客与拟真对话语音模型 (Conversational & Dialogue TTS) | `GitHub Repo` | 强烈推荐 | ⭐ 14.8k | 因超拟真语音助手 Demo 轰动业界的 Sesame AI 开源的 1B 对话语音生成模型，通过联合接收文本与历史语音上下文生成极具临场感的交互回应。 |
| [**Spark-TTS**](https://github.com/SparkAudio/Spark-TTS) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 强烈推荐 | ⭐ 11.0k | 基于 Qwen2.5 与创新单流解耦编解码器 BiCodec 的高效开源语音大模型，以单一 LLM 链路同时打通零样本克隆与细粒度属性可控捏声。 |
| [**Zonos**](https://github.com/Zyphra/Zonos) | 情感夸张控制与副语言合成大模型 (Expressive & Paralinguistic TTS) | `GitHub Repo` | 强烈推荐 | ⭐ 7.25k | Zyphra 开源的高表现力多语种条件化语音克隆大模型家族（含 Transformer / Mamba Hybrid 架构及后续 ZONOS 系列），支持 44.1kHz 超清输出与多维声学情感条件调节。 |
| [**MegaTTS 3**](https://github.com/bytedance/MegaTTS3) | 非自回归流匹配与扩散架构 (NAR Flow Matching / DiT) | `GitHub Repo` | 强烈推荐 | ⭐ 6.12k | 字节跳动与浙江大学联合开源的稀疏对齐增强型潜空间 Diffusion Transformer（DiT）零样本语音大模型，兼具轻量高速推理与中英口音强度细粒度调节能力。 |
| [**VoxCPM**](https://github.com/OpenBMB/VoxCPM) | 无离散分词连续表征语音大模型 (Tokenizer-Free Continuous TTS) | `GitHub Repo` | 前沿追踪 | ⭐ 45.8k | 面壁智能与清华大学 OpenBMB 社区开源的无分词器（Tokenizer-Free）连续空间语音生成大模型，突破离散语音码本瓶颈，实现母带级自然度与创意声音设计。 |
| [**Pocket TTS**](https://github.com/kyutai-labs/pocket-tts) | 端侧轻量级实时流式克隆引擎 (Edge & CPU Streaming TTS) | `SDK/Library` | 前沿追踪 | ⭐ 10.8k | 法国开放科学实验室 Kyutai（Moshi 研发团队）开源的超轻量级端侧流式 TTS 与声音克隆库，无需 GPU 即可在标准 CPU 上实现实时零样本克隆。 |
| [**Higgs Audio**](https://github.com/boson-ai/higgs-audio) | 自回归与双自回归语音大模型 (LLM-based TTS) | `GitHub Repo` | 前沿追踪 | ⭐ 8.43k | Boson AI 开源的大规模文本-音频多模态基座大模型（Higgs Audio v2），在零样本声音克隆、长篇有声情绪起伏与多说话人剧本合成基准上表现突出。 |
| [**MOSS-TTSD**](https://github.com/OpenMOSS/MOSS-TTSD) | 多人播客与拟真对话语音模型 (Conversational & Dialogue TTS) | `GitHub Repo` | 前沿追踪 | ⭐ 1.44k | 复旦大学 OpenMOSS 团队开源的中英多语种长时多说话人对话合成大模型，解决长篇 AI 播客合成中的音色串音与口语韵律僵硬痛点。 |
| [**FireRedTTS**](https://github.com/FireRedTeam/FireRedTTS) | LLM + 流匹配混合语音大模型 (Hybrid LLM-Flow) | `GitHub Repo` | 前沿追踪 | ⭐ 924 | 小红书 FireRedTeam 开源的工业级基础语音生成大模型系列，针对小红书 UGC 视频配音、实时直播互动与多角色播客对话进行了深度声学优化。 |
| [**OpenVoice**](https://github.com/myshell-ai/OpenVoice) | 解耦音色克隆与风格迁移组件 (Modular Timbre Cloning) | `SDK/Library` | 进阶扩展 | ⭐ 38.5k | MyShell 联合麻省理工学院开源的即时音色克隆与跨语种音色移植组件（OpenVoice v2），作为模块化后处理引擎广泛用于各类 TTS 流水线。 |
| [**Seed-TTS-Eval**](https://github.com/BytedanceSpeech/seed-tts-eval) | 零样本语音克隆权威评测基准 (Evaluation & Benchmark) | `Paper/Dataset` | 进阶扩展 | ⭐ 1.61k | 字节跳动语音团队开源的零样本 TTS 与声音克隆客观评测基准套件，已成为 CosyVoice、F5-TTS、MaskGCT、IndexTTS 等全体旗舰模型横评的行业黄金标准。 |
| [**Step-Audio**](https://github.com/stepfun-ai/Step-Audio) | 端到端多模态语音与情感编辑系统 (End-to-End Audio LLM) | `GitHub Repo` | 进阶扩展 | ⭐ 50 | 阶跃星辰开源的生产级多模态语音交互与可控语音合成系统，涵盖轻量级 3B 专属 TTS 模型及支持细粒度情绪、语速、副语言编辑的衍生生态。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 无离散分词器连续潜空间语音大模型（Tokenizer-Free Continuous Speech LM，如 VoxCPM2 路线）消除 RVQ 量化音质损耗
- [ ] 基于强化学习（GRPO / DPO）的后训练对齐技术在开源 TTS 中的普及，显著降低长句跳字、复读率（WER）并提升极端情绪稳定性
- [ ] 原生双向全双工流式合成与端到端语音大模型（Speech-to-Speech Omni LLM）深度融合，首包延迟全面进入 sub-100ms 时代
- [ ] 时长严格可控的零样本配音技术（如 IndexTTS-2 时长解耦机制）推动影视译制、短视频出海口型同步（Lip-Sync）全自动化
- [ ] 端侧 NPU/CPU 超轻量级实时零样本克隆模型（100M~350M 参数级，如 Pocket TTS 与 Chatterbox Turbo）在手机与本地游戏引擎普及
- [ ] 开源语音防伪溯源与隐式神经声学水印（如 Resemble Perth Watermarker）成为商业级开源克隆模型的默认合规标配

</details>

<a id="cat-02-realtime-edge-voice"></a>

### 02. 超轻量端侧高速 TTS (Kokoro/Piper) 与实时全双工语音引擎（18 条）

> 聚焦无需昂贵独立显卡即可在消费级 CPU、树莓派、移动端与浏览器中极速合成长篇有声书的超轻量 TTS 引擎（Kokoro-82M、Piper、MeloTTS、Pocket TTS、Sherpa-ONNX），以及具备 ~200ms 亚秒级响应、支持自然打断与拟人呼吸感的实时全双工语音对话大模型与流式编排架构（Kyutai Moshi、Sesame CSM、Pipecat、FastRTC）。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/02-realtime-edge-voice.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Pipecat**](https://github.com/pipecat-ai/pipecat) | 实时全双工流式编排与传输框架 | `SDK/Library` | 必看核心 | ⭐ 18.3k | 工业界构建生产级实时全双工语音与多模态对话 Agent 的旗舰开源编排框架，原生打通 WebRTC 传输、智能轮次检测与本地/云端语音引擎。 |
| [**Sherpa-ONNX**](https://github.com/k2-fsa/sherpa-onnx) | 跨平台端侧语音运行时与服务封装 | `SDK/Library` | 必看核心 | ⭐ 17.0k | 端侧离线语音工程领域的全平台统一运行时基础设施，无需联网即可在几乎所有硬件与操作系统上驱动主流轻量 TTS 与 ASR 模型。 |
| [**edge-tts**](https://github.com/rany2/edge-tts) | 跨平台端侧语音运行时与服务封装 | `Tool` | 必看核心 | ⭐ 13.0k | 无需 Windows 系统、无需 Edge 浏览器或 API Key 即可免费调用微软在线神经网络 TTS 服务的轻量级 Python 库与 CLI 工具。 |
| [**Kyutai Moshi**](https://github.com/kyutai-labs/moshi) | 实时全双工语音基础模型 | `Model` | 必看核心 | ⭐ 11.8k | 里程碑级开源原生实时全双工（Full-Duplex）语音对话基础模型（7B），具备边听边说、200ms 极低延迟与情绪韵律感知能力。 |
| [**Piper (Rhasspy Classic)**](https://github.com/rhasspy/piper) | 超轻量端侧 TTS 核心模型 | `GitHub Repo` | 必看核心 | ⭐ 11.4k | 端侧超高速本地神经语音合成经典标杆，专为树莓派等低功耗嵌入式 ARM/x86 CPU 极低延迟离线播报而优化。 |
| [**Kokoro-82M (Official Inference Library)**](https://github.com/hexgrad/kokoro) | 超轻量端侧 TTS 核心模型 | `Model` | 必看核心 | ⭐ 11.2k | 当前开源端侧语音合成性价比天花板，基于 StyleTTS 2 与 ISTFTNet 轻量化架构的 8200 万参数开源权重多语种 TTS 模型与官方推理库。 |
| [**kokoro-onnx**](https://github.com/thewh1teagle/kokoro-onnx) | 超轻量端侧 TTS 核心模型 | `SDK/Library` | 必看核心 | ⭐ 3.02k | 基于 ONNX Runtime 封装的 Kokoro-82M 超轻量跨平台推理库，专为零 GPU、低内存占用与纯 CPU 高速部署打造。 |
| [**Audiblez**](https://github.com/santinic/audiblez) | 长文本有声书批量合成工具 | `Tool` | 强烈推荐 | ⭐ 9.18k | 基于 Kokoro-82M 引擎构建的高口碑开源电子书转有声书工具，可将 .epub 书籍一键本地离线转化为带完整章节索引的 .m4b 有声书。 |
| [**MLX-Audio**](https://github.com/Neywa-Labs/mlx-audio) | 跨平台端侧语音运行时与服务封装 | `SDK/Library` | 强烈推荐 | ⭐ 8.55k | 专为 Apple Silicon (M系列芯片) 与 iOS 生态打造的 MLX 原生音频推理加速库，一站式覆盖端侧高速 TTS、STT 与语音对话模型。 |
| [**MeloTTS**](https://github.com/myshell-ai/MeloTTS) | 超轻量端侧 TTS 核心模型 | `Model` | 强烈推荐 | ⭐ 7.76k | MyShell 与 MIT 联合开源的高质量多语种端侧 TTS 库，在纯 CPU 实时合成速度与中英混合文本自然度上表现卓越。 |
| [**Piper1-GPL (Open Home Foundation)**](https://github.com/OHF-Voice/piper1-gpl) | 超轻量端侧 TTS 核心模型 | `GitHub Repo` | 强烈推荐 | ⭐ 6.80k | 由 Home Assistant 母基金会 Open Home Foundation 接管并活跃维护的新一代 Piper 官方仓库，统一了现代 Python 打包与训练工具链。 |
| [**Kokoro-FastAPI**](https://github.com/remsky/Kokoro-FastAPI) | 跨平台端侧语音运行时与服务封装 | `Tool` | 强烈推荐 | ⭐ 5.84k | 生产级容器化的 Kokoro-82M 语音微服务封装，提供 OpenAI TTS 兼容 REST API、CPU/GPU 双引擎配置与内置 Web 试听面板。 |
| [**RealtimeTTS**](https://github.com/KoljaB/RealtimeTTS) | 实时全双工流式编排与传输框架 | `SDK/Library` | 强烈推荐 | ⭐ 4.07k | 专为桥接流式 LLM 字符输出与本地 TTS 引擎而设计的超低延迟 Python 实时语音流库，完美适配 Kokoro、Piper 与 Edge-TTS。 |
| [**KittenTTS**](https://github.com/KittenML/KittenTTS) | 超轻量端侧 TTS 核心模型 | `Model` | 前沿追踪 | ⭐ 17.4k | 面向极端安装包体积与内存受限场景打造的超微型开源神经 TTS 模型家族，重新定义了移动端 App 与 Web 前端内置语音包的轻量化下限。 |
| [**Kyutai Delayed Streams Modeling (DSM STT & TTS)**](https://github.com/kyutai-labs/delayed-streams-modeling) | 实时全双工语音基础模型 | `Model` | 前沿追踪 | ⭐ 3.06k | Kyutai 基于“延迟流建模（DSM）”架构开源的超低延迟流式 TTS 与流式 STT 模型体系，专为实时全双工语音 Agent 管道设计。 |
| [**ebook2audiobook**](https://github.com/DrewThomasson/ebook2audiobook) | 长文本有声书批量合成工具 | `Tool` | 进阶扩展 | ⭐ 21.0k | 支持 EPUB/PDF/MOBI 等全格式输入与 1100+ 语种的自托管电子书批量转有声书工作站，兼容 Piper、XTTS 等多种离线 TTS 引擎。 |
| [**Supertonic**](https://github.com/supertone-oss-archive/supertonic) | 超轻量端侧 TTS 核心模型 | `GitHub Repo` | 进阶扩展 | ⭐ 13.8k | 专业音频 AI 厂商 Supertone 开源的约 66M~99M 参数超高速端侧多语种 TTS 系统，基于流匹配架构与 ONNX 跨平台原生绑定。 |
| [**Mini-Omni / Mini-Omni2**](https://github.com/gpt-omni/mini-omni) | 实时全双工语音基础模型 | `Model` | 进阶扩展 | ⭐ 3.58k | 超轻量级开源端到端多模态实时语音对话小模型参考实现，在小参数规模下验证了原生音频输入输出与双工打断机制。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 百兆参数内端侧 CPU 零样本克隆与细粒度情绪控制融合（以 Kyutai Pocket TTS 后续多语种扩展及 Kokoro 社区微调生态为代表）
- [ ] 超低帧率神经音频编解码器演进（从 12.5Hz Mimi 向更低比特率、更高语义-声学解耦保真度的单流 Codec 迭代，降低全双工模型推理算力门槛）
- [ ] 基于原生音频语义理解的智能轮次检测（Smart Turn Detection / 呼吸与犹豫态识别），替代传统能量阈值 VAD 以消除全双工误打断
- [ ] WebGPU 与 WebAssembly 浏览器零后端语音栈普及（Kokoro.js、KittenTTS WASM 与端侧小参数 LLM 在前端直接闭环实时语音对话）
- [ ] 端到端全双工语音基础模型（Moshi / Omni 系列）的确定性 Function Calling 与外部知识库挂载能力突破，缩小与级联架构的业务可控性差距
- [ ] 面向 Apple Silicon (MLX)、高通/联发科手机 NPU 与 RISC-V 边缘芯片的 INT4/INT8 原生语音算子加速与功耗优化

</details>

<a id="cat-03-ebook-to-audiobook-tools"></a>

### 03. 电子书 (EPUB/PDF/TXT) 一键转多角色有声书开源工厂（18 条）

> 聚焦将 EPUB、PDF、TXT 等整本电子书自动清洗分章、利用 NLP/LLM 识别对话角色与情感归属、调度本地高拟真 TTS 与零样本声音克隆引擎分轨配音，并封装为带原生章节书签与封面的 M4B 标准有声书及自托管听读同步系统的全链路开源工厂生态。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/03-ebook-to-audiobook-tools.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Audiobookshelf**](https://github.com/audiobookshelf/audiobookshelf) | 自托管有声书流媒体服务器与听读同步终端 | `Platform` | 必看核心 | ⭐ 15.5k | 全球最受欢迎的开源自托管有声书与电子书流媒体服务器，支持 M4B 章节导航、元数据自动刮削与全平台进度同步，是开源有声书工厂的终极交付中心。 |
| [**epub_to_audiobook**](https://github.com/p0n1/epub_to_audiobook) | 一键全能与极速电子书转 M4B 工厂 | `GitHub Repo` | 必看核心 | ⭐ 2.10k | 专为自托管有声书生态打造的 EPUB/PDF 转有声书流水线工具，支持 CLI 与 WebUI 双模式，可将电子书按章导出为 MP3 或单文件带书签 M4B。 |
| [**m4b-tool**](https://github.com/sandreas/m4b-tool) | M4B 章节合并、母带封装与时间轴对齐 | `Tool` | 必看核心 | ⭐ 1.59k | 开源有声书音轨合并、按章切分与 M4B 章节书签封装领域的行业标准命令行工具，被众多自动化有声书流水线用作底层打包器。 |
| [**audiobook-creator**](https://github.com/prakharsr/audiobook-creator) | 多角色对话识别与全阵容有声剧工作站 | `GitHub Repo` | 必看核心 | ⭐ 569 | 基于 LLM 智能角色归属与情绪标注的开源多角色有声书生成管线，可将普通小说自动转化为旁白与多人物分轨演播的完整 M4B 有声书。 |
| [**Abogen**](https://github.com/denizsafak/abogen) | 一键全能与极速电子书转 M4B 工厂 | `Tool` | 强烈推荐 | ⭐ 6.37k | 本地优先的桌面与 Web 电子书转有声书及同步字幕生成器，支持将 EPUB、PDF、TXT 与 Markdown 一键转化为带章节 M4B 及精准时间轴字幕。 |
| [**BookNLP**](https://github.com/booknlp/booknlp) | 前置排版清洗、角色 NLP 与高速 TTS 基座 | `SDK/Library` | 强烈推荐 | ⭐ 961 | 长篇书籍自然语言处理领域的经典开源基石库，无需高昂大模型 Token 成本即可完成整本书的人物实体聚类与对话说话人归属判定。 |
| [**epub2tts**](https://github.com/aedocw/epub2tts) | 一键全能与极速电子书转 M4B 工厂 | `GitHub Repo` | 强烈推荐 | ⭐ 961 | 成熟稳健的 Python 命令行电子书转 M4B 工具，提供“先导出审校章节文本、再批量合成封装”的可控两阶段工作流。 |
| [**tone**](https://github.com/sandreas/tone) | M4B 章节合并、母带封装与时间轴对齐 | `Tool` | 强烈推荐 | ⭐ 523 | 零外部依赖的现代化跨平台有声书元数据与章节书签编辑器，无需二次转码即可毫秒级批量注入或修正 M4B 章节结构与系列标签。 |
| [**VoxNovel**](https://github.com/DrewThomasson/VoxNovel) | 多角色对话识别与全阵容有声剧工作站 | `GitHub Repo` | 强烈推荐 | ⭐ 380 | 开源多角色有声小说自动化生成领域的先驱项目，通过 NLP 角色识别为书中每位对话人物分配独立声优模型并合成章节化 M4B。 |
| [**Audiobard**](https://github.com/oscarbol09/audiobard) | 多角色对话识别与全阵容有声剧工作站 | `Tool` | 强烈推荐 | ⭐ 4 | 本地优先的跨平台桌面端与 CLI 多角色有声书生成器，可纯离线借助 Ollama 与 Piper 将 EPUB/TXT 转化为多角色一致配音的 M4B 有声书。 |
| [**Storyteller**](https://gitlab.com/storyteller-platform/storyteller) | 自托管有声书流媒体服务器与听读同步终端 | `Platform` | 强烈推荐 | — | 开源自托管的电子书与有声书自动强制对齐平台，可将合成好的 M4B 有声书与原版 EPUB 合成为支持逐句高亮伴读的沉浸式有声电子书。 |
| [**Alexandria Audiobook**](https://github.com/Finrandojin/alexandria-audiobook) | 多角色对话识别与全阵容有声剧工作站 | `Platform` | 前沿追踪 | ⭐ 1.16k | 戏剧级 AI 多角色有声书制作平台，具备自动化 LLM 剧本批注、副语言情绪表达、定制角色音色训练与 Web 可视化精修编辑器。 |
| [**tts-audiobook-tool**](https://github.com/zeropointnine/tts-audiobook-tool) | 多角色对话识别与全阵容有声剧工作站 | `Tool` | 前沿追踪 | ⭐ 265 | 追求极致音质与零错漏率的多引擎有声书合成工具，集成 LLM 角色台词归属、自动语音质检重绘、48kHz 超分与同步伴读 Web 应用。 |
| [**Kakapo**](https://github.com/xiaozealer/kakapo) | 多角色对话识别与全阵容有声剧工作站 | `Platform` | 前沿追踪 | ⭐ 82 | 面向 Apple Silicon 与本地 GPU 的开源 AI 有声剧多轨工作站，打通 EPUB 角色拆章、多语音模型配音及 BGM/音效时间轴混音全流程。 |
| [**Castwright**](https://github.com/dudarenok-maker/Castwright) | 多角色对话识别与全阵容有声剧工作站 | `Platform` | 前沿追踪 | ⭐ 41 | 定位为“虚拟演播室导演”的本地多角色有声书生成平台，主打跨卷系列角色音色一致性、逐句情绪演绎、声学自动质检与原生 M4B 导出。 |
| [**PDF Craft**](https://github.com/oomol-lab/pdf-craft) | 前置排版清洗、角色 NLP 与高速 TTS 基座 | `SDK/Library` | 进阶扩展 | ⭐ 6.96k | 专为书籍文档设计的开源本地 PDF 转结构化 EPUB/Markdown 净化引擎，是把复杂/扫描版 PDF 送入有声书合成工厂前的最佳前置清洗器。 |
| [**epub2speech**](https://github.com/oomol-lab/epub2speech) | 一键全能与极速电子书转 M4B 工厂 | `GitHub Repo` | 进阶扩展 | ⭐ 8 | 面向高质量中英文电子书转制的 EPUB 结构化解析与 M4B 有声书合成工具，擅长剔除排版噪音并保留精准章节导航。 |
| [**Audiobooker**](https://github.com/mcp-tool-shop-org/audiobooker) | 多角色对话识别与全阵容有声剧工作站 | `Tool` | 进阶扩展 | ⭐ 3 | 符合 ACX 商业有声书母带标准的开源多角色有声书编译工具，支持多格式输入、增量话语缓存与一键 npx/Docker 执行。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 超长上下文端到端多角色语音大模型：从“LLM 拆剧本 + 单句 TTS 拼接”两阶段管线，演进为原生理解整章剧情对手戏张力、呼吸停顿与情绪递进的多说话人端到端生成架构。
- [ ] 跨卷长篇系列角色声纹持久化标准：建立开放的角色声纹选角资产协议（Voice Casting Profile），解决百万字连载小说跨卷、跨引擎重渲染时的音色漂移问题。
- [ ] 副语言表演与自动化环境音/BGM 混音编排：普及叹息、轻笑、耳语等副语言（Paralinguistic）精细控制，并由 Agent 根据场景描写在时间轴自动铺设音效（SFX）与动态配乐。
- [ ] 端侧 NPU 与 Apple Silicon MLX 极速离线量产：依托 Kokoro-82M 等轻量高自然度模型在 ONNX、MLX 与端侧 NPU 的量化加速，实现十万字书籍在轻薄本或 NAS 上分钟级纯离线转制。
- [ ] 无人值守声学质量门控（Acoustic Gating）闭环：在合成流水线内标配轻量 ASR 回听校验与音频伪影检测，自动拦截并重生成吞字、幻觉复读与尾音截断片段。
- [ ] M4B 封装与 EPUB 3 Media Overlays 零损双出：在 TTS 合成阶段直接旁路导出毫秒级词句时间戳，无需二次 Whisper 语音对齐即可同步生成 M4B 有声书与逐词高亮电子书。
- [ ] 复杂技术书与非虚构文档的口播化改写层：针对含代码块、公式与图表的 PDF/EPUB，在合成前引入多模态语义转译层，将视觉排版符号转化为自然流畅的播客式讲解文本。

</details>

<a id="cat-04-ai-podcast-generators"></a>

### 04. AI 双人对话播客自动生成引擎 (NotebookLM 开源替代)（18 条）

> 全面覆盖对标 Google NotebookLM Audio Overviews 的开源 AI 双人/多人对话播客自动生成技术栈，涵盖多模态文档转播客 Python SDK、私有化全栈知识工作台、多智能体口语剧本编排框架，以及支持笑声停顿、重叠抢话与 60~90 分钟单次直出的原生多说话人对话 TTS 基座大模型。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/04-ai-podcast-generators.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**VibeVoice**](https://github.com/microsoft/VibeVoice) | 原生多说话人对话 TTS 基座模型 | `Model` | 必看核心 | ⭐ 58.0k | 微软开源的前沿长篇多说话人对话音频生成框架，攻克了超长播客合成中的上下文遗忘与音色退化难题，支持单次高达 90 分钟的四人自然对话生成。 |
| [**Open Notebook**](https://github.com/lfnovo/open-notebook) | 开源 NotebookLM 全栈知识工作台 | `Platform` | 必看核心 | ⭐ 43.4k | 隐私优先的开源自托管研究笔记与知识工作台，完整复刻并扩展了 Google NotebookLM 体验，支持多模态信源检索管理与 1~4 人多角色自定义对话播客生成。 |
| [**NotebookLlama**](https://github.com/meta-llama/llama-cookbook/tree/main/end-to-end-use-cases/NotebookLlama) | 企业级与官方参考架构蓝图 | `Guide` | 必看核心 | ⭐ 18.6k | Meta 官方在 llama-cookbook 中开源的端到端 PDF 转双人播客配方（Recipe），完整示范如何纯用开源 Llama 模型族与开源 TTS 构建富有戏剧张力的播客流水线。 |
| [**SurfSense**](https://github.com/MODSetter/SurfSense) | 开源 NotebookLM 全栈知识工作台 | `Platform` | 必看核心 | ⭐ 17.6k | Apache-2.0 协议开源的企业与个人私有化 NotebookLM / Perplexity 融合替代平台，支持跨平台连接海量私密数据源并一键编译高质量多角色 AI 播客音频。 |
| [**Podcastfy**](https://github.com/souzatharsis/podcastfy) | 端到端播客生成 SDK 与流水线 | `SDK/Library` | 必看核心 | ⭐ 6.91k | 模块化开源 Python 软件包与 CLI 工具，专注以代码可编程方式将多模态内容（网页、PDF、图像、视频）自动转化为多语种、风格可高度定制的 AI 双人对谈播客音频。 |
| [**ChatTTS**](https://github.com/2noise/ChatTTS) | 原生多说话人对话 TTS 基座模型 | `Model` | 强烈推荐 | ⭐ 40.2k | 专为日常对话与 LLM 语音交互场景优化的高星开源中英双语生成式语音模型，在中文口语停顿、笑声与碎语韵律控制上具备极高易用性与广泛生态集成。 |
| [**SoulX-Podcast**](https://github.com/Soul-AILab/SoulX-Podcast) | 原生多说话人对话 TTS 基座模型 | `Model` | 强烈推荐 | ⭐ 3.88k | 专为长篇多轮多说话人播客场景定制的开源对话语音大模型，兼具小时级音色稳定性、丰富副语言情感表达以及极具地域特色的中文方言对谈合成能力。 |
| [**Open-NotebookLM**](https://github.com/gabrielchua/open-notebooklm) | 端到端播客生成 SDK 与流水线 | `Tool` | 强烈推荐 | ⭐ 2.59k | 轻量级开源 PDF 与网页 URL 转双人对话播客工具，附带开箱即用的 Gradio Web 交互界面，适合快速部署体验或二次改造提示词与语音合成后端。 |
| [**NVIDIA PDF-to-Podcast Blueprint**](https://github.com/NVIDIA-AI-Blueprints/pdf-to-podcast) | 企业级与官方参考架构蓝图 | `GitHub Repo` | 强烈推荐 | ⭐ 892 | NVIDIA 官方开源的企业级私有化 PDF 转双人播客参考架构蓝图，提供容器化全栈前后端、多文档关联分析及基于 NIM 微服务的高性能推理管线。 |
| [**MoonCast**](https://github.com/jzq2000/MoonCast) | 学术与多智能体播客生成框架 | `GitHub Repo` | 强烈推荐 | ⭐ 351 | 由中科大、月之暗面与微软研究院联合开源的零样本任意文档转自发式双人播客框架，重点攻克真实播客中的即兴感（Spontaneity）与口语韵律连贯性。 |
| [**FireRedTTS-2**](https://github.com/FireRedTeam/FireRedTTS2) | 原生多说话人对话 TTS 基座模型 | `Model` | 前沿追踪 | ⭐ 1.44k | FireRedTeam 开源的新一代长篇流式多说话人对话 TTS 系统，专为自动化双人播客生成与高拟真交互式多轮语音聊天而构建。 |
| [**Dia2**](https://github.com/nari-labs/dia2) | 原生多说话人对话 TTS 基座模型 | `Model` | 前沿追踪 | ⭐ 1.20k | Nari Labs 推出的第二代实时流式对话语音合成模型，兼顾多轮对话上下文韵律连贯性与超低首包延迟，面向实时交互播客与双工语音智能体场景。 |
| [**TTSD-eval**](https://github.com/OpenMOSS/TTSD-eval) | 学术与多智能体播客生成框架 | `Paper/Dataset` | 前沿追踪 | ⭐ 11 | 面向多说话人对话与 AI 播客语音生成的开源客观评测基准与工具集，用于量化评估各类对话 TTS 模型在长篇双人对谈中的真实交互质量。 |
| [**PDF2Audio**](https://github.com/lamm-mit/PDF2Audio) | 端到端播客生成 SDK 与流水线 | `Tool` | 进阶扩展 | ⭐ 1.39k | 麻省理工学院 LAMM 实验室开源的学术 PDF 转双人播客与专题讲座音频生成工具，支持交互式编辑对谈草稿与自定义主持人专业深度指令。 |
| [**Local-NotebookLM**](https://github.com/Goekdeniz-Guelmez/Local-NotebookLM) | 端侧本地化与智能体 MCP 生态 | `Tool` | 进阶扩展 | ⭐ 1.06k | 轻量级纯本地离线 PDF 转双人对话播客生成工具，无需上传任何敏感文档至外部商业 API 即可在个人设备上完成端到端音频概览制作。 |
| [**PodAgent**](https://github.com/yujxx/PodAgent) | 学术与多智能体播客生成框架 | `GitHub Repo` | 进阶扩展 | ⭐ 129 | 顶会论文开源的全自动多智能体协作播客生成框架，通过编剧策划、主持人控场与专家嘉宾碰撞的三方智能体机制产出有深度的对谈节目并自动配音混音。 |
| [**Podcast Generator MCP**](https://github.com/adamanz/podcast-generator-mcp) | 端侧本地化与智能体 MCP 生态 | `MCP Server` | 进阶扩展 | ⭐ 6 | 基于 MCP 协议的开源 AI 双人播客自动生成服务端，赋予主流桌面 AI 助手与编码智能体一键将讨论上下文、PDF 或研究报告渲染为双人播客音频的能力。 |
| [**mlx-podcast**](https://github.com/nkthakur48/mlx-podcast) | 端侧本地化与智能体 MCP 生态 | `Tool` | 进阶扩展 | ⭐ 1 | 基于 Apple MLX 框架深度硬件加速的 Mac 本地离线 NotebookLM 播客生成器，集成情绪语调路由与录音室底噪混音，消除分句拼接的数字断层感。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 实时全双工可打断互动播客（Interactive Live Podcast）：结合 Dia2、VibeVoice-Realtime 等流式对话声学模型与语音大模型，支持听众随时插话追问并由双主播即时回应后无缝回归主线。
- [ ] 端到端文本-音频统一生成（Native Omni Any-to-Podcast）：跨越“LLM 写剧本 + TTS 读剧本”的级联信息损耗，由统一多模态基座从原始文档直接联合规划对谈逻辑、幽默梗点、重叠抢话与声学韵律。
- [ ] 90 分钟级超长上下文零漂移圆桌合成：依托 7.5Hz 级超低帧率连续语音 Tokenizer，彻底解决一小时以上 3~5 人圆桌辩论后半程常见的音色串台、语速失控与音质衰减。
- [ ] 跨语种同音色切换与细粒度副语言标准协议：实现同一克隆音色在中、英及方言（粤语、川话等）间自然切换，并统一笑声、叹息、清嗓、犹豫停顿等副语言（Paralinguistic）内联控制标签。
- [ ] 端侧 NPU / Apple Silicon 全离线私密每日简报：基于 MLX、llama.cpp 与 audio.cpp 在本地终端零云端依赖定时抓取论文、财报与个人笔记，编译每日专属通勤对谈播客。
- [ ] 对话播客拟真度与事实忠实度评测基准：围绕 TTSD-eval 等多维评测体系，建立针对话轮转换自然度、情绪感染力、重叠语音真实感及源文档防幻觉的自动化客观评估标准。

</details>

<a id="cat-05-asr-diarization-transcription"></a>

### 05. 高精度语音转录、说话人分离 (Diarization) 与播客文稿提取（21 条）

> 面向播客后期“按文剪音”（Text-Based Editing）、多嘉宾访谈分角色归档与短视频高光二创的开源语音技术栈全景，涵盖高性能推理引擎（faster-whisper/whisper.cpp）、毫秒级词时间戳强制对齐（WhisperX）、多说话人分离（pyannote-audio）、情感与笑声事件识别（SenseVoice/FunASR）以及开箱即用的离线桌面与自托管转录工作台（Buzz/Vibe/Scriberr）。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/05-asr-diarization-transcription.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**whisper.cpp**](https://github.com/ggml-org/whisper.cpp) | 高性能语音推理加速引擎 | `SDK/Library` | 必看核心 | ⭐ 56.6k | 零重型框架依赖的纯 C/C++ GGML 高性能 Whisper 推理实现，以极低内存占用在消费级笔记本 CPU 与 Apple Silicon 上流畅运行大模型，是 Buzz、Vibe 等众多桌面剪辑工具的共同推理内核。 |
| [**faster-whisper**](https://github.com/SYSTRAN/faster-whisper) | 高性能语音推理加速引擎 | `SDK/Library` | 必看核心 | ⭐ 27.9k | 基于 CTranslate2 C++ 推理引擎深度重写的高性能 Whisper Python 库，全面支持 FP16 与 INT8 量化加速，是 WhisperX、Speaches 等几乎所有现代开源播客转录后端的底层核心底座。 |
| [**WhisperX**](https://github.com/m-bain/whisperX) | 词级时间戳与说话人分离流水线 | `GitHub Repo` | 必看核心 | ⭐ 27.3k | 播客后期与精细字幕生成的行业黄金标准开源流水线，基于 faster-whisper 实现高速批量转录，并通过 Wav2Vec2 音素级强制对齐与 pyannote-audio 集成输出毫秒级词时间戳与说话人角色归属。 |
| [**Buzz**](https://github.com/chidiwilliams/buzz) | 播客桌面客户端与自托管平台 | `Tool` | 必看核心 | ⭐ 23.7k | 独立播客创作者与记者广泛使用的跨平台开源离线语音转录桌面客户端，无需命令行即可在 macOS、Windows 与 Linux 本地调用多种 Whisper 加速后端并导出 SRT、VTT 与 TXT 文稿。 |
| [**FunASR**](https://github.com/modelscope/FunASR) | 前沿语音大模型与富文本理解 | `SDK/Library` | 必看核心 | ⭐ 21.5k | 魔搭社区开源的工业级中文及多语种语音识别全栈工具包，将声学识别、端点检测、断句标点恢复、热词干预与 CAM++ 声纹分离模块化串联，在中文圆桌播客的字准率与可读性上稳居开源第一梯队。 |
| [**Silero VAD**](https://github.com/snakers4/silero-vad) | 说话人分离与语音活动检测 | `Model` | 必看核心 | ⭐ 11.0k | 开源语音工程领域的事实标准企业级语音活动检测（VAD）模型，可在播客送入 ASR 前精准切分人声起止边界与长停顿，彻底消除 Whisper 在纯音乐和静音段的循环幻觉，也可直接用于自动化“剪气口”脚本。 |
| [**pyannote-audio**](https://github.com/pyannote/pyannote-audio) | 说话人分离与语音活动检测 | `SDK/Library` | 必看核心 | ⭐ 10.9k | 开源社区最权威的 PyTorch 神经网络说话人日志（Speaker Diarization）工具包，提供从语音活动检测、说话人转换点识别到声纹嵌入聚类的全套预训练模型，精准解决多人对谈播客中“谁在何时说话”的核心难题。 |
| [**SenseVoice**](https://github.com/QwenAudio/SenseVoice) | 前沿语音大模型与富文本理解 | `Model` | 必看核心 | ⭐ 10.0k | 阿里开源的非自回归多语言富文本语音理解基座模型，支持中、粤、英、日、韩高精度语音识别，并原生具备情绪识别（SER）与声学事件检测（AED）能力，极其适合播客自动抓取爆笑片段与情绪高光金句切片。 |
| [**NVIDIA NeMo (Parakeet-TDT & Sortformer)**](https://github.com/NVIDIA-NeMo/Speech) | 前沿语音大模型与富文本理解 | `SDK/Library` | 强烈推荐 | ⭐ 18.9k | 英伟达开源的企业级对话式 AI 工具套件，囊括长期霸榜 Hugging Face Open ASR Leaderboard 的 Parakeet-TDT 超高速转录模型、Canary 多语种模型及行业领先的抗重叠语音说话人分离模块。 |
| [**Insanely Fast Whisper**](https://github.com/Vaibhavs10/insanely-fast-whisper) | 高性能语音推理加速引擎 | `Tool` | 强烈推荐 | ⭐ 13.1k | 基于 Hugging Face Transformers、Optimum 与 Flash Attention 2 构建的极速命令行语音转录工具，专为单机 GPU 批量吞吐数小时超长播客存档与视频节目归档而深度优化。 |
| [**Vibe**](https://github.com/thewh1teagle/vibe) | 播客桌面客户端与自托管平台 | `Tool` | 强烈推荐 | ⭐ 8.56k | 采用 Rust + Tauri 与 whisper.cpp 构建的现代化高颜值本地播客转录桌面应用，原生内置说话人分离与 DOCX/PDF/HTML/SRT 多格式富文本导出，兼顾数据隐私与消费级交互体验。 |
| [**WhisperKit**](https://github.com/argmaxinc/argmax-oss-swift) | 高性能语音推理加速引擎 | `SDK/Library` | 强烈推荐 | ⭐ 6.51k | 专为 Apple Silicon (macOS / iOS / iPadOS) 原生打造的 Swift + CoreML 语音转录框架，是开发 Mac 专业播客剪辑软件、Final Cut Pro 字幕插件与移动端随身录音转写 App 的首选 SD… |
| [**Whisper-Diarization**](https://github.com/MahmoudAshraf97/whisper-diarization) | 词级时间戳与说话人分离流水线 | `GitHub Repo` | 强烈推荐 | ⭐ 5.68k | 专为含背景音乐（BGM）的复杂播客与访谈节目打磨的开源分离转录流水线，串联人声提取、faster-whisper 识别、CTC 强制对齐及多尺度声纹分离，直接生成按说话人分段的高可读性逐字稿与 SRT 字幕。 |
| [**Scriberr**](https://github.com/rishikanthc/Scriberr) | 播客桌面客户端与自托管平台 | `Platform` | 强烈推荐 | ⭐ 3.19k | 专为播客工作室与自托管爱好者打造的私有化 Web 音频转录与内容二创平台（开源版 Otter.ai），集成分角色说话人标注界面、在线音频联动校对播放器与 AI 摘要工作流。 |
| [**WhisperLiveKit**](https://github.com/QuentinFuxa/WhisperLiveKit) | 播客桌面客户端与自托管平台 | `Tool` | 前沿追踪 | ⭐ 11.5k | 开箱即用的本地超低延迟实时语音转录与多说话人分离服务套件，让播客主在多人录制现场即可通过浏览器实时查看带嘉宾身份标签的滚动逐字稿并标记追问重点。 |
| [**Qwen3-ASR**](https://github.com/QwenLM/Qwen3-ASR) | 前沿语音大模型与富文本理解 | `Model` | 前沿追踪 | ⭐ 4.09k | 通义千问团队开源的新一代全能语音识别与强制对齐模型家族，覆盖 52 种全球语言与中文各地方言口音，在复杂口语播客、跨语种混说及高并发批量文稿提取中展现出新一代音频大模型优势。 |
| [**Diart**](https://github.com/juanmc2005/diart) | 说话人分离与语音活动检测 | `SDK/Library` | 前沿追踪 | ⭐ 2.05k | 基于 pyannote.audio 构建的实时流式说话人分离 Python 框架，打破传统离线分离必须等待整期播客录完的限制，适用于播客直播连麦实时分角色字幕与现场访谈监控。 |
| [**FireRedASR**](https://github.com/FireRedTeam/FireRedASR) | 前沿语音大模型与富文本理解 | `Model` | 前沿追踪 | ⭐ 2.02k | 小红书团队开源的工业级中文、方言与中英混杂语音识别模型系列，针对真实UGC口语节目、高频中英夹杂（Code-Switching）播客与音乐类播客音频具备极强的语义还原度。 |
| [**Speaches**](https://github.com/speaches-ai/speaches) | 播客桌面客户端与自托管平台 | `Platform` | 进阶扩展 | ⭐ 3.84k | 被誉为“语音界 Ollama”的自托管 OpenAI API 兼容语音推理网关，将 faster-whisper 与 Silero VAD 封装为标准 REST/WebSocket 微服务，方便零代码改造接入各类播客自动化二创 Agent 与工作流。 |
| [**whisper-timestamped**](https://github.com/linto-ai/whisper-timestamped) | 词级时间戳与说话人分离流水线 | `SDK/Library` | 进阶扩展 | ⭐ 2.88k | 基于 Whisper 内部交叉注意力矩阵动态时间规整（DTW）的词级时间戳提取扩展库，同时输出每个词与标点的识别置信度得分，便于自动化审核与口误片段定位。 |
| [**CTC Forced Aligner**](https://github.com/MahmoudAshraf97/ctc-forced-aligner) | 词级时间戳与说话人分离流水线 | `SDK/Library` | 进阶扩展 | ⭐ 594 | 高效率、低显存占用的音频与已知文本强制对齐工具库，专为有台本播客声文精准同步、LLM 润色校对后文稿重挂时间轴以及短视频逐字高亮字幕制作而打造。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 端到端重叠语音分离（Overlapped Speech Diarization）：追踪 NVIDIA Sortformer 与 pyannote 新一代架构对播客多人同时抢话、笑声交叠场景的零聚类直出分离能力。
- [ ] 原生音频多模态大模型直出富文稿：关注 Qwen3-Omni / Qwen3-ASR 等端到端音频基座模型将角色区分、语气停顿、反讽情绪与章节摘要合并为单次推理的范式演进。
- [ ] 非自回归超高速架构普及：以 NVIDIA Parakeet-TDT、SenseVoice 与 Moonshine 为代表的帧跳跃及局部注意力架构正逐步在长音频批处理与端侧流式场景替代传统自回归 Whisper。
- [ ] AI 原生“按文剪音”与气口/水词自动精修：结合词级置信度、CTC 音素边界与声学事件标签，实现播客“嗯、啊、那个”等填充词（Filler Words）的无痕波形自动缝合剪辑。
- [ ] Apple Silicon 与 NPU 端侧零延迟创作流：依托 WhisperKit (ANE/CoreML)、MLX 与 sherpa-onnx，让创作者在轻薄本上离线实时完成多轨录制、实时分角色上屏与本地 LLM Show Notes 生成。
- [ ] 跨集持久声纹库（Persistent Speaker Profiles）：从单集匿名的 SPEAKER_00 进化为跨节目周期的常驻主播与返场嘉宾声纹注册自动认领机制。

</details>

<a id="cat-06-ai-music-ambient-lofi"></a>

### 06. AI 音乐生成、Lo-Fi 专注器乐与冥想氛围曲开源生态（21 条）

> 聚焦零版权风险的消费级助眠、冥想氛围曲与 Lo-Fi 学习专注音乐技术栈，全面覆盖 MIT/合规商用开源音乐基础模型（ACE-Step、Stable Audio Open、DiffRhythm、YuE）、算法实时合成与 Live Coding 编曲引擎（Sonic Pi、Strudel、SuperCollider、Tone.js）、Lo-Fi 声学后处理（Spotify Pedalboard）及脑波同步双耳节拍工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/06-ai-music-ambient-lofi.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**AudioCraft (MusicGen & JASCO)**](https://github.com/facebookresearch/audiocraft) | 可控器乐与环境音景生成模型 | `SDK/Library` | 必看核心 | ⭐ 24.1k | Meta 开源的旗舰级 PyTorch 生成式音频深度学习库，涵盖纯器乐生成、旋律引导编曲与自然环境音效合成，是工业界自训专属无版权 Lo-Fi 模型的标准工程底座。 |
| [**Tone.js**](https://github.com/Tonejs/Tone.js) | 算法实时编曲与 Live Coding 引擎 | `SDK/Library` | 必看核心 | ⭐ 15.2k | 构建消费级交互式专注音乐、白噪音混音器与浏览器端自动 Lo-Fi 编曲机的事实标准 Web Audio 框架（MIT 协议，完全免版税商用）。 |
| [**YuE**](https://github.com/multimodal-art-projection/YuE) | 全曲与长程 AI 音乐基础模型 | `Model` | 必看核心 | ⭐ 14.2k | M-A-P 社区联合港科大等机构开源的大规模自回归长程音乐生成基础模型，支持精细流派标签控制与长时结构连贯性（代码 Apache-2.0，预训练权重采用 CC-BY-NC 4.0 并对个人创作者提供特定授权支持）。 |
| [**Sonic Pi**](https://github.com/sonic-pi-net/sonic-pi) | 算法实时编曲与 Live Coding 引擎 | `Tool` | 必看核心 | ⭐ 12.4k | 全球最受欢迎的开源代码实时编曲（Live Coding）与算法音乐合成工作站，凭借纯粹的程序化声学合成彻底规避任何录音版权风险，是设计生成式助眠与冥想声景的殿堂级创作引擎。 |
| [**ACE-Step**](https://github.com/ACE-Music/ACE-Step) | 全曲与长程 AI 音乐基础模型 | `Model` | 必看核心 | ⭐ 5.35k | 由 ACE Studio 与阶跃星辰联合开源的商业友好型音乐生成基础模型（已演进至 ACE-Step 1.5 生态），兼具极速扩散推理、长程音乐结构控制与无版权风险商用潜力，是批量生产 Lo-Fi 器乐与冥想背景乐的首选开源大模型底座。 |
| [**Stable Audio Tools (Stable Audio Open)**](https://github.com/Stability-AI/stable-audio-tools) | 可控器乐与环境音景生成模型 | `Model` | 必看核心 | ⭐ 3.95k | Stability AI 官方生成式音频训练与推理引擎，凭借纯净的免版税训练数据源与 44.1kHz 立体声高保真质感，成为制作无版权冥想音景、Foley 自然白噪音与 Lo-Fi 采样 Loop 的黄金工具。 |
| [**DiffRhythm**](https://github.com/ASLP-lab/DiffRhythm) | 全曲与长程 AI 音乐基础模型 | `Model` | 必看核心 | ⭐ 2.41k | 主打超快推理速度与长时完整结构的端到端潜空间扩散音乐生成模型，非常适合高吞吐量生成学习伴奏与舒缓纯音乐底轨。 |
| [**Strudel**](https://strudel.cc) | 算法实时编曲与 Live Coding 引擎 | `Platform` | 必看核心 | — | 面向现代 Web 生态的开源算法模式编曲平台与 JavaScript 库（AGPL-3.0），支持用极简代码在用户浏览器端实时合成无限演化的 Lo-Fi 鼓组、和弦琶音与冥想氛围铺底。 |
| [**Magenta**](https://github.com/magenta/magenta) | 可控器乐与环境音景生成模型 | `SDK/Library` | 强烈推荐 | ⭐ 19.8k | Google 经典的开源机器音乐创作工具集，在符号级 MIDI 旋律生成与轻量级 Web 端实时交互音乐合成方面依然具备极高的商业落地价值（Apache-2.0）。 |
| [**SuperCollider**](https://github.com/supercollider/supercollider) | 算法实时编曲与 Live Coding 引擎 | `SDK/Library` | 强烈推荐 | ⭐ 6.91k | 开源实时音频合成与算法作曲领域的工业级底层引擎（亦是 Sonic Pi 与 TidalCycles 的核心发声底座），适合打造极致细腻的冥想颗粒声场与疗愈泛音合成系统。 |
| [**Spotify Pedalboard**](https://github.com/spotify/pedalboard) | Lo-Fi 混音 DSP、脑波助眠与专注应用参考 | `SDK/Library` | 强烈推荐 | ⭐ 6.62k | Spotify 开源的工业级 Python 音频 DSP 效果链与插件宿主库，是消除 AI 生成音乐“数码毛刺感”、规模化赋予温暖黑胶 Lo-Fi 听感的核心后处理武器。 |
| [**Moodist**](https://github.com/remvze/moodist) | Lo-Fi 混音 DSP、脑波助眠与专注应用参考 | `GitHub Repo` | 强烈推荐 | ⭐ 4.02k | GitHub 超高人气的开源专注学习与助眠环境音分层混音 Web 应用，完美示范了如何将自然白噪音、场景氛围声与脑波节拍组合成高留存消费级产品。 |
| [**TidalCycles (Tidal)**](https://github.com/tidalcycles/Tidal) | 算法实时编曲与 Live Coding 引擎 | `SDK/Library` | 强烈推荐 | ⭐ 2.84k | 算法音乐与实时编程领域的奠基性开源模式语言，为复杂复节奏 Lo-Fi 律动与无尽生成式环境音乐提供了极度严密而优雅的数学表达范式。 |
| [**InspireMusic**](https://github.com/QwenAudio/FunMusic) | 全曲与长程 AI 音乐基础模型 | `Model` | 强烈推荐 | ⭐ 26 | 阿里通义实验室开源的统一高保真长程音乐、歌曲与环境音频生成工具包，在冥想纯音乐、钢琴轻音乐与长序列连贯续写场景中表现优异。 |
| [**HeartMuLa (heartlib)**](https://github.com/HeartMuLa/heartlib) | 全曲与长程 AI 音乐基础模型 | `Model` | 前沿追踪 | ⭐ 3.90k | 面向全尺寸音乐理解与创作的开源音乐基础模型库，支持基于丰富情绪、配器与场景标签的可控音乐生成与音频转写。 |
| [**TangoFlux**](https://github.com/declare-lab/TangoFlux) | 可控器乐与环境音景生成模型 | `Model` | 前沿追踪 | ⭐ 896 | 超高速、高文本遵循度的 44.1kHz 立体声文本转音频流匹配模型，适合为冥想与助眠应用无限扩充空间自然环境音（Soundscape）素材库。 |
| [**mcp-sonic-pi**](https://github.com/vinayak-mehta/mcp-sonic-pi) | Agent 协同编曲 MCP 与行业资源索引 | `MCP Server` | 前沿追踪 | ⭐ 19 | 连接 AI 智能体与 Sonic Pi 实时合成引擎的开源 MCP Server，开创了“大模型写乐理代码 + 本地合成器零延迟发声”的新一代自适应专注音乐架构范式。 |
| [**BespokeSynth**](https://github.com/BespokeSynth/BespokeSynth) | 算法实时编曲与 Live Coding 引擎 | `Tool` | 进阶扩展 | ⭐ 4.82k | 开源跨平台模块化软件合成器与生成式编曲 DAW，让声音设计师无需从零写底层 DSP 代码即可拼装自演化的无版权环境音乐系统。 |
| [**awesome-ai-music-generation**](https://github.com/Curated-Awesome-Lists/awesome-ai-music-generation) | Agent 协同编曲 MCP 与行业资源索引 | `Awesome List` | 进阶扩展 | ⭐ 520 | 系统汇总 AI 生成式音乐开源模型、符号作曲算法库、训练数据集与合成工具链的精选索引目录。 |
| [**Mustango**](https://github.com/AMAAI-Lab/mustango) | 可控器乐与环境音景生成模型 | `Model` | 进阶扩展 | ⭐ 400 | 基于乐理知识增强的可控文本转音乐潜空间扩散模型，解决了传统通用文本生成模型难以对齐和弦走向与恒定节拍速度的编曲痛点。 |
| [**OpenBinauralBeats**](https://github.com/anoopengineer/OpenBinauralBeats) | Lo-Fi 混音 DSP、脑波助眠与专注应用参考 | `Tool` | 进阶扩展 | ⭐ 5 | 纯 Rust 构建的开源跨平台实时双耳节拍（Binaural Beats）与脑波同步音频生成器，为助眠与冥想产品提供科学严谨的端侧声学夹带实现参考。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 端侧 NPU 超轻量实时流式音乐生成模型（如 1B 参数以下、支持手机离线零延迟无限续写的 Stable Audio Open Small 与量化版 ACE-Step 演进）
- [ ] 生物反馈闭环自适应功能音乐架构（结合 Apple Watch / 智能戒指的 HRV 心率变异性、睡眠分期与昼夜节律实时调节 Strudel / Tone.js 合成参数）
- [ ] 全栈真开源合规训练集与商业免版税权重认证体系（规避 CC-BY-NC 权重陷阱、可溯源至 CC0/授权分轨数据的 Fairly Trained 开源音乐底座）
- [ ] AI Agent 驱动的 MCP 实时算法编曲工作流（大模型作为乐理编导，通过 MCP 动态调度 Sonic Pi / Web Audio 合成器而非直接传输高带宽音频流）
- [ ] 符号乐谱中间层与声学渲染解耦架构（如 YuE2 式的可编辑乐谱规划 + 高拟真物理建模/DDSP 乐器渲染，彻底消除扩散模型长程伪影与底噪混浊）
- [ ] 空间音频（Spatial Audio / Dolby Atmos / 双耳 HRTF 3D 声场）与生成式冥想声景的开源端到端融合工具链

</details>

<a id="cat-07-procedural-soundscape-white-noise"></a>

### 07. 程序化白噪音、自然雨声双耳节拍与沉浸声景合成（17 条）

> 围绕无限不重复助眠雨声、篝火、海浪等自然声景物理建模、白/粉红/棕有色噪声谱塑形及双耳节拍（Binaural Beats）脑波夹带合成，系统梳理消费级开源混音应用、Web/跨端实时音频引擎、Python/CLI 音频 DSP 效果器与嵌入式程序化合成工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/07-procedural-soundscape-white-noise.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Faust (Functional Audio Stream)**](https://github.com/grame-cncm/faust) | 物理建模与程序化自然声合成引擎 | `SDK/Library` | 必看核心 | ⭐ 3.27k | 法国国家音乐创作中心（GRAME）研发的函数式实时音频 DSP 编程语言与跨平台编译器，是将程序化雨声、风声、篝火及有色噪音算法高性能部署至全终端的工业级利器。 |
| [**Blanket**](https://github.com/rafaelmardojai/blanket) | 消费级环境声景与白噪音混音台 | `GitHub Repo` | 必看核心 | ⭐ 2.28k | Linux 与 GNOME 桌面生态最负盛名的开源环境白噪音与自然声混音应用，专注于以极低系统资源开销为用户提供沉浸式工作专注与助眠背景声场。 |
| [**colorednoise**](https://github.com/felixpatzelt/colorednoise) | 有色噪音与双耳节拍合成工具 | `SDK/Library` | 必看核心 | ⭐ 222 | 专注于在频域精确合成任意幂律谱（1/f^β）高斯分布有色噪声的轻量级 Python 科学计算库，是构建高精度粉红噪音、棕噪音及定制睡眠频谱数据集的首选算法组件。 |
| [**SoX (Sound eXchange)**](https://sourceforge.net/projects/sox/) | 音频DSP效果器与频谱分析库 | `Tool` | 必看核心 | — | 被誉为“音频处理瑞士军刀”的经典跨平台命令行音频合成与效果处理工具，在程序化白噪音、海浪调制合成、双耳节拍离线批量制版与无损格式转换中具有不可替代的工程效率。 |
| [**Librosa**](https://github.com/librosa/librosa) | 音频DSP效果器与频谱分析库 | `SDK/Library` | 强烈推荐 | ⭐ 10.6k | Python 生态最权威的音频与音乐信号特征分析标准库，在沉浸声景工程中广泛用于有色噪声谱斜率质检、声学平滑度评估及环境采样无缝循环切点（Zero-Crossing Loop）提取。 |
| [**Ambie**](https://github.com/jenius-apps/ambie) | 消费级环境声景与白噪音混音台 | `GitHub Repo` | 强烈推荐 | ⭐ 2.25k | Windows 生态广受欢迎的开源白噪音、自然声混音与专注冥想桌面客户端，帮助用户通过定制声景实现心理放松、助眠与高效工作。 |
| [**Pure Data (Pd)**](https://github.com/pure-data/pure-data) | 物理建模与程序化自然声合成引擎 | `Platform` | 强烈推荐 | ⭐ 2.15k | 由 Miller Puckette 创立的开源可视化数据流实时音频合成编程环境，是声音设计师构建与验证纯算法程序化雨声、火焰、海浪与风声物理模型的殿堂级工具。 |
| [**libpd**](https://github.com/libpd/libpd) | 物理建模与程序化自然声合成引擎 | `SDK/Library` | 强烈推荐 | ⭐ 1.26k | 将 Pure Data 实时音频合成引擎转化为可嵌入任何移动端 App、游戏与智能硬件的轻量级开源跨语言音频库，打通了程序化声景原型设计到消费级产品量产的最后一公里。 |
| [**Noice**](https://github.com/trynoice/android-app) | 消费级环境声景与白噪音混音台 | `GitHub Repo` | 强烈推荐 | ⭐ 1.05k | 使用 Kotlin 开发的开源 Android 原生个性化自然环境声景与有色噪音生成器，专为冥想、阅读专注、耳鸣掩蔽与深度助眠场景设计。 |
| [**Elementary Audio**](https://github.com/elemaudio/elementary) | Web Audio 与跨端实时合成引擎 | `SDK/Library` | 强烈推荐 | ⭐ 527 | 采用类 React 声明式函数编程范式的现代 JavaScript/TypeScript 音频 DSP 框架，底层依托高性能 C++ 实时渲染引擎，极适合跨平台消费级生成式助眠与冥想 App 研发。 |
| [**BinauralBeatJS**](https://github.com/ichabodcole/BinauralBeatJS) | 有色噪音与双耳节拍合成工具 | `SDK/Library` | 强烈推荐 | ⭐ 36 | 专为 Web Audio API 设计的模块化双耳节拍（Binaural Beats）与单声道拍频（Monaural Beats）音频节点库，方便前端助眠与冥想应用快速集成精准脑波夹带功能。 |
| [**SC-Wind-Noise-Generator**](https://github.com/audiolabs/SC-Wind-Noise-Generator) | 专项自然声学物理合成实验 | `GitHub Repo` | 前沿追踪 | ⭐ 56 | 由德国埃尔朗根国际音频实验室（AudioLabs）开源的 Python 物理风声合成框架，基于空气动力学湍流速度相关谱特征模拟高度逼真的自然风声与气压起伏。 |
| [**Raindrop-Generator**](https://github.com/shaokang-l/Raindrop-Generator) | 专项自然声学物理合成实验 | `GitHub Repo` | 前沿追踪 | ⭐ 23 | 基于 DAFx 学术声学论文与 C++/JUCE 框架开发的实时程序化雨声物理合成器插件，纯算法实时生成颗粒感分明且永不重复的自然降雨声景。 |
| [**Pyo**](https://github.com/belangeo/pyo) | 物理建模与程序化自然声合成引擎 | `SDK/Library` | 进阶扩展 | ⭐ 1.46k | 底层由 C 语言加速的专用 Python 实时数字音频信号处理与程序化声音合成模块，兼具 Python 脚本的敏捷开发体验与原生级实时声景生成性能。 |
| [**The Synthesis ToolKit in C++ (STK)**](https://github.com/thestk/stk) | 物理建模与程序化自然声合成引擎 | `SDK/Library` | 进阶扩展 | ⭐ 1.28k | 斯坦福大学计算机音乐与声学研究中心（CCRMA）开源的经典跨平台 C++ 音频信号处理与物理建模合成类库，适合高性能原生与嵌入式程序化声景底层研发。 |
| [**noise.js**](https://github.com/zacharydenton/noise.js) | 有色噪音与双耳节拍合成工具 | `SDK/Library` | 进阶扩展 | ⭐ 115 | 面向 Web Audio API 与生成式艺术的轻量零依赖 JavaScript 程序化噪声库，封装了即插即用的白/粉红/棕有色噪声节点及平滑梯度调制噪声工具。 |
| [**BrainWave**](https://github.com/jlar0che/BrainWave) | 有色噪音与双耳节拍合成工具 | `GitHub Repo` | 进阶扩展 | ⭐ 37 | 轻量级开源自托管双耳节拍 Web 生成应用，提供直观的频率参数面板、脑波节律预设模板与定时时长管理，适合隐私优先的个人冥想与助眠服务部署。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 可穿戴生物特征闭环自适应声景（Bio-Adaptive Soundscapes）：结合智能手表/指环的实时心率变异性（HRV）、呼吸频率与慢波睡眠分期信号，动态驱动 DSP 引擎平滑调节粉红噪音脉冲相位与双耳节拍差频。
- [ ] 轻量神经音频合成（DDSP / RAVE）与经典物理 DSP 混合架构：利用端侧可微分数字信号处理在微瓦级算力下补充传统滤波器难以拟合的复杂有机纹理（如林间溪流碎石、树叶摩挲），兼顾真实听感与无限不重复特性。
- [ ] WebAssembly AudioWorklet 驱动零流量离线 PWA 助眠应用普及：依托 Faust 与 Elementary Audio 编译的高性能 Wasm DSP 内核，纯浏览器应用无需下载数百 MB 采样即可在后台线程实现零接缝商业级生成式声景。
- [ ] 基于 HRTF 双耳空间化与三维声场的沉浸助眠升级：从平面立体声混音演进至球面三维空间渲染，让每颗程序化合成雨滴落在屋檐不同方位、篝火在固定距离温暖跃动，显著增强心理安全感与包裹感。
- [ ] 临床循证数字声学疗法（DTx）与个性化陷波有色噪声：带精准陷波滤波（Notched Noise）的程序化粉红/白噪音与声学节律夹带正加速融入耳鸣掩蔽康复、ADHD 专注辅助及失眠认知行为疗法（CBT-I）合规产品。
- [ ] 智能睡眠硬件与新能源汽车座舱的百 KB 级嵌入式声景微内核：通过 libpd、STK 或 Faust C++ 裸机编译的程序化声景固件直接植入睡眠耳机芯片、智能助眠灯及车载小憩座舱，彻底摆脱手机蓝牙与云端流媒体依赖。

</details>

<a id="cat-08-unattended-24x7-streaming"></a>

### 08. YouTube / B站 7×24 小时无人音乐电台自动化推流基建（21 条）

> 聚焦低成本云服务器（VPS）实现 YouTube Live 与 B站（Bilibili）7×24 小时不间断循环推流 Lo-Fi、助眠白噪音及电子音乐电台的全栈开源基建。涵盖 FFmpeg / KPlayer 极低算力无头推流引擎、Liquidsoap 与 AzuraCast 专业网络电台自动化编排套件、Owncast 自托管直播站点、MediaMTX / Restreamer 多平台稳定中继路由，以及容器化 Headless OBS 富视觉程序化合成方案。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/08-unattended-24x7-streaming.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**FFmpeg**](https://github.com/FFmpeg/FFmpeg) | FFmpeg 低占用无人推流与虚拟频道编排 | `Tool` | 必看核心 | ⭐ 71.0k | 全球音视频编解码与流媒体处理基石，是低配无桌面 VPS 实现 7×24 小时无人值守 RTMP/RTMPS/SRT 推流的核心算力底座。 |
| [**Owncast**](https://github.com/owncast/owncast) | 自托管直播服务与多平台推流中继 | `Platform` | 必看核心 | ⭐ 11.8k | 基于 Go 构建的开源自托管视频直播与实时聊天服务器，被广泛用于搭建脱离平台封号限制的独立 7×24 小时音乐电台官网。 |
| [**obs-websocket**](https://github.com/obsproject/obs-websocket) | OBS Headless 容器化与程序化控制 | `SDK/Library` | 必看核心 | ⭐ 4.42k | OBS Studio 官方远程控制 WebSocket 协议与 API 接口，是实现容器化 OBS 7×24 小时无人化场景编排与自愈监控的核心控制总线。 |
| [**AzuraCast**](https://github.com/AzuraCast/AzuraCast) | 网络电台编排与音频流引擎 | `Platform` | 必看核心 | ⭐ 4.16k | 自托管的一站式全功能开源网络电台管理套件，通过 Docker 将 Liquidsoap 编排引擎与 Icecast/Shoutcast 流分发服务深度整合。 |
| [**Liquidsoap**](https://github.com/savonet/liquidsoap) | 网络电台编排与音频流引擎 | `Tool` | 必看核心 | ⭐ 1.78k | 专为网络电台与连续音视频流编排设计的静态类型函数式脚本语言（DSL），是全球主流开源自动化电台系统的底层 AutoDJ 核心引擎。 |
| [**KPlayer (kplayer-go)**](https://github.com/bytelang/kplayer-go) | FFmpeg 低占用无人推流与虚拟频道编排 | `Tool` | 必看核心 | ⭐ 775 | 专为无图形界面（Headless）Linux 云服务器设计的轻量级 7×24 小时多资源无缝循环推流引擎，在中文与 B站无人直播社区广泛采用。 |
| [**MediaMTX**](https://github.com/bluenviron/mediamtx) | 自托管直播服务与多平台推流中继 | `Tool` | 强烈推荐 | ⭐ 21.0k | 基于 Go 编写的超轻量零依赖实时流媒体路由器与多协议代理服务器（原 rtsp-simple-server）。 |
| [**Restreamer**](https://github.com/datarhei/restreamer) | 自托管直播服务与多平台推流中继 | `Platform` | 强烈推荐 | ⭐ 5.26k | 带可视化 Web 面板的自托管流媒体服务器与多平台并发转推（Restreaming）中枢。 |
| [**ffplayout**](https://github.com/ffplayout/ffplayout) | FFmpeg 低占用无人推流与虚拟频道编排 | `Platform` | 强烈推荐 | ⭐ 621 | 基于 Rust 与 FFmpeg 构建的 24/7 全天候广播电视级自动化连续播出系统（Playout Engine）。 |
| [**Icecast Server**](https://github.com/xiph/Icecast-Server) | 网络电台编排与音频流引擎 | `Tool` | 强烈推荐 | ⭐ 568 | 由 Xiph.Org 基金会维护的经典开源流媒体音频分发服务器，是构建解耦式无人网络电台的标准化音频总线。 |
| [**jpetazzo/obs-docker**](https://github.com/jpetazzo/obs-docker) | OBS Headless 容器化与程序化控制 | `GitHub Repo` | 强烈推荐 | ⭐ 98 | 成熟的容器化 OBS Studio 云端部署参考架构，支持 GPU 硬件加速编码、网页浏览器源动态渲染与 WebSocket 远程控制。 |
| [**AzuraCast Radio Video Stream**](https://github.com/AzuraCast/radio-video-stream) | 网络电台编排与音频流引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 63 | AzuraCast 官方出品的纯音频电台转 7×24 小时视频直播扩展配置方案（适配 AzuraCast v0.19.0+）。 |
| [**KuwiNet/Live**](https://github.com/KuwiNet/Live) | FFmpeg 低占用无人推流与虚拟频道编排 | `GitHub Repo` | 强烈推荐 | ⭐ 47 | 面向 Linux 云主机的开箱即用 7×24 小时无人值守循环直播推流脚本与 systemd 托管方案。 |
| [**bilive-kplayer**](https://github.com/Airmole/bilive-kplayer) | FFmpeg 低占用无人推流与虚拟频道编排 | `GitHub Repo` | 强烈推荐 | ⭐ 11 | 基于 KPlayer 与 bilibili-api 打造的 B站（Bilibili）7×24 小时无人直播弹幕互动点歌与点播控制系统。 |
| [**ErsatzTV**](https://github.com/ErsatzTV/legacy) | FFmpeg 低占用无人推流与虚拟频道编排 | `Platform` | 前沿追踪 | ⭐ 3.08k | 专业级自托管 24/7 虚拟电视频道与连续音视频节目单编排引擎，适合构建多风格 MV 与环境音视觉电台频道。 |
| [**obs-headless**](https://github.com/a-rose/obs-headless) | OBS Headless 容器化与程序化控制 | `GitHub Repo` | 前沿追踪 | ⭐ 153 | 直接基于 OBS 核心库 libobs 构建的 C++ 纯无头（True Headless）Docker 容器化合成推流方案，通过 gRPC 暴露程序化控制能力。 |
| [**SRS (Simple Realtime Server)**](https://github.com/ossrs/srs) | 自托管直播服务与多平台推流中继 | `Platform` | 进阶扩展 | ⭐ 29.5k | 工业级 C++ 开源实时流媒体服务器生态，其中文社区支持度极高且配套云原生面板内置了 24/7 虚拟无人直播功能。 |
| [**LibreTime**](https://github.com/libretime/libretime) | 网络电台编排与音频流引擎 | `Platform` | 进阶扩展 | ⭐ 947 | 社区驱动的开源广播电台自动化与日历化排期播出平台，底层同样采用 Liquidsoap 与 Icecast 架构。 |
| [**Awesome AzuraCast**](https://github.com/AzuraCast/awesome-azuracast) | 网络电台编排与音频流引擎 | `Awesome List` | 进阶扩展 | ⭐ 40 | AzuraCast 官方维护的生态精选资源清单，汇总围绕 24/7 网络电台的前端播放器、元数据挂件与自动化集成工具。 |
| [**ffmpeg-stream-radio**](https://github.com/TABmk/ffmpeg-stream-radio) | FFmpeg 低占用无人推流与虚拟频道编排 | `GitHub Repo` | 进阶扩展 | ⭐ 12 | 轻量级 Lo-Fi Hip-Hop 风格 24/7 无限循环电台 Shell + FFmpeg 推流参考实现模板。 |
| [**Simple-Youtube-LoFi-radio-streamer-py**](https://github.com/nordost8/Simple-Youtube-LoFi-radio-streamer-py) | FFmpeg 低占用无人推流与虚拟频道编排 | `GitHub Repo` | 进阶扩展 | ⭐ 3 | 专为 YouTube 24/7 Lo-Fi 音乐电台场景编写的 Python + FFmpeg + Docker 自动化循环推流工具箱。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] AI 生成式无版权音乐无限流编排：将本地轻量化音乐生成模型或批量预渲染 AI Lo-Fi/环境音曲库接入 Liquidsoap 动态队列，彻底消除商业直播的版权下架（DMCA/版权静音）风险。
- [ ] 下一代推流传输协议普及（SRT / Enhanced RTMP / WHIP）：YouTube 与主流云直播边缘节点加速支持 HEVC/AV1 Enhanced RTMP 与 WebRTC WHIP 接入，在同等画质下节省 40% 以上上行带宽成本。
- [ ] 平台反同质化审核与轻量级实时动态视觉：针对平台对纯静态/短循环画面的限流机制，基于轻量 GLSL Shader、FFmpeg 实时频谱滤镜（showcqt/showwaves）或无头 WebGL 渲染低开销昼夜天气变化场景成为标配。
- [ ] AI 虚拟电台 DJ 与弹幕智能交互闭环：结合直播间弹幕监听 API、LLM 与低延迟情感 TTS，在两首曲目 Crossfade 间隙自动播报观众点歌祝福、整点天气与陪伴式夜间电台口播。
- [ ] 单机多频道矩阵的极低功耗编排：利用预编码 TS/FLV 切片级拼接与编码缓存复用（如 KPlayer 缓存机制及 MediaMTX 零转码转发），在单台低配 VPS 上并发支撑 5~10 个垂直细分风格音乐电台。
- [ ] 边缘自托管与公域平台联播沉淀私域：通过 Restreamer 一流多推同时覆盖 YouTube、B站公域获客，并将忠实听众沉淀至 Owncast + ActivityPub 联邦宇宙独立电台社区。

</details>

<a id="cat-09-vocal-separation-mastering"></a>

### 09. AI 人声降噪、伴奏分轨与有声书/播客广播级响度母带（20 条）

> 聚焦居家非声学录音与 AI 生成语音（TTS/VC）迈向商业发行级音质的开源后处理全栈生态，系统覆盖伴奏与混响剥离（UVR5、Demucs、BS-RoFormer）、实时低延迟与生成式人声降噪超分（DeepFilterNet3、ClearerVoice-Studio、Resemble Enhance、LavaSR），以及精准达标 Audible ACX 有声书与 Apple Podcasts / Spotify (-16/-14 LUFS) 广播响度规范的自动母带工具链（Matchering、Pedalboard、ffmpeg-normalize、Audacity）。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/09-vocal-separation-mastering.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Ultimate Vocal Remover GUI (UVR5)**](https://github.com/Anjok07/ultimatevocalremovergui) | AI 伴奏分轨与多轨声源分离 | `Tool` | 必看核心 | ⭐ 28.4k | 全球开源社区公认的桌面端 AI 人声提取、伴奏剥离与去混响黄金标准图形化工作站。 |
| [**Audacity**](https://github.com/audacity/audacity) | 开源音频工作站与端侧 AI 母带机架 | `Tool` | 必看核心 | ⭐ 19.5k | 全球普及率最高的开源多轨音频编辑工作站，独立有声书演播者与播客主达成 ACX 与 LUFS 合规的主力阵地。 |
| [**Demucs (HTDemucs v4)**](https://github.com/facebookresearch/demucs) | AI 伴奏分轨与多轨声源分离 | `Model` | 必看核心 | ⭐ 10.5k | Meta 开源的混合频谱-波形 Transformer 架构音乐与人声多轨分离基石模型框架。 |
| [**DeepFilterNet (DeepFilterNet3)**](https://github.com/Rikorose/DeepFilterNet) | 实时人声降噪与生成式语音修复 | `GitHub Repo` | 必看核心 | ⭐ 5.31k | 专为 48kHz 全频带高清语音设计的低算力、低延迟实时深度滤波人声降噪框架。 |
| [**ClearerVoice-Studio**](https://github.com/modelscope/ClearerVoice-Studio) | 实时人声降噪与生成式语音修复 | `Platform` | 必看核心 | ⭐ 4.75k | 阿里通义实验室开源的全栈 AI 语音增强、多说话人分离与 48kHz 高保真语音超分工具平台。 |
| [**Matchering 2.0**](https://github.com/sergree/matchering) | 自动参考母带与广播级响度标准化 | `GitHub Repo` | 必看核心 | ⭐ 2.79k | 一键对齐标杆参考音频频响均衡、动态 RMS 与立体声宽度的开源自动化母带匹配引擎。 |
| [**ffmpeg-normalize**](https://github.com/slhck/ffmpeg-normalize) | 自动参考母带与广播级响度标准化 | `Tool` | 必看核心 | ⭐ 1.55k | 基于 FFmpeg 双通道 EBU R128 线性校准的工业级播客与音视频批量响度标准化命令行神器。 |
| [**Noise Suppression for Voice (RNNoise Plugin)**](https://github.com/werman/noise-suppression-for-voice) | 实时人声降噪与生成式语音修复 | `Tool` | 强烈推荐 | ⭐ 7.05k | 基于 RNNoise 构建的跨平台零显卡依赖实时麦克风降噪 VST3/AU/LV2/LADSPA 插件套件。 |
| [**Resemble Enhance**](https://github.com/resemble-ai/resemble-enhance) | 实时人声降噪与生成式语音修复 | `Model` | 强烈推荐 | ⭐ 2.54k | 结合深度降噪与潜空间流匹配带宽扩展的开源录音棚级人声音质修复模型。 |
| [**OpenVINO AI Plugins for Audacity**](https://github.com/intel/openvino-plugins-ai-audacity) | 开源音频工作站与端侧 AI 母带机架 | `Tool` | 强烈推荐 | ⭐ 2.19k | 英特尔官方开源的 Audacity 端侧本地 AI 插件集，离线集成 DeepFilterNet 降噪、Demucs 分轨与 AudioSR 超分。 |
| [**Python Audio Separator**](https://github.com/nomadkaraoke/python-audio-separator) | AI 伴奏分轨与多轨声源分离 | `SDK/Library` | 强烈推荐 | ⭐ 1.60k | 面向自动化播客管线与服务端批处理构建的无头（Headless）UVR 模型推理 Python SDK 与 CLI 工具。 |
| [**pyloudnorm**](https://github.com/csteinmetz1/pyloudnorm) | 自动参考母带与广播级响度标准化 | `SDK/Library` | 强烈推荐 | ⭐ 806 | 纯 Python 实现的 ITU-R BS.1770-4 广播响度测量（LUFS）与内存级精确归一化开发库。 |
| [**Music-Source-Separation-Training**](https://github.com/ZFTurbo/Music-Source-Separation-Training) | AI 伴奏分轨与多轨声源分离 | `GitHub Repo` | 前沿追踪 | ⭐ 1.72k | 驱动新一代 RoFormer 与 SCNet 超高信噪比音源分离模型训练、微调与评测的核心开源代码库。 |
| [**LavaSR**](https://github.com/ysharma3501/LavaSR) | 实时人声降噪与生成式语音修复 | `Model` | 前沿追踪 | ⭐ 648 | 超轻量级、数千倍实时吞吐的开源语音修复与 48kHz 全频带超分辨率增强模型。 |
| [**UniverSR**](https://github.com/woongzip1/UniverSR) | 实时人声降噪与生成式语音修复 | `Model` | 前沿追踪 | ⭐ 89 | 基于免声码器复数 STFT 域流匹配架构的通用人声、音乐与音效超分辨率重建模型。 |
| [**EasyEffects**](https://github.com/wwmm/easyeffects) | 开源音频工作站与端侧 AI 母带机架 | `Tool` | 进阶扩展 | ⭐ 10.7k | 基于 PipeWire 的系统级实时音频效果器与广播级麦克风降噪、动态压缩与响度限制母带机架。 |
| [**RNNoise**](https://github.com/xiph/rnnoise) | 实时人声降噪与生成式语音修复 | `SDK/Library` | 进阶扩展 | ⭐ 6.03k | Xiph.Org 开源的融合传统 DSP 与轻量级循环神经网络的超低开销 C 语言实时语音降噪底层库。 |
| [**VoiceFixer**](https://github.com/haoheliu/voicefixer) | 实时人声降噪与生成式语音修复 | `SDK/Library` | 进阶扩展 | ⭐ 1.41k | 单模型同时修复加性噪声、房间混响、低采样率闷糊与削波失真的通用退化人声恢复框架。 |
| [**libebur128**](https://github.com/jiixyj/libebur128) | 自动参考母带与广播级响度标准化 | `SDK/Library` | 进阶扩展 | ⭐ 509 | 跨平台开源音频软件普遍采用的 ANSI C 语言 EBU R128 广播响度测量与真峰值扫描底层核心库。 |
| [**PhaseLimiter**](https://github.com/ai-mastering/phaselimiter) | 自动参考母带与广播级响度标准化 | `GitHub Repo` | 进阶扩展 | ⭐ 53 | 融合心理声学感知评估与相位优化算法的开源高精度 C++ 母带响度最大化限制器引擎。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 免声码器复数 STFT 域条件流匹配（Vocoder-Free Flow Matching，如 UniverSR）全面替代慢速扩散模型，实现零相位伪影的任意采样率实时语音超分
- [ ] 端侧 AI PC NPU 原生音频效果链普及（如 OpenVINO 与 CoreML 本地推理），在系统声卡层实现亚 10ms 延迟的深度降噪、去混响与防爆音限幅
- [ ] 目标说话人提取（Target Speaker Extraction）与空间声学分离融合，在多人串麦播客录制中无需独立分轨麦克风即可无损拆解单人干声
- [ ] 专门针对神经编解码器（Neural Audio Codec）与端到端大模型 TTS 高频金属底噪、呼吸断裂伪影的轻量级极速后处理模型（如 LavaSR 路线）成为语音 Agent 标配
- [ ] LLM 驱动的语义感知自动混音与母带 Agent，根据播客情绪起伏自动编排背景配乐闪避（Auto-Ducking）、停顿气口修剪与多平台差异化 LUFS 导出
- [ ] 结合心理声学掩蔽模型与瞬态相位优化的开源神经母带限制器（如 PhaseLimiter 演进方向），在高响度压限下彻底消除人声齿音刺耳感与互调失真

</details>

<a id="cat-10-podcast-hosting-rss"></a>

### 10. 开源播客托管系统、Podcasting 2.0 RSS 与多平台分发（21 条）

> 全面覆盖开源播客自托管平台（Castopod、Podlove 等）、Podcasting 2.0 RSS 扩展规范与 Podcast Index 开放 API、OP3 与 IAB 动态广告插播（DAI）测量标准、ID3/JSON 双轨章节封面工具链，以及 Apple、Spotify 与小宇宙创作者后台的多平台分发工程规范。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/10-podcast-hosting-rss.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Castopod**](https://github.com/ad-aures/castopod) | 开源播客自托管平台 | `GitHub Repo` | 必看核心 | ⭐ 885 | 功能最完备的现代开源自托管播客发布与托管平台，专为创作者掌握 100% RSS 数据主权、Podcasting 2.0 现代交互与去中心化社交而设计。 |
| [**Podcasting 2.0 RSS Namespace**](https://github.com/Podcastindex-org/podcast-namespace) | Podcasting 2.0 协议与索引 API | `GitHub Repo` | 必看核心 | ⭐ 498 | Podcasting 2.0 开放播客运动的官方 XML 命名空间规范仓库，在保留 RSS 2.0 向后兼容性的前提下，赋予开放播客媲美商业封闭客户端的富媒体交互体验。 |
| [**OP3 (Open Podcast Prefix Project)**](https://github.com/skymethod/op3) | 听众数据分析与动态广告测量 | `GitHub Repo` | 必看核心 | ⭐ 144 | 完全开源、隐私优先且数据公开可验证的播客重定向前缀统计系统，让自托管与跨平台创作者摆脱商业平台黑盒数据，独立掌控真实下载与客户端分布。 |
| [**Podcast Index API Docs**](https://github.com/Podcastindex-org/docs-api) | Podcasting 2.0 协议与索引 API | `GitHub Repo` | 必看核心 | ⭐ 78 | 全球规模最大的开放独立播客目录 PodcastIndex.org 官方 REST API 文档与接口规范库，旨在维护不被巨头下架审查的中立公共播客索引底座。 |
| [**IAB Podcast Technical Measurement Guidelines**](https://github.com/IABTechLab/Podcast-Technical-Measurement) | 听众数据分析与动态广告测量 | `Guide` | 必看核心 | ⭐ 3 | 国际互动广告局（IAB Tech Lab）发布的全球播客受众测量与动态广告插播（DAI）核验技术标准，是商业播客广告交易与开源统计工具对齐的黄金准则。 |
| [**Apple Podcasts RSS Feed Requirements**](https://podcasters.apple.com/support/823-podcast-requirements) | 多平台分发规范与商业托管平台 | `Guide` | 必看核心 | — | Apple 官方发布的播客技术与 RSS 规范文档，客观上构成了全球几乎所有泛用型播客客户端（含小宇宙、Pocket Casts 等）共同遵循的底层兼容基准。 |
| [**小宇宙创作者后台 (Xiaoyuzhou Podcaster)**](https://podcaster.xiaoyuzhoufm.com/) | 多平台分发规范与商业托管平台 | `Platform` | 必看核心 | — | 中文播客生态最具影响力的分发与社区互动阵地，熟练掌握其外部独立 RSS 认领机制与国内 CDN 连通规范是中文创作者兼顾数据主权与公域增长的关键。 |
| [**Mutagen**](https://github.com/quodlibet/mutagen) | RSS 编程构建与音频章节工具 | `SDK/Library` | 强烈推荐 | ⭐ 2.00k | Python 生态最权威的纯 Python 多格式音频容器元数据读写库，是构建自动化播客后期母带处理、ID3 章节封面批量注入及 DAI 动态重封装的核心引擎。 |
| [**python-feedgen**](https://github.com/lkiesow/python-feedgen) | RSS 编程构建与音频章节工具 | `SDK/Library` | 强烈推荐 | ⭐ 797 | Python 生态广泛采用的标准化 RSS 2.0、Atom 与 Podcast 订阅源编程构建库，大幅简化自定义后端或 AI 音频流水线生成合规播客源的开发工作。 |
| [**Podlove Web Player**](https://github.com/podlove/podlove-web-player) | RSS 编程构建与音频章节工具 | `GitHub Repo` | 强烈推荐 | ⭐ 350 | 专为独立播客官网打造的旗舰级开源 HTML5 嵌入式播放器，将分章封面、同步字幕与倍速交互完整带入桌面与移动 Web 浏览器。 |
| [**Podlove Publisher**](https://github.com/podlove/podlove-publisher) | 开源播客自托管平台 | `GitHub Repo` | 强烈推荐 | ⭐ 310 | 基于 WordPress 生态构建的工业级开源播客发布套件，在欧洲与独立技术播客圈拥有极高渗透率，支持高度定制化的多格式 RSS 源输出。 |
| [**mp3chapters Editor**](https://github.com/mp3chapters/mp3chapters.github.io) | RSS 编程构建与音频章节工具 | `Tool` | 强烈推荐 | ⭐ 90 | 隐私安全、纯本地运行的开源 MP3 播客章节与分章封面可视化编辑器，一站式打通 Apple Podcasts 内嵌 ID3 章节与 Podcasting 2.0 章节工作流。 |
| [**OPAWG Podcast User-Agents Database**](https://github.com/opawg/user-agents-v2) | 听众数据分析与动态广告测量 | `Paper/Dataset` | 强烈推荐 | ⭐ 69 | 由开放播客分析工作组维护的行业级 User-Agent 识别与机器人过滤规则数据集，被 Castopod、OP3、Podlove 与众多商业托管商广泛采用为底层识别词典。 |
| [**Spotify for Creators**](https://creators.spotify.com/) | 多平台分发规范与商业托管平台 | `Platform` | 强烈推荐 | — | 由 Spotify for Podcasters（原 Anchor）升级而来的全球头部音视频创作者中心，是独立 RSS 播客触达海外年轻受众并拓展视频播客形态的核心分发节点。 |
| [**Transistor.fm**](https://transistor.fm/) | 多平台分发规范与商业托管平台 | `Platform` | 强烈推荐 | — | 备受独立技术团队、SaaS 企业与多节目播客网络推崇的现代商业播客托管标杆，在易用性、动态广告插播（DAI）与开放 RSS 规范支持间取得了极佳平衡。 |
| [**Podping**](https://github.com/Podcastindex-org/podping) | Podcasting 2.0 协议与索引 API | `GitHub Repo` | 前沿追踪 | ⭐ 20 | 专为开放播客 RSS 架构设计的全球分布式实时更新广播总线，彻底改变传统播客客户端依赖高频轮询（Polling）抓取 XML 的低效范式。 |
| [**Podcast Index MCP Server**](https://github.com/conorbronsdon/podcastindex-mcp) | Podcasting 2.0 协议与索引 API | `MCP Server` | 前沿追踪 | ⭐ 3 | 对接 Podcast Index 开放 API 的 Model Context Protocol (MCP) 服务端实现，打通大模型智能体对全网数百万播客 RSS 元数据的原生检索能力。 |
| [**PodcastGenerator**](https://github.com/PodcastGenerator/PodcastGenerator) | 开源播客自托管平台 | `GitHub Repo` | 进阶扩展 | ⭐ 620 | 轻量级无数据库架构的经典开源 PHP 播客发布系统，适合追求极简部署、低资源占用的个人独立播客自建源站。 |
| [**node-podcast**](https://github.com/maxnowack/node-podcast) | RSS 编程构建与音频章节工具 | `SDK/Library` | 进阶扩展 | ⭐ 165 | 轻量可靠的 Node.js 播客 RSS XML 生成器模块，适合现代全栈 Web 应用与 Serverless 边缘函数快速构建自定义播客分发接口。 |
| [**Castanet (Hugo Podcast Theme)**](https://github.com/mattstratton/castanet) | 开源播客自托管平台 | `GitHub Repo` | 进阶扩展 | ⭐ 124 | 专为播客创作者打造的 Hugo 静态站点与 RSS 构建框架，助力技术团队以 Jamstack + 对象存储架构实现近乎零成本的高可用播客自托管。 |
| [**Pinecast**](https://www.pinecast.com/) | 多平台分发规范与商业托管平台 | `Platform` | 进阶扩展 | — | 以高度开放、零平台绑架（No Lock-in）和高性价比著称的开发者友好型商业播客托管平台，适合不愿自行运维服务器但高度重视 RSS 迁移自由的独立创作者。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 客户端动态广告与时间戳解耦标准（Client-Side Ad Insertion & RSS VAST）：追踪 Podcasting 2.0 社区将广告提示点与正片分离的协议演进，解决服务端 DAI 音频拼接破坏外挂逐字稿与 JSON 章节时间轴同步的行业痛点。
- [ ] 联邦宇宙去中心化播客社交（ActivityPub & Fediverse Podcasting）：追踪 Castopod 等开源平台将播客频道映射为 ActivityPub 联邦节点的落地普及，打通跨泛用型客户端与 Mastodon 的开放评论互动。
- [ ] 音视频多源同发协议（<podcast:alternateEnclosure> 与 HLS 流式播客）：关注单一开放 RSS 源同时承载纯音频 MP3 与高清视频流（Video Podcast）的多平台兼容进展，打破视频播客对封闭平台的上传绑定。
- [ ] AI Agent 原生播客检索与秒级知识引用（Podcast MCP & 结构化逐字稿）：依托 Podcast Index MCP Server 与标准化同步字幕标签，播客音频正升级为大模型可跨节目检索并精确引用时间戳的结构化知识库。
- [ ] 隐私优先与公开可审计下载归因（OP3 开放测量生态）：随着广告主对商业播客数据透明度的要求提升，零原始 IP 存储、第三方公开可验证的开源前缀统计正成为独立播客商业化询价的新信任标准。
- [ ] 边缘计算 Serverless 动态音频拼接与实时 ID3 重写：利用 Cloudflare Workers 与 R2 等边缘设施按请求动态拼装前中贴片并实时修正二进制 ID3v2 CHAP 偏移量，使独立创作者低成本拥有企业级 DAI 能力。

</details>

<a id="cat-11-audiobook-voiceover-monetization"></a>

### 11. 有声书出海 (ACX/Spotify/Google Play)、商业配音与音频变现指南（17 条）

> 全面解析有声书出海平台（Audible ACX、Spotify for Authors、Voices by INaudio、Google Play Books、Apple Books）的版税机制与 AI 语音政策红线，系统梳理公版书（Standard Ebooks / Project Gutenberg）合规二创流水线、ACX 母带工程质检工具、ElevenLabs 声纹授权被动分成模式以及基于 GVAA 标准的企业多语种商业配音接单定价体系。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/11-audiobook-voiceover-monetization.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Audible ACX (Audiobook Creation Exchange)**](https://www.acx.com) | 有声书出海与分发平台 | `Platform` | 必看核心 | — | Amazon 旗下核心有声书制作撮合与出版平台，连接独立作者、出版社与真人配音演员，直通 Audible、Amazon 与 Apple Books 三大零售终端。 |
| [**ElevenLabs Voice Library & Voice Payouts**](https://elevenlabs.io/voice-library) | 声音授权分成与商业配音定价 | `Platform` | 必看核心 | — | 全球规模最大的商业级 AI 声纹授权市场与被动分成平台，同时内置 Studio 多角色长篇有声书编排与直连分发工作流。 |
| [**Google Play Books Partner Center (Auto-Narrated)**](https://play.google.com/books/publish/) | 有声书出海与分发平台 | `Platform` | 必看核心 | — | Google 官方全球图书与有声书出版后台，覆盖 75+ 国家与地区，提供业内最成熟的免费官方原生 TTS 自动有声化与外发授权机制。 |
| [**GVAA Rate Guide**](https://globalvoiceacademy.com/gvaa-rate-guide/) | 声音授权分成与商业配音定价 | `Guide` | 必看核心 | — | 北美与全球非工会（Non-Union）商业配音行业公认的黄金定价基准指南，详列全媒介类型、授权周期与投放范围的阶梯报价区间。 |
| [**Project Gutenberg License & Commercial Policy Guide**](https://www.gutenberg.org/policy/license.html) | 公版书二创与合规排版生态 | `Guide` | 必看核心 | — | 全球最大公版文献库 Project Gutenberg 的官方许可与商业使用合规指南，界定公版文本自由商用与商标保护之间的法律边界。 |
| [**Spotify for Authors**](https://authors.spotify.com) | 有声书出海与分发平台 | `Platform` | 必看核心 | — | Spotify 官方有声书创作者与独立出版商直投门户，提供听众画像分析、兑换码营销与面向数亿流媒体订阅用户的有声书变现通道。 |
| [**Standard Ebooks**](https://standardebooks.org) | 公版书二创与合规排版生态 | `Platform` | 必看核心 | — | 致力于将公有领域经典文学进行现代出版级校对、排版与语义清洗的开源数字图书馆，所有衍生排版成果均以 CC0 献入公有领域。 |
| [**Voices by INaudio (原 Findaway Voices)**](https://inaudio.com) | 有声书出海与分发平台 | `Platform` | 必看核心 | — | 从 Spotify 分拆重回独立运营的全球头部有声书聚合分发平台，一键连接 Apple Books、Chirp、OverDrive 公共图书馆等 40 余家国际渠道。 |
| [**ElevenLabs Python SDK**](https://github.com/elevenlabs/elevenlabs-python) | 开源有声书生产与母带工具链 | `SDK/Library` | 强烈推荐 | ⭐ 3.23k | ElevenLabs 官方开源 Python SDK，支持多语种高表现力语音合成、发音词典精确控制、声纹克隆管理与长音频流式工程化调度。 |
| [**ACXMaster**](https://github.com/ScriptTiger/ACXMaster) | 开源有声书生产与母带工具链 | `GitHub Repo` | 强烈推荐 | ⭐ 3 | 面向 Audible ACX 与主流有声书分发平台技术规范的开源批量音频合规检测（Check）与自动化母带响度处理（Master）工具。 |
| [**Apple Books Digital Narration**](https://authors.apple.com/audiobooks) | 有声书出海与分发平台 | `Platform` | 强烈推荐 | — | Apple 官方托管的数字语音有声书生成与零售计划，帮助独立作者与中小出版商将重排式电子书低门槛转化为 Apple Books 专属高品质有声书。 |
| [**Voice123**](https://voice123.com) | 声音授权分成与商业配音定价 | `Platform` | 强烈推荐 | — | 全球头部的零交易佣金商业配音直连撮合市场，广泛服务于财富 500 强企业的多语种广告、E-Learning、游戏与品牌声音定制需求。 |
| [**Voices.com**](https://www.voices.com) | 声音授权分成与商业配音定价 | `Platform` | 强烈推荐 | — | 全球交易规模领先的企业级多语种配音与音频本地化托管平台，提供从选角试音、版权合同托管到跨国安全结算的闭环服务。 |
| [**ElevenLabs Official MCP Server**](https://github.com/elevenlabs/elevenlabs-mcp) | 开源有声书生产与母带工具链 | `MCP Server` | 前沿追踪 | ⭐ 1.57k | ElevenLabs 官方开源的 Model Context Protocol (MCP) 服务端，赋能 AI 智能体直接调用多语种商业配音、声纹克隆与音效生成能力。 |
| [**Standard Ebooks Toolset**](https://github.com/standardebooks/tools) | 公版书二创与合规排版生态 | `GitHub Repo` | 进阶扩展 | ⭐ 1.70k | Standard Ebooks 官方开源的 Python 电子书标准化生产、排版净化与语义质检命令行工具集。 |
| [**Author's Republic**](https://www.authorsrepublic.com) | 有声书出海与分发平台 | `Platform` | 进阶扩展 | — | 面向全球独立作者与跨国出版工作室的广域有声书聚合分发商，覆盖 Audiobooks.com、Libro.fm、Hoopla 等零售、订阅及图书馆网络。 |
| [**Kobo Writing Life (Audiobooks)**](https://www.kobo.com/writinglife) | 有声书出海与分发平台 | `Platform` | 进阶扩展 | — | Rakuten Kobo 官方自助出版平台，在加拿大、欧洲及亚太市场拥有深厚付费听众基础，对多语种与 AI 旁白非独家分发高度友好。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] Audible ACX Voice Replica 与 KDP Virtual Voice 向非美国本土作者、多语种市场及第三方工作室授权接口的开放进程
- [ ] Spotify Premium Audiobooks 订阅时长池（Listening Hours Pool）跨国扩张后的单小时流媒体分账费率波动与多角色戏剧化有声书权重变化
- [ ] 欧盟《人工智能法案》（EU AI Act）与美国各州数字分身法案（如加州 AB 2602 / ELVIS Act）对商业配音合同中 AI 声纹克隆知情同意及二次转授权的强制约束
- [ ] SAG-AFTRA 数字声纹复制品（Digital Voice Replica）工会最低保障费率向非工会（Non-Union / GVAA）企业多语种广告与游戏配音市场的传导效应
- [ ] 端侧开源多角色情感对话大模型（如 Kokoro 演进生态与零样本跨语种韵律迁移）对长篇有声书制作成本趋零化的冲击与平台反垃圾审核升级
- [ ] EPUB 3 Media Overlays（音文逐句同步高亮有声电子书）在海外教育出版、语言学习及短视频联动引流变现中的规模化商业落地

</details>

<a id="cat-12-audio-ai-awesome-lists"></a>

### 12. 语音大模型、音频 DSP、播客制作与音乐 AI 精选大合集（21 条）

> 系统聚合 GitHub 高星音频与语音技术权威导航仓库（Awesome Lists），全面覆盖原生语音大模型（Audio/Speech LLM）、实时 Voice Agent、零样本 TTS 与 ASR 顶会论文、C++/Rust 音频 DSP 与插件开发、WebAudio 声画可视化、现代播客后期工程、数字音乐制作及生成式音乐 AI 生态。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/12-audio-ai-awesome-lists.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**awesome-speech-recognition-speech-synthesis-papers**](https://github.com/zzw922cn/awesome-speech-recognition-speech-synthesis-papers) | 语音识别与语音合成 (ASR & TTS) | `Awesome List` | 必看核心 | ⭐ 3.13k | GitHub 语音技术领域高星经典论文合集，完整记录深度学习在自动语音识别、语音合成、声纹识别与歌声合成领域的技术演进脉络。 |
| [**awesome-musicdsp**](https://github.com/olilarkin/awesome-musicdsp) | 音频 DSP、科学计算与可视化 | `Awesome List` | 必看核心 | ⭐ 3.08k | 由知名音频开发者 Oli Larkin 维护的音乐 DSP 与音频编程精选宝库，聚焦高性能合成器算法、插件开发框架与音频专用编译语言。 |
| [**awesome-python-scientific-audio**](https://github.com/faroit/awesome-python-scientific-audio) | 音频 DSP、科学计算与可视化 | `Awesome List` | 必看核心 | ⭐ 1.73k | 科学音频与音乐研究领域的 Python 生态官方级 Awesome 清单，全方位覆盖声学特征工程、音源分离、空间声学仿真与 MIR 评估工具。 |
| [**awesome-audio-dsp**](https://github.com/BillyDM/awesome-audio-dsp) | 音频 DSP、科学计算与可视化 | `Awesome List` | 必看核心 | ⭐ 1.50k | 数字音频信号处理（Audio DSP）与现代音频插件开发权威导航，贯穿声学数学理论、跨平台实时音频编程库与开源效果器实战。 |
| [**Awesome-Speech-Language-Model**](https://github.com/ddlBoJack/Awesome-Speech-Language-Model) | 语音大模型与 Voice Agent | `Awesome List` | 必看核心 | ⭐ 205 | 专注于端到端语音语言模型（SpeechLMs）的学术与开源导航，梳理从级联 ASR+LLM+TTS 向原生语音生成范式演进的核心文献与代码。 |
| [**awesome-text-to-speech**](https://github.com/ai4s-research/awesome-text-to-speech) | 语音识别与语音合成 (ASR & TTS) | `Awesome List` | 必看核心 | ⭐ 14 | 高时效性的现代文本转语音（TTS）与声音克隆精选列表，聚焦新一代生成式语音合成模型、开源推理框架与客观评测基准。 |
| [**Awesome-Audio-LLM**](https://github.com/VoxTing/Awesome-Audio-LLM) | 语音大模型与 Voice Agent | `Awesome List` | 必看核心 | ⭐ 0 | 全面追踪音频大语言模型（Audio-LLM）前沿进展的精选导航仓库，覆盖广义声学事件理解、语音交互及跨模态音频推理架构。 |
| [**awesome-audio-visualization**](https://github.com/willianjusten/awesome-audio-visualization) | 音频 DSP、科学计算与可视化 | `Awesome List` | 强烈推荐 | ⭐ 5.13k | 专注于音频可视化与声画交互技术的精选资源集，覆盖 Web 端波形编辑器渲染、实时频谱分析及生成式声学视觉艺术。 |
| [**awesome-music-production**](https://github.com/ad-si/awesome-music-production) | 音乐制作、音乐 AI 与播客创作 | `Awesome List` | 强烈推荐 | ⭐ 1.60k | 贯穿现代数字音乐创作全生命周期的软件与服务索引，连接宿主工作站、虚拟乐器插件、采样资产与独立音乐全球分发渠道。 |
| [**awesome-webaudio**](https://github.com/notthetup/awesome-webaudio) | 音频 DSP、科学计算与可视化 | `Awesome List` | 强烈推荐 | ⭐ 1.43k | 浏览器端 Web Audio API 生态高星导航仓库，聚合前端音频合成框架、WebMIDI 接口库、浏览器内混音器及技术演讲资源。 |
| [**awesome-ai-voice**](https://github.com/wildminder/awesome-ai-voice) | 语音识别与语音合成 (ASR & TTS) | `Awesome List` | 强烈推荐 | ⭐ 596 | 面向开源社区的 AI 语音技术追踪列表，涵盖本地化 TTS、即时声音克隆、高准确率 ASR 以及底层神经音频编解码器。 |
| [**awesome-speech-dataset**](https://github.com/bunyaminergen/awesome-speech-dataset) | 语音识别与语音合成 (ASR & TTS) | `Paper/Dataset` | 强烈推荐 | ⭐ 28 | 开源语音数据集全景索引仓库，覆盖多语种语音识别、高保真语音合成、情感计算与语音深伪检测等核心训练语料。 |
| [**awesome-voice-ai**](https://github.com/ALLBOTSIO/awesome-voice-ai) | 语音大模型与 Voice Agent | `Awesome List` | 强烈推荐 | ⭐ 17 | 面向生产级语音交互应用的工程化全景目录，打通从底层模型推理到 WebRTC/Telephony 实时语音通信的全栈工具链。 |
| [**awesome-podcasting**](https://github.com/elpem/awesome-podcasting) | 音乐制作、音乐 AI 与播客创作 | `Awesome List` | 强烈推荐 | ⭐ 0 | 面向播客创作者与长音频工程团队的全流程实战工具指南，串联远程录音、人声降噪混音、自动响度母带处理与托管分发平台。 |
| [**ai-audio-startups**](https://github.com/csteinmetz1/ai-audio-startups) | 音乐制作、音乐 AI 与播客创作 | `Guide` | 前沿追踪 | ⭐ 1.78k | 全球 AI 音频与音乐科技初创企业商业情报目录，全景呈现智能混音、生成式音乐、神经语音及声学创作工具的市场竞争格局。 |
| [**awesome-large-audio-models**](https://github.com/EmulationAI/awesome-large-audio-models) | 语音大模型与 Voice Agent | `Awesome List` | 前沿追踪 | ⭐ 747 | 聚焦大型音频模型（Large Audio Models）在声学信号处理、语音理解与生成领域落地的精选文献与模型索引。 |
| [**Awesome-SpeechLM-Survey**](https://github.com/dreamtheater123/Awesome-SpeechLM-Survey) | 语音大模型与 Voice Agent | `Guide` | 前沿追踪 | ⭐ 227 | 《Recent Advances in Speech Language Models》学术综述官方配套知识库，全景式梳理语音-文本联合建模的架构设计与评测体系。 |
| [**awesome-voice-agents**](https://github.com/whobot-ai/awesome-voice-agents) | 语音大模型与 Voice Agent | `Awesome List` | 前沿追踪 | ⭐ 82 | 专注于对话式语音智能体（Voice AI Agents）生态的精选合集，聚合实时多轮交互框架、通信中间件与垂直场景落地工具。 |
| [**awesome-deep-learning-music**](https://github.com/ybayle/awesome-deep-learning-music) | 音乐制作、音乐 AI 与播客创作 | `Awesome List` | 进阶扩展 | ⭐ 3.01k | 深度学习在音乐分析与音乐信息检索（MIR）领域应用的经典文献知识库，系统汇总学术论文、公开数据集与可复现研究代码。 |
| [**awesome-music**](https://github.com/noteflakes/awesome-music) | 音乐制作、音乐 AI 与播客创作 | `Awesome List` | 进阶扩展 | ⭐ 2.58k | 面向程序员与算法音乐家的代码级音乐工具大合集，深度覆盖音乐专用编程语言、现场编码（Live Coding）、MIDI 处理库与乐谱渲染框架。 |
| [**awesome-voice-conversion**](https://github.com/JeffC0628/awesome-voice-conversion) | 语音识别与语音合成 (ASR & TTS) | `Awesome List` | 进阶扩展 | ⭐ 275 | 专注于音色转换（Voice Conversion）与歌声转换（SVC）垂直领域的论文、预训练特征提取器与开源项目导航。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 端到端原生全双工语音大模型（Full-Duplex Native SpeechLMs）与超低比特率语义-声学解耦神经音频编解码器（Neural Audio Codecs）演进
- [ ] 可微分数字信号处理（DDSP / Differentiable DSP）与神经网络音效器在 VST3/CLAP 宿主插件中的端侧实时推理落地
- [ ] 毫秒级端到端延迟的 Voice AI Agent 实时通信栈（WebRTC + 端侧语义级话轮转换 Turn-taking 与情绪感知反馈）
- [ ] 面向分轨可控创作（Stem-level Controllable Generation）与 MIDI/符号协同编辑的新一代开源生成式音乐大模型
- [ ] 基于 WebGPU 与 AudioWorklet 的浏览器原生零安装 DAW、空间音频渲染引擎及高帧率声画交互可视化管线
- [ ] 播客与长音频生产的 AI 原生工作流：基于文本转录的非破坏性多轨剪辑、说话人日志（Speaker Diarization）与自动响度母带标准化

</details>

## 🗓️ 未来更新留空区与定时自动更新机制

### 1. 预留重点扩充槽位（Reserved Slots）

| 槽位编号 | 所属分类 | 预留主题 | 状态 | 备注 |
| :--- | :--- | :--- | :-: | :--- |
| `AUD-01` | `ebook-to-audiobook-tools` | 长篇小说自动识别说话人性别情绪并自动混入环境音效的开源导演管线 | 🟡 待补充 | 追踪广播剧级全自动配音合成项目 |
| `AUD-02` | `audiobook-voiceover-monetization` | 主流平台（Audible/Spotify/喜马拉雅/YouTube）AI 合成语音变现政策对照表 | 🟡 待补充 | 持续跟踪各平台分成门槛与合规要求 |

当前待审核自动发现候选数：**0** 条（详见 [BACKLOG.md](BACKLOG.md) 与 `data/pending_inbox.json`）。

### 2. GitHub Actions 定时自动更新流水线

本仓库内置完整的自动化巡检与文档重渲染管线，无需人工手动维护数据：

1. **定时触发**：`.github/workflows/scheduled-update.yml` 每周一 `02:00 UTC`（北京时间 `10:00`）自动运行，也可在 GitHub Actions 页面一键点击 **Run workflow** 手动触发。
2. **元数据保鲜**：`scripts/scheduled_update.py` 通过 GitHub GraphQL API 批量刷新 `data/catalog.json` 中全部开源仓库的最新 Stars、Forks、最近推送日期与归档状态。
3. **增量趋势发现**：按 `data/watch_queries.json` 中的关键词检索新晋高星项目，自动去重后写入 `data/pending_inbox.json` 留空候选池，绝不破坏已精选主表结构。
4. **文档与可视化同步**：自动调用 `scripts/render_docs.py` 重新渲染 `README.md`、`INDEX.md`、`BACKLOG.md`、`categories/*.md` 与 `docs/` 数据，并触发 GitHub Pages 自动部署。

```bash
# 本地一键重渲染全部 Markdown 文档与可视化门户数据
python scripts/render_docs.py
```

## 📄 License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork 或通过 [Issue 表单](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交优质新资源。
