# 🤖 最新大模型 API 清单

实时对比 22 家厂商、71 款主流大模型的 API 定价、上下文窗口、多模态能力与综合评分；另收录 91 款音视频模型、82 款开源模型与 20 款越狱衍生模型。

本仓库包含四份数据清单：
- **[`index.html`](./index.html)** — 文本大模型（对话/推理/代码）：22 家厂商，71 款模型
- **[`media.html`](./media.html)** — 音视频大模型（视频/图像/TTS/ASR/音乐）：20 家厂商，91 款模型
- **[`open-source.html`](./open-source.html)** — 主流开源大模型（开放权重/可私有化部署）：34 家组织，82 款模型
- **[`jailbreak.html`](./jailbreak.html)** — 越狱模型（无审查衍生模型 / Abliterated / Heretic）：20 款最强 / 最推荐，逐条列出参考开源基座模型

🔗 **在线访问**：https://labanl.github.io/llm-catalog/

## 📋 包含字段

### 文本模型 (index.html)

| 字段 | 说明 |
|------|------|
| 模型厂商 | OpenAI / Anthropic / Google / Amazon / Meta / Mistral / DeepSeek / 豆包 / 通义千问 / 智谱AI / MiniMax / 商汤 SenseNova / 月之暗面 / 小米 / 腾讯混元 / xAI / 美团 / 讯飞星火 / 百度文心 / 阶跃星辰 / Agnes AI / Thinking Machines |
| 模型名称 | 含版本号 |
| 模型参数量 | 已公开的标注 |
| 最大输入 | 上下文窗口长度 |
| 最大输出 | 单次输出 token 上限 |
| 输入价格 | 每百万 token |
| 缓存命中价格 | Prompt Cache 折扣价 |
| 输出价格 | 每百万 token |
| 多模态 | 支持的输入类型（文本/图片/音频/视频） |
| 评分 | Artificial Analysis Intelligence Index v5.0.2（2026-11-24 发布、11/28 快照、12/15 复核，全表统一口径，取各模型最高推理强度档） |
| 官网地址 | 各厂商官方定价页面 |

### 音视频模型 (media.html)

| 字段 | 说明 |
|------|------|
| 模型厂商 | OpenAI / Google / Meta / xAI / ElevenLabs / Microsoft AI / HeyGen / Agnes AI / 豆包 / 通义千问 / 智谱AI / MiniMax / 商汤 SenseNova / 阶跃星辰 / 腾讯混元 / 美团 / 快手可灵 / 讯飞星火 / Black Forest Labs / Fish Audio |
| 模型名称 | 含版本号 |
| 类型 | 🎥 视频 / 🖼️ 图像 / 🔊 TTS/ASR / 🎵 音乐 |
| 关键能力 | 模型特性描述 |
| 输入规格 | 支持的输入模态与限制 |
| 输出规格 | 分辨率、时长、采样率等 |
| 价格 | 按官方原币种 / 美元计费（视频多按秒、图片按张、音频按时长） |
| 官网地址 | 各厂商官方 API 文档 |

### 开源模型 (open-source.html)

| 字段 | 说明 |
|------|------|
| 组织 / 厂商 | Amazon / Meta / OpenAI / Google / Mistral / DeepSeek / 阿里通义 / 智谱 / 月之暗面 / MiniMax / 腾讯混元 / 百度文心 / 小米 / 阶跃星辰 / 美团 / 商汤 / 讯飞星火 / 面壁 / 上海 AI Lab / 微软 / NVIDIA / Thinking Machines / IBM / Agnes AI / Fish Audio / xAI 等 |
| 模型 | 含版本与规模标识 |
| 类别 | 💬 文本/推理 · 🌟 全模态 · 👁️ 视觉语言 · 🎥 视频生成 · 🖼️ 图像/3D 生成 · 💻 代码/Agent |
| 参数量 | 总参数 / MoE 激活参数 |
| 上下文 | 原生上下文长度（含可扩展） |
| 开源协议 | Apache 2.0 / MIT（宽松）· 可商用附条款 · 非商用或营收门槛 |
| 部署门槛 | 常见推理精度下的显存估算（单卡 16GB ~ 多机集群） |
| 特点 | 模型定位与代表能力 |
| 仓库 | Hugging Face / GitHub 链接 |

### 越狱模型 (jailbreak.html)

| 字段 | 说明 |
|------|------|
| 越狱模型 / 作者 | Uncensored / Abliterated / Heretic / Derestricted 社区衍生版本与制作团队（OpenUncensored / dealignai / huihui-ai / coder3101 / ArliAI / HauhauCS / Nous Research / dphn 等） |
| 参考开源模型（基座） | 改造所基于的开放权重基座模型，附 Hugging Face 链接 |
| 越狱方式 | Abliteration（权重消融）· Heretic（自动消融）· 无拒绝微调 · 中性对齐 |
| 参数量 | 总参数 / 激活参数（MoE）或 Dense |
| 上下文 | 基座原生上下文（含可扩展 / API 限制说明） |
| 部署门槛 / 获取 | 常见量化（Q4 / FP8 / MXFP4）显存估算，或托管 API 最低价 |
| 评分（来源） | OpenUncensored Score 或 UGI Leaderboard（两套口径及不同测试日期不可直接横比，暂无分数以「—」表示） |
| 开源协议 | 继承基座协议（MIT / Apache 2.0 / Kimi / Amazon / Llama 等，附加条款以官方为准） |
| 特点 / 推荐理由 | 代表成绩、适用场景与取舍 |
| 来源 | Hugging Face 权重 / 官方博客 / 托管 API 链接 |

## ✨ 功能特性

- 🔍 实时搜索：按模型名或厂商筛选（越狱页支持模型 / 作者 / 参考基座 / 方式）
- 🏷️ 快捷筛选：全部 / 国产 / 海外 / 极致低价 / 旗舰
- ↕️ 列排序：点击表头按价格、评分、上下文等排序
- 💡 价格高亮：绿色=低价、橙色=中等、红色=高价
- 🔓 越狱模型页：20 款无审查衍生模型，支持按单卡可跑 / 旗舰 / 消融 & Heretic / 微调 & 对齐 / 可 API / Apache-MIT 筛选，并列明参考开源基座
- 📱 响应式布局：移动端可横向滚动

## 📊 数据来源

- 定价数据：各厂商官方定价页面
- 评分数据：[Artificial Analysis](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index) Intelligence Index **v5.0.2**（2026-11-24 发布、11/28 快照、12/15 复核，全表统一口径，取各模型最高推理强度档 max / xhigh / high；v5 与此前 v4.3.2 分数不可直接比较）
- 多模态能力：各厂商官方文档
- 开源模型：各组织官方模型卡与仓库 README（协议与参数以官方为准）
- 越狱模型：OpenUncensored 榜单（12/15 更新）、UGI Leaderboard（12/12 更新）、DarkGPT 指数、Hugging Face 模型卡与官方仓库（核查截至 2026-12-15）

## 🗓️ 更新记录

