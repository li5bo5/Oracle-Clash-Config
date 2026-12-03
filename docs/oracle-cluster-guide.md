# 甲骨文云（Oracle Cloud）1 ARM + 4 AMD 双栈代理集群：配置与运维实战指南

> [!NOTE]
> 本文档基于甲骨文云永久免费额度（Always Free）生产环境实测整理，涵盖双区域 5 实例原生 IPv4/IPv6 双栈搭建、系统调优保活、3X-UI（VLESS-Reality + 后量子密钥交换）部署，以及桌面端（Windows 11 `Clash Verge`）与移动端（iPhone `Clash` / Android `FlClash`）统一 **`Oracle.yaml v1.0.0`** 防泄露与固定 IP 养号分流方案。文中所有公网 IP、密钥路径、面板入口及 Bot Token 均已替换为示例占位符，按实际环境替换即可使用。

---

## 一、集群总览

### 1. 节点拓扑与架构设计

| 节点主机名 | 区域 | 规格与系统 | 公网 IPv4（示例） | 原生 IPv6（示例） | 面板本地映射 | Reality 伪装域名 (SNI) |
| --- | --- | --- | --- | --- | --- | --- |
| **ARM-PHX** | 美国凤凰城 | ARM 2 OCPU / 12G / Ubuntu 26.04.1 LTS（原厂完整版） | `203.0.113.10` | `2001:db8:100::10` | `11880` → `1188` | `www.vmware.com` |
| **AMD1-PHX** | 美国凤凰城 | E2.1.Micro 1/8 OCPU / 1G / Ubuntu 26.04 Minimal | `203.0.113.11` | `2001:db8:100::11` | `11881` → `1188` | `www.vmware.com` |
| **AMD2-PHX** | 美国凤凰城 | E2.1.Micro 1/8 OCPU / 1G / Ubuntu 26.04 Minimal | `203.0.113.12` | `2001:db8:100::12` | `11882` → `1188` | `www.vmware.com` |
| **AMD1-SIN** | 新加坡 | E2.1.Micro 1/8 OCPU / 1G / Ubuntu 26.04 Minimal | `198.51.100.21` | `2001:db8:200::21` | `11883` → `1188` | `www.python.org` |
| **AMD2-SIN** | 新加坡 | E2.1.Micro 1/8 OCPU / 1G / Ubuntu 26.04 Minimal | `198.51.100.22` | `2001:db8:200::22` | `11884` → `1188` | `www.python.org` |

* **双栈接入：** 5 台实例各绑定 1 个公网 IPv4 和 1 个 `/128` 原生 IPv6，共导出 **10 条节点**（5 条 IPv4 + 5 条 IPv6）。
* **极简端口暴露：** 全集群安全列表仅对公网开放 `TCP 22`（SSH 密钥登录与面板本地隧道）和 `TCP 443`（VLESS-Reality）。
* **DDNS 备注：** 若绑定了 `your-domain.duckdns.org` 等免费动态域名仅作备用，**切勿将其用作 Reality 的 SNI**（Reality 应使用机房同区域支持 TLS 1.3 与 H2 的大型公共站点域名）。

### 2. 网络与永久免费额度规划

| 区域 | VCN | 公共子网 | 实例 | 引导卷 |
| --- | --- | --- | --- | --- |
| 美国凤凰城 | `VCN-PHX` | `公共子网-VCN-PHX` | ARM-PHX、AMD1-PHX、AMD2-PHX | 各约 47~50 GB |
| 新加坡 | `VCN-SIN` | `公共子网-VCN-SIN` | AMD1-SIN、AMD2-SIN | 各约 47~50 GB |

* 每个租户每月免费享有前 3,000 个 OCPU 小时与 18,000 GB 小时（或按区域折算配额）用于 Ampere A1 计算实例，以及 2 台永久免费的 `VM.Standard.E2.1.Micro` 实例（跨账号/升级 PAYG 可灵活组合）。
* 块存储免费总额度为 200 GB（每台默认引导卷约 47~50 GB，部署时注意总容量控制在免费额度内）。
* 同一区域的实例共用一个 VCN 和一份默认安全列表，**改一次规则，同区域所有机器同时生效**。

### 3. 本地 SSH 密钥统一管理

全集群统一使用同一套 SSH 密钥对，彻底禁用密码登录：

* 公钥：`<你的密钥目录>/oci_master_ssh.pub`
* 私钥：`<你的密钥目录>/oci_global_ssh.key`
* 日常登录：`ssh -i <你的密钥目录>/oci_global_ssh.key root@<服务器IP>`

---

## 二、网络配置：VCN、IPv6 与安全列表

### 1. 用向导创建 VCN（每个区域各做一次）

1. 在控制台右上角确认当前区域（例如先选 Phoenix，再切换到 Singapore）。
2. 打开 `☰` → `网络 (Networking)` → `虚拟云网络 (Virtual cloud networks)`。
3. 点击 **【启动 VCN 向导】(Start VCN Wizard)**，不要直接点左侧的“创建虚拟云网络”。
4. 选择“创建具有互联网连接能力的 VCN”，启动向导。
5. 填写参数：
   * VCN 名称：`VCN-PHX` / `VCN-SIN`
   * IPv4 CIDR：保持默认 `10.0.0.0/16`
   * IPv6 前缀：**打开**“分配 Oracle 分配的 IPv6 /56 前缀”，“BYOIPv6 前缀”留空
   * 子网：公共子网 `10.0.0.0/24`，专用子网 `10.0.1.0/24`
6. 点击下一步并完成创建。

> 若 VCN 是早期创建的且当时未开启 IPv6：进入 VCN → `CIDR 块` → `添加 CIDR 块`，勾选“分配 Oracle 分配的 IPv6 前缀”即可补齐。

### 2. 给公共子网分配 IPv6 /64 前缀（必做）

VCN 拿到 `/56` 之后，必须再给公共子网切分一段 `/64`，否则创建实例时的 IPv6 分配开关会处于灰色不可选状态。

1. 进入 VCN 详情 → `子网 (Subnets)` → 点击公共子网。
2. 打开顶部 **【IP 管理】(IP Management)** 标签页 → 【IPv6 前缀】→ 【添加 IPv6 前缀】。
3. 在输入框中填入半角的 `00`（若左侧前缀末尾没有冒号则填 `00:`），确认添加。

### 3. 安全列表入站规则（两个区域最终生效的 7 条）

路径：VCN → `安全列表 (Security Lists)` → `Default Security List` → `入站规则 (Ingress Rules)`。出站规则保持默认全放行无需改动。

| # | 源 CIDR | 协议 | 目的端口 / 类型 | 用途 |
| --- | --- | --- | --- | --- |
| 1 | `0.0.0.0/0` | TCP | `22` | IPv4 SSH 登录与面板本地隧道 |
| 2 | `::/0` | TCP | `22` | IPv6 SSH 登录 |
| 3 | `0.0.0.0/0` | TCP | `443` | IPv4 VLESS-Reality |
| 4 | `::/0` | TCP | `443` | IPv6 VLESS-Reality |
| 5 | `0.0.0.0/0` | ICMP | 类型 `3, 4` | IPv4 路径 MTU 发现（必留，防分片黑洞） |
| 6 | `10.0.0.0/16` | ICMP | 类型 `3` | 内网路径 MTU 协商（必留） |
| 7 | `::/0` | IPv6-ICMP | 全部（留空） | IPv6 邻居发现与路径 MTU（必留） |

> [!IMPORTANT]
> 如果安全列表中残留早期测试的自定义高位 TCP/UDP 端口或 `::/0 所有协议` 放行规则，请及时清理删除，确保公网暴露面收敛至 22 与 443。

---

## 三、创建实例

每台机器的创建流程一致：在美西区创建 `ARM-PHX`、`AMD1-PHX`、`AMD2-PHX`；切换至亚太区后创建 `AMD1-SIN`、`AMD2-SIN`。

