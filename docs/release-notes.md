## 可邻（Kelin）开关 无线开关发射台 v3.1.4

**WiFi 断了以后自动恢复，不再需要重启设备**：配网守护加入完整的断网自愈链路，掉了自己能连回来；连不回来也会尽量把热点开出来。

- **链路活性探测**：NetworkManager 显示「已连接」时再 ping 一下默认网关，连续 2 次失败才判为断网——抓「显示连上但实际不通」的假死。
- **恢复阶梯（宽限期过后依次尝试）**：① 主动重连 `kelin-wifi` → ② 开关一次无线射频 → ③ 重载无线驱动（A+ 的 `rtl8xxxu`）→ ④ 都无效才进配网热点。WiFi 中途恢复立即停止后续步骤。
- **网卡消失/未就绪不再干等**：之前 `wlan0` 从系统消失会无限重计宽限期，既不连也不开热点；现在超时后周期性重载驱动、仍没有就重启 NetworkManager。
- **热点起不来也会自愈**：连续 3 次启动失败重载驱动、6 次重启 NetworkManager；可选 `REBOOT_AFTER`（默认关闭）在热点长期起不来时自动重启设备。
- **热点模式下连回原 WiFi 自动退出**：不再把刚恢复的网络踢掉重开热点。
- **关闭无线网卡省电**：新配网的 `kelin-wifi` 设置 `802-11-wireless.powersave=2`，减少 A+ 空闲时掉线。
- **升级**：`sudo apt install ./kelin-remote_3.1.4-1_<arch>.deb`，v3.1.2 / v3.1.3 可直接在网页里一键升级。

---

## 可邻（Kelin）开关 无线开关发射台 v3.1.3

**修复旧版本无法网页一键升级**：旧版本安装包从公开仓库撤下后，一键升级无法下载「当前版本安装包」作回退备份，会直接中止（如 v3.1.1 的「找不到当前版本 v3.1.1 的 armhf 安装包，无法备份，已中止升级」）。现在不会再卡住。

- **回退备份三级兜底**：先照旧从公开仓库下载当前版本 deb；
- 仓库里已没有当前版本安装包（或下载 / 校验失败）时，改用本机现成的同版本 deb（升级缓存目录、`/tmp`、apt 缓存）；
- 本机也找不到时不阻塞升级，照常安装，并在设置 → 关于与运行日志中注明「无回退备份」及原因（此时若安装失败，升级助手无法自动回退，会直接报错）。
- **其余不变**：新包 SHA256 校验、磁盘空间预检、安装后健康检查与自动回退、失败后可直接重试均照旧。
- **升级**：`sudo apt install ./kelin-remote_3.1.3-1_<arch>.deb`，v3.1.2 可直接在网页里一键升级；仍在 v3.1.1 及更早版本（且拿不到当前版本包）的设备可手动安装一次本版本，之后恢复网页一键升级。

---

## 可邻（Kelin）开关 无线开关发射台 v3.1.2

**首次安装改为 1 组虚拟示例开关**：发布安装包不再内置任何真实家庭的开关库；已保存的开关库不受影响，升级 / 重装照常保留。

- **示例开关库**：安装包内置的 `switches.default.json` 现在只有 1 组虚拟示例（「示例开关」/「示例按键」，虚拟 24 位拨码），只在**首次安装**（数据目录还没有 `switches.json`）时写入；升级或重装不会覆盖已有开关。
- **添加页默认地址**：默认的 13 位地址改为虚拟值；已有开关库时，打开「添加开关」会自动沿用已保存面板的地址前缀（老用户仍自动带出原来的地址），仍可在「地址 13 位」里逐位修改。
- **文档**：README 与使用说明同步为「首次安装自带 1 组示例面板」，并提示折叠的「地址 13 位」按实体拨码核对。
- **旧安装包撤下**：此前版本的安装包已从 Releases 移除，请使用本版本或更新版本。
- **升级**：`sudo apt install ./kelin-remote_3.1.2-1_<arch>.deb`（v3.0.x / v3.1.x 网页一键升级可正常识别）。

---

## 可邻（Kelin）开关 无线开关发射台 v3.1.1

**控制台交互修复**：修正 v3.1.0 界面改版后的 4 个交互问题，功能与数据格式不变。

- **拨码固定一行**：添加开关页的 N1 / N2 四位拨码不再在中等宽度窗口下折成两行；容器太窄时改为 N1 / N2 两张卡自动上下排，拨码本身始终保持一行。
- **键盘拨码焦点保持**：用键盘（Tab 选中后按空格 / 回车）切换某一位拨码后，焦点留在原来那一位，不会跳回第一位，连续拨码不用反复按 Tab。
- **保存 / 删除防重复提交**：点击「保存」或确认删除后按钮立即禁用，请求返回前不会重复发送，避免连点产生重复面板或重复请求。
- **单键 / 双键切换不丢内容**：在单键 / 双键之间切换时，原先填好的 N2 四位拨码和已输入的按键名会保留，切回双键可恢复；切换后 type 按钮状态与拨码重新同步。
- **升级**：`sudo apt install ./kelin-remote_3.1.1-1_<arch>.deb`（v3.0.x 及 v3.1.0 网页一键升级可正常识别）。

---

## 可邻（Kelin）开关 无线开关发射台 v3.1.0

**控制台界面改版**：从「列表式控制台」换成「按键墙」，桌面和手机都更好点、更好看；功能全部保留，无协议与数据格式变化。

