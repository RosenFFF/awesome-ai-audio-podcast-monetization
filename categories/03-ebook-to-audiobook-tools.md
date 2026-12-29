# 03. 电子书 (EPUB/PDF/TXT) 一键转多角色有声书开源工厂

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/#cat=ebook-to-audiobook-tools) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦将 EPUB、PDF、TXT 等整本电子书自动清洗分章、利用 NLP/LLM 识别对话角色与情感归属、调度本地高拟真 TTS 与零样本声音克隆引擎分轨配音，并封装为带原生章节书签与封面的 M4B 标准有声书及自托管听读同步系统的全链路开源工厂生态。

**本专题统计**：收录 **18** 条精选资源 ｜ GitHub 累计 **37,492** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 一、技术范式跃迁：从机械朗读到多角色有声剧
传统电子书朗读受困于单调音色、章节丢失与排版噪音。随着 `Kokoro-82M`、`XTTSv2`、`Qwen3-TTS` 与本地 LLM 的成熟，开源社区已建成全自动**多角色有声书工厂**，可将整本 `EPUB`、`PDF`、`TXT` 自动分章、识别人物对白并合成为带章节书签与封面的 `.m4b` 有声书。

### 二、四阶核心生产流水线
1. **排版净化与分章**：借 `PDF Craft` 剔除页眉页脚与双栏干扰，提取 `EPUB` 目录树（TOC），按句群安全切片并支持断点续传。
2. **角色识别与选角**：用 `BookNLP` 共指消解或本地 `Ollama` 跨章追踪人物别名，判定台词说话人与情绪标签，生成全书一致的角色音色表。
3. **多引擎语音渲染**：轻量场景用 `audiblez`、`Abogen` 驱动 `Kokoro-82M` 极速合成；有声剧场景用 `ebook2audiobook`、`audiobook-creator`、`Castwright` 调度 `XTTSv2` 或 `Qwen3-TTS` 实现零样本声音克隆与千人千声。
4. **M4B 封装与听读分发**：由 `ffmpeg`、`m4b-tool` 与 `tone` 完成响度标准化、章节书签与元数据写入，推送至 `Audiobookshelf` 自托管媒体库，或经 `Storyteller` 对齐输出 `EPUB 3 Media Overlays` 同步高亮听读包。

### 三、场景选型建议
- **极速单人转 M4B**：首选极简工具 `audiblez` 或带同步字幕的 `Abogen`。
- **全格式多语种与克隆**：首选内置 50+ 引擎的 `ebook2audiobook` 或适配自托管的 `epub_to_audiobook`。
- **多角色有声剧工作站**：首选 `audiobook-creator`、离线桌面端 `Audiobard`、跨卷选角的 `Castwright` 或混音台 `Kakapo`。

## ⚡ 实操落地路线

1. 文档净化与结构化分章：针对扫描或复杂双栏 PDF 先用 PDF Craft 转换为洁净 EPUB，剔除页眉页脚、页码与注脚噪音，校验 TOC 目录树确保章节边界准确。
2. 剧本解析与多角色台词归属：在 audiobook-creator、Audiobard 或 Castwright 中调用本地 Ollama 大模型或 BookNLP，跨章节聚类人物全名与昵称，拆分旁白与引号对话并标注情绪语气。
3. 角色选角与声音克隆定妆：为旁白及各主要人物绑定专属 TTS 音色（如 Kokoro-82M 多声线混合），或基于 6~15 秒干净干声样本通过 XTTSv2 / Qwen3-TTS 完成零样本声音克隆并试听首章定妆。
4. 断点续传批量合成与声学质检：按自然句群并发渲染音频片段，启用增量缓存支持中断恢复，并通过轻量 ASR 自动门控重绘吞字、幻觉复读或爆音异常片段。
5. M4B 母带封装与章节书签注入：调用 ffmpeg、m4b-tool 与 tone 对齐商业有声书响度标准（如 ACX 规范），插入句间自然呼吸停顿，合并音轨并嵌入章节时间戳、高清封面与书籍简介生成单一 .m4b 文件。
6. 自托管流媒体入库与听读同步：将成品 .m4b 推送至 Audiobookshelf 自动刮削元数据实现多端续播，或导入 Storyteller 与原版 EPUB 进行词句强制对齐，生成支持逐句高亮伴读的 EPUB 3 Media Overlays。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["输入源文档 (EPUB / PDF / TXT / MOBI)"] --> B["前置排版净化与章节树提取 (PDF Craft / Calibre / TOC 解析)"]
    B --> C{"有声书生产模式分流"}
    C -->|"单讲述人极速量产"| D["轻量高自然度 TTS 渲染 (audiblez / Abogen / epub_to_audiobook)"]
    C -->|"多角色全阵容有声剧"| E["人物共指消解与台词情感归属 (BookNLP / Ollama LLM 剧本解析)"]
    E --> F["角色选角与多音色克隆渲染 (ebook2audiobook / audiobook-creator / Castwright)"]
    D --> G["响度母带化与 M4B 章节书签封装 (ffmpeg / m4b-tool / tone)"]
    F --> G
    G --> H["自托管流媒体服务器多端分发 (Audiobookshelf)"]
    G --> I["音文强制对齐与同步高亮伴读 (Storyteller / EPUB 3 Media Overlays)" ]
