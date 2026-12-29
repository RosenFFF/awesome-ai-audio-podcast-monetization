# 04. AI 双人对话播客自动生成引擎 (NotebookLM 开源替代)

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/#cat=ai-podcast-generators) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖对标 Google NotebookLM Audio Overviews 的开源 AI 双人/多人对话播客自动生成技术栈，涵盖多模态文档转播客 Python SDK、私有化全栈知识工作台、多智能体口语剧本编排框架，以及支持笑声停顿、重叠抢话与 60~90 分钟单次直出的原生多说话人对话 TTS 基座大模型。

**本专题统计**：收录 **18** 条精选资源 ｜ GitHub 累计 **197,650** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、范式跃迁：从单向朗读到双人认知共鸣
Google NotebookLM 引爆了知识播客新范式。其核心壁垒并非机械摘要朗读，而是构建“拆解主讲人+好奇追问者”的双人认知互补模型：借由反问、通俗类比、附和抢话与笑声停顿，将高密度论文与财报转化为低认知负荷的伴随式对谈。围绕数据隐私不出域、多模型解耦与音色克隆诉求，开源社区已建成完整的替代技术栈。

### 二、双层架构演进：编排工作台与原生对话 TTS
1. **多模态编排与全栈工作台**：以 `Podcastfy`（Python SDK）、`Open Notebook` 与 `SurfSense`（私有化知识库）、`NotebookLlama` 为代表，采用“文本清洗→结构化撰稿→口语戏剧化重写（注入语气词与打断）”多阶段流水线，支持多信源融合与 1~4 人角色定制。
2. **原生多说话人长上下文声学基座**：传统单句拼接 TTS 易暴露轮替生硬与情绪割裂。新一代对话语音大模型（`Dia`、`VibeVoice`、`MOSS-TTSD`、`SoulX-Podcast`、`MoonCast`）基于低帧率语音 Tokenizer 与 LLM 骨干，直接接收 `[S1]`/`[S2]` 及 `(laughs)` 剧本，单次直出 60~90 分钟音色稳定、富含呼吸感与重叠抢话的真人级长播客。

### 三、场景化选型指南
- **开发集成**：自动化批处理首选 `Podcastfy` 或接入 `Podcast Generator MCP`。
- **私有化平台**：本地离线知识库首选 `Open Notebook` 或 `SurfSense`；企业容器化部署首选 `NVIDIA PDF-to-Podcast`。
- **拟真声学基座**：英文笑声与副语言表现优选 `Dia`；中英双语、方言及超长单次合成优选 `MOSS-TTSD` 与 `SoulX-Podcast`。

## ⚡ 实操落地路线

1. 多模态信源清洗与论点提炼：解析 PDF 论文、网页或视频字幕，利用轻量模型剔除排版乱码与引用噪声，抽取核心洞见、反直觉数据与争议话题钩子。
2. 双主播互补人设与叙事弧线编排：构建“资深拆解主讲人 + 站在听众视角追问的捧哏嘉宾”双智能体角色，将枯燥专业概念映射为生活化类比与层层递进的问答大纲。
3. 戏剧化口语重写与副语言标签注入：通过专项润色 Prompt 消除书面朗读腔，注入口头附和、犹豫停顿、自然抢话及 [S1]/[S2]、(laughs)、(sighs) 等声学控制标记。
4. 原生多说话人长上下文声学合成：绑定每位主播 10~20 秒参考音频完成零样本音色克隆，调用 Dia、MOSS-TTSD、SoulX-Podcast 或 VibeVoice 单次直出跨轮次情绪连贯的对谈音频。
5. 录音室底噪融合与播客标准化母带分发：混入微弱 Room Tone 消除数字静音断层，按播客工业标准执行 -16 LUFS 响度归一化，封装章节元数据并导出 MP3 或 RSS 订阅源。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Input["1. 多模态信源摄取"]
        A1["学术论文 / 企业 PDF"]
        A2["新闻网页 / RSS / 笔记"]
        A3["YouTube 字幕 / 图表"]
    end
    subgraph Script["2. 多智能体双人剧本编排"]
        B1["轻量模型清洗噪声与核心论点提炼"]
        B2["双人角色建模 (拆解主讲人 + 好奇追问者)"]
        B3["戏剧化口语重写与副语言注入 (laughs / sighs / 打断)"]
        B1 --> B2 --> B3
    end
    subgraph Synthesis["3. 双路径对话声学合成"]
        C1["路径A: 原生多说话人长上下文对话 TTS\n(Dia / VibeVoice / MOSS-TTSD / SoulX-Podcast)"]
        C2["路径B: 模块化角色分轨 TTS 拼接\n(ChatTTS / Kokoro / ElevenLabs)"]
    end
    subgraph Post["4. 后期混音与交付"]
        D1["录音室环境底噪融合 (Room Tone) 与 -16 LUFS 响度均衡"]
        D2["双人对谈播客成品 (MP3 / 章节时间轴 / RSS / MCP 分发)"]
        D1 --> D2
    end
    A1 & A2 & A3 --> B1
    B3 -->|"单次直出 60~90 分钟连贯对谈"| C1
    B3 -->|"逐轮合成 + 交叉淡入淡出"| C2
    C1 & C2 --> D1