- **2026-12-15**（本轮核查窗口 12/03–12/15）：
  - **新增越狱模型页面 [`jailbreak.html`](./jailbreak.html)**：收录 20 款最强 / 最推荐的无审查衍生模型（OpenUncensored 综合榜 Top 10 + UGI 高分开源构建 + 社区热度与本地部署推荐），每款列出参考开源基座模型、越狱方式、参数量、上下文、显存 / API、评分来源与协议；四个页面顶部导航互通
  - 页面样式：四个子页面内容区取消 1560px / 1500px 的 max-width 限制，统一 `width: 100%` 撑满视口并保留左右 24px 间距，修正 media.html 内容宽度与其余三页不一致的问题
  - 文本页（69 → 71 款，22 家不变）：
    - DeepSeek：**V4.1 Flash 更新至 1214 版本**（12/14，`deepseek-flash` 自动指向新模型，API 价格不变，仍为高峰 ¥2 / ¥0.04 / ¥8、空闲半价；NVIDIA + 昇腾 950DT 联合训练；Terminal-Bench 4.1 **61.1**（1017 为 39.2）、Terminal-Bench Science 0.1 46.5、SWE-sweep 13.1、OSWorld V2.1 83.3、THU-ResearchMath 65.7；并行工具调用显著缩短端到端任务耗时，强化 Computer Use（DeepSeek Harness / Codex / Claude Code / OpenCode）；MIT 权重同步上线 HF / ModelScope，HF 参数计数约 763B / 约 510GB；AA v5.0.2 暂未收录 1214，表中评分留空）
    - OpenAI：新增 **GPT-6.3 Astra**（12/11，`gpt-6.3-astra`，1.05M 上下文 / 128K 输出；价格与 GPT-6.2 Astra 持平 **$8 / $0.40 / $40**，单次输入超 272K 为 $16 / $0.80 / $60；新增音频 / 视频直接理解（Responses / Agents API）与 Persistent 模式（可连续运行 24 小时以上）；AA v5.0.2 **64** 全球第 2、Persistent 模式 63；GPT-6.2 Astra 保留；GPT-5 / o3 同日从 API 下线，表中本无收录）
    - MiniMax：新增 **MiniMax M4**（12/3，`MiniMax-M4`，2.74T MoE / 66B 激活，MSA2 稀疏注意力 + MFlashKV，1M 上下文 / 256K 输出，文本 / 图像 / 视频输入；国内 **¥5 / ¥0.3 / ¥20**、国际 **$0.80 / $0.05 / $3.10**；AA v5.0.2 **47**；另有 M4-Highspeed 约 2–3 倍输出速度；权重承诺完成安全评测后数周内开源，截至 12/15 未发布）
    - Meta：**Muse Ember → Muse Ember 1.1**（12/8 发布，`muse-ember-1.1`，1M / 512K，文本 / 图像 / 音频 / 视频输入；价格降 30% 至 **$0.07 / $0.002 / $0.35**，取消 200K 以上长上下文加价；12/15 前免费、12/16 起按标准价；AA v5.0.2 **41**）
    - 评分更新：**GLM-5.4 42**（12/3 AA Max，High 36 / Low 31，表中由留空补为 42）；**Hy4 Flash 24**（12/3 AA）；其余已有条目分数不变
  - 音视频页（78 → 91 款，18 → 20 家）：
    - Google：新增 **Gemini 4 Live** / **Gemini 4 Live Translate**（12/2，首音延迟 0.39s、主动视频、自定义声音复刻，128K 上下文；Live 音频输入 $0.005/分钟、输出 $0.018/分钟；Translate 70+ 语种 / 4,900+ 语对，约 $0.0368/分钟；开发者预览，暂未上 Vertex AI）、**Nano Banana 3**（12/8，原生 1K/2K、可放大至 4K/8K，原生透明通道 / 图层拆分 / 可编辑 SVG / 蒙版区域编辑，价格与 2.1 相同 $0.0336–$0.3402/张，批处理 5 折）、**Gemini Transcribe 1 / Transcribe Live 1**（12/10，批处理最长 8 小时 / 93 语种 / 8 说话人（≤15 分钟）/ 1,000 词表，约 $0.19/小时；实时版 88 语种 / 8kHz 电话约 $0.38/小时；AA WER 2.2% / 2.6%）
    - 通义千问：新增 **HappyWan**（12/7 US、12/8 北京，All-in-One 全能参考视频，单次 2–45 秒、原生音频 30+ 语种、最多 70 个参考输入（50 图 + 10 视频 + 10 音频）；480P / 720P / 1080P 输入输出同价 **¥0.3 / ¥0.6 / ¥1.2 每秒**；优速版 happywan-prime 480P ¥0.27 + ¥0.45/秒、720P ¥0.54 + ¥0.90/秒、1080P ¥1.08 + ¥1.80/秒；45 秒 1080P 约 ¥54）
    - Microsoft AI：新增 **MAI-Transcribe-2.5**（12/3 公开预览，65 语种、10,000 偏置关键词、1 小时音频 <6 秒、内置说话人分离 / 时间戳，**$0.10/小时** 促销至 12/31；FLEURS WER 4.5% / AA-WER 1.95%；Azure Speech Foundry / OpenRouter / Vercel）
    - 新增厂商 **Black Forest Labs**：**FLUX 3.1 Image**（12/3，1MP 约 3 秒，蒙版编辑 / 多参考一致 / 最高 16MP（4K）；Fast $0.015 / Quality $0.030 每张起，12/3–17 限时 5 折、12/17–31 7.5 折）与 **FLUX 3.1 Video**（12/9 GA，5–20s、720p–4K 24fps、同步音频常开、1–8 个图像 / 视频 / 音频混合参考、支持参考编辑；Quality 文/图生视频 $0.12–$0.41/秒，参考/编辑 $0.13–$0.44/秒，Fast 各档低 $0.02，12/9–23 限时 5 折、至 1/6 7.5 折；无公开权重）
    - 新增厂商 **Fish Audio**：**S3 Pro**（12/2 TTS，68 语种，$15/百万 UTF-8 字节）、**Transcribe 2 Pro**（12/2 ASR，39 语种，$0.16/小时，12/31 前促销 $0.06）、**Transcribe Stream 2**（12/2 流式 ASR，$0.26/会话小时，促销 $0.12）、**Realtime1-Mini**（12/14 开源全双工语音 Agent，35B-A3B Thinker + ATD，AA S2S Index 84.9 第 5；托管 API $1.20/小时）
  - 开源页（78 → 82 款，33 → 34 家）：
    - **Qwen4-35B-A3B**（12/4，首个开放权重 Qwen4，Apache 2.0；35B MoE / 3.8B 激活 + 20.5B PLE（约 56B 总参），混合 Gated DeltaNet + QSA 稀疏注意力，1M 上下文，文本 / 图像 / 视频，BF16 / FP8 / OMLX / GGUF，Day-0 生态，AA v5.0.2 **25**（xhigh）；Qwen Cloud API 即将上线，暂未公布价格）
    - **DeepSeek-V4.1-Flash-1214** 同步更新为最新 MIT 权重（HF 约 763B / 510GB，Terminal-Bench 4.1 61.1，并行工具调用与 Computer Use）
    - 面壁智能：**MiniCPM5-15B-A2.5B**（12/3，15B MoE / 2.5B 激活，160 路由专家，524K 上下文，Apache 2.0；BF16 约 30GB / Q4_K_M 约 9GB，手机可跑；AA v5.0.2 **11**，CMO 2026 官方金牌 123/126）
    - Ai2 / Allen AI：**Molmo 3 4B / 8B**（12/3，Apache 2.0 权重 + 训练数据 + 代码，3D 感知 / 深度与法线 / 分割 / 空间与具身推理；4B ≥16GB / 8B ≥24GB GPU；3D MVP-Eval 66.6，大幅领先 GPT-6 Astra 12.3；部分训练数据限学术 / 非商用研究）
    - 新增组织 **Fish Audio**：**Realtime1-Mini (Thinker + ATD)**（12/14，Thinker 35B MoE / 3B 激活 + ATD 流式轮次检测，262K 上下文，Fish Audio Community License v1.1：年营收 ≥ $50 万商用需授权、Hosted Service 一律需另签；BF16 约 70GB，vLLM-Omni / SGLang Day-0）
  - 已核查但**暂不收录**：OpenAI **GPT-6.2 Cyber**（12/2，仅符合条件客户，网络安全专用）、Anthropic **Claude Sonnet 5.6 / Opus 5.6**（截至 12/14 仍未发布，官方确认推迟部分模型发布）、xAI **Grok 4.8**（截至 12/2 仍未正式发布，无 API ID / 价格）、MiniMax M4 权重（完成安全评测后数周内开源）、智谱 GLM-5.4 权重（仍待安全加固后开源）、Qwen4-35B-A3B 官方 API 定价（Qwen Cloud 尚未公布）、MedGemma 2 / CellGemma / Mistral Clipstral / 腾讯 Hy MT3 等行业专用、Zyphra ZAYA1.5-8B-Diffusion / InfiX-V1 / OpenThai 2.1 / Cohere Transcribe 2 / Grafana Gavel-1 等小型或专用开源未单列
  - 其余厂商：Anthropic、Google 文本线、xAI、月之暗面、小米、美团、讯飞星火、商汤、阶跃星辰、百度、Mistral、Thinking Machines、Amazon 等本窗口内无新文本模型发布；Gemini 4 Live 暂为开发者预览（未上 Vertex AI）

