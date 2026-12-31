# 使用说明

本文面向拿到树莓派和安装包、准备把「万科里享家」无线开关搬进网页的最终用户。
不需要编程基础，按步骤复制命令即可。

> 每个页面的区域、按钮与交互细节见 [pages.md](pages.md)。

---

## 1. 准备

| 项目 | 要求 |
|---|---|
| 树莓派 | Pi 3 / Pi 4（推荐）、Pi Zero 2 W、Pi Zero W（初代，需 32 位 Legacy 系统，未实机验证），Raspberry Pi OS，已联网（网线或 WiFi 均可） |
| 账号 | 任意用户名，能用 `sudo` 即可；不要求叫 `pi` |
| 天线 | 一根约 8.6cm 的导线（868MHz 1/4 波长）或 868MHz 天线，接在 GPIO4（物理引脚 7，从 SD 卡对侧数第 4 个） |
| 终端 | 手机 / 电脑和树莓派在同一局域网（或手机开热点给树莓派） |

> **不需要 RTL-SDR、无需另行安装 rpitx**：发射程序已内置在包里，安装包也内置了发射所需数据，日常使用无需额外录制工具。

---

## 2. 安装

### 2.1 确认系统架构（Pi 3 / Pi 4 怎么选包）

安装包不按树莓派型号区分，而是按树莓派上运行的**系统架构**区分。登录树莓派后执行：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）
```

- 输出 **`armhf`**（32 位系统）→ 选 `wanke-remote_<版本>_armhf.deb`
- 输出 **`arm64`**（64 位系统）→ 选 `wanke-remote_<版本>_arm64.deb`

常见情况对照（同一型号刷了不同系统，一律以命令实际输出为准）：

| 树莓派型号 | 常见系统 | `dpkg --print-architecture` | 应选的包 |
|---|---|---|---|
| Pi 3 / Pi 3 B+ | 32 位 Raspberry Pi OS（Bullseye / Bookworm 32-bit） | `armhf` | `_armhf.deb` |
| Pi 3 / Pi 3 B+ | 64 位 Raspberry Pi OS | `arm64` | `_arm64.deb` |
| Pi 4 / Pi 400 / CM4 | 64 位 Raspberry Pi OS（Bookworm 默认） | `arm64` | `_arm64.deb` |
| Pi 4 / Pi 400 / CM4 | 32 位 Raspberry Pi OS（Bullseye 默认） | `armhf` | `_armhf.deb` |

简记：**看系统位数，不看板子型号**。`uname -m` 可辅助判断（`aarch64` 通常为 64 位系统，`armv7l` / `armv6l` 为 32 位系统），但以 `dpkg --print-architecture` 为准。

### 2.2 下载安装包

在电脑或树莓派上打开
[Releases 页面](https://github.com/RealOuO/wanke-remote-app/releases)，下载上一步确认的安装包：

- **32 位系统（`armhf`）**：`wanke-remote_<版本>_armhf.deb`
- **64 位系统（`arm64`）**：`wanke-remote_<版本>_arm64.deb`
- `SHA256SUMS`（可选，用于校验文件完整）

可直接在树莓派上 `wget`（把版本号换成实际版本，按 `dpkg --print-architecture` 的输出二选一）：

```bash
# 32 位系统（armhf）
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v2.8.1/wanke-remote_2.8.1-1_armhf.deb

# 64 位系统（arm64）
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v2.8.1/wanke-remote_2.8.1-1_arm64.deb

# 校验（只下载了一个包时加 --ignore-missing，跳过另一个包的缺失提示）
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v2.8.1/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

### 2.3 安装

按系统架构执行对应的一条命令（32 位 / 64 位二选一，与 `dpkg --print-architecture` 的输出对应）：

```bash
sudo apt update
sudo apt install ./wanke-remote_2.8.1-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.8.1-1_arm64.deb   # 64 位系统（arm64）
```

安装过程会自动补齐依赖，并：

- 把程序放到 `/opt/wanke-remote/`；
- 创建系统用户 `wanke` 与数据目录 `/var/lib/wanke-remote/`；
- 写入配置文件 `/etc/wanke-remote.conf`（端口等参数可改，见 §5.1）；
- 注册并启动服务 `wanke-remote.service`（开机自启，默认端口 `8080`）。

