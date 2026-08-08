<div align="center">

# Lumenmap

**高性能内网资产测绘引擎**

*纯 Rust · 只发现，不攻击*

</div>

---

> **公众号：** 微信公众号「Yofune安全研究」（欢迎关注）

Lumenmap 采用 Rust 语言研发，专为复杂内网环境下的资产梳理与服务识别设计。项目注重扫描效能与稳定性，具备高并发探测、自适应拥塞控制与低资源消耗特性，帮助安全从业者与管理员快速构建内网资产全景。

**English version: [README_EN.md](./README_EN.md)**

---

## 🎯 这是什么

Lumenmap 是一个**纯测绘**网络扫描器：发现主机、探测端口、识别服务与 Web 指纹——仅此而已。没有漏洞利用、没有爆破、没有默认凭据尝试、没有漏洞扫描。当你需要快速回答「这个网络上有什么？」时，你需要的工具就是它。

**扫描流程：** 主机存活判断 → 端口快速探测 → 服务 Banner 识别 → Web 资产与指纹分析

### 为什么用 Rust

干净。快。

---

## ✨ 功能特性

### 扫描引擎

| 功能 | 说明 |
|------|------|
| **双引擎** | TCP 全连接（默认，全平台）+ Raw 半连接 SYN（Linux/macOS/FreeBSD，需 root） |
| **自适应并发** | Tokio 多线程运行时 + 有界队列；丢包或高 RTT 时自动降速 |
| **速率控制** | 可选 `--rate` PPS 上限；`balanced` 默认限速 400/s，`loud` 解除限速 |
| **IP×端口打乱** | 二维随机化扫描顺序，可选 `--seed` 实现可复现 |
| **断点续扫** | 中断后自动从 checkpoint 恢复；`--fresh` 强制全量重扫 |
| **差分扫描** | 对比两次扫描结果，高亮新增/关闭的端口 |

### 服务识别

| 功能 | 数量/说明 |
|------|-----------|
| **TCP 协议探针** | 28 个内置探针：SSH、HTTP(S)、MySQL、PostgreSQL、Redis、FTP、SMTP、MongoDB、MSSQL、RDP、VNC、Elasticsearch 等 |
| **UDP 协议载荷** | ~50 种协议专用探针：DNS、NTP、SNMP、NetBIOS、mDNS、SIP、SSDP、CoAP、MQTT、IPMI、IKE、Kerberos、Memcached 等 |
| **深度识别** (`--deep`) | 对低置信度开端口二次发起多协议探针——更准，但更慢 |
| **Banner 识别** | 每个开端口自动抓取，提取版本与产品信息 |

### Web 指纹

| 功能 | 说明 |
|------|------|
| **网页标题** | HTTP/HTTPS 页面标题自动提取 |
| **产品指纹** | 外置 `fingerprints.json`——**2.8 MB，12 万+ 条规则**，通过 aho-corasick + regex 匹配（header / body / title / favicon） |
| **Favicon 哈希** | Murmur3 哈希（兼容 FOFA/Shodan），与指纹库匹配 |
| **TLS 证书** | CN / 颁发者 / SAN / 到期时间，通过内置 DER 解析器提取（无 `x509-parser` 依赖） |
| **重定向跟随** | 最多 3 跳，支持 http→https 升级 |
| **自签 TLS** | 默认接受（内网测绘场景）；`--verify-tls` 严格校验 |

### TCP/IP 协议栈指纹

| 功能 | 说明 |
|------|------|
| **操作系统探测** | 通过 TCP 选项（MSS、窗口缩放、TTL 归一化）、窗口大小、选项顺序 → 推测操作系统 |
| **协议栈拟态** | `--os-tcp-profile` 模拟特定操作系统的 TCP 协议栈特征 |

### 输出与报告

| 格式 | 参数 |
|------|------|
| JSON | `-o report.json` |
| Markdown | `--md report.md` |
| CSV | `--csv report.csv` |
| HTML（可视化） | `--html report.html` |
| JSONL（流式） | `--jsonl stream.jsonl` |
| stdout JSON | `--json` |

### 网络

| 功能 | 说明 |
|------|------|
| **代理** | 支持 SOCKS5 和 HTTP 代理（`--proxy socks5://host:port`） |
| **连接池** | 同主机 HTTP 探针 keep-alive 复用；TLS 不入池 |
| **随机 UA** | Web 探针默认开启随机 User-Agent |
| **主机发现** | ICMP Ping + 常见端口探测；`--no-ping` 跳过 |

---

## 🚀 快速上手

```bash
# 扫网段——90% 场景就这一条
lumenmap 192.168.1.0/24

# 指定端口 + JSON 报告
lumenmap 10.0.0.1 -p 80,443,8080 -o report.json

# 极速全端口：激进模式 + 高并发
lumenmap 192.168.1.0/24 -p 1-65535 --profile loud -c 2000 -T 300

# 从文件批量导入 + 深度指纹
lumenmap -L hosts.txt -p top --deep --md report.md --csv report.csv

# 走代理
lumenmap 10.0.0.1 --proxy socks5://127.0.0.1:1080

# UDP 扫描
lumenmap 10.0.0.1 --udp -p 53,161,123

# 差分对比
lumenmap 10.0.0.1 -p top --diff baseline.json -o current.json
```

---

## 📦 安装

### 预编译二进制

从 [Releases](../../releases) 页面下载对应平台的压缩包：

| 平台 | Target | 说明 |
|------|--------|------|
| **Linux x86_64** | `x86_64-unknown-linux-musl` | 完全静态链接，无 libc 依赖。包含 Raw SYN 引擎。 |
| **macOS ARM64** | `aarch64-apple-darwin` | Apple Silicon 原生。 |
| **Windows x86_64** | `x86_64-pc-windows-gnu` | 连接引擎 + 完整指纹。Windows 不支持 Raw SYN。 |

