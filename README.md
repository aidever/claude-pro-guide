> 分享 1.99/月 100G 家宽（推荐马来西亚和台湾两个节点，欺诈值最低，也可自行用 IP 检测站查询欺诈值）：https://xn--9kqv4zdq7a.com/#/register?code=ghdGdTWK
> 分享 1.5/月 非家宽节点：https://pqjc.site/register?code=arLRMx99&cover=sfw
> 分享 CN2 GIA 中转（仅日本和美国，给家宽加速用，具体怎么用问 AI）：https://justmysocks.net/members/aff.php?aff=40368
# Claude Pro 安卓自助订阅完整教程（独享家宽 IP + DevBan + LookLook + FlClash）

> 📚 **本仓库教程导航**：
> - **云端全套 + 安卓自订阅方案（当前页面）**：独享家宽 IP + DevBan（WireGuard 透明代理容器）+ Facet 云端指纹浏览器 + LookLook + FlClash 完整实操。
> - **本地电脑部署 Claude Code 方案**：👉 **[Claude Code 新手部署教程：家宽 VPS + `ssfp` + AdsPower + `claude-env`](docs/claude-code-tutorial.md)**（适合已有账号，在本地用 Clash Verge / Docker Clash + AdsPower + `claude-env` 隔离运行 Claude 网页版与 Claude Code）。

> **重要前提：本教程仅支持安卓手机（Android），不支持 iPhone / iOS。**
>
> 本文是一份从零开始、面向新手的完整实操手册，带你一步步搭好干净的**独享家宽指纹环境（`ssfp` + DevBan + Facet + LookLook）**，并通过**安卓 Google Play** 使用国内 Visa 信用卡自助订阅 Claude Pro。

---

## ⚠️ 免责声明与风险提示（请先看完再动手）

