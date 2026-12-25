# Hi, I'm yunmmal 👋

专注 **嵌入式系统工具链、实时信号处理上位机、底层存储引擎与高性能系统开发**。偏好零第三方依赖、高可靠、可压测复现的硬核工程实现。

---

### 核心开源项目（Featured Projects）

| 项目 | 技术栈 | 一句话简介 | 关键工程指标 |
| :--- | :--- | :--- | :--- |
| **[STC51Flasher](https://github.com/yunmmal/STC51Flasher)** | `C#` `.NET 4.8` `Win32` | 零依赖 STC 8051 / STC32 串口 ISP **GUI + CLI 双端**烧录工具链 | **5 大协议族 / 108 款芯片**（含 STC32G 24-bit 寻址）、CH340G 防倒灌冷启动、故障注入重传、**39 项**自动化测试 |
| **[SerialScope](https://github.com/yunmmal/SerialScope)** | `C#` `DSP` `GDI+` | 60 FPS 嵌入式多通道串口波形示波器、协议解析仪 & 实时 FFT 分析器 | 无锁 SPSC 队列 **`6.9 GB/s`**、百万点 LTTB 降采样 **`1.98 ms`**、4096 点 Radix-2 FFT **`0.27 ms`**、26 项并发与 DSP 测试 |
| **[LogiKV](https://github.com/yunmmal/LogiKV)** | `Java 21` `NIO` `Virtual Threads` | 从零手写的持久化 **LSM-Tree 存储引擎** & 兼容 **Redis RESP2** TCP 服务器 | 写入 **`52K ops/s`**、SSTable 读 **`113K ops/s`**、布隆过滤器拦截率 **`99.80%`**（`577K ops/s`）、CRC32 WAL 崩溃恢复、19 项测试 |

---

### 其他小工具
- **[win-auto-clicker](https://github.com/yunmmal/win-auto-clicker)** — 40 KB 零依赖 Windows 原生高精度鼠标连点器（Win32 `SendInput` + 全局热键 + 屏幕取点）。

---

### 技术兴趣与工程习惯
- **语言与平台**：C / C++ / C# (.NET) / Java 21 / 8051 & ARM 嵌入式开发
- **核心关注**：底层通信协议栈、无锁并发与实时渲染、存储引擎（WAL / SkipList / SSTable / Bloom Filter / Compaction）、确定性故障注入测试与性能 Benchmark
- **CI / CD**：所有核心项目均配备 GitHub Actions 自动化编译、测试、基准验证与 Release 自动发布