安装包依赖（`apt install` 会自动安装，需已联网并执行 `sudo apt update`）：

| 依赖 | 用途 |
|---|---|
| `python3`（≥ 3.7） | 运行环境 |
| `python3-flask` | 网页服务 |
| `python3-numpy` | 发射数据计算 |
| `sudo` | 以受限权限运行内置发射组件 |
| `adduser` | 安装时创建服务用户 |
| `libc6`、`libstdc++6`、`libgcc-s1`（或 `libgcc1`） | 内置发射程序的运行库 |

### 2.4 验证

```bash
systemctl is-active wanke-remote          # 应输出 active
hostname -I                               # 记下树莓派的 IP，例如 192.168.1.50
```

在手机或电脑浏览器打开：

```
http://wanke.local:8080/
```

> `wanke.local` 是安装包通过 mDNS 自动发布的固定域名，树莓派换了 IP 也不用改。个别网络不支持 `.local` 时，改用 `http://<树莓派IP>:8080/`（IP 可在路由器后台查看）。

能看到「开关」页的样例面板卡片就说明安装成功。首次打开可点左侧「接入指南」查看安装与上手提示。

---

## 3. 界面与首次使用

> 本节是快速上手；完整的页面功能介绍（每个区域的用途、按钮与交互、状态提示）见 [pages.md](pages.md)。

### 3.1 首页「开关」

按面板卡片展示所有已保存的开关：单键面板显示 1 个按键，双键面板显示 2 个按键。

- 点按键 → 立即发射，按钮短暂显示「✓ 已发送」；
- 点卡片右上角的 ✎ → 跳到「添加开关」编辑该面板（拨码自动回填）；
- 发射历史记录在浏览器本地，在「设置」页可查看与清空。

### 3.2 「添加开关」

1. 选择面板类型：**单键** 或 **双键**（与实体面板上的按键数量一致）。
2. 对照实体开关上的拨码器，从左到右把每一位在网页中拨成一致（页面格子上标有位序，方便核对）。
   折叠的高级字段通常保持默认；页面提示尚未验证的字段请不要修改。
3. 点「🚀 发射」试发：
   - 对应灯的状态**切换**（开↔关）即成功；
   - 没反应请先检查拨码是否抄错、天线连接是否正常，见 §6 常见问题。
4. 填「开关名称」「按键名」，点「保存到开关库」。已保存过的配置会自动变为「更新保存」，也可以点「删除此开关」。保存或删除成功后会自动返回首页。

### 3.3 「设置」

- **运行状态**：服务在线状态、版本号与监听端口；
- **网络**：当前 WiFi、本机地址、信号强度与配网热点名；点「切换 WiFi」可开启配网热点，用手机给它换 WiFi（详见 §5.5）；
- **快捷触发**：选择面板与按键，生成带令牌的触发链接并一键复制，可填进快捷指令或自动化（详见 §5.4）；
- **配置备份**：导出开关库为 JSON / 导入 JSON（相同配置覆盖，适合换机迁移；导出文件不含内部编码）；
- **最近发射**：本浏览器最近 12 次发射记录（仅保存在当前浏览器本地，可在设置页清空）；
- **运行日志**：默认折叠，记录每次发射（含拒绝 / 失败）与配置变更及当时的温度、内存可用、频率、欠压与 WiFi 信号；展开后每 2 秒刷新，可筛选、复制最近 50 条或清空。日志仅保存在内存（最多 200 条，重启清零），不包含访问令牌、拨码与码字。
- **检查更新 / 一键升级**：点「检查更新」查询 GitHub 最新 Release；有新版时显示更新说明和「升级到 vX.Y.Z」，点一下即可下载、校验并安装（服务短暂重启约 10–20 秒，页面自动刷新），无需在树莓派上执行命令；安装前会预检磁盘空间并确认回退包可用（不可用则中止，不进入安装），安装后会确认新版本服务正常响应，否则自动回退到上一版本；失败或回退后可直接再点「升级到 vX.Y.Z」重试。

### 3.4 添加到主屏幕（PWA）

用手机浏览器打开控制台后，在浏览器菜单里选「添加到主屏幕」（iPhone Safari 在分享菜单中），桌面会出现「万科里享家」应用图标，之后点图标打开，像 App 一样使用。iPhone Safari 可直接以独立窗口运行；安卓浏览器在局域网 `http://` 下可能只创建桌面快捷方式。页面始终联网读取最新内容，升级后刷新即可看到新版。

