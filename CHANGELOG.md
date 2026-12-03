# 更新日志（Changelog）

本项目遵循 [语义化版本（Semantic Versioning）](https://semver.org/lang/zh-CN/) 规范维护配置文件与配套工具。

## [1.1.0] - 2026-12-03

### 新增特性
* **iPhone `Shadowrocket v2.2.93+` 并行配置套件（[`Shadowrocket/`](./Shadowrocket/)）**：
  * 新增 [`Shadowrocket/Oracle.conf`](./Shadowrocket/Oracle.conf)：通过 `policy-regex-filter` 完整复刻 `Oracle.yaml` 的 6 策略组物理隔离与防谷歌送中架构（国内 DoH + 备用 `1.1.1.1`/`9.9.9.9` 禁用 `8.8.8.8`、STUN 阻断、NTP 直连、双段海外 QUIC `REJECT-NO-DROP` 拦截），并采用 `DOMAIN-SET` 加载 `ChinaMax_Domain.list` + 秋风轻量单广告守住 iOS 50MB 内存红线；
  * 新增脱敏 RFC 节点模板 [`Shadowrocket/节点_批量导入.txt`](./Shadowrocket/节点_批量导入.txt) 与实机设置说明 [`Shadowrocket/README.md`](./Shadowrocket/README.md)；
  * 同步将 `Shadowrocket v2.2.93` 实机菜单核对表与 **`ADR-11`** 增量沉淀至 [`docs/oracle-cluster-guide.md`](./docs/oracle-cluster-guide.md) 及 [`README.md`](./README.md)；
  * 更新 `.gitignore` 拦截本地私有 `.local.conf` / `.private.conf` 及录屏文件。

## [1.0.0] - 2026-11-30

### 新增与定型特性
* **三端单一通用配置 `Oracle.yaml v1.0.0`**：同一份配置通用于 Windows 11（`Clash Verge Rev`）、iPhone（`Clash` / `ProjectClash/Clash-Client`）与 Android（`FlClash`），避免多端拆分导致规则漂移。
* **双区域 10 节点双栈 + 后量子兼容**：5 台节点（`ARM-PHX`、`AMD1-PHX`、`AMD2-PHX`、`AMD1-SIN`、`AMD2-SIN`）各自导出 IPv4 与 IPv6，统一开启 `support-x25519mlkem768: true` 与单节点 `client-fingerprint: chrome`。
* **6 大策略组与养号物理隔离**：
  * 新增第 6 策略组 `AdBlock`（`REJECT` / `DIRECT` / `Default-Proxy`），集成 MetaCubeX `category-ads-all.mrs` 与秋风 `AWAvenue-Ads-Rule-Clash.mrs` 双去广告规则集（共 15 个 `.mrs`、55 条规则）；
  * `Default-Proxy` 剔除 `ARM-PHX` 与 `AMD1-PHX`，海外 DoH 使用 `1.1.1.1` / `9.9.9.9` 并绑定 `#Default-Proxy`（禁用 `8.8.8.8`），隔离 `Google-US` 养号专线。
* **全链路防泄露与三端兼容细节**：
  * 开启 `tun.strict-route: true`、`dns-hijack`（UDP + TCP `53`）与 `respect-rules: true`；
  * `cn_ip` 之前前置拦截公网 TCP/UDP STUN（`3478` / `3479` / `5349` / UDP `19302` 与 `stuns?...` 域名正则），并前置放行 `UDP 123`（NTP）防时钟偏差死锁；
  * 补齐 Apple `captive.apple.com` 与 `push.apple.com` 直连闭环、`sniffer.skip-domain: +.local`、以及 `microsoft_cn` 与 Windows 更新域名 Fake-IP 豁免；
  * 移除冗余非通用进程规则，仅保留 Windows 客户端的 3 条 Antigravity `.exe` 规则（iOS 内核自动 `find-process-mode: off` 无害跳过）。
* **工程化配套与自动化门禁**：
  * 提供离线 5 项门禁校验脚本 [`check_config.ps1`](./check_config.ps1) 与真值基准文件 [`分组.txt`](./分组.txt)、[`节点.txt`](./节点.txt)；
  * 补充完整实战手册 [`docs/oracle-cluster-guide.md`](./docs/oracle-cluster-guide.md) 与可折叠命令模板 [`docs/commands-and-templates.md`](./docs/commands-and-templates.md)；
  * 新增 GitHub Actions CI 工作流（`.github/workflows/validate-config.yml`），在 `windows-latest` 上自动拉取最新 Mihomo 内核运行 5 项校验及 RFC 脱敏 IP 检查。
