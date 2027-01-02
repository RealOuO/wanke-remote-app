# 可邻（Kelin）开关 · 无线开关发射台

> 把家里一只只 868MHz 无线开关，收进一个网页控制台。
> 一块树莓派 + 一根天线，一个 `.deb` 装完即用：**无需 RTL-SDR、无需录制，发射程序已内置在包里，无需另行安装 rpitx**，按实体开关配置好即可发射。

这是为「可邻（Kelin）开关」这类 868MHz 固定码无线开关做的自托管网页控制台：
原本要在墙上按的每一只开关，现在都可以在手机 / 平板 / 电脑的网页上一键触发。
安装包已包含运行所需的发射组件与数据，按实体开关上的拨码在网页中配置即可使用。

<p align="center">
  <img src="docs/images/screenshot-desktop.png" alt="桌面端首页" width="720">
</p>

> **本仓库只包含使用文档和发布在 [Releases](https://github.com/RealOuO/wanke-remote-app/releases) 里的安装包，不包含源代码与协议 / 编码实现细节。**

## ⚡ 30 秒上手

```bash
dpkg --print-architecture   # armhf = 32 位系统，arm64 = 64 位系统
# 到 Releases 下载对应架构的 .deb 后：
sudo apt update && sudo apt install ./kelin-remote_3.1.3-1_armhf.deb   # 32 位
sudo apt update && sudo apt install ./kelin-remote_3.1.3-1_arm64.deb   # 64 位
```

装完在手机 / 电脑打开 `http://kelin.local:8080/` →「添加开关」按实体拨码配置 → 试发并保存。完整步骤见 [使用说明](docs/guide.md)，每个页面的按钮与提示见 [页面功能介绍](docs/pages.md)。

## 🎯 适合谁

| 适合 | 不适合 |
|---|---|
| 家里装的是**可邻（Kelin）868MHz 单键 / 双键无线开关** | 其他品牌或频段的无线开关（编码不同，不兼容） |
| 手边有闲置树莓派（Pi 4 / Pi 3 / Zero 2 W / 1 A+）和一根约 8.6cm 导线 | 不想碰硬件、想要开箱即用的整套智能家居 |
| 希望**不换墙面面板、不改线路**，在手机 / 电脑 / 快捷指令里点灯 | 需要外网远程控制、语音助手深度联动或云端账号 |

## ✨ 功能特性

- **全屋开关一个入口**：首页按面板展示所有开关，点按键即发射；单键 / 双键面板都支持。
- **快捷触发与命令行**：设置页选择面板与按键即可生成带令牌的触发链接，填进苹果「快捷指令」等支持 HTTP 的工具，或在树莓派终端用 `kelin-trigger` 命令行触发；链接仅家庭局域网有效。
- **可添加到主屏幕**：支持 PWA，手机浏览器中选「添加到主屏幕」后以独立窗口运行（iPhone Safari 可直接独立窗口打开；安卓浏览器在局域网 `http://` 下可能只生成桌面快捷方式）；页面保持网络优先，升级后刷新即最新界面。
- **性能监控**：新增「性能监控」页，实时查看设备型号与架构、CPU 使用率、SoC 温度、内存构成、CPU 频率与调速器、降频/欠压标记、存储、网络信号和最近 10 次发射耗时；适合对比树莓派 4 与 1 A+ 的运行差异。
- **运行日志**：设置页新增默认折叠的「运行日志」，记录每次发射 / 拒绝 / 配置变更与当时的温度、内存、频率、欠压与 WiFi 信号；展开才刷新，最多保留 200 条（仅内存，重启清零），可筛选、复制与清空。
- **检查更新与一键升级**：设置页「关于」卡可检查 GitHub 最新 Release；有新版时点「升级」自动下载对应架构安装包、SHA256 校验、备份旧版并安装（当前版本安装包已从公开仓库撤下时，会改用本机现成的同版本安装包备份；仍没有则继续升级并在日志中注明无回退备份）；安装失败或新版本服务未正常启动会自动回退到上一版本，失败后可直接再点「升级」重试，无需在树莓派上执行命令。
- **WiFi 热点配网**：没有网络可用时自动开启配网热点 `Kelin-XXXX`（默认密码 `kelin1234`），手机连上后自动弹出配网页（或打开 `http://192.168.4.1`），选家里 2.4GHz WiFi 输入密码即可联网；也可在设置页「网络」点「切换 WiFi」主动进入（10 分钟无人配置自动切回原 WiFi），失败自动回到热点并提示原因。
- **按拨码配置**：对照实体开关在网页上拨码并保存，之后一键发射。
- **无需额外工具**：安装包内置运行所需的发射组件与数据，日常使用不依赖 RTL-SDR 或外部录制文件。
- **零学习成本**：内置「接入指南」页：装包 → 按拨码配置 → 试发保存。
- **响应式多端界面**：桌面左侧固定侧边栏，手机 / 平板自动收成抽屉导航；整页固定视口，内容区滚动并隐藏滚动条。
- **页面可回退**：每个页面有独立锚点（`#home` / `#add` / `#guide` / `#settings`），支持浏览器后退键与手机返回手势；保存或删除开关后自动回到进入前的页面。
- **配置可迁移**：设置页支持导出 / 导入开关库，换一台树莓派直接带走。
- **界面不暴露内部细节**：页面与接口只保留操作所需信息，不显示内部编码、射频与模板等实现细节。
- **一份 `.deb` 全覆盖**：自带 `sendiq` 发射器与 Python 3.7–3.15 多版本运行组件，`apt install` 一条命令完成部署。

## 📸 界面

| 桌面端 | 移动端 |
|---|---|
| ![桌面首页](docs/images/screenshot-desktop.png) | ![移动首页](docs/images/screenshot-mobile.png) |

> 文档截图中的拨码等个人配置已做打码处理；页面本身不展示任何协议或编码信息。

侧边栏包含五个入口：

| 入口 | 作用 |
|---|---|
| **开关** | 日常使用：点了就发射，覆盖所有已保存的面板按键 |
| **添加开关** | 对照实体开关配置新开关：选单/双键 → 拨码 → 试发 → 命名保存 |
| **接入指南** | 硬件准备、安装命令与添加步骤 |
| **设置** | 运行状态、快捷触发链接、配置导出/导入、最近发射记录、运行日志（默认折叠）、检查更新 / 一键升级 |
| **性能监控** | 每 2 秒刷新：CPU、温度、内存、频率、降频标记、存储、网络与最近发射耗时 |

每个页面的区域、按钮、提示与交互细节见 **[页面功能介绍](docs/pages.md)**。

## 📶 WiFi 热点配网（换路由器 / 首次联网）

树莓派没有网络、或连不上已保存的 WiFi 时，会自动开启一个配网热点 `Kelin-XXXX`（WPA2，默认密码 `kelin1234`）；手机连上热点后一般会自动弹出配网页，选家里 WiFi、输密码即可联网，不再需要网线或翻 SD 卡。

### 什么时候会开热点

| 情况 | 怎么进入 | 什么时候开始 |
|---|---|---|
| 全新设备（没有任何已保存的 WiFi） | 自动 | 开机后自动开热点（A+ 约 1 分钟，Pi 4 更快），一直等待配置 |
| 已保存的 WiFi 连不上（换路由器 / 改密码 / 路由器没开） | 自动 | 开机先尝试连接约 40 秒（NetworkManager 仍在连时自动多等一会），仍失败才开热点 |
| 设备已联网，想主动换 WiFi | 网页「设置 → 网络」→ 点「切换 WiFi」→ 确定 | 立即（当前网络会断约 1 分钟） |
| 配网失败 | 自动 | 几秒后重新开热点，配网页显示失败原因 |

热点名后缀 `XXXX` 取无线网卡 MAC 后 4 位（例如 `Kelin-9349`、`Kelin-2017`），**重装系统或换 SD 卡不会变**，只有换无线网卡（或系统改写 MAC）才会变。

### 手机配网步骤

| ① 配网页主界面 | ② 选中 WiFi 后输密码 | ③ 手动输入隐藏网络 |
|---|---|---|
| <img src="docs/images/screenshot-portal-main.png" width="230"> | <img src="docs/images/screenshot-portal-selected.png" width="230"> | <img src="docs/images/screenshot-portal-manual.png" width="230"> |

1. **手机连热点**：在手机 Wi-Fi 列表里找到 `Kelin-XXXX`，输入热点密码（默认 `kelin1234`）；连上后手机访问其他网址会被强制门户接管；
2. **打开配网页**：多数手机会自动弹出「连接家里的 WiFi」页面；没弹出就用浏览器打开 **`http://192.168.4.1`**；
3. **选 WiFi**：页面「附近的 WiFi」列出设备扫描到的网络（2.4GHz 优先，信号强的排前面），每项显示名称、加密方式（`WPA2` / `WPA1 WPA2` / `开放网络`）与信号格；5GHz 网络灰显并标「**5G 不支持**」，不能选；没看到家里 WiFi 点右上角「**刷新**」；隐藏网络点底部「**手动输入**」填名称；
4. **输密码**：点一下 WiFi 名称，底部固定栏出现密码输入框（开放网络不显示），输入密码后点蓝色「**连接**」（密码 8–63 位，或 64 位十六进制）；
5. **等待结果**：进入「正在连接「WiFi 名称」」页面，约 10–20 秒，期间热点会暂时消失、手机可能自动切到别的网络，属正常现象；
6. **成功**：设备自动连上家里 WiFi、退出配网并关闭热点，手机切回家里的 WiFi 后打开 `http://kelin.local:8080/` 即可使用；
   **失败**：热点几秒后自动恢复，配网页顶部出现红色错误条并刷新列表，改对后可直接重试。

| ④ 正在连接（热点会暂时消失） | ⑤ 失败示例（顶部红色错误条，可重试） |
|---|---|
| <img src="docs/images/screenshot-portal-connecting.png" width="230"> | <img src="docs/images/screenshot-portal-error.png" width="230"> |

### 配网页界面有哪些区域

| 区域 | 内容 |
|---|---|
| 顶部标题 | 「连接家里的 WiFi」+「选择下面的 2.4GHz 网络并输入密码，配好后设备会自动联网。」 |
| 当前热点 | 标题下方胶囊标签 `当前热点 Kelin-XXXX` |
| 错误条 | 失败时显示在热点标签下方（红色），内容见下表 |
| 附近的 WiFi | 卡片标题 + 右上角「刷新」；每项为 WiFi 名、加密方式、信号格；5GHz 灰显标「5G 不支持」 |
| 底部提示 | 「只支持 2.4GHz WiFi，5GHz 网络暂不能用。若手机没有自动弹出本页，请用浏览器打开 http://192.168.4.1。」 |
| 底部固定栏 | 未选网络时显示「请选择 WiFi / 从上面选择一个网络，或手动输入名称」，「连接」按钮禁用；选中后显示 WiFi 名 + 加密方式 + 信号百分比、密码输入框、右侧「手动输入」、「连接」按钮 |
| 手动输入模式 | 标题变「手动输入 WiFi」，出现 WiFi 名称输入框（隐藏网络用）与密码框，右侧变「返回列表」 |
| 连接中页面 | 转圈 +「正在连接「WiFi 名」」+「大约需要 10–20 秒…」+ 提示卡「热点会暂时消失…」 |

### 失败原因对照

| 配网页提示 | 含义与处理 |
|---|---|
| 密码错误，或该 WiFi 需要网页认证 | 密码不对，或该网络需要浏览器网页认证（酒店 / 校园网）；改密码重试 |
| 找不到这个 WiFi，请确认名称并靠近路由器后重试 | 扫描不到该 WiFi：确认名称、靠近路由器；隐藏网络请手动输入 |
| 已连上路由器，但没拿到 IP 地址（请检查路由器 DHCP） | 路由器 DHCP 关闭或地址池已满 |
| 连接超时，可能是信号弱或密码不对 | 45 秒内没连上；靠近路由器或重试 |
| 没有修改网络设置的权限（请检查 NetworkManager） | 系统权限异常，查看 `journalctl -u kelin-provision` |
| 连接失败：…… | 其他错误及原始输出 |

### 主动换 WiFi（设置页「网络」卡片）

设备已经联网时，在网页「**设置 → 网络**」卡片可见当前 WiFi、本机地址、信号强度、配网热点名，点「**切换 WiFi**」并确认后立即开热点（当前网络会断约 1 分钟）；几秒后卡片变为「配网热点中：Kelin-XXXX」「192.168.4.1（热点）」，下方展开热点名、密码、3 步提示与自动切回时间，再按上面的手机步骤操作即可。10 分钟内无人配置会自动切回原来的 WiFi。

![设置 · 网络卡片](docs/images/screenshot-network-card.png)

### 修改热点名 / 密码等参数

编辑 `/etc/kelin-provision.conf`（`KEY=VALUE`，注释掉的行用默认值），保存后 `sudo systemctl restart kelin-provision` 生效（升级安装包时保留修改）：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `AP_SSID_PREFIX` | `Kelin-` | 热点名前缀；实际热点名 = 前缀 + 无线网卡 MAC 后 4 位 |
| `AP_PASS` | `kelin1234` | 热点密码，8–63 位（不合法会回退默认） |
| `AP_CHANNEL` | `6` | 2.4G 信道 |
| `AP_TIMEOUT` | `600` | 主动切换后，多少秒无人配置就自动切回原 WiFi |
| `BOOT_WAIT` | `40` | 有已存 WiFi 时，开机连接失败后等多久再开热点 |
| `CONNECT_WAIT` | `45` | 提交 WiFi 后最多尝试连接多少秒 |
| `PORTAL_HOST` / `PORTAL_PORT` | `192.168.4.1` / `80` | 配网页监听地址与端口 |

```bash
# 改热点密码示例
sudo sed -i 's/^#*AP_PASS=.*/AP_PASS=MyHome1234/' /etc/kelin-provision.conf
sudo systemctl restart kelin-provision
```

> 完整说明、排错与命令见 **[使用说明 §5.5 WiFi 配网](docs/guide.md#55-wifi-配网换路由器--首次联网)**；依赖 NetworkManager（`nmcli`）与 `dnsmasq-base`（Raspberry Pi OS Bookworm 默认自带）。

## 🧰 硬件与系统要求

| 必需 | 说明 |
|---|---|
| 树莓派 | Pi 3 / Pi 4（推荐）、Pi Zero 2 W、Pi Zero W（初代，32 位 Legacy 系统）；Pi 5 未验证；Raspberry Pi OS，已联网（任意用户名均可） |
| 868MHz 天线 | 接在 GPIO4（物理引脚 7）；可用约 8.6cm 的 1/4 波长导线，或 868MHz 天线 |
| 手机 / 电脑 | 与树莓派同一局域网 / WiFi |
| 系统 | Raspberry Pi OS（buster / bullseye / bookworm / trixie）或 Debian / Ubuntu 系的 ARM 根文件系统；安装包分 `armhf`（32 位系统）与 `arm64`（64 位系统）两种，在树莓派上用 `dpkg --print-architecture` 查看该装哪一种 |

> **Pi Zero W（初代）说明**：BCM2835 / ARMv6 单核，理论兼容——内置 `sendiq` 按 ARMv6 指令集编译，包内也含 Python 3.7–3.15 字节码；但**必须使用 32 位 Legacy 系统**（Raspbian Buster / Bullseye，装 `armhf` 包），不支持 Bookworm / Trixie；目前未实机验证，单次试发准备也会比 Pi 3 / Pi 4 慢。新购建议优先 **Pi Zero 2 W**（四核，按系统架构选择对应安装包）。Pi Zero 系列没有网口，仅支持 WiFi。
>
> **RTL-SDR 不必要**：安装包已内置发射所需数据，日常使用不需要额外录制工具。

## 🚀 安装（推荐：下载 `.deb`）

### 先判断该装哪个包（Pi 3 / Pi 4 通用）

安装包不按树莓派型号区分，而是按树莓派上运行的**系统架构**区分。登录树莓派后先执行：

```bash
dpkg --print-architecture
```

- 输出 `armhf` → **32 位系统**，安装 `kelin-remote_<版本>_armhf.deb`
- 输出 `arm64` → **64 位系统**，安装 `kelin-remote_<版本>_arm64.deb`

常见情况对照（同一型号刷了不同系统，以命令实际输出为准）：

| 树莓派型号 | 常见系统 | `dpkg --print-architecture` | 应下载的包 |
|---|---|---|---|
| Pi 3 / Pi 3 B+ | 32 位 Raspberry Pi OS（Bullseye / Bookworm 32-bit） | `armhf` | `_armhf.deb` |
| Pi 3 / Pi 3 B+ | 64 位 Raspberry Pi OS | `arm64` | `_arm64.deb` |
| Pi 4 / Pi 400 / CM4 | 64 位 Raspberry Pi OS（Bookworm 默认） | `arm64` | `_arm64.deb` |
| Pi 4 / Pi 400 / CM4 | 32 位 Raspberry Pi OS（Bullseye 默认） | `armhf` | `_armhf.deb` |

简记：**看系统位数，不看板子型号**。也可以用 `uname -m` 辅助判断（`aarch64` 通常对应 64 位系统，`armv7l` / `armv6l` 对应 32 位系统），但最终以 `dpkg --print-architecture` 为准。

### 下载并安装

到 [Releases](https://github.com/RealOuO/wanke-remote-app/releases) 页面下载上一步确认的安装包（文件名里的 `_armhf.deb` / `_arm64.deb` 与命令输出对应；可同时下载 `SHA256SUMS` 校验）。下载后在树莓派上执行对应的一条命令：

```bash
sudo apt update
sudo apt install ./kelin-remote_3.1.3-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./kelin-remote_3.1.3-1_arm64.deb   # 64 位系统（arm64）
```

> 两种架构功能完全一致，只需安装与系统匹配的那一个；64 位系统请勿安装 `armhf` 包（`apt` 无法为 64 位系统补齐 32 位依赖）。

安装包会自动：

1. 检查 / 安装依赖：`python3 (>= 3.7)`、`python3-flask`、`python3-numpy`、`sudo`、`adduser`、`libc6`、`libstdc++6`、`libgcc-s1`（或 `libgcc1`），均由 `apt` 自动补齐
2. 把程序装到 `/opt/kelin-remote/`，用户数据放到 `/var/lib/kelin-remote/switches.json`
3. 创建专用系统用户 `kelin`，并只授予它运行 `/opt/kelin-remote/bin/sendiq` 的免密 sudo
4. 注册并启动开机自启服务 `kelin-remote.service`（默认监听 `0.0.0.0:8080`）
5. 写入配置文件 `/etc/kelin-remote.conf`（端口等参数可改，见 [使用说明 · 修改端口](docs/guide.md#51-修改端口或其他参数)）

安装完成后，在浏览器打开：

```
http://kelin.local:8080/
```

> 安装包会启用 mDNS，把设备以固定域名 `kelin.local` 发布到家庭局域网，树莓派换了 IP 也不用改地址。个别网络（AP 隔离或屏蔽组播）解析不了 `.local` 时，改用 `http://<树莓派IP>:8080/`（IP 可在路由器后台查看）。

> 首次安装会自带 1 组示例面板（虚拟拨码，仅用于演示界面），可在网页里改名、删除或清空。
> 升级 / 重装**不会覆盖**已有的开关库。

## 🎛 三步添加你的开关

1. 看实体开关上的拨码器，从左到右记下每一位是 0 还是 1。
2. 打开「添加开关」：选**单键 / 双键**，按页面位号把拨码拨成与实体开关一致（折叠在「地址 13 位」里的前 13 位也要核对）。
3. 点「🚀 发射」试发，灯状态切换即成功；填名称保存，之后在「开关」页一键控制。

> 这类开关是**翻转逻辑**：同一次操作每执行一次，灯的状态切换一次。
> 详细步骤、运维命令和常见问题见 **[使用说明](docs/guide.md)**；页面说明见 **[页面功能介绍](docs/pages.md)**。

## 📦 安装包内容与系统路径

| 路径 | 说明 |
|---|---|
| `/opt/kelin-remote/` | 程序文件（网页与内置运行数据、`bin/sendiq`、按 Python 版本预编译的运行组件） |
| `/var/lib/kelin-remote/switches.json` | 开关库（`kelin:kelin`，权限 `0640`） |
| `/run/kelin-remote/` | 运行期临时目录 |
| `/usr/bin/kelin-txapp` | 启动器，按系统 `python3` 版本选择运行组件 |
| `/usr/bin/kelin-trigger` | 命令行触发工具（`kelin-trigger list` / `kelin-trigger 厨房 1`） |
| `kelin-remote.service` | systemd 服务，以 `kelin` 用户运行 |
| `/etc/kelin-remote.conf` | 运行配置文件（端口 `PORT` 等，conffile，升级保留修改） |
| `/etc/kelin-remote.token` | 快捷触发访问令牌（首次安装随机生成，升级保留） |
| `/etc/sudoers.d/kelin-remote` | 仅允许 `kelin` 免密执行 `/opt/kelin-remote/bin/sendiq` |

包内所有路径都是标准系统目录，**没有任何 `/home/<用户名>` 之类写死的路径**，不同用户名的树莓派都能直接安装使用。

## 📱 添加到主屏幕与快捷触发

**添加到主屏幕（PWA）**：手机浏览器打开控制台 → 在浏览器菜单选「添加到主屏幕」（iPhone Safari 在分享菜单里）→ 桌面出现「可邻（Kelin）开关」图标，之后点图标打开，像 App 一样使用。iPhone Safari 可直接以独立窗口运行；安卓浏览器在局域网 `http://` 下可能只创建桌面快捷方式（是否独立窗口取决于浏览器）。页面本身始终联网读取最新内容，不依赖离线缓存。

**快捷触发链接**：进入网页「设置 → 快捷触发」，选择面板与按键，点「复制触发链接」即可得到形如下面的链接：

```
http://<树莓派IP>:8080/api/trigger?token=<令牌>&panel=<面板>&key=<按键序号>
```

- 苹果「快捷指令」：新建快捷指令 → 添加操作「获取 URL 内容」→ 粘贴链接（方法 GET）→ 可放到主屏幕、小组件、Siri 或操作按钮；
- 安卓 HTTP 工具 / 自动化：把链接填进对应工具，调用一次触发一次；
- 每次调用切换一次灯的状态（翻转逻辑）；链接带有访问令牌，仅家庭局域网内有效，请勿公开分享。

**命令行触发**：在树莓派终端执行（默认调用本机服务）：

```bash
kelin-trigger list                  # 列出面板与按键
kelin-trigger 厨房 1                 # 触发「厨房」的第 1 个按键
kelin-trigger url 客厅/入户 客厅      # 打印对应的快捷触发链接
```

从同一局域网的电脑远程调用：`kelin-trigger --url http://<树莓派IP>:8080 --token <令牌> 厨房 1`（令牌可用 `sudo cat /etc/kelin-remote.token` 查看）。

## 🔧 常用运维

```bash
systemctl status kelin-remote --no-pager     # 查看服务状态
sudo systemctl restart kelin-remote          # 重启服务（修改配置 / 端口后）
journalctl -u kelin-remote -n 50 --no-pager  # 查看日志
sudo apt remove kelin-remote                 # 卸载（保留开关库）
sudo apt purge kelin-remote                  # 彻底卸载（同时删除开关库和 kelin 用户）
```

- **改端口**：编辑 `/etc/kelin-remote.conf`，取消注释并写入 `PORT=8090`（默认 `8080`），
  然后 `sudo systemctl restart kelin-remote`，网页地址变为 `http://<树莓派IP>:8090/`。
  其它运行参数已按实测结果预置，非必要请勿修改；具体见 [使用说明 · 高级配置](docs/guide.md#5-高级配置)。
- **备份 / 迁移**：在网页「设置」页导出 JSON，换机后在「设置」页导入即可；数据也保存在 `/var/lib/kelin-remote/switches.json`。
- **查看快捷触发令牌**：`sudo cat /etc/kelin-remote.token`；需要重新生成时删除该文件后重新安装安装包即可。

## ⚠️ 安全与合规提示

- 天线接在 GPIO4（物理引脚 7），导线末端请做好绝缘，不要碰到金属外壳、地或其它引脚；想更稳妥可串一个 100–330Ω 电阻。
- 发射时让天线远离灯的接收模块和 RTL-SDR，留出几十厘米以上距离；不要长时间连续发射（单次约 3 秒已足够）。
- 868MHz 属于当地无线电法规管理的频段，请仅在合法范围内使用本工具。
- 页面提示某些配置或扩展功能尚未验证 / 暂未支持时，请保持默认设置，不要依赖未验证功能。
- 快捷触发接口只允许家庭局域网与本机访问，访问令牌仅用于快捷调用，不要把端口映射到公网，也不要把带令牌的链接公开分享。

## 📄 文档

- [页面功能介绍](docs/pages.md)（每个页面的区域、按钮与交互说明）
- [使用说明 · 从安装到日常使用](docs/guide.md)
- [更新日志](docs/CHANGELOG.md)（最新版本的更新说明见 [docs/release-notes.md](docs/release-notes.md)）
- [WiFi 配网方案：自己开热点、手机配网](docs/provisioning.md)（流程图见 [docs/provisioning-flow.svg](docs/provisioning-flow.svg)）
- [树莓派 1 Model A+ 无线网卡 AP 模式内核补丁记录](docs/kmod-ap-patch.md)

## 💬 技术支持与反馈

- 安装、使用中遇到问题，请在本仓库的 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 留言，并附上：树莓派型号与系统版本（`uname -m && cat /etc/os-release | head -2`）、`systemctl status kelin-remote --no-pager` 的输出、以及网页上操作的现象。
- 本仓库仅用于发布文档与安装包；源代码与实现细节不公开，请勿通过 Issues 索要源码或协议细节。
- 安装包内置的 `sendiq` 二进制来自开源项目 [rpitx](https://github.com/F5OEO/rpitx)（GPLv3），许可证原文会随包安装到 `/usr/share/doc/kelin-remote/LICENCE.rpitx`。