---

## 4. 拨码怎么读

- 实体开关上的拨码器从左到右读取：拨到 ON 记 `1`，否则记 `0`，按页面位序逐位填入即可。
- 单键面板只有一个按键；双键面板有两个按键，分别对应两个按键的配置字段，按实体面板选择面板类型。
- 同一套住宅里的面板通常共用相同的系统地址（高级字段，页面默认已填好）；需要时按同屋其它正常面板保持一致。
- 拨码各位的具体含义与编码细节属于实现细节，不在公开文档中展开；按页面位号逐位照抄实体拨码即可。

---

## 5. 高级配置

### 5.1 修改端口或其他参数

服务读取配置文件 `/etc/wanke-remote.conf`（`KEY=VALUE`，`#` 开头为注释；升级时保留你的修改）。
编辑它：

```bash
sudo nano /etc/wanke-remote.conf
```

默认端口是 `8080`，文件里关于端口的行默认被注释掉了。要改端口，就把注释去掉并写上端口号（例如 8090）：

```ini
PORT=8090
```

保存后重启服务：

```bash
sudo systemctl restart wanke-remote
```

之后网页地址变为 `http://<树莓派IP>:8090/`，网页「接入指南」里显示的地址也会跟着变成实际端口。

不配置时使用以下默认值：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `PORT` | `8080` | 网页监听端口（1–65535） |
| `WANKE_DATA_DIR` | `/var/lib/wanke-remote` | 开关库所在目录 |
| `WANKE_RUN_DIR` | `/run/wanke-remote` | 运行时临时目录 |
| `SENDIQ` | `/opt/wanke-remote/bin/sendiq` | 发射器路径 |

> 配置文件中的其它运行参数已按实测结果预置，非必要请勿修改；修改前建议先备份 `/etc/wanke-remote.conf`。
>
> 之前文档里的 systemd override 方式（`sudo systemctl edit wanke-remote` 写 `[Service]` + `Environment=PORT=8090`）仍然可用；
> 但如果 `/etc/wanke-remote.conf` 里也写了同名变量，以配置文件为准，建议统一改配置文件。

### 5.2 手动管理开关库

开关库是普通 JSON 文件 `/var/lib/wanke-remote/switches.json`：

```bash
sudo cp /var/lib/wanke-remote/switches.json ~/switches.backup.json     # 备份
sudo -u wanke cp ~/switches.backup.json /var/lib/wanke-remote/switches.json  # 恢复
```

改完文件后在网页刷新即可（如果服务正在读写导致权限变化，执行 `sudo systemctl restart wanke-remote`）。
日常更推荐用「设置」页的导出 / 导入按钮。

### 5.3 日志

```bash
journalctl -u wanke-remote -n 100 --no-pager
journalctl -u wanke-remote -f            # 实时跟踪
```

### 5.4 快捷触发（快捷指令 / 命令行）

**网页生成链接**：进入「设置 → 快捷触发」，选择面板与按键，点「复制触发链接」。链接形如：

```
http://<树莓派IP>:8080/api/trigger?token=<令牌>&panel=<面板>&key=<按键序号>
```

- `panel` 可用面板名称或列表序号（从 1 开始）；`key` 可用按键序号（从 1 开始）或按键名称，单键面板可省略；
- 调用一次触发一次，每次调用切换一次灯的状态；
- 只允许家庭局域网与本机访问，局域网访问需带令牌。令牌在首次安装时随机生成到 `/etc/wanke-remote.token`，升级保留，可用 `sudo cat /etc/wanke-remote.token` 查看；删除该文件后重新安装安装包可重新生成；
- 苹果「快捷指令」：新建快捷指令 → 添加操作「获取 URL 内容」→ 粘贴链接（方法 GET）→ 可放到主屏幕、Siri 或小组件；安卓 HTTP 工具与自动化同理；
- 不要把端口映射到公网，也不要把令牌或链接公开分享。

**命令行**（`/usr/bin/wanke-trigger`，默认调用本机服务）：

```bash
wanke-trigger list                  # 列出面板与按键
wanke-trigger 厨房 1                 # 触发一次
wanke-trigger url 厨房 1             # 打印对应的快捷触发链接
wanke-trigger --url http://<树莓派IP>:8080 --token <令牌> 厨房 1   # 从局域网其它电脑调用
```

