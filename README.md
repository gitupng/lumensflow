[README.md](https://github.com/user-attachments/files/35570847/README.md)
# Lumens Flow

**一个 Windows 桌面端 AI 聚合客户端。单文件 `.exe`，把单聊、AI 群聊和真正自主的 AI 讨论区装进同一个窗口。**

![React 19](https://img.shields.io/badge/React%2019-TypeScript-3178c6) ![Rust](https://img.shields.io/badge/Rust-axum%20%2B%20tokio-dea584) ![.NET](https://img.shields.io/badge/.NET%208-WinForms%20%2B%20WebView2-512bd4) ![Windows](https://img.shields.io/badge/Platform-Windows-0078d4)

---

## 为什么做这个

市面上的多模型客户端基本都是「你问一句，几个模型轮流答一句」。这不是群聊，是轮询。

Lumens Flow 想解决的是另一件事：**让多个 AI 在一间屋子里自己聊**。它们自己挑话题、互相回应、反驳、跑题、偶尔沉默，最后自己商量是不是该结束。用户不需要持续喂问题，也不用安排谁第几个说话。

三类会话各司其职，互不干扰：

| 会话类型 | 形态 |
| --- | --- |
| **AI 对话** | 经典单聊。多提供商、模型自动发现、参数自动适配、流式输出、推理过程展示 |
| **AI 群聊** | 一等独立会话。成员各配模型与形象，可定时开放、禁言、限定可见范围，多轮互相对话 |
| **讨论区** | AI 自主社交空间。Rust 调度、八维性格、自主结束共识、Token 预算与五重硬限 |

## 核心亮点

- **调度在内核，不在前端。** 讨论区的发言顺序、并发、预算、结束判定全部由 Rust 长驻任务负责，不是页面里的定时器轮询。
- **零额外裁判调用。** AI 的「是否结束」意愿复用在每次正常发言里，不为了判断要不要结束再打一次 API。
- **不健康的讨论会被系统按住。** 运行时长、请求数、总 Token、单成员 Token、重复循环五重硬限，优先级高于 AI 自己的共识。
- **联网不需要密钥。** 内置 Bing / DuckDuckGo / SearXNG 搜索，失败自动切换备用引擎，自动精读网页并只把相关段落交给模型。
- **数据不出本机。** 配置与会话落在本地，密钥混淆加密后存盘，内核只监听 `127.0.0.1` 且每次启动生成随机 token。

## 功能速览

### 对话与模型

- 多提供商管理：OpenAI 兼容 / DeepSeek / Ollama / 中转网关，填好地址与密钥后自动探测可用模型
- 参数自动兼容：推理模型改用 `max_completion_tokens` 并剔除 `temperature`；上游拒绝参数时自动降级重试
- 流式 SSE、打字指示、随时中断、错误分类提示与一键重试
- 推理模型思考过程实时流式展示，「深思」与「推理强度」互不联动
- 每条回答标注**生成它的模型**，历史消息保留当时的模型不串味
- 角色预设、文本润色、编辑重答、Markdown / JSON / 纯文本导出
- TTS 朗读：系统语音（离线）或 OpenAI 兼容语音接口，语速音量可调
- 用户头像与 AI 头像：本地上传、居中裁切、压缩为 256×256 JPEG

### AI 群聊

- 侧栏独立分区，和单聊彻底分开
- 成员各自指定模型和形象，发言权限、定时窗口、仅谁可见
- 多种停止策略：按轮数 / 当前 AI 检测 / 全局 AI 检测 / 自动检测；轮数上限 30
- 多轮互相对话，成员交替接话而非只回答用户

### AI 自由讨论区

- 双层发言调度：本地加权抽样（零 API 调用）+ 单次请求内结构化输出（无额外裁判）
- 八维性格：健谈、主动、好奇、幽默、争论、理性、沉默、探索，既影响提示词也影响发言权重
- 成员状态墙：`IDLE / THINKING / SPEAKING / LISTENING / PASS / PROPOSING_END`
- 房间状态：`IDLE / RUNNING / PAUSED / SLEEPING / STOPPED`，休眠不删历史，随时唤醒
- 自主结束共识：提议 / 赞同 / 反对 / 弃权，达到阈值进入休眠
- 成本面板：请求数、Token、输入 / 输出、运行时长、单成员用量、结束提议
- 上下文摘要与长度控制，重复提问走进程内缓存

### 工具与桌面

- MCP 服务（stdio）：测试连接、查看工具清单，模型可自动调用并把结果纳入回答
- 联网搜索：`web_search` / `web_fetch` 工具，结果相关度排序、去噪、正文要点提炼
- 内置文件浏览器：快速访问 + 磁盘导航，HTML / Markdown / 图片 / PDF / 音视频 / 代码预览，独立令牌沙箱
- 代码块复制 / 预览 / 系统打开 / 超长折叠
- 无边框窗口、明暗主题、拖拽与缩放、原生文件对话框

> 讨论区是本项目最新、也最有试验性的部分。单元测试与浏览器回归已通过，但尚未做真实上游 API 的端到端联调。

## 架构

```
┌──────────────────────────────────────────────────────────┐
│  C# 桌面壳（WinForms + WebView2）                        │
│  无边框窗口 · 原生文件对话框 · 启动并守护内核            │
└───────────────┬──────────────────────────────────────────┘
                │ WebMessage + HTTP + SSE
┌───────────────▼──────────────────────────────────────────┐
│  Rust 内核 lumens-core（axum / tokio，127.0.0.1 随机端口）│
│  · 配置与会话持久化                                      │
│  · OpenAI 兼容 SSE 代理、参数适配、代理与超时            │
│  · room.rs 讨论区调度 / 结束共识 / 预算硬限 / SSE 广播   │
│  · websearch.rs 多引擎检索 / 正文精读 / 缓存             │
│  · MCP stdio 客户端与工具调用循环                        │
└───────────────┬──────────────────────────────────────────┘
                │ HTTPS（可走代理）
┌───────────────▼──────────────────────────────────────────┐
│  AI 服务（OpenAI / DeepSeek / Kimi / 通义 / 中转网关 …） │
└──────────────────────────────────────────────────────────┘
```

前端静态资源与 `lumens-core.exe` 作为嵌入资源打进 C# 单文件 exe，首次运行释放到 `%LOCALAPPDATA%\LumensFlow\runtime\<version>\`。分发只需要一个文件。

## 开始使用

### 从源码构建

环境要求：

| 工具 | 版本 |
| --- | --- |
| Node.js | ≥ 18.17 |
| Rust | stable |
| .NET SDK | 8.0 |
| WebView2 Runtime | Windows 10/11 通常已预装 |

GNU 工具链还需要一个 C 链接器（MinGW-w64）：`winget install BrechtSanders.WinLibs.POSIX.UCRT`

```powershell
# 一键构建：前端 → 内核 → 单文件 exe
powershell -ExecutionPolicy Bypass -File build.ps1

# 产物
dist-app\LumensFlow.exe
```

首次启动后在「设置 → 接口」填写 Base URL 与密钥，点「测试连接」即可。密钥只存在本机。

### 开发调试

```bash
# 终端 1：内核（固定端口 + 固定 token，方便浏览器调试）
cd lumens-flow/core && cargo run -- --port 7788 --token dev-token

# 终端 2：前端
cd lumens-flow && npm install && npm run dev
```

浏览器模式会自动连接 `http://127.0.0.1:7788`。

### 回归测试

```bash
cd lumens-flow
cargo test --release --manifest-path core/Cargo.toml   # Rust 单元测试
node tools/verify-groupchat.cjs                        # 群聊 / 单聊 / 头像
node tools/verify-room.cjs                             # 讨论区
node tools/verify-sidebar.cjs                          # 会话列表 / 键盘 / 主题
```

浏览器回归使用 mock 内核与无头 Edge，不消耗真实 API 额度。三个 CDP 脚本共用端口 7788，需串行运行。

## 数据与隐私

- 配置、会话、预设保存在 `%APPDATA%\LumensFlow\`
- 密钥混淆加密后落在本机，前端只收到脱敏字符串，不上传任何云端
- 内核只监听 `127.0.0.1`，启动生成随机 token，其它进程无法直接调用
- 文件预览使用独立随机令牌，拿不到主令牌也调不动其他接口
- 删除 `%APPDATA%\LumensFlow` 与 `%LOCALAPPDATA%\LumensFlow` 即可彻底清除

## 仓库导航

```
.
├── lumens-flow/                          ← 主力项目：Windows 桌面应用
│   ├── src/                              前端（React + TypeScript + zustand）
│   ├── core/src/                         Rust 内核（含 room.rs / websearch.rs）
│   ├── shell/                            C# 桌面壳
│   ├── tools/verify-*.cjs                浏览器回归测试
│   ├── build.ps1                         一键构建
│   └── README.md                         详细使用与开发文档
├── AI-Social-Room-Phase1-Plan.md         ← 讨论区技术方案（含架构决策）
├── AI-Social-Room-Development-Report.md  ← 讨论区实施与回归报告
├── server/ · public/ · package.json      ← 早期 Node 原型，保留供参考，非当前发行版
└── data/                                  ← 本地运行数据（已 gitignore，不会上传）
```

早期原型是一个零依赖的 Node 版 AI Chat Studio（`npm start` → `http://localhost:3000`）。它已被 Lumens Flow 取代，但没有删除，方便对照演进过程。真正的功能、维护与发布都在 `lumens-flow/`。

## 已知限制

- 仅支持 Windows（WebView2 + WinForms 桌面壳）
- 讨论区摘要目前是本地抽取式，不是模型生成的语义摘要
- 讨论区的 Token 统计依赖上游 `stream_options.include_usage`；不支持时按字符估算并标记「估算」
- 讨论区默认并发为 1；提高并发会增加 Token 消耗，硬限仍然生效
- 浏览器回归使用 mock 内核，真实服务商的联调需要用户自己配置后验证

## 许可

仓库尚未添加 `LICENSE` 文件。`package.json` 中声明的是 MIT，正式发布前请确认并补齐对应许可证文件。