- **2026-12-03**（本轮核查窗口 12/01–12/03）：
  - 文本页（68 → 69 款，21 → 22 家）：
    - 智谱：**GLM-5.4 API 正式上线**（12/2，`glm-5.4`；~750B Loop Transformer，28 层循环两轮；1M / 128K；文本 + 图像 + 视频 + 文件输入；国内 **¥8 / ¥2 缓存 / ¥28**、国际 **$1.4 / $0.26 / $4.4**，与 GLM-5.3 同价；Arena+ 1508，AA v5.0.2 尚未收录（网传 58 分未经证实）；火山方舟同日上线；权重仍待安全加固后开源）
    - 新增厂商 **Amazon**：**Ergo 1.0**（12/1 re:Invent 发布，Amazon 首个开放权重前沿模型，1.1T MoE / 55B 激活，1M / 128K，文本输入；Bedrock Global **$1 / $0.03 缓存 / $3**（US 跨区域 $1.10 / $3.30），400+ tok/s，Turbo 模式 2,200 tok/s 限量预览；AA v5.0.2 **38**，美国开放权重最高、开放权重第二）
    - 移除旧代模型 **GLM-5.2**（智谱保留 GLM-5.4 / 5.3 / 5.3-Flash）
  - 音视频页（76 → 78 款，18 家不变）：
    - 豆包：**Seed Audio 1.5**（12/2 火山方舟 API；文生音频 ¥1/分钟、参考视频生音频 ¥6/分钟；单次最长 6 分钟、最多 6 轨分轨、30+ 语种视频翻配）
    - 豆包：**Seed TTS 3.0**（12/1 API；80+ 情感标签、1000+ 音色、100+ 语言与 17 种中文方言；**¥1.5/万字符**，国际 $20/百万字符）
  - 开源页（77 → 78 款，32 → 33 家）：新增 **Amazon Ergo-1.0**（MXFP4 626GB / MXFP8 1.17TB / BF16 2.22TB，SGLang / vLLM Day-0，Amazon Ergo Open-Weights License，MaaS 年营收 > $2000 万需另签）
  - 数据勘误：开源页旧 AA 分数统一到 v5.0.2——DeepSeek-Flash 40 → **32**、Qwen3.8-Flash-Next 56 → **28**、GLM-5.3 60 → **32**、MiniMax-M3.1-Flash 43 → **29**、Step 5 Preview 补为 **29**
  - 已核查但**暂不收录**：OpenAI **GPT-6.2 Cyber**（12/2，仅符合条件客户，网络安全专用，未公布价格 / 上下文）、xAI **Grok 4.8**（截至 12/2 仍未正式发布）、Qwen4 小尺寸开源权重（截至 12/3 未发布）、智谱 GLM-5.4 权重（仍待安全加固后开源）、NVIDIA **Nemotron 4 Super**（2027 年初）、Ai2 **DR-Tulu2-4B / MolmoWeb 2**（专用 Agent）、Mistral **Clipstral**（多模态向量）、腾讯 **Hy MT3**（翻译专用）
  - 其余厂商：Anthropic、Google 文本、DeepSeek、月之暗面、MiniMax、小米、美团、讯飞星火、Meta、Mistral 文本、Thinking Machines 本窗口内无新模型；Step 5 正式版仅补全自测成绩单，价格 / 规格无变化

- **2026-12-01**（本轮核查窗口 11/22–12/01）：
  - **评分口径升级至 AA Intelligence Index v5.0.2**（11/24 发布：Terminal-Bench 4.0 → 4.1，同 66 题换用新判分器；FrontierCode 2.0 用新版轨迹扫描器重新判分；9 项评测与权重不变）。按 11/28 快照、12/01 复核，分数变动：Gemini 4 Neon 61 → **62**（与 GPT-6.2 Astra 并列第 2）、Gemini 4 Argon 50 → **51**、Kimi K3.1 Pro 46 → **47**、Claude Haiku 5.5 36 → **37**、Claude Fable 5.1 50 → **49**、DeepSeek V4.1 Flash 1017 33 → **32**、Qwen3.8 Flash（取 Flash-Next）29 → **28**；新补分 Grok 4.6 **31**（xhigh）、ERNIE 5.5 Flash Preview **31**；其余条目分数不变（Fable 5.2 65 仍居首）
  - 文本页（74 → 68 款，21 家不变）：
    - 阶跃星辰：**Step 5 Preview → Step 5 正式版**（11/30 上线 API、12/1 官宣，`step-5`，1M / 64K，文本 + 图像 + 视频输入，与 Preview 同价 **¥7 / ¥0.70 缓存 / ¥20**；推理强度扩至 low–max 五档；AA **40**（Preview 29），单任务输出 token 降 53%；即此前 Qoder / OpenCode 上的匿名模型 HungerG；正式版暂未开放权重）
    - Thinking Machines：补录 **Inkling 2 Small**（11/5 发布、11/12 Apache 2.0 开放权重，594B MoE / 17B 激活，1M，文本 + 图像，Tinker Serverless 推理 **$0.30 / $0.03 / $1.00**，AA **31**）
    - Agnes AI：补录 **Agnes 2.5 Pro Theta**（11/7 API、11/15 Apache 2.0 开放权重，187.8B MoE，文本 + 图像，**$0.10 / $0.01 / $0.30**，AA **24**）
    - 移除 **Gemini 3.7 Flash**（已从 AI Studio 下架，`gemini-3.7-flash` 请求自动路由至 Gemini 3.8 Flash）
    - 移除 **GPT-5.6 Sol / Terra / Luna**（旧代模型精简，OpenAI 文本系列保留 GPT-6 / 6.1 / 6.2；OpenAI 计划 12/23 起将 GPT-5.6 Sol / Terra 移出 ChatGPT，API 暂不受影响）
    - 移除旧代模型 **Qwen3.7 Plus / Qwen3.7 Max**（通义保留 Qwen4-Max 与 Qwen3.8 系列）、**Gemini 3.1 Pro**（Google 保留 Gemini 4 / 3.8 系列）、**Step 3.5 Flash**（阶跃保留 Step 5 与 Step 3.7 Flash）
  - **限时价 11/30 到期，恢复标准价**：Gemini 4 Carbon / Argon **$2 / $0.10 / $10 → $4 / $0.20 / $20**；ERNIE 5.5 Flash Preview 5 折结束 **¥1 / ¥0.1 / ¥4 → ¥2 / ¥0.2 / ¥8**（高峰价）；Hy4 Flash TokenHub 5 折结束（表中本就为标准价 ¥0.5 / ¥0.02 / ¥2）
  - 价格 / 规格勘误：**Doubao Seed 2.1 Lite** 对照火山方舟价格页（11/30）由 256K / 128K、¥0.6 / ¥0.12 / ¥3.6（实为 Seed 2.0 Lite 档位）改为 **1M / 256K、¥0.8 / ¥0.16 / ¥2.7**
  - 音视频页（70 → 76 款，18 家不变）：
    - MiniMax：**H3 Family**（11/24）新增 **H3-Highspeed**（768P ¥0.40/秒、480P ¥0.26/秒）、**H3-Lite**（768P ¥0.26/秒、480P ¥0.16/秒）；H3 价格勘误为 **768P ¥0.50/秒 · 2K ¥0.80/秒**（原写 1080p ¥0.8 / 2K ¥1.2）
    - 通义千问：新增 **qwen-audio-3.1-live**（11/23，实时双工语音，后台处理任务时前台持续对话，**¥0.00333/秒**（北京））
    - 豆包：新增 **SeedRealtime 1.0**（11/19 API 全量上线，音视频实时通话，语音 **¥0.2/分钟**、视频 **¥0.4/分钟**）与 **Seedance 2.5 Flash**（11/15 API，480p ¥0.44/秒、720p ¥0.99/秒）；Seedance 2.5 补齐价格（720p ¥1.51/秒 · 1080p ¥3.74/秒 · 4K ¥6.03/秒）；Seedance 2.0 系列按官方 token 价示例更正（“2.0 Pro”更名为 Seedance 2.0：720p ¥0.99/秒 · 1080p ¥2.48/秒；fast 720p ¥0.80/秒；mini 720p ¥0.50/秒）
    - 腾讯混元：**Hy3D 3.6**（11/27 上线 TokenHub，高模几何 + PBR 材质，25–75 积分/次 ≈ ¥3–9）取代 HY 3D 3.1
    - 商汤：新增 **SenseNova U1.6 Lite**（11/24，原生图像自修正，Token Plan 限时免费，按量价未公布）
    - OpenAI：GPT-Live-1 条目更新为 **GPT-Live-1.1 / 1**（1.1 于 11/19 上线 API，新增 Standby 待机档 $0.02/分钟）
    - 快手可灵：Kling 4.0 于 11/19 新增 **4K**（¥3.5/秒）与 **HDR**（1080p +¥0.3/秒、4K +¥0.5/秒）
  - 开源页（73 → 77 款，31 → 32 家）：新增 **ERNIE-5.5-Flash-Preview**（11/23 提前开放，280B-A14B，1M，Apache 2.0，FP4 专家 + DSpark）、**Inkling 2 Small**、**SenseNova U1.6 8B**（Apache 2.0）、**Agnes 2.5 Pro Theta**（新增组织 Agnes AI）
  - 已核查但**暂不收录**：智谱 **GLM-5.4**（11/23 发布，首个 Loop Transformer 旗舰，1M / 128K，仅向 GLM Coding Plan 开放，按量 API 与权重待安全评估后开放）、xAI **Grok 4.8**（截至 11/30 仍未正式发布）、豆包 **Seed Audio 1.5**（11/30 发布，火山方舟 API 计划 12/2 上线）、OpenAI **Healthcare 模型配置**（11/24，行业专用）、Mistral **Clipstral**（11/30，多模态向量模型）、腾讯 **Hy MT3**（11/24，翻译专用）、Qwen4 小尺寸开源权重（截至 11/30 未发布）
  - 其余厂商：Anthropic（宣布下一代模型预训练推迟至 1 月）、DeepSeek、月之暗面、MiniMax 文本、小米、美团、讯飞星火、Meta、Google 文本本窗口内无新模型

