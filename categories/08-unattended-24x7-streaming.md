# 08. YouTube / B站 7×24 小时无人音乐电台自动化推流基建

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-audio-podcast-monetization/#cat=unattended-24x7-streaming) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦低成本云服务器（VPS）实现 YouTube Live 与 B站（Bilibili）7×24 小时不间断循环推流 Lo-Fi、助眠白噪音及电子音乐电台的全栈开源基建。涵盖 FFmpeg / KPlayer 极低算力无头推流引擎、Liquidsoap 与 AzuraCast 专业网络电台自动化编排套件、Owncast 自托管直播站点、MediaMTX / Restreamer 多平台稳定中继路由，以及容器化 Headless OBS 富视觉程序化合成方案。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **155,426** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、 赛道商业逻辑与算力经济学
以“Lofi Girl”及各类助眠白噪音、冥想环境音、复古合成器电台为代表的 **7×24 小时无人值守音乐直播**，已成为 YouTube Live 与 B站（Bilibili）极具长尾复利效应的内容形态。其商业本质是通过**极低边际运维成本**换取全天候算法推荐曝光，将公域直播流量持续转化为频道订阅、流媒体歌单引流、自有音乐版权分发与独立站周边变现。在基建架构层面，核心设计目标是在**单路推流服务器算力成本、视觉动态表现力与连续数月不掉线的稳定性（SLA）**之间取得最优平衡。

### 二、 三大开源推流技术栈选型矩阵
根据预算规模与画面交互复杂度，当前主流开源方案可分为三级架构：
1. **极低成本轻量无头推流栈（1~2 核 VPS，月成本 \$3~\$8）**：以原生 **FFmpeg** 守护脚本（如 `KuwiNet/Live`）或 **KPlayer (`bytelang/kplayer-go`)** 为核心。预先将循环背景动画离线压制为严格对齐目标平台规范（如 2 秒关键帧间隔 GOP、CBR 恒定码率、yuv420p）的 MP4 素材，配合编解码缓存或 `-preset superfast` 及 `drawtext` 热重载歌名文件，无需独立 GPU 即可全天候低负载运行；在 B站场景还可挂载 `bilive-kplayer` 开放弹幕自助点歌。
2. **专业电台级编排与多路联播栈（2~4 核 VPS）**：利用 **AzuraCast** 或 **LibreTime** 托管大型曲库，底层交由 **Liquidsoap** 执行分时段排期、Crossfade 平滑切歌、LUFS 响度统一与静音容灾回退；通过 `AzuraCast/radio-video-stream` 合成动态歌名画面后，推送至本地 **MediaMTX** 或 **Restreamer**，免二次转码同步分发至 YouTube、B站与自建 **Owncast** 独立电台站。
3. **容器化富视觉合成栈（带核显/独显主机）**：当画面需要复杂 HTML5 WebAudio 实时频谱、昼夜天气平滑过渡或丰富图层动效时，采用 **Docker 化 OBS（`jpetazzo/obs-docker` / `obs-headless`）** 结合 **NVENC/VAAPI** 硬件加速与 `obs-websocket` 脚本实施自动化控场。

### 三、 生产级高可用与平台合规要点
工程落地上，建议通过本地 MediaMTX/Restreamer 建立“上游切歌编排”与“下游 RTMP 推流连接”的缓冲隔离，避免曲目采样率或时间戳跳变导致平台直播间断流；同时须确保曲库具备完整商用直播授权（或自建免版税/AI 原创曲库），并保持适度动态视觉元素以规避平台对纯静态画面的限流判定。

## ⚡ 实操落地路线

