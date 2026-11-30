# 全流程部署命令与脱敏配置模板速查

> 本文档整理自 [甲骨文双栈集群实战指南](./oracle-cluster-guide.md)，全部 IP、UUID、路径与密钥均为 RFC 示例占位符。
> 点击下方任意章节标题即可展开代码框并一键复制；配置文件与离线自检脚本也可以直接从仓库根目录获取：[Oracle.yaml](../Oracle.yaml) / [分组.txt](../分组.txt) / [节点.txt](../节点.txt) / [check_config.ps1](../check_config.ps1)。

---

<details>
<summary><strong>模块一：双栈连通性验证 & ARM 大内存机原厂净化调优（对应第 3、4 章）</strong></summary>


#### 1. 实例原生 IPv6 连通性验证（第 3 章）
```bash
ip -6 addr show
curl -6 -s ifconfig.me
```

#### 2. 首次登录开启 root 密钥登录并禁用密码（第 4 章 4.1）
```bash
# 先以默认用户登录：ssh -i <私钥路径> ubuntu@<服务器IP>，执行 sudo -i 后运行：
hostnamectl set-hostname ARM-PHX
cp -f /home/ubuntu/.ssh/authorized_keys /root/.ssh/authorized_keys
sed -i 's/.*ssh-rsa/ssh-rsa/' /root/.ssh/authorized_keys
sed -i 's/.*ecdsa-/ecdsa-/' /root/.ssh/authorized_keys
sed -i 's/.*ssh-ed25519/ssh-ed25519/' /root/.ssh/authorized_keys
sed -i 's/^#*PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config
sed -i 's/^#*PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config
systemctl restart ssh
```

#### 3. 清空原厂双栈防火墙并交由甲骨文安全列表管控（第 4 章 4.2）
```bash
iptables -P INPUT ACCEPT && iptables -P FORWARD ACCEPT && iptables -P OUTPUT ACCEPT
iptables -F && iptables -X && iptables -t nat -F && iptables -t nat -X && iptables -t mangle -F && iptables -t mangle -X
ip6tables -P INPUT ACCEPT && ip6tables -P FORWARD ACCEPT && ip6tables -P OUTPUT ACCEPT
ip6tables -F && ip6tables -X
DEBIAN_FRONTEND=noninteractive apt-get update
DEBIAN_FRONTEND=noninteractive apt-get install -y iptables-persistent
netfilter-persistent save
```

#### 4. ARM 12G 大内存 BBR + fq + 32MB TCP 缓冲区调优（第 4 章 4.3）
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

#### 5. Docker 安装与容器日志轮转限额（第 4 章 4.4）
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


</details>

<details>
<summary><strong>模块二：4 台 1G 小内存 AMD 重装 Minimal 与一体化初始化脚本（对应第 5 章）</strong></summary>


#### 1. 自动继承原 SSH 公钥一键重装 Ubuntu 26.04 Minimal（第 5 章 5.1）
```bash
# 在 root 下执行（若为 ubuntu 用户先执行 sudo -i）：
PUB_KEY=$(head -n 1 /root/.ssh/authorized_keys /home/ubuntu/.ssh/authorized_keys 2>/dev/null | grep -E "^ssh-" | head -n 1)
echo "提取到的公钥: $PUB_KEY"
curl -fLO https://raw.githubusercontent.com/bin456789/reinstall/main/reinstall.sh || wget -O reinstall.sh https://raw.githubusercontent.com/bin456789/reinstall/main/reinstall.sh
bash reinstall.sh ubuntu 26.04 --minimal --ssh-key "$PUB_KEY"
# 交互提示 Username 与 Set SSH port 均直接回车，完成后执行 reboot 等待约 4 分钟
```

#### 2. 重装后分别设置实例角色主机名
```bash
hostnamectl set-hostname AMD1-PHX && exec bash   # 凤凰城 1 号
hostnamectl set-hostname AMD2-PHX && exec bash   # 凤凰城 2 号
hostnamectl set-hostname AMD1-SIN && exec bash   # 新加坡 1 号
hostnamectl set-hostname AMD2-SIN && exec bash   # 新加坡 2 号
```

#### 3. 4 台 AMD 通用一体化初始化脚本（Swap + BBR + swappiness=10 + 锁定 DNS + 日志限额）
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

# 3. BBR + fq + swappiness=10（Ubuntu 26.04 须写入 /etc/sysctl.d/*.conf）
sed -i '/vm.swappiness/d' /etc/sysctl.conf 2>/dev/null
cat << 'EOF' > /etc/sysctl.d/99-bbr.conf
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
vm.swappiness=10
EOF
sysctl --system

# 4. 锁定公共 DNS（防止 DHCP 续期时被重置回甲骨文内网 DNS）
systemctl disable --now systemd-resolved 2>/dev/null
chattr -i /etc/resolv.conf 2>/dev/null
rm -f /etc/resolv.conf
printf "nameserver 1.1.1.1\nnameserver 8.8.8.8\n" > /etc/resolv.conf
chattr +i /etc/resolv.conf

# 5. 统一上海时区；限制 journald 日志上限为 50MB 并立即压缩到 8MB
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

#### 4. 初始化结果核验
```bash
cat /proc/sys/vm/swappiness                # 应输出 10
swapon --show                              # 应显示 /swapfile 1024M
sysctl net.ipv4.tcp_congestion_control     # 应输出 bbr
```


</details>

<details>
<summary><strong>模块三：实例保活安装与 AMD 25% CPU 配额防限速压制（对应第 6 章）</strong></summary>


#### 1. 安装 spiritLHLS/oalive 保活服务（5 台通用）
```bash
curl -L https://raw.githubusercontent.com/spiritLHLS/Oracle-server-keep-alive-script/main/oalive.sh -o oalive.sh
chmod +x oalive.sh && bash oalive.sh
```

#### 2. AMD E2.1.Micro 强制将 CPU 配额压回 25%（防突发积分耗尽晚高峰掉速）
```bash
# 查看当前配额
grep -E '^CPU_QUOTA_PERCENT|^MEMORY_TARGET_PERCENT' /etc/oalive/oalive.conf

# 强制修改为 25% 并重启服务
sed -i 's/^CPU_QUOTA_PERCENT=.*/CPU_QUOTA_PERCENT=25/' /etc/oalive/oalive.conf
systemctl restart cpu-limit.service

# 验证生效
grep '^CPU_QUOTA_PERCENT' /etc/oalive/oalive.conf && systemctl is-active cpu-limit.service

# 可选：AMD 不考核内存利用率，可关闭内存保活（注意 ARM 切勿关闭！）
systemctl disable --now memory-limit.service
```


</details>

<details>
<summary><strong>模块四：3X-UI 部署、本地回环绑定与 SSH 隧道运维命令（对应第 7、10 章）</strong></summary>


#### 1. 安装 3X-UI 并统一锁定 127.0.0.1 回环监听与安全路径
```bash
# 安装 3X-UI（交互提示：SQLite 选 1，端口填 1188，跳过 SSL，仅绑定回环地址输入 y）
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)

# 统一设置面板账号、强密码、回环监听 IP 与随机安全根路径
PANEL_USER='<你的面板用户名>'
PANEL_PASS='<你的强随机密码>'
PANEL_PATH='/<随机8位安全路径>/'
/usr/local/x-ui/x-ui setting -username "$PANEL_USER" -password "$PANEL_PASS" -port 1188 -listenIP 127.0.0.1 -webBasePath "$PANEL_PATH"
systemctl restart x-ui

# 核验仅监听在本地回环且无内置订阅 2096 端口暴露
/usr/local/x-ui/x-ui setting -show
ss -tlnp | grep -E '1188|2096'
```

#### 2. 本地 SSH 端口转发隧道示例（本地高位端口映射远端 127.0.0.1:1188）
```bash
# 单台临时转发示例（以 ARM-PHX 映射到本地 11880 为例，浏览器打开 http://127.0.0.1:11880/<随机8位安全路径>/ ）
ssh -N -L 11880:127.0.0.1:1188 -i <你的密钥目录>/oci_global_ssh.key root@203.0.113.10
```

#### 3. 日常运维与面板数据库灾难恢复速查（第 10 章）
```bash
# SSH 登录
ssh -i <你的密钥目录>/oci_global_ssh.key root@<服务器IP>

# 检查保活服务状态
systemctl status cpu-limit.service --no-pager

# 从 Telegram 备份包恢复 3X-UI 数据库（上传 x-ui.db 覆盖后重启）
cp -f ./x-ui.db /etc/x-ui/x-ui.db && systemctl restart x-ui
```


</details>

<details>
<summary><strong>模块五：Windows 客户端 WebRTC 免插件防泄露注册表 & 跨网段共享命令（对应第 9 章）</strong></summary>


#### 1. Chrome / Edge 免扩展配置 WebRTC Disable non-proxied UDP（管理员 PowerShell）
```powershell
# 为 Chrome 写入企业策略 disable_non_proxied_udp（重启浏览器后在 chrome://policy 可见生效）
New-Item -Path 'HKLM:\SOFTWARE\Policies\Google\Chrome' -Force | Out-Null
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Google\Chrome' -Name 'WebRtcIPHandling' -Value 'disable_non_proxied_udp' -Type String

# 为 Edge 写入同等策略
New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -Force | Out-Null
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -Name 'WebRtcIPHandling' -Value 'disable_non_proxied_udp' -Type String
```