1. `计算 (Compute)` → `实例 (Instances)` → 【创建实例】。
2. 名称：使用大写、易辨认的角色主机名，例如 `AMD1-PHX`。
3. 可用性域（AD）：AMD 免费机型通常仅在特定 AD 有配额。若未显示绿色的 `Always Free-eligible` 标签，或创建时报错 `Out of host capacity`，切换另一个 AD 重试。
4. 映像和配置：
   * 映像：选择完整版 **Canonical Ubuntu**（带绿色免费标记）。1G 内存的 AMD 机器创建后会通过脚本一键重装为纯净 Minimal 版（见第五章）。
   * 配置：AMD 选 `虚拟机` → `特殊配置和上一代配置` → `VM.Standard.E2.1.Micro`；ARM 选 `Ampere A1`。
5. 网络：选择对应的 VCN 和公共子网；勾选“自动分配公共 IPv4 地址”；打开“从子网前缀分配 IPv6 地址”并选自动分配。
6. SSH 密钥：选择“上载公钥文件 (.pub)”，上传本地公钥 `oci_master_ssh.pub`。
7. 引导卷：保持默认大小（约 47~50 GB）。
8. 点击创建，记录分配到的公网 IPv4 和原生 IPv6 地址。

**已有实例补绑 IPv6：** 实例详情 → `附加的 VNIC` → 主 VNIC → `IPv6 地址` → `分配 IPv6 地址`（自动）。后续使用 DD/重装脚本重装系统后，DHCPv6 会自动重新获取该固定地址，无需再次绑定。

**双栈连通性验证：**
```bash
ip -6 addr show
curl -6 -s ifconfig.me
```

---

## 四、ARM-PHX：原厂系统净化、调优与保活

ARM 大内存实例直接保留原厂 Ubuntu 26.04.1 LTS 镜像，免重装净化调优即可。

### 1. 首次登录：开启 root 密钥登录

首次用默认用户登录：`ssh -i <私钥路径> ubuntu@<服务器IP>`，执行 `sudo -i` 切换 root：

```bash
hostnamectl set-hostname ARM-PHX
cp -f /home/ubuntu/.ssh/authorized_keys /root/.ssh/authorized_keys
sed -i 's/.*ssh-rsa/ssh-rsa/' /root/.ssh/authorized_keys
sed -i 's/.*ecdsa-/ecdsa-/' /root/.ssh/authorized_keys
sed -i 's/.*ssh-ed25519/ssh-ed25519/' /root/.ssh/authorized_keys
sed -i 's/^#*PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config
sed -i 's/^#*PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config
systemctl restart ssh
```

### 2. 清空系统自带的双栈防火墙（统一交由云端安全列表管控）

```bash
iptables -P INPUT ACCEPT && iptables -P FORWARD ACCEPT && iptables -P OUTPUT ACCEPT
iptables -F && iptables -X && iptables -t nat -F && iptables -t nat -X && iptables -t mangle -F && iptables -t mangle -X
ip6tables -P INPUT ACCEPT && ip6tables -P FORWARD ACCEPT && ip6tables -P OUTPUT ACCEPT
ip6tables -F && ip6tables -X
DEBIAN_FRONTEND=noninteractive apt-get update
DEBIAN_FRONTEND=noninteractive apt-get install -y iptables-persistent
netfilter-persistent save
```

> [!WARNING]
> 清空本机默认规则并交由甲骨文安全列表管控后，若在实例上用 Docker 部署自用 Web 服务，端口映射务必写成 `-p 127.0.0.1:本地端口:容器端口`（仅通过 SSH 隧道访问），切勿写成 `-p 端口:端口`；且在 Docker 运行期间不要再执行 `netfilter-persistent save`。

### 3. BBR + fq + 32MB TCP 缓冲区（12G 大内存跨洋高吞吐调优）

```bash
modprobe sch_fq && echo "sch_fq" > /etc/modules-load.d/fq.conf
cat << 'EOF' > /etc/sysctl.d/99-bbr-tuning.conf
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.core.rmem_max=33554432
net.core.wmem_max=33554432
net.ipv4.tcp_rmem=4096 87380 33554432
net.ipv4.tcp_wmem=4096 65536 33554432
EOF
sysctl --system
```

### 4. 时区、日志限额、DNS 锁定与 Docker 日志轮转

时区、journald 日志限额与公共 DNS 锁定步骤与第五章第 2 节第 4、5 步一致。若需安装 Docker，务必配置日志轮转防止占满磁盘：

```bash
curl -fsSL https://get.docker.com | bash
mkdir -p /etc/docker
cat << 'EOF' > /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
EOF
systemctl restart docker
```

### 5. 保活与自托管服务管理规范

* **实例保活：** 见第六章，ARM 实例需同时开启 CPU、内存与带宽保活（默认配额即可）。
* **自托管常驻服务规范：**

| 服务类型 | 推荐部署方式 | 端口安全要求 | 常用运维命令示例 |
| --- | --- | --- | --- |
| **自托管 Web 容器** | Docker Compose | 必须绑定 `-p 127.0.0.1:端口:端口` | `docker compose ps && docker compose logs --tail=50` |
| **定时任务脚本** | `systemd timer` | 无监听端口 | `systemctl list-timers` |
| **交互式长任务** | `screen` / `tmux` 后台会话 | 无监听端口 | `screen -r <会话名>`（退出保持后台：`Ctrl+A` 后按 `D`） |

---

## 五、4 台 AMD：重装 Minimal 与标准化初始化

### 1. 一键重装为 Ubuntu 26.04 Minimal（自动继承原 SSH 公钥）

甲骨文原厂镜像内置 `snapd` 与 `oracle-cloud-agent`，对 1G 内存的 `E2.1.Micro` 负担较重。重装为官方 Minimal 镜像后开机内存占用仅百余 MB。在 root 下执行（若为 `ubuntu` 用户先 `sudo -i`）：

```bash
PUB_KEY=$(head -n 1 /root/.ssh/authorized_keys /home/ubuntu/.ssh/authorized_keys 2>/dev/null | grep -E "^ssh-" | head -n 1)
echo "提取到的公钥: $PUB_KEY"
curl -fLO https://raw.githubusercontent.com/bin456789/reinstall/main/reinstall.sh || wget -O reinstall.sh https://raw.githubusercontent.com/bin456789/reinstall/main/reinstall.sh
bash reinstall.sh ubuntu 26.04 --minimal --ssh-key "$PUB_KEY"
```

* 提示 `Username:` 时直接回车（默认 root，自动写入原公钥并禁用密码登录）；提示 `Set SSH port` 时直接回车（保持 22）。随后执行 `reboot`，等待约 4 分钟。
* 重装完成后用 root 重新连接，分别设置主机名：

```bash
hostnamectl set-hostname AMD1-PHX && exec bash   # 凤凰城 1 号
hostnamectl set-hostname AMD2-PHX && exec bash   # 凤凰城 2 号
hostnamectl set-hostname AMD1-SIN && exec bash   # 新加坡 1 号
hostnamectl set-hostname AMD2-SIN && exec bash   # 新加坡 2 号
```

> Minimal 镜像默认无甲骨文原厂 iptables 拦截规则，也无 `snapd` 和 `oracle-cloud-agent`，无需再执行第四章的清空防火墙步骤。

### 2. 一体化初始化脚本（4 台 AMD 通用）

> [!IMPORTANT]
> Ubuntu 26.04 默认已不再读取 `/etc/sysctl.conf`。`vm.swappiness` 与 BBR 等内核参数必须写入 `/etc/sysctl.d/*.conf`，重启后才会持久生效。

```bash
# 1. 升级系统，补齐 Minimal 镜像缺少的基础工具
apt update && apt full-upgrade -y
apt install -y curl wget sudo unzip socat cron tar tzdata ca-certificates iptables vim

# 2. 创建 1G Swap（防止 1G 小内存突发 OOM）
if [ ! -f /swapfile ]; then
  fallocate -l 1G /swapfile || dd if=/dev/zero of=/swapfile bs=1M count=1024
  chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
  echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi

# 3. BBR + fq + swappiness=10（TCP 缓冲区保持默认，保护 1G 物理内存）
sed -i '/vm.swappiness/d' /etc/sysctl.conf 2>/dev/null
cat << 'EOF' > /etc/sysctl.d/99-bbr.conf
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
vm.swappiness=10
EOF
sysctl --system

# 4. 锁定公共 DNS（防止 DHCP 续期时重置回甲骨文内网 DNS）
systemctl disable --now systemd-resolved 2>/dev/null
chattr -i /etc/resolv.conf 2>/dev/null
rm -f /etc/resolv.conf
printf "nameserver 1.1.1.1\nnameserver 8.8.8.8\n" > /etc/resolv.conf
chattr +i /etc/resolv.conf

# 5. 统一时区；限制 journald 日志上限为 50MB 并立即压缩到 8MB
timedatectl set-timezone Asia/Shanghai
timedatectl set-ntp true
mkdir -p /etc/systemd/journald.conf.d
cat << 'EOF' > /etc/systemd/journald.conf.d/99-size.conf
[Journal]
SystemMaxUse=50M
SystemKeepFree=500M
MaxRetentionSec=7day
EOF
systemctl restart systemd-journald
journalctl --vacuum-size=8M

# 6. 确认双栈防火墙无 REJECT 规则
iptables -S INPUT && ip6tables -S INPUT
```