- **首页按键墙**：单键面板合并为整块可点击卡片，名称与按键名重复时只显示一次，10 组面板桌面 3 行内放下，手机 2 列；双键面板紧凑卡内放两个键；单键 / 双键卡片等高，名称、类型徽标与双键头部对齐，单键 / 双键带「单键」「双键」徽标；保留按键右上角圆形灯晕（并避开编辑按钮）；发射中 / 已发射 / 失败状态用卡片变色 + 底部提示反馈。
- **添加开关**：桌面端左右两栏，左边编辑拨码、右边试发与保存，不用再来回滚动；单键 / 双键切换更清楚，单键模式下 N2 四个拨码保持可读并提示「单键模式不生效」；试发按钮改为次要样式，主操作只留「保存」；「删除此开关」增加二次确认。
- **设置拆分为四组**：设备（运行状态、网络、配置备份）/ 联动（快捷触发，链接框内嵌复制按钮）/ 记录（最近发射、日志筛选与展开，离开子页自动停止轮询）/ 关于（版本与更新）。
- **性能监控**：刚打开趋势图时显示「采样中 n/30」，采样满 3 个点后再画曲线，不再出现只有一小段线的错觉。
- **手机端触控优化**：菜单键、抽屉关闭键、单双键切换、设置子标签、日志筛选和地址拨码等触控目标放大到约 44px，卡片编辑按钮的可点击区域也扩大到约 48px。
- **视觉**：琥珀色统一为主操作色（红色只留给删除），提高次要文字对比度并统一字号。
- **已知现象**：A+ 等使用 USB 无线网卡的设备空闲时可能每约 5 分钟出现一次约 2 秒的 WiFi 断连自动恢复，不影响使用，正在排查。
- **升级**：`sudo apt install ./kelin-remote_3.1.0-1_<arch>.deb`（v3.0.x 网页一键升级可正常识别）。

---

## 可邻（Kelin）开关 无线开关发射台 v3.0.2

收紧「判定超时 → 切配网热点」之间的决策-动作窗口，避免刚连上的 WiFi 被切成热点。

- **仅必要时查已存 WiFi**：判定超时后不再每次调用 `_pick_autoconnect_wifi()`（`prev_conn` 在开始等待时已记录），省掉一次 nmcli 调用；
- **复查紧挨动作**：网络复查 `_network_ok()` 挪到最后、紧贴 `connection up kelin-ap` 之前；
- **跳过重复 radio 检查**：正常态判定超时与「无已存 WiFi」两条路径同一拍开头已查过无线总开关，不再在进入热点前重复查询；
- **升级**：`sudo apt install ./kelin-remote_3.0.2-1_<arch>.deb`（v3.0.x 网页一键升级可正常识别）。

---

## 可邻（Kelin）开关 无线开关发射台 v3.0.1

修复开机较慢时「明明能连上 WiFi，却被配网守护踢掉切热点」的问题。

- **网卡未就绪不计时**：开机早期无线网卡驱动还没加载完（A+ 实测 wlan0 要 110–120 秒才出现）时，配网守护不再消耗 40 秒等待时间，改为 wlan0 就绪后才开始计宽限；
- **连接中多等一会儿**：已存 WiFi 仍在连接（含关联成功、正在等 DHCP 拿 IP）时，宽限延长次数从最多 3 次提高到 6 次（每次 10 秒），覆盖 DHCP 45 秒超时；
- **切热点前再确认**：判定超时后、真正切换热点前，再查一次网络状态；如果这几秒里已经连上，就取消进入热点；
- **升级**：`sudo apt install ./kelin-remote_3.0.1-1_<arch>.deb`（v3.0.x 网页一键升级可正常识别）。

---

## 可邻（Kelin）开关 无线开关发射台 v3.0.0

**全量更名版本**：技术标识从 `wanke` 统一改为 `kelin`，与「可邻（Kelin）开关」品牌对齐。功能与 v2.8.7 一致。

- **安装包与命令**：包名 `kelin-remote`；服务 `kelin-remote.service` / `kelin-provision.service`；命令 `kelin-trigger` / `kelin-provision` / `kelin-update`；
- **路径与用户**：`/opt/kelin-remote`、`/etc/kelin-remote.conf`、`/etc/kelin-remote.token`、`/etc/kelin-provision.conf`、`/var/lib/kelin-remote`、`/var/lib/kelin-provision`、系统用户 `kelin`、环境变量 `KELIN_*`；
- **配网标识**：热点 `Kelin-XXXX`（默认密码 `kelin1234`）、固定域名 `kelin.local`、NetworkManager 连接 `kelin-wifi` / `kelin-ap`、dnsmasq 配置 `kelin-portal.conf`、NetworkManager drop-in `10-kelin-restart.conf`；
- **自动迁移**：从 v2.8.x 安装本版时，安装脚本会自动迁移开关库与升级备份、快捷触发令牌、配置文件里的自定义项、已存 WiFi 连接名（`wanke-wifi` → `kelin-wifi`）、avahi 原配置备份，并清理旧服务、旧文件与旧用户 `wanke`；
- **从 v2.8.x 升级需手动安装一次**：包名已变，旧版网页「一键升级」只认旧包名，无法跨包名安装；请按下面命令手动装一次本版，之后版本的网页一键升级恢复正常；
- **保持不变**：GitHub 仓库名 `RealOuO/wanke-remote-app`（公开）与 `RealOuO/wanke-remote`（源码）不变。

### 升级

已装 v2.8.x 的设备先手动安装一次 v3.0.0（之后可用网页一键升级）：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./kelin-remote_3.0.0-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./kelin-remote_3.0.0-1_arm64.deb   # 64 位系统（arm64）
```

> 装完后配网热点变为 `Kelin-XXXX`、默认密码 `kelin1234`、控制台地址变为 `http://kelin.local:8080/`。

---

## 可邻（Kelin）开关 无线开关发射台 v2.8.7

加强**网络守护**：NetworkManager 挂掉或卡住时，设备能自己恢复。

- **守护主动救 NM**：配网守护每 15 秒检查一次 `nmcli` 是否响应，连续 45 秒无响应（NM 卡死 / 被停掉没人拉起）时自动 `systemctl restart NetworkManager`（两次重启至少间隔 2 分钟）；
- **NM 退出即拉起**：新增 systemd drop-in，把 NetworkManager 的 `Restart=on-failure` 改为 `Restart=always`（覆盖以退出码 0 退出的情况，不主动重启当前 NM，不打断网络）；
- **守护自身看门狗**：`wanke-provision.service` 增加 `WatchdogSec=180`，主循环每 0.5 秒发心跳，假死超过 3 分钟由 systemd 杀掉重新拉起；
- **验证**：模拟测试全套通过，新增单元测试覆盖 NM 无响应 → 45 秒后自动重启、冷却防抖、恢复清零、再次挂掉可再重启；两台设备升级后核对 `WatchdogUSec=3min`、`Restart=always` 与 drop-in 文件。