#### 2. 跨网段 SMB 共享端口连通验证与 DNS 缓存刷新（第 9 章 9.5）
```powershell
# 验证跨子网目标共享主机 445 端口直通（示例 IP 按实际修改）
Test-NetConnection 192.168.20.25 -Port 445

# 修改 C:\Windows\System32\drivers\etc\hosts 后刷新缓存
ipconfig /flushdns
```

#### 3. 备选方案：纯 DHCP 环境通过系统组策略禁用 Windows 多宿主并发 DNS（SMHNR）
```powershell
# 仅在无法配置静态辅助 IP、必须关闭 strict-route 的特殊局域网环境下使用（管理员 PowerShell）：
New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' -Force | Out-Null
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' -Name 'DisableSmartNameResolution' -Value 1 -Type DWord
ipconfig /flushdns
```


</details>

<details>
<summary><strong>模块六：脱敏版完整 Oracle.yaml v1.0.0 配置文件模板（对应第 8 章，替换节点凭据即用）</strong></summary>


> 将 `proxies` 段中的示例 IP、`uuid`、`public-key`、`short-id`（以及 `tun.route-exclude-address` 中的跨网段共享网段）替换为你自己的参数即可直接导入 `Clash Verge (Windows 11)` / `Clash (iPhone)` / `FlClash (Android)`。