### 5.5 WiFi 配网（换路由器 / 首次联网）

树莓派没有网络可用、也连不上已保存的 WiFi 时，会自动开一个配网热点，用手机就能给它配置 WiFi：

1. 手机 Wi-Fi 列表里找到并连接 **`Wanke-XXXX`**（XXXX 是网卡 MAC 后 4 位，例如 `Wanke-9349`），密码默认 **`wanke1234`**；
2. 连上后手机一般会自动弹出配网页；没有弹出就用浏览器打开 **`http://192.168.4.1`**；
3. 在列表里选择家里的 WiFi（只支持 2.4GHz），输入密码，点「连接」；
4. 设备随即切换去连家里 WiFi（约 10–20 秒，期间热点会消失）：成功即退出配网；失败会在几秒后自动重新开热点，配网页上会提示原因（密码错误、找不到 WiFi、没拿到 IP 等），可直接重试。

**已有设备换 WiFi / 改密码**：打开控制台 →「设置 → 网络」→ 点「切换 WiFi」，设备会开启配网热点（热点名与密码同上），按上面步骤操作即可。10 分钟内没人配置会自动切回原来的 WiFi，不用担心把自己锁在外面。配网成功后旧的 WiFi 记为手动连接，以后自动连接新配置的 WiFi。

**首次使用**：烧好系统、装好安装包后，若没有任何已保存的 WiFi，开机约 1 分钟内会自动进入配网热点并一直等待配置。

说明与排错：

- 热点与扫描都按 **2.4GHz** 设计（树莓派 1 Model A+ 的无线网卡仅支持 2.4GHz；5GHz 网络在列表中会标为不支持）；
- 修改热点名 / 热点密码 / 自动切回时间等：`sudo nano /etc/wanke-provision.conf`，保存后 `sudo systemctl restart wanke-provision`（升级时保留修改）；
- 配网页地址固定为 `http://192.168.4.1`，只在热点开启期间可用；正常联网后配网页端口关闭；
- 依赖 NetworkManager（`nmcli`）与 `dnsmasq-base`（Raspberry Pi OS Bookworm 默认已有；缺失时执行 `sudo apt install network-manager dnsmasq-base` 后 `sudo systemctl restart wanke-provision`）；
- 一直停在热点且看不到家里 WiFi：确认路由器开了 2.4GHz、热点离路由器不要太远；也可以点「手动输入」直接填 WiFi 名称（隐藏网络可用）；
- 配网服务日志：`journalctl -u wanke-provision -n 100 --no-pager`；重启 / 停止：`sudo systemctl restart wanke-provision` / `sudo systemctl stop wanke-provision`；
- 树莓派 1 Model A+ 的 RTL8188EU 无线网卡 AP 模式补丁随 32 位安装包提供（内核 `6.12.119+rpt-rpi-v6`），安装时自动处理并锁定内核，重启后生效；
- 配网过程中不要断电；若失败，设备会自动回到热点或原 WiFi。

---

## 6. 常见问题（FAQ）

**Q：浏览器打不开 `http://wanke.local:8080/` 或 `http://<树莓派IP>:8080/`？**

1. `systemctl is-active wanke-remote` 是否为 `active`？不是就看 `journalctl -u wanke-remote -n 50`。
2. 手机/电脑是否和树莓派在同一 WiFi/局域网（有些路由器开启了 AP 隔离，需关闭）。
3. 先试 IP 地址：`hostname -I` 或路由器后台查看。`.local` 域名需要 mDNS（`avahi-daemon`），若网络屏蔽组播/开了 AP 隔离则可能解析不了，换 IP 地址访问即可。
4. 树莓派 IP 是否变了（`hostname -I` 或路由器后台查看）。
5. 是否改了端口（§5.1）。

**Q：点「发射」提示失败？**

查看日志：

```bash
journalctl -u wanke-remote -n 30 --no-pager
```

- 若看到 `sudo: a password is required` 或 sudoers 报错：检查 `/etc/sudoers.d/wanke-remote` 是否存在、内容是否为
  `wanke ALL=(root) NOPASSWD: /opt/wanke-remote/bin/sendiq`；可 `sudo dpkg-reconfigure wanke-remote` 重新执行配置。