### 升级

已装 v2.8.6 的设备直接网页「设置 → 关于 → 检查更新 → 升级」即可。手动安装：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.8.7-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.8.7-1_arm64.deb   # 64 位系统（arm64）
```

---

## 可邻（Kelin）开关 无线开关发射台 v2.8.6

修正 **WiFi 总开关被关闭后配网热点起不来** 的问题。

- **问题**：当 WiFi 总开关处于关闭状态（例如误执行过 `nmcli radio wifi off`，该状态会持久化、重启也不会恢复）时，无线网卡既连不上 WiFi 也发不出热点；配网守护进程一直重试开热点失败但不会去打开总开关，设备表现为「没网、也没热点」；
- **修复**：守护进程在启动时、检测到无网络时、以及每次开启热点前都会检查 `nmcli radio wifi`，发现为 `disabled` 就自动执行 `rfkill unblock wifi` + `nmcli radio wifi on` 再继续；运行中总开关被关也会自动打开并连回已存 WiFi；
- **验证**：模拟测试新增「总开关关闭的新设备」和「运行中总开关被关」两例全部通过；A+ 真机执行 `nmcli radio wifi on` 后热点 `Wanke-9349` 立即出现。

### 升级

已装 v2.8.5 的设备直接网页「设置 → 关于 → 检查更新 → 升级」即可。手动安装：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.8.6-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.8.6-1_arm64.deb   # 64 位系统（arm64）
```

---

## 可邻（Kelin）开关 无线开关发射台 v2.8.5

更名版本：界面、配网页、安装包描述与文档中的旧名称统一替换为 **可邻（Kelin）开关**。

- **界面**：侧边栏品牌字与 PWA 图标字改为「可」；页面标题、PWA 应用名、配网页标题与页眉同步更新；
- **文档**：README、使用文档、页面说明、更新日志与截图统一换成新名称；
- **功能**：与 v2.8.4 完全一致，无行为变化；包名、`wanke.local` 域名与系统用户名保持不变。

### 升级

已装 v2.8.4 的设备直接在网页「设置 → 检查更新 → 升级」即可（v2.8.3 起一键升级已恢复正常）。手动安装：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.8.5-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.8.5-1_arm64.deb   # 64 位系统（arm64）
```

---

## 可邻（Kelin）开关 无线开关发射台 v2.8.4

修正 **开机自动配网** 实测发现的热点名问题：A+ 开机后 USB 无线网卡要 40–60 秒才就绪，旧逻辑在网卡出现前就用主机名哈希当了热点名后缀（实测开成 `Wanke-B02E` 而不是 `Wanke-9349`）。

- **热点名始终按网卡 MAC 后 4 位**：改为真正开启热点前才读取网卡 MAC 生成热点名；网卡没就绪就每 8 秒重试、不抢开热点，网卡一出现立即用正确的 `Wanke-XXXX` 开热点；
- **启动不再空等**：去掉启动时的网卡等待，状态机更早开始检查网络并进入配网；
- 其余同 v2.8.3（含 v2.8.3 的一键升级参数修复、v2.8.2 的开机自动配网稳健性）；
- **A+ 实机开机验证**：模拟无自动连接 WiFi 全新设备重启，设备自动开启配网热点并监听 `192.168.4.1:80`，热点名 `Wanke-9349` 正确。

### 升级

已装 v2.8.3 的设备直接网页「设置 → 关于 → 检查更新 → 升级到 v2.8.4」即可（v2.8.3 已修好一键升级）；v2.8.1 / v2.8.2 设备需先手动装一次（见 v2.8.3 说明）。手动安装：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.8.4-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.8.4-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.8.4-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.8.4-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

## 可邻（Kelin）开关 无线开关发射台 v2.8.3

本版修正 v2.8.1 引入的 **网页一键升级失败** 问题（`wanke-update` 误用 apt 的 `-o Dpkg::Options::=` 参数导致 `dpkg: error: unknown option -o`），并包含 v2.8.2 的开机自动配网稳健性改进。

- **一键升级恢复**：升级助手改用 `dpkg -i --force-confdef --force-confold`，遇到改过的配置文件保留现场、不弹问询；
- **已装 v2.8.1 的设备注意**：本机旧的 `wanke-update` 仍是坏的，网页一键升级会提示失败，需要**手动安装一次** v2.8.3（下方命令），装完后后续网页升级恢复正常；
- **开机自动配网稳健性（v2.8.2）**：没有已存 WiFi 的全新设备，服务启动后几秒内自动开热点并一直等待配置；有已存 WiFi 但连不上时先等约 40 秒（NetworkManager 仍在连接时自动多等一会）；不再把 nmcli 暂时失败当成没有已存 WiFi；热点启动失败重试成功后清除过期错误提示。

### 升级

- v2.8.0 及更早：网页「设置 → 关于 → 检查更新 → 升级到 v2.8.3」即可（若设备手工改过 `/etc/wanke-provision.conf` 或 `/etc/NetworkManager/dnsmasq-shared.d/wanke-portal.conf`，可能因 conffile 冲突失败，失败就用手动方式）；
- **v2.8.1 / v2.8.2：请手动安装一次**：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

# 32 位系统（armhf）
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v2.8.3/wanke-remote_2.8.3-1_armhf.deb
sudo dpkg -i --force-confdef --force-confold ./wanke-remote_2.8.3-1_armhf.deb

# 64 位系统（arm64）
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v2.8.3/wanke-remote_2.8.3-1_arm64.deb
sudo dpkg -i --force-confdef --force-confold ./wanke-remote_2.8.3-1_arm64.deb
```

### 文件