1. 1. 版权曲库与合规视觉素材预处理：准备免版税或自有版权的无损/高码率音频库并统一采样率（如 44.1kHz/48kHz）与 LUFS 响度；将循环背景插画动画离线预编码为固定帧率（24/30fps）、2 秒 GOP（-g 48 或 -g 60）、CBR 恒定码率的 H.264 MP4 文件，从源头削减实时转码开销。
2. 2. 部署电台音频编排引擎（AutoDJ）：在 VPS 上部署 AzuraCast（内置 Liquidsoap + Icecast）或独立 Liquidsoap 脚本，配置日间/深夜分时段歌单权重、曲目间 Crossfade 淡入淡出过渡，以及通过 Webhook/本地文本实时输出当前播放曲目（Now Playing）元数据。
3. 3. 构建无头音画合成管线：轻量级方案采用 FFmpeg / KPlayer / ffplayout 拉取本地音频流、循环视频背景并动态叠加当前歌名字幕；富视觉方案则在带 GPU/核显容器中运行 Docker OBS，利用 Browser Source 渲染 HTML5 实时音频频谱并通过 obs-websocket 自动更新场景。
4. 4. 接入本地缓冲与多平台并发中继：将合成后的音视频流先推入本地 MediaMTX 或 Restreamer 实例建立协议缓冲层，再由中继器免二次重编码并发转推（Simulcast）至 YouTube Live、B站直播间及自建 Owncast 私域站点，实现上游切歌抖动与下游长连接的解耦。
5. 5. 配置进程自愈守护与弹幕互动增强：使用 systemd（Restart=always）或 Docker（restart: unless-stopped）配合断流看门狗脚本监控推流速率与帧率，异常掉线秒级重连；针对 B站/YouTube 聊天室可选接入弹幕监听机器人（如 bilive-kplayer）解锁观众弹幕点歌与互动反馈。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Source["1. 内容资产与互动输入"]
        AudioLib["免版税/自制音频曲库 (FLAC/MP3)"]
        VisualLoop["预编码循环动画/动态网页图层 (MP4/HTML5)"]
        Danmaku["观众弹幕点歌指令 (YouTube/B站 API)"]
    end
    subgraph Playout["2. 音频流编排与画面合成层"]
        AutoDJ["电台编排引擎 (Liquidsoap / AzuraCast)"]
        HeadlessEngine["低耗无头推流器 (FFmpeg / KPlayer / ffplayout)"]
        HeadlessOBS["富视觉容器合成 (Docker OBS + obs-websocket)"]
    end
    subgraph Relay["3. 本地缓冲与多路中继层"]
        LocalHub["协议缓冲与一推多网关 (MediaMTX / Restreamer)"]
    end
    subgraph Targets["4. 终端分发与私域矩阵"]
        YTB["YouTube Live 24/7 电台"]
        Bili["B站 7x24 无人音乐直播间"]
        SelfHost["自托管独立电台站 (Owncast / Icecast)"]
    end
    AudioLib --> AutoDJ
    AudioLib --> HeadlessEngine
    AutoDJ -->|"Icecast 音频流 + NowPlaying 元数据"| HeadlessEngine
    AutoDJ -->|"连续混音流与曲目信息"| HeadlessOBS
    VisualLoop --> HeadlessEngine
    VisualLoop --> HeadlessOBS
    Danmaku -->|"RPC 切歌 / 队列插播"| HeadlessEngine
    Danmaku -->|"WebSocket 场景与文本图层更新"| HeadlessOBS
    HeadlessEngine -->|"RTMP / SRT 恒定码率流"| LocalHub
    HeadlessOBS -->|"NVENC/VAAPI 硬件编码流"| LocalHub
    LocalHub --> YTB
    LocalHub --> Bili
    LocalHub --> SelfHost
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**FFmpeg**](https://github.com/FFmpeg/FFmpeg) | FFmpeg 低占用无人推流与虚拟频道编排 | `Tool` | 必看核心 | ⭐ 71.0k<br><sub>2026-12-29</sub> | 全球音视频编解码与流媒体处理基石，是低配无桌面 VPS 实现 7×24 小时无人值守 RTMP/RTMPS/SRT 推流的核心算力底座。<br><sub>💡 通过 -stream_loop -1 循环单张静态插画或短 MP4 动画，配合预编码 -c:v copy 或 -preset superfast、drawtext reload=1 动态歌…</sub> | `ffmpeg -re -stream_loop -1 -i loop.mp4 -i http://localhost:8000/radio…` |
| 2 | [**Owncast**](https://github.com/owncast/owncast) | 自托管直播服务与多平台推流中继 | `Platform` | 必看核心 | ⭐ 11.8k<br><sub>2026-12-26</sub> | 基于 Go 构建的开源自托管视频直播与实时聊天服务器，被广泛用于搭建脱离平台封号限制的独立 7×24 小时音乐电台官网。<br><sub>💡 单二进制或单容器极速部署，接收来自 FFmpeg、Liquidsoap 或 OBS 的标准 RTMP 推流，内置自适应码率 HLS 网页播放器、低占用即时聊天室以及 ActivityPub…</sub> | `docker run -d -v $(pwd)/data:/app/data -p 8080:8080 -p 1935:1935 ownc…` |
| 3 | [**obs-websocket**](https://github.com/obsproject/obs-websocket) | OBS Headless 容器化与程序化控制 | `SDK/Library` | 必看核心 | ⭐ 4.42k<br><sub>2026-12-15</sub> | OBS Studio 官方远程控制 WebSocket 协议与 API 接口，是实现容器化 OBS 7×24 小时无人化场景编排与自愈监控的核心控制总线。<br><sub>💡 OBS Studio 28+ 已原生内置 v5 协议；允许外部守护进程通过 Python（obsws-python）或 Node.js（obs-websocket-js）远程控制容器内的…</sub> | `在 OBS 设置中开启 WebSocket Server（默认端口 4455），使用 Python/JS 客户端连接 ws://local…` |
| 4 | [**AzuraCast**](https://github.com/AzuraCast/AzuraCast) | 网络电台编排与音频流引擎 | `Platform` | 必看核心 | ⭐ 4.16k<br><sub>2026-12-29</sub> | 自托管的一站式全功能开源网络电台管理套件，通过 Docker 将 Liquidsoap 编排引擎与 Icecast/Shoutcast 流分发服务深度整合。<br><sub>💡 开箱即用的 Web 可视化控制台，支持多电台实例隔离、曲库标签与定时播放列表编排、真人 DJ 直播无缝切入接管、实时 Now Playing API / Webhook 推送及详尽听众统计…</sub> | `mkdir -p /var/azuracast && cd /var/azuracast && curl -fsSL https://ra…` |
| 5 | [**Liquidsoap**](https://github.com/savonet/liquidsoap) | 网络电台编排与音频流引擎 | `Tool` | 必看核心 | ⭐ 1.78k<br><sub>2026-12-28</sub> | 专为网络电台与连续音视频流编排设计的静态类型函数式脚本语言（DSL），是全球主流开源自动化电台系统的底层 AutoDJ 核心引擎。<br><sub>💡 支持复杂的权重轮播排期、智能 Crossfade 曲目平滑过渡、EBU R128 / LUFS 响度自动归一化、静音检测与故障自动回退（Fallback），并原生集成 FFmpeg 绑定可…</sub> | `docker run --rm -v $(pwd)/radio.liq:/radio.liq savonet/liquidsoap:lat…` |
| 6 | [**KPlayer (kplayer-go)**](https://github.com/bytelang/kplayer-go) | FFmpeg 低占用无人推流与虚拟频道编排 | `Tool` | 必看核心 | ⭐ 775<br><sub>2024-06-26</sub> | 专为无图形界面（Headless）Linux 云服务器设计的轻量级 7×24 小时多资源无缝循环推流引擎，在中文与 B站无人直播社区广泛采用。<br><sub>💡 彻底解决单进程 FFmpeg 切换不同分辨率/帧率视频时的闪断痛点；内置编解码缓存机制大幅降低重复循环时的 CPU 算力消耗，支持音画分离混流、ASS/SRT 字幕叠加、多平台并发输出与…</sub> | `curl -fsSL get.kplayer.net \| bash && ./kplayer play start --daemon` |
| 7 | [**MediaMTX**](https://github.com/bluenviron/mediamtx) | 自托管直播服务与多平台推流中继 | `Tool` | 强烈推荐 | ⭐ 21.0k<br><sub>2026-12-29</sub> | 基于 Go 编写的超轻量零依赖实时流媒体路由器与多协议代理服务器（原 rtsp-simple-server）。<br><sub>💡 单可执行文件零依赖，内存占用仅数十 MB，全面打通 RTMP、SRT、WebRTC、LL-HLS、RTSP 与 Media-over-QUIC，支持 runOnInit / runOnRe…</sub> | `docker run --rm -it --network=host bluenviron/mediamtx:latest` |
| 8 | [**Restreamer**](https://github.com/datarhei/restreamer) | 自托管直播服务与多平台推流中继 | `Platform` | 强烈推荐 | ⭐ 5.26k<br><sub>2026-05-22</sub> | 带可视化 Web 面板的自托管流媒体服务器与多平台并发转推（Restreaming）中枢。<br><sub>💡 提供精致的现代化 Web 管理界面，可接收单路上游无人电台推流并在不消耗额外重编码算力的前提下，一键并发转推（Simulcast）至 YouTube Live、B站、Twitch 等多平台…</sub> | `docker run -d --restart=always --name restreamer -v $(pwd)/config:/co…` |
| 9 | [**ffplayout**](https://github.com/ffplayout/ffplayout) | FFmpeg 低占用无人推流与虚拟频道编排 | `Platform` | 强烈推荐 | ⭐ 621<br><sub>2026-12-28</sub> | 基于 Rust 与 FFmpeg 构建的 24/7 全天候广播电视级自动化连续播出系统（Playout Engine）。<br><sub>💡 集成了轻量级 Web 管理后台，支持目录随机循环模式与精确到秒的 JSON 每日节目单模式，具备台标水印叠加、音频响度处理、缺失时长垫片自动填充，并可直推 RTMP、HLS 或 SRT。</sub> | `提供单二进制包与 Docker 部署，启动 ffplayout 后通过浏览器访问默认 Web 控制台配置媒体目录与 RTMP 输出参数。` |
| 10 | [**Icecast Server**](https://github.com/xiph/Icecast-Server) | 网络电台编排与音频流引擎 | `Tool` | 强烈推荐 | ⭐ 568<br><sub>2026-12-15</sub> | 由 Xiph.Org 基金会维护的经典开源流媒体音频分发服务器，是构建解耦式无人网络电台的标准化音频总线。<br><sub>💡 原生支持 Opus、Vorbis、MP3、AAC 与 WebM 音频流挂载点（Mountpoints），内存与 CPU 开销极低，常在 24/7 推流架构中作为上游持续不断的音频源供 FF…</sub> | `apt-get install icecast2 或使用容器镜像部署并通过 /etc/icecast2/icecast.xml 配置挂载点…` |
| 11 | [**jpetazzo/obs-docker**](https://github.com/jpetazzo/obs-docker) | OBS Headless 容器化与程序化控制 | `GitHub Repo` | 强烈推荐 | ⭐ 98<br><sub>2021-05-07</sub> | 成熟的容器化 OBS Studio 云端部署参考架构，支持 GPU 硬件加速编码、网页浏览器源动态渲染与 WebSocket 远程控制。<br><sub>💡 完整支持在云端或无显示器主机容器中运行 OBS Studio 全部特效与 Browser Source（可渲染酷炫 HTML5 WebAudio 实时频谱、复古时钟与滚动歌单），支持透传…</sub> | `git clone https://github.com/jpetazzo/obs-docker.git 后根据宿主 GPU 环境配置 d…` |
| 12 | [**AzuraCast Radio Video Stream**](https://github.com/AzuraCast/radio-video-stream) | 网络电台编排与音频流引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 63<br><sub>2026-12-18</sub> | AzuraCast 官方出品的纯音频电台转 7×24 小时视频直播扩展配置方案（适配 AzuraCast v0.19.0+）。<br><sub>💡 无需修改或重新构建 AzuraCast 核心容器，直接在后台 Liquidsoap 高级配置区注入脚本，即可把循环 MP4 背景、TTF 字体动态歌名叠加与电台音频合成为 RTMP 流，直…</sub> | `将仓库中的 video.liq 脚本导入 AzuraCast 后台 Broadcasting -> Edit Liquidsoap Con…` |
| 13 | [**KuwiNet/Live**](https://github.com/KuwiNet/Live) | FFmpeg 低占用无人推流与虚拟频道编排 | `GitHub Repo` | 强烈推荐 | ⭐ 47<br><sub>2026-11-07</sub> | 面向 Linux 云主机的开箱即用 7×24 小时无人值守循环直播推流脚本与 systemd 托管方案。<br><sub>💡 采用“配置文件 + systemd 服务守护”工程化架构，内置静态 FFmpeg 自动部署、多目录音视频循环推流、RTMPS/SRT 协议适配与断流异常自动重连自愈机制，极适合新手在低价…</sub> | `git clone https://github.com/KuwiNet/Live.git && cd Live && bash live…` |
| 14 | [**bilive-kplayer**](https://github.com/Airmole/bilive-kplayer) | FFmpeg 低占用无人推流与虚拟频道编排 | `GitHub Repo` | 强烈推荐 | ⭐ 11<br><sub>2022-11-30</sub> | 基于 KPlayer 与 bilibili-api 打造的 B站（Bilibili）7×24 小时无人直播弹幕互动点歌与点播控制系统。<br><sub>💡 通过 Python 实时监听 B站直播间弹幕事件，联动 yt-dlp 在线拉取曲目/视频并通过 KPlayer RPC 接口动态加入播放队列、切歌与展示播放列表，将单向无人推流升级为高粘性…</sub> | `先启动配置好 RPC 的 KPlayer 守护进程，随后配置 config.toml 中的 B站直播间号与凭据并运行 python mai…` |
| 15 | [**ErsatzTV**](https://github.com/ErsatzTV/legacy) | FFmpeg 低占用无人推流与虚拟频道编排 | `Platform` | 前沿追踪 | ⭐ 3.08k<br><sub>2026-12-23</sub> | 专业级自托管 24/7 虚拟电视频道与连续音视频节目单编排引擎，适合构建多风格 MV 与环境音视觉电台频道。<br><sub>💡 维护了专为连续流稳定性打补丁的定制 FFmpeg 管线（ErsatzTV-ffmpeg），支持复杂合集轮播、时段规则、loudnorm 响度标准化、字幕台标烧录及 NVENC/QSV/VA…</sub> | `docker run -d --name ersatztv -p 8409:8409 -v ./config:/config -v /pa…` |
| 16 | [**obs-headless**](https://github.com/a-rose/obs-headless) | OBS Headless 容器化与程序化控制 | `GitHub Repo` | 前沿追踪 | ⭐ 153<br><sub>2024-11-24</sub> | 直接基于 OBS 核心库 libobs 构建的 C++ 纯无头（True Headless）Docker 容器化合成推流方案，通过 gRPC 暴露程序化控制能力。<br><sub>💡 剥离了传统 Qt 桌面图形界面开销，直接在 Docker 容器内驱动 libobs 底层渲染与混音管线，通过 gRPC 接口以编程方式动态增删音视频源、合成直播画面并推向 RTMP 目标。</sub> | `克隆仓库后使用内置 Dockerfile 构建包含 libobs 与 gRPC 控制服务端的无头容器镜像并通过 gRPC 客户端下发推流指…` |
| 17 | [**SRS (Simple Realtime Server)**](https://github.com/ossrs/srs) | 自托管直播服务与多平台推流中继 | `Platform` | 进阶扩展 | ⭐ 29.5k<br><sub>2026-12-28</sub> | 工业级 C++ 开源实时流媒体服务器生态，其中文社区支持度极高且配套云原生面板内置了 24/7 虚拟无人直播功能。<br><sub>💡 高性能低延迟架构，配套的 Oryx（srs-stack）轻量一体机原生提供“7×24 小时虚拟直播（本地视频文件循环转直播）”与“多平台一键转推（YouTube/B站/视频号）”图形化工作…</sub> | `docker run --rm -it -p 1935:1935 -p 1985:1985 -p 8080:8080 registry.c…` |
| 18 | [**LibreTime**](https://github.com/libretime/libretime) | 网络电台编排与音频流引擎 | `Platform` | 进阶扩展 | ⭐ 947<br><sub>2026-12-28</sub> | 社区驱动的开源广播电台自动化与日历化排期播出平台，底层同样采用 Liquidsoap 与 Icecast 架构。<br><sub>💡 源自经典开源广播系统 Airtime，擅长以精确时间轴与日历视图编排分时段主题节目（如日间专注 Lo-Fi、深夜助眠白噪音），支持播客 RSS 自动拉取排播与多角色权限协同。</sub> | `git clone https://github.com/libretime/libretime.git && cd libretime/…` |
| 19 | [**Awesome AzuraCast**](https://github.com/AzuraCast/awesome-azuracast) | 网络电台编排与音频流引擎 | `Awesome List` | 进阶扩展 | ⭐ 40<br><sub>2025-06-26</sub> | AzuraCast 官方维护的生态精选资源清单，汇总围绕 24/7 网络电台的前端播放器、元数据挂件与自动化集成工具。<br><sub>💡 收录了社区验证的自定义电台着陆页主题、OBS/StreamElements 曲目信息卡片挂件、Discord 实时听歌同步机器人以及 Liquidsoap 高级音频处理配置片段。</sub> | `直接在线查阅 README 索引并按分类集成对应的 API 插件或 Liquidsoap 脚本。` |
| 20 | [**ffmpeg-stream-radio**](https://github.com/TABmk/ffmpeg-stream-radio) | FFmpeg 低占用无人推流与虚拟频道编排 | `GitHub Repo` | 进阶扩展 | ⭐ 12<br><sub>2020-09-06</sub> | 轻量级 Lo-Fi Hip-Hop 风格 24/7 无限循环电台 Shell + FFmpeg 推流参考实现模板。<br><sub>💡 零复杂框架依赖，纯粹利用 Bash 与 FFmpeg 滤镜链将循环背景 GIF/MP4 与音频曲库无缝拼接推向 RTMP 服务器，代码极简透明，易于二次改造为自定义助眠电台脚本。</sub> | `git clone https://github.com/TABmk/ffmpeg-stream-radio.git 后编辑脚本中的 RT…` |
| 21 | [**Simple-Youtube-LoFi-radio-streamer-py**](https://github.com/nordost8/Simple-Youtube-LoFi-radio-streamer-py) | FFmpeg 低占用无人推流与虚拟频道编排 | `GitHub Repo` | 进阶扩展 | ⭐ 3<br><sub>2026-12-08</sub> | 专为 YouTube 24/7 Lo-Fi 音乐电台场景编写的 Python + FFmpeg + Docker 自动化循环推流工具箱。<br><sub>💡 支持直接循环推流预渲染好的视效素材，也可联动配套的 FFT 音频频谱可视化生成器为曲库自动渲染动效画面，并提供 Dockerfile 方便部署至远程云服务器。</sub> | `docker build -t lofi-streamer . && docker run -d --restart unless-sto…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI 生成式无版权音乐无限流编排：将本地轻量化音乐生成模型或批量预渲染 AI Lo-Fi/环境音曲库接入 Liquidsoap 动态队列，彻底消除商业直播的版权下架（DMCA/版权静音）风险。
- [ ] 下一代推流传输协议普及（SRT / Enhanced RTMP / WHIP）：YouTube 与主流云直播边缘节点加速支持 HEVC/AV1 Enhanced RTMP 与 WebRTC WHIP 接入，在同等画质下节省 40% 以上上行带宽成本。
- [ ] 平台反同质化审核与轻量级实时动态视觉：针对平台对纯静态/短循环画面的限流机制，基于轻量 GLSL Shader、FFmpeg 实时频谱滤镜（showcqt/showwaves）或无头 WebGL 渲染低开销昼夜天气变化场景成为标配。
- [ ] AI 虚拟电台 DJ 与弹幕智能交互闭环：结合直播间弹幕监听 API、LLM 与低延迟情感 TTS，在两首曲目 Crossfade 间隙自动播报观众点歌祝福、整点天气与陪伴式夜间电台口播。
- [ ] 单机多频道矩阵的极低功耗编排：利用预编码 TS/FLV 切片级拼接与编码缓存复用（如 KPlayer 缓存机制及 MediaMTX 零转码转发），在单台低配 VPS 上并发支撑 5~10 个垂直细分风格音乐电台。
- [ ] 边缘自托管与公域平台联播沉淀私域：通过 Restreamer 一流多推同时覆盖 YouTube、B站公域获客，并将忠实听众沉淀至 Owncast + ActivityPub 联邦宇宙独立电台社区。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