```yaml
# Mihomo (Clash Meta) 配置文件
# Version: v1.0.0 (2026-11-30)
# 适用客户端：Windows 11 (Clash Verge Rev) / iPhone (Clash) / Android (FlClash)
# 说明：本文件为脱敏示例模板，请将 proxies 段中的 server / uuid / public-key / short-id 替换为你自己的节点参数
# 节点来源：节点.txt（10 条）；分组来源：分组.txt（6 组）

mixed-port: 7890
allow-lan: false
mode: rule
# 常规运行用 warning 降内存与日志 I/O；排查分流时可临时改为 info
log-level: warning
ipv6: true
unified-delay: true
# 节点均为单 IP，关闭并发握手可明显降低 iOS 50MB 内存峰值与耗电
tcp-concurrent: false
find-process-mode: strict
# 空闲 10 分钟后才发保活，大幅降低手机锁屏唤醒基带的耗电，同时兼顾桌面长连接
keep-alive-idle: 600
keep-alive-interval: 60

profile:
  store-selected: true
  store-fake-ip: true

sniffer:
  enable: true
  force-dns-mapping: true
  parse-pure-ip: true
  override-destination: true
  sniff:
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true
    TLS:
      ports: [443, 8443]
    QUIC:
      ports: [443, 8443]
  skip-domain:
    - "Mijia Cloud"
    - "+.push.apple.com"
    - "+.local"

tun:
  enable: true
  stack: mixed
  dns-hijack:
    - "any:53"
    - "tcp://any:53"
  auto-route: true
  auto-detect-interface: true
  # Windows 下必须开启严格路由，阻断 SMHNR 多宿主并发查询绕过 TUN 直连物理网卡运营商 DNS；
  # 跨网段共享电脑由下方 route-exclude-address 精准放行，无需关闭 strict-route
  strict-route: true
  route-exclude-address:
    - 192.168.20.0/24   # 换成目标共享电脑所在网段（避开本机网段）
    - fe80::/10

dns:
  enable: true
  ipv6: true
  listen: 127.0.0.1:1053
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  respect-rules: true
  use-hosts: false
  use-system-hosts: false
  fake-ip-filter:
    - "rule-set:private"
    - "rule-set:cn_domain"
    - "rule-set:microsoft_cn"
    - "+.lan"
    - "+.local"
    - "+.cn"
    - "localhost.ptlogin2.qq.com"
    - "captive.apple.com"
    - "+.msftconnecttest.com"
    - "+.msftncsi.com"
    - "+.windowsupdate.com"
    - "+.delivery.mp.microsoft.com"
    - "+.update.microsoft.com"
    - "time.*.com"
    - "time.asia.apple.com"
    - "ntp.*.com"
    - "Mijia Cloud"
    - "+.push.apple.com"
    - "Share-PC"
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  proxy-server-nameserver:
    - https://dns.alidns.com/dns-query#DIRECT
    - https://doh.pub/dns-query#DIRECT
  nameserver:
    - https://1.1.1.1/dns-query#Default-Proxy
    - https://9.9.9.9/dns-query#Default-Proxy
  nameserver-policy:
    "rule-set:private,cn_domain,microsoft_cn":
      - https://dns.alidns.com/dns-query#DIRECT
      - https://doh.pub/dns-query#DIRECT
    "+.cn,captive.apple.com,+.msftconnecttest.com,+.msftncsi.com,+.windowsupdate.com,+.delivery.mp.microsoft.com,+.update.microsoft.com,+.push.apple.com,time.*.com,time.asia.apple.com,ntp.*.com":
      - https://dns.alidns.com/dns-query#DIRECT
      - https://doh.pub/dns-query#DIRECT

proxies:
  # ===== 美国凤凰城 (PHX) =====
  - name: ARM-PHX-IPv4
    type: vless
    server: 203.0.113.10
    port: 443
    uuid: 00000000-0000-4000-8000-000000000001
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.vmware.com
    client-fingerprint: chrome
    reality-opts:
      public-key: AQIDBAUGBwgJCgsMDQ4PEBESExQVFhcYGRobHB0eHyA
      short-id: "0102030405"
      support-x25519mlkem768: true

  - name: ARM-PHX-IPv6
    type: vless
    server: "2001:db8:100::10"
    port: 443
    uuid: 00000000-0000-4000-8000-000000000001
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.vmware.com
    client-fingerprint: chrome
    reality-opts:
      public-key: AQIDBAUGBwgJCgsMDQ4PEBESExQVFhcYGRobHB0eHyA
      short-id: "0102030405"
      support-x25519mlkem768: true

  - name: AMD1-PHX-IPv4
    type: vless
    server: 203.0.113.11
    port: 443
    uuid: 00000000-0000-4000-8000-000000000002
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.vmware.com
    client-fingerprint: chrome
    reality-opts:
      public-key: ISIjJCUmJygpKissLS4vMDEyMzQ1Njc4OTo7PD0-P0A
      short-id: "0102030405060708"
      support-x25519mlkem768: true

  - name: AMD1-PHX-IPv6
    type: vless
    server: "2001:db8:100::11"
    port: 443
    uuid: 00000000-0000-4000-8000-000000000002
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.vmware.com
    client-fingerprint: chrome
    reality-opts:
      public-key: ISIjJCUmJygpKissLS4vMDEyMzQ1Njc4OTo7PD0-P0A
      short-id: "0102030405060708"
      support-x25519mlkem768: true

  - name: AMD2-PHX-IPv4
    type: vless
    server: 203.0.113.12
    port: 443
    uuid: 00000000-0000-4000-8000-000000000003
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.vmware.com
    client-fingerprint: chrome
    reality-opts:
      public-key: QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVpbXF1eX2A
      short-id: "112233445566"
      support-x25519mlkem768: true

  - name: AMD2-PHX-IPv6
    type: vless
    server: "2001:db8:100::12"
    port: 443
    uuid: 00000000-0000-4000-8000-000000000003
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.vmware.com
    client-fingerprint: chrome
    reality-opts:
      public-key: QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVpbXF1eX2A
      short-id: "112233445566"
      support-x25519mlkem768: true

  # ===== 新加坡 (SIN) =====
  - name: AMD1-SIN-IPv4
    type: vless
    server: 198.51.100.21
    port: 443
    uuid: 00000000-0000-4000-8000-000000000004
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.python.org
    client-fingerprint: chrome
    reality-opts:
      public-key: YWJjZGVmZ2hpamtsbW5vcHFyc3R1dnd4eXp7fH1-f4A
      short-id: "a1b2c3d4"
      support-x25519mlkem768: true

  - name: AMD1-SIN-IPv6
    type: vless
    server: "2001:db8:200::21"
    port: 443
    uuid: 00000000-0000-4000-8000-000000000004
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.python.org
    client-fingerprint: chrome
    reality-opts:
      public-key: YWJjZGVmZ2hpamtsbW5vcHFyc3R1dnd4eXp7fH1-f4A
      short-id: "a1b2c3d4"
      support-x25519mlkem768: true

  - name: AMD2-SIN-IPv4
    type: vless
    server: 198.51.100.22
    port: 443
    uuid: 00000000-0000-4000-8000-000000000005
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.python.org
    client-fingerprint: chrome
    reality-opts:
      public-key: gYKDhIWGh4iJiouMjY6PkJGSk5SVlpeYmZqbnJ2en6A
      short-id: "a1b2c3d4e5f607"
      support-x25519mlkem768: true

  - name: AMD2-SIN-IPv6
    type: vless
    server: "2001:db8:200::22"
    port: 443
    uuid: 00000000-0000-4000-8000-000000000005
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.python.org
    client-fingerprint: chrome
    reality-opts:
      public-key: gYKDhIWGh4iJiouMjY6PkJGSk5SVlpeYmZqbnJ2en6A
      short-id: "a1b2c3d4e5f607"
      support-x25519mlkem768: true

proxy-groups:
  # 1. 默认海外（GitHub / X / Xbox / 其他所有国外网站与兜底）：手动选择，默认 AMD1-SIN-IPv4
  - name: Default-Proxy
    type: select
    proxies:
      - AMD1-SIN-IPv4
      - AMD2-SIN-IPv4
      - AMD2-PHX-IPv4
      - AMD1-SIN-IPv6
      - AMD2-SIN-IPv6
      - AMD2-PHX-IPv6

  # 2. Telegram：新加坡 4 条自动测速（15 分钟测一次，延迟差 100ms 内不切换，空闲时不测速）
  - name: Telegram-SG
    type: url-test
    url: https://www.gstatic.com/generate_204
    interval: 900
    tolerance: 100
    lazy: true
    proxies:
      - AMD1-SIN-IPv4
      - AMD2-SIN-IPv4
      - AMD1-SIN-IPv6
      - AMD2-SIN-IPv6

  # 3. 微软全系（账号登录 / 教育邮箱 / Copilot / Office / Outlook / Teams / OneDrive / Bing）：默认 AMD2-PHX-IPv4
  #    末位 DIRECT 仅用于临时排查（测试某服务能否直连），日常不要停留在 DIRECT
  - name: Microsoft-US
    type: select
    proxies:
      - AMD2-PHX-IPv4
      - AMD2-PHX-IPv6
      - AMD1-PHX-IPv4
      - AMD1-PHX-IPv6
      - DIRECT

  # 4. 谷歌全系（含 Gemini / YouTube / Gmail / Antigravity / 海外 AI）：默认 ARM-PHX-IPv4，手动切换
  - name: Google-US
    type: select
    proxies:
      - ARM-PHX-IPv4
      - ARM-PHX-IPv6
      - AMD1-PHX-IPv4
      - AMD1-PHX-IPv6

  # 5. 国内直连
  - name: Domestic-Direct
    type: select
    proxies:
      - DIRECT

  # 6. 广告拦截
  - name: AdBlock
    type: select
    proxies:
      - REJECT
      - DIRECT
      - Default-Proxy

rule-providers:
  private:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/private.mrs"

  ads_meta:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/category-ads-all.mrs"

  ads_awavenue:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/Filters/AWAvenue-Ads-Rule-Clash.mrs"

  google:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/google.mrs"

  google_ip:
    type: http
    behavior: ipcidr
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geoip/google.mrs"

  category_ai:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/category-ai-!cn.mrs"

  github:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/github.mrs"

  microsoft_cn:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/microsoft@cn.mrs"

  xbox:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/xbox.mrs"

  microsoft:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/microsoft.mrs"

  telegram:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/telegram.mrs"

  telegram_ip:
    type: http
    behavior: ipcidr
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geoip/telegram.mrs"

  gfw_not_cn:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/geolocation-!cn.mrs"

  cn_domain:
    type: http
    behavior: domain
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geosite/cn.mrs"

  cn_ip:
    type: http
    behavior: ipcidr
    format: mrs
    proxy: Default-Proxy
    interval: 86400
    url: "https://github.com/MetaCubeX/meta-rules-dat/raw/meta/geo/geoip/cn.mrs"

rules:
  # ===== 1. 局域网、政务网与国内纯 IP 优先直连（最高优先级）=====
  - RULE-SET,private,Domestic-Direct
  # 私有网段纯 IP 直连（geosite/private 仅含域名，不含纯 IP；防系统代理 7890 访问内网纯 IP 穿透到新加坡或被下方 QUIC 误杀）
  - IP-CIDR,127.0.0.0/8,Domestic-Direct,no-resolve
  - IP-CIDR,10.0.0.0/8,Domestic-Direct,no-resolve
  - IP-CIDR,172.16.0.0/12,Domestic-Direct,no-resolve
  - IP-CIDR,192.168.0.0/16,Domestic-Direct,no-resolve
  - IP-CIDR,169.254.0.0/16,Domestic-Direct,no-resolve
  - IP-CIDR6,::1/128,Domestic-Direct,no-resolve
  - IP-CIDR6,fc00::/7,Domestic-Direct,no-resolve
  - IP-CIDR6,fe80::/10,Domestic-Direct,no-resolve
  # 拦截公网 WebRTC STUN/TURN 探测（含 TCP/UDP 3478/3479/5349、UDP 19302 及 TCP/UDP stun/stuns/stun-* 域名，须排在 cn_ip 之前防直连泄露真实宽带公网 IP）
  - DST-PORT,3478,REJECT
  - DST-PORT,3479,REJECT
  - DST-PORT,5349,REJECT
  - AND,((NETWORK,UDP),(DST-PORT,19302)),REJECT
  - DOMAIN-REGEX,(^|\.)stuns?([0-9]+|-[0-9a-z-]+)?\.,REJECT
  - DOMAIN-SUFFIX,gov.cn,Domestic-Direct
  - DOMAIN,captive.apple.com,Domestic-Direct
  # Apple 推送通知直连（与 fake-ip-filter / nameserver-policy 闭环，防 iOS 推送绕道新加坡延迟或耗电）
  - DOMAIN-SUFFIX,push.apple.com,Domestic-Direct
  # 系统 NTP 校时强制物理直连（UDP 123 无域名元数据且常解析为日韩 IP；直连可防时钟偏差导致 Reality 握手与校时互相死锁）
  - AND,((NETWORK,UDP),(DST-PORT,123)),Domestic-Direct
  # 纯 IP 国内连接（不触发 DNS 解析），防止国内 App 直连大陆纯 IP 的 UDP 443 被下方 QUIC 规则误杀
  - RULE-SET,cn_ip,Domestic-Direct,no-resolve

  # ===== 2. 隐私拦截与去广告 =====
  # Google 位置上报（防定位关联送中）
  - DOMAIN,locationhistory.googleapis.com,REJECT
  - DOMAIN-SUFFIX,localservices.googleapis.com,REJECT
  # 海外 QUIC (UDP 443) 拦截，强制回退 TCP 走 Reality
  - AND,((NETWORK,UDP),(DST-PORT,443),(NOT,((RULE-SET,cn_domain))),(NOT,((RULE-SET,private)))),REJECT
  # 广告白名单（按需取消注释）
  # - DOMAIN,chat1.jd.com,Domestic-Direct
  - RULE-SET,ads_meta,AdBlock
  - RULE-SET,ads_awavenue,AdBlock

  # ===== 3. 微软：先排除“与账号无关”的部分（必须写在微软账号规则之前）=====
  # 3.1 Windows 联网检测（走代理会导致右下角误报“无网络”）
  - DOMAIN-SUFFIX,msftconnecttest.com,Domestic-Direct
  - DOMAIN-SUFFIX,msftncsi.com,Domestic-Direct
  # 3.2 微软国内 CDN（microsoft@cn 已含 download.microsoft.com、officecdn.microsoft.com 等）
  - RULE-SET,microsoft_cn,Domestic-Direct
  # 3.3 Windows 更新与商店分发（微软国内 CDN 直连加速，不占 VPS 流量）
  - DOMAIN-SUFFIX,windowsupdate.com,Domestic-Direct
  - DOMAIN-SUFFIX,delivery.mp.microsoft.com,Domestic-Direct
  - DOMAIN-SUFFIX,update.microsoft.com,Domestic-Direct
  # 3.4 Xbox 游戏 -> 常规海外
  - RULE-SET,xbox,Default-Proxy
  # 3.5 GitHub Copilot 走 Microsoft-US；其余 GitHub 全站走 Default-Proxy
  - DOMAIN-SUFFIX,githubcopilot.com,Microsoft-US
  - DOMAIN,copilot-proxy.githubusercontent.com,Microsoft-US
  - DOMAIN,copilot-telemetry.githubusercontent.com,Microsoft-US
  - RULE-SET,github,Default-Proxy

  # ===== 4. 微软全系（账号 / 教育邮箱 / Copilot / Office / Outlook / Teams / OneDrive / Bing）=====
  # 4.1 未收录在 microsoft.mrs 中的微软项（copilot.com 须早于 category_ai）
  - DOMAIN-SUFFIX,copilot.com,Microsoft-US
  - DOMAIN-SUFFIX,msftidentity.com,Microsoft-US
  # 4.2 美国高校 .edu 门户与常用 SSO/双重验证（防止学校要求美国 IP 时误落到新加坡 Default-Proxy）
  - DOMAIN-SUFFIX,edu,Microsoft-US
  - DOMAIN-SUFFIX,duosecurity.com,Microsoft-US
  - DOMAIN-SUFFIX,okta.com,Microsoft-US
  - DOMAIN-SUFFIX,oktacdn.com,Microsoft-US
  # 非 .edu 后缀的海外高校邮箱若登录时会跳转到学校自有认证页（如 .ac.uk / .es），按连接日志取消注释并填入：
  # - DOMAIN-SUFFIX,你的学校域名.es,Microsoft-US
  # - DOMAIN-SUFFIX,okta-emea.com,Microsoft-US
  # 4.3 其余微软全系（microsoft.mrs 已涵盖 bing、onedrive、cloud.microsoft、microsoftonline.com、msauth/msftauth、live.com 等）
  - RULE-SET,microsoft,Microsoft-US

  # ===== 5. 谷歌全系 + Antigravity + 海外 AI =====
  # 桌面端进程全量兜底匹配（确保 Antigravity 主进程与后台引擎死锁 Google-US 不掉区；测常规分流请用外部浏览器）
  # 手机端 ClashMi 若遇耗电升高或进程权限刷屏，可在客户端覆写 find-process-mode: off
  - PROCESS-NAME,Antigravity.exe,Google-US
  - PROCESS-NAME,AgyKit.exe,Google-US
  - PROCESS-NAME,language_server.exe,Google-US
  - DOMAIN-KEYWORD,antigravity,Google-US
  # google.mrs 已涵盖 youtube、google-gemini / google-deepmind 及 .google 顶级域
  - RULE-SET,google,Google-US
  - RULE-SET,google_ip,Google-US,no-resolve
  - RULE-SET,category_ai,Google-US

  # ===== 6. Telegram =====
  - RULE-SET,telegram,Telegram-SG
  - RULE-SET,telegram_ip,Telegram-SG,no-resolve

  # ===== 7. 常规海外（gfw_not_cn 已涵盖 twitter / x.com 等主流海外站点）=====
  - RULE-SET,gfw_not_cn,Default-Proxy

  # ===== 8. 国内直连与兜底 =====
  - RULE-SET,cn_domain,Domestic-Direct
  - RULE-SET,cn_ip,Domestic-Direct
  - MATCH,Default-Proxy
```