- `wanke-remote_2.8.3-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.8.3-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

## 可邻（Kelin）开关 无线开关发射台 v2.8.2

修复并加固 **开机自动进入配网热点** 的链路，保证全新设备（或换新路由器后）开箱就能用手机配网：

- **没有已存 WiFi 的全新设备**：服务启动后几秒内自动开热点 `Wanke-XXXX` 并一直等待配置；有已存 WiFi 但连不上时，先尝试连接约 40 秒（NetworkManager 仍在连接时会自动多等一会）再开热点；
- **不再误判**：开机早期 `nmcli` 暂时不可用时不会把「查不到」当成「没有已存 WiFi」而抢开热点；
- **慢设备也能连上**：宽限期到期时若无线网卡仍在连接已存 WiFi，自动延长（每次 10 秒、最多 3 次）；
- **热点名后缀正确**：开机早期网卡还没出现时先等它就绪，再取 MAC 后 4 位生成热点名；
- **修复残留错误**：热点启动失败后重试成功会清除「热点启动失败，正在重试…」提示；
- 其余功能与 v2.8.1 相同。

### 升级

已装 v2.8.0 / v2.8.1 的设备直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.8.2」即可；也可命令行安装：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.8.2-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.8.2-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.8.2-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.8.2-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

## 可邻（Kelin）开关 无线开关发射台 v2.8.1

修复 v2.8.0 的**网页一键升级**在部分设备上失败的问题：如果设备上已有与安装包内容不同的同名配置文件（例如手工创建或改过的 `/etc/wanke-provision.conf`、`/etc/NetworkManager/dnsmasq-shared.d/wanke-portal.conf`），dpkg 会停在配置文件问询上，无人值守升级读不到输入而失败（`end of file on stdin at conffile prompt`）并回退。

- 升级助手 `wanke-update` 现在以非交互模式运行 `dpkg -i --force-confdef --force-confold`，保留设备上现有的配置文件，不再询问；
- 除上述修复外，功能与 v2.8.0 完全一致（WiFi 热点配网、设置页「网络」卡片等）。

### 升级

已装 v2.8.0 的设备直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.8.1」即可；如果 v2.8.0 网页升级失败，网页仍停在 v2.7.x 也可以再次点一键升级到 v2.8.1。也可命令行安装：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.8.1-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.8.1-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.8.1-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.8.1-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

## 可邻（Kelin）开关 无线开关发射台 v2.8.0

本版新增 **WiFi 热点配网**：树莓派没有网络可用（或连不上已保存的 WiFi）时，会自动开一个配网热点，用手机就能配置家里的 WiFi，不再需要网线或提前改 SD 卡里的配置。

- **自动 / 手动进入配网**：没有已存 WiFi 时开机约 1 分钟内自动开热点；有已存 WiFi 但连不上时会先等 40 秒再开；已有设备换路由器 / 改密码，在网页「设置 → 网络」点「切换 WiFi」即可开启（10 分钟内没人配置会自动切回原 WiFi，不会把自己锁在外面）。
- **手机连热点即配网**：热点名 `Wanke-XXXX`（XXXX 为无线网卡 MAC 后 4 位），默认密码 `wanke1234`；手机连上后一般会自动弹出配网页，没有弹出就用浏览器打开 `http://192.168.4.1`。页面会列出附近 WiFi，选家里的 2.4GHz WiFi、输密码、点「连接」即可。
- **失败自动回退**：密码错误、找不到 WiFi、没拿到 IP、超时等原因都会在配网页上提示，热点会在几秒后自动恢复，可当场重试；成功后设备切到新 WiFi 并关闭热点，以后自动连接新配置的网络。
- **支持范围**：树莓派 4 与树莓派 1 Model A+（armhf 包内置的 RTL8188EU AP 模式驱动补丁）均已实机验证；仅支持 2.4GHz WiFi（5GHz 网络在列表中会标为不支持）。
- **设置页「网络」卡片**：显示当前 WiFi、本机地址、信号强度与配网热点名，并提供「切换 WiFi」按钮和操作步骤。

### 升级

已装 v2.7.2 及以上版本的设备可直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.8.0」完成，无需命令行（升级后配网服务随包自动启用）。更早版本请手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.8.0-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.8.0-1_arm64.deb   # 64 位系统（arm64）
```

> 配网依赖系统的 NetworkManager 与 dnsmasq（Raspberry Pi OS Bookworm 默认已带）；如果 `journalctl -u wanke-provision` 提示缺少组件，执行 `sudo apt install network-manager dnsmasq-base` 后 `sudo systemctl restart wanke-provision`。

### 文件

- `wanke-remote_2.8.0-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.8.0-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.9

本版修正 A+ 无线驱动补丁的「内核版本锁定」：在 dpkg 安装/升级期间无法直接调用 `apt-mark hold`，之前延迟执行的命令又因转义问题没有真正生效；现改为生成独立小脚本，在 dpkg 退出后由 systemd 定时单元执行锁定，并在完成后记录。其余不变：树莓派 1 Model A+ 的 RTL8188EU 无线网卡 AP 模式补丁内核模块随 32 位安装包携带，安装或升级时自动检测内核并装入（重启后生效，免手工编译）；Pi 4（arm64 包）不受影响。建议直接使用本版，v2.7.6 – v2.7.8 请跳过。

### 升级

已装 v2.7.2 – v2.7.8 的设备可直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.7.9」完成，无需命令行。更早版本请手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.9-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.9-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.7.9-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.9-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.8

本版修正 A+ 无线驱动补丁安装中的一处问题：在 dpkg 安装/升级过程中锁定内核包会因 dpkg 锁被占用而失败，导致内核版本没有被 hold；现改为 dpkg 退出后数秒自动补做锁定。其余与 v2.7.6 / v2.7.7 相同：树莓派 1 Model A+ 的 RTL8188EU 无线网卡 AP 模式补丁内核模块随 32 位安装包携带，安装或升级时自动检测内核并装入，重启后生效，无需手工编译；Pi 4（arm64 包）不受影响。建议直接使用本版，v2.7.6 / v2.7.7 请跳过。