- 若日志提示临时文件相关错误（如 `input file issue`）：检查 `/run/wanke-remote` 是否可写（`sudo systemctl restart wanke-remote` 会重建）。

**Q：提示发射成功，但灯没有反应？**

- 这类灯是**翻转**控制：如果灯原本就亮，发射后它会熄灭——请观察灯是否发生了状态变化。
- 核对页面拨码是否与实体开关逐位一致（注意左右顺序不要抄反）。
- 若同屋其它面板能正常控制，说明发射链路正常；请确认该开关的配置是否属于同一套系统。
- 天线是否接在 **GPIO4（物理引脚 7）**，长度是否接近 8.6cm，是否离灯太远（1–5 米内效果最好）。
- 该灯是否已被配对 / 是否被物理开关断电。
- 若某个新配置反复试发无反应，可能是尚未验证的拨码组合，请通过 Issues 反馈。

**Q：一键全关等扩展功能怎么用？**

**当前版本尚未支持一键全关等扩展功能。** 页面遇到尚未验证的配置时会给出提示，并按默认配置处理。
请保持默认设置，不要依赖这类未验证功能。

**Q：升级会丢配置吗？**

不会。`apt` 升级/重装只替换程序文件，`/var/lib/wanke-remote/switches.json` 原样保留。
重装前也可以先在「设置」页导出一份 JSON 备份。

**Q：怎么卸载 / 换一台树莓派？**

```bash
sudo apt remove wanke-remote     # 卸载程序，保留开关库（以后重装还在）
sudo apt purge wanke-remote      # 连开关库、服务用户、sudoers 一起删掉
```

换机：旧机「设置」→ 导出配置；新机装包后「设置」→ 导入配置。

**Q：支持 64 位系统 / 其它 Linux 吗？**

支持 64 位 Raspberry Pi OS。安装包按架构分两种：`_armhf.deb` 用于 32 位系统，`_arm64.deb` 用于 64 位系统，内置的发射程序也按对应架构提供；在树莓派上用 `dpkg --print-architecture` 查看该装哪一个。64 位系统**不能**直接安装 `armhf` 包——`apt` 无法为 64 位系统补齐 32 位依赖。

普通 x86 电脑或其它非 ARM 架构设备无法使用本安装包（也没有树莓派 GPIO 可直接发射）。

**Q：Pi 5 能用吗？**

未验证。`sendiq` 依赖树莓派 GPIO 外设，Pi 5 的外设地址和 DMA 与 Pi 3/4 不同，`rpitx` 在 Pi 5 上的兼容性不稳定，建议用 Pi 3 / Pi 4。

**Q：Pi Zero W / Pi Zero 2 W 能用吗？**

- **Pi Zero 2 W**：四核 Cortex-A53，按系统架构选择对应安装包（默认 32 位系统装 `armhf` 包，装 64 位系统则用 `arm64` 包），与 Pi 3 / Pi 4 要求一致，推荐。
- **Pi Zero W（初代）**：BCM2835 / ARMv6 单核，理论兼容但**未实机验证**。内置的 `sendiq` 按 ARMv6 指令集编译，安装包内也含 Python 3.7–3.15 字节码，需安装 `armhf` 包并必须使用 **32 位 Legacy 系统**（Raspbian Buster 或 Bullseye，对应 Python 3.7 / 3.9），不支持 Bookworm / Trixie；没有网口，只能 WiFi；准备一次试发会比 Pi 3 / Pi 4 慢，但仍可用。

**Q：可以同时开多个网页/手机控制吗？**

可以。服务是线程化的，发射请求会排队执行（同一时刻只发一次，约 3 秒）。

---

## 7. 安全与合规

- 发射器输出走 GPIO4，功率很小，正常使用不会损坏灯具接收模块；但请避免天线直接接触任何电路板引脚。
- 天线导线末端绝缘，避免碰到金属外壳、地线或其它 GPIO 引脚；更稳妥可在 GPIO4 与天线之间串 100–330Ω 电阻。
- 不要把天线贴着或直接接到 RTL-SDR 输入口。
- 一次发射约 3 秒，不要写脚本循环长时间连续发射。
- 868MHz 射频频段受当地法规管理，请仅在合法用途和功率范围内使用。