</details>

<details>
<summary><strong>模块七：本地离线一键防呆自检脚本 check_config.ps1 与配套模板（对应第 11 章）</strong></summary>


#### 1. 本地一键运行命令（纯离线校验，不连接任何远程服务器）
```powershell
powershell -ExecutionPolicy Bypass -File .\check_config.ps1
```

#### 2. 分组.txt（策略组真值基准文件）
```yaml
proxy-groups:
  # 1. 默认海外（常规海外与兜底）
  - name: Default-Proxy
    type: select
    proxies:
      - AMD1-SIN-IPv4
      - AMD2-SIN-IPv4
      - AMD2-PHX-IPv4
      - AMD1-SIN-IPv6
      - AMD2-SIN-IPv6
      - AMD2-PHX-IPv6

  # 2. TG自动
  - name: Telegram-SG
    type: url-test
    url: https://www.gstatic.com/generate_204
    interval: 900
    tolerance: 100
    lazy: true
    proxies:
      - AMD1-SIN-IPv4
      - AMD2-SIN-IPv4
      - AMD1-SIN-IPv6
      - AMD2-SIN-IPv6

  # 3. 微软全系
  - name: Microsoft-US
    type: select
    proxies:
      - AMD2-PHX-IPv4
      - AMD2-PHX-IPv6
      - AMD1-PHX-IPv4
      - AMD1-PHX-IPv6
      - DIRECT

  # 4. 谷歌全系
  - name: Google-US
    type: select
    proxies:
      - ARM-PHX-IPv4
      - ARM-PHX-IPv6
      - AMD1-PHX-IPv4
      - AMD1-PHX-IPv6

  # 5. 国内直连
  - name: Domestic-Direct
    type: select
    proxies:
      - DIRECT

  # 6. 广告拦截
  - name: AdBlock
    type: select
    proxies:
      - REJECT
      - DIRECT
      - Default-Proxy
```

#### 3. 节点.txt（10 条双栈 VLESS-Reality 链接示例格式，供双向一致性比对与 v2rayN 应急导入）
```text
**IPv4**
vless://00000000-0000-4000-8000-000000000001@203.0.113.10:443?encryption=none&flow=xtls-rprx-vision&security=reality&support-x25519mlkem768=true&sni=www.vmware.com&fp=chrome&pbk=AQIDBAUGBwgJCgsMDQ4PEBESExQVFhcYGRobHB0eHyA&sid=0102030405&spx=%2F9aba6af9d39f271&type=tcp&headerType=none#ARM-PHX-IPv4

vless://00000000-0000-4000-8000-000000000002@203.0.113.11:443?encryption=none&flow=xtls-rprx-vision&security=reality&support-x25519mlkem768=true&sni=www.vmware.com&fp=chrome&pbk=ISIjJCUmJygpKissLS4vMDEyMzQ1Njc4OTo7PD0-P0A&sid=0102030405060708&spx=%2F02425c16ab59374&type=tcp&headerType=none#AMD1-PHX-IPv4

vless://00000000-0000-4000-8000-000000000003@203.0.113.12:443?encryption=none&flow=xtls-rprx-vision&security=reality&support-x25519mlkem768=true&sni=www.vmware.com&fp=chrome&pbk=QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVpbXF1eX2A&sid=112233445566&spx=%2F32ff1200137524b&type=tcp&headerType=none#AMD2-PHX-IPv4

vless://00000000-0000-4000-8000-000000000004@198.51.100.21:443?encryption=none&flow=xtls-rprx-vision&security=reality&support-x25519mlkem768=true&sni=www.python.org&fp=chrome&pbk=YWJjZGVmZ2hpamtsbW5vcHFyc3R1dnd4eXp7fH1-f4A&sid=a1b2c3d4&spx=%2Fcb36712e28c098e&type=tcp&headerType=none#AMD1-SIN-IPv4

vless://00000000-0000-4000-8000-000000000005@198.51.100.22:443?type=tcp&encryption=none&security=reality&support-x25519mlkem768=true&pbk=gYKDhIWGh4iJiouMjY6PkJGSk5SVlpeYmZqbnJ2en6A&fp=chrome&sni=www.python.org&sid=a1b2c3d4e5f607&spx=%2F16a561c03b2e28f&flow=xtls-rprx-vision#AMD2-SIN-IPv4

**IPv6**
vless://00000000-0000-4000-8000-000000000001@[2001:db8:100::10]:443?encryption=none&flow=xtls-rprx-vision&security=reality&support-x25519mlkem768=true&sni=www.vmware.com&fp=chrome&pbk=AQIDBAUGBwgJCgsMDQ4PEBESExQVFhcYGRobHB0eHyA&sid=0102030405&spx=%2F9aba6af9d39f271&type=tcp&headerType=none#ARM-PHX-IPv6

vless://00000000-0000-4000-8000-000000000002@[2001:db8:100::11]:443?encryption=none&flow=xtls-rprx-vision&security=reality&support-x25519mlkem768=true&sni=www.vmware.com&fp=chrome&pbk=ISIjJCUmJygpKissLS4vMDEyMzQ1Njc4OTo7PD0-P0A&sid=0102030405060708&spx=%2F02425c16ab59374&type=tcp&headerType=none#AMD1-PHX-IPv6

vless://00000000-0000-4000-8000-000000000003@[2001:db8:100::12]:443?encryption=none&flow=xtls-rprx-vision&security=reality&support-x25519mlkem768=true&sni=www.vmware.com&fp=chrome&pbk=QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVpbXF1eX2A&sid=112233445566&spx=%2F32ff1200137524b&type=tcp&headerType=none#AMD2-PHX-IPv6

vless://00000000-0000-4000-8000-000000000004@[2001:db8:200::21]:443?encryption=none&flow=xtls-rprx-vision&security=reality&support-x25519mlkem768=true&sni=www.python.org&fp=chrome&pbk=YWJjZGVmZ2hpamtsbW5vcHFyc3R1dnd4eXp7fH1-f4A&sid=a1b2c3d4&spx=%2Fcb36712e28c098e&type=tcp&headerType=none#AMD1-SIN-IPv6

vless://00000000-0000-4000-8000-000000000005@[2001:db8:200::22]:443?type=tcp&encryption=none&security=reality&support-x25519mlkem768=true&pbk=gYKDhIWGh4iJiouMjY6PkJGSk5SVlpeYmZqbnJ2en6A&fp=chrome&sni=www.python.org&sid=a1b2c3d4e5f607&spx=%2F16a561c03b2e28f&flow=xtls-rprx-vision#AMD2-SIN-IPv6
```

#### 4. check_config.ps1 完整源码（自动寻找本地 Mihomo 内核执行 -t 校验 + 节点/分组一致性 + 5 项防泄露与养号隔离门禁）
```powershell
#requires -Version 5.1
<#
.SYNOPSIS
    Mihomo 本地配置一键离线防呆自检脚本（纯本地运行，绝不连接任何远程服务器）
.DESCRIPTION
    依次执行 5 项离线检查：
    1. Mihomo 内核 -t 语法校验
    2. 节点.txt 与 Oracle.yaml 节点一致性与唯一性校验（双向集合等价）
    3. 分组.txt 与 Oracle.yaml 策略组一致性校验（含 url-test 参数）
    4. 规则与规则集完整性校验（非空断言、无未定义、无孤儿规则集、无重复规则）
    5. 安全、防泄露与养号隔离门禁校验
#>

[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OutputEncoding = [System.Text.Encoding]::UTF8

$ErrorActionPreference = 'Stop'
$baseDir = $PSScriptRoot
$yamlPath = Join-Path $baseDir 'Oracle.yaml'
$nodesTxtPath = Join-Path $baseDir '节点.txt'
$groupsTxtPath = Join-Path $baseDir '分组.txt'

$hasError = $false
$skippedKernel = $false

function Write-Pass($msg) {
    Write-Host "  [通过] $msg" -ForegroundColor Green
}

function Write-Warn($msg) {
    Write-Host "  [警告] $msg" -ForegroundColor Yellow
}

function Write-Fail($msg) {
    Write-Host "  [失败] $msg" -ForegroundColor Red
    $script:hasError = $true
}

# 剥离位于行首或空白之后、且不在单/双引号内的行内 # 注释（保留 URL 锚点如 #Default-Proxy）
function Strip-InlineComment([string]$line) {
    if ($null -eq $line) { return '' }
    $inSingle = $false
    $inDouble = $false
    for ($i = 0; $i -lt $line.Length; $i++) {
        $ch = $line[$i]
        if ($ch -eq '\' -and $inDouble -and ($i + 1 -lt $line.Length)) {
            $i++
            continue
        }
        if ($ch -eq '"' -and -not $inSingle) {
            $inDouble = -not $inDouble
            continue
        }
        if ($ch -eq "'" -and -not $inDouble) {
            $inSingle = -not $inSingle
            continue
        }
        if ($ch -eq '#' -and -not $inSingle -and -not $inDouble) {
            if ($i -eq 0 -or $line[$i - 1] -eq ' ' -or $line[$i - 1] -eq "`t") {
                return $line.Substring(0, $i).TrimEnd()
            }
        }
    }
    return $line.TrimEnd()
}

