# Oracle-Clash-Config

[![Version](https://img.shields.io/badge/Version-v1.1.0-2563eb?style=flat-square)](./CHANGELOG.md)
[![Mihomo](https://img.shields.io/badge/Mihomo-%E2%89%A5%20v1.19.33-059669?style=flat-square)](https://github.com/MetaCubeX/mihomo)
[![License](https://img.shields.io/badge/License-MIT-slate?style=flat-square)](./LICENSE)
[![Validate Mihomo Config](https://github.com/li5bo5/Oracle-Clash-Config/actions/workflows/validate-config.yml/badge.svg)](https://github.com/li5bo5/Oracle-Clash-Config/actions/workflows/validate-config.yml)

面向 **Oracle Cloud（甲骨文云 1 ARM + 4 AMD 双区域 10 节点双栈集群）** 的 **Mihomo 三端通用防泄露配置模板**、离线防呆门禁脚本与完整部署实战指南。

**一份 [`Oracle.yaml`](./Oracle.yaml) 直接通用于三端（另附 iPhone Shadowrocket 并行套件）：**
* **Windows 11**：`Clash Verge Rev`
* **iPhone**：`Clash`（App Store 原生开源客户端 [ProjectClash/Clash-Client](https://github.com/ProjectClash/Clash-Client)）；另提供 **[Shadowrocket (`v2.2.93+`) 专属并行方案](./Shadowrocket/)**
* **Android**：`FlClash`（[concord-net/FlClash](https://github.com/concord-net/FlClash)）

---

## 核心优点与防“谷歌送中”机制

### 1. 四层立体防“谷歌送中”与固定 IP 养号隔离

* **① 物理节点隔离，不搞全节点自动测速跳 IP：** `Google-US` 采用手动 `select` 默认锁死美西固定独享原生节点（`ARM-PHX-IPv4`），同时承载 Google 全系、Antigravity 与海外 AI；日常杂项组 `Default-Proxy` 走新加坡并**物理剔除 `ARM-PHX` 与 `AMD1-PHX`**，防止日常刷网页、下载拖垮或污染 Google 专线 IP 信誉。
* **② 入口双栈灾备，落地出口 IP 恒定唯一：** 服务端 Xray `direct` 出站强制 `UseIPv4`。哪怕晚高峰手动切到 `ARM-PHX-IPv6` 备用入口接入，访问 Google 时看到的出口依然是同一台机器的固定 IPv4，不会触发跨地区/跨 IP 段重新定区。
* **③ 切断 DNS 隐性串扰通道：** 海外默认 DoH 使用显式绑定 `#Default-Proxy` 的 `1.1.1.1` / `9.9.9.9`，**刻意弃用 `8.8.8.8`**，避免日常杂项域名和 `HTTPS`（Type 65）DNS 查询命中 `google_ip` 后串扰 `ARM-PHX` 养号专线。
* **④ 主动拦截位置历史探测与进程保底：** 在规则层直接 `REJECT` `locationhistory.googleapis.com` 与 `localservices.googleapis.com` 位置历史/本地服务探测域名；通过前置拦截公网 TCP/UDP STUN 防止 WebRTC 漏出真实宽带公网 IP；并将 Windows 端 Antigravity 全部三个核心进程（`Antigravity.exe` / `AgyKit.exe` / `language_server.exe`）死锁在 `Google-US`。

> **配套边界提醒：** 上述四层已在**网络与分流层**做到闭环，但手机端 App 仍可通过系统 GPS / Wi-Fi BSSID / 基站获取物理定位，因此在 iPhone / Android 上仍需配合将 Google / YouTube / Maps / Chrome 定位权限设为 **永不允许**，并在 Google 账号设置中关闭 **时间轴（位置记录）**。

### 2. 全链路防泄露闭环（DNS / WebRTC / QUIC / NTP 四重兜底）

* **DNS 零泄露：** 开启 `tun.strict-route: true`（Windows 下通过 WFP 阻断 SMHNR 多宿主并发查询逃逸至物理网卡运营商 DNS）、同时劫持 UDP `any:53` 与 `tcp://any:53`；开启 `respect-rules: true` 使国外域名 DNS 也经代理发出，国内 `nameserver-policy` 与引导 DNS 全部显式绑定 `#DIRECT`。
* **精准封堵 TCP/UDP WebRTC STUN：** 在 `cn_ip` 之前前置 `REJECT` `3478`/`3479`/`5349`、UDP `19302` 及精确域名正则 `DOMAIN-REGEX,(^|\.)stuns?([0-9]+|-[0-9a-z-]+)?\.`，彻底堵死国内外网页 STUN 探测（收紧正则零误伤 `stunning.com` 等正常站点，同时保留 TURN 不影响 Teams / Meet 通话）。
* **精准海外 QUIC 拦截与 NTP 防死锁：** 仅对非国内、非内网的海外 UDP 443 执行 `REJECT`，强制回退 TCP 走 VLESS-Reality 而不误伤国内 App；前置放行 `UDP 123`（NTP）直连，杜绝时钟偏差导致“Reality 握手失败 ↔ NTP 走代理不通”死锁。

### 3. 后量子安全传输与零公网面板暴露

* 全集群公网安全列表收敛至仅开 `TCP 22` 与 `TCP 443`，放弃易受运营商 UDP QoS 断流的协议与高暴露风险的公网 Sub-Store 订阅面板。
* 全量节点统一启用后量子混合密钥交换参数 `support-x25519mlkem768: true` 与单节点 `client-fingerprint: chrome`，原生兼容服务端 Xray `26.10.21+`。

### 4. 微软与海外高校教育邮箱（Entra ID）无痛分流

* 采用 **“大规则集兜底 + 大流量前置直连排除 + 高校 SSO 补全”** 策略：微软联网探测（`msftconnecttest`）、世纪互联与微软国内 CDN（`microsoft@cn`）、Windows 更新与商店下载全部提前直连跑满本地宽带；登录与 `.edu` 单点登录（含 Duo / Okta）统一锁入美西 `Microsoft-US`，避免认证跨区跳转被高校地理围栏风控，同时与 GitHub 主站/Xbox 解耦隔离。

### 5. 一份配置零冲突通吃三端 + 移动端续航与 50MB 内存优化

* 单一 `Oracle.yaml v1.0.0` 直接通用于 Windows 11（`Clash Verge Rev`）、iPhone（`Clash`）与 Android（`FlClash`），彻底告别多份配置维护漂移（Windows `.exe` 进程规则在 iOS 上由内核自动 `find-process-mode: off` 无害忽略）。
* 全配置设 `tcp-concurrent: false`、`keep-alive-idle: 600` 并采用二进制 `.mrs` 规则集，大幅压低 iOS 50MB PacketTunnel 内存峰值与锁屏唤醒耗电；补全 Apple `captive.apple.com` / `push.apple.com` 直连闭环与 `sniffer.skip-domain: +.local` 保护 AirDrop / Bonjour。

### 6. 轻量双源去广告（可随时单条放行防误杀）

* 独立设立 `AdBlock` 策略组（默认 `REJECT`），引入 MetaCubeX `category-ads-all.mrs` 与秋风 `AWAvenue-Ads-Rule-Clash.mrs` 双去广告规则集，并在规则中预留广告白名单位防误杀。

### 7. 工程化防呆门禁与局域网深度共存

* 自带 [`check_config.ps1`](./check_config.ps1)（5 项纯离线核对 + Mihomo `-t`）及 GitHub Actions 自动 CI，防止手改错位破坏防泄露护栏；原生兼顾 Windows WFP 严格路由下的跨网段 SMB 共享排除（`192.168.20.0/24`）与 Hyper-V 外部桥接双开 TUN。

---

## 仓库目录结构

```text
Oracle-Clash-Config/
├── .github/workflows/
│   └── validate-config.yml          # GitHub Actions CI：自动拉取 Mihomo 内核运行 5 项门禁与脱敏检查
├── docs/
│   ├── oracle-cluster-guide.md      # 完整 11 章甲骨文双栈集群搭建与全端客户端实战指南（含 ADR-01~11）
│   └── commands-and-templates.md    # 全流程可直接展开复制的命令与脱敏模板速查
├── Shadowrocket/
│   ├── README.md                    # iPhone Shadowrocket v2.2.93 实机导入与设置核对表
│   ├── Oracle.conf                  # Shadowrocket 专属分流配置（对齐 6 策略组物理隔离与防泄露，不含凭据）
│   └── 节点_批量导入.txt            # 10 条脱敏 RFC 双栈节点模板（替换凭据后一键批量导入）
├── Oracle.yaml                      # v1.0.0 三端通用配置模板（已脱敏，替换 proxies 凭据即用）
├── 分组.txt                         # 6 策略组真值基准文件（含 AdBlock）
├── 节点.txt                         # 10 条双栈 VLESS-Reality RFC 示例链接（供核对与 v2rayN 应急）
├── check_config.ps1                 # 本地一键离线防呆自检脚本
├── CHANGELOG.md                     # 版本变更记录
├── LICENSE                          # MIT License
└── .gitignore                       # 拦截本地私有副本、私钥、数据库与内核二进制
```

---

## 三步快速上手

### 1. 替换个人节点凭据（本地操作）
下载或克隆本仓库后，建议将自己的实盘配置另存为 `Oracle.local.yaml`（已被 `.gitignore` 忽略，防止误提交），修改 [`Oracle.yaml`](./Oracle.yaml) 与 [`节点.txt`](./节点.txt) 中的示例占位符：
* `proxies` 段各节点的 `server`（公网 IPv4 / IPv6）、`uuid`、`reality-opts.public-key`、`reality-opts.short-id`；
* 按需修改或删除 `tun.route-exclude-address` 中的跨网段共享网段（`192.168.20.0/24`）及 `fake-ip-filter` 中的 `"Share-PC"`；
* 如使用非 `.edu` 后缀的海外高校教育邮箱，可在 `Oracle.yaml` 规则第 4 节预留注释处取消注释并填入学校域名。

> **重要提醒**：`Oracle.yaml` 与 `节点.txt` 必须保持节点名、IP、UUID、SNI、公钥、`short-id`、`support-x25519mlkem768=true` 完全一致。

### 2. 运行离线自检脚本
在配置目录执行以下命令（纯本地运行，不连接任何远程服务器）：

```powershell
powershell -ExecutionPolicy Bypass -File .\check_config.ps1
```

脚本会依次检验：
1. Mihomo 内核 `-t` 语法校验（零错误零警告，自动查找本目录或 `Clash Verge` 安装目录内核）；
2. `节点.txt` 与 `Oracle.yaml` 10 条节点双向唯一与字段逐字匹配；
3. `分组.txt` 与 `Oracle.yaml` 6 个策略组一致性；
4. 55 条规则与 15 个 `.mrs` 规则集完整性（无未定义、无孤儿、无重复）；
5. 安全防泄露与养号隔离门禁（`allow-lan: false`、`strict-route: true`、`dns-hijack`、禁用 `8.8.8.8`、STUN/NTP/QUIC 规则顺序、`Default-Proxy` 剔除养号节点）。

### 3. 导入三端客户端并核对关键开关

| 平台与客户端 | 真实中文页面路径与必查参数 | 避坑重点 |
| --- | --- | --- |
| **Windows 11**<br>`Clash Verge Rev` | • `订阅` 导入并激活，`代理` 选 **规则**<br>• `设置 → 系统设置` 开启 **虚拟网卡模式**（服务模式）；齿轮弹窗设堆栈 `Mixed`、**严格路由 = 开**、`DNS 劫持 = any:53,tcp://any:53`、按需在 `排除自定义网段` 填跨网段共享段<br>• `设置 → 系统设置` **系统代理 = 关**<br>• `设置 → Clash 设置` **DNS 覆写 = 关**、**局域网连接 = 关**、**IPv6 = 开** | **严禁**在排除网段填入本机所在网段或 `192.168.0.0/16`；Chrome/Edge 关闭“使用安全 DNS”并限制 WebRTC 非代理 UDP |
| **iPhone**<br>`Clash` (`Clash-Client`) | • `首页` → 左上角配置胶囊 → **配置中心 → 导入文件** 激活<br>• `Oracle` 详情：**配置覆写 → 规则方案 = 原配置**，DNS/TUN/嗅探全不改<br>• `首页 → 出站模式 = 规则`；`代理` 核对 `Google-US` 锁 `ARM-PHX-IPv4`<br>• `更多 → 连接行为 → VPN` 8 项默认全关；`应用设置 → 客户端设置` 启用 **切换节点或模式时断开连接**、**仅统计代理流量**、**UDP 兜底 = 关**<br>• **模块**：`配置中心 → 模块` 免转换直导 `.sgmodule` / `.plugin` / `.stoverride` / `.conf` | 源码识别 `proxy: Default-Proxy` 后会在隧道连通后自动拉齐 15 个 `.mrs`；模块中的 `PROXY` 自动映射到 `Default-Proxy` **不会污染 `Google-US`**；iOS 端只按需开少量模块以守住 50MB 内存红线 |
| **iPhone（并行备选）**<br>`Shadowrocket` (`v2.2.93+`) | • 通过 [`Shadowrocket/节点_批量导入.txt`](./Shadowrocket/节点_批量导入.txt) 一次导入 10 节点（勿改名）→ 首页先连 **`AMD1-SIN-IPv4`** → 导入并启用 [`Shadowrocket/Oracle.conf`](./Shadowrocket/Oracle.conf)（确认 `规则集 URL` 为 **`10/10`** 绿勾）<br>• `首页`：**`全局路由 = 配置`**、**`连通性测试 = CONNECT`**、主单选点 **`AMD1-SIN-IPv4`**<br>• `配置 → Oracle.conf (i)`：`通用` 设 **`首选 IPv6 = 关`**（`启用 IPv6 = 开`）；`代理分组` 锁 `Google-US = ARM-PHX-IPv4`、`Microsoft-US = AMD2-PHX-IPv4`<br>• `设置`：`隧道 → UDP` 开启 **`禁用 STUN`**（`启用转发 = 开`）、`权限` 关闭 **`剪贴板`**、`更新` 刷新 **`GeoLite2 数据库`** | 首页主节点**严禁选 `ARM-PHX-IPv4`** 防模块 `PROXY` 串扰养号专线；采用 `DOMAIN-SET` + 秋风单广告 + `内存压力监测` 守住 50MB 红线；详参 [`Shadowrocket/README.md`](./Shadowrocket/README.md) |
| **Android**<br>`FlClash` | • `配置` → `+` → **文件** 导入激活，`仪表盘` 选 **规则**<br>• **`工具 → 访问控制`**：开启 → 选 **黑名单模式** → 勾选 **豆包、抖音、网银/支付、交管 12123、政务、地图、运营商 App** 保存<br>• `工具 → 进阶配置 → 网络`：**VPN = 开**、**系统代理 = 关**、**允许应用绕过VPN = 关**、**IPv6 = 开**、**DNS 劫持 = 开**、**栈模式 = mixed**；`DNS` / `虚拟网卡` 覆写全留空<br>• 系统层：**关闭“私人 DNS”**，电池优化设为 **无限制** | 内核原样加载配置（`127.0.0.1:1053` 非 Root 合法）；**切勿把 `connectivitycheck.gstatic.com` 改直连**（国产 ROM 探测已在 `cn_domain` 直连，原生 Android 须经 `Google-US` 返回 204 消除 Wi-Fi 感叹号） |

---

## 完整文档导航

* **[甲骨文云 1 ARM + 4 AMD 双栈代理集群部署与运维实战指南](./docs/oracle-cluster-guide.md)**：涵盖 VCN/IPv6、ARM 12G 调优、AMD Minimal 初始化与 Swap/CPU 配额防限速、3X-UI 本地回环隧道部署、Hyper-V 桥接双开 TUN、跨网段 SMB 共享共存及架构决策记录（`ADR-01` ~ `ADR-10`）。
* **[全流程命令与脱敏模板速查](./docs/commands-and-templates.md)**：按章节整理的交互式可折叠代码块，打开即可复制。
* **[版本变更日志](./CHANGELOG.md)**：查看各版本功能与安全特性演进。

---

## 免责声明与开源协议

* 本项目所有配置、IP 地址（RFC 5737 / RFC 3849 文档保留段）、UUID、公钥与脚本均为教学与个人合规网络架构研究示例，**不含任何可用节点与真实账号凭据**。
* 使用前请严格遵守当地法律法规及服务商使用条款。
* 基于 [MIT License](./LICENSE) 开源。
