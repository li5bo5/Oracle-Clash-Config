# Oracle-Clash-Config

[![Version](https://img.shields.io/badge/Version-v1.0.0-2563eb?style=flat-square)](./CHANGELOG.md)
[![Mihomo](https://img.shields.io/badge/Mihomo-%E2%89%A5%20v1.19.33-059669?style=flat-square)](https://github.com/MetaCubeX/mihomo)
[![License](https://img.shields.io/badge/License-MIT-slate?style=flat-square)](./LICENSE)
[![Validate Mihomo Config](https://github.com/li5bo5/Oracle-Clash-Config/actions/workflows/validate-config.yml/badge.svg)](https://github.com/li5bo5/Oracle-Clash-Config/actions/workflows/validate-config.yml)

面向 **Oracle Cloud（甲骨文云 1 ARM + 4 AMD 双区域 10 节点双栈集群）** 的 **Mihomo 三端通用防泄露配置模板**、离线防呆门禁脚本与完整部署实战指南。

**一份 [`Oracle.yaml`](./Oracle.yaml) 直接通用于三端：**
* **Windows 11**：`Clash Verge Rev`
* **iPhone**：`Clash`（App Store 原生开源客户端 [ProjectClash/Clash-Client](https://github.com/ProjectClash/Clash-Client)）
* **Android**：`FlClash`（[concord-net/FlClash](https://github.com/concord-net/FlClash)）

---

## 核心架构特性

* **双区域双栈 + 固定 IP 养号隔离：**
  * 5 台实例各提供原生 IPv4 + IPv6 共 10 条 **TCP 443 VLESS-Reality（后量子 `X25519MLKEM768`）** 节点；服务端 Xray `direct` 出站强制 `UseIPv4`，切到 `-IPv6` 备用入口仍保持同一出口 IP。
  * `Default-Proxy`（新加坡日常海外默认）**物理剔除 `ARM-PHX` 与 `AMD1-PHX`**，防止日常浏览污染 `Google-US` 养号专线；海外 DoH 使用绑定 `#Default-Proxy` 的 `1.1.1.1` / `9.9.9.9`，刻意弃用 `8.8.8.8` 切断 DNS 串扰。
* **6 大策略组 + 双去广告规则集：**
  * 策略组包含 `Default-Proxy`、`Telegram-SG`（懒加载 `url-test`）、`Microsoft-US`（微软与国际高校 `.edu` / Duo / Okta SSO）、`Google-US`（Google 全系 / Antigravity / 海外 AI）、`Domestic-Direct`、`AdBlock`（MetaCubeX `ads_meta` + 秋风 `ads_awavenue`）。
  * 共 **15 个 `.mrs` 二进制规则集、55 条分流规则**，兼顾拦截率与 iOS PacketTunnel 50MB 内存红线。
* **全链路 DNS / WebRTC / TUN 防泄露闭环：**
  * `tun.strict-route: true` + `dns-hijack: [any:53, tcp://any:53]` + `respect-rules: true`。
  * 顶部内联 8 条私有网段直连；`cn_ip` 之前前置拦截公网 TCP/UDP STUN（`3478` / `3479` / `5349` / UDP `19302` 及精确域名正则）防止暴露宽带公网 IP，同时前置放行 `UDP 123`（NTP）避免时钟偏差与 Reality 握手死锁。
  * 补齐 Apple Wi-Fi 认证门户 `captive.apple.com` 与 `push.apple.com` 直连闭环、`sniffer.skip-domain: +.local`（保护 AirDrop / Bonjour）、微软国内 CDN `microsoft_cn` 与系统更新 Fake-IP 豁免。
* **单一模板零冲突通用 + 离线自检门禁：**
  * Windows 特有的 3 条 `.exe` 进程规则在 iOS `Clash` 上会被内核自动强制 `find-process-mode: off` 并无害跳过；Android 通过 `FlClash` 访问控制黑名单物理排除国产 App，无需拆分维护多份 YAML。
  * 配套 [`check_config.ps1`](./check_config.ps1) 纯离线完成 Mihomo `-t` 内核语法、节点/分组双向一致性及防泄露安全断言。

---

## 仓库目录结构

```text
Oracle-Clash-Config/
├── .github/workflows/
│   └── validate-config.yml          # GitHub Actions CI：自动拉取 Mihomo 内核运行 5 项门禁与脱敏检查
├── docs/
│   ├── oracle-cluster-guide.md      # 完整 11 章甲骨文双栈集群搭建与三端客户端实战指南
│   └── commands-and-templates.md    # 全流程可直接展开复制的命令与脱敏模板速查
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
