# Hi, I'm yunmmal 👋

专注 **嵌入式系统工具链、实时信号处理上位机、底层存储引擎与高性能系统开发**。偏好零第三方依赖、高可靠、可压测复现的硬核工程实现。

---

### 两大旗舰开源项目（Featured Projects）

| 项目 | 技术栈 | 核心定位 | 实测工程指标 |
| :--- | :--- | :--- | :--- |
| **[STC51Flasher v3.0](https://github.com/yunmmal/STC51Flasher)** | `C#` `.NET 4.8` `Win32` `DSP` | 零依赖 STC 8051 / STC32 **一体化烧录 + 60 FPS 无锁示波器 & 实时 FFT 套件**（GUI + CLI 双端） | **5 大协议族 / 108 款芯片**（含 STC32G 24-bit 寻址）、烧录↔示波器串口自动接管、无锁 SPSC 队列 **`8.4 GB/s`**、百万点 LTTB **`2.0 ms`**、4096 点 FFT **`0.27 ms`**、**64 项**含故障注入自动化测试 |
| **[LogiKV v1.0](https://github.com/yunmmal/LogiKV)** | `Java 21` `NIO` `Virtual Threads` | 从零手写的持久化 **LSM-Tree KV 存储引擎** & 兼容 **Redis RESP2** TCP 服务器 | 写入 **`52K ops/s`**、SSTable 读 **`113K ops/s`**、布隆过滤器拦截率 **`99.80%`**（`577K ops/s`）、CRC32 WAL 崩溃截断恢复、19 项并发与崩溃测试 |

---

### 其他小工具
- **[win-auto-clicker](https://github.com/yunmmal/win-auto-clicker)** — 40 KB 零依赖 Windows 原生高精度鼠标连点器（Win32 `SendInput` + 全局热键 + 屏幕取点）。

---

### 工程方向与习惯
- **语言与平台**：C / C++ / C# (.NET) / Java 21 / 8051 & ARM 嵌入式开发
- **核心关注**：底层通信协议栈、无锁并发与实时波形渲染、存储引擎（WAL / SkipList / SSTable / Bloom Filter / Compaction）、确定性故障注入测试与性能 Benchmark
- **CI / CD**：所有核心项目均配备 GitHub Actions 自动化编译、测试、基准验证与 Release 自动发布
