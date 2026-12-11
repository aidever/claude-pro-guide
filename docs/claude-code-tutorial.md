> 分享 1.99/月 100G 家宽（推荐马来西亚和台湾两个节点，欺诈值最低，也可自行用 IP 检测站查询欺诈值）：https://xn--9kqv4zdq7a.com/#/register?code=ghdGdTWK
> 分享 1.5/月 非家宽节点：https://pqjc.site/register?code=arLRMx99&cover=sfw
> 分享 CN2 GIA 中转（仅日本和美国，给家宽加速用，具体怎么用问 AI）：https://justmysocks.net/members/aff.php?aff=40368
# Claude Code 新手部署教程：家宽 VPS + ssfp + AdsPower + claude-env

> 📚 **本仓库包含两份互补教程**：
> - **方案一（本篇）**：本地电脑 + `ssfp` + Clash Verge / Docker Clash + AdsPower + `claude-env` 容器（适合已有账号，在自己电脑上隔离跑 Claude 网页版与 Claude Code）。
> - **方案二（[返回主教程](../README.md)）**：云端一键方案 + 安卓 Google Play 自助订阅 Claude Pro（独享家宽 IP + DevBan WireGuard 透明代理容器 + Facet 云端指纹浏览器 + LookLook + FlClash）。

> 🤖 **懒得自己看？** 直接把这篇文章的链接丢给 AI 助手（比如 Codex、ChatGPT、Claude Code、DeepSeek、WorkBuddy 等），让它一步步带你操作、帮你排错就行。