```

## 📚 精选索引表（共 18 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**VibeVoice**](https://github.com/microsoft/VibeVoice) | 原生多说话人对话 TTS 基座模型 | `Model` | 必看核心 | ⭐ 58.0k<br><sub>2026-10-08</sub> | 微软开源的前沿长篇多说话人对话音频生成框架，攻克了超长播客合成中的上下文遗忘与音色退化难题，支持单次高达 90 分钟的四人自然对话生成。<br><sub>💡 采用 Qwen2.5 LLM 追踪对话语义流 + 7.5Hz 超低帧率连续语音 Tokenizer + 扩散声学头的创新架构；单次可连续合成长达 90 分钟、最多 4 位说话人自然轮替且音…</sub> | `参考 microsoft/VibeVoice 官方架构文档与开源生态权重部署长音频或实时推理服务` |
| 2 | [**Open Notebook**](https://github.com/lfnovo/open-notebook) | 开源 NotebookLM 全栈知识工作台 | `Platform` | 必看核心 | ⭐ 43.4k<br><sub>2026-12-27</sub> | 隐私优先的开源自托管研究笔记与知识工作台，完整复刻并扩展了 Google NotebookLM 体验，支持多模态信源检索管理与 1~4 人多角色自定义对话播客生成。<br><sub>💡 全功能自托管隐私优先的 NotebookLM 旗舰开源替代品；内置高级 Podcast Generator，突破双人固定限制，支持定制 1~4 位不同性格与立场的主持/嘉宾档案，兼容 Ol…</sub> | `docker compose up -d (支持配置 Ollama / OpenAI / Anthropic 与多种 TTS 引擎)` |
| 3 | [**NotebookLlama**](https://github.com/meta-llama/llama-cookbook/tree/main/end-to-end-use-cases/NotebookLlama) | 企业级与官方参考架构蓝图 | `Guide` | 必看核心 | ⭐ 18.6k<br><sub>2026-05-19</sub> | Meta 官方在 llama-cookbook 中开源的端到端 PDF 转双人播客配方（Recipe），完整示范如何纯用开源 Llama 模型族与开源 TTS 构建富有戏剧张力的播客流水线。<br><sub>💡 Meta 官方拆解 AI 双人播客底层工程秘诀的标杆教程：揭示了“小模型清洗 PDF 乱码 → 大模型撰写逻辑初稿 → 戏剧化重写模型专项注入打断、语气词与情绪起伏 → Parler-TT…</sub> | `克隆 meta-llama/llama-cookbook 后按序运行 end-to-end-use-cases/NotebookLlama…` |
| 4 | [**SurfSense**](https://github.com/MODSetter/SurfSense) | 开源 NotebookLM 全栈知识工作台 | `Platform` | 必看核心 | ⭐ 17.6k<br><sub>2026-12-27</sub> | Apache-2.0 协议开源的企业与个人私有化 NotebookLM / Perplexity 融合替代平台，支持跨平台连接海量私密数据源并一键编译高质量多角色 AI 播客音频。<br><sub>💡 将企业与个人多源外部知识库（网页书签、PDF、Notion、Slack、GitHub、YouTube）统一接入混合 RAG，内置播客生成工作室（Podcast Studio），支持纯本地…</sub> | `支持 Docker 一键自托管或桌面端安装包部署，内置本地推理与多 TTS 适配器` |
| 5 | [**Podcastfy**](https://github.com/souzatharsis/podcastfy) | 端到端播客生成 SDK 与流水线 | `SDK/Library` | 必看核心 | ⭐ 6.91k<br><sub>2026-05-04</sub> | 模块化开源 Python 软件包与 CLI 工具，专注以代码可编程方式将多模态内容（网页、PDF、图像、视频）自动转化为多语种、风格可高度定制的 AI 双人对谈播客音频。<br><sub>💡 开源社区最主流的编程级 NotebookLM 播客生成替代库；支持将 PDF、网页 URL、YouTube 视频、图片与自定义主题转化为多语言双人深度对话，解耦支持 100+ LiteLL…</sub> | `pip install podcastfy && python -m podcastfy.client --url https://exa…` |
| 6 | [**ChatTTS**](https://github.com/2noise/ChatTTS) | 原生多说话人对话 TTS 基座模型 | `Model` | 强烈推荐 | ⭐ 40.2k<br><sub>2026-04-10</sub> | 专为日常对话与 LLM 语音交互场景优化的高星开源中英双语生成式语音模型，在中文口语停顿、笑声与碎语韵律控制上具备极高易用性与广泛生态集成。<br><sub>💡 GitHub 超 3 万星的中文/英文对话式 TTS 里程碑项目；支持细粒度内联韵律控制词（如 [laugh] 笑声、[uv_break] 口语停顿与语气助词），被大量早期与轻量级中文双人…</sub> | `pip install ChatTTS (支持 Python API 固定男女双音色 Seed 交替合成播客对白)` |
| 7 | [**SoulX-Podcast**](https://github.com/Soul-AILab/SoulX-Podcast) | 原生多说话人对话 TTS 基座模型 | `Model` | 强烈推荐 | ⭐ 3.88k<br><sub>2025-12-11</sub> | 专为长篇多轮多说话人播客场景定制的开源对话语音大模型，兼具小时级音色稳定性、丰富副语言情感表达以及极具地域特色的中文方言对谈合成能力。<br><sub>💡 针对播客强互动属性深度优化，不仅支持 90 分钟以上超长多轮对话与笑声、叹气、清嗓等副语言控制，更独家支持普通话、英语及粤语、四川话、河南话等方言双人播客生成。</sub> | `git clone https://github.com/Soul-AILab/SoulX-Podcast && pip install…` |
| 8 | [**Open-NotebookLM**](https://github.com/gabrielchua/open-notebooklm) | 端到端播客生成 SDK 与流水线 | `Tool` | 强烈推荐 | ⭐ 2.59k<br><sub>2024-12-07</sub> | 轻量级开源 PDF 与网页 URL 转双人对话播客工具，附带开箱即用的 Gradio Web 交互界面，适合快速部署体验或二次改造提示词与语音合成后端。<br><sub>💡 极简高可读性的开源 NotebookLM Audio Overview 复刻实现；通过强制结构化 JSON Schema 引导开源 Llama 大模型产出自然双人对谈剧本，并调用 Melo…</sub> | `git clone https://github.com/gabrielchua/open-notebooklm && pip insta…` |
| 9 | [**NVIDIA PDF-to-Podcast Blueprint**](https://github.com/NVIDIA-AI-Blueprints/pdf-to-podcast) | 企业级与官方参考架构蓝图 | `GitHub Repo` | 强烈推荐 | ⭐ 892<br><sub>2026-10-14</sub> | NVIDIA 官方开源的企业级私有化 PDF 转双人播客参考架构蓝图，提供容器化全栈前后端、多文档关联分析及基于 NIM 微服务的高性能推理管线。<br><sub>💡 企业级生产架构范本：支持区分“核心目标 PDF”与“背景参考上下文 PDF”，通过多智能体工作流编排结构化对谈大纲与双人脚本，基于 Docker Compose 与 NVIDIA NIM…</sub> | `git clone https://github.com/NVIDIA-AI-Blueprints/pdf-to-podcast && d…` |
| 10 | [**MoonCast**](https://github.com/jzq2000/MoonCast) | 学术与多智能体播客生成框架 | `GitHub Repo` | 强烈推荐 | ⭐ 351<br><sub>2025-04-11</sub> | 由中科大、月之暗面与微软研究院联合开源的零样本任意文档转自发式双人播客框架，重点攻克真实播客中的即兴感（Spontaneity）与口语韵律连贯性。<br><sub>💡 端到端“Zero-Shot Any-to-Podcast”标杆系统：内置专门消除书面朗读腔的即兴口语剧本生成模块（自动编排呼吸停顿与口头禅），配合长上下文音频语言模型生成高度拟真的自发式双…</sub> | `git clone https://github.com/jzq2000/MoonCast (支持输入 PDF/网页/纯文本一键产出双人中…` |
| 11 | [**FireRedTTS-2**](https://github.com/FireRedTeam/FireRedTTS2) | 原生多说话人对话 TTS 基座模型 | `Model` | 前沿追踪 | ⭐ 1.44k<br><sub>2025-10-26</sub> | FireRedTeam 开源的新一代长篇流式多说话人对话 TTS 系统，专为自动化双人播客生成与高拟真交互式多轮语音聊天而构建。<br><sub>💡 采用文本与语音交错序列（Text-Speech Interleaved）与双 Transformer 流式架构，结合超低码率流式语音分词器，在双人长播客合成与实时多角色对话交互中兼具高稳定…</sub> | `git clone https://github.com/FireRedTeam/FireRedTTS2 (提供多说话人对话剧本合成与音色…` |
| 12 | [**Dia2**](https://github.com/nari-labs/dia2) | 原生多说话人对话 TTS 基座模型 | `Model` | 前沿追踪 | ⭐ 1.20k<br><sub>2025-11-29</sub> | Nari Labs 推出的第二代实时流式对话语音合成模型，兼顾多轮对话上下文韵律连贯性与超低首包延迟，面向实时交互播客与双工语音智能体场景。<br><sub>💡 在初代 Dia 基础上实现架构级流式进化（提供 1B 与 2B 规格），输入前几个词即可启动实时流式对话音频合成，为“听众实时打断互动式 AI 播客”扫清了首包延迟障碍。</sub> | `通过 nari-labs/dia2 仓库与 Hugging Face 权重运行本地流式推理管线` |
| 13 | [**TTSD-eval**](https://github.com/OpenMOSS/TTSD-eval) | 学术与多智能体播客生成框架 | `Paper/Dataset` | 前沿追踪 | ⭐ 11<br><sub>2026-03-16</sub> | 面向多说话人对话与 AI 播客语音生成的开源客观评测基准与工具集，用于量化评估各类对话 TTS 模型在长篇双人对谈中的真实交互质量。<br><sub>💡 弥补了传统单句 TTS 指标（WER/SIM）无法衡量双人播客“对话交互感”的空白；系统性构建针对多说话人长音频在话轮转换时机、说话人一致性、跨轮情绪连贯性与声学质量的客观评测流水线。</sub> | `git clone https://github.com/OpenMOSS/TTSD-eval && pip install -r req…` |
| 14 | [**PDF2Audio**](https://github.com/lamm-mit/PDF2Audio) | 端到端播客生成 SDK 与流水线 | `Tool` | 进阶扩展 | ⭐ 1.39k<br><sub>2025-04-18</sub> | 麻省理工学院 LAMM 实验室开源的学术 PDF 转双人播客与专题讲座音频生成工具，支持交互式编辑对谈草稿与自定义主持人专业深度指令。<br><sub>💡 专为科研论文阅读与学术传播优化的开源工具：支持批量导入多篇 PDF 论文，提供“双人播客对谈、学术研讨、课堂讲授”等多种提示词模板，并允许研究者在合成音频前人工介入精修对白草稿。</sub> | `git clone https://github.com/lamm-mit/PDF2Audio && python app.py (或直接…` |
| 15 | [**Local-NotebookLM**](https://github.com/Goekdeniz-Guelmez/Local-NotebookLM) | 端侧本地化与智能体 MCP 生态 | `Tool` | 进阶扩展 | ⭐ 1.06k<br><sub>2026-05-08</sub> | 轻量级纯本地离线 PDF 转双人对话播客生成工具，无需上传任何敏感文档至外部商业 API 即可在个人设备上完成端到端音频概览制作。<br><sub>💡 面向极客与隐私敏感场景的零云端依赖流水线：从 PDF 解析、双人对话剧本撰写与润色到多角色语音渲染，可全链路对接本地模型（如 Ollama / MLX 与本地开源 TTS），一行命令离线生…</sub> | `pip install local-notebooklm 或克隆仓库通过 Python API / CLI 本地执行` |
| 16 | [**PodAgent**](https://github.com/yujxx/PodAgent) | 学术与多智能体播客生成框架 | `GitHub Repo` | 进阶扩展 | ⭐ 129<br><sub>2025-05-16</sub> | 顶会论文开源的全自动多智能体协作播客生成框架，通过编剧策划、主持人控场与专家嘉宾碰撞的三方智能体机制产出有深度的对谈节目并自动配音混音。<br><sub>💡 针对单一大模型写播客剧本容易内容浅薄重复的痛点，提出“主持人-嘉宾-编剧（Host-Guest-Writer）”多智能体角色分工框架，结合音色库自动角色匹配与副语言音效增强，大幅提升信息深…</sub> | `git clone https://github.com/yujxx/PodAgent (按说明配置多智能体 LLM API 与语音合成池)` |
| 17 | [**Podcast Generator MCP**](https://github.com/adamanz/podcast-generator-mcp) | 端侧本地化与智能体 MCP 生态 | `MCP Server` | 进阶扩展 | ⭐ 6<br><sub>2025-06-13</sub> | 基于 MCP 协议的开源 AI 双人播客自动生成服务端，赋予主流桌面 AI 助手与编码智能体一键将讨论上下文、PDF 或研究报告渲染为双人播客音频的能力。<br><sub>💡 打通智能体工作流与音频消费的桥梁：遵循 Model Context Protocol 标准协议，让用户在 Claude Desktop、Cursor 或自定义 Agent 中直接发送文档或…</sub> | `在 Claude Desktop 或 MCP 客户端配置文件中注册 podcast-generator-mcp 服务节点并配置语音 API…` |
| 18 | [**mlx-podcast**](https://github.com/nkthakur48/mlx-podcast) | 端侧本地化与智能体 MCP 生态 | `Tool` | 进阶扩展 | ⭐ 1<br><sub>2026-08-18</sub> | 基于 Apple MLX 框架深度硬件加速的 Mac 本地离线 NotebookLM 播客生成器，集成情绪语调路由与录音室底噪混音，消除分句拼接的数字断层感。<br><sub>💡 专为 Apple Silicon（M1/M2/M3/M4 Mac）统一内存与 MLX 框架原生打造：利用本地开源 LLM 生成带情绪标签（兴奋、好奇、温和）的双人剧本，调用超快 Kokor…</sub> | `git clone https://github.com/nkthakur48/mlx-podcast (在 macOS Apple Si…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 实时全双工可打断互动播客（Interactive Live Podcast）：结合 Dia2、VibeVoice-Realtime 等流式对话声学模型与语音大模型，支持听众随时插话追问并由双主播即时回应后无缝回归主线。
- [ ] 端到端文本-音频统一生成（Native Omni Any-to-Podcast）：跨越“LLM 写剧本 + TTS 读剧本”的级联信息损耗，由统一多模态基座从原始文档直接联合规划对谈逻辑、幽默梗点、重叠抢话与声学韵律。
- [ ] 90 分钟级超长上下文零漂移圆桌合成：依托 7.5Hz 级超低帧率连续语音 Tokenizer，彻底解决一小时以上 3~5 人圆桌辩论后半程常见的音色串台、语速失控与音质衰减。
- [ ] 跨语种同音色切换与细粒度副语言标准协议：实现同一克隆音色在中、英及方言（粤语、川话等）间自然切换，并统一笑声、叹息、清嗓、犹豫停顿等副语言（Paralinguistic）内联控制标签。
- [ ] 端侧 NPU / Apple Silicon 全离线私密每日简报：基于 MLX、llama.cpp 与 audio.cpp 在本地终端零云端依赖定时抓取论文、财报与个人笔记，编译每日专属通勤对谈播客。
- [ ] 对话播客拟真度与事实忠实度评测基准：围绕 TTSD-eval 等多维评测体系，建立针对话轮转换自然度、情绪感染力、重叠语音真实感及源文档防幻觉的自动化客观评估标准。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