# 去除 YAML 标量值外层的单引号或双引号
function Unquote-YamlScalar([string]$val) {
    if ($null -eq $val) { return '' }
    $t = $val.Trim()
    if ($t.Length -ge 2) {
        if (($t.StartsWith('"') -and $t.EndsWith('"')) -or ($t.StartsWith("'") -and $t.EndsWith("'"))) {
            return $t.Substring(1, $t.Length - 2)
        }
    }
    return $t
}

Write-Host "==================================================" -ForegroundColor Cyan
Write-Host "  Mihomo 本地配置离线自检开始" -ForegroundColor Cyan
Write-Host "==================================================" -ForegroundColor Cyan

foreach ($reqFile in @($yamlPath, $nodesTxtPath, $groupsTxtPath)) {
    if (-not (Test-Path -LiteralPath $reqFile)) {
        Write-Fail "缺少必要文件: $reqFile"
        exit 1
    }
}

$yamlRaw = [System.IO.File]::ReadAllText($yamlPath, [System.Text.Encoding]::UTF8)
$yamlLines = $yamlRaw -split "`r?`n"

# ------------------------------------------------------------
# 1. Mihomo 内核 -t 语法校验
# ------------------------------------------------------------
Write-Host "`n[1/5] Mihomo 内核语法校验 (-t)" -ForegroundColor White

$mihomoCandidates = @(
    (Join-Path $baseDir 'mihomo.exe'),
    (Join-Path $baseDir 'mihomo-windows-amd64.exe'),
    (Join-Path $baseDir 'mihomo-alpha.exe')
)
$cmdMihomo = Get-Command 'mihomo' -ErrorAction SilentlyContinue
if ($cmdMihomo) { $mihomoCandidates += $cmdMihomo.Source }

$sidecarDirs = @(
    (Join-Path $env:ProgramFiles 'Clash Verge'),
    (Join-Path $env:LOCALAPPDATA 'Programs\clash-party\resources\sidecar'),
    (Join-Path $env:LOCALAPPDATA 'Programs\mihomo-party\resources\sidecar'),
    (Join-Path $env:ProgramFiles 'Clash Party\resources\sidecar'),
    (Join-Path $env:ProgramFiles 'Mihomo Party\resources\sidecar')
)
foreach ($sd in $sidecarDirs) {
    if (Test-Path -LiteralPath $sd) {
        $foundVerge = Get-ChildItem -LiteralPath $sd -Filter 'verge-mihomo.exe' -ErrorAction SilentlyContinue | Select-Object -First 1
        if ($foundVerge) { $mihomoCandidates += $foundVerge.FullName }
        $foundAlpha = Get-ChildItem -LiteralPath $sd -Filter 'mihomo-alpha*.exe' -ErrorAction SilentlyContinue | Sort-Object Name | Select-Object -First 1
        if ($foundAlpha) { $mihomoCandidates += $foundAlpha.FullName }
        $foundAny = Get-ChildItem -LiteralPath $sd -Filter 'mihomo*.exe' -ErrorAction SilentlyContinue | Sort-Object Name | Select-Object -First 1
        if ($foundAny) { $mihomoCandidates += $foundAny.FullName }
    }
}

$mihomoExe = $null
foreach ($cand in $mihomoCandidates) {
    if ($cand -and (Test-Path -LiteralPath $cand)) {
        $mihomoExe = $cand
        break
    }
}

if (-not $mihomoExe) {
    $skippedKernel = $true
    Write-Warn "未检测到本地 mihomo 可执行文件，跳过 -t 内核校验。如需启用，请将 mihomo.exe 放到脚本同目录。"
} else {
    $workDir = Join-Path $env:TEMP 'mihomo_local_check'
    if (-not (Test-Path -LiteralPath $workDir)) { New-Item -ItemType Directory -Force -Path $workDir | Out-Null }
    $prevEAP = $ErrorActionPreference
    $ErrorActionPreference = 'Continue'
    try {
        $rawOut = & $mihomoExe -t -d $workDir -f $yamlPath 2>&1
        $exitCode = $LASTEXITCODE
    } finally {
        $ErrorActionPreference = $prevEAP
    }
    $testOut = @($rawOut | ForEach-Object { if ($null -ne $_) { $_.ToString() } })
    $errLines = @($testOut | Where-Object { $_ -match 'level=(error|warning|fatal)' })
    $successLines = @($testOut | Where-Object { $_ -match 'test is successful' })
    if ($exitCode -eq 0 -and $errLines.Count -eq 0 -and $successLines.Count -gt 0) {
        Write-Pass "内核校验成功 ($([System.IO.Path]::GetFileName($mihomoExe)))，零错误零警告"
    } else {
        Write-Fail "内核校验未通过 (ExitCode=$exitCode)"
        $testOut | ForEach-Object { Write-Host "    $_" -ForegroundColor DarkGray }
    }
}

# ------------------------------------------------------------
# 2. 节点.txt <-> Oracle.yaml 双向一致性与唯一性校验
# ------------------------------------------------------------
Write-Host "`n[2/5] 节点.txt 与 Oracle.yaml 节点一致性校验" -ForegroundColor White

$nodeLines = [System.IO.File]::ReadAllLines($nodesTxtPath, [System.Text.Encoding]::UTF8) |
    ForEach-Object { $_.Trim() } |
    Where-Object { $_ -like 'vless://*' }

$txtNodes = @()
$txtNameSet = New-Object System.Collections.Generic.HashSet[string]
$txtNodeMap = @{}
$nodeAllOk = $true

foreach ($line in $nodeLines) {
    if ($line -notmatch '^vless://([^@]+)@(\[[^\]]+\]|[^:]+):(\d+)\?([^#]+)#(.+)$') {
        Write-Fail "节点.txt 存在无法解析的链接格式: $line"
        $nodeAllOk = $false
        continue
    }
    $uuid = $Matches[1]
    $server = $Matches[2].Trim('[', ']')
    $port = $Matches[3]
    $queryRaw = $Matches[4]
    $name = $Matches[5].Trim()

    if (-not $txtNameSet.Add($name)) {
        Write-Fail "节点.txt 存在重复节点名: $name"
        $nodeAllOk = $false
        continue
    }

    $q = @{}
    foreach ($pair in ($queryRaw -split '&')) {
        if ($pair -match '^([^=]+)=(.*)$') {
            $q[$Matches[1]] = [System.Uri]::UnescapeDataString($Matches[2])
        }
    }

    if ($q['support-x25519mlkem768'] -ne 'true') {
        Write-Fail "节点.txt [$name] 缺少 support-x25519mlkem768=true"
        $nodeAllOk = $false
    }

    $nodeObj = [PSCustomObject]@{
        name       = $name
        server     = $server
        port       = $port
        uuid       = $uuid
        servername = $q['sni']
        pbk        = $q['pbk']
        sid        = $q['sid']
        flow       = $q['flow']
        fp         = $q['fp']
        mlkem      = $q['support-x25519mlkem768']
    }
    $txtNodes += $nodeObj
    $txtNodeMap[$name] = $nodeObj
}

function Parse-YamlProxies([string[]]$lines) {
    $inProxies = $false
    $cur = $null
    $list = @()
    foreach ($rawLine in $lines) {
        $l = Strip-InlineComment $rawLine
        if ([string]::IsNullOrWhiteSpace($l)) { continue }
        if ($l -match '^proxies:\s*$') { $inProxies = $true; continue }
        if ($inProxies -and $l -match '^[a-zA-Z0-9_-]+:\s*(.+)?$') { break }
        if (-not $inProxies) { continue }
        if ($l -match '^\s*-\s*name:\s*(.+)$') {
            if ($cur) { $list += [PSCustomObject]$cur }
            $cur = @{ name = (Unquote-YamlScalar $Matches[1]) }
        } elseif ($cur -and $l -match '^\s+(type|network|tls|udp|server|port|uuid|flow|servername|client-fingerprint|public-key|short-id|support-x25519mlkem768):\s*(.+)$') {
            $cur[$Matches[1]] = Unquote-YamlScalar $Matches[2]
        }
    }
    if ($cur) { $list += [PSCustomObject]$cur }
    return $list
}