**核验命令：**
```bash
cat /proc/sys/vm/swappiness                # 应输出 10
swapon --show                              # 应显示 /swapfile 1024M
sysctl net.ipv4.tcp_congestion_control     # 应输出 bbr
```

---

## 六、保活（spiritLHLS oalive）

甲骨文免费版空闲回收判定条件：7 天内 CPU（第 95 百分位）、网络、内存（**内存仅对 A1/ARM 机型考核**）利用率均低于 20% 时，可能触发实例停机回收。

### 1. 安装步骤（5 台通用）

```bash
curl -L https://raw.githubusercontent.com/spiritLHLS/Oracle-server-keep-alive-script/main/oalive.sh -o oalive.sh
chmod +x oalive.sh && bash oalive.sh
```

交互选项参考：

| 脚本提示 | 推荐选择 |
| --- | --- |
| 选择操作 | `1`（安装或重装保活服务） |
| 更新包管理器缓存 | `y` |
| CPU 占用模式 | `1`（本机 POSIX 占用） |
| CPU 目标百分比 | ARM 回车默认；**AMD 填 `25`** |
| 是否启用内存占用 | `y`（ARM 必开；AMD 可开可不开） |
| 目标内存百分比 / 保持秒数 / 休息秒数 | 回车默认（`25` / `300` / `600`） |
| 是否启用带宽占用 | `y` |
| 带宽占用模式 | `2`（受控下载模式） |
| 是否自定义带宽参数 | 回车（默认 `N`） |

### 2. AMD 的 CPU 配额务必压回 25%

`E2.1.Micro` 属于**突发型实例**，硬件基线仅 1/8 OCPU，但系统识别为 2 线程，脚本默认可能设为 40%。若长期跑满 40% 高于基线，会被母机限制 CPU 积分导致晚高峰代理严重掉速。

```bash
# 查看当前配额
grep -E '^CPU_QUOTA_PERCENT|^MEMORY_TARGET_PERCENT' /etc/oalive/oalive.conf
# 强制压到 25% 并重启服务
sed -i 's/^CPU_QUOTA_PERCENT=.*/CPU_QUOTA_PERCENT=25/' /etc/oalive/oalive.conf
systemctl restart cpu-limit.service
# 验证生效
grep '^CPU_QUOTA_PERCENT' /etc/oalive/oalive.conf && systemctl is-active cpu-limit.service
```

可选优化：AMD 机型不考核内存利用率，可停用内存保活节省资源：`systemctl disable --now memory-limit.service`（**注意 ARM 机型切勿关闭**）。

> [!WARNING]
> 日后若再次运行 `bash oalive.sh` 选择重装，会覆盖 `/etc/oalive/oalive.conf`，重装后务必重新检查一次 `CPU_QUOTA_PERCENT`。

### 3. 运行状态确认与升级建议

执行 `bash oalive.sh`，确认 `CPU服务`、`内存服务`（ARM）、`带宽定时器` 均为 `active`。

> [!TIP]
> 最省心的防回收方案是将免费账号升级为 **PAYG（按量付费）**。只要计算与存储用量严格控制在永久免费额度内即 `0` 账单，且不再受空闲回收限制，可彻底停掉所有保活服务。升级后务必第一时间在控制台设置预算告警（例如 1 美元）。

---

## 七、3X-UI 部署与 10 条双栈节点

### 1. 安装并锁定本地回环监听

安装过程中：数据库选 `1`（SQLite），端口填 `1188`，跳过 SSL 选 `4` / `N`，**仅绑定回环地址输入 `y`**（不向公网暴露面板端口）。

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

统一初始化 5 台实例的面板凭据与安全根路径：

```bash
PANEL_USER='<你的面板用户名>'
PANEL_PASS='<你的强随机密码>'
PANEL_PATH='/<随机8位安全路径>/'
/usr/local/x-ui/x-ui setting -username "$PANEL_USER" -password "$PANEL_PASS" -port 1188 -listenIP 127.0.0.1 -webBasePath "$PANEL_PATH"
systemctl restart x-ui
```

安全核验：执行 `/usr/local/x-ui/x-ui setting -show` 与 `ss -tlnp | grep 1188`，确认仅监听在 `127.0.0.1:1188`。

### 2. SSH 本地端口转发同时管理 5 台面板

通过 SSH 本地隧道（`ssh -L 本地端口:127.0.0.1:1188 root@<IP>` 或终端工具隧道管理）映射至本地高位端口，避开 Windows 动态保留端口池冲突（`os error 10013`）：

| 主机 | 本地端口 → 远端回环 | 本地浏览器管理地址 |
| --- | --- | --- |
| ARM-PHX | `11880` → `127.0.0.1:1188` | `http://127.0.0.1:11880/<随机8位安全路径>/` |
| AMD1-PHX | `11881` → `127.0.0.1:1188` | `http://127.0.0.1:11881/<随机8位安全路径>/` |
| AMD2-PHX | `11882` → `127.0.0.1:1188` | `http://127.0.0.1:11882/<随机8位安全路径>/` |
| AMD1-SIN | `11883` → `127.0.0.1:1188` | `http://127.0.0.1:11883/<随机8位安全路径>/` |
| AMD2-SIN | `11884` → `127.0.0.1:1188` | `http://127.0.0.1:11884/<随机8位安全路径>/` |

### 3. 节点配置 SOP（3X-UI v3.11.0 / Xray 26.10.21+）

1. **关闭内置订阅服务：** `面板设置` → `订阅设置` → 关闭“启用订阅” → 保存并重启面板。用 `ss -tlpn | grep 2096` 确认无额外监听进程。
2. **出站强制 IPv4（防 Google 送中与锁死固定出口的关键）：** `Xray 配置` → `出站规则` → 编辑 `direct` → 域名策略改为 **`UseIPv4`** → 保存并重启 Xray。
   * **核心效果：** 客户端无论从该机器的 IPv4 还是 IPv6 入口接入，服务器访问目标网站时**一律只走原生 IPv4 出口**。例如当本地运营商晚高峰 IPv4 拥塞时，手动切到 `ARM-PHX-IPv6` 入口，对 Google 呈现的出口 IP 依然锁死在同一个 `203.0.113.10` 不变。
3. **创建 443 端口 VLESS-Reality 入站：**
   * 备注填主机名；协议 `vless`；监听 IP **留空**（自动同时监听 IPv4/IPv6 双栈）；端口 `443`；传输 `TCP (RAW)`；安全 `Reality`；uTLS 指纹 `chrome`。
   * 目标伪装网站（Dest / SNI）：美西 3 台可用 `www.vmware.com`，新加坡 2 台可用 `www.python.org`（亦可按机房实测替换为低延迟 TLS 1.3 大站）。
   * 点击【获取新证书】生成密钥对并刷新 ShortIds；`mldsa65 Seed` 留空。
   * 流量嗅探：启用，勾选 `HTTP`、`TLS`、`QUIC`（服务端未启用 FakeDNS，无需勾选 `FAKEDNS`）。
4. **添加客户端凭据：** 客户端 → 添加 → 备注填主机名 → 总流量 `0`（不限）→ 凭据中 `Flow` 务必选择 **`xtls-rprx-vision`** → 保存。

### 4. 导出 10 条双栈链接

因通过本地 SSH 隧道访问面板，直接复制出的分享链接地址会显示为 `127.0.0.1`，需手动替换为真实地址并存入本地 `节点.txt`：

