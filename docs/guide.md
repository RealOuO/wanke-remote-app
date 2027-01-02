# 使用说明

本文面向拿到树莓派和安装包、准备把「可邻（Kelin）开关」无线开关搬进网页的最终用户。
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

- 输出 **`armhf`**（32 位系统）→ 选 `kelin-remote_<版本>_armhf.deb`
- 输出 **`arm64`**（64 位系统）→ 选 `kelin-remote_<版本>_arm64.deb`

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

- **32 位系统（`armhf`）**：`kelin-remote_<版本>_armhf.deb`
- **64 位系统（`arm64`）**：`kelin-remote_<版本>_arm64.deb`
- `SHA256SUMS`（可选，用于校验文件完整）

可直接在树莓派上 `wget`（把版本号换成实际版本，按 `dpkg --print-architecture` 的输出二选一）：

```bash
# 32 位系统（armhf）
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v3.1.4/kelin-remote_3.1.4-1_armhf.deb

# 64 位系统（arm64）
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v3.1.4/kelin-remote_3.1.4-1_arm64.deb

# 校验（只下载了一个包时加 --ignore-missing，跳过另一个包的缺失提示）
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v3.1.4/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

### 2.3 安装

按系统架构执行对应的一条命令（32 位 / 64 位二选一，与 `dpkg --print-architecture` 的输出对应）：

```bash
sudo apt update
sudo apt install ./kelin-remote_3.1.4-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./kelin-remote_3.1.4-1_arm64.deb   # 64 位系统（arm64）
```

安装过程会自动补齐依赖，并：

- 把程序放到 `/opt/kelin-remote/`；
- 创建系统用户 `kelin` 与数据目录 `/var/lib/kelin-remote/`；
- 写入配置文件 `/etc/kelin-remote.conf`（端口等参数可改，见 §5.1）；
- 注册并启动服务 `kelin-remote.service`（开机自启，默认端口 `8080`）。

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
systemctl is-active kelin-remote          # 应输出 active
hostname -I                               # 记下树莓派的 IP，例如 192.168.1.50
```

在手机或电脑浏览器打开：

```
http://kelin.local:8080/
```

> `kelin.local` 是安装包通过 mDNS 自动发布的固定域名，树莓派换了 IP 也不用改。个别网络不支持 `.local` 时，改用 `http://<树莓派IP>:8080/`（IP 可在路由器后台查看）。

能看到「开关」页的示例面板卡片（示例开关）就说明安装成功。首次打开可点左侧「接入指南」查看安装与上手提示。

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
   折叠的「地址 13 位」按实体开关照抄（同一户多个面板通常相同）；页面提示尚未验证的字段请不要修改。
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
- **检查更新 / 一键升级**：点「检查更新」查询 GitHub 最新 Release；有新版时显示更新说明和「升级到 vX.Y.Z」，点一下即可下载、校验并安装（服务短暂重启约 10–20 秒，页面自动刷新），无需在树莓派上执行命令；安装前会预检磁盘空间并准备回退包（优先从公开仓库下载当前版本安装包；旧版本附件已撤下时改用本机现成的同版本安装包；都找不到时仍会继续升级，但运行日志会注明「无回退备份」），安装后会确认新版本服务正常响应，否则自动回退到上一版本；失败或回退后可直接再点「升级到 vX.Y.Z」重试。

### 3.4 添加到主屏幕（PWA）

用手机浏览器打开控制台后，在浏览器菜单里选「添加到主屏幕」（iPhone Safari 在分享菜单中），桌面会出现「可邻（Kelin）开关」应用图标，之后点图标打开，像 App 一样使用。iPhone Safari 可直接以独立窗口运行；安卓浏览器在局域网 `http://` 下可能只创建桌面快捷方式。页面始终联网读取最新内容，升级后刷新即可看到新版。

---

## 4. 拨码怎么读

- 实体开关上的拨码器从左到右读取：拨到 ON 记 `1`，否则记 `0`，按页面位序逐位填入即可。
- 单键面板只有一个按键；双键面板有两个按键，分别对应两个按键的配置字段，按实体面板选择面板类型。
- 同一套住宅里的面板通常共用相同的系统地址（折叠在「地址 13 位」里）；首次添加时页面会沿用已保存面板的地址，如与实体拨码不同请逐位改对。
- 拨码各位的具体含义与编码细节属于实现细节，不在公开文档中展开；按页面位号逐位照抄实体拨码即可。

---

## 5. 高级配置