$yamlProxies = Parse-YamlProxies $yamlLines
$yamlNameSet = New-Object System.Collections.Generic.HashSet[string]
$yamlProxyMap = @{}
foreach ($yp in $yamlProxies) {
    if (-not $yamlNameSet.Add($yp.name)) {
        Write-Fail "Oracle.yaml 存在重复节点名: $($yp.name)"
        $nodeAllOk = $false
        continue
    }
    $yamlProxyMap[$yp.name] = $yp
}

if ($txtNodes.Count -eq 0) {
    Write-Fail "节点.txt 中未解析到任何有效 vless:// 节点"
    $nodeAllOk = $false
}
if ($yamlProxies.Count -eq 0) {
    Write-Fail "Oracle.yaml 中未解析到任何节点"
    $nodeAllOk = $false
}
if ($txtNodes.Count -ne $yamlProxies.Count) {
    Write-Fail "节点数量不一致：节点.txt=$($txtNodes.Count) 条，Oracle.yaml=$($yamlProxies.Count) 条"
    $nodeAllOk = $false
}

foreach ($tn in $txtNodes) {
    if (-not $yamlProxyMap.ContainsKey($tn.name)) {
        Write-Fail "Oracle.yaml 缺少节点: $($tn.name)"
        $nodeAllOk = $false
        continue
    }
    $yp = $yamlProxyMap[$tn.name]
    $checks = @(
        @('server', $tn.server, $yp.server),
        @('port', $tn.port, $yp.port),
        @('uuid', $tn.uuid, $yp.uuid),
        @('servername', $tn.servername, $yp.servername),
        @('public-key', $tn.pbk, $yp.'public-key'),
        @('short-id', $tn.sid, $yp.'short-id'),
        @('flow', $tn.flow, $yp.flow),
        @('client-fingerprint', $tn.fp, $yp.'client-fingerprint'),
        @('support-x25519mlkem768', $tn.mlkem, $yp.'support-x25519mlkem768')
    )
    foreach ($c in $checks) {
        if ($c[1] -ne $c[2]) {
            Write-Fail "节点 [$($tn.name)] 字段 $($c[0]) 不一致：节点.txt='$($c[1])' vs yaml='$($c[2])'"
            $nodeAllOk = $false
        }
    }
}

foreach ($yp in $yamlProxies) {
    if (-not $txtNodeMap.ContainsKey($yp.name)) {
        Write-Fail "Oracle.yaml 存在 节点.txt 中未定义的多余节点: $($yp.name)"
        $nodeAllOk = $false
    }
    # 传输层与开关固定值校验（节点.txt 链接不含这些字段，只能校验 yaml 自身是否被误改）
    foreach ($fixed in @(
        @('type', 'vless'),
        @('network', 'tcp'),
        @('tls', 'true'),
        @('udp', 'true')
    )) {
        if ($yp.($fixed[0]) -ne $fixed[1]) {
            Write-Fail "节点 [$($yp.name)] 字段 $($fixed[0]) 必须为 '$($fixed[1])'（当前='$($yp.($fixed[0]))'）"
            $nodeAllOk = $false
        }
    }
}

if ($nodeAllOk -and $txtNodes.Count -gt 0 -and $txtNodes.Count -eq $yamlProxies.Count) {
    Write-Pass "全部 $($txtNodes.Count) 条节点双向唯一，9 项凭据字段逐字匹配，type/network/tls/udp 固定值正确，均含 support-x25519mlkem768=true"
}

# ------------------------------------------------------------
# 3. 分组.txt <-> Oracle.yaml 策略组一致性校验
# ------------------------------------------------------------
Write-Host "`n[3/5] 分组.txt 与 Oracle.yaml 策略组一致性校验" -ForegroundColor White

function Parse-ProxyGroups([string[]]$lines) {
    $inGroups = $false
    $inList = $false
    $cur = $null
    $groups = @()
    foreach ($rawLine in $lines) {
        $l = Strip-InlineComment $rawLine
        if ([string]::IsNullOrWhiteSpace($l)) { continue }
        if ($l -match '^proxy-groups:\s*$') { $inGroups = $true; continue }
        if ($inGroups -and $l -match '^[a-zA-Z0-9_-]+:\s*(.+)?$') { break }
        if (-not $inGroups) { continue }
        if ($l -match '^\s*-\s*name:\s*(.+)$') {
            if ($cur) { $groups += [PSCustomObject]$cur }
            $cur = @{
                name      = (Unquote-YamlScalar $Matches[1])
                type      = ''
                url       = ''
                interval  = ''
                tolerance = ''
                lazy      = ''
                proxies   = @()
            }
            $inList = $false
        } elseif ($cur -and $l -match '^\s+(type|url|interval|tolerance|lazy):\s*(.+)$') {
            $cur[$Matches[1]] = Unquote-YamlScalar $Matches[2]
            $inList = $false
        } elseif ($cur -and $l -match '^\s+proxies:\s*$') {
            $inList = $true
        } elseif ($cur -and $inList -and $l -match '^\s+-\s*(.+)$') {
            $cur.proxies += (Unquote-YamlScalar $Matches[1])
        } elseif ($cur -and $l -match '^\s+[a-zA-Z0-9_-]+:') {
            $inList = $false
        }
    }
    if ($cur) { $groups += [PSCustomObject]$cur }
    return $groups
}

$txtGroupLines = [System.IO.File]::ReadAllLines($groupsTxtPath, [System.Text.Encoding]::UTF8)
$txtGroups = Parse-ProxyGroups $txtGroupLines
$yamlGroups = Parse-ProxyGroups $yamlLines

$groupOk = $true
if ($txtGroups.Count -eq 0 -or $yamlGroups.Count -eq 0) {
    Write-Fail "分组.txt($($txtGroups.Count)) 或 Oracle.yaml($($yamlGroups.Count)) 未解析到策略组"
    $groupOk = $false
}

$txtGroupNames = New-Object System.Collections.Generic.HashSet[string]
foreach ($tg in $txtGroups) {
    if (-not $txtGroupNames.Add($tg.name)) {
        Write-Fail "分组.txt 存在重复策略组: $($tg.name)"
        $groupOk = $false
    }
}
$yamlGroupMap = @{}
$yamlGroupNames = New-Object System.Collections.Generic.HashSet[string]
foreach ($yg in $yamlGroups) {
    if (-not $yamlGroupNames.Add($yg.name)) {
        Write-Fail "Oracle.yaml 存在重复策略组: $($yg.name)"
        $groupOk = $false
        continue
    }
    $yamlGroupMap[$yg.name] = $yg
}

if ($txtGroups.Count -ne $yamlGroups.Count) {
    Write-Fail "分组数量不一致：分组.txt=$($txtGroups.Count)，Oracle.yaml=$($yamlGroups.Count)"
    $groupOk = $false
} elseif ($txtGroups.Count -gt 0) {
    for ($i = 0; $i -lt $txtGroups.Count; $i++) {
        $tg = $txtGroups[$i]
        $yg = $yamlGroups[$i]
        if ($tg.name -ne $yg.name -or $tg.type -ne $yg.type -or (($tg.proxies -join ',') -ne ($yg.proxies -join ','))) {
            Write-Fail "分组 [$($tg.name)] 名称/类型/成员列表与 yaml [$($yg.name)] 不一致"
            $groupOk = $false
        }
        if ($tg.type -eq 'url-test' -or $yg.type -eq 'url-test') {
            foreach ($attr in @('url', 'interval', 'tolerance', 'lazy')) {
                if ($tg.$attr -ne $yg.$attr) {
                    Write-Fail "url-test 分组 [$($tg.name)] 属性 $attr 不一致：分组.txt='$($tg.$attr)' vs yaml='$($yg.$attr)'"
                    $groupOk = $false
                }
            }
        }
        foreach ($m in $yg.proxies) {
            $isBuiltIn = ($m -in @('DIRECT', 'REJECT'))
            $isProxy = $yamlProxyMap.ContainsKey($m)
            $isOtherGroup = ($yamlGroupNames.Contains($m) -and $m -ne $yg.name)
            if (-not $isBuiltIn -and -not $isProxy -and -not $isOtherGroup) {
                Write-Fail "分组 [$($yg.name)] 引用了不存在或自循环的成员: $m"
                $groupOk = $false
            }
        }
    }
}

if ($groupOk) {
    Write-Pass "全部 $($yamlGroups.Count) 个策略组名称、类型、成员、顺序及 url-test 参数 100% 一致且引用合法"
}

# ------------------------------------------------------------
# 4. 规则与规则集完整性校验
# ------------------------------------------------------------
Write-Host "`n[4/5] 规则与规则集完整性校验" -ForegroundColor White

$definedProviders = New-Object System.Collections.Generic.HashSet[string]
$inProviders = $false
$providerIndentLen = -1
$ruleOk = $true

foreach ($rawLine in $yamlLines) {
    $l = Strip-InlineComment $rawLine
    if ([string]::IsNullOrWhiteSpace($l)) { continue }
    if ($l -match '^rule-providers:\s*$') { $inProviders = $true; continue }
    if ($inProviders -and $l -match '^[a-zA-Z0-9_-]+:\s*(.+)?$') { break }
    if (-not $inProviders) { continue }
    if ($l -match '^(\s+)([a-zA-Z0-9_-]+):\s*$') {
        $indentLen = $Matches[1].Length
        $pKey = $Matches[2]
        if ($providerIndentLen -eq -1) { $providerIndentLen = $indentLen }
        if ($indentLen -eq $providerIndentLen) {
            if (-not $definedProviders.Add($pKey)) {
                Write-Fail "rule-providers 中存在重复定义: $pKey"
                $ruleOk = $false
            }
        }
    }
}