> ⭐ **教程用到的核心开源项目（欢迎点个 Star 收藏支持一下）**
>
> 这套方案能跑通，离不开下面这几个我自己写并开源的项目。独立维护开源项目不容易，如果这篇教程或工具帮到了你，**去 GitHub 顺手点个 Star** 就是对我继续更新和维护最大的动力，也方便你自己收藏防迷路 🙏：
>
> - **[ssfp](https://github.com/aidever/ssfp)**：出口 TCP 指纹跟随设备系统的 Shadowsocks 2022 服务端，让 Windows / macOS / Linux 流量各自对上系统原生特征。
> - **[看看 Looklook](https://github.com/aidever/looklook-oss)**：把本地终端里的 Claude Code / Codex 变成网页 UI，不用公网 IP、不装 App，手机浏览器随时看一眼、回一句。
> - **[claude-env](https://github.com/aidever/claude-env)**：开箱即用的容器化开发环境与可视化面板，内置代理防漏 IP 和环境自动修复。

## 先看声明

- **适用范围**：本文只适用于 **Claude 网页版** 和 **终端版 Claude Code**（以及把终端转成网页 UI 的用法）。**不包含 Claude 桌面客户端**。
- **测试情况**：我自己同时用过两个 Pro 账号，Max 账号没测试过。我已经稳定用了一个多月没有被封，第一个号一直用到订阅到期都没事。
- **不保证不封号**：这只是个人经验分享，Anthropic 的风控随时可能变化，请以 [Anthropic 服务条款](https://www.anthropic.com/legal/consumer-terms) 为准，风险自负。
- **地区要一致**：账号所属地区要和你代理出口 IP 的地区一致（例如美区账号就用美国家宽 IP），不要今天美国、明天日本地来回切换。

---

## 整体思路（一分钟看懂）

Claude 对网络环境比较敏感，主要看三件事：

1. **IP 是不是"家庭宽带"**：机房 / 云服务器 IP 很容易被识别和限制，家庭宽带（家宽）IP 更安全。
2. **环境是否一致**：你在网页上登录用的 IP、浏览器特征，和终端里 Claude Code 用的 IP 最好是同一个。
3. **TCP 网络指纹是否和系统一致（为什么用 `ssfp`）**：普通代理（Xray / 普通 SS）替你连接网站时，TCP 连接是由 VPS 的 **Linux 内核** 发起的（TTL 64、Linux 默认窗口和 SYN 选项顺序）。如果你的指纹浏览器伪装成 **Windows** 或 **macOS**，网站一对比就会发现「TCP 层是 Linux、浏览器自报 Windows/macOS」，这是典型的代理特征。

### 提前了解：`ssfp` 的意义与分端口思路

为了解决第 3 点，本文服务端不再使用普通 SOCKS5，而是使用 [**ssfp**](https://github.com/aidever/ssfp)（基于 Shadowsocks 2022 + eBPF）：

- 它给每种操作系统模板分配一把单独的密钥，在 VPS 出口处通过 eBPF 改写 **TTL、窗口大小（wscale）和 SYN 选项布局**，让目标网站看到的 TCP 连接就是对应系统的原生特征：
  - `windows` 模板 → 模拟 Windows 10/11（TTL 128）
  - `apple` 模板 → 模拟 macOS / iOS（TTL 64，Apple SYN 特征）
  - `linux` 模板 → 模拟 Linux 桌面（TTL 64，Linux SYN 特征）
- **核心原则：浏览器/终端是什么系统，就必须走对应模板的端口，绝不混用。**
  - AdsPower 模拟 **Windows** → 走 `windows` 模板（本地 `2081` 端口）
  - AdsPower 模拟 **macOS** → 走 `apple` 模板（本地 `2082` 端口）
  - `claude-env` Docker 容器（本身是 Ubuntu Linux）→ 走 `linux` 模板（本地 `2083` 端口）

```text
                                       ┌──> 2081 (windows 模板) ──> AdsPower (模拟 Windows)
家宽 VPS (ssfp) ──> 本地 Clash 转换 ───┼──> 2082 (apple 模板)   ──> AdsPower (模拟 macOS)
                  (Verge / Docker)     └──> 2083 (linux 模板)   ──> claude-env 容器 (Linux 终端)
                                                                       └──> (可选) Looklook 网页 UI
```

**整个流程只有 6 步：**

1. 买一台 KVM 架构的家宽 IP VPS
2. 在 VPS 上用 `ssfp` 部署代理（创建 `windows` / `apple` / `linux` 三个模板节点）
3. 在本地用 Clash Verge（Windows/Mac）或 Docker Clash（Linux）把节点转成 `2081` / `2082` / `2083` SOCKS5 端口
4. 装 AdsPower 指纹浏览器，按所选系统填对应端口并检测 IP 与环境
5. 在指纹浏览器里登录 Claude 网页版
6. 用 Docker 跑 `claude-env` 容器，接 `2083` 端口使用 Claude Code（可选：转成网页 UI）

### 几个名词解释

| 名词 | 通俗解释 |
| :--- | :--- |
| **VPS** | 一台租来的远程电脑（服务器），24 小时开机 |
| **家宽 IP** | 家庭宽带的 IP 地址，看起来像普通家庭用户在上网 |
| **ssfp (SS2022)** | 能按设备系统改写出口 TCP 指纹的 Shadowsocks 2022 服务端 |
| **SOCKS5** | 本地暴露给浏览器和容器使用的通用代理协议 |
| **指纹浏览器** | 可以伪装成另一台电脑的浏览器，每个"环境"都有独立的系统、时区、语言、Cookie 等 |
| **Docker / 容器** | 一个隔离出来的小 Linux 系统，在里面折腾不会影响你自己的电脑 |
| **终端** | 输入命令的黑窗口。Windows 用 PowerShell，macOS 用"终端 (Terminal)" |

### 工具清单

| 工具 | 地址 | 用途 |
| :--- | :--- | :--- |
| **丽萨主机** | [lisahost.com](https://lisahost.com/aff.php?aff=14514) | 购买家宽 VPS（我自己用的同款） |
| **ssfp** | [github.com/aidever/ssfp](https://github.com/aidever/ssfp) | 部署在 VPS 上，让出口 TCP 指纹匹配对应系统 |
| **Clash Verge Rev** | [github.com/clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev/releases) | Windows / macOS 本地把 `ssfp` 转成 SOCKS5 端口（支持链式加速） |
| **AdsPower** | [adspower.net](https://www.adspower.net/) | 指纹浏览器，免费版支持 2 个环境，够用 |
| **Docker Desktop** | [docker.com](https://www.docker.com/products/docker-desktop/) | 在电脑上运行容器（Linux 还会用它跑 Clash 转换节点） |
| **claude-env** | [github.com/aidever/claude-env](https://github.com/aidever/claude-env) | 配套的可视化面板与 Docker 镜像，内置代理和 Claude Code |
| **dpull** | [github.com/aidever/dpull](https://github.com/aidever/dpull) | 可选，手动拉取镜像很慢时用来加速和断点续传 |
| **IP 检测** | [ip.net.coffee/claude](https://ip.net.coffee/claude/) | 检查 IP 是不是家宽、干不干净 |
| **环境检测** | [fuck-claude.vercel.app](https://fuck-claude.vercel.app/zh/) | 检查浏览器时区、语言、WebRTC 等有没有暴露 |
| **指纹一致性检测** | [who.1ms.dog/zh-cn](https://who.1ms.dog/zh-cn/) | 检查 TCP / TLS / 浏览器指纹矛盾项（注册与登录前确保为 **0 项**） |
| **Looklook** | [looklook.dev](https://looklook.dev/) · [GitHub](https://github.com/aidever/looklook-oss) | 可选，把终端变成网页 UI，手机也能用 |

---

## ⚠️ 必须遵守的几条规则

开始之前先记住这几条，**它们比后面任何步骤都重要**：

1. **检测通过之前，不要登录 Claude。** 所有检测都要在登录前做完。
2. **不要在没配置代理和指纹的浏览器里打开 `claude.ai`**，包括它的登录页。
3. **查收 Claude 邮件也要在指纹浏览器里进行。** 邮箱打开邮件时可能会自动访问邮件里的链接，用普通浏览器看就可能"露馅"。
4. **以后所有 Claude 相关操作都在同一个指纹浏览器环境里做**（登录、订阅、终端授权）。
5. 如果要删掉旧的浏览器环境重建，**新环境要重新检测一遍**，没问题再登录。
6. **宿主机（你自己的电脑）默认不要开 TUN 模式**，以免接管 AdsPower 和 Docker 的流量；如果确实需要开 TUN，用第 3 步的 Clash Verge 监听方案即可（详见第 3 步说明）。

---

## 第 1 步：购买家宽 VPS

找一台带 **家庭宽带 IP（家宽 / ISP / 住宅 IP）** 的 **KVM / 独立服务器**（x86_64 或 aarch64，systemd，建议内核 ≥ 5.10）。OpenVZ / LXC 容器一般加载不了 eBPF，不建议选。静态的"伪家宽"一般也可以。

不知道去哪买的话，可以用我同款：丽萨主机的 **9929 线路，68 元/月** 那款（下单时可用优惠码 `TS-CBP205DQJE`）：

👉 <https://lisahost.com/aff.php?aff=14514>

也可以看看 aaitr 家的 **静态家宽**（149 元/月那款）：

👉 <https://www.aaitr.com/aff.php?aff=962>

> ⚠️ aaitr 只推荐 **149 元的静态家宽**，不要买 149 元的 NAT 家宽。注意 aaitr 需要**预付款后等待发货**，不是即时开通。丽萨 68 元那款本质上是 NTT 伪家宽，aaitr 149 是真静态家宽，各有优劣，选哪个自己决定。

> ☕ 如果这篇教程帮到了你，用上面的链接购买就算是对我的支持，非常感谢！

买完后，在服务器控制面板里找到这三样东西，记下来：

- 服务器 **IP 地址**
- **SSH 端口**（通常是 22）
- **root 密码**

---

## 第 2 步：在 VPS 上部署 `ssfp`（按系统生成节点）

### 2.1 连接到 VPS

打开你电脑的终端（Windows 按 `Win` 键搜索 **PowerShell**；macOS / Linux 打开 **终端**），输入：

```bash
ssh root@你的服务器IP -p SSH端口
```

- 第一次连接会问你 `yes/no`，输入 `yes` 回车。
- 然后输入 root 密码。**输密码时屏幕上不会显示任何字符**，这是正常的，输完直接回车。

### 2.2 一键安装 `ssfp`

连上 VPS 后，把下面命令里的 `你的服务器IP` 替换成实际公网 IP，然后执行（端口 `8388` 可按需修改）：

```bash
curl -fsSL https://raw.githubusercontent.com/aidever/ssfp/main/install.sh | sudo bash -s -- --port 8388 --host 你的服务器IP --open-firewall
```

> ⚠️ 如果云服务商控制台有"安全组"或"防火墙"，记得放行 `8388` 端口的 **TCP 和 UDP**。
>
> 💡 懒得自己敲？也可以直接让 Claude Code / Codex 等 AI 助手按照 [`docs/AI_DEPLOY.md`](https://raw.githubusercontent.com/aidever/ssfp/main/docs/AI_DEPLOY.md) 自动帮你部署和测试。

### 2.3 按设备系统创建节点

`ssfp` 需要为不同系统的客户端分配独立密钥。下面一次创建三个设备模板，分别给 **Windows 浏览器**、**macOS 浏览器** 和 **Linux 容器（Claude Code）** 使用：

```bash
ssfp ctl user add me
ssfp ctl dev add me win windows
ssfp ctl dev add me mac apple
ssfp ctl dev add me linux linux
```

- 只用其中一种浏览器（比如只模拟 Windows）的话，也建议保留 `linux` 节点，因为第 6 步的 `claude-env` 容器本身是 Ubuntu Linux。

### 2.4 体检与导出节点配置

执行体检和链路自测，确认服务与 eBPF 指纹改写正常：

```bash
ssfp check
ssfp ctl dev test me/win
ssfp ctl dev test me/linux
```

然后打印 Clash 配置并保存好（下一节会用到里面的节点信息）：

```bash
ssfp ctl sub me
```

你会看到类似下面的输出，重点记下每个节点的 `server`、`port`、`cipher` 和 `password`（格式为 `服务端PSK:设备密钥`）：

```yaml
proxies:
  - {name: "me-win", type: ss, server: "你的服务器IP", port: 8388, cipher: 2022-blake3-aes-128-gcm, password: "服务端PSK:win设备密钥", udp: true}
  - {name: "me-mac", type: ss, server: "你的服务器IP", port: 8388, cipher: 2022-blake3-aes-128-gcm, password: "服务端PSK:mac设备密钥", udp: true}
  - {name: "me-linux", type: ss, server: "你的服务器IP", port: 8388, cipher: 2022-blake3-aes-128-gcm, password: "服务端PSK:linux设备密钥", udp: true}
```

---

## 第 3 步：本地转换成 SOCKS5 监听端口

AdsPower 指纹浏览器和 `claude-env` 容器都需要接 **SOCKS5** 代理，而 AdsPower 不直接支持 Shadowsocks 2022（`ssfp`）。所以我们在**自己电脑上**用 Clash 把上面的三个 `ssfp` 节点转成本地的三个 SOCKS5 端口：

- **`2081` 端口** → 走 `me-win`（`windows` 模板）
- **`2082` 端口** → 走 `me-mac`（`apple` 模板）
- **`2083` 端口** → 走 `me-linux`（`linux` 模板）

这样做还有两个额外好处：**可以在本地顺便加上 `dialer-proxy` 链式加速**（解决直连家宽 VPS 慢的问题），而且**就算你电脑上开着全局 TUN 模式，也不会把代理流量带偏**。

### 3.1 Windows / macOS：使用 Clash Verge Rev

1. 安装 [Clash Verge Rev v2.5.9](https://github.com/clash-verge-rev/clash-verge-rev/releases/tag/v2.5.9)（或你的日常 Clash Verge 客户端）；
2. 打开左侧 **订阅**，双击 **全局扩展脚本**，把里面的内容替换成下面代码；
3. 把 `你的服务器IP`、`8388`、`password` 替换成第 2.4 步 `ssfp ctl sub me` 输出的内容（如果只用其中几个节点，保留需要的即可），保存：

```javascript
function main(config) {
  const ssfpNodes = [
    {
      name: 'me-win',
      type: 'ss',
      server: '你的服务器IP',
      port: 8388,
      cipher: '2022-blake3-aes-128-gcm',
      password: '服务端PSK:win设备密钥',
      udp: true,
      // 'dialer-proxy': '加速节点名字' // 需要中转加速时取消注释，填你订阅里节点的完整名称
    },
    {
      name: 'me-mac',
      type: 'ss',
      server: '你的服务器IP',
      port: 8388,
      cipher: '2022-blake3-aes-128-gcm',
      password: '服务端PSK:mac设备密钥',
      udp: true,
      // 'dialer-proxy': '加速节点名字'
    },
    {
      name: 'me-linux',
      type: 'ss',
      server: '你的服务器IP',
      port: 8388,
      cipher: '2022-blake3-aes-128-gcm',
      password: '服务端PSK:linux设备密钥',
      udp: true,
      // 'dialer-proxy': '加速节点名字'
    }
  ];

  config.proxies = (config.proxies || []).concat(ssfpNodes);
  config.listeners = config.listeners || [];
  config.listeners.push(
    { name: 'socks-win',   type: 'socks', listen: '0.0.0.0', port: 2081, udp: true, proxy: 'me-win' },
    { name: 'socks-mac',   type: 'socks', listen: '0.0.0.0', port: 2082, udp: true, proxy: 'me-mac' },
    { name: 'socks-linux', type: 'socks', listen: '0.0.0.0', port: 2083, udp: true, proxy: 'me-linux' }
  );

  return config;
}
```

> 💡 **关于 `dialer-proxy` 加速**：如果你直连家宽 VPS 延迟高，可以去掉 `dialer-proxy` 前的 `//`，填上你平时梯子里较快节点的**完整名字**（在订阅页面点右上角记事本图标直接复制名称）。经中转后，`ssfp` 依然按密钥决定出口 TCP 指纹，不会影响伪装效果。

### 3.2 Linux：使用 Docker 运行 Clash（Mihomo）

Linux 桌面或无 GUI 环境下，直接用 Docker 跑一个 `metacubex/mihomo` 容器来做同样的端口转换。新建一个目录 `ssfp-local`：

```bash
mkdir -p ssfp-local && cd ssfp-local

cat > config.yaml <<'EOF'
mixed-port: 7892
allow-lan: true
mode: rule
log-level: warning

proxies:
  - name: "me-win"
    type: ss
    server: "你的服务器IP"
    port: 8388
    cipher: 2022-blake3-aes-128-gcm
    password: "服务端PSK:win设备密钥"
    udp: true
  - name: "me-mac"
    type: ss
    server: "你的服务器IP"
    port: 8388
    cipher: 2022-blake3-aes-128-gcm
    password: "服务端PSK:mac设备密钥"
    udp: true
  - name: "me-linux"
    type: ss
    server: "你的服务器IP"
    port: 8388
    cipher: 2022-blake3-aes-128-gcm
    password: "服务端PSK:linux设备密钥"
    udp: true

listeners:
  - name: socks-win
    type: socks
    listen: 0.0.0.0
    port: 2081
    udp: true
    proxy: me-win
  - name: socks-mac
    type: socks
    listen: 0.0.0.0
    port: 2082
    udp: true
    proxy: me-mac
  - name: socks-linux
    type: socks
    listen: 0.0.0.0
    port: 2083
    udp: true
    proxy: me-linux
EOF

cat > docker-compose.yml <<'EOF'
services:
  ssfp-local:
    image: metacubex/mihomo:latest
    container_name: ssfp-local
    restart: unless-stopped
    ports:
      - "2081:2081/tcp"
      - "2081:2081/udp"
      - "2082:2082/tcp"
      - "2082:2082/udp"
      - "2083:2083/tcp"
      - "2083:2083/udp"
    volumes:
      - ./config.yaml:/root/.config/mihomo/config.yaml:ro
EOF

docker compose up -d
```

> 💡 如果只是在单机上跑 `claude-env`，不需要把 `2081~2083` 暴露给局域网，可以把 `ports` 里的 `"2081:2081"` 改成 `"127.0.0.1:2081:2081"`（注意第 6 步 `claude-env` 容器连接宿主机 `host.docker.internal:2083` 时，Linux 上需要 `2083` 监听或绑定在 `docker0`/宿主机可访问的地址上，保持 `"2083:2083"` 最省事）。

### 3.3 测试本地端口并牢记对应关系

在自己电脑的终端分别测试一下（以 `2081` 和 `2083` 为例）：

```bash
curl --socks5-hostname 127.0.0.1:2081 https://ipinfo.io
curl --socks5-hostname 127.0.0.1:2083 https://ipinfo.io
```

返回的 `ip` 都是你家宽 VPS 的 IP 就说明通了 ✅。接下来请严格按这张表对应使用：

| 使用场景 | 模拟/实际系统 | 对应的 `ssfp` 模板 | 本地 SOCKS5 地址 |
| :--- | :--- | :--- | :--- |
| **AdsPower 环境 A** | Windows 10/11 | `windows`（`me-win`） | `127.0.0.1:2081` |
| **AdsPower 环境 B** | macOS | `apple`（`me-mac`） | `127.0.0.1:2082` |
| **`claude-env` 容器（终端）** | Ubuntu Linux | `linux`（`me-linux`） | `host.docker.internal:2083` |

> ⚠️ **千万不要混用端口**：例如 AdsPower 里模拟的是 Windows 电脑，却填了 `2082`（Apple）或 `2083`（Linux），网站看到的就会是「Windows 浏览器 + Mac/Linux TCP 指纹」，反而更容易触发风控。

---

## 第 4 步：配置 AdsPower 并检测 IP 与环境

### 4.1 安装并配置 AdsPower

1. 去 [AdsPower 官网](https://www.adspower.net/) 下载安装并注册。免费版支持 2 个浏览器环境，够用了。
2. 点击 **新建环境**，名称随便填，比如 `Claude`，先选好你要模拟的 **操作系统**（例如选 **Windows** 或 **macOS**，建议和上表对应）。
3. 找到 **代理设置**，填写：
   - 代理类型：`SOCKS5`
   - 代理主机：`127.0.0.1`
   - 代理端口：模拟 Windows 填 `2081`，模拟 macOS 填 `2082`
   - 账号 / 密码：**留空**
4. 点击 **检查代理**，显示连接成功、IP 是目标地区就行。
5. 点击 **确定** 保存，然后点 **打开** 启动这个浏览器。

### 4.2 检测 IP

在 **AdsPower 打开的浏览器窗口** 里打开 <https://ip.net.coffee/claude/>，确认：

- IP 被识别为 **家庭宽带 / ISP / 住宅**，而不是机房（Datacenter / Hosting）；
- 地区和你的账号地区一致；
- 信任评分（Trust Score）正常，DNS、WebRTC 没有显示国内地址。

### 4.3 检测浏览器环境与指纹一致性

1. 在同一个 **AdsPower 浏览器窗口** 里先打开 <https://who.1ms.dog/zh-cn/>，**务必确保检测出的异常/矛盾特征为 `0 项`**。如果非 0 项，请核对 AdsPower 模拟的系统与 `ssfp` 端口是否一致（Windows 走 `2081`、macOS 走 `2082`），修正后复测通过再继续。
2. 再打开 <https://fuck-claude.vercel.app/zh/> 看评分。我自己的检测结果只有"中文字体"和"emoji"两项提示，大概 10 来分，**不影响使用**。如果你出现时区、语言、WebRTC 之类的问题，先在 AdsPower 环境设置里修正，再重新检测。

> 这些检测工具都是社区项目，不是 Claude 官方的，只作为参考。

---

## 第 5 步：登录 Claude 网页版

前面的检测都没问题后，在 **同一个 AdsPower 浏览器窗口** 里打开 [claude.ai](https://claude.ai/)，登录你的 Claude 账号，就可以正常使用网页版了。

> 再强调一次：以后登录、订阅、终端授权，全部都在这个 AdsPower 环境里完成。

---

## 第 6 步：用 Docker 运行 Claude Code

如果你只用网页版，到上一步就结束了。想在终端里用 Claude Code，继续往下看。

### 为什么用 claude-env 镜像？

我做了一个现成的镜像 `ghcr.io/aidever/claude-env`，好处是：

- **环境隔离**：在容器里使用，不会影响你自己的电脑。
- **预装好了**：Node.js 22、Claude Code、Codex、Looklook 都已安装。
- **自动配置**：会根据出口 IP 自动修改时区，并自动配置语言环境（locale）和基础请求头。
- **不会漏 IP（最重要）**：容器的主进程就是代理程序 Clash（Mihomo）。**如果代理挂了，整个容器也会跟着停掉**，不会出现"代理意外关闭、流量直接用你真实 IP 出去"的情况。

### 6.1 安装 Docker Desktop

1. 去 [Docker Desktop 官网](https://www.docker.com/products/docker-desktop/) 下载安装：
   - Windows：安装时勾选 **WSL 2**；
   - macOS：按芯片选择 Apple Silicon（M 系列）或 Intel 版本；
   - Linux：用包管理器安装 Docker Engine 即可。
2. 安装后打开 Docker Desktop，在终端里执行下面命令，能看到版本号就说明装好了：

   ```bash
   docker --version
   ```

### 6.2 用可视化面板启动（推荐新手）

不想手写配置文件和敲 Docker 命令的话，直接用项目自带的 **claude-env 面板**。安装后会在桌面生成一个「claude-env 面板」快捷方式，双击就能在浏览器里点鼠标完成配置和启停：

- **Windows（PowerShell）**：
  ```powershell
  irm https://raw.githubusercontent.com/aidever/claude-env/main/install.ps1 | iex
  ```
- **macOS / Linux（终端）**：
  ```bash
  curl -fsSL https://raw.githubusercontent.com/aidever/claude-env/main/install.sh | sh
  ```

打开面板（`http://127.0.0.1:8686`）后按界面提示操作：

1. 确认面板检测到 Docker Desktop 已启动；
2. 在代理设置里填入第 3 步转换出来的 **Linux 模板端口**（对应 `me-linux`）：
   - 服务器：`host.docker.internal`
   - 端口：`2083`
   - 用户名 / 密码：**留空**
   - 点击「测试连接」→「保存并应用」；
3. 点击「创建并启动」（首次会自动拉取镜像）；
4. 面板自带了「网络检测」和 Looklook 卡片，代码默认放在面板所在目录的 `workspace/` 下（默认路径在用户主目录的 `claude-env/`）。

> 💡 面板只监听本机 `127.0.0.1`，不会暴露到局域网。如果你更习惯手写 `.env` 和 `docker-compose.yml`、或需要用 `dpull` 加速拉取镜像，可以跳到文末的[「手动部署方式（Docker Compose）」](#手动部署方式docker-compose)一节。

### 6.3 检查出口 IP

在面板里直接点「网络检测」，或者在终端执行：

```bash
docker exec -it claude-env curl ip.me
```

**如果显示的是你买的家宽 VPS 的 IP，就没问题了 ✅。** 如果不是，或者报错，先看文末的「常见问题」。

也可以顺手确认容器内时区和 Claude Code 是否正常：

```bash
docker exec -it claude-env bash -lc 'date; claude --version'
```

### 6.4 登录并使用 Claude Code

进入容器：

```bash
docker exec -it claude-env bash
cd /workspace
claude
```

第一次运行会显示一个授权链接（类似 `https://claude.ai/oauth/...`）：

1. 复制终端里显示的**完整链接**；
2. 打开 **AdsPower 里已经登录 Claude 的那个浏览器**；
3. 新建标签页，粘贴链接并打开；
4. 点击 **Authorize（授权）**，如果页面给你一串授权码，就复制回终端粘贴回车；
5. 回到终端，就能正常使用 Claude Code 了 🎉

> 授权一定要在 AdsPower 里完成，这样网页授权和终端请求用的是同一个家宽出口。

如果你只在终端里用，**到这里就全部完成了**。

---

## 可选：把终端变成网页 UI（Looklook）

想在手机上、或者其他电脑上通过网页界面使用你的 Claude Code？可以用 Looklook：

1. 用**普通浏览器**（不需要指纹浏览器）打开 [looklook.dev](https://looklook.dev/)，注册账号并登录。
2. 在容器里执行登录命令，然后按终端提示完成 Looklook 登录：

   ```bash
   docker exec -it claude-env looklook login
   ```

3. 登录成功后，打开 `你的账号名.looklook.dev` 这个网址（或者本机浏览器访问 `http://127.0.0.1:1234`），就能通过网页 UI 使用你的 Claude 了。

这个网址**在哪里都能打开**，不需要和电脑在同一个网络，手机、电脑都可以。

> Looklook 客户端默认会随容器自动启动（`LOOKLOOK_AUTOSTART=1`）。如果网页 UI 打不开，可以先查看启动日志 `docker exec claude-env cat /tmp/looklook.log`，或手动启动：`docker exec -d claude-env env -u http_proxy -u https_proxy -u all_proxy looklook run --no-browser`。

---

## 日常使用

**每天开始用：**

容器默认随 Docker Desktop 自动运行（`restart: unless-stopped`）；如果停掉了，先在面板点启动（或执行 `docker start claude-env`），再进入容器：

```bash
docker exec -it claude-env bash
cd /workspace
claude
```

登录状态保存在数据卷里，不需要每次重新授权。

**升级镜像：**

- **面板用户**：在面板里直接点「更新」即可。
- **命令行用户**：在工作目录执行：

  ```bash
  cd claude-env-workspace
  docker compose pull
  docker compose up -d
  ```

> ⚠️ 升级时**不要删除**保存登录状态的 Docker 数据卷（如 `claude-data`），否则需要重新授权。

**手动修正环境 / 关闭自动修正：**

```bash
docker exec -it claude-env /usr/local/bin/environment-repair.sh
```

不想自动修正的话，把 `.env` 里的 `ENVIRONMENT_REPAIR_AUTO_APPLY` 改成 `0`，然后重建容器（面板点「保存并应用」或命令行执行 `docker compose up -d --force-recreate`）。

---

## 手动部署方式（Docker Compose）

如果你不想用可视化面板，或者需要自定义目录、用 `dpull` 加速拉取镜像，可以按下面步骤手动部署：

### 1. 创建工作目录和 `.env`

新建一个文件夹 `claude-env-workspace`，在里面创建 `.env` 并写入第 3 步的本地 SOCKS5 端口信息（注意容器使用 `linux` 模板对应的 `2083` 端口）：

**macOS / Linux：**

```bash
mkdir -p claude-env-workspace
cd claude-env-workspace

cat > .env <<'EOF'
SOCKS_SERVER=host.docker.internal
SOCKS_PORT=2083
SOCKS_USERNAME=
SOCKS_PASSWORD=
ENVIRONMENT_REPAIR_AUTO_APPLY=1
ENVIRONMENT_REPAIR_INTERVAL=3600
EOF
```

**Windows（PowerShell）：**

```powershell
mkdir -Force claude-env-workspace
cd claude-env-workspace

$envContent = @'
SOCKS_SERVER=host.docker.internal
SOCKS_PORT=2083
SOCKS_USERNAME=
SOCKS_PASSWORD=
ENVIRONMENT_REPAIR_AUTO_APPLY=1
ENVIRONMENT_REPAIR_INTERVAL=3600
'@
[System.IO.File]::WriteAllText("$PWD\.env", $envContent, [System.Text.UTF8Encoding]::new($false))
```

> ⚠️ Windows PowerShell 5.1 自带的 `Out-File -Encoding utf8` 会写入 UTF-8 BOM 头，导致 Docker Compose 读取第一行变量失败，请直接用上面的 `[System.IO.File]::WriteAllText` 命令。

| 变量 | 说明 |
| --- | --- |
| `SOCKS_SERVER` | 填 `host.docker.internal`（代表宿主机本身） |
| `SOCKS_PORT` | 填 `2083`（第 3 步为 Linux 模板监听的 SOCKS5 端口） |
| `SOCKS_USERNAME` / `SOCKS_PASSWORD` | 本地监听未设认证，留空即可 |
| `ENVIRONMENT_REPAIR_AUTO_APPLY` | `1` = 自动修正环境（启动时一次，之后定时执行），`0` = 关闭 |
| `ENVIRONMENT_REPAIR_INTERVAL` | 自动修正的间隔，单位秒，默认 `3600`（1 小时） |

### 2. 创建 `docker-compose.yml`

```yaml
services:
  claude-env:
    image: ghcr.io/aidever/claude-env:latest
    container_name: claude-env
    hostname: looklook
    restart: unless-stopped
    env_file:
      - .env
    environment:
      LOOKLOOK_AUTOSTART: ${LOOKLOOK_AUTOSTART:-1}
      LOOKLOOK_LISTEN: 0.0.0.0:1234
    cap_add:
      - NET_ADMIN
      - NET_RAW
    devices:
      - /dev/net/tun:/dev/net/tun
    extra_hosts:
      - "host.docker.internal:host-gateway"
    ports:
      - "1234:1234"
    volumes:
      - ./code-repo:/workspace
      - ./mihomo-rules:/etc/mihomo/custom
      - ./looklook-data:/root/.local/share/looklook
      - claude-data:/root/.claude
      - claude-local:/root/.local/share/claude
      - codex-data:/root/.codex

volumes:
  claude-data:
  claude-local:
  codex-data:
```

### 3. 启动容器（可选 `dpull` 加速）

```bash
mkdir -p code-repo mihomo-rules looklook-data
docker compose pull
docker compose up -d
```

> Windows PowerShell 里第一行可以写成 `mkdir -Force code-repo, mihomo-rules, looklook-data`。

> **镜像下载很慢或总是中断？** 用 [dpull](https://github.com/aidever/dpull) 代替 `docker compose pull`，它支持代理和断点续传：
>
> 1. 到 [dpull Releases 页面](https://github.com/aidever/dpull/releases/latest) 下载对应系统的压缩包（Windows 选 `windows-amd64.zip`，Apple 芯片 Mac 选 `darwin-arm64.tar.gz`，Intel Mac 选 `darwin-amd64.tar.gz`，Linux 选 `linux-amd64.tar.gz` / `arm64`）；
> 2. 解压后把 `dpull`（Windows 是 `dpull.exe`）放进 `claude-env-workspace`；
> 3. 执行拉取（如需走本机梯子，加上 `--proxy socks5://127.0.0.1:你的端口`）：
>
>    ```powershell
>    .\dpull.exe ghcr.io/aidever/claude-env:latest
>    ```
>
> 4. 下载完会自动导入 Docker，再执行 `docker compose up -d` 即可。

启动后回到[第 6.3 节](#63-检查出口-ip)继续检查出口 IP 和登录。

---

## 自定义代理规则（不重启也能生效）

容器里的流量默认**全部走家宽代理**，只有少数服务直连：局域网地址，以及 **Looklook 的所有服务**。Looklook 直连是为了让网页 UI 更快更稳，它不涉及 Claude 账号。镜像自带的 Looklook 直连规则包括：

- **TCP**：`*.looklook.dev` 的所有域名，以及中继服务器的 IP；
- **UDP**：`looklook` 进程发出的**所有 UDP 流量**都直连，包括中继（STUN/TURN）和手机、电脑之间的 WebRTC 点对点连接。

Looklook 的 TCP 流量没有按进程整体直连，因为 Looklook 程序自己也可能访问 Anthropic。只按域名和 IP 放行，这部分请求就会继续走家宽代理，不会暴露真实 IP。

想确认 Looklook 的连接确实是直连，可以在使用网页 UI 时执行下面的命令。每行显示一条连接，最后一列是 `DIRECT` 就是直连，`GLOBAL` 就是走家宽代理：

```bash
docker exec claude-env sh -c "curl -s --noproxy '*' 127.0.0.1:9090/connections | jq -r '.connections[] | select((.metadata.host|test(\"looklook\")) or .metadata.process==\"looklook\") | [.metadata.network,.metadata.host,.metadata.destinationIP,.chains[0]] | @tsv'"
```

如果你想让某个网站直连，或者强制某个网站走代理，不需要改镜像，编辑两个规则文件就行。

### 1. 规则文件在哪

如果使用**可视化面板**，直接在面板的分流规则页面编辑保存即可，面板会自动调用热重载。

如果手动编辑文件，容器第一次启动后，工作目录的 `mihomo-rules` 文件夹（面板默认在 `~/claude-env/mihomo-rules`，手动部署在 `claude-env-workspace/mihomo-rules`）里会自动出现两个文件：

| 文件 | 作用 |
| --- | --- |
| `direct.txt` | 写在这里的规则**直连**（不走家宽代理） |
| `proxy.txt` | 写在这里的规则**走家宽代理** |

这两个文件里的规则**优先级最高**，会覆盖镜像自带的规则。

### 2. 怎么写规则

用任意文本编辑器（记事本、VS Code 都行）打开文件，**每行写一条，只写"类型,内容"，不要写 DIRECT 之类的策略**。`#` 开头的行是注释：

```text
# 整个域名及其子域名（最常用）
DOMAIN-SUFFIX,example.com
# 只匹配这一个域名
DOMAIN,api.example.com
# 域名里包含某个关键词
DOMAIN-KEYWORD,example
# 某个 IP 或 IP 段
IP-CIDR,1.2.3.4/32,no-resolve
```

### 3. 不重启，重新加载规则

保存文件后，执行这一条命令：

```bash
docker exec claude-env mihomo-reload
```

看到类似下面的输出就说明已经生效了，**不需要重启容器，正在运行的 Claude Code 和 Looklook 也不会断**：

```text
reloaded custom-direct (2 rules)
reloaded custom-proxy (0 rules)
```

它只重新读取这两个规则文件，不会关闭代理和 TUN，所以重新加载的过程中流量也不会绕过代理、泄露真实 IP。

> ⚠️ **千万不要把 Claude / Anthropic 相关的域名写进 `direct.txt`**，比如 `claude.ai`、`claude.com`、`anthropic.com`，否则它们会用你的真实 IP 访问，前面的配置就白做了。拿不准的规则，先问 AI 再加。

> 如果修改的是 `.env` 里的代理信息（IP、端口、密码），这类修改需要重建容器才能生效：`docker compose up -d --force-recreate`。

---

## 关于宿主机开 TUN 模式

如果按第 3 步使用了 Clash Verge Rev 的 `listeners`（监听 `2081` / `2082` / `2083` 并绑定 `0.0.0.0`），即使你电脑上开着全局 TUN 模式，AdsPower 和 `claude-env` 的流量也会先进入本地监听端口、再按你指定的 `ssfp` 节点（或 `dialer-proxy` 中转节点）出去，不会被 TUN 带偏到其他节点。

只需要注意：**Clash Verge 里的 `listeners` 必须监听 `0.0.0.0`（不要只写 `127.0.0.1`）**，这样 Docker 容器里的 `host.docker.internal:2083` 才能连上宿主机。开完 TUN 后建议重新做一遍第 4 步和第 6.3 节的出口 IP 检测。

---

## 常见问题

**1. `curl ip.me` 显示的不是 VPS 的 IP，或者容器里上不了网**

1. 确认本机的 Clash Verge（或 Linux 上的 `ssfp-local` 容器）正在运行，且 `2083` 端口监听在 `0.0.0.0`；
2. 检查 `.env` 里的 `SOCKS_SERVER`（`host.docker.internal`）和 `SOCKS_PORT`（`2083`）有没有写错；
3. 确认 VPS 后台的安全组 / 防火墙放行了 `ssfp` 的 `8388` 端口（TCP 和 UDP），并在 VPS 上执行 `ssfp check` 与 `ssfp ctl dev test me/linux` 验证；
4. 查看容器日志：`docker logs claude-env`；
5. 查看容器生成的代理配置：`docker exec claude-env cat /etc/mihomo/config.yaml`。

**2. 容器启动不了 / 一直重启**

容器的主进程就是代理，代理连不上上游时容器会退出，这是为了防止漏 IP 的保护机制。先用 `docker logs claude-env` 看报错，一般是代理信息填错了。

**3. 端口被占用（`port is already allocated`）**

说明你电脑上有别的程序占用了 `1234` 端口。在项目目录的 `.env` 里加一行 `LOOKLOOK_PORT=1235`（或把手动 `docker-compose.yml` 里的 `"1234:1234"` 改成 `"1235:1234"`）再重新启动。

**4. 改了规则不生效**

- 确认已经执行过 `docker exec claude-env mihomo-reload`，并且输出的规则数量和你写的一致；
- 规则行里不要写 `DIRECT`、`GLOBAL` 这样的策略，也不要有中文标点；
- 确认改的是 `claude-env-workspace/mihomo-rules` 里的文件，并且 `docker-compose.yml` 里有 `./mihomo-rules:/etc/mihomo/custom` 这一行。

**5. Windows 上目录挂载失败**

- 在 Docker Desktop 的 `Settings → Resources → File sharing` 里允许共享当前文件夹所在的磁盘；
- 确认终端当前就在 `claude-env-workspace` 文件夹里执行命令。

**6. 还是搞不定？**

把这篇文章的链接和你的报错信息一起发给 AI 助手（Codex、ChatGPT、Claude Code、DeepSeek、WorkBuddy 等），让它帮你排查。
