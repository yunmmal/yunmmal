# Hi, I'm yunmmal 👋

**全栈底层系统、后端基础设施与嵌入式工具链开发者** — 偏爱**零外部依赖从零手写核心引擎**，坚持用自动化测试、协议级互通验证与真实压测数据说话。

---

## 🚀 核心开源代表作（6 大零依赖自研引擎）

### 1. 后端中间件与分布式基础设施
| 项目 | 技术栈 | 核心实现与实测数据 |
| :--- | :---: | :--- |
| [**LogiKV**](https://github.com/yunmmal/LogiKV) | `Java 21` | **LSM-Tree 持久化 KV 存储引擎 + Redis RESP2 服务端**：手写 SkipList MemTable、WAL 崩溃恢复、分层 SSTable + 布隆过滤器 + 后台 Compaction；支持 `redis-cli` 直连，19 项自动化测试通过。 |
| [**NanoGate**](https://github.com/yunmmal/NanoGate) | `Java 21` | **高并发 HTTP 反向代理与 API 网关**：Virtual Threads 虚拟线程、Nginx 同款平滑加权轮询（SWRR）/ 最少连接 / IP-Hash、令牌桶限流、三态熔断器、主动健康检查、配置热更新与实时 Web 监控面板；**实测 3,279 req/s，P50 3.86 ms**（14 项测试全过）。 |

### 2. 开发工具、搜索引擎与底层算法
| 项目 | 技术栈 | 核心实现与实测数据 |
| :--- | :---: | :--- |
| [**MiniGit**](https://github.com/yunmmal/MiniGit) | `Java 21` | **与官方 Git 二进制 100% 互通的轻量版 Git**：手写 SHA-1 + zlib 松散对象库、二进制 `.git/index` v2（8 字节对齐与尾部校验和）、嵌套 Tree 对象与 **Myers $O((N+M)D)$ Diff 算法**；全程由 MiniGit 创建的仓库直接通过官方 **`git fsck --full --strict`** 与 `git status` 零报错检验。 |
| [**CodeRadar**](https://github.com/yunmmal/CodeRadar) | `C# (.NET 4.8)` | **毫秒级本地代码与文件全文搜索引擎（GUI + CLI）**：手写 Trigram 三元组倒排索引 + Okapi BM25 相关性打分 + Levenshtein 拼写容错模糊搜索 + `FileSystemWatcher` 实时增量更新；**实测 0.3 秒索引 1,500 文件，Trigram 查询 0.008 ms**。 |

### 3. 嵌入式硬件、信号分析与 AI MCP 工具链
| 项目 | 技术栈 | 核心实现与实测数据 |
| :--- | :---: | :--- |
| [**STC51Flasher v3.0**](https://github.com/yunmmal/STC51Flasher) | `C# (.NET 4.8)` | **STC51 单片机全自动烧录 + 60 FPS 实时串口示波器一体化平台**：内置 64 项自动化测试、无锁环形缓冲波形渲染、Radix-2 FFT 频谱分析、烧录完成自动无缝交接串口监听；提供桌面 GUI 与命令行双形态。 |
| [**ChipMCP**](https://github.com/yunmmal/ChipMCP) | `Node.js ESM` | **面向嵌入式工程师的零依赖 MCP (Model Context Protocol) Server**：原生手写 JSON-RPC 2.0 over stdio（自动兼容 NDJSON & Content-Length 帧），提供 10 个硬件工具（STC51/STM32/ESP32 芯片库、Timer/UART/PWM/E24 分压/RC 计算、寄存器按位解码、Cortex-M HardFault 诊断、Intel HEX 校验与串口扫描），16 项单元+子进程 E2E 测试通过。 |

---

## 🛠 实用桌面小工具
- [**win-auto-clicker**](https://github.com/yunmmal/win-auto-clicker) (`C# / Win32 API`)：轻量零依赖 Windows 全局热键连点器，支持毫秒级频率微调、左/右键切换与高分屏适配。

---

## 💻 技术栈与工程实践

- **语言**：Java 21 (Virtual Threads / NIO)、C# (.NET / WinForms / Win32 P/Invoke)、Node.js (ESM)、C / 嵌入式 8051 & ARM Cortex-M
- **工程标准**：全仓库配备 **GitHub Actions CI/CD 自动编译、测试、压测与 Release 打包**，无黑盒依赖，代码可直接离线复现。