if ($definedProviders.Count -eq 0) {
    Write-Fail "rule-providers 中未解析到任何规则集"
    $ruleOk = $false
}

$validTargets = New-Object System.Collections.Generic.HashSet[string]
[void]$validTargets.Add('DIRECT')
[void]$validTargets.Add('REJECT')
foreach ($yg in $yamlGroups) { [void]$validTargets.Add($yg.name) }

$usedProviders = New-Object System.Collections.Generic.HashSet[string]
$seenRules = New-Object System.Collections.Generic.HashSet[string]
$parsedRules = New-Object System.Collections.Generic.List[string]
$ruleCount = 0

# 提取 DNS 段引用的 rule-set:
$inDnsForRules = $false
foreach ($rawLine in $yamlLines) {
    $l = Strip-InlineComment $rawLine
    if ([string]::IsNullOrWhiteSpace($l)) { continue }
    if ($l -match '^dns:\s*$') { $inDnsForRules = $true; continue }
    if ($inDnsForRules -and $l -match '^[a-zA-Z0-9_-]+:\s*(.+)?$') { break }
    if (-not $inDnsForRules) { continue }
    foreach ($m in ([regex]::Matches($l, 'rule-set:([^"''\s\],]+(?:,[^"''\s\],]+)*)'))) {
        foreach ($rs in ($m.Groups[1].Value -split ',')) {
            $rsName = $rs.Trim()
            if ($rsName) {
                [void]$usedProviders.Add($rsName)
                if (-not $definedProviders.Contains($rsName)) {
                    Write-Fail "DNS 引用了未定义的 rule-set: $rsName"
                    $ruleOk = $false
                }
            }
        }
    }
}

$inRules = $false
foreach ($rawLine in $yamlLines) {
    $l = Strip-InlineComment $rawLine
    if ([string]::IsNullOrWhiteSpace($l)) { continue }
    if ($l -match '^rules:\s*$') { $inRules = $true; continue }
    if ($inRules -and $l -match '^[a-zA-Z0-9_-]+:\s*(.+)?$') { break }
    if (-not $inRules) { continue }
    if ($l -match '^\s*-\s*(.+)$') {
        $rule = Unquote-YamlScalar $Matches[1]
        $ruleCount++
        [void]$parsedRules.Add($rule)
        if (-not $seenRules.Add($rule)) {
            Write-Fail "存在重复规则: $rule"
            $ruleOk = $false
        }
        foreach ($m in ([regex]::Matches($rule, 'RULE-SET,([a-zA-Z0-9_-]+)'))) {
            $pName = $m.Groups[1].Value
            [void]$usedProviders.Add($pName)
            if (-not $definedProviders.Contains($pName)) {
                Write-Fail "规则引用了未定义的 rule-provider [$pName]: $rule"
                $ruleOk = $false
            }
        }
        $clean = $rule -replace ',no-resolve$', ''
        $target = ($clean -split ',')[-1].Trim()
        if (-not $validTargets.Contains($target)) {
            Write-Fail "规则目标 [$target] 不在已定义的策略组中: $rule"
            $ruleOk = $false
        }
    }
}

if ($ruleCount -eq 0) {
    Write-Fail "rules 中未解析到任何分流规则"
    $ruleOk = $false
}

$orphans = @()
foreach ($dp in $definedProviders) {
    if (-not $usedProviders.Contains($dp)) { $orphans += $dp }
}
if ($orphans.Count -gt 0) {
    Write-Fail "存在未使用的孤儿 rule-provider: $($orphans -join ', ')"
    $ruleOk = $false
}

if ($ruleOk) {
    Write-Pass "共检查 $ruleCount 条规则与 $($definedProviders.Count) 个规则集：非空、零未定义、零孤儿、零重复"
}

# ------------------------------------------------------------
# 5. 安全、防泄露与养号隔离门禁校验
# ------------------------------------------------------------
Write-Host "`n[5/5] 安全、防泄露与养号隔离门禁校验" -ForegroundColor White

$guardOk = $true

# 解析顶层 allow-lan、tun 子树与完整 dns 子树（逐行状态机，不受段落先后顺序/空行/缩进差异影响）
$allowLanVal = ''
$inTun = $false
$tunSection = ''
$tunChildIndent = -1
$tunEnable = ''
$tunStrictRoute = ''
$tunDnsHijacks = @()
$tunRouteExcludes = @()

$inDns = $false
$dnsSection = ''
$dnsChildIndent = -1
$dnsListen = ''
$dnsRespectRules = ''
$fakeIpFilters = @()
$dnsNameservers = @()
$proxyServerNameservers = @()
$nsPolicyKeys = @()
$nsPolicyValues = @()

foreach ($rawLine in $yamlLines) {
    $l = Strip-InlineComment $rawLine
    if ([string]::IsNullOrWhiteSpace($l)) { continue }

    if ($l -match '^[a-zA-Z0-9_-]+:\s*(.*)$') {
        $inTun = $false
        $inDns = $false
        if ($l -match '^allow-lan:\s*(.+)$') {
            $allowLanVal = Unquote-YamlScalar $Matches[1]
        } elseif ($l -match '^tun:\s*$') {
            $inTun = $true
            $tunSection = ''
        } elseif ($l -match '^dns:\s*$') {
            $inDns = $true
            $dnsSection = ''
        }
        continue
    }

    if ($inTun) {
        if ($l -match '^(\s+)([a-zA-Z0-9_-]+):\s*(.*)$') {
            $ind = $Matches[1].Length
            $key = $Matches[2]
            $val = Unquote-YamlScalar $Matches[3]
            if ($tunChildIndent -eq -1) { $tunChildIndent = $ind }
            if ($ind -eq $tunChildIndent) {
                $tunSection = $key
                if ($key -eq 'enable') { $tunEnable = $val }
                elseif ($key -eq 'strict-route') { $tunStrictRoute = $val }
                continue
            }
        }
        if ($tunSection -eq 'dns-hijack' -and $l -match '^\s+-\s*(.+)$') {
            $tunDnsHijacks += Unquote-YamlScalar $Matches[1]
        } elseif ($tunSection -eq 'route-exclude-address' -and $l -match '^\s+-\s*(.+)$') {
            $tunRouteExcludes += Unquote-YamlScalar $Matches[1]
        }
        continue
    }

    if ($inDns) {
        if ($l -match '^(\s+)([a-zA-Z0-9_-]+):\s*(.*)$') {
            $ind = $Matches[1].Length
            $key = $Matches[2]
            $val = Unquote-YamlScalar $Matches[3]
            if ($dnsChildIndent -eq -1) { $dnsChildIndent = $ind }
            if ($ind -eq $dnsChildIndent) {
                $dnsSection = $key
                if ($key -eq 'listen') { $dnsListen = $val }
                elseif ($key -eq 'respect-rules') { $dnsRespectRules = $val }
                continue
            }
        }

        if ($dnsSection -eq 'fake-ip-filter' -and $l -match '^\s+-\s*(.+)$') {
            $fakeIpFilters += Unquote-YamlScalar $Matches[1]
        } elseif ($dnsSection -eq 'nameserver' -and $l -match '^\s+-\s*(.+)$') {
            $dnsNameservers += Unquote-YamlScalar $Matches[1]
        } elseif ($dnsSection -eq 'proxy-server-nameserver' -and $l -match '^\s+-\s*(.+)$') {
            $proxyServerNameservers += Unquote-YamlScalar $Matches[1]
        } elseif ($dnsSection -eq 'nameserver-policy') {
            if ($l -match '^\s+-\s*(.+)$') {
                $nsPolicyValues += Unquote-YamlScalar $Matches[1]
            } elseif ($l -match '^\s+(.+?):\s*$') {
                $kRaw = $Matches[1].Trim()
                if (-not $kRaw.StartsWith('-')) {
                    $nsPolicyKeys += Unquote-YamlScalar $kRaw
                }
            }
        }
    }
}

if ($allowLanVal -ne 'false') {
    Write-Fail "allow-lan 未设置为 false (当前='$allowLanVal')"
    $guardOk = $false
}

# TUN 严格路由与排除网段防泄露门禁
if ($tunEnable -ne 'true') {
    Write-Fail "tun.enable 未开启为 true (当前='$tunEnable')"
    $guardOk = $false
}
if ($tunStrictRoute -ne 'true') {
    Write-Fail "tun.strict-route 未开启为 true (当前='$tunStrictRoute'，Windows 下关闭会导致 SMHNR 泄露本地运营商 DNS)"
    $guardOk = $false
}
if (($tunDnsHijacks -notcontains 'any:53') -or ($tunDnsHijacks -notcontains 'tcp://any:53')) {
    Write-Fail "tun.dns-hijack 必须同时包含 any:53 与 tcp://any:53 (当前='$($tunDnsHijacks -join ', ')')"
    $guardOk = $false
}
foreach ($exAddr in $tunRouteExcludes) {
    if ($exAddr -match '^(0\.0\.0\.0|::/|192\.168\.0\.0/16|192\.168\.100\.)') {
        Write-Fail "tun.route-exclude-address 严禁包含本机网段或全局网段 [$exAddr]（会导致发往网关的 DNS 绕过 TUN 泄露）"
        $guardOk = $false
    }
}

