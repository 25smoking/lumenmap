<div align="center">

# Lumenmap

**Fast & Lightweight Internal Network Recon Engine**

*Pure Rust · Discover Only · No Attacks*

</div>

---

> **公众号：** 微信公众号「Yofune安全研究」
>
> **定位：** 专注于内网资产快速识别与服务感知的 Rust 高性能网络扫描工具。采用 Rust 语言研发，专为复杂内网环境下的资产梳理与服务识别设计。项目注重扫描效能与稳定性，具备高并发探测、自适应拥塞控制与低资源消耗特性，帮助安全从业者与管理员快速构建内网资产全景。

**简体中文版请见 [README.md](./README.md)。**

---

## 🎯 What It Is

Lumenmap is a **pure-recon** network scanner. It discovers hosts, maps open ports, and identifies services & web fingerprints — nothing more. There is no exploitation, no brute force, no credential guessing, no vulnerability scanning. It is the tool you reach for when you need to answer *"what's on this network?"* fast.

**扫描流程：** 主机存活判断 → 端口快速探测 → 服务 Banner 识别 → Web 资产与指纹分析

### Why Rust

Clean. Fast.

---

## ✨ Features

### Scanning Engine

| Feature | Description |
|---------|-------------|
| **Dual engine** | TCP full-connect (default, all platforms) + raw half-open SYN (Linux/macOS/FreeBSD, requires root) |
| **Adaptive concurrency** | Tokio multi-thread runtime with bounded queues; auto-throttles under packet loss or high RTT |
| **Rate control** | Optional `--rate` PPS cap; `balanced` profile limits to 400 pps by default, `loud` uncapped |
| **IP×Port shuffle** | Two-dimensional randomized scan order with optional seed for reproducibility |
| **Checkpoint resume** | Interrupted scans resume automatically from `lumenmap-checkpoint.json`; `--fresh` to override |
| **Diff scanning** | Compare two reports to surface newly-opened / newly-closed ports |

### Service Identification

| Feature | Count / Detail |
|---------|----------------|
| **TCP protocol probes** | 28 built-in probes: SSH, HTTP(S), MySQL, PostgreSQL, Redis, FTP, SMTP, MongoDB, MSSQL, RDP, VNC, Elasticsearch, and more |
| **UDP service payloads** | ~50 protocol-specific probes: DNS, NTP, SNMP, NetBIOS, mDNS, SIP, SSDP, CoAP, MQTT, IPMI, IKE, Kerberos, Memcached, etc. |
| **Deep mode** (`--deep`) | Second-pass multi-protocol probing on low-confidence open ports — more accurate, slower |
| **Banner grabbing** | Automatic on every open port; extracts version & product info |

### Web Fingerprinting

| Feature | Description |
|---------|-------------|
| **Web titles** | HTTP/HTTPS page titles extracted automatically |
| **Product fingerprints** | External `fingerprints.json` — **2.8 MB, 120k+ rules** matched via aho-corasick + regex (header / body / title / favicon) |
| **Favicon hash** | Murmur3 hash (FOFA/Shodan-compatible) matched against fingerprint DB |
| **TLS certificates** | CN / Issuer / SAN / expiry extracted via in-crate DER walker (no `x509-parser` dependency) |
| **Redirect following** | Up to 3 hops, including http→https scheme upgrade |
| **Self-signed TLS** | Accepted by default (internal recon); `--verify-tls` for strict validation |

### TCP/IP Stack Fingerprinting

| Feature | Description |
|---------|-------------|
| **OS detection** | TCP options (MSS, window scale, TTL normalization), window sizes, and option ordering → OS guess |
| **OS profiles** | `--os-tcp-profile` to emulate specific OS TCP stacks for scan stealth |

### Output & Reporting

| Format | Flag |
|--------|------|
| JSON | `-o report.json` |
| Markdown | `--md report.md` |
| CSV | `--csv report.csv` |
| HTML (visual) | `--html report.html` |
| JSONL (streaming) | `--jsonl stream.jsonl` |
| stdout JSON | `--json` |

### Networking

| Feature | Description |
|---------|-------------|
| **Proxy** | SOCKS5 and HTTP proxy support (`--proxy socks5://host:port`) |
| **Connection pool** | Keep-alive pooling for same-host HTTP probes; TLS never pooled |
| **Random User-Agent** | On by default for web probes |
| **Host discovery** | ICMP ping + common-port probe; `--no-ping` to skip |

---

## 🚀 Quick Start

```bash
# Scan a subnet — the one-liner you'll use 90% of the time
lumenmap 192.168.1.0/24

# Specific ports + JSON report
lumenmap 10.0.0.1 -p 80,443,8080 -o report.json

# Full speed: all ports, aggressive profile, high concurrency
lumenmap 192.168.1.0/24 -p 1-65535 --profile loud -c 2000 -T 300

# Batch from file + deep fingerprinting
lumenmap -L hosts.txt -p top --deep --md report.md --csv report.csv

# Through a proxy
lumenmap 10.0.0.1 --proxy socks5://127.0.0.1:1080

# UDP scan
lumenmap 10.0.0.1 --udp -p 53,161,123

# Compare against a previous scan
lumenmap 10.0.0.1 -p top --diff baseline.json -o current.json
```