> **重要：** 解压后请将 `fingerprints.json` 放在 `lumenmap` 同目录。查找顺序：
> 1. `--rules <路径>`（显式指定）
> 2. 可执行文件同目录
> 3. 当前工作目录
>
> 找不到时提示缺少文件并跳过产品指纹——但网页**标题仍会抓取**。

---

## 📖 参数参考

```
目标
  lumenmap <TARGET>              位置参数：IP / 域名 / CIDR（空格分隔多个）
  -t, --target <HOST>            同位置参数
  -L, --list <FILE>              从文件读取目标列表（每行一个）
      --exclude <HOSTS>          排除 IP/CIDR（逗号分隔）
      --exclude-ports <PORTS>    排除端口（逗号分隔）

端口与超时
  -p, --ports <SPEC>             top | 80,443,8080 | 1-65535  [默认: top]
  -c, --concurrency <N>          并发工作池大小                 [默认: 300]
  -T, --timeout <MS>             单探针超时（毫秒）             [默认: 1500]
      --profile <P>              balanced | loud               [默认: balanced]
      --rate <PPS>               发包速率上限（0=不限速）

引擎
      --engine <E>               connect | raw | auto           [默认: connect]
      --deep                     开启 L2 深度识别
      --udp                      UDP 扫描模式

行为开关（全部默认开启）
      --no-ping                  跳过主机存活探测（别名: --pn）
      --no-banner                关闭服务 Banner 识别
      --no-web                   关闭网页标题与指纹提取
      --fresh                    不从断点恢复（别名: --no-resume）
      --verify-tls               严格校验 TLS 证书（默认接受自签）

输出
  -o, --output <FILE>            JSON 报告
      --md <FILE>                Markdown 报告
      --csv <FILE>               CSV 报告
      --html <FILE>              HTML 可视化报告
  -q, --quiet                    安静模式（隐藏 UI 与进度）

代理与指纹
      --proxy <URL>              socks5://[user:pass@]host:port 或 http://...
      --rules <FILE>             外置 Web 产品指纹规则文件
```

### `--deep` 深度识别

```text
普通（默认）
  端口 OPEN ──► 连一次，做一轮服务识别（ProbeRegistry）──► 网页标题

加 --deep
  端口 OPEN ──► 上面那一轮照样做
              ──► 再对「认不准」的口：
                    · 再连一次，整套多协议识别
                    · 最多再试 3 种协议 probe
                    · 像网页的口再 GET 一页做关键词
```

| 场景 | 建议 |
|------|------|
| 大网段摸活、先出开放端口 | **不用开**（快） |
| 目标不多、要服务/产品尽量准 | **开** |
| 代理很慢 / 超时已经一堆 | 别开 |

---

## 🏗️ 架构

**14,100+ 行 Rust 代码 · 7 个模块 · 78 个测试**

| 模块 | 职责 |
|------|------|
| core | 类型定义、配置、扫描模型、策略 |
| sched | 调度器：打乱、限速、抖动 |
| net | 连接扫描引擎、主机发现、代理、UDP、断点续扫 |
| fp | 服务指纹：探针、Web 指纹、OS 探测、TLS |
| raw | Raw SYN 半连接引擎（Linux/macOS/FreeBSD） |
| ui | 流式界面：Banner、进度、结果面板 |
| cli | 二进制入口、参数解析、报告导出 |

### 设计原则

1. **纯测绘，不攻击。** 发现主机、端口、服务、Web 资产。永远不做漏洞利用、爆破、PoC、凭据测试。
2. **纯 Rust，不走捷径。** 每个协议探针都是手写的字节级 Rust 代码。不嵌入 nmap，不 shell-out，无 C 依赖（raw socket 的 `libc` 除外）。
3. **单一构建。** 一个完整二进制——不分 min/full/企业版。
4. **最小依赖。** `tokio`（异步）、`rustls`（TLS）、`regex` + `aho-corasick`（指纹）、`clap`（CLI）。无 `reqwest`、无 `openssl-sys`、无 `libpcap`。
5. **极致体积。** fat LTO + `opt-level=z` + 符号裁剪 + 死代码消除 → 未压缩 ~2 MB。

---

## 📊 体积说明

`opt-level=z` + fat LTO + `panic=abort` + 符号裁剪 + 死代码消除：

| 构建 | 体积 | 内容 |
|------|------|------|
| default | ~2.0 MB | UI + TLS web + 连接 + 代理 + 全部探针 |
| `--features raw` / `full` | ~2.1 MB | + Raw SYN 半连接引擎 |
| `--no-default-features` | ~1.9 MB | 无 Stream UI |
| UPX（`--best --lzma`） | ~950 KB | 压缩后；功能不变 |

> `fingerprints.json` **外置**——不会撑大二进制。

诚实下限：只要链入 rustls + ring + tokio + regex（HTTPS + 异步 + Web 指纹正则），未 UPX 裸体积很难再压到远小于 ~1.8–2.0 MB。

---

## 🔒 安全与声明

Lumenmap 是**只发现**工具。所有操作均为只读：TCP 连接、Banner 读取、协议握手、HTTP GET。它**不会**：
- 尝试默认凭据
- 发送漏洞利用载荷
- 执行漏洞扫描
- 修改任何目标系统

**请仅在您拥有或已获授权的网络上使用。**

---

## 📄 许可证

本软件为**源码可见，但非开源**。具体条款见 [LICENSE](./LICENSE)。

保留所有权利。未经授权禁止再分发或商业使用。

---

<div align="center">

**微信公众号：Yofune安全研究**

*Lumenmap · 高性能内网资产测绘引擎*

</div>