### 5.1 修改端口或其他参数

服务读取配置文件 `/etc/kelin-remote.conf`（`KEY=VALUE`，`#` 开头为注释；升级时保留你的修改）。
编辑它：

```bash
sudo nano /etc/kelin-remote.conf
```

默认端口是 `8080`，文件里关于端口的行默认被注释掉了。要改端口，就把注释去掉并写上端口号（例如 8090）：

```ini
PORT=8090
```

保存后重启服务：

```bash
sudo systemctl restart kelin-remote
```

之后网页地址变为 `http://<树莓派IP>:8090/`，网页「接入指南」里显示的地址也会跟着变成实际端口。

不配置时使用以下默认值：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `PORT` | `8080` | 网页监听端口（1–65535） |
| `KELIN_DATA_DIR` | `/var/lib/kelin-remote` | 开关库所在目录 |
| `KELIN_RUN_DIR` | `/run/kelin-remote` | 运行时临时目录 |
| `SENDIQ` | `/opt/kelin-remote/bin/sendiq` | 发射器路径 |

> 配置文件中的其它运行参数已按实测结果预置，非必要请勿修改；修改前建议先备份 `/etc/kelin-remote.conf`。
>
> 之前文档里的 systemd override 方式（`sudo systemctl edit kelin-remote` 写 `[Service]` + `Environment=PORT=8090`）仍然可用；
> 但如果 `/etc/kelin-remote.conf` 里也写了同名变量，以配置文件为准，建议统一改配置文件。

### 5.2 手动管理开关库

开关库是普通 JSON 文件 `/var/lib/kelin-remote/switches.json`：

```bash
sudo cp /var/lib/kelin-remote/switches.json ~/switches.backup.json     # 备份
sudo -u kelin cp ~/switches.backup.json /var/lib/kelin-remote/switches.json  # 恢复
```

改完文件后在网页刷新即可（如果服务正在读写导致权限变化，执行 `sudo systemctl restart kelin-remote`）。
日常更推荐用「设置」页的导出 / 导入按钮。

### 5.3 日志

```bash
journalctl -u kelin-remote -n 100 --no-pager
journalctl -u kelin-remote -f            # 实时跟踪
```

### 5.4 快捷触发（快捷指令 / 命令行）

**网页生成链接**：进入「设置 → 快捷触发」，选择面板与按键，点「复制触发链接」。链接形如：

```
http://<树莓派IP>:8080/api/trigger?token=<令牌>&panel=<面板>&key=<按键序号>
```

- `panel` 可用面板名称或列表序号（从 1 开始）；`key` 可用按键序号（从 1 开始）或按键名称，单键面板可省略；
- 调用一次触发一次，每次调用切换一次灯的状态；
- 只允许家庭局域网与本机访问，局域网访问需带令牌。令牌在首次安装时随机生成到 `/etc/kelin-remote.token`，升级保留，可用 `sudo cat /etc/kelin-remote.token` 查看；删除该文件后重新安装安装包可重新生成；
- 苹果「快捷指令」：新建快捷指令 → 添加操作「获取 URL 内容」→ 粘贴链接（方法 GET）→ 可放到主屏幕、Siri 或小组件；安卓 HTTP 工具与自动化同理；
- 不要把端口映射到公网，也不要把令牌或链接公开分享。

**命令行**（`/usr/bin/kelin-trigger`，默认调用本机服务）：

```bash
kelin-trigger list                  # 列出面板与按键
kelin-trigger 厨房 1                 # 触发一次
kelin-trigger url 厨房 1             # 打印对应的快捷触发链接
kelin-trigger --url http://<树莓派IP>:8080 --token <令牌> 厨房 1   # 从局域网其它电脑调用
```

### 5.5 WiFi 配网（换路由器 / 首次联网）

树莓派没有网络可用、也连不上已保存的 WiFi 时，会自动开一个配网热点 `Kelin-XXXX`（WPA2，默认密码 `kelin1234`，网关 `192.168.4.1`），手机连接热点后会自动弹出配网页（没弹出就用浏览器打开 **`http://192.168.4.1`**），在页面上选家里 WiFi、输密码就能完成联网。

<p>
  <img src="images/screenshot-portal-main.png" width="230" alt="配网页主界面：当前热点、附近 WiFi 列表">
  <img src="images/screenshot-portal-selected.png" width="230" alt="选中 WiFi 后底部出现密码输入框与连接按钮">
  <img src="images/screenshot-portal-manual.png" width="230" alt="手动输入隐藏 WiFi 名称">