- **2026-11-22**（本轮核查窗口 11/14–11/22）：
  - 文本页（68 → 74 款，20 → 21 家）：新增 **GPT-6.2 Astra / GPT-6.2 Sol**、**Gemini 4 Neon**、**Qwen4-Max**、**Hy4 Flash**、**Inkling 2 Mini**
  - OpenAI：新增 **GPT-6.2 Astra / GPT-6.2 Sol**（11/17，`gpt-6.2-astra` / `gpt-6.2-sol`，均 1.05M 输入 / 128K 输出、文本 + 图像输入；Astra **$8 / $0.40 缓存 / $40**，较 GPT-6 Astra 输入输出降 20%、缓存降 60%，AA **62** 全球第 2；Sol 沿用 GPT-6.1 Sol 价格 **$2 / $0.10 / $10**，AA **57**）；11/17 起两款支持 2 小时 / 8 小时延迟处理，约 7 折 / 6 折；GPT-6 Astra、GPT-6.1 Sol 保留
  - Google：新增 **Gemini 4 Neon**（11/18，`gemini-4-neon`，1M 统一窗口 / 长解码至 1M，文本 + 图像 + 音频 + 视频输入，四个思考档；**$3 / $0.15 / $15**，较 Carbon 标准价低 25%；AA **61** 全球第 3）；Carbon / Hydrogen / Argon 保留
  - 阿里通义：新增 **Qwen4-Max**（11/16 正式版，2.4T MoE / 71B 激活 + 328B N-gram，1M / 256K，文本 + 图像 + 视频输入；国内 **¥10 / ¥0.5 / ¥30**、国际 **$1.50 / $0.075 / $4.50**，国际价较 Qwen3.8 Max 降约 25%；AA **43**）；Qwen3.8 系列保留
  - 腾讯混元：新增 **Hy4 Flash**（11/16 API、11/17 开放权重，220B / 12B 激活，1M，文本 + 图像；标准价 **¥0.5 / ¥0.02 / ¥2**，TokenHub 5 折至 11/30；AA 暂未收录）；开源页同步收录
  - 新增厂商 **Thinking Machines**：**Inkling 2 Mini**（11/20，26.4B / 3.4B 激活循环 Transformer，1M，文本 + 图像，Apache 2.0，**$0.15 / $0.015 / $0.50**，AA **20**，32GB 内存可跑）；文本页与开源页同步收录
  - 商汤：**SenseNova Loop-9B**（11/17，9B，32 层物理参数循环为 56 层计算，512K，Apache 2.0，4bit 权重约 4.9GB、部署 &lt;10GB）；开源页收录
  - 美团：**LongCat-Video-Avatar 1.6**（11/15，13.6B，MIT，单图 + 音频驱动数字人，10 分钟+，约 24GB 显存）；开源页收录
  - 音视频页（66 → 70 款，16 → 18 家）：新增 Google **Genie 4**（11/18 Project Genie、11/19 API，720p / 24fps 交互式世界模型，原生音频，单次 120s，$0.10/秒）、快手可灵 **Kling Image 4.0**（11/17，原生 8K，单 prompt 最多 10 张，$0.063/2K–$0.157/8K）、Microsoft AI **MAI Image 2.7 / 2.7 Flash**（11/17 公测，透明背景、2048×2048，约 $35 / $10 每千张）、HeyGen **Avatar 6 / Turbo**（11/17，照片 + 音频生成 2K 数字人，$0.10 / $0.05 每秒）
  - 评分：AA v5.0.1 于 11/17–18 更新快照，现有条目主要分数与 11/14 一致（Fable 5.2 65、Carbon 60、Opus 5.5 59、GPT-6 Astra 57、GPT-6.1 Sol 55、Hydrogen 54、Kimi K3.1 Pro 46、DeepSeek 33、Hy4 35、GLM-5.3 32）；新增条目按新快照补分
  - 价格勘误：MiniMax H3-Image 4K 官方限时 5 折仍有效，表中原写 ¥0.452 改为折后 **¥0.226/张**（原价 ¥0.452）
  - 开源页（69 → 73 款，29 → 31 家）：新增 Hy4 Flash、Inkling 2 Mini、SenseNova Loop-9B、LongCat-Video-Avatar 1.6；组织数按页面实际计为 31 家
  - 已核查但**暂不收录**：xAI Grok 4.8（仅软发布 / Bot 试用，未正式发布）、智谱 GLM-5.5（截至 11/18 未发布）、DeepSeek V4.1 Pro（传闻 11/12，官方 changelog 仍为 11/13 应用 API 套件）、百度 ERNIE 5.5 Flash 权重（计划 11/25 开源）、华为 CloudRobo-WM1.2（具身世界模型，偏机器人 / 仿真）、Gemini 4 Neon Cyber（仅 Fairwind）、GPT-6.2 Astra for Law（行业专用）