* IPv4 节点：替换为 `@<公网IPv4>:443`，末尾备注改为 `#主机名-IPv4`（如 `#ARM-PHX-IPv4`）。
* IPv6 节点：替换为 `@[<原生IPv6>]:443`（**URI 中 IPv6 地址外层必须加方括号**），末尾备注改为 `#主机名-IPv6`。

### 5. Telegram 机器人定时备份与异常告警

建议每台实例配置独立 Bot，将数据库定时备份与状态通知推送至管理员私聊（配置前先在私聊窗口点击 `Start` 激活）：

* 路径 1：`面板设置` → `Telegram 机器人` → `常规` → 启用机器人 → 填入 Bot Token 与管理员数字 Chat ID `<你的Telegram数字ID>`。
* 路径 2：`面板设置` → `Telegram 机器人` → `通知` → 通知周期 `@weekly-每周`（自动推送 `x-ui.db` 备份）→ 开启事件通知：`Xray 核心`、`系统`、`安全`。

| 服务器 | 机器人用户名（示例） | Bot Token（占位符） |
| --- | --- | --- |
| ARM-PHX | `@Your_ARM_PHX_bot` | `<BotFather生成的Token_1>` |
| AMD1-PHX | `@Your_AMD1_PHX_bot` | `<BotFather生成的Token_2>` |
| AMD2-PHX | `@Your_AMD2_PHX_bot` | `<BotFather生成的Token_3>` |
| AMD1-SIN | `@Your_AMD1_SIN_bot` | `<BotFather生成的Token_4>` |
| AMD2-SIN | `@Your_AMD2_SIN_bot` | `<BotFather生成的Token_5>` |

---

## 八、客户端：本地 `Oracle.yaml v1.0.0` 分流与防泄露架构

客户端统一采用 **TCP 443 VLESS-Reality + 本地单一通用 `Oracle.yaml v1.0.0`（TUN + Fake-IP）**，不依赖 Hysteria2（防运营商 UDP QoS 断流）、不套 WARP、不建公网 Sub-Store 订阅转换面板。顶部标注语义版本号，**一份配置通用于 Windows 11（`Clash Verge`）、iPhone（`Clash`）与 Android（`FlClash`）三端**（iOS 内核会自动将 `find-process-mode` 强制为 `off` 并无害跳过 Windows `.exe` 进程规则），彻底避免拆成多份导致规则漂移。

### 1. 后量子密钥交换与新内核兼容性要点（必读）

* **Xray 后量子握手兼容：** 服务端 **Xray 26.10.21+** 的 Reality 默认启用后量子混合密钥交换 `X25519MLKEM768`。Mihomo 默认未开启此项，直接连接会报错 `REALITY authentication failed`。
  * 解决方法：在 `Oracle.yaml` 每个节点的 `reality-opts` 下显式加入 `support-x25519mlkem768: true`（内核需 Mihomo `≥ v1.19.33`）。
  * `v2rayN` 应急备用时：若用默认 Xray（26.10.21+）内核可直接导入 `节点.txt`（uTLS `chrome` 原生支持 ML-KEM）；若切为 Mihomo 内核，请直接导入完整 `Oracle.yaml` 作为自定义配置，勿依赖分享链接参数转换。
* **指纹字段变更：** 新版 Mihomo 已移除全局 `global-client-fingerprint`，改为在每个节点内单独声明 `client-fingerprint: chrome`。
* **YAML IPv6 格式：** YAML 节点的 `server` 字段填写**不带方括号**的纯 IPv6 字符串并用双引号包裹（如 `server: "2001:db8:100::10"`）。

### 2. 六大策略组与固定 IP 养号隔离

| 策略组 | 类型 | 成员编排（首位为默认锁定） | 承接流量范围 |
| --- | --- | --- | --- |
| **Default-Proxy** | `select` | AMD1-SIN-IPv4、AMD2-SIN-IPv4、AMD2-PHX-IPv4 及对应 v6 | GitHub 主站、X、Xbox、常规海外站点、`rule-providers` 更新及最终兜底 |
| **Telegram-SG** | `url-test`（900s，容差 100ms，lazy） | 新加坡 4 条双栈节点 | Telegram 域名与 IP 段（亚太低延迟自动优选） |
| **Microsoft-US** | `select` | AMD2-PHX-IPv4/v6、AMD1-PHX-IPv4/v6、DIRECT（末位排障用） | 微软账号与国际教育邮箱登录、Copilot、Office / Outlook / Teams / OneDrive / Bing、GitHub Copilot |
| **Google-US** | `select` | ARM-PHX-IPv4/v6、AMD1-PHX-IPv4/v6 | Google 全生态（Gemini / Gmail / YouTube）、Antigravity 全进程、海外 AI 合集（OpenAI / Claude / Cursor 等） |
| **Domestic-Direct** | `select` | DIRECT | 大陆域名与纯 IP、局域网、政务网、微软国内 CDN、Windows 更新与 Apple 门户/推送 |
| **AdBlock** | `select` | REJECT、DIRECT、Default-Proxy | 广告拦截（MetaCubeX `ads_meta` + 秋风 `ads_awavenue` 双规则集；误杀可在规则白名单位单条放行） |

* **命名与排序说明：** `Default-Proxy` 仅代表“常规海外默认出口”，并非 Clash 的全局（Global）模式；排在 `proxy-groups` 第 1 位仅方便客户端 UI 首页展示，**不影响 `rules` 自上而下的匹配优先级**。
* **严格养号隔离：** `Google-US` 与 `Microsoft-US` 均采用手动 `select` 而非自动测速，且 **`Default-Proxy` 中刻意剔除了 `ARM-PHX` 与 `AMD1-PHX`**，彻底杜绝日常杂项网页与 DNS 查询污染 Google 养号独享 IP。

### 3. 微软与海外高校 SSO 的分流策略

采用 **“大规则集兜底 + 无关大流量前置直连排除 + 高校 SSO 认证补全”**，避免纯域名白名单遗漏跳转接口：

| 匹配顺序 | 规则内容 | 目标策略组 |
| --- | --- | --- |
| ① | Windows 联网状态探测（`msftconnecttest.com`、`msftncsi.com`） | Domestic-Direct（防系统托盘误报无 Internet） |
| ② | `microsoft_cn`（`microsoft@cn` 规则集，含世纪互联及 `download.microsoft.com`、`officecdn.microsoft.com` 等国内 CDN） | Domestic-Direct（跑满本地宽带，不耗 VPS 流量） |
| ③ | Windows 更新与商店安装包（`windowsupdate.com`、`delivery.mp.microsoft.com`、`update.microsoft.com`） | Domestic-Direct |
| ④ | Xbox 游戏服务（`xbox` 规则集） | Default-Proxy |
| ⑤ | GitHub Copilot 三域名走 `Microsoft-US`；其余 GitHub 全站（`github` 规则集）走 `Default-Proxy` | 按职责分流 |
| ⑥ | 补全 `copilot.com`、`msftidentity.com` + 美国 `.edu` 门户及高校常用 SSO/MFA（`duosecurity.com`、`okta.com`、`oktacdn.com`） | Microsoft-US |
| ⑦ | `microsoft` 主规则集（涵盖 `microsoftonline.com`、`msauth.net`、`live.com`、`onedrive`、`bing`、`cloud.microsoft` 等全系） | Microsoft-US |

> [!NOTE]
> **海外高校教育邮箱（Entra ID）防掉区说明：**
> * 国际版高校教育邮箱登录 Microsoft 365 / Copilot 时，常从微软登录页跳转至学校自建 `.edu` 单点登录门户并触发 **Duo / Okta** 二步验证。将 `.edu`（不影响国内 `edu.cn` 直连）与 Duo/Okta 统一归入固定美西 IP 的 `Microsoft-US`，可避免认证中途落入新加坡 `Default-Proxy` 触发学校地理围栏风控。
> * 若使用非 `.edu` 后缀的海外高校邮箱（如 `.ac.uk`、`.edu.sg`、`.es`），只需在 `Oracle.yaml` 预留注释处填入对应学校主域名（欧洲区可同步放开 `okta-emea.com`）即可。

### 4. DNS 分流、WebRTC STUN 封堵与三端兼容细节