if ($dnsListen -notmatch '^127\.0\.0\.1:\d+$') {
    Write-Fail "dns.listen 未收口绑定至 127.0.0.1:<端口> (当前='$dnsListen')"
    $guardOk = $false
}
if ($dnsRespectRules -ne 'true') {
    Write-Fail "dns.respect-rules 未开启为 true (当前='$dnsRespectRules')"
    $guardOk = $false
}

$fakeJoin = $fakeIpFilters -join "`n"
if ($fakeIpFilters.Count -eq 0) {
    Write-Fail "dns.fake-ip-filter 为空"
    $guardOk = $false
}
if ($fakeJoin -match '(?i)stun') {
    Write-Fail "fake-ip-filter 中不应包含 STUN 放行（存在 WebRTC 泄露风险）"
    $guardOk = $false
}
if (($fakeIpFilters -notcontains 'rule-set:private') -or ($fakeIpFilters -notcontains 'rule-set:cn_domain')) {
    Write-Fail "fake-ip-filter 缺少 rule-set:private 或 rule-set:cn_domain"
    $guardOk = $false
}

if ($dnsNameservers.Count -eq 0) {
    Write-Fail "dns.nameserver 为空"
    $guardOk = $false
} else {
    foreach ($ns in $dnsNameservers) {
        if ($ns -match '8\.8\.8\.8|8\.8\.4\.4|2001:4860:') {
            Write-Fail "dns.nameserver 不应包含 Google DNS ($ns)，会命中 google_ip 串扰 Google 养号专线 ARM-PHX-IPv4"
            $guardOk = $false
        }
        if ($ns -notmatch '#([A-Za-z0-9_-]+)(?:&.+)?$') {
            Write-Fail "dns.nameserver 必须显式绑定代理策略组（如 #Default-Proxy，防裸 IP/DoT/DoH 直出泄露）: $ns"
            $guardOk = $false
        } else {
            $nsTarget = $Matches[1]
            if (($nsTarget -in @('DIRECT', 'Domestic-Direct')) -or (-not $validTargets.Contains($nsTarget))) {
                Write-Fail "dns.nameserver 绑定的代理策略组非法或为直连: $nsTarget"
                $guardOk = $false
            }
        }
    }
}

$nsPolicyJoin = $nsPolicyKeys -join ','
foreach ($mustDom in @('msftconnecttest.com', 'msftncsi.com', 'windowsupdate.com', 'delivery.mp.microsoft.com', 'update.microsoft.com', 'push.apple.com', 'time.asia.apple.com')) {
    if ($nsPolicyJoin -notmatch [regex]::Escape($mustDom)) {
        Write-Fail "dns.nameserver-policy 缺少直连 DNS 域名: $mustDom"
        $guardOk = $false
    }
}
if ($nsPolicyValues.Count -eq 0) {
    Write-Fail "dns.nameserver-policy 上游 DNS 列表为空"
    $guardOk = $false
} else {
    foreach ($pv in ($nsPolicyValues + $proxyServerNameservers)) {
        if ($pv -match '8\.8\.8\.8|8\.8\.4\.4|1\.1\.1\.1|9\.9\.9\.9') {
            Write-Fail "国内/代理引导 DNS 列表不应包含海外公共 DNS: $pv"
            $guardOk = $false
        }
        if ($pv -match '^https?://' -and $pv -notmatch '#DIRECT(?:&.+)?$') {
            Write-Fail "国内 DoH 建议显式绑定 #DIRECT 防冷启动绕路海外: $pv"
            $guardOk = $false
        }
    }
}

# 养号隔离门禁
if (-not $yamlGroupMap.ContainsKey('Google-US')) {
    Write-Fail "缺少 Google-US 策略组"
    $guardOk = $false
} else {
    $gGroup = $yamlGroupMap['Google-US']
    if ($gGroup.type -ne 'select' -or $gGroup.proxies.Count -eq 0 -or $gGroup.proxies[0] -ne 'ARM-PHX-IPv4') {
        Write-Fail "Google-US 必须为 select 且默认首位锁死 ARM-PHX-IPv4"
        $guardOk = $false
    }
}

if (-not $yamlGroupMap.ContainsKey('Default-Proxy')) {
    Write-Fail "缺少 Default-Proxy 策略组"
    $guardOk = $false
} else {
    $gpGroup = $yamlGroupMap['Default-Proxy']
    foreach ($m in $gpGroup.proxies) {
        if ($m -match '^(ARM-PHX|AMD1-PHX)') {
            Write-Fail "Default-Proxy 严禁包含 Google 养号专用节点 [$m]（防日常流量污染养号 IP）"
            $guardOk = $false
        }
    }
}

# 私有纯 IP、STUN/NTP、cn_ip no-resolve、精确 QUIC 443 拦截及末尾兜底顺序门禁
$quicIdx = -1
for ($idx = 0; $idx -lt $parsedRules.Count; $idx++) {
    if ($parsedRules[$idx] -match '\(NETWORK,UDP\)' -and $parsedRules[$idx] -match '\(DST-PORT,443\)' -and $parsedRules[$idx] -match ',REJECT$') {
        $quicIdx = $idx
        break
    }
}
if ($quicIdx -lt 0) {
    Write-Fail "rules 缺少海外 QUIC (UDP 443) REJECT 拦截规则"
    $guardOk = $false
} else {
    $preQuicMustRules = @(
        'IP-CIDR,127.0.0.0/8,Domestic-Direct,no-resolve',
        'IP-CIDR,10.0.0.0/8,Domestic-Direct,no-resolve',
        'IP-CIDR,172.16.0.0/12,Domestic-Direct,no-resolve',
        'IP-CIDR,192.168.0.0/16,Domestic-Direct,no-resolve',
        'IP-CIDR,169.254.0.0/16,Domestic-Direct,no-resolve',
        'IP-CIDR6,::1/128,Domestic-Direct,no-resolve',
        'IP-CIDR6,fc00::/7,Domestic-Direct,no-resolve',
        'IP-CIDR6,fe80::/10,Domestic-Direct,no-resolve',
        'AND,((NETWORK,UDP),(DST-PORT,123)),Domestic-Direct',
        'RULE-SET,cn_ip,Domestic-Direct,no-resolve'
    )
    foreach ($reqRule in $preQuicMustRules) {
        $rIdx = $parsedRules.IndexOf($reqRule)
        if ($rIdx -lt 0) {
            Write-Fail "rules 缺少前置直连规则: $reqRule"
            $guardOk = $false
        } elseif ($rIdx -gt $quicIdx) {
            Write-Fail "规则 [$reqRule] 必须排在海外 QUIC REJECT 之前，防内网/校时/国内纯 IP 误杀"
            $guardOk = $false
        }
    }

    $cnIpPreIdx = $parsedRules.IndexOf('RULE-SET,cn_ip,Domestic-Direct,no-resolve')
    foreach ($stunRule in @(
        'DST-PORT,3478,REJECT',
        'DST-PORT,3479,REJECT',
        'DST-PORT,5349,REJECT',
        'AND,((NETWORK,UDP),(DST-PORT,19302)),REJECT',
        'DOMAIN-REGEX,(^|\.)stuns?([0-9]+|-[0-9a-z-]+)?\.,REJECT'
    )) {
        $sIdx = $parsedRules.IndexOf($stunRule)
        if ($sIdx -lt 0) {
            Write-Fail "rules 缺少公网 WebRTC STUN 防泄露拦截规则: $stunRule"
            $guardOk = $false
        } elseif ($cnIpPreIdx -ge 0 -and $sIdx -gt $cnIpPreIdx) {
            Write-Fail "公网 STUN 拦截规则 [$stunRule] 必须排在 RULE-SET,cn_ip,Domestic-Direct,no-resolve 之前，防国内纯 IP STUN 泄露真实宽带 IP"
            $guardOk = $false
        }
    }

    $tailCnIpIdx = $parsedRules.IndexOf('RULE-SET,cn_ip,Domestic-Direct')
    if ($tailCnIpIdx -lt 0 -or $tailCnIpIdx -lt $quicIdx) {
        Write-Fail "rules 末尾缺少不带 no-resolve 的 RULE-SET,cn_ip,Domestic-Direct 兜底规则"
        $guardOk = $false
    }
}

if ($parsedRules.Count -eq 0 -or $parsedRules[$parsedRules.Count - 1] -ne 'MATCH,Default-Proxy') {
    Write-Fail "rules 末条必须为 MATCH,Default-Proxy"
    $guardOk = $false
}

if ($guardOk) {
    Write-Pass "allow-lan、TUN 严格路由/排除网段、DNS 绑组与 #DIRECT、防 TCP/UDP STUN 泄露、NTP 直连、养号隔离与 QUIC 顺序门禁全部正常"
}

Write-Host "`n==================================================" -ForegroundColor Cyan
if ($hasError) {
    Write-Host "  自检未通过，请根据上方 [失败] 项修复后再试！" -ForegroundColor Red
    exit 1
} elseif ($skippedKernel) {
    Write-Host "  其余 4 项本地自检已通过（[1/5] 因缺少内核已跳过）！" -ForegroundColor Yellow
    exit 0
} else {
    Write-Host "  全部 5 项本地自检均已通过！" -ForegroundColor Green
    exit 0
}
```


</details>