- **2026-11-14**（本轮核查窗口 10/27–11/14）：
  - **评分口径切换至 AA Intelligence Index v5.0.1**：AA 于 10/27 发布 v5（9 项评测、四类各 25%，新增 FrontierCode 2.0 / Terminal-Bench-Science，HLE → HLE-Diamond，移除 GDPval-AA / SciCode / AA-LCR，60% 权重为私有测试集），11/3 小改为 v5.0.1（CritPt v2 重新评分）；全表分数统一替换为 v5.0.1 最高推理档分数，AA 未在 v5 下重测（或仅测低档）的模型改为留空（GPT-5.6 Sol、Grok 4.6、Kimi K3、Gemini 3.7 Flash / 3.1 Pro、Qwen3.7 系列、GLM-5.2、MiniMax M2.7、Hy3、LongCat-2.0、Step 3.7 Flash）；评分颜色分档调整为 ≥50 / 40–49 / 30–39 / &lt;30
  - **价格 / 规格勘误**：Claude Opus 5.5 $5 / $0.5 / $25 → **$4 / $0.20 / $20**（发布即为该价）；GPT-6 Sol $4 / $0.4 / $20 → **$2 / $0.20 / $10**；GPT-6 Luna $0.2 / $0.02 / $1.2 → **$0.10 / $0.01 / $0.50**（此前按 GPT-5.6 档位推算有误）；GPT-6.1 Sol / GPT-6 Sol / GPT-6 Luna / GPT-5.6 三款上下文改为 **1.05M / 128K**（官方模型页口径）
  - Anthropic：新增 **Claude Fable 5.2 / Mythos 5.2**（11/9，1M / 128K，$8 / $0.20 缓存 / $40，较 5.1 降 20%、速度快约 30%，Fast 模式 $16 / $80；Mythos 5.2 仅限验证组织；Fable 5.2 以 AA **65** 分登顶）
  - Google：新增 **Gemini 4 Carbon**（10/28 Fairwind 受控开放、11/11 GA，最强模型，统一 1M 窗口，$2 / $0.10 / $10 尝鲜价至 11/30、之后 $4 / $20，AA **60**）与 **Gemini 4 Hydrogen**（11/12，$1.50 / $0.075 / $7.50 无尝鲜期，AA xhigh **54**）；Argon 尝鲜价同样 11/30 到期
  - Meta：新增 **Muse Ember**（11/9，1M / 512K，全模态输入，$0.10 / $0.004 / $0.50，AA **36**）
  - 新增厂商 **Mistral**：**Mistral Large 4**（10/29 正式版 + 开放权重，1.05T-A49B，1M / 256K，$0.70 / $0.07 / $2.10，AA **26**）；开源页同步收录
  - 新增厂商 **百度文心**：**ERNIE 5.5 Flash Preview**（11/11，280B-A14B，1M / 64K，纯文本，限时 5 折 ¥1 / ¥0.1 / ¥4 至 11/30，原价 ¥2 / ¥0.2 / ¥8，权重 11/25 开源）
  - 腾讯混元：**Hy4 preview → Hy4 正式版**（11/4，新增视觉理解与电脑操作，挂牌价不变 ¥6 / ¥0.3 / ¥18，表中为 TokenHub 5 折价 ¥3 / ¥0.15 / ¥9 至 12/31，AA **35**）
  - 美团：**LongCat-2.5-Preview → LongCat-2.5 正式版**（11/2 API 上线，¥2 / ¥0.04 / ¥8 限时价，1M / 256K；11/10 MIT 开源，开源页同步替换）
  - 商汤：新增 **SenseNova 6.8 Flash 正式版**（11/2，1M / 128K，图文输入，官方暂无按量价，经 Token Plan 公测与小浣熊提供）
  - 月之暗面：**Kimi K3.1 Pro 权重 11/4 开放**（Kimi K3.1-Pro License，MaaS 年营收超 $2000 万需另签协议），开源页收录
  - 音视频页（55 → 66 款，13 → 16 家）：新增厂商 **ElevenLabs**（Eleven v4 / v4 Turbo、Scribe v3 / v3 Live）、**快手可灵**（Kling 4.0 / 4.0 Flash，API 10/28、11/4 开放）、**讯飞星火**（SparkAudio 1.0，11/12 开放 API）；新增 OpenAI **GPT-Image-2.6**（Flare / Sunburst）、Google **Gemini Omni 1.2 Flash**、豆包 **Seedream 5.5**、MiniMax **H3-Image**（同步开放权重，开源页收录）
  - 开源页（66 → 69 款）：README 组织数按页面实际修正为 29 家（此前误记 28）；新增 Kimi K3.1 Pro、Mistral Large 4、MiniMax-H3-Image，LongCat-2.5 正式版取代 Preview
  - 已核查但**暂不收录**：Qwen4-Max-Preview（仅 Token Plan、预览至 11/25 后下线）、xAI Grok 4.8（11/10 进入 RL，仅向 Bot 用户软发布）、智谱 GLM-5.5（传闻）、Hy4 Flash（即将发布）、腾讯 Hy Realtime（API 近期开放）、OpenAI GPT-6 Cyber / Rosalind Research、Gemini Decision 1（专用模型）、Thinking Machines Inkling 2 Small / inclusionAI Ling 3.2 / Reflection Beam 1.0 / Edge0-145B（新增厂商 / 组织待议）
  - 其余厂商：DeepSeek（11/13 上线“全家桶应用 API”，非新模型）、豆包（Seed Evolving 11/6 自动升级，价格不变）、小米、阶跃星辰、讯飞星火文本、xAI 本窗口内无新文本模型
- **2026-10-27**（本轮核查窗口 10/17–10/27）：
  - OpenAI：新增 **GPT-6.1 Terra**（10/26 发布，`gpt-6.1-terra`，1.05M 输入 / 128K 输出，文本 + 图像输入，**$1 / $0.05 缓存 / $5**——输入输出均为 GPT-6.1 Sol 的 50%、GPT-6 Astra 的 1/10；主打视觉推理与 computer use——Terminal-Bench 4.0 最高档 **50.3%**（GPT-5.6 Terra 21.5%）、OSWorld 2.1 中档即超前代最高档、内部事实错误率 53.6% → 16.7%、速度约为 Astra / Sol 的 3 倍；AA v4.3.2 智能指数 **48**，较 Sol 低 4 分）；ChatGPT Work / Codex 向 Plus / Pro / Enterprise / Edu 开放，同日上线 Amazon Bedrock；GPT-5.6 Terra 保留
  - 月之暗面：新增 **Kimi K3.1 Pro**（10/23 API 上线、10/24 官宣，`kimi-k3.1-pro`；K3 的大规模后训练版本，2.8T MoE / 104B 激活，**1,048,576 上下文**，文本 + 图像输入，**¥13 / ¥1.3 缓存 / ¥68**，较 K3（¥20 / ¥100）降约三成；高速版 `kimi-k3.1-pro-highspeed` 输出 2–3 倍速、价格翻倍（¥26 / ¥136）；Terminal-Bench 4.0 **65.7%**，逼近 Claude Opus 5.5 的 66.4%；AA 智能指数 **55**，全球第 4、开源模型第一）；完整权重承诺 **11/4 前**开放，届时再补开源页
  - MiniMax：新增 **MiniMax M3.1 Flash**（10/19 API 上线、10/23 开放权重，`MiniMax-M3.1-Flash`，428B MoE / 23B 激活，1M 输入 / 524K 输出，文本 + 图像 + 视频输入，**¥1 / ¥0.1 缓存 / ¥4**，较 M3 成本降约七成、线上速度提升近 3 倍；即此前匿名霸榜的 Space Bunny；AA 智能指数 **43**）；权重为 **MiniMax Community License**——商用需署名、年营收超 $2000 万需书面授权，非 Apache / MIT；开源页同步收录，66 款
  - 讯飞星火：新增 **Spark X2.6**（10/22 1024 开发者节发布，293B MoE / 30B 激活，上下文 256K → **1M**，全国产算力训练，端云一体协同架构；限时 6 折 **¥0.9 / ¥0.08 缓存 / ¥3.6**，原价 ¥1.5 / ¥6）；端侧 **Spark X2.6-4B** 同步开源（上下文未公布，暂不收录）；同场发布 **SparkAudio 1.0** 语音基座（音视频页暂未收录）
  - DeepSeek：V4.1 Flash 更新至 **1017 版本**（10/17，`deepseek-flash` 同步切换）：DeepSWE 74.2% → 77.0%、ARC-AGI-1 94.5% / ARC-AGI-2 72.9%，价格不变；AA 智能指数 **40 → 45**；10/20 全面开源内部推理框架 **DeepInfer** 与 `deepseek-recipe`（兼容 NVIDIA / 昇腾，非模型条目）；另有经济档 `deepseek-v4.1-flash-economy`（同权重、价格更低、生成略慢，已见于第三方平台，官方定价页未列出，暂不收录）
  - 已核查但**暂不收录**：**Qwen3.6-27B**（LLM Gateway 10/21 上架，实为 2026-04 发布的旧模型，非新版本）、Gemini 4 Argon 后续 **Carbon**（10/20 报道称内测，未发布）、Anthropic 新一代 Claude（10/20 The Information 报道内测，未发布；本周公布的是 Claude Duet 智能体应用研究预览，非模型）、xAI **Grok 4.8**（10/17 才进入 RL 阶段，未发布）、智谱 GLM-5.4 / 5.5（万亿参数，仍在训练）、**ElevenLabs** Eleven Multilingual v3 / Scribe v2（10/22、10/19，新增音视频厂商待议）、Reflection **Beam 1.0**（10/16，501B-A23B，Apache 2.0，AA 30，新增组织待议）、腾讯 Hunyuan World 1.1（单步 3D 世界生成）、美团 LongCat-Flash-Thinking（推理小模型）、Meta SAM 3 / Qwen3Guard / DeepSeek OCR（专用视觉 / 安全 / OCR 模型）
  - 其余厂商：Google（Gemini 4 Argon 于 10/20 起对全部付费用户开放，规格与价格与 10/13 记录一致）、豆包、腾讯混元、商汤、小米（MiMo V2.5 于 10/21 下线，已在 V2.6 条目内）、美团、Meta（Muse Wonder 与 10/12 记录一致）、xAI 本窗口内均无新文本 / 音视频模型发布