* **TUN + Fake-IP + Sniffer + 严格路由：** 开启 `strict-route: true`（Windows 下通过 WFP 防火墙阻断 SMHNR 多宿主并发 DNS 查询绕过 TUN 泄漏至物理网卡运营商 DNS）；`dns-hijack` 同时劫持 UDP `any:53` 与 `tcp://any:53`；`sniffer.skip-domain` 加入 `+.local` 保护 Apple Bonjour / AirDrop / 局域网发现不被嗅探改写目标。
* **纯净 DNS 链路隔离与 Fake-IP 对齐：**
  * 海外默认 `nameserver` 使用 `1.1.1.1` / `9.9.9.9` 纯 IP DoH 并显式绑定 `#Default-Proxy`（**刻意不用 `8.8.8.8`**，防止命中 `google_ip` 串扰 `ARM-PHX` 养号专线）。
  * `default-nameserver` 保留 `223.5.5.5` / `119.29.29.29` UDP 保底（防公共 Wi-Fi 封锁 DoT 853 导致国内解析瘫痪）。
  * `fake-ip-filter` 与 `nameserver-policy` / `rules` 严格对齐：除 `private`、`cn_domain` 外，同步包含 **`rule-set:microsoft_cn`**、3 个 Windows 更新域名、Apple 连通性门户 **`captive.apple.com`**、推送 `+.push.apple.com` 及校时域名 `time.asia.apple.com`，统一交由**显式绑定 `#DIRECT`** 的阿里 DoH 与 DNSPod DoH 解析，杜绝冷启动死锁或拿假 IP。
* **前置公网 WebRTC STUN 拦截与 NTP 物理直连：**
  * 在顶部 8 条私有网段纯 IP 直连之后、`RULE-SET,cn_ip,Domestic-Direct,no-resolve` **之前**，前置 `REJECT` 公网 TCP/UDP `3478`、`3479`、`5349`、UDP `19302` 及 `DOMAIN-REGEX,(^|\.)stuns?([0-9]+|-[0-9a-z-]+)?\.`（不限 TCP/UDP，精准拦截且零误伤 `stunning.com` 等正常英文网站）；同时前置放行 `UDP 123`（NTP）直连防时钟偏差死锁。
* **15 个 `.mrs` 规则集与 55 条规则：** 其中 14 个来自 `MetaCubeX/meta-rules-dat`（含 `ads_meta`），1 个秋风去广告 `AWAvenue-Ads-Rule-Clash.mrs`（`ads_awavenue`），均通过 `Default-Proxy` 自动更新；海外 UDP 443（QUIC）精准 `REJECT` 回退 TCP 走 Reality，末尾 `cn_ip`（不带 `no-resolve`）兜底长尾国内站点。

---

## 九、全平台客户端设置与排障（Clash Verge / Clash / Shadowrocket / FlClash）

### 1. Clash Verge Rev（Windows 11）必查设置

| 设置项 | 真实界面路径与推荐配置 | 原因与防坑要点 |
| --- | --- | --- |
| **内核版本** | `设置 → Clash 设置 → Clash 内核` 选 **Mihomo**（`≥ v1.19.33`） | 必须支持后量子 `support-x25519mlkem768` 与 `.mrs` 二进制规则集 |
| **出站模式** | `订阅` 导入 `Oracle.yaml` 激活；`代理` 页选 **规则（Rule）** | 切勿误开“全局（Global）”，否则会破坏国内直连与养号专线隔离 |
| **TUN 模式（虚拟网卡）** | `设置 → 系统设置` 开启 **虚拟网卡模式**（安装服务模式）；齿轮弹窗：`TUN 模式堆栈 = Mixed`、`严格路由 = 开启`、`自动设置全局路由 = 开启`、`自动选择流量出口接口 = 开启`、`DNS 模式 = Auto`、`DNS 劫持 = any:53,tcp://any:53` | Clash Verge 会用 UI 弹窗内的 TUN 设置覆写 YAML 的 `tun:` 段，务必在齿轮弹窗中手动开启严格路由并补齐 `tcp://any:53`，修改后重开一次 TUN 刷新路由 |
| **排除自定义网段** | 齿轮弹窗 `排除自定义网段`：按需仅填跨网段共享设备网段（如 `192.168.20.0/24`） | **严禁填入本机所在网段（如 `192.168.100.0/24`）或整个 `192.168.0.0/16`**，否则发往本机路由器网关的 DNS 会绕过 TUN 造成泄露 |
| **系统代理与双开禁止** | `设置 → 系统设置` **系统代理 = 关闭**；仅保留 Clash Verge 常驻，关闭其他代理软件自启 | 避免系统代理或双开 TUN 虚拟网卡互相套娃劫持引发握手失败与规则拉取超时 |
| **DNS 覆写与局域网** | `设置 → Clash 设置`：**DNS 覆写 = 关闭**、`局域网连接 = 关闭`、`IPv6 = 开启`、`统一延迟 = 开启`、`日志等级 = Warn`、`混合端口 = 7890` | 防止客户端 UI 强行覆盖 `Oracle.yaml` 中的 `respect-rules`、`fake-ip-filter`、`nameserver-policy` 与 `#Default-Proxy` |
| **浏览器配合（Chrome / Edge）** | ① **关闭“使用安全 DNS”**；② 防 WebRTC 设为 `Disable non-proxied UDP`（装扩展 **WebRTC Network Limiter** 或注册表 `WebRtcIPHandling = disable_non_proxied_udp`）；③ 可选关闭 `chrome://flags/#enable-quic` | 防止浏览器独立 DoH 绕过 Fake-IP，与 YAML 内置 STUN / QUIC 拦截规则形成双重保险 |
| **30 秒防泄露验真标准** | 外部浏览器打开 `https://ipleak.net` 与 `https://ip.skk.moe`（含 `/dns-exit-lookup`、`/stun`） | ① 国际 DNS 仅见新加坡 Cloudflare / Quad9，`0` 运营商 DNS；② WebRTC 无真实公网 IP；③ 常规海外显示新加坡 `198.51.100.21`、Google/AI 显示美西 `203.0.113.10`、国内直连 |

### 2. 宿主机与 Hyper-V 虚拟机双开 TUN 共存配置

当 Windows 宿主机与 Hyper-V 虚拟机需要各自独立运行 TUN 时，默认的 NAT `Default Switch` 会导致虚拟机流量被宿主机 TUN 二次劫持。最稳妥方案是**创建外部虚拟交换机（`External-Bridge`）改为二层桥接**：

1. 打开 **Hyper-V 管理器** → 右侧 **虚拟交换机管理器** → 新建 **外部 (External)** 虚拟交换机。
2. 命名为 `External-Bridge`，绑定宿主机当前联网的物理网卡，**勾选“允许管理操作系统共享此网络适配器”** 并确认（网络短暂闪断 2 秒即恢复）。
3. 右键虚拟机 → **设置** → **网络适配器** → 将虚拟交换机由 `Default Switch` 改为 `External-Bridge`。虚拟机将直接从路由器取得同网段独立局域网 IP，与宿主机 `strict-route: true` 完全隔离互不干扰（VMware / VirtualBox 同理选 **桥接模式 Bridged**）。

### 3. iPhone — Clash（`ProjectClash/Clash-Client`）必查设置与模块用法

> 已对照 GitHub `ProjectClash/Clash-Client`（iOS `v1.0.13`，内置 Mihomo `v1.19.34` 定制内核）源码逐行核实。新版默认直接读取单份 YAML 内的 `DNS`、`TUN`、`IPv6`、`域名嗅探`，导入后**切勿**再去配置详情页手工覆写。