</p>

#### 5.5.1 什么时候会进入配网

| 情况 | 怎么进入 | 什么时候开始 |
|---|---|---|
| 全新设备（没有任何已保存的 WiFi） | 自动 | 开机后自动开热点（A+ 约 1 分钟，Pi 4 更快），一直等待配置 |
| 已保存的 WiFi 连不上（换路由器 / 改密码 / 路由器没开） | 自动 | 开机先尝试连接约 40 秒（NetworkManager 仍在连时自动多等一会），仍失败才开热点 |
| 设备已联网，想主动换 WiFi | 网页「设置 → 网络」→「切换 WiFi」→ 确认 | 立即；当前网络会断约 1 分钟 |
| 配网失败 | 自动 | 几秒后重新开热点，配网页显示失败原因 |

#### 5.5.2 控制台里怎么点（主动换 WiFi）

1. 手机或电脑连接原来的家庭 WiFi，打开 `http://kelin.local:8080/`（或 `http://<树莓派IP>:8080/`），进入「**设置**」；
2. 找到「**网络**」卡片，可看到当前 WiFi、本机地址、信号强度、配网热点名；
3. 点「**切换 WiFi**」，在确认弹窗点「确定」（提示当前网络会断开约 1 分钟）；
4. 几秒后卡片变为「配网热点中：Kelin-XXXX」「192.168.4.1（热点）」，按钮变为「查看热点信息」，卡片下方展开热点名、热点密码与三步提示；
5. 记下热点名和密码，用手机连接这个热点，继续 5.5.3。

![设置 · 网络卡片](images/screenshot-network-card.png)

> 提示：热点名后缀 `XXXX` 取无线网卡 MAC 地址后 4 位（如 A+ 为 `Kelin-9349`，Pi 4 为 `Kelin-2017`），重装系统或换 SD 卡不会变；只有更换无线网卡（或系统改写了 MAC）才会变。
> 主动切换后 10 分钟内没人完成配置，设备会自动切回原来的 WiFi，不用担心把自己锁在外面。

#### 5.5.3 手机配网步骤（每一步看到什么）

1. **手机连热点**：在手机 Wi-Fi 列表里找到 `Kelin-XXXX`，输入热点密码（默认 `kelin1234`）。手机访问其他网址会被强制门户接管。
2. **自动弹出配网页**：多数手机会自动弹出「连接家里的 WiFi」页面；没有弹出时，打开手机浏览器访问 **`http://192.168.4.1`**。
3. **选 WiFi**：页面「附近的 WiFi」列出扫描结果（2.4GHz 优先，信号强的排前面）。每一项显示：WiFi 名称、加密方式（`WPA2` / `WPA1 WPA2` / `开放网络`）、右侧信号格。5GHz 网络会灰显并标「**5G 不支持**」，不能选。列表没看到家里的 WiFi 就点右上角「**刷新**」；隐藏网络点底部「**手动输入**」。
4. **输密码**：点一下 WiFi 名称，底部固定栏会显示选中的 WiFi（加密方式与信号百分比）和密码输入框（开放网络不显示密码框）；输入密码后点蓝色「**连接**」。
5. **等待连接**：进入「正在连接「WiFi 名称」」页面，一般 10–20 秒；期间热点会暂时消失，手机可能自动切到别的网络，属于正常现象。
6. **看结果**：
   - 成功：设备自动连上家里 WiFi 并退出配网，热点关闭；手机切回家里的 WiFi 后，打开 `http://kelin.local:8080/`（或树莓派新 IP）即可正常使用；
   - 失败：热点在几秒后自动恢复，配网页顶部出现红色错误条并刷新 WiFi 列表（见 5.5.5），修改后可直接重试。

<p>
  <img src="images/screenshot-portal-connecting.png" width="230" alt="正在连接页面：提示热点会暂时消失">
  <img src="images/screenshot-portal-error.png" width="230" alt="连接失败：页面顶部显示红色错误原因，可重试">
</p>

#### 5.5.4 配网页界面说明