- **2026-10-16**（本轮核查窗口 10/8–10/16）：
  - Google：**Gemini 4 Argon 结束 Fairwind 受控开放**（10/13 美东全球上线，Gemini API / AI Studio 付费调用 + Pro / Ultra 订阅同步推送），尝鲜价 $2 / $0.1 缓存 / $10 有效至 2026-11-30、之后恢复 $4 / $20；补 **AA 智能指数 53**（追平 GPT-6 Astra 与 Claude Fable 5.1，幻觉率约 15%）；Google 已确认在研低成本 **Argon-Flash**（规格与时间未公布，暂不收录）
  - 评分补全（AA v4.3.2，10/12 快照）：**Claude Sonnet 5.5 = 56**（位列第 2，仅次于 Opus 5.5）、**GPT-6.1 Sol = 52**；Sonnet 5.5 / GPT-6.1 Sol / Gemini 4 Argon 三款自"留空"列表移除
  - OpenAI：GPT-6.1 Sol 在 Codex / ChatGPT Work 的**默认上下文 10/12 起由 272K 提升至 500K**（可手动开至 1M，订阅用量不加收长上下文费、API 仍按标准价表）；10/8 上线 **Ultrafast 服务档**（`service_tier: "ultrafast"`，标准价 6 倍：输入 $12 / 输出 $60，最高 8 倍于 Sol Standard 的生成速度）；GPT-6 系列 10/8 起向全部 ChatGPT 免费 / Go 用户推送（GPT-5.5 于 10/14 从 ChatGPT 下线，API 定价不变）
  - Anthropic：**Claude Haiku 5.5 规格勘误**——官方 API 文档口径为上下文 **1M** / 最大输出 **128K**（此前表中沿用 Haiku 档位 200K / 8K），首次支持 Adaptive Thinking 与五档推理强度
  - 音视频：**移除 Sora 2**——OpenAI 3/24 宣布全面终止 Sora 业务，网页 / App 端 4/26 停运、**API 已于 9/24 停止服务**（音视频页收录数 56 → 55）；10 月中旬 The Information 报道 OpenAI 拟以股权合作方式将 Sora 移交好莱坞背景初创公司改造为专业影视工具，尚无公开 API
  - 开源侧 10 月密集出新，已收录：**Meta Muse Spark Open**（10/15，816B-A42B，1M，原生多模态，Muse Model License，官方称“美国最强开放权重”）、**阶跃星辰 Step 5 Preview**（10/15 开放权重，600B-A27B，1M，StepFun Model License 1.0，FP8 8×H200 可部署）、**NVIDIA Nemotron 3.5 Super VL**（10/15，120B-A12B 混合 MoE + C-RADIO 视觉编码器，1M，OpenMDW-1.1）及端侧 **Nemotron 3.5 Bolt 74B-A9B**（24GB、2-bit 原生量化、256K）、**FLUX 3 Image Klein**（10/15，5.6B，文生图/编辑/10 图参考/4K，FLUX Kommunity License，单卡 12GB）、**面壁 MiniCPM-V 4.7**（10/12，35B-A3B MoE + 1B，Apache 2.0，端侧 3GB 内存跑 35B）、**Liquid AI LFM2.5-24B-A2B**（10/13，24B-A2.45B，131K，LFM 开放许可）、**昆仑万维 Matrix-Game 4.0**（10/15，单卡 RTX 5090 实时运行的交互式视频世界模型，Apache 2.0）、**Apertus 1.5**（10/16 更新，EPFL/ETH/CSCS，8B/70B，Apache 2.0 完全开源）；开源页收录数 56 → 65，组织数 27 → 28
  - 文本页新增 **Meta Muse Wonder**（10/12，1M 上下文，主动记忆，API $4 / $0.2 缓存 / $20 预览可用，AA 52），收录数 55 → 56
  - DeepSeek 勘误（对照官方定价页 10/16）：**V4 Pro 高峰价 ¥9.6/¥0.32/¥28.8 → ¥9/¥0.3/¥27**（`deepseek-v4-pro` 已恢复独立计费，9/14 起曾短暂路由至 V4.1 Flash；并发 500、不支持图像输入）；补充峰谷时段定义与 `deepseek-flash`（V4.1 Flash）命名 / 旧名路由说明
  - 已核查但**暂不收录**：Mistral Large 4（10/6 预览 API，1.05T-A49B，1M，$1.36/$4.18，AA 38，权重 10 月底开放——新增厂商待议）、Claude Fable 5.5（10/13 现身 Azure 美东二区目录且标注 GA，社区读出 1M / $10 / $50，疑与 Fable 5.1 配置重复，官方未公告）、OpenAI GPT-6.1 Astra（内部代号泄露）、Kimi K3.1（野村称 10 月中旬前发布，截至 10/16 仍未官宣）、MiniMax M3.1-Flash-Preview（仍仅 MiniMax Code）、xAI Grok 4.8（已现身 Cursor，未正式发布）、可灵 Kling 4.0（10/16 全量开放创作界面，API 尚未开放）、智谱 GLM-5.4/5.5（万亿参数研发规划披露，未发布）
- **2026-10-08**：
  - 页面维护：三页页脚改为居左对齐；清理页脚与表格中针对已下线条目 / 占位行的说明，音视频页移除 Anthropic / DeepSeek / 月之暗面 / 小米 4 条「暂无 API」占位行（该页厂商数按实际收录计为 13 家）
  - OpenAI：新增 **GPT-6.1 Sol**（9/29 DevDay 发布，模型 ID `gpt-6.1-sol`，GPT-6 Sol 升级版，1M 输入 / 64K 输出、文本 + 图像输入；实际公布定价为 **$2 / $0.1 缓存 / $10**（缓存写入 $2.5），约为 GPT-6 Astra 的五分之一）；GPT-6 Sol 仍可调用（`gpt-6-sol`）但已退出 ChatGPT 默认推荐，官方建议 2027 Q1 前评估迁移；官方未单独披露上下文，沿用 GPT-6 Sol 档位；评分待 AA 收录
  - Anthropic：新增 **Claude Haiku 5.5**（10/7 发布，`claude-haiku-5-5`，按 prompt 长度分档计价——≤100K token 输入 $0.10 / 输出 $0.50 / 缓存读取 $0.01，>100K token 输入 $0.50 / 输出 $2.50 / 缓存读取 $0.05，缓存写入 $0.125 / $0.625；较 Haiku 4.5 短上下文降 90%，典型负载平均成本降约 75%；官方未披露上下文与最大输出，表中沿用 Haiku 档位 200K / 8K）；移除 **Claude Haiku 4.5**（已下线）；评分待 AA 收录
  - Anthropic：**Claude Sonnet 5.5 缓存读取 $0.20 → $0.10**（10/7 宣布减半，输入 $2 / 输出 $10 不变）；补齐最大输出 64K → **128K**（上下文 1M 原生）
  - Google：新增 **Gemini 4 Argon**（9/30 发布，旗舰，最大输出由 64K 提升至 **1M**，官方主打的“百万 token”即输出上限，输入窗口未单独披露；尝鲜期 $2 / $0.1 缓存 / $10，结束后恢复标准价 $4 / $20；首批经 Fairwind 计划向可信网络安全防御方开放，逐步放量至付费 API 与 Google AI Ultra；18 项基准 13 项领先，DeepSWE v1.1 77.9%、AutomationBench 51.3%）；评分待 AA 收录
  - 豆包：**Doubao Seed 2.1 Pro 更新至 0915 版本**（`doubao-seed-2-1-pro-260915`），输入上下文 256K → **1M**，图像 / 视频推理 token 消耗较上一代降低 30% 以上；定价维持 ¥6 / ¥1.2 缓存 / ¥30
  - xAI：补齐 **Grok 4.7 缓存命中价$0.50**（此前留空）；标注单次输入超 200K token 时整次请求切换长上下文费率
  - 音视频：Google **Nano Banana 2.1**（`gemini-nano-banana-2.1`，10/6 GA）取代已弃用的 Gemini 3.1 Flash Image（输出降至 $30/MTok，1K ≈ $0.034、4K ≈ $0.076，输入涨至 $1.5/MTok，取消 512px 档）；新增 **Gemini 3.8 Live / Live Extended Thinking**（9/15 GA，实时音频转音频，音频输入 $0.005/分钟、输出 $0.018/分钟，ET 版实际成本约 4 倍）；**Gemini 3.8 Flash TTS / Flash-Lite TTS**（9/22 GA，取代 Gemini 2.5 TTS 与 `gemini-3.1-flash-tts-preview`），促销价有效至2026-12-31
  - 本轮已核查但**暂不收录**：MiniMax M3.1-Flash-Preview（9/27 仅在 MiniMax Code 上线，未开放公开 API、未公布定价）、Kimi K3.1（平台已出现占位定价，预计 10 月正式官宣）、xAI Grok 4.8（9 月仍在训练 / RL 阶段）、腾讯混元 Hy4 正式版（8/28 仍为 preview）、商汤 SenseNova U1 Pro（7/18 发布的多模态基座，非文本 API）