1. **仅供学习与技术交流**：本仓库内容仅用于记录云端开发环境隔离、流量指纹代理及海外正版软件合规订阅的技术方案，请自觉遵守当地法律法规与相关平台服务条款。
2. **不保证 100% 成功（请务必知悉）**：Google 与 Anthropic 的风控策略会动态调整。**即使购买了独享家宽 IP，依然存在 Google 账号注册失败、触发风控验证、或支付失败 / 触发 KYC 审核的概率**（受 IP 历史信誉、银行卡发卡行、手机环境等多种因素影响）。请先评估好服务器与 IP 成本，理性决策，所有操作风险与费用需自行承担。
3. **实测说明与推广致谢**：
   - 作者本人按照本套流程**已实测成功跑通 3 个账号**，所用的独享家宽 IP 均购买自 **aaitr**。
   - 如果你正好打算购置家宽 IP，并且觉得这份保姆级教程帮到了你，欢迎通过作者的邀请链接下单支持一下：👉 **[点击前往 aaitr 选购独享家宽 IP](https://www.aaitr.com/aff.php?aff=962)**。你的每一次支持都是我持续更新和维护开源工具（DevBan / Facet / LookLook / ssfp）的最大动力，非常感谢！

---

## 一、整体思路：为什么要这么做？

很多人在国内直接买成品号、或者用普通机场 IP 绑卡订阅 Claude，很容易遇到「刚付完款就封号」或「注册阶段直接卡死」。本方案的核心思路只有一句话：**让你的电脑端浏览器和安卓手机端，在同一个干净的独享家宽 IP 下，分别呈现最真实的系统流量指纹**。

整个链路只有 3 个角色：

1. **aaitr 独享家宽 VPS（安装 `ssfp`）**：
   负责提供纯净的住宅出口 IP，并利用内核级 eBPF 技术模拟真实操作系统的 TCP 流量指纹：
   - 生成一个 **`windows` 指纹节点** → 给洛杉矶服务器上的 Windows 指纹浏览器使用；
   - 生成一个 **`android` 指纹节点** → 给你的安卓手机 FlClash 使用。
2. **洛杉矶 VPS（安装 DevBan + Facet + LookLook）**：
   采用**指纹浏览器与工作区容器彻底解耦**的双通道架构：
   - **云端 Windows 指纹浏览器（Facet）**：绑定本机 `mihomo`（关闭 TUN）的专属代理端口（`127.0.0.1:17892`），走 `ssfp` 的 Windows 指纹出口。我们在这里注册全新 Google 账号并首次登录 `claude.ai`，以后日常网页端使用 Claude 也全在这里完成；
   - **隔离工作区容器（`client-vps` + LookLook）**：采用 **WireGuard L3 透明代理隧道（`wg0`）+ `nftables` 硬防漏结界（`devproxy_wg`）**，容器内所有命令行/AI 工具（如 Claude Code）**无需配置任何代理环境变量**即可全局透明走出口机，且与宿主机直连流量完全隔离。
3. **你的安卓手机（安装 FlClash + Google Play）**：
   新号静置 **5 小时** 后，手机通过 FlClash 挂上同一个家宽 IP 的 **Android 流量指纹**（如果直连延迟太高，用你自己的香港/日本/新加坡节点做链式代理中转），在干净的 Google Play 里绑定 Visa 信用卡（实测**招商银行 Visa 信用卡**无问题）完成 Claude Pro 订阅，**订完立刻卸载 Claude App**，后续每月自动扣款续费。

---

## 二、准备清单

开始前，请确认你手头有以下东西：

| 准备项 | 具体要求 | 说明 |
|---|---|---|
| **安卓手机** | 1 台（需自带或已装好 Google Play 商店） | **仅支持安卓**，用于扫码验证与 Google Play 扣款 |
| **Visa 信用卡** | 支持外币消费的实体 Visa 信用卡 | 实测 **招商银行 Visa 信用卡** 没问题 |
| **独享家宽 IP VPS** | Linux KVM 架构（内核 ≥ 5.10，Debian 12/13 或 Ubuntu 22.04+） | 推荐通过 [aaitr](https://www.aaitr.com/aff.php?aff=962) 购买独享住宅 IP |
| **洛杉矶 VPS** | **Debian 13 (trixie) x86_64 (amd64)**，推荐 ≥ 4核 8G 内存 / 40G SSD | 用来跑 DevBan + Facet 指纹浏览器 + LookLook |
| **中转节点（可选）** | 你自己日常用的香港 / 日本 / 新加坡代理节点 | 仅当手机直连家宽 IP 延迟太高时，用来组链式代理 |

> 小白提示：SSH 连服务器可以用电脑自带的终端（macOS 终端 / Windows PowerShell），命令都是 `ssh root@你的服务器IP`，输入密码（输入时屏幕不会显示星号，直接输完按回车就行）。

---

## 三、第一步：购买 aaitr 独享家宽 IP 并搭建 `ssfp` 服务

前往 **[aaitr 官网](https://www.aaitr.com/aff.php?aff=962)** 购买一台独享家宽 IP 的 VPS（建议选美国住宅 IP，系统选 **Debian 12 / 13** 或 **Ubuntu 22.04 / 24.04**，确认是 KVM 架构，OpenVZ/LXC 无法加载 eBPF 指纹模块）。

拿到家宽 VPS 的 IP 和 `root` 密码后，SSH 登录上去，依次执行下面几条命令。

### 1. 一键安装 `ssfp` 指纹代理服务

> 把下面命令中的 `<家宽公网IP>` 替换成你买到的真实 IP（去掉尖括号），默认监听 `8388` 端口并自动放行防火墙：

```bash
curl -fsSL https://raw.githubusercontent.com/aidever/ssfp/main/install.sh | sudo bash -s -- --port 8388 --host <家宽公网IP> --open-firewall
```

*(如果你的家宽商家后台还有云安全组/防火墙面板，记得顺手把 **TCP 和 UDP 的 `8388` 端口** 放行。)*

### 2. 创建用户，并分别生成 Windows 和 Android 两个指纹设备

我们创建一个叫 `claude` 的用户，然后给它添加两个设备：
- `win`：使用 **`windows`** 系统指纹（给下一步的 DevBan 浏览器用）
- `phone`：使用 **`android`** 系统指纹（给后面安卓手机 FlClash 用）

```bash
# 1. 创建用户
ssfp ctl user add claude

# 2. 添加 Windows 流量指纹设备（给洛杉矶 DevBan 用）
ssfp ctl dev add claude win windows

# 3. 添加 Android 流量指纹设备（给安卓手机 FlClash 用）
ssfp ctl dev add claude phone android

# 4. 自检一下链路是否正常
ssfp ctl dev test claude/win
```

### 3. 导出节点配置（保存好备用！）

运行下面两条命令，把输出的内容复制保存在你本地的记事本里：

```bash
# 查看完整的 Clash / Mihomo YAML 节点配置（包含 win 和 phone 两个节点）
ssfp ctl sub claude

# 单独查看手机端 phone 的分享链接（如果直连不卡，FlClash 可直接导入）
ssfp ctl dev link claude/phone
```

你会看到类似下面两行核心节点信息（后面配置 DevBan 和 FlClash 都会用到）：

```yaml
- {name: "claude-win",   type: ss, server: "<家宽公网IP>", port: 8388, cipher: 2022-blake3-aes-128-gcm, password: "<服务端PSK>:<win设备密钥>",   udp: true}
- {name: "claude-phone", type: ss, server: "<家宽公网IP>", port: 8388, cipher: 2022-blake3-aes-128-gcm, password: "<服务端PSK>:<phone设备密钥>", udp: true}
```

> 更多 `ssfp` 用法可参考公开仓库：[aidever/ssfp](https://github.com/aidever/ssfp)。

---

## 四、第二步：在洛杉矶 VPS 上保姆级安装 DevBan + Facet + LookLook

现在去买一台**美国洛杉矶**的 VPS（因为离美国家宽近、国内直连延迟也友好），系统选 **Debian 13 (trixie) amd64**，配置建议 **≥ 4 核 CPU / 8 GB 内存 / 40 GB SSD**（每个云端指纹浏览器大约占用 0.5–1.5 GB 内存）。

SSH 以 `root` 登录洛杉矶服务器，严格按以下 **6 个小步骤** 复制粘贴执行即可。

### 4.1 宿主机基础加固（防内存爆掉，强烈建议先做）

Debian 13 默认会把 `/tmp` 挂成内存盘（`tmpfs`），且很多 VPS 默认没有 Swap，跑浏览器容易内存吃紧导致卡死。先花 1 分钟做一下基础加固并重启：

```bash
# 1. 创建 4G Swap 虚拟内存
if ! swapon --show | grep -q .; then
  fallocate -l 4G /swapfile
  chmod 600 /swapfile
  mkswap /swapfile
  swapon /swapfile
  grep -q '^/swapfile ' /etc/fstab || echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi

# 2. 禁用 /tmp 内存盘，改为正常落盘
systemctl mask tmp.mount

# 3. 重启一次让设置生效
reboot
```

等 30 秒重新 SSH 连上去，输入下面两条命令确认生效：

```bash
free -h        # 看到 Swap 一行是 4.0Gi 就对了
df -hT /tmp    # 看到 Type 不是 tmpfs（比如是 ext4）就对了
```

### 4.2 放行防火墙与云厂商安全组端口

如果你的云厂商后台有**安全组 / 防火墙**，请先按归属放行以下端口：

| 端口 / 协议 | 归属 | 用途与说明 |
|---|---|---|
| `22/tcp` | 宿主机（直连） | 宿主机 SSH（不受容器 WireGuard 防漏影响） |
| `333/tcp` | 宿主机（直连） | DevBan 管理后台 `/devban` 与浏览器门户 `/b/` |
| `7878/tcp` | 宿主机（直连） | Facet 原生客户端连接端口（TLS 1.3） |
| `2222/tcp` | 客户容器（1:1 NAT） | 客户容器 SSH（经 `ct mark 0x1010` 对称原路回包） |
| `1234/tcp` | 客户容器（1:1 NAT） | 容器内 LookLook HTTPS 控制台 |
| `80/tcp`、`443/tcp` | 客户容器（1:1 NAT） | Web 服务与 LookLook Let's Encrypt 证书自动签发 |
| `50000-50031/udp` | 客户容器（1:1 NAT） | LookLook WebRTC 加速（对称原路回包） |
| `51820/udp` | **WireGuard 出口机** | 仅在出口机侧放行（洛杉矶宿主机作为 WG 客户端主动连接，无需入站放行） |

*(注意：`1333`、`9090`、`17891-17894` 是仅限本机/内网的内部端口，**千万不要**对公网放行。)*

如果服务器内需要启用 `ufw` 防火墙，直接复制下面整段命令一键配置（如果只用云厂商安全组管理，可跳过 `ufw`）：

```bash
apt-get update -qq && apt-get install -y -qq ufw

# 允许容器网桥转发（非常关键，不设的话容器会断网）
sed -i 's/^DEFAULT_FORWARD_POLICY=.*/DEFAULT_FORWARD_POLICY="ACCEPT"/' /etc/default/ufw

ufw allow 22/tcp          comment 'Host SSH'
ufw allow 333/tcp         comment 'DevBan Panel & Portal'
ufw allow 7878/tcp        comment 'Facet Browser TLS'
ufw allow 2222/tcp        comment 'Client VPS SSH'
ufw allow 1234/tcp        comment 'Client Looklook'
ufw allow 80/tcp          comment 'HTTP / ACME'
ufw allow 443/tcp         comment 'HTTPS'
ufw allow 50000:50031/udp comment 'Client WebRTC'

# 放行 Incus 内网网桥
ufw allow in on incusbr0
ufw route allow in on incusbr0
ufw route allow out on incusbr0

ufw --force enable
```

### 4.3 一键安装 DevBan v2.3.0 与 Facet 服务端

从公开仓库 [aidever/devban-dist](https://github.com/aidever/devban-dist/releases/tag/v2.3.0) 下载最新版 DevBan 安装包并安装（它会自动装好 DevBan 控制台、mihomo 代理核心、网页查看浏览器所需的桥接组件、`facet-client` 和 `devban-vps` 容器工具）：

```bash
cd /tmp
curl -fsSLO https://github.com/aidever/devban-dist/releases/download/v2.3.0/dev-proxy.tar.gz
tar -xzf dev-proxy.tar.gz
cd dev-proxy-dist

sudo bash install.sh
```

> **请务必记下安装结束时屏幕打印出来的三行信息：**
> - 管理后台地址：`https://<洛杉矶IP>:333/devban`
> - 浏览器独立门户：`https://<洛杉矶IP>:333/b/`
> - **初始账号与密码**（只在首次安装时显示一次！）

接着安装 **Facet 云端指纹浏览器服务端**（监听 `7878` 端口）：

```bash
cd /tmp
curl -fsSLO https://github.com/aidever/facet/releases/download/v2.1.5/facet-server-2.1.5-linux-x86_64.tar.gz
tar -xzf facet-server-2.1.5-linux-x86_64.tar.gz
cd facet-server-2.1.5

sudo ./install.sh --port 7878
```

检查一下 Facet 服务端是否正常启动：

```bash
systemctl is-active facet    # 输出 active 即为成功
```

*(提示：也可以跳过上面命令行，直接登录 DevBan 网页后台，在「远程浏览器」页面里点「一键安装 Facet」，效果一样。)*

> **最新版 DevBan 架构变化说明**：默认安装后，`mihomo` 已**关闭 TUN 与透明代理**，仅在 `127.0.0.1:17891-17894` 专职服务云端指纹浏览器；客户工作区容器（`incusbr0`）改由宿主机 **WireGuard L3 透明隧道（`wg0`）+ `nftables` (`table inet devproxy_wg`) 硬防漏结界** 接管出站。

### 4.4 配置 WireGuard 透明代理容器架构（原理、端口与命令）

如果你只需要用云端指纹浏览器（Facet）完成网页端注册与订阅，可以暂时跳过本节（不开启防漏）；如果你还要在客户容器（LookLook 终端 / SSH）里免代理直跑 Claude Code 等工具并严格防 IP 泄露，请按下面步骤配置宿主机 `wg0` 隧道。

#### 1. 核心原理（为什么比传统 TUN 更稳？）

- **容器 100% 无感知透明出网**：宿主机通过策略路由（`iif incusbr0 -> table 200 -> wg0`）把客户容器的全部 IP 流量（TCP / UDP / ICMP / 真实 DNS）经内核态 WireGuard 隧道直达出口机；`incusbr0` 启用 `dns.mode=none` 并下发 `1.1.1.1 / 8.8.8.8`，容器内**无 Fake-IP、TCP 握手 RTT 与 `ping` 均与出口机一致**。
- **宿主机零干扰 + 入站对称回包**：`wg0` 配置 `Table = off` 不接管宿主机默认路由，宿主机自身流量（SSH `:22`、DevBan `:333`、Facet `:7878`、`mihomo`）走 `main` 表直出，**永不因开启防漏而锁死宿主机**；外部通过 1:1 NAT 访问容器（SSH `:2222`、LookLook `:1234`、WebRTC `50000-50031/udp`）时，由 `nftables` 打上 `ct mark 0x1010` 并通过 `ip rule pref 90` 查 `main` 表原路回包。
- **硬防漏 + MSS Clamping + 网关隔离**：`devctl` 生成 `table inet devproxy_wg`，强制 `incusbr0` 仅允许转发至 `wg0`（`wg0` 断开即立刻断网，零 IP 泄露），自动做 `MSS Clamping`（防止 MTU 1420 卡包），并隔离宿主机网关端口（默认仅放行 DHCP `67/udp` 与内网 API `1333/tcp`，屏蔽宿主机 `22/53/333/7878` 等端口；开机 `network-pre.target` 自动执行 `devctl lock --boot`）。

#### 2. 宿主机配置 `/etc/wireguard/wg0.conf`

在洛杉矶宿主机安装 `wireguard-tools`，并写入 `/etc/wireguard/wg0.conf`（关键：`Table = off`；出口机侧需放行 `51820/udp`）：

```bash
sudo apt-get update -qq && sudo apt-get install -y -qq wireguard-tools
```

```ini
# /etc/wireguard/wg0.conf
[Interface]
Address = 10.200.0.2/24
PrivateKey = <宿主机私钥>
MTU = 1420
Table = off

PostUp = ip -4 rule add iif incusbr0 lookup 200 pref 100
PostUp = ip -4 route replace default dev wg0 table 200
PostDown = ip -4 rule del iif incusbr0 lookup 200 2>/dev/null || true
PostDown = ip -4 route flush table 200 2>/dev/null || true

[Peer]
PublicKey = <出口机公钥>
Endpoint = <出口机IP>:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

#### 3. 启动隧道、开启防漏与常用运维命令

```bash
# 1. 启动 WireGuard 隧道并设置开机自启
sudo systemctl enable --now wg-quick@wg0

# 2. 开启 WireGuard 硬防漏结界（强制 incusbr0 仅允许经 wg0 出站，并隔离宿主机网关端口）
sudo devctl lock

# 3. 查看防漏状态、拦截计数与 wg-quick@wg0 状态
sudo devctl status

# 4. 常用排障 / 运维命令
sudo wg show                            # 查看 WireGuard 隧道握手与流量
sudo nft list table inet devproxy_wg    # 查看 nftables 防漏规则与实时拦截包计数
sudo devctl apply                       # 修改 /etc/dev-proxy/profile.json 后重载规则
```

*(提示：`/etc/dev-proxy/profile.json` 中可通过 `killswitch.allow_host_tcp_ports` 调整容器可访问的宿主机端口，默认为 `[1333]`；DevBan 管理后台也支持直接查看/切换 `/etc/wireguard/*.conf`、重启隧道以及在容器网络命名空间内实测出口延迟与指纹。)*

### 4.5 在 DevBan 后台连接家宽 IP，并创建 Windows 指纹浏览器

1. 在你电脑浏览器里打开 `https://<洛杉矶IP>:333/devban`（首次访问如果是自签名证书，点击「高级 → 继续前往」即可），输入刚才记下的账号密码登录。
2. **导入家宽 `win` 节点（专供指纹浏览器）**：
   - 点击左侧「**出口节点**」页面；
   - 把第一步从家宽 VPS 导出的 **`claude-win`（Windows 指纹）** 节点粘贴/导入进去；
   - 在代理组中选中 `claude-win` 作为主出口，点击测试连通性，确保能正常测出延迟（新版 `mihomo` 已关闭 TUN，此处仅服务指纹浏览器，不会影响宿主机直连或容器 WireGuard 路由）。
3. **创建 Windows 指纹浏览器**：
   - 切换到左侧「**远程浏览器**」标签页，确认顶部显示 `Facet 已安装`、`Facet 服务就绪`；
   - 点击新建 Profile：
     - 名称随便填，比如 `Windows-Claude`；
     - 系统/指纹选择 **Windows**；
     - 代理选择 mihomo 的 **Windows 指纹端口（`17892`）**（这样整个浏览器会严格走你导入的家宽 `claude-win` 节点）；
   - 点击 **启动**，等几秒看到状态变成 **`运行中`**。
4. **记下两串关键凭证**（就在「远程浏览器」页面的访问密钥卡片里）：
   - **`dbk_...` 访问密钥**（下面绑定 LookLook 和网页打开要用）
   - **`facet://...` 连接链接**（下面用 Facet 桌面客户端直连要用）

### 4.6 一键部署 LookLook 并绑定指纹浏览器

回到洛杉矶 VPS 的 SSH 终端，执行下面命令创建内置 LookLook 的独立工作区容器，并自动绑定刚才建好的指纹浏览器（把 `dbk_你的访问密钥` 换成你上一步复制的真实密钥）：

```bash
sudo devban-vps create --bind-key "dbk_你的访问密钥"
```

接下来给容器装好 LookLook 并启用公网 HTTPS、访问码、浏览器绑定以及防 OOM 加固（整段直接复制运行即可，只需替换最后一条里的 `dbk_你的访问密钥`）：

```bash
PUB_IP="$(curl -4 -fsS --max-time 8 https://api.ipify.org)"

# 1. 容器内安装 LookLook
sudo incus exec client-vps -- sh -c 'curl -fsSL https://looklook.dev/install.sh | sh'

# 2. 写入公网 IPv4（让 WebRTC 远程画面更稳）
sudo incus exec client-vps -- /opt/looklook/looklook rtc ipv4 "$PUB_IP"

# 3. 开启访问码（屏幕会输出一串 XXXX-XXXX-XXXX，记下来登录 LookLook 用！）
sudo incus exec client-vps -- /opt/looklook/looklook access code on

# 4. 自动签发 HTTPS 证书（需要 80 端口已放行）
sudo incus exec client-vps -- /opt/looklook/looklook https on --wait

# 5. 绑定宿主机 DevBan 的指纹浏览器（请替换下面的 dbk_你的访问密钥！）
sudo incus exec client-vps -- curl -fsSL -X PUT http://127.0.0.1:1234/api/browser-binding \
  -H 'Content-Type: application/json' \
  -H 'X-Looklook-Client: 1' \
  -d "{\"endpoint\":\"http://10.10.10.1:1333\",\"portal_base\":\"https://${PUB_IP}:333\",\"access_key\":\"dbk_你的访问密钥\",\"insecure_tls\":true}"

# 6. 容器防 OOM 加固（禁用 /tmp 内存盘 + OOMPolicy=continue）
sudo incus exec client-vps -- systemctl mask tmp.mount
sudo incus exec client-vps -- bash -c '
  mkdir -p /etc/systemd/system/looklook.service.d
  printf "[Service]\nOOMPolicy=continue\n" > /etc/systemd/system/looklook.service.d/oom.conf
  systemctl daemon-reload
'
sudo incus restart client-vps
```

#### 容器内免代理使用说明（非常重要）

配置好宿主机 `wg0` 与 `devctl lock` 后，进入 `client-vps` 容器（无论是 SSH `ssh -p 2222 root@<洛杉矶IP>` 还是通过 LookLook Web 终端）即可**开箱免代理使用**：

1. **无需配置任何代理环境变量**：在容器内运行 `claude`、`codex`、`git`、`curl`、`docker` 等任何程序时，**不要**设置 `http_proxy` / `https_proxy` / `all_proxy`。宿主机内核已通过 L3 策略路由将容器全部 TCP / UDP / ICMP / 真实 DNS 流量透明送入 `wg0`。
2. **请勿在容器内安装 Clash / V2Ray / WireGuard 等代理或 VPN 软件**：容器网络已由宿主机网关层全局透明托管并具备 `devproxy_wg` 断网防漏保护，容器内重复开启 TUN/代理会导致双层代理冲突或路由异常。
3. **容器内快速自检出口与免代理状态**：
   ```bash
   # 1. 确认容器内无多余代理环境变量（正常应无输出）
   env | grep -iE 'http_proxy|https_proxy|all_proxy' || echo "无代理环境变量（正常）"

   # 2. 验证真实出口 IP（应显示 WireGuard 出口机 IP，而非洛杉矶宿主机 IP）
   curl -4 -s https://ipinfo.io
   ping -c 3 1.1.1.1
   ```
   *(若 `wg0` 隧道断开，`devproxy_wg` 会立即阻断容器所有外网转发，绝不会回落泄露洛杉矶宿主机真实 IP。)*

### 4.7 如何打开你的 Windows 指纹浏览器？（两种方式任选）

到这里，DevBan + Facet + LookLook 就全部部署完毕了！你有**两种方式**可以打开这台云端 Windows 指纹浏览器：

1. **方式 A：网页直接打开（免装软件，手机电脑都能看）**
   - 打开 LookLook 控制台 `https://<洛杉矶IP>:1234/`，输入刚才生成的访问码，点进「**远程浏览器**」即可直接看到画面并操作；
   - 或者直接打开 DevBan 独立门户 `https://<洛杉矶IP>:333/b/`，粘贴 `dbk_...` 密钥也能直接网页打开。
2. **方式 B：使用 Facet 原生客户端打开（画质最清晰、打字最跟手，强烈推荐）**
   - 前往 **[Facet 官方 Releases 页面](https://github.com/aidever/facet/releases/latest)** 下载对应你电脑的客户端：
     - **Windows**：下载 `facet-manager-*-windows-x86_64-setup.exe` 安装；
     - **macOS**：下载 `facet-manager-*-macos-universal.dmg` 拖进应用程序（首次打开因为未经过 Apple 公证，请**右键点击图标 → 打开**）。
   - 打开 Facet 客户端，把第 4.5 步复制的 **`facet://...`** 连接串粘进去连接，就能像操作本地 Chrome 一样流畅操作云端 Windows 指纹浏览器了！

---

## 五、第三步：注册 Google 账号并登录 Claude

1. 使用 **Facet 客户端**（或网页版）打开你刚才建好的 **Windows 指纹浏览器**。
2. **核验出口 IP 与浏览器指纹（注册前必做！）**：
   - 先在浏览器里打开 `https://ping0.cc`，确认出口 IP 是你买的 **aaitr 独享家宽 IP**；
   - 再打开 👉 **[https://who.1ms.dog/zh-cn/](https://who.1ms.dog/zh-cn/)**，**务必确保页面检测出的异常/矛盾特征为 `0 项`**（如果出现非 0 项，先回头检查浏览器 Profile 的系统模板是否与 `ssfp` 的 `windows` 节点一一对应、代理端口是否选对 `17892`，修正后再刷新复测为 `0 项` 才可继续注册）。
3. 访问 `https://accounts.google.com`，点击创建账号，按正常流程填写姓名、生日、邮箱用户名、密码。
4. **关键一步（扫码验证）**：
   - 走到最后一步时，页面通常会弹出一个「**使用你的设备扫码验证**」的二维码。
   - 直接拿出你的**安卓手机**，打开**手机自带的相机**扫这个二维码，点击屏幕弹出的链接跳转确认即可。
   - 确认通过后，后面出现的「绑定手机号」和「人脸验证」步骤，**直接全部点击跳过**。
   - *(如果你在注册 Google 账号这一步卡住了，比如提示无法验证等，请自行搜索最新的 Google 账号常规注册教程，这里不再赘述。)*
5. **同一浏览器登录 Claude**：
   - Google 账号注册成功后，**不要关闭也不要换浏览器**，直接在当前这个 Windows 指纹浏览器里新建标签页打开 **[https://claude.ai](https://claude.ai)**；
   - 点击 **Continue with Google**，用刚注册好的 Google 账号直接登录，完成基础引导进入对话界面即可。

---

## 六、第四步：耐心等待 5 个小时（非常关键！）

登录完 `claude.ai` 后，**请把浏览器放着，耐心等待至少 5 个小时再进行下一步！**

- **为什么要等 5 小时？** 新注册的 Google 账号如果立刻切换设备、立刻在手机端绑卡消费，极易触发 Google 与 Anthropic 的联动风控。静置 5 小时能让账号状态沉淀下来，大幅降低后面付款时弹 KYC 的概率。
- 这 5 小时里，**不要**提前在手机上登录这个新 Google 账号。

---

## 七、第五步：安卓手机配置 FlClash（直连 / 链式代理）并检查 IP

5 小时过去后，拿出你的**安卓手机**开始准备手机端的家宽网络环境。

### 1. 下载安装 FlClash

前往 FlClash 官方 GitHub 发布页下载安卓安装包：
👉 **[FlClash Releases 下载页](https://github.com/concord-net/FlClash/releases)**

- 绝大多数现代安卓手机请选择文件名带 **`android-arm64-v8a.apk`** 的安装包下载并安装。

### 2. 导入家宽 IP 的 Android 流量指纹代理

请务必使用第一步在 `ssfp` 里创建的 **`phone`（Android 指纹）** 节点，**不要**混用 `win` 节点！

- **情况 A：你手机直连家宽 IP 延迟不高、网速顺畅**
  直接复制第一步 `ssfp ctl dev link claude/phone` 输出的链接，在 FlClash 里导入并开启**全局模式（Global）**即可。
- **情况 B：国内直连家宽 IP 延迟太高 / 卡顿（常见，推荐用链式代理）**
  如果直连家宽延迟太高，可以用你自己原本就有的 **香港 / 日本 / 新加坡** 高速节点作为**前置中转**，通过 Mihomo / FlClash 的 `dialer-proxy` 字段组**链式代理**：
  `安卓手机 → 你的 HK/JP/SG 中转节点 → 家宽 ssfp Android 指纹节点 → Google / Claude`

### 3. FlClash 链式代理配置示例（可直接照抄）

本仓库已经准备好了可直接下载修改的完整模板文件：👉 **[`examples/flclash-chain.yaml`](examples/flclash-chain.yaml)**，核心内容如下：

```yaml
mixed-port: 7890
allow-lan: false
mode: global
log-level: info
ipv6: false

dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  nameserver:
    - 8.8.8.8
    - 1.1.1.1

proxies:
  # 1. 前置中转节点：换成你自己的香港 / 日本 / 新加坡节点
  - name: "中转-HK"
    type: ss
    server: "你的香港中转服务器域名或IP"
    port: 443
    cipher: aes-256-gcm
    password: "你的中转节点密码"
    udp: true

  # 2. 落地节点：第一步 ssfp ctl sub claude 里输出的 phone（Android 指纹）节点
  #    dialer-proxy 指向上面的中转节点名称，即组成链式代理
  - name: "家宽-Android指纹"
    type: ss
    server: "你的家宽公网IP"
    port: 8388
    cipher: 2022-blake3-aes-128-gcm
    password: "服务端PSK:phone设备密钥"
    udp: true
    dialer-proxy: "中转-HK"

proxy-groups:
  - name: "GLOBAL"
    type: select
    proxies:
      - "家宽-Android指纹"

rules:
  - MATCH,家宽-Android指纹
```

> **小白偷懒小技巧**：如果你看不懂 YAML 怎么改、或者你的中转节点是机场订阅里的 `vless` / `trojan` / `hysteria2` 格式，**完全不用自己硬敲**！直接把你自己的节点链接（或节点片段）+ 上面这段 YAML 一起发给任意 AI（ChatGPT / Gemini / DeepSeek 等），对它说：*「请帮我把我的这个节点作为前置中转，替换掉配置里的 中转-HK，保持 dialer-proxy 指向它，输出一份完整的 FlClash YAML 配置」*，然后保存成 `.yaml` 文件导入 FlClash 即可！

### 4. 打开 `ping0.cc` 核验出口 IP

开启 FlClash 代理（确保模式为 **Global 全局**，且选中了 `家宽-Android指纹`），用手机浏览器打开：
👉 **[https://ping0.cc](https://ping0.cc)**

核对页面显示的 IP 地址：**确认它完全等于你买的那台 aaitr 家宽 IP**，再进入下一步！如果显示的还是中转节点 IP 或国内 IP，请回头检查 FlClash 是否开了全局模式、以及 `dialer-proxy` 名称是否拼写一致。

---

## 八、第六步：安卓 Google Play 绑卡并订阅 Claude Pro

保持 FlClash 全程开启在**家宽 Android 指纹**上，按顺序操作：

1. **清空手机上的其他 Google 账号**：
   - 打开安卓手机「设置 → 账号 / Google」，**把手机上原本登录的其他 Google 账号全部退出移除**；
   - 只登录你 5 小时前刚注册的**这一个新 Google 账号**（确保 Google Play 里只有这一个账号，避免关联旧号风控）。
2. **绑定 Visa 信用卡**：
   - 打开 **Google Play 商店** → 点击右上角头像 →「**付款和订阅**」→「**付款方式**」→「**添加信用卡或借记卡**」；
   - 输入你的 **Visa 信用卡** 信息（实测 **招商银行 Visa 信用卡** 完全可以正常绑卡扣款）；
   - 账单地址填一个与你家宽 IP 所在州一致的美国免税州/当地真实格式地址即可。
3. **安装 Claude 并升级 Pro**：
   - 在 Google Play 商店搜索并安装官方 **Claude** App；
   - 打开 Claude App，直接点击 **Continue with Google** 登录刚才的新账号；
   - 在 App 内点击 **Upgrade to Pro**，选择 **Google Play 支付**完成扣款。

---

## 九、第七步：支付后的三种情况（含退款地址与后续续费说明）

点击付款后，只会遇到下面三种结果之一：

### 情况 1：支付之前就弹出了 KYC 身份认证
- 说明当前这个家宽 IP 的信誉度不行（被风控标记了）。
- 作者实测 3 个 aaitr 家宽账号均未遇到过这种情况，若不幸遇到建议换 IP 再试。

### 情况 2：支付扣款完成了，但随后弹出 KYC 认证（Pro 未到账）
不用慌，钱不会白扣，有两种退回方式：
- **自动退款**：未成功到账的订阅订单，Google 默认会在 **3 天左右**自动原路退回你的信用卡。
- **手动申请退款（更快更安心）**：
  1. **方式一：Google Play 官方自助退款通道**
     访问 👉 **[https://support.google.com/googleplay/workflow/9813244](https://support.google.com/googleplay/workflow/9813244)**
     - 登录付款用的这个新 Google 账号；
     - 在列表中勾选刚才扣款的 Claude Pro 订单；
     - 选择对应退款原因（如未收到服务/无法使用）并提交即可。
  2. **方式二：Google Play 账单历史页面手动提交**
     访问 👉 **[https://play.google.com/store/account/orderhistory](https://play.google.com/store/account/orderhistory)**
     - 找到刚才那笔 Claude 订阅订单；
     - 点击订单右侧的「**报告问题（Report a problem）**」；
     - 选择对应原因，简短说明「支付后未到账，申请退款」并提交；
     - Google 通常会在 **1–4 天** 内审核并原路退回你的 Visa 卡。

### 情况 3：什么都没弹，Pro 正常到账！🎉
**恭喜你，你已经成功自己订阅 Claude Pro 了！** 接下来只需要做一件非常关键的事：

1. **立刻卸载手机上的 Claude App！**
   不要留着在手机上日常点开（手机日常切 Wi-Fi / 流量 / 其他机场很容易导致 IP 漂移触发风控）。
2. **以后如何续费？**
   完全不用管！只要你不在 Google Play 里退订，Google Play 每个月都会自动从你绑定的 Visa 卡里扣款续费，非常省心。
3. **以后不想用了怎么退订？**
   提前打开 **Google Play 商店 → 右上角头像 → 付款和订阅 → 订阅**，找到 Claude 点击「取消订阅」即可。**取消后当月剩余天数仍可正常使用，下个月自动停止扣费。**

---

## 十、日常使用建议与常见问题（FAQ）

### 订阅完以后平时怎么用 Claude？
- **网页端对话**：直接打开电脑上的 **Facet 客户端**（或者打开 LookLook 网页 `https://<洛杉矶IP>:1234/` 的远程浏览器），在同一个干净的 **Windows 指纹浏览器 + 独享家宽 IP** 里访问 `https://claude.ai` 即可，长期稳定丝滑。
- **命令行 / Claude Code**：直接打开 LookLook 终端（或 `ssh -p 2222 root@<洛杉矶IP>`）进入容器即可免代理直接运行，容器全部出站流量已由宿主机 WireGuard L3 隧道（`wg0`）与 `devproxy_wg` 硬防漏结界自动透明托管。

### 常见问题

- **Q1：为什么家宽 `ssfp` 要建 `win` 和 `phone` 两个设备，不能共用一个吗？**
  因为 `ssfp` 会根据设备模板在内核层改写 TCP 流量指纹（Windows 的 TTL=128、窗口特征与 Android 的 TTL=64 完全不同）。云端浏览器伪装的是 Windows，所以配 `win`；安卓手机本身是 Android，所以配 `phone`，做到「浏览器/设备指纹」与「网络层 TCP 指纹」完全一致。
- **Q2：iPhone 可以用这套流程吗？**
  **不可以。** 本教程的扫码验证与 Google Play 扣款/自动续费流程专门针对 **安卓手机** 实测，iOS 生态（App Store / Apple ID 风控逻辑）完全不同。
- **Q3：一定要买两台机器（家宽 + 洛杉矶）吗？**
  家宽 IP VPS 通常配置较低（1核 1G 左右）且主要卖点是住宅 IP，跑不动云端浏览器和 LookLook；洛杉矶 VPS 配置高、便宜、离美国家宽近，专门用来跑 DevBan + Facet 浏览器 + LookLook，两者分工合作最稳也最划算。
- **Q4：用到的开源/公开项目地址汇总**
  - 独享家宽 IP（作者实测）：[aaitr（感谢使用邀请链接）](https://www.aaitr.com/aff.php?aff=962)
  - 流量指纹代理服务：[aidever/ssfp](https://github.com/aidever/ssfp)
  - DevBan 发行包：[aidever/devban-dist](https://github.com/aidever/devban-dist)
  - Facet 云端指纹浏览器与桌面端：[aidever/facet](https://github.com/aidever/facet)
  - LookLook 控制台：[looklook.dev](https://looklook.dev)
  - 安卓代理客户端 FlClash：[concord-net/FlClash](https://github.com/concord-net/FlClash/releases)