| 区域 | 内容 |
|---|---|
| 顶部标题 | 「连接家里的 WiFi」+ 说明文字「选择下面的 2.4GHz 网络并输入密码，配好后设备会自动联网。」 |
| 当前热点 | 标题下方的胶囊标签：`当前热点 Kelin-XXXX` |
| 错误条 | 连接失败时出现在热点标签下方（红色），显示失败原因，见 5.5.5 |
| 附近的 WiFi | 卡片标题 + 右上角「刷新」；每项为 WiFi 名称、加密方式、信号格；看到的是设备扫到的真实网络 |
| 5GHz 网络 | 灰显 + 「5G 不支持」标签，不可点击 |
| 列表底部提示 | 「只支持 2.4GHz WiFi，5GHz 网络暂不能用。若手机没有自动弹出本页，请用浏览器打开 http://192.168.4.1。」 |
| 底部固定栏（未选网络） | 「请选择 WiFi / 从上面选择一个网络，或手动输入名称」，按钮「连接」为禁用状态；右侧「手动输入」 |
| 底部固定栏（已选网络） | WiFi 名称 + 加密方式 + 信号百分比、密码输入框、右侧「手动输入」、蓝色「连接」按钮 |
| 手动输入模式 | 标题变「手动输入 WiFi」+ 说明「适用于隐藏网络；开放网络密码留空即可」，出现 WiFi 名称输入框与密码框，右侧变「返回列表」 |
| 连接中页面 | 转圈 + 「正在连接「WiFi 名称」」+「正在建立连接，大约需要 10–20 秒…」+ 提示卡「热点会暂时消失…」 |
| 密码校验 | 输密码时若长度不在 8–63 位会提示「密码长度应为 8–63 位（开放网络请留空）」；也可填 64 位十六进制 PSK |

#### 5.5.5 失败原因对照

| 配网页提示 | 含义与处理 |
|---|---|
| 密码错误，或该 WiFi 需要网页认证 | 密码不对，或该网络需要浏览器网页认证（酒店/校园网）；改密码重试 |
| 找不到这个 WiFi，请确认名称并靠近路由器后重试 | 扫描不到该 WiFi：确认名称、靠近路由器；隐藏网络请手动输入 |
| 已连上路由器，但没拿到 IP 地址（请检查路由器 DHCP） | 路由器 DHCP 关闭或地址池已满 |
| 连接超时，可能是信号弱或密码不对 | 45 秒内没连上；靠近路由器或重试 |
| 没有修改网络设置的权限（请检查 NetworkManager） | 系统权限异常，查看 `journalctl -u kelin-provision` |
| 连接失败：…… | 其他错误及原始输出 |

#### 5.5.6 修改热点名 / 密码等参数

编辑 `/etc/kelin-provision.conf`（`KEY=VALUE` 格式，注释掉的行使用内置默认值），保存后执行 `sudo systemctl restart kelin-provision` 生效（升级安装包时保留你的修改）：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `AP_SSID_PREFIX` | `Kelin-` | 热点名前缀；实际热点名 = 前缀 + 无线网卡 MAC 后 4 位 |
| `AP_PASS` | `kelin1234` | 热点密码，8–63 位（不合法的值会回退默认） |
| `AP_CHANNEL` | `6` | 2.4G 信道（1 / 6 / 11 互不干扰，一般不用改） |
| `AP_TIMEOUT` | `600` | 主动切换后，多少秒无人配置就自动切回原 WiFi |
| `BOOT_WAIT` | `40` | 有已存 WiFi 时，开机连接失败后等多久再开热点 |
| `CONNECT_WAIT` | `45` | 提交 WiFi 后最多尝试连接多少秒 |
| `PORTAL_HOST` / `PORTAL_PORT` | `192.168.4.1` / `80` | 配网页监听地址与端口 |
| `WIFI_IFACE` | 自动检测 | 指定无线网卡接口名（一般留空） |

改热点密码示例：

```bash
sudo sed -i 's/^#*AP_PASS=.*/AP_PASS=MyHome1234/' /etc/kelin-provision.conf
sudo systemctl restart kelin-provision
```

#### 5.5.7 说明与排错