### 升级

已装 v2.7.2 – v2.7.7 的设备可直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.7.8」完成，无需命令行。更早版本请手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.8-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.8-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.7.8-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.8-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.7

本版与 v2.7.6 功能相同（树莓派 1 Model A+ 的 RTL8188EU 无线网卡 AP 模式内核驱动补丁随 32 位安装包携带，安装/升级时自动检测内核并装入、锁定内核版本，免去手工编译，重启后生效；其它设备不受影响），修正补丁模块的判定方式：按解压后的模块内容比对，内容相同但压缩参数不同时不再重复覆盖或误备份。建议直接使用本版，可跳过 v2.7.6。

### 升级

已装 v2.7.2 – v2.7.6 的设备可直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.7.7」完成，无需命令行。更早版本请手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.7-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.7-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.7.7-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.7-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.6

本版为树莓派 1 Model A+（RTL8188EU 无线网卡）随安装包携带「无线网卡 AP（热点）模式」内核驱动补丁：32 位安装包内置打好补丁的 rtl8xxxu 模块（对应内核 `6.12.119+rpt-rpi-v6`），安装或升级时自动检测内核并装入、同时锁定内核版本防止升级后失效，免去手工编译，重启后生效。其它设备（Pi 4 / arm64、其它内核）不受影响，可不升级；热点配网页面尚未提供，本版为后续配网做前置准备。

### 升级

已装 v2.7.2 – v2.7.5 的设备可直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.7.6」完成，无需命令行。更早版本请手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.6-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.6-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.7.6-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.6-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.5

本版加强网页一键升级的失败兜底：没有可用的回退包或磁盘空间不足时不再进入安装；安装后若新版本服务起不来会自动回退到上一版本；失败或回退后可直接在页面再点「升级」重试。升级流程由设备上当前运行的版本执行，这些兜底从升级到 v2.7.5 之后的下一次升级起生效。

### 升级

已装 v2.7.2 – v2.7.4 的设备可直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.7.5」完成，无需命令行。更早版本请手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.5-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.5-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.7.5-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.5-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.4

本版仅在「关于」卡修正一处显示：重新打开设置页时，不再把过期的「已升级到 vX」结果当成当前状态；其余功能与 v2.7.3 相同。

### 升级

已装 v2.7.2 / v2.7.3 的设备可直接在网页「设置 → 关于 → 检查更新 → 升级到 v2.7.4」完成，无需命令行。更早版本请手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.4-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.4-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.7.4-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.4-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.3

本版功能与 v2.7.2 相同，用于验证网页端一键升级全流程。

### 安装 / 升级

- 已装 v2.7.2 的设备：打开网页「设置 → 关于 → 检查更新」，点「升级到 v2.7.3」即可（无需命令行）；
- v2.7.1 及以前版本（下载逻辑有缺陷）：请手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.3-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.3-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.7.3-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.3-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.2

本版修复 v2.7.0 一键升级在部分网络下下载失败的问题：改为经 GitHub API 资产地址下载、优先用 Release `digest` 做 SHA256 校验，并增加重试。

### 安装 / 升级

- 已装 v2.7.0 / v2.7.1 的设备：本次请手动安装一次（旧版下载逻辑在 GitHub 直连不稳定时会失败），装好后后续升级可在网页点按钮完成；
- v2.6.1 及以前版本同样手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.2-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.2-1_arm64.deb   # 64 位系统（arm64）
```

### 本版要点

- **下载改走 API 资产地址**：`api.github.com/repos/<repo>/releases/assets/<id>`（`Accept: application/octet-stream`）→ release-assets，原 `github.com/.../download` 地址作为后备；
- **校验用 Release 的 `digest`**：不再依赖单独下载 `SHA256SUMS`，缺失时才回退读取；
- **下载重试 3 次**：校验大小与 SHA256，不符即丢弃并报错；备份当前版本失败不阻塞升级；
- **状态修正**：开始升级时清除上次结果文件，避免误判；
- **耗时提示**：升级约 10–20 秒（实测约 18 秒）。

### 文件

- `wanke-remote_2.7.2-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.2-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.1

本版仅修正升级耗时提示（实测约 10–20 秒），功能与 v2.7.0 相同。

### 安装 / 升级

- 已装 v2.7.0 的设备：打开网页「设置 → 关于 → 检查更新」，点「升级到 v2.7.1」即可，无需命令行；
- 更早版本（v2.6.1 及以前）尚无升级助手，需手动安装一次：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.1-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.1-1_arm64.deb   # 64 位系统（arm64）
```

### 文件

- `wanke-remote_2.7.1-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.1-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

---

## 可邻（Kelin）开关 无线开关发射台 v2.7.0

本版在设置页新增「检查更新 / 一键升级」：查询 GitHub 最新 Release，点按钮即可完成下载、校验与安装，无需在树莓派上执行命令。

### 安装 / 升级

先在树莓派上确认系统架构，再安装对应的包：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.7.0-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.7.0-1_arm64.deb   # 64 位系统（arm64）
```

已安装 v2.6.1 及更早版本的设备，本次需手动安装一次 v2.7.0（该版本起带上升级助手）；之后再升级可直接在网页设置页点「检查更新 → 升级」。已有开关库、配置、访问令牌与日志/性能功能均保留。

### 本版要点

- **检查更新**：设置页「关于」卡新增「检查更新」按钮，查询 GitHub 最新 Release 并与当前版本比较；有新版时显示版本号、更新说明和「升级到 vX.Y.Z」按钮；
- **一键升级**：点击升级后，服务自动下载对应架构（armhf / arm64）的安装包，按 `SHA256SUMS` 校验 SHA256，备份当前版本，再通过仅放行固定路径的升级助手安装；页面显示下载 / 校验 / 安装进度，完成后自动刷新；下载失败、校验失败或安装失败不会破坏现有版本，安装失败会回退到上一版本；
- **升级期间保护**：升级进行中会临时拒绝发射请求（返回 409），正在发射时也无法开始升级；
- **仅局域网**：新增 `/api/update/check`、`/api/update`、`/api/update/status` 仅允许家庭局域网 / 本机访问；设备只主动出站访问 GitHub，不需要公网映射或端口转发；
- **兼容性**：开关库、配置文件、访问令牌、快捷触发、运行日志与性能监控均不变。

### 注意事项

- 升级时服务会短暂重启（约 10–20 秒），期间网页会提示等待并自动恢复；请避开正在发射时点击。
- 设备需要能访问 GitHub；若网络无法访问，检查更新会显示失败原因，不影响正常开关使用。
- 只接受本项目的 Release 安装包（固定包名 + SHA256 校验 + sudoers 仅放行单个助手脚本）。

### 文件

- `wanke-remote_2.7.0-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.7.0-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.6.1