| 页面路径（iPhone 中文版） | 逐项配置（依据源码真实路径） | 源码机制与防坑要点 |
| --- | --- | --- |
| **导入与防覆盖校验** | • `首页` → 左上角配置胶囊进 **配置中心** → **添加配置 → 导入文件** 选 `Oracle.yaml` 激活<br>• 点进 `Oracle` 详情页：**配置覆写 → 规则方案** 保持 **原配置**，**自定义规则 / 覆写脚本** 为空；下方 `DNS` / `TUN` / `域名嗅探` / `内核行为` 全保持原样 | 源码 `ProviderMaterializer` 识别 `rule-providers` 含 `proxy: Default-Proxy`，会在隧道连上后经代理自动拉齐 15 个 `.mrs`；iOS 锁定 `GOMAXPROCS=1`、`memconservative`、自动 `find-process-mode: off` 并无害跳过 `.exe` 规则 |
| **首页模式与选点** | • `首页 → 出站模式`：选 **规则**<br>• `首页 → 代理`：`Google-US` 锁首位 **`ARM-PHX-IPv4`**、`Default-Proxy` 选 **`AMD1-SIN-IPv4`**、`Microsoft-US` 选 **`AMD2-PHX-IPv4`**、`Domestic-Direct` 为 **`DIRECT`**、`AdBlock` 为 **`REJECT`**（`Telegram-SG` 自动测速） | `Google-US` 手动锁定不变 IP，`store-selected: true` 持久记忆 |
| **VPN 隧道开关**<br>（`更多 → 连接行为 → VPN`） | • **强制路由**：`关`（YAML 已开 `strict-route: true`）<br>• **包括所有网络**：`关`（**勿开**，源码警告更新 App 易致断网且阻断局域网）<br>• **包括本地网络 / APNs / 蜂窝服务**：`关`（置灰）<br>• **隐藏 VPN 图标 / HomeKit 兼容 / 排除 APNs 路由**：均保持 `关`（已开 `strict-route` 无需开 HomeKit，YAML 已直连 `push.apple.com`） | 8 项默认全关即与 `Oracle.yaml` 严丝合缝，同时确保 `192.168.20.0/24` 排除与系统推送/VoLTE 原生直通 |
| **按需连接**<br>（`更多 → 连接行为 → 按需连接`） | • **始终开启**：`关`（方便随时手关；主力养号机按需评估）<br>• **按需连接**：按需开启并加「任意网络 → 连接」<br>• **其他 → 睡眠时断开**：`关`（防锁屏重握手） | 控制切网与休眠重连行为，避免频繁断连重新触发风控 |
| **客户端设置**<br>（`更多 → 应用设置 → 客户端设置`） | • **切换节点或出站模式时断开连接**：`开`<br>• **UDP 兜底**：`关闭`（YAML 已内置海外 QUIC 443 拦截）<br>• **流量统计 → 仅统计代理流量**：`开`<br>• **下载身份 → 链接兼容性**：`Clash`；**证书库**：默认系统证书库；**延迟测试 URL**：留空默认 | 切节点时强制踢断旧连接防养号串 IP；仅统计代理流量排除直连干扰 |
| **系统层与内置验真** | ① 系统关闭 **iCloud 专用代理** 与 Safari 隐藏 IP；② Google 系 App 关定位防送中；③ 连接后直接用 **`工具 → DNS 查询`**（查 Google=Fake-IP、查 `captive.apple.com`=国内 DoH）、**`STUN 与 NAT`**、**`运行状况`** 验真 | 内置工具一步确认 DNS、防 STUN 泄露与 15 个规则集就绪状态 |

**「模块（Modules）」用法（路径：`首页 → 配置中心 → 模块`）：**

* **免转换兼容 4 类生态**：直接支持 Surge（`.sgmodule`）、Loon（`.plugin`）、Stash（`.stoverride`）与 Quantumult X（`.conf` / `.snippet`），支持规则、URL/Header/Body 重写、`http-response-jq` 与 JS 脚本。
* **两档开关**：仅用域名分流/去广告规则时保持 **HTTPS 解密 = 关**（零内存、免装证书）；需去 App 内置 HTTPS 接口广告或跑重写脚本时开启 **HTTPS 解密**，在 **`模块 → 证书`** 安装描述文件并于系统「关于本机 → 证书信任设置」完全信任 **Clash Module Certificate** 直至显示 **证书已就绪**。
* **防养号污染实锤**：源码 `ModuleRuleMapping` 会将模块出口常见的 `PROXY` 自动映射到配置第 1 组 **`Default-Proxy`**，不会污染 `Google-US`；iOS 上仅按需开启少量刚需 App 的模块，以守住 50MB 内存红线。

### 4. iPhone — Shadowrocket（`v2.2.93`）实机配置与设置（并行备选）

> 已按 iPhone 实机 **Shadowrocket `v2.2.93`** 中文界面逐页核对。因 Shadowrocket 使用 Surge 风格 `.conf` 引擎、不支持 Mihomo `.mrs` 二进制规则集，本方案独立维护于 [`Shadowrocket/`](../Shadowrocket/) 目录（`节点_批量导入.txt` + `Oracle.conf`），通过正则分组与纯文本/前缀树规则集复刻 6 策略组物理隔离与防泄露闭环。

* **配套文件与导入 SOP：**
  1. **批量导入 10 条双栈节点**：在本地将 `Shadowrocket/节点_批量导入.txt` 中的 RFC 示例凭据替换为真实节点参数后，全选复制（或经「文件」App 共享给 Shadowrocket）一次性导入首页，**严禁修改 10 个节点名**（策略组 `policy-regex-filter` 全靠标准节点名精确隔离）。链接中的 `support-x25519mlkem768=true` 会被自动忽略，实机 `v2.2.93` + `fp=chrome` 与服务端 Xray `26.10.21+` 握手正常。
  2. **先连代理再激活配置**：首页先选中 `AMD1-SIN-IPv4` 开启连接，再将 `Shadowrocket/Oracle.conf`（不含任何节点凭据）导入 `配置` 页并点击 **使用配置**，进入 `Oracle.conf` 右侧 `i` → **`规则集 URL`** 确认 **`10/10`** 全部绿勾下载就绪（含秋风 Surge 版去广告、GitHub / Microsoft / Google / Gemini / OpenAI / Claude / Anthropic / Telegram 规则集及前缀树 `DOMAIN-SET` 的 `ChinaMax_Domain.list`）。

| 实机页面路径（Shadowrocket `v2.2.93`） | 逐项配置（加粗为关键项） | 机制与防坑要点 |
| --- | --- | --- |
| **首页** | • **`全局路由`** = **`配置`**（`启用回退 = 关`）<br>• **`连通性测试`** = **`CONNECT`**<br>• **首页节点主单选点** = **`AMD1-SIN-IPv4`** | `全局路由` 切错会导致 6 策略组全部失效；首页主节点**严禁选 `ARM-PHX-IPv4`**，防止日后挂载 `.sgmodule` 模块时 `PROXY` 流量污染谷歌养号专线 |
| **配置 → `Oracle.conf` (`i`) → 通用** | • **`启用 IPv6`** = **`开`**<br>• **`首选 IPv6`** = **`关`**（改完点右上角 `✓` 保存）<br>• **`私有 IP 应答`** = **`关`**<br>• **`DNS 覆写`** = 阿里 / DNSPod DoH；**`备用 DNS`**（`启用回退 = 开`）= `1.1.1.1` / `9.9.9.9` DoH；**`劫持 DNS`** = `*:53` | 代理策略组域名默认由远端节点解析，本地 DoH 仅服务直连，刻意禁用 `8.8.8.8`；关闭 `首选 IPv6` 防止纯 IPv4 环境下优先尝试 IPv6 拖慢解析；关闭 `私有 IP 应答` 防 DNS 投毒 |
| **配置 → `Oracle.conf` (`i`) → 代理分组** | • `Default-Proxy` → **`AMD1-SIN-IPv4`**（正则已剔除 `ARM-PHX`/`AMD1-PHX`）<br>• `Telegram-SG` → 自动 `URL-TEST`（新加坡 4 节点）<br>• `Microsoft-US` → **`AMD2-PHX-IPv4`**（**勿停在 `AMD1-PHX`**）<br>• `Google-US` → 锁死 **`ARM-PHX-IPv4`**<br>• `Domestic-Direct` → **`DIRECT`**；`AdBlock` → **`REJECT`** | 6 组隔离与 `分组.txt` 完全等价；将微软固定在 `AMD2-PHX-IPv4`，与 `Google-US` 备用节点 `AMD1-PHX` 彻底错开 |
| **设置 → 隧道** | • **`隧道 → 隧道`**：`强制路由`、`包含所有网络`、`包括本地网络`、`包括 APNs`、`包括蜂窝服务` 全保持 **`关`**；`Fake IP 范围` 默认 `198.18.0.0/15`<br>• **`隧道 → UDP`**：**`启用转发 = 开`**、**`禁用 STUN = 开`**、`允许端口` 留空、`超时 30`<br>• **`隧道 → 代理`**：`兼容模式 = 关`；**`隧道 → TCP`**：保持默认（`OpenSSL` / `Safari26_3` / `4096`）<br>• **`隧道 → 按需求连接`**：习惯自动保活可仅开 `按需求连接`（`始终开启` 与 `睡眠时断开` 均关），手动开关则全关 | 开启内核级 **`禁用 STUN`** 与 `Oracle.conf` 的 STUN 规则形成双保险，彻底封堵 WebRTC 泄露；`Oracle.conf` 同时采用“Google/YouTube 前置精准拦 + 国内直连后兜底拦”双段 `REJECT-NO-DROP` 拦截海外 UDP 443（QUIC）而不伤国内 App |
| **设置 → 高级 / 权限 / 更新 / 其它** | • `高级 → 诊断`：**`内存压力监测 = 开`**（默认）<br>• `权限`：`位置 = 关`、`通知 = 关`、节点导入完成后 **`剪贴板 = 关`**<br>• `更新`：点击 **`GeoLite2 数据库`** 手动更新一次<br>• `其它`：**`温和策略机制 = 开`**，其余路由开关保持默认 `关` | 内存压力监测 + 轻量秋风单广告规则 + `DOMAIN-SET` 前缀树守住 iOS 50MB 内存红线；关闭剪贴板权限避免每次打开 App 自动读剪贴板；更新 GeoLite2 确保 `GEOIP,CN` 准确 |
| **iOS 系统层配合** | 同第 3 节：关闭 iCloud 专用代理与 Safari 隐藏 IP；Google / YouTube / Maps / Chrome 定位设 **永不允许**，关闭 Google **时间轴** | 补齐网络层之外的 GPS / Wi-Fi 物理定位防送中闭环 |