- 热点与扫描都按 **2.4GHz** 设计（树莓派 1 Model A+ 的无线网卡仅支持 2.4GHz；5GHz 网络在列表中会标为不支持）；
- 配网页地址固定为 `http://192.168.4.1`，只在热点开启期间可用；正常联网后配网页监听关闭；
- 依赖 NetworkManager（`nmcli`）与 `dnsmasq-base`（Raspberry Pi OS Bookworm 默认已有；缺失时 `sudo apt install network-manager dnsmasq-base` 后 `sudo systemctl restart kelin-provision`）；
- 网络守护兜底：NetworkManager 异常退出会被 systemd 自动拉起（drop-in `Restart=always`）；`nmcli` 连续 45 秒无响应（NM 卡死或被手动停掉）时守护会自动 `systemctl restart NetworkManager`（至少间隔 2 分钟）；配网守护自身带 180 秒 systemd 看门狗，假死会被重启；
- 一直停在热点且看不到家里 WiFi：确认路由器开了 2.4GHz、热点离路由器不要太远；也可以点「手动输入」直接填 WiFi 名称（隐藏网络可用）；
- 配网服务日志：`journalctl -u kelin-provision -n 100 --no-pager`；状态查看 `sudo kelin-provision status`；重启 / 停止：`sudo systemctl restart kelin-provision` / `sudo systemctl stop kelin-provision`；如需退出热点立刻切回原 WiFi：`sudo kelin-provision exit-ap`；
- 树莓派 1 Model A+ 的 RTL8188EU 无线网卡 AP 模式补丁随 32 位安装包提供（内核 `6.12.119+rpt-rpi-v6`），安装时自动处理并锁定内核，重启后生效；
- 配网过程中不要断电；若失败，设备会自动回到热点或原 WiFi。

### 5.6 从 v2.8.x 升级到 v3.0.0（更名迁移）

v3.0.0 把技术标识也统一改成了 `kelin`：包名 `kelin-remote`，服务 `kelin-remote.service` / `kelin-provision.service`，路径 `/opt/kelin-remote`、`/etc/kelin-remote.conf`、`/etc/kelin-provision.conf`、`/var/lib/kelin-remote`，系统用户 `kelin`，配网热点 `Kelin-XXXX`（默认密码 `kelin1234`），控制台固定域名 `http://kelin.local:8080/`。

已装 v2.8.x 的设备需要**手动安装一次** v3.0.0（旧版网页一键升级只认旧包名 `wanke-remote_`，不能跨包名安装）：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./kelin-remote_3.1.4-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./kelin-remote_3.1.4-1_arm64.deb   # 64 位系统（arm64）
```

安装脚本会自动迁移：开关库与升级备份（`/var/lib/wanke-remote` → `/var/lib/kelin-remote`）、快捷触发令牌、配置文件中你改过的设置、已存 WiFi 连接名（`wanke-wifi` → `kelin-wifi`）、avahi 原配置备份；并清理旧服务、旧文件和旧用户 `wanke`。装完后用 `http://kelin.local:8080/` 访问（个别网络不支持 `.local` 时用 `http://<树莓派IP>:8080/`），之后的版本可继续网页一键升级。

> 升级后配网热点名和默认密码都变了（`Kelin-XXXX` / `kelin1234`）；如果旧版改过热点密码，会一并沿用。

---

---

## 6. 常见问题（FAQ）

**Q：浏览器打不开 `http://kelin.local:8080/` 或 `http://<树莓派IP>:8080/`？**

1. `systemctl is-active kelin-remote` 是否为 `active`？不是就看 `journalctl -u kelin-remote -n 50`。
2. 手机/电脑是否和树莓派在同一 WiFi/局域网（有些路由器开启了 AP 隔离，需关闭）。
3. 先试 IP 地址：`hostname -I` 或路由器后台查看。`.local` 域名需要 mDNS（`avahi-daemon`），若网络屏蔽组播/开了 AP 隔离则可能解析不了，换 IP 地址访问即可。
4. 树莓派 IP 是否变了（`hostname -I` 或路由器后台查看）。
5. 是否改了端口（§5.1）。

**Q：点「发射」提示失败？**

查看日志：

```bash
journalctl -u kelin-remote -n 30 --no-pager
```

- 若看到 `sudo: a password is required` 或 sudoers 报错：检查 `/etc/sudoers.d/kelin-remote` 是否存在、内容是否为
  `kelin ALL=(root) NOPASSWD: /opt/kelin-remote/bin/sendiq`；可 `sudo dpkg-reconfigure kelin-remote` 重新执行配置。
- 若日志提示临时文件相关错误（如 `input file issue`）：检查 `/run/kelin-remote` 是否可写（`sudo systemctl restart kelin-remote` 会重建）。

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

不会。`apt` 升级/重装只替换程序文件，`/var/lib/kelin-remote/switches.json` 原样保留。
重装前也可以先在「设置」页导出一份 JSON 备份。

**Q：怎么卸载 / 换一台树莓派？**

```bash
sudo apt remove kelin-remote     # 卸载程序，保留开关库（以后重装还在）
sudo apt purge kelin-remote      # 连开关库、服务用户、sudoers 一起删掉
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