本版在设置页新增「运行日志」，用于排查灯不亮、触发失败或配置异常；默认折叠，需要时展开查看。

### 安装 / 升级

先在树莓派上确认系统架构，再安装对应的包：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.6.1-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.6.1-1_arm64.deb   # 64 位系统（arm64）
```

已安装旧版的设备直接安装新包即可升级，已有开关库、配置与访问令牌保留。装好后在同一 WiFi 下打开 `http://wanke.local:8080/`。

### 本版要点

- **设置页新增「运行日志」折叠卡**（位于「最近发射」之后）：默认收起，标题行只显示「最近 N 条 · 失败 N · 更新时间」，不占用页面、不轮询；展开后每 2 秒增量刷新，收起或离开设置页即停；
- **每个命令一条记录**：发射（网页、快捷指令、命令行，含失败与拒绝）和配置变更（新增 / 删除 / 导入）；包含来源、目标面板·按键、结果、耗时、退出码 / HTTP 状态与错误分类；
- **排查现场**：记录命令执行后的温度、内存可用、频率、欠压/降频标记、WiFi 信号；失败时保留 `sendiq` 输出末尾 300 字，点开日志行查看；
- **筛选与导出**：全部 / 发射 / 失败·拒绝 / 配置四种筛选，支持刷新、复制最近 50 条与清空；
- **只存内存、自动淘汰**：环形队列最多 200 条（约 100–160 KB），满了自动覆盖最旧记录，重启清零，不写磁盘；不记录访问令牌、拨码、码字与完整 IQ；
- **新增接口**：`GET /api/logs`（`?brief=1` 摘要、`?since=<id>` 增量）、`POST /api/logs/clear`，仅允许家庭局域网与本机访问；
- **兼容性**：发射、开关库、快捷触发、命令行、`wanke.local` 与性能监控均不变；升级保留配置。

### 注意事项

- 日志只保存在运行内存中，重启服务或树莓派后清空；需要留存时请在排查后点「复制最近 50 条」保存。
- 日志与接口仍只在家庭局域网内可访问，请勿把端口映射到公网。

### 文件

- `wanke-remote_2.6.1-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.6.1-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.6.0

本版新增「性能监控」页面，便于查看树莓派运行状态并对比 Pi 4 与 1 A+ 的性能差异。

### 安装 / 升级

先在树莓派上确认系统架构，再安装对应的包：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.6.0-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.6.0-1_arm64.deb   # 64 位系统（arm64）
```

已安装旧版的设备直接安装新包即可升级，已有开关库、配置与访问令牌保留。装好后在同一 WiFi 下打开 `http://wanke.local:8080/`。

### 本版要点

- **新增「性能监控」页**（侧边栏入口 / `#perf`）：每 2 秒刷新，只读 `/proc` 与 `/sys`，不增加额外依赖；
  - 顶部指标卡：CPU 使用率、SoC 温度、内存使用率、平均负载；
  - 近 60 秒 CPU / 温度趋势曲线、内存构成（已用 / 缓存 / 空闲 / Swap）；
  - 温度与频率：温度传感器、当前频率与上限、调速器、降频/欠压标记（有风扇时显示转速）；
  - 发射耗时：最近一次、近 10 次范围与平均（完成一次发射后开始记录）；
  - 设备信息：型号、系统、内核、存储占用量、当前 IP / 网卡 / WiFi 信号；
  - 「复制摘要」一键复制当前关键指标，方便在两台设备间对照。
- **新增只读接口 `/api/perf`**：返回上述性能数据（型号/架构、CPU/负载、温度/降频、内存、频率、存储、网络、最近发射耗时样本）；
- **服务权限补充**：systemd 单元增加 `SupplementaryGroups=video`，使服务用户可读取降频/欠压标记（`vcgencmd`），`/sys/.../get_throttled` 可读时优先走 sysfs；
- **兼容性**：开关控制、快捷触发、命令行、`wanke.local` 与开关库均不变；升级保留配置。

### 注意事项

- 性能监控页面会每 2 秒请求一次 `/api/perf`，仅在页面打开且处于前台时轮询；树莓派 1 A+ 单核请求耗时约 0.1 秒，属正常现象。
- 降频标记需要 `vcgencmd`（随 Raspberry Pi OS 提供）与 video 组权限；缺失时该卡片显示「—」，不影响其他指标。
- 网页仍是无登录的局域网控制台，请只在可信的家庭网络中开放端口，不要映射到公网；带令牌的快捷触发链接也请勿公开分享。

### 文件

- `wanke-remote_2.6.0-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.6.0-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.5.0

本版新增固定访问域名 `wanke.local`，不再需要记树莓派的 IP。

### 安装 / 升级

先在树莓派上确认系统架构，再安装对应的包：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.5.0-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.5.0-1_arm64.deb   # 64 位系统（arm64）
```

已安装旧版的设备直接安装新包即可升级，已有开关库、配置与访问令牌保留。装好后在同一 WiFi 下打开 `http://wanke.local:8080/`。

### 本版要点