- **2026-09-23**：
  - OpenAI：新增 **GPT-6 Sol / GPT-6 Luna**（GPT-6 系列常规档与低价档，均 1M 输入 / 64K 输出、文本 + 图像输入；定价沿用 GPT-5.6 对应档位口径——Sol $4 / $0.4 缓存 / $20，Luna $0.2 / $0.02 / $1.2）；GPT-5.6 系列暂保留；评分待 AA 下一版指数收录
  - Anthropic：新增 **Claude Opus 5.5**（1M 输入 / 128K 输出，$5 / $0.5 缓存 / $25，定价与 Opus 5 持平）；Opus 5 保留；评分待 AA 下一版指数收录
- **2026-09-22**：
  - 小米：新增 **MiMo V2.6 Pro / V2.6 Flash**（9/21 权重开源、9/22 正式发布，MIT 协议；Pro 1.02T MoE / 42B 激活、AA 智能指数 46 超过 Kimi K3 与 Qwen3.8 Max，为当前最强开源模型；Flash 309B MoE / 15B 激活、256 路由专家；两者均为原生全模态（文本 / 图像 / 音频 / 视频输入），1M 上下文，API 定价沿用 V2.5 系列——Pro ¥3 / ¥0.025 缓存 / ¥6，Flash ¥1 / ¥0.02 / ¥2；Pro 另提供 UltraSpeed 高速档，最高 20 倍推理速度；开源含权重、7k+ RL 任务环境与端到端 RL 训练框架）；V2.5 系列暂保留
  - xAI：新增 **Grok 4.7**（9/21 发布，主打编码与知识工作，参数 2.1T 较 4.6 增长 40%，500K 上下文，$2 / $6 定价与上代持平，另有输出速度两倍、价格两倍的高速变体，已在 Cursor / Grok Build / Grok API 上线）；Grok 4.6 保留；评分待 AA 下一版指数收录（发布晚于 v4.3 快照 9/14）
- **2026-09-14**（本轮核查窗口 9/7–9/14）：
  - DeepSeek：新增 **V4.1 Flash**（9/10 12:00 发布并同步生效新价，API 模型名 `deepseek-flash`；552B MoE + CED 因果编码-解码非对称架构，输入激活 8B / 输出激活 16B，1M 上下文 / 384K 输出，原生文本 + 图像输入，MIT 开源，AA v4.3 智能指数 40）
  - DeepSeek 定价：高峰 ¥2 输入 / ¥0.04 缓存命中 / ¥8 输出，空闲时段半价（¥1 / ¥0.02 / ¥4）；相比 V4 Flash 缓存命中降 7 倍多、输出降三分之二
  - DeepSeek 移除 2 款已下线模型：V4 Flash、V4 Flash Vision-Exp（9/10 下线，旧模型名暂时路由到 V4.1 Flash）
  - DeepSeek：**保留 V4 Pro 0813**（处下线过渡期，自 9/14 12:00 起 `deepseek-v4-pro` 请求统一路由至 V4.1 Flash 并按新价计费；条目标注该状态，V4.1 Pro 上线后恢复独立计费）
  - 月之暗面：Kimi K2.7 Code → **Kimi K2.8 Preview**（9/11 全量上线 Kimi Code，综合性能接近 K3，thinking 效率较 K2.7 Code 显著改善，1M 上下文对全部会员档位开放；Model ID `kimi-for-coding` 不变、计费沿用原档位）
  - 智谱：修正 GLM-5.3-Flash 价格 ¥2 / ¥0.5 缓存 / ¥8 → **¥0.8 / ¥0.23 缓存 / ¥2.8**（与官方文档及 8/26 发布口径一致）
  - 音视频：新增 OpenAI **GPT-Live-1**（9/10 上线 API，全双工语音，单模型边听边说、可被打断、推理与工具调用委派给后端模型、支持电话场景；语音层 $0.05/分钟按秒计费，后端模型与工具调用另计）；Google Lyria 3 → **Lyria 3.5**（9/4 上线 Gemini 与 API，完整曲式 + 可提交自写歌词 + 44.1kHz 立体声，$0.08/首）
  - 开源模型：新增 DeepSeek-V4.1-Flash（MIT，原生视觉理解，全局 KV Cache 压至 890 bytes/token，官方面向约 2000 卡级部署合作）；移除被其取代的 DeepSeek-V4-Flash，保留 DeepSeek-V4-Pro（下线过渡期）
  - **评分口径统一**：全部 48 款文本模型改用 Artificial Analysis Intelligence Index **v4.3**（2026-09-14 快照），取各模型最高推理强度档（max / high）分数，原先 v4.1.1 / v4.2 / v4.3 混用导致的跨版本不可比问题已消除
  - 评分变化（v4.1.1/v4.2 → v4.3）：Claude Fable 5.1 66 → 53、GPT-6 Astra 61.2 → 53、Claude Opus 5 63 → 51、Meta Muse Spark 1.3 61 → 48、GPT-5.6 Sol 61 → 47、GLM-5.3 60 → 45、Grok 4.6 61 → 44、Kimi K3 60 → 44、GPT-5.6 Terra 57 → 42、Gemini 3.8 Flash 59 → 41、Qwen3.8 Max 58 → 40、DeepSeek V4.1 Flash 40、GLM-5.3-Flash 补充 42；GLM-5.2 53 → 34、Gemini 3.7 Flash 56 → 39、Claude Sonnet 5 55 → 38、DeepSeek V4 Pro 53 → 36、MiniMax M3 43.4 → 30、Hy3 42 → 26、MiMo V2.5 Pro 45.5 → 26、LongCat-2.0 34 → 20 等
  - 评分留空：AA v4.3 未收录或无可对应档位的模型（Qwen3.7 Max、GPT-5.5、豆包 Seed 系列、商汤 SenseNova 系列、Spark X2.5、Hy4 preview、MiniMax M2.7、Kimi K2.8 Preview、Claude Mythos 5.1、GPT-5.5 Pro）
  - 已核查 OpenAI / Anthropic / Google / Meta / xAI / 阿里通义 / 智谱 / MiniMax / 豆包 / 腾讯混元 / 商汤 / 小米 / 美团 / 讯飞星火：本窗口内除上述条目外无新文本模型发布。Google Gemini 3.8 Flash Cyber（9/2）仅通过 Fairwind Program 向受信任防御方开放、未公开定价，暂不收录
- **2026-09-07**：
  - OpenAI：新增 GPT-6 Astra（9/3 发布、9/5 上线 API，`gpt-6-astra`，1.05M 输入 / 128K 输出，$10 / $1 缓存 / $50，文本 + 图像输入，AA v4.2 智能指数 61.2，位列第二仅次于 Claude Fable 5.1）
  - OpenAI：同步修正 GPT-5.6 系列价格——Sol $5/$30 → $4/$20（8/21 官降）、Terra $2.5/$15 → $2/$12、Luna $1/$6 → $0.2/$1.2（7/31 官降 80%）
  - 新增厂商「讯飞星火」：Spark X2.5（9/7 发布，293B MoE / 30B 激活，全国产算力训练，256K 上下文，覆盖 200+ 语种，强化代码与 Agent，¥1.6 / ¥0.24 缓存 / ¥6，已上线讯飞星辰 MaaS）
  - 开源模型：新增讯飞（词元星火）Spark-X2.5-4B 与 Spark-X2.5-1.7B（9/1 开源，Apache 2.0，混合注意力架构，端侧首个原生 100 万 Token 上下文）