### 5. Android — FlClash（`concord-net/FlClash`）必查设置

> 已对照 `concord-net/FlClash`（`v0.9.5` 源码 `core/config.go` 与 `lib/views/` 中文界面词条）核实。内核原样加载 `Oracle.yaml`（`dns.listen: 127.0.0.1:1053` 为 `>1024` 非特权端口，非 Root 合法运行）。

| 页面路径（Android 中文版） | 逐项配置（按真实菜单路径） | 机制与防坑要点 |
| --- | --- | --- |
| **导入与选点** | • `配置` → 右下角 `+` → **文件** 导入 `Oracle.yaml` 激活<br>• `仪表盘` 选 **规则**；`代理` 核对 6 组选点（`Google-US` 锁 `ARM-PHX-IPv4`） | 切勿绑定额外的全局配置脚本覆写规则 |
| **应用访问控制**<br>（`工具 → 访问控制`） | • 打开 **应用访问控制** → **模式** 选 **`黑名单模式`**<br>• 勾选 **豆包、抖音、国内银行/支付、税务、交管 12123、政务、高德/百度地图、运营商 App** → 保存 | **Android 端彻底根治国产 App 异常的核心设置**，选中应用物理绕过 VPN 直连、极省电 |
| **网络配置**<br>（`工具 → 进阶配置 → 网络`） | • **VPN**：`开`；**VPN 分组**：**系统代理** `关`、**允许应用绕过VPN** `关`、**IPv6** `开`（纯 v4 老旧 Wi-Fi 卡顿时临时关）、**DNS劫持** `开`<br>• **选项分组**：**栈模式** 选 `mixed`<br>• **虚拟网卡** / **出站** 覆写项：全部留空 | 留空即完整继承 `Oracle.yaml` 的 `strict-route`、`192.168.20.0/24` 排除与 `keep-alive-idle: 600` 省电参数 |
| **DNS / 规则 / 脚本**<br>（`工具 → 进阶配置`） | • **DNS**：覆写项 **全留空**（严防盖过 YAML 的 `respect-rules` 与 `fake-ip-filter`）<br>• **附加规则 / 脚本**：留空；**MITM**：默认 `关`（日常靠双 `.mrs` 已足够） | — |
| **常规与系统层** | • `工具 → 常规`：端口 / 局域网代理 / 日志等级覆写全留空，证书校验保持 **开**<br>• 系统设置 **关闭“私人 DNS”**，电池优化设为 **“无限制”** 并锁定后台；Google 系 App 关定位 | **切勿把 `connectivitycheck.gstatic.com` 改直连**（国产 ROM 探测已在 `cn_domain` 直连，原生 Android 须经 `Google-US` 返回 204 才能消除 Wi-Fi 感叹号） |

### 6. 豆包等国产 App 消息转圈排查与解决

字节系 App（如豆包、抖音）底层采用自研 **TTNet / Cronet** 网络库，重度依赖 **QUIC (UDP 443)**、HTTPDNS 与流式长连接。开启移动端代理后若偶发转圈：

1. **Android（FlClash）一步治本（最推荐）：** 打开 `工具 → 访问控制` 选 **黑名单模式**，勾选对应国产 App 保存，完全绕过 VPN 物理直连。
2. **同步最新配置并刷新规则集：** 确保已导入 `Oracle.yaml v1.0.0`（含 `fake-ip-filter: rule-set:cn_domain` 与前置 `RULE-SET,cn_ip,Domestic-Direct,no-resolve`），并在客户端手动更新一次规则集；确认 Android 已关闭系统“私人 DNS”。
3. **iPhone（Clash）针对性排障：** 转圈时查看 `工具 → 连接` 筛选 `doubao` / `byte` / `volc` / `snssdk`：若个别边缘新域名误走代理或被 `REJECT`，将其补入 `Domestic-Direct`、`fake-ip-filter` 与 `nameserver-policy`；若在家庭 Wi-Fi 下出现大量 IPv6 QUIC `0 B` 超时，排查本地 Wi-Fi IPv6 连通性或临时关闭配置 IPv6。

### 7. 局域网跨网段 SMB 共享（`\\Share-PC`）与 Windows 严格路由共存

**典型场景：** 本机位于 `192.168.100.37/24`（网关 `192.168.100.1`），跨子网共享主机 `Share-PC` 位于同一二层交换机下的 `192.168.20.25/24`。开启 `strict-route: true` 后，Windows WFP 防火墙会阻断物理网卡 `fe80::` 链路本地 mDNS 通信。**兼顾 WFP 最强防泄露与跨网段 SMB 直通的方案如下：**

1. **宿主机网卡绑定辅助静态 IPv4（Hyper-V 桥接环境下仅改 `vEthernet (External-Bridge)`，勿动物理网卡）：**
   * `ncpa.cpl` → 右键对应网卡 → TCP/IPv4 设为本机静态主 IP（`192.168.100.37/24`、网关 `192.168.100.1`） → 点击 **【高级】→【添加】** 增加一个 `192.168.20.0/24` 空闲高位辅助 IP（如 `192.168.20.251/24`，**切勿添加第二个默认网关**）。
2. **Clash Verge 精准排除目标子网：**
   * 在 `设置 → 系统设置 → 虚拟网卡模式` 齿轮弹窗保持 **严格路由 = 开启**，在 `排除自定义网段` 中仅填入 **`192.168.20.0/24`**（与 `Oracle.yaml` 一致，同步保留 `fake-ip-filter` 的 `"Share-PC"`），重开一次 TUN 生效。
3. **访问与域名映射：** 直接访问 `\\192.168.20.25`，或在系统 `C:\Windows\System32\drivers\etc\hosts` 末尾追加 `192.168.20.25 Share-PC` 后执行 `ipconfig /flushdns`。

> [!TIP]
> **纯 DHCP 无法设静态辅助 IP 时的备选方案：** 管理员 PowerShell 设置组策略注册表 `HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient\DisableSmartNameResolution = 1` 禁用系统多宿主并发 DNS，再将 `strict-route` 设为 `false`，即可恢复 `fe80::` 链路本地 mDNS 直连且不产生 SMHNR 泄露。

### 8. v2rayN（桌面应急备用）使用规范

* 仅作桌面端应急备用，**日常保持关闭 TUN，切勿与 Clash Verge 同时开启 TUN**。
* 使用默认 **Xray（26.10.21+）** 内核时直接导入 `节点.txt` 即可；若切换为 Mihomo 内核，请通过“添加自定义配置”导入完整的 `Oracle.yaml`。
---

## 十、日常运维速查