- **固定域名**：安装包通过 mDNS 把设备发布为 `wanke.local`，浏览器访问 `http://wanke.local:8080/` 即可；路由器重新分配 IP 后地址也不变；快捷触发链接和手机快捷方式会自动用这个域名；
- **兼容 IP 访问**：个别网络不支持 `.local`（AP 隔离、屏蔽组播）时，仍可用 `http://<树莓派IP>:8080/`；接口、命令行、开关库均不变；
- **卸载还原**：仅移除软件包时还原 avahi 原配置（purge）。

### 注意事项

- 网页仍是无登录的局域网控制台，请只在可信的家庭网络中开放端口，不要映射到公网；带令牌的快捷触发链接也请勿公开分享。
- 天线接 **GPIO4（物理引脚 7）**，可用约 8.6cm 导线。
- 首次安装会自动安装 `avahi-daemon` 依赖；若系统已禁用组播/开启了 AP 隔离，`.local` 域名可能无法解析，请使用 IP 地址访问。

### 文件

- `wanke-remote_2.5.0-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.5.0-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.4.2

本版放宽了双键面板第 2 个按键的试发限制：灯码为 0000 时只提示、不阻止发射。

### 安装 / 升级

先在树莓派上确认系统架构，再安装对应的包：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.4.2-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.4.2-1_arm64.deb   # 64 位系统（arm64）
```

已安装旧版的设备直接安装新包即可升级，已有开关库、配置与访问令牌保留。装好后在浏览器打开 `http://<树莓派IP>:8080/`。

### 本版要点

- 在「添加开关」里选择双键、且第 2 个按键的灯码为 0000 时，页面只显示黄色提示，按键不再置灰，仍可正常试发与保存；
- 此前版本会将该按键显示为「请先补全按键配置」并禁止发射；但 0000 本身是有效灯码（如洗手台灯），也是单键面板第 2 段的默认占位值，不能单凭它判定未配置；
- 其余功能、接口、命令行、PWA 与开关库均不变。

### 注意事项

- 网页仍是无登录的局域网控制台，请只在可信的家庭网络中开放端口，不要映射到公网；带令牌的快捷触发链接也请勿公开分享。
- 天线接 **GPIO4（物理引脚 7）**，可用约 8.6cm 导线。
- 部分尚未验证的配置与扩展功能暂未支持，页面会给出提示，请保持默认设置。

### 文件

- `wanke-remote_2.4.2-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.4.2-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.4.1

本版为体验优化：点按按键后的等待时间由约 6 秒缩短到约 3 秒，发射内容与原来完全一致。

### 安装 / 升级

先在树莓派上确认系统架构，再安装对应的包：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.4.1-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.4.1-1_arm64.deb   # 64 位系统（arm64）
```

已安装旧版的设备直接安装新包即可升级，已有开关库、配置与访问令牌保留。装好后在浏览器打开 `http://<树莓派IP>:8080/`。

### 本版要点

- 波形模板末尾原来带有约 3.1 秒静音（来自最初录制的完整窗口），每次发射都要等它播完才返回；本版只保留最后一帧后约 0.1 秒余量，3 帧信号、前缀与帧间隔没有任何变化；
- 单次发射（点按到完成）由约 6 秒缩短到约 3 秒，网页按钮「发送中…」的等待时间同步缩短；
- 快捷触发接口、命令行 `wanke-trigger`、PWA 与开关库均不变。

### 注意事项

- 网页仍是无登录的局域网控制台，请只在可信的家庭网络中开放端口，不要映射到公网；带令牌的快捷触发链接也请勿公开分享。
- 天线接 **GPIO4（物理引脚 7）**，可用约 8.6cm 导线。
- 部分尚未验证的配置与扩展功能暂未支持，页面会给出提示，请保持默认设置。

### 文件

- `wanke-remote_2.4.1-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.4.1-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.4.0

本版新增「快捷触发」、命令行工具 `wanke-trigger` 与可安装的 PWA：在原有网页控制台基础上，手机快捷指令、自动化与终端都能一键触发已保存的开关。

### 安装 / 升级

先在树莓派上确认系统架构，再安装对应的包：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.4.0-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.4.0-1_arm64.deb   # 64 位系统（arm64）
```

两条 `apt install` 按实际架构执行其中一条即可。已安装旧版的设备直接安装新包即可升级，已有开关库、配置与访问令牌保留。装好后在浏览器打开 `http://<树莓派IP>:8080/`。

### 本版要点

- **快捷触发**：网页「设置 → 快捷触发」选面板与按键，即可生成带访问令牌的链接并复制；链接形如 `http://<树莓派IP>:8080/api/trigger?token=<令牌>&panel=<面板>&key=<按键>`，可填进苹果「快捷指令」的「获取 URL 内容」、安卓 HTTP 工具或自动化。调用一次触发一次（翻转逻辑）。
- **命令行 `wanke-trigger`**：随包安装，`wanke-trigger list` 列出面板，`wanke-trigger 厨房 1` 触发一次，`wanke-trigger url 厨房 1` 打印快捷链接；也支持 `--url` / `--token` 从同一局域网其它电脑调用。
- **添加到主屏幕（PWA）**：手机浏览器打开后选「添加到主屏幕」，桌面出现「可邻（Kelin）开关」图标（iPhone Safari 可直接以独立窗口运行；安卓浏览器在局域网 `http://` 下可能只生成桌面快捷方式）；页面始终网络优先、接口不缓存，升级后刷新即看到新版。
- **访问令牌**：首次安装自动随机生成到 `/etc/wanke-remote.token`（`sudo cat /etc/wanke-remote.token` 可查看），升级保留；快捷触发只允许家庭局域网与本机访问。
- **双架构安装包**：继续同时提供 32 位（`armhf`）与 64 位（`arm64`）两个安装包，用 `dpkg --print-architecture` 的输出选择对应包。

### 注意事项

- 网页仍是无登录的局域网控制台，请只在可信的家庭网络中开放端口，不要映射到公网；带令牌的快捷触发链接也请勿公开分享。
- 天线接 **GPIO4（物理引脚 7）**，可用约 8.6cm 导线。
- 部分尚未验证的配置与扩展功能暂未支持，页面会给出提示，请保持默认设置。