- **2026-09-03**：
  - 新增 Meta 厂商：Muse Spark 1.3（9/2 发布，1M 上下文，文本 + 图像输入，$1.25 / $0.15 缓存 / $4.25，AA 智能指数 61，与 GPT-5.6 Sol、Grok 4.6 并列第三）
  - Google：新增 Gemini 3.8 Flash（9/2 GA，1M 输入 / 64K 输出，文本 / 图像 / 音频 / 视频，$0.75 / $0.075 缓存 / $3.75 年底前推广价，AA 59）；Gemini 3.7 Flash 补充 AA 56
  - 开源模型：新增 Meta Muse Glimmer（30B Dense 开放权重，Apache 2.0，端侧 Agent 定位）
  - 移除 Google 两款旧模型：Gemini 3.5 Flash、Gemini 3.5 Flash-Lite（Flash 线已迭代至 3.8，Google 段保留 3.8 Flash / 3.7 Flash / 3.6 Flash / 3.1 Pro 共 4 款）
- **2026-09-02**：
  - Anthropic：新增 Claude Fable 5.1（Mythos 级旗舰，1M 输入 / 128K 输出，$10 / $0.25 缓存 / $50，AA 智能指数 66，登顶 AA 榜单）；新增 Claude Mythos 5.1（同权重低防护版，仅面向网络安全与生命科学的可信访问计划开放）；新增 Claude Opus 5（1M / 128K，$5 / $0.5 缓存 / $25，AA 63）
  - 移除 Claude Fable 5 与 Claude Opus 4.8（分别由 Fable 5.1、Opus 5 接替）；Fable 5.1 缓存读取较上代降价 75%（$1 → $0.25）
  - 阿里通义：Qwen3.8 Flash 补充 AA 智能指数 56，标注为 Qwen4 架构预览版（125B MoE / 6B 激活，原生多模态）
  - 开源模型：新增 Qwen3.8-2.4T-A95B（2.4T MoE / 95B 激活，1M 上下文，Qwen 社区许可）、Qwen3.8-Flash-Next（125B MoE / 6B 激活，Qwen4 架构预览，256K，AA 56）、Qwen3.8-27B（27B Dense 原生视觉语言，Apache 2.0）
  - 音视频：万相升级至 Wan3.0-Video（All-in-One 全能参考，支持文本/图像/视频/音频/文件输入，单次 30 秒，¥0.3–1.2 元/秒），图像升级至 Qwen-Image-3.0（¥0.18/张起）；移除 Wan2.7-I2V、Wan2.7-VideoEdit、Qwen-Image-2.0
  - 智谱：GLM-5.3-Flash 补充参数量 320B MoE（18B 激活）
  - 已核查 OpenAI / DeepSeek / 月之暗面 / MiniMax / 字节豆包 / 腾讯混元 / xAI，本周期内无新文本模型发布（Google Gemini 3.8 Flash 与 Meta Muse Spark 1.3 于 9/2 夜间发布，见 9-03 记录）
- **2026-08-31**：
  - 新增开源模型清单页面 [`open-source.html`](./open-source.html)：覆盖 26 家组织、55 款开放权重模型，含参数量 / 激活参数 / 上下文 / 开源协议 / 部署显存估算 / 仓库链接
  - 支持按 国产 / 海外 / MoE / Dense / 可商用 / 单卡可跑 / 旗舰 / 多模态 快捷筛选，表头可按参数量、上下文、显存数值排序
  - 三个页面顶部导航互相打通：文本模型 ↔ 音视频模型 ↔ 开源模型
  - 阿里通义：新增 Qwen3.8 Flash（125B MoE / 6B 激活，992K 输入 / 128K 输出，¥0.8 / ¥0.1 缓存 / ¥2.7，8/27 降价后价格）
  - 移除 Qwen3.6 Flash、GLM-5V-Turbo、GLM-5.1、GLM-5-Turbo、Kimi K2.6、Gemini 3.1 Flash-Lite 共 6 款旧模型
- **2026-08-28**：
  - 腾讯混元：新增 Hy4 preview（770B MoE / 49B 激活，1M 上下文，已开源，¥6 / ¥0.3 缓存 / ¥18）
  - DeepSeek：新增 V4-Flash-Vision-Exp 多模态视觉模型（首次支持图片输入，1M / 384K）；全系改为峰谷计价，表中更新为高峰价（V4-Flash ¥3.2/¥0.1/¥9.6、V4-Pro ¥9.6/¥0.32/¥28.8），空闲时段半价
  - 智谱：新增 GLM-5.3（753B，1M / 128K，¥8 / ¥2 缓存 / ¥28，AA 智能指数 60）与 GLM-5.3-Flash（原生多模态，1M / 128K）
  - Google：新增 Gemini 3.7 Flash（最智能 workhorse 模型，1M / 64K，限时半价 $0.75 / $0.075 缓存 / $3.75）
- **2026-08-13**：
  - DeepSeek V4 Pro 正式版（DeepSeek-V4-Pro-0813）确认上线：1M 上下文、384K 输出、默认开启 thinking 模式，价格维持 ¥3 / ¥0.025(缓存) / ¥6（与现有条目一致，无需调整）
  - 新增 xAI Grok 4.6 文本模型（500K 上下文，$2 / $6 定价），原 Grok 4.5 保留并降为常规档
- **2026-07-31**：
  - 移除 MiniMax H3（视频生成模型从文本模型清单移至独立音视频页面）
  - 新增音视频模型清单页面 [`media.html`](./media.html)：覆盖 9 家厂商 30+ 模型，包含视频生成（OpenAI Sora 2 / Google Veo 3.1 / Doubao Seedance 2.0 / Wan2.7 / CogVideoX / Hailuo-03 / 混元生视频）、图像生成（GPT-Image-2 / Imagen 4 / Nano Banana 2 / Seedream 3.0 / CogView-3 / HY Image 3.0）、TTS/ASR（GPT-Realtime-1.5 / Qwen3-TTS-ASR / Doubao 语音 / GLM-4-Voice / Speech-02 / 混元 TTS/ASR）、音乐生成（Lyria 3 / Music-01）
  - 新增 xAI Grok 4.5 文本模型，新增 Grok Voice Think Fast 2.0 与 Grok Imagine Video 1.5 音视频模型
  - 顶部增加页面间导航：文本模型 ↔ 音视频模型
  - 豆包模型调整为 5 款（对齐火山方舟模型广场「深度思考」首推）：保留 Doubao Seed 2.1 Pro / 2.1 Turbo，新增 Seed Evolving（1M 上下文，¥6/¥30 旗舰价）、Seed 2.0 Lite（豆包首款全模态理解模型，¥0.6/¥3.6）、Seed 2.0 Mini（低时延低成本，¥0.2/¥2）
  - 移除豆包 4 款已下线/降级模型：Seed 2.0 Code、1.6 系列等往期模型
- **2026-07-27**：新增腾讯混元 Hy3（295B MoE，192K 输入，¥1/¥4 定价，Apache 2.0 开源）；新增 Kimi K3（2.8T MoE，1M 上下文，¥20/¥100 定价），移除 Kimi K2.5；更新 Gemini 系列：新增 3.6 Flash / 3.5 Flash-Lite，修正 3.1 Pro / 3.5 Flash 价格
- **2026-07-15**：更新 Anthropic 与 OpenAI 新模型
  - 新增 Claude Fable 5（Mythos 级旗舰，1M 上下文，128K 输出）
  - 新增 Claude Sonnet 5（新默认模型，1M 上下文）
  - 新增 GPT-5.6 Sol / Terra / Luna 三档模型
- **2026-06-29**：初始版本，覆盖 10 家厂商 30+ 模型
  - 新增「多模态」和「评分」两列
  - 补充小米 MiMo V2.5 / V2.5 Pro、豆包 Seed 2.1、GLM-5.2、Kimi K2.7 Code

## 📄 License

MIT