| 运维场景 | 常用命令与操作路径 |
| --- | --- |
| SSH 密钥登录 | `ssh -i <你的密钥目录>/oci_global_ssh.key root@<服务器IP>` |
| 3X-UI 面板管理 | 建立本地 SSH 端口转发 → 浏览器打开 `http://127.0.0.1:1188X/<随机8位安全路径>/` |
| 检查 Swap 倾向 | `cat /proc/sys/vm/swappiness`（4 台 AMD 应为 `10`） |
| 检查保活配额 | `grep -e '^CPU_QUOTA_PERCENT' -e '^MEMORY_TARGET_PERCENT' /etc/oalive/oalive.conf` |
| 检查保活服务状态 | `bash oalive.sh` 或 `systemctl status cpu-limit.service --no-pager` |
| 灾难恢复 3X-UI | 上传 Telegram 备份的 `x-ui.db` 覆盖 `/etc/x-ui/x-ui.db` → `systemctl restart x-ui` |
| 引导卷快照备份 | 甲骨文控制台 → 块存储 → 引导卷 → 创建手动备份（配置定型后建议每台做一次基线备份） |

---

## 十一、架构决策记录（ADR）与本地一键自检

### 1. 策略组业务边界总表

| 策略组 | 包含节点 | 承接业务边界 | 核心设计考量 |
| --- | --- | --- | --- |
| **Default-Proxy** | 新加坡 4 条 + `AMD2-PHX` 2 条（手动） | GitHub、Xbox、X、常规海外站点、规则集拉取与兜底 | 排首位方便日常切换；**物理隔离 `ARM-PHX` 与 `AMD1-PHX`**，防止杂项流量污染 Google 养号 IP |
| **Telegram-SG** | 新加坡 4 条（`url-test`，900s，容差 100ms） | Telegram 域名与 IP 段 | 亚太直连低延迟，懒加载低耗电自动优选 |
| **Microsoft-US** | `AMD2-PHX` + `AMD1-PHX`（v4/v6，手动）+ `DIRECT` | 微软账号与国际教育邮箱、Copilot、M365 全家桶、GitHub Copilot、`.edu` 及 Duo/Okta 认证 | 前置剥离系统更新与国内 CDN 下载；固定美西出口防止高校 SSO 跨区风控 |
| **Google-US** | `ARM-PHX` + `AMD1-PHX`（v4/v6，手动） | Google 全生态、Antigravity 全进程（`Antigravity.exe` / `AgyKit.exe` / `language_server.exe`）与海外 AI 合集 | 默认锁死 `ARM-PHX-IPv4` 保障 Google 账号地区长期稳定，确保 AI IDE 后台引擎绝不掉区 |
| **Domestic-Direct** | `DIRECT` | 局域网、大陆域名与纯 IP、`.gov.cn`、联网检测、微软国内 CDN、系统更新与 Apple 门户/推送 | 保障国内服务、网银政务与大体积更新跑满本地物理带宽 |
| **AdBlock** | `REJECT`、`DIRECT`、`Default-Proxy` | 广告与追踪域名（MetaCubeX `ads_meta` + 秋风 `ads_awavenue` 双规则集） | 默认拦截广告与追踪；若个别域名误杀，在规则白名单位单条放行 `Domestic-Direct` |

### 2. 核心架构决策记录（ADR）

| 编号 | 核心架构决策 | 权衡依据与放弃的替代方案 |
| --- | --- | --- |
| **ADR-01** | 全集群统一 **TCP 443 VLESS-Reality + 本地 `Oracle.yaml`**，零公网订阅面板 | 放弃 Hysteria2（防运营商 UDP QoS 断流并将公网端口收敛至 22/443）、放弃 WARP（独享原生 IP 更利于养号）、放弃自建公网 Sub-Store（纯本地维护零暴露风险） |
| **ADR-02** | 服务端 `direct` 出站强制 `UseIPv4`，配合客户端手动 `select` 锁死主节点 | 放弃正则自动故障转移（避免多机 IP 跳动触发风控）；即使客户端切换至 `-IPv6` 备用入口接入，服务端对目标站点仍保持同一固定 IPv4 出口 |
| **ADR-03** | 全量节点显式启用后量子参数 `support-x25519mlkem768: true` | 适配服务端 Xray 26.10.21+ 默认后量子混合密钥交换校验，无需降级服务端内核即可消除 Mihomo 握手失败 |
| **ADR-04** | 微软分流采用 **“规则集兜底 + 前置排除下载 + 高校 SSO 补全”** | 微软与高校 Entra ID 登录跨域跳转十余次，纯白名单极易漏配导致会话混入国内 IP；前置排除大体积下载后再用 `microsoft` 规则集兜底最稳妥 |
| **ADR-05** | 规则顶部内联 8 条私有网段直连；海外 DoH 用 `1.1.1.1`/`9.9.9.9` 绑 `#Default-Proxy` | 弥补 `geosite/private` 不含纯 IP 的盲区；弃用 `8.8.8.8` 切断日常 DNS 查询命中 `google_ip` 串扰 `ARM-PHX` 养号专线的隐性通道 |
| **ADR-06** | 跨网段局域网共享采用精准子网排除（`192.168.20.0/24`）+ 宿主机辅助静态 IP | 严禁排除本机所在网段或 `192.168.0.0/16`（会放跑网关路由器 DNS 导致泄露），兼得 Windows WFP 严格路由防泄露与跨子网 SMB 直通 |
| **ADR-07** | `cn_ip` 前置拦截公网 TCP/UDP STUN（含 `stuns?([0-9]+|-[0-9a-z-]+)?\.` 正则）并直连 `UDP 123`，国内 DoH 绑 `#DIRECT` | 堵死国内外非标端口 TCP/UDP STUN 命中直连暴露宽带公网 IP（收紧正则零误伤正常英文网站）；防时钟偏差下 NTP 与 Reality 握手死锁 |
| **ADR-08** | *(历史过渡方案，现已升级为 ADR-10)* 手机端曾采用 ClashMi `内置-不覆写` + 单独 `TUN 覆写` + 关附加 APNs 规则 | 因 ClashMi 多层覆写开关易误触且不支持原生模块，现已分别升级为 iPhone 原生 `Clash` 与 Android `FlClash` |
| **ADR-09** | 新增第 6 策略组 **`AdBlock`**（`REJECT`/`DIRECT`/`Default-Proxy`），引入 MetaCubeX + 秋风双 `.mrs` 规则集 | 采用二进制 `.mrs` 域名级去广告兼顾 iOS 50MB 内存红线与拦截率，同时保留策略组切换与白名单位防误杀 |
| **ADR-10** | 三端定型为 **iPhone (`Clash`) + Win11 (`Clash Verge`) + Android (`FlClash`)**；单一通用 **`Oracle.yaml v1.0.0`** 并对齐 `captive.apple.com` / `microsoft_cn` Fake-IP / `+.local` | iPhone 原生 `Clash` 具备 `GOMAXPROCS=1`/`memconservative` 内存防护、`rule-providers` 代理拉取与原生 MITM 模块（`PROXY` 自动映射 `Default-Proxy` 不污染养号 IP）；Android `FlClash` 黑名单访问控制一键排除国产 App；单一版本文件零漂移维护 |
| **ADR-11** | 新增 iPhone **`Shadowrocket v2.2.93`** 实机并行方案，独立提供 [`Shadowrocket/`](../Shadowrocket/) 配置套件（`节点_批量导入.txt` + `Oracle.conf`） | Shadowrocket 不兼容 Mihomo `.mrs` 与 YAML 分流引擎，但生态成熟、模块与按需连接稳定；采用 `policy-regex-filter` 复刻 6 策略组物理隔离、`DOMAIN-SET` 加载 `ChinaMax_Domain.list` + 秋风单广告守住 50MB 红线、并启用内核级 `禁用 STUN` 与双段海外 QUIC 拦截，作为 iPhone 端与原生 `Clash` 并行的成熟备选方案 |

### 3. 本地修改后离线防呆自检

每次调整本地 `Oracle.yaml`、`节点.txt` 或 `分组.txt` 后，可在配置目录执行离线自检脚本 `check_config.ps1`（纯本地完成 Mihomo `-t` 内核语法校验、节点/策略组双向一致性比对、孤儿规则集检测以及 STUN/DNS/TUN/养号隔离门禁断言，不连接任何远程服务器）：

```powershell
powershell -ExecutionPolicy Bypass -File .\check_config.ps1
```