### 文件

- `wanke-remote_2.4.0-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.4.0-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.3.0

本版新增 64 位（`arm64`）安装包，32 位与 64 位 Raspberry Pi OS 都能直接安装；同时更正了此前文档中“64 位系统可直接安装 32 位包”的错误说明。

### 安装

先在树莓派上确认系统架构，再安装对应的包：

```bash
dpkg --print-architecture   # 输出 armhf（32 位系统）或 arm64（64 位系统）

sudo apt update
sudo apt install ./wanke-remote_2.3.0-1_armhf.deb   # 32 位系统（armhf）
sudo apt install ./wanke-remote_2.3.0-1_arm64.deb   # 64 位系统（arm64）
```

两条 `apt install` 按实际架构执行其中一条即可。已安装旧版的设备直接安装新包即可升级，已有开关库与配置保留。装好后在浏览器打开 `http://<树莓派IP>:8080/`。

### 本版要点

- **双架构安装包**：Releases 同时提供 `armhf`（32 位系统）与 `arm64`（64 位系统）两个安装包，内置发射程序按对应架构打包；64 位 Raspberry Pi OS 不再需要重装 32 位系统。
- **选包规则明确**：在树莓派上用 `dpkg --print-architecture` 查看架构，输出 `armhf` 就装 `_armhf.deb`，输出 `arm64` 就装 `_arm64.deb`。
- **文档更正**：修正此前“64 位 Raspberry Pi OS 默认兼容 armhf，可正常安装”的错误说明——64 位系统无法直接安装 `armhf` 包，请使用 `arm64` 包；相关说明已在 README、使用说明与本页同步更新。
- **页面内接入指南同步**：安装示例同时列出两种架构的包名与命令。
- **升级兼容**：现有开关库、配置与操作流程不变。

### 注意事项

- 网页仍是无登录的局域网控制台，请只在可信的家庭网络中开放端口。
- 天线接 **GPIO4（物理引脚 7）**，可用约 8.6cm 导线。
- 部分尚未验证的配置与一键全关等扩展功能暂未支持，页面会给出提示，请保持默认设置。

### 文件

- `wanke-remote_2.3.0-1_armhf.deb` — 安装包（32 位系统 / armhf）
- `wanke-remote_2.3.0-1_arm64.deb` — 安装包（64 位系统 / arm64）
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.2.0

界面与接口进一步收敛：配置和试发流程不变，但页面与接口不再展示或返回内部编码、射频参数、模板等实现信息。

### 安装

```bash
sudo apt update
sudo apt install ./wanke-remote_2.2.0-1_armhf.deb
```

已安装旧版的设备直接安装新包即可升级，已有开关库与配置保留。装好后在浏览器打开 `http://<树莓派IP>:8080/`。

### 本版要点

- **界面更干净**：移除试发区的发射码预览与编码标签；设置页只显示服务版本与监听端口，不再显示其它运行参数；接入指南同步精简。
- **试发确认更直接**：「添加开关」第 2 步只保留按键标题与「🚀 发射」按钮；配置不完整的按键会置灰并提示「请先补全按键配置」。
- **接口收敛**：页面调用的接口只返回操作所需字段；发射时由服务端按拨码配置完成内部编码，不再接受客户端直接提交的编码数据。
- **配置备份**：设置页导出的 `wanke-switches.json` 不再包含内部编码；导入旧备份时按拨码重新生成，仍可正常使用。
- **升级后即时生效**：首页不再被浏览器长期缓存，升级后刷新即可看到新版界面。
- **升级兼容**：现有 10 组样例与自有开关库、已保存的开关名称和按键名保持不变，不需要重新配置。

### 注意事项

- 隐藏的是界面与接口中的内部实现信息；网页仍是无登录的局域网控制台，请只在可信的家庭网络中开放端口。
- 天线接 **GPIO4（物理引脚 7）**，可用约 8.6cm 导线。
- 部分尚未验证的配置与一键全关等扩展功能暂未支持，页面会给出提示，请保持默认设置。

### 文件

- `wanke-remote_2.2.0-1_armhf.deb` — 安装包
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。

---

## 可邻（Kelin）开关 无线开关发射台 v2.1.0

首个公开的 Debian 安装包版本：一块树莓派 + 一根 868MHz 天线，装完即用。

### 安装

```bash
sudo apt update
sudo apt install ./wanke-remote_2.1.0-1_armhf.deb
```

装好后在浏览器打开 `http://<树莓派IP>:8080/`。

### 本版要点

- **一个包搞定**：发射程序已内置在包里，**无需另行安装 rpitx**，也不需要 RTL-SDR 或先录制遥控信号。
- **任意用户名可用**：程序在 `/opt/wanke-remote`，开关库在 `/var/lib/wanke-remote/switches.json`，专用系统用户 `wanke` 运行服务，不依赖 `pi` 用户或 `/home/pi` 目录。
- **兼容面广**：内置 Python 3.7 / 3.8 / 3.9 / 3.10 / 3.11 / 3.12 / 3.13 / 3.14 / 3.15 运行组件；支持 Raspberry Pi OS（buster / bullseye / bookworm / trixie，32 位系统）。
- **依赖自动安装**：`apt` 会自动装好 `python3-flask`、`python3-numpy`。
- **升级方便**：直接安装新版 `.deb` 覆盖即可，已有开关库不会被覆盖。
- **服务托管**：开机自启服务 `wanke-remote.service`，监听 8080 端口。

### 注意事项

- 天线接 **GPIO4（物理引脚 7）**，可用约 8.6cm 导线。
- 部分尚未验证的配置与一键全关等扩展功能暂未支持，页面会给出提示，请保持默认设置。
- 首次安装自带 10 组样例开关库（含「洗手台灯」），可在网页中修改或删除。
- 安装包为 `armhf`（32 位 ARM）；Pi 5 未验证，推荐 Pi 3 / Pi 4。

### 文件

- `wanke-remote_2.1.0-1_armhf.deb` — 安装包
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。