```

## 📚 精选索引表（共 18 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Audiobookshelf**](https://github.com/audiobookshelf/audiobookshelf) | 自托管有声书流媒体服务器与听读同步终端 | `Platform` | 必看核心 | ⭐ 15.5k<br><sub>2026-12-28</sub> | 全球最受欢迎的开源自托管有声书与电子书流媒体服务器，支持 M4B 章节导航、元数据自动刮削与全平台进度同步，是开源有声书工厂的终极交付中心。<br><sub>💡 原生解析 M4B 内嵌章节书签、封面与多演播者元数据，内置 Audible/Google Books 等多源元数据自动刮削；提供 Web 端与开源原生 iOS/Android 客户端，支持…</sub> | `docker run -d -p 13378:80 -v /path/to/audiobooks:/audiobooks -v /path…` |
| 2 | [**epub_to_audiobook**](https://github.com/p0n1/epub_to_audiobook) | 一键全能与极速电子书转 M4B 工厂 | `GitHub Repo` | 必看核心 | ⭐ 2.10k<br><sub>2026-12-23</sub> | 专为自托管有声书生态打造的 EPUB/PDF 转有声书流水线工具，支持 CLI 与 WebUI 双模式，可将电子书按章导出为 MP3 或单文件带书签 M4B。<br><sub>💡 同时兼容本地离线引擎（Piper、Kokoro）与云端高音质 API（OpenAI、Azure、Edge TTS）；内置智能长句切分与 .eta_manifest.json 断点续传机制；…</sub> | `git clone https://github.com/p0n1/epub_to_audiobook.git && python3 ma…` |
| 3 | [**m4b-tool**](https://github.com/sandreas/m4b-tool) | M4B 章节合并、母带封装与时间轴对齐 | `Tool` | 必看核心 | ⭐ 1.59k<br><sub>2026-04-18</sub> | 开源有声书音轨合并、按章切分与 M4B 章节书签封装领域的行业标准命令行工具，被众多自动化有声书流水线用作底层打包器。<br><sub>💡 构建于 ffmpeg 与 mp4v2 之上的成熟有声书打包瑞士军刀；支持将多章节 MP3/WAV/FLAC 目录并发转码并无损合并为单一 .m4b 容器，自动生成章节书签、静音检测分章及嵌…</sub> | `docker run -it --rm -u $(id -u):$(id -g) -v "$(pwd)":/mnt sandreas/m4…` |
| 4 | [**audiobook-creator**](https://github.com/prakharsr/audiobook-creator) | 多角色对话识别与全阵容有声剧工作站 | `GitHub Repo` | 必看核心 | ⭐ 569<br><sub>2026-12-18</sub> | 基于 LLM 智能角色归属与情绪标注的开源多角色有声书生成管线，可将普通小说自动转化为旁白与多人物分轨演播的完整 M4B 有声书。<br><sub>💡 采用多步 LLM 解析管线替代传统规则脚本，实现高精度人物识别、引号台词说话人归属与情感标签注入；支持 Kokoro、Orpheus TTS、Qwen3-TTS 等前沿开源语音引擎，配备…</sub> | `git clone https://github.com/prakharsr/audiobook-creator.git && docke…` |
| 5 | [**Abogen**](https://github.com/denizsafak/abogen) | 一键全能与极速电子书转 M4B 工厂 | `Tool` | 强烈推荐 | ⭐ 6.37k<br><sub>2026-12-28</sub> | 本地优先的桌面与 Web 电子书转有声书及同步字幕生成器，支持将 EPUB、PDF、TXT 与 Markdown 一键转化为带章节 M4B 及精准时间轴字幕。<br><sub>💡 基于 Kokoro-82M 纯离线运行并支持多音色权重混合调配；除导出内嵌章节的 M4B 外，还能同步生成词级/句级 SRT、ASS 字幕与 EPUB 3 Media Overlays；提…</sub> | `pip install abogen && abogen (桌面 GUI，或通过 Docker 部署 abogen-web 对接 Cali…` |
| 6 | [**BookNLP**](https://github.com/booknlp/booknlp) | 前置排版清洗、角色 NLP 与高速 TTS 基座 | `SDK/Library` | 强烈推荐 | ⭐ 961<br><sub>2024-07-31</sub> | 长篇书籍自然语言处理领域的经典开源基石库，无需高昂大模型 Token 成本即可完成整本书的人物实体聚类与对话说话人归属判定。<br><sub>💡 专为数万至数十万字长篇小说设计的 NLP 管线；提供精准的人物命名实体识别、跨章人物角色共指消解（合并全名、姓氏与绰号）以及引号对话说话人归属识别（Quotation Speaker At…</sub> | `pip install booknlp && python -m spacy download en_core_web_sm` |
| 7 | [**epub2tts**](https://github.com/aedocw/epub2tts) | 一键全能与极速电子书转 M4B 工厂 | `GitHub Repo` | 强烈推荐 | ⭐ 961<br><sub>2026-12-27</sub> | 成熟稳健的 Python 命令行电子书转 M4B 工具，提供“先导出审校章节文本、再批量合成封装”的可控两阶段工作流。<br><sub>💡 支持先将 EPUB 导出为可人工审校的纯文本章节草稿再执行语音渲染，彻底规避目录与致谢页误读；支持 Coqui XTTS 声音克隆、Edge TTS 与 OpenAI 后端，自动封装封面与…</sub> | `pip install epub2tts && epub2tts mybook.epub --engine xtts` |
| 8 | [**tone**](https://github.com/sandreas/tone) | M4B 章节合并、母带封装与时间轴对齐 | `Tool` | 强烈推荐 | ⭐ 523<br><sub>2025-02-13</sub> | 零外部依赖的现代化跨平台有声书元数据与章节书签编辑器，无需二次转码即可毫秒级批量注入或修正 M4B 章节结构与系列标签。<br><sub>💡 由 m4b-tool 作者使用 C# 重构的新一代跨平台单二进制工具，无任何外部运行时依赖；无需重编码即可极速读写 M4B/MP3/FLAC 章节列表、封面、系列排序标签，并支持与 jq…</sub> | `tone tag --auto-import=chapters --auto-import=cover audiobook.m4b (或执…` |
| 9 | [**VoxNovel**](https://github.com/DrewThomasson/VoxNovel) | 多角色对话识别与全阵容有声剧工作站 | `GitHub Repo` | 强烈推荐 | ⭐ 380<br><sub>2025-06-08</sub> | 开源多角色有声小说自动化生成领域的先驱项目，通过 NLP 角色识别为书中每位对话人物分配独立声优模型并合成章节化 M4B。<br><sub>💡 开创性地将 BookNLP/LLM 说话人识别与 XTTSv2、StyleTTS2、RVC 本地声音克隆相结合；自动提取全书出场角色列表，允许用户为不同性别与角色指定专属声优模型并编译为…</sub> | `git clone https://github.com/DrewThomasson/VoxNovel.git && python gui…` |
| 10 | [**Audiobard**](https://github.com/oscarbol09/audiobard) | 多角色对话识别与全阵容有声剧工作站 | `Tool` | 强烈推荐 | ⭐ 4<br><sub>2026-12-14</sub> | 本地优先的跨平台桌面端与 CLI 多角色有声书生成器，可纯离线借助 Ollama 与 Piper 将 EPUB/TXT 转化为多角色一致配音的 M4B 有声书。<br><sub>💡 采用 Tauri + Vue 构建轻量跨平台桌面 GUI 与 CLI；支持 100% 纯离线组合（本地 Ollama 跨章提取角色别名、性别/年龄线索与台词归属 + 本地 Piper TT…</sub> | `从 GitHub Releases 下载跨平台安装包，或克隆仓库执行 npm install && npm run tauri dev` |
| 11 | [**Storyteller**](https://gitlab.com/storyteller-platform/storyteller) | 自托管有声书流媒体服务器与听读同步终端 | `Platform` | 强烈推荐 | —<br><sub>2023-2026 / GitLab活…</sub> | 开源自托管的电子书与有声书自动强制对齐平台，可将合成好的 M4B 有声书与原版 EPUB 合成为支持逐句高亮伴读的沉浸式有声电子书。<br><sub>💡 被誉为“开源自托管版 Amazon WhisperSync”；通过 Whisper 语音识别与强制对齐算法自动将独立 EPUB 电子书与 M4B/MP3 有声书逐句匹配，输出符合开放标准的…</sub> | `docker compose up -d (使用官方 registry.gitlab.com/storyteller-platform/s…` |
| 12 | [**Alexandria Audiobook**](https://github.com/Finrandojin/alexandria-audiobook) | 多角色对话识别与全阵容有声剧工作站 | `Platform` | 前沿追踪 | ⭐ 1.16k<br><sub>2026-08-02</sub> | 戏剧级 AI 多角色有声书制作平台，具备自动化 LLM 剧本批注、副语言情绪表达、定制角色音色训练与 Web 可视化精修编辑器。<br><sub>💡 围绕 Qwen3-TTS 深度构建；LLM 自动完成剧本化批注（剥离引导词、拆分旁白与对白、识别叹息/喘息等副语言特征），支持声音克隆、自定义角色 LoRA 微调及浏览器端逐句重绘工作台，…</sub> | `git clone https://github.com/Finrandojin/alexandria-audiobook.git &&…` |
| 13 | [**tts-audiobook-tool**](https://github.com/zeropointnine/tts-audiobook-tool) | 多角色对话识别与全阵容有声剧工作站 | `Tool` | 前沿追踪 | ⭐ 265<br><sub>2026-12-29</sub> | 追求极致音质与零错漏率的多引擎有声书合成工具，集成 LLM 角色台词归属、自动语音质检重绘、48kHz 超分与同步伴读 Web 应用。<br><sub>💡 广泛适配 Qwen3-TTS、Chatterbox、Zonos、Breeze TTS、Kokoro 等新一代开源模型；内置 LLM 多角色台词归属、ASR 自动错漏检测重生成与 48kHz…</sub> | `git clone https://github.com/zeropointnine/tts-audiobook-tool.git &&…` |
| 14 | [**Kakapo**](https://github.com/xiaozealer/kakapo) | 多角色对话识别与全阵容有声剧工作站 | `Platform` | 前沿追踪 | ⭐ 82<br><sub>2026-12-29</sub> | 面向 Apple Silicon 与本地 GPU 的开源 AI 有声剧多轨工作站，打通 EPUB 角色拆章、多语音模型配音及 BGM/音效时间轴混音全流程。<br><sub>💡 专为 Apple Silicon (MLX) 与本地 GPU 多模型编排深度优化；支持导入 EPUB 按说话人拆章，调用 IndexTTS 2、VoxCPM2 等多款本地语音模型，并在统一…</sub> | `git clone https://github.com/xiaozealer/kakapo.git (支持 macOS Apple Si…` |
| 15 | [**Castwright**](https://github.com/dudarenok-maker/Castwright) | 多角色对话识别与全阵容有声剧工作站 | `Platform` | 前沿追踪 | ⭐ 41<br><sub>2026-12-29</sub> | 定位为“虚拟演播室导演”的本地多角色有声书生成平台，主打跨卷系列角色音色一致性、逐句情绪演绎、声学自动质检与原生 M4B 导出。<br><sub>💡 支持跨多卷系列书籍保持同一角色音色严格一致；结合 LLM 进行角色声音设计（Voice Design）与逐句情感控制，内置自动化声学质量门控（Acoustic Gating），支持 Kok…</sub> | `git clone https://github.com/dudarenok-maker/Castwright.git (亦支持通过 Pi…` |
| 16 | [**PDF Craft**](https://github.com/oomol-lab/pdf-craft) | 前置排版清洗、角色 NLP 与高速 TTS 基座 | `SDK/Library` | 进阶扩展 | ⭐ 6.96k<br><sub>2026-12-28</sub> | 专为书籍文档设计的开源本地 PDF 转结构化 EPUB/Markdown 净化引擎，是把复杂/扫描版 PDF 送入有声书合成工厂前的最佳前置清洗器。<br><sub>💡 基于本地视觉与版面分析模型精准识别扫描版与复杂排版 PDF；自动剥离页眉、页脚、页码、双栏断裂、脚注与公式图表干扰，重构为章节层级清晰的纯净 EPUB 或 Markdown，彻底解决 PD…</sub> | `pip install pdf-craft` |
| 17 | [**epub2speech**](https://github.com/oomol-lab/epub2speech) | 一键全能与极速电子书转 M4B 工厂 | `GitHub Repo` | 进阶扩展 | ⭐ 8<br><sub>2026-03-26</sub> | 面向高质量中英文电子书转制的 EPUB 结构化解析与 M4B 有声书合成工具，擅长剔除排版噪音并保留精准章节导航。<br><sub>💡 精准解析 EPUB 内部 DOM 与章节边界，自动过滤页码、目录与排版伪影；针对中英文朗读场景深度集成 Qwen、Doubao、Azure 等多类 TTS 服务，输出具备原生章节跳转能力的…</sub> | `pip install epub2speech (或通过 OOMOL Studio 可视化工作流节点直接调用)` |
| 18 | [**Audiobooker**](https://github.com/mcp-tool-shop-org/audiobooker) | 多角色对话识别与全阵容有声剧工作站 | `Tool` | 进阶扩展 | ⭐ 3<br><sub>2026-12-16</sub> | 符合 ACX 商业有声书母带标准的开源多角色有声书编译工具，支持多格式输入、增量话语缓存与一键 npx/Docker 执行。<br><sub>💡 支持 EPUB、PDF、DOCX、TXT 多文档输入，自动识别对白并支持渲染前人工审校选角；内置 utterance_cache 话语级增量缓存避免重复合成；母带直接按 Audible A…</sub> | `npx @mcptoolshop/audiobooker convert book.epub --format m4b (亦支持 Dock…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 超长上下文端到端多角色语音大模型：从“LLM 拆剧本 + 单句 TTS 拼接”两阶段管线，演进为原生理解整章剧情对手戏张力、呼吸停顿与情绪递进的多说话人端到端生成架构。
- [ ] 跨卷长篇系列角色声纹持久化标准：建立开放的角色声纹选角资产协议（Voice Casting Profile），解决百万字连载小说跨卷、跨引擎重渲染时的音色漂移问题。
- [ ] 副语言表演与自动化环境音/BGM 混音编排：普及叹息、轻笑、耳语等副语言（Paralinguistic）精细控制，并由 Agent 根据场景描写在时间轴自动铺设音效（SFX）与动态配乐。
- [ ] 端侧 NPU 与 Apple Silicon MLX 极速离线量产：依托 Kokoro-82M 等轻量高自然度模型在 ONNX、MLX 与端侧 NPU 的量化加速，实现十万字书籍在轻薄本或 NAS 上分钟级纯离线转制。
- [ ] 无人值守声学质量门控（Acoustic Gating）闭环：在合成流水线内标配轻量 ASR 回听校验与音频伪影检测，自动拦截并重生成吞字、幻觉复读与尾音截断片段。
- [ ] M4B 封装与 EPUB 3 Media Overlays 零损双出：在 TTS 合成阶段直接旁路导出毫秒级词句时间戳，无需二次 Whisper 语音对齐即可同步生成 M4B 有声书与逐词高亮电子书。
- [ ] 复杂技术书与非虚构文档的口播化改写层：针对含代码块、公式与图表的 PDF/EPUB，在合成前引入多模态语义转译层，将视觉排版符号转化为自然流畅的播客式讲解文本。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