---

## 📦 Installation

### Pre-built Binaries

Download the latest release for your platform from the [Releases](../../releases) page:

| Platform | Target | Notes |
|----------|--------|-------|
| **Linux x86_64** | `x86_64-unknown-linux-musl` | Fully static, no libc dependency. Includes raw SYN engine. |
| **macOS ARM64** | `aarch64-apple-darwin` | Apple Silicon native. |
| **Windows x86_64** | `x86_64-pc-windows-gnu` | Connect engine + full fingerprinting. Raw SYN not available on Windows. |

> **Important:** Extract `fingerprints.json` alongside the binary. Lumenmap looks for it in:
> 1. `--rules <path>` (explicit)
> 2. Same directory as the executable
> 3. Current working directory
>
> Without it, product fingerprint matching is skipped — but web **titles** are still extracted.

---

## 📖 Usage Reference

### Core Options

```
TARGETS
  lumenmap <TARGET>              Positional: IP, domain, or CIDR (space-separated for multiple)
  -t, --target <HOST>            Same as positional
  -L, --list <FILE>              Read targets from file (one per line)
      --exclude <HOSTS>          Exclude IPs/CIDRs (comma-separated)
      --exclude-ports <PORTS>    Exclude ports (comma-separated)

PORTS & TIMING
  -p, --ports <SPEC>             top | 80,443,8080 | 1-65535  [default: top]
  -c, --concurrency <N>          Worker pool size             [default: 300]
  -T, --timeout <MS>             Per-probe timeout            [default: 1500]
      --profile <P>              balanced | loud              [default: balanced]
      --rate <PPS>               Max packets/sec (0 = unlimited)

ENGINE
      --engine <E>               connect | raw | auto         [default: connect]
      --deep                     Second-pass deep identification
      --udp                      UDP scan mode

BEHAVIOR (all ON by default)
      --no-ping                  Skip host discovery
      --no-banner                Skip service identification
      --no-web                   Skip web title + fingerprint
      --fresh                    Don't resume from checkpoint
      --verify-tls               Strict TLS validation (default: accept self-signed)

OUTPUT
  -o, --output <FILE>            JSON report
      --md <FILE>                Markdown report
      --csv <FILE>               CSV report
      --html <FILE>              HTML visual report
  -q, --quiet                    Suppress UI / progress

PROXY & FINGERPRINTS
      --proxy <URL>              socks5://[user:pass@]host:port or http://...
      --rules <FILE>             External fingerprint rules (fingerprints.json)
```

---

## 🏗️ Architecture

**14,100+ lines of Rust · 7 modules · 78 tests**

| Module | Responsibility |
|--------|---------------|
| core | Types, config, scan model, profiles |
| sched | Scheduler: shuffle, rate-limit, jitter |
| net | Connect-scan engine, host discovery, proxy, UDP, checkpoint |
| fp | Service fingerprinting: probes, web FP, OS detection, TLS |
| raw | Raw SYN half-open engine (Linux/macOS/FreeBSD) |
| ui | Stream UI: banner, progress, results board |
| cli | Binary entry point, arg parsing, report export |

### Design Principles

1. **Pure recon, no attacks.** Discover hosts, ports, services, web assets. No exploitation, brute force, PoC, or credential testing — ever.
2. **Pure Rust, no shortcuts.** Every protocol probe is hand-written byte-level Rust. No embedded nmap, no shell-out, no C dependencies (except `libc` for raw sockets).
3. **Single build.** One complete binary — no min/full/enterprise tiers.
4. **Minimal dependencies.** `tokio` (async), `rustls` (TLS), `regex` + `aho-corasick` (fingerprints), `clap` (CLI). No `reqwest`, no `openssl-sys`, no `libpcap`.
5. **Tiny by design.** Fat LTO + `opt-level=z` + symbol strip + dead-code elimination → ~2 MB uncompressed.

---

## 📊 Binary Sizes

Built with `opt-level=z` + fat LTO + `panic=abort` + symbol strip + dead-code stripping:

| Build | Size | Contents |
|-------|------|----------|
| default | ~2.0 MB | UI + TLS web + connect + proxy + all probes |
| `--features raw` / `full` | ~2.1 MB | + raw SYN half-open engine |
| `--no-default-features` | ~1.9 MB | No Stream UI |
| UPX (`--best --lzma`) | ~950 KB | Compressed; functionality unchanged |

> `fingerprints.json` is **external** — it never inflates the binary.

---

## 🔒 Security & Ethics

Lumenmap is a **discovery-only** tool. It performs read-only operations: TCP connects, banner reads, protocol handshakes, and HTTP GETs. It does **not**:
- Attempt default credentials
- Send exploit payloads
- Perform vulnerability scanning
- Modify any target system

**Use only on networks you own or are authorized to assess.**

---

## 📄 License

This software is **source-available but not open-source**. See [LICENSE](./LICENSE) for terms.

All rights reserved. Unauthorized redistribution or commercial use is prohibited.

---

<div align="center">

**微信公众号：Yofune安全研究**

*Lumenmap · Fast & Lightweight Recon Engine*

</div>
