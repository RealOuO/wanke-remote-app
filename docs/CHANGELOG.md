# 更新日志

## v3.1.4 (2027-01-02) · 断网自愈：链路探测 + 恢复阶梯 + 驱动重载

- **链路活性探测**：`_network_ok()` 在 WiFi `connected` 时调用 `_wifi_link_alive()`，从 `/proc/net/route` 取默认网关并 `ping -n -c 1 -W 2 -I wlan0 <gw>`；连续 2 次失败才判断网（缓存 10 秒），无路由/无 ping 不误报。
- **断网恢复阶梯（`_recover_step_locked`）**：宽限期（可被 `connecting` 最多延 6 次）过后每拍一步：① `nmcli -w 20 connection up <prev_conn>` → ② `nmcli radio wifi off/on` → ③ `_reload_wifi_driver()`（`modprobe -r <驱动>`、`modprobe <驱动>`，`modprobe -r` 因模块未加载返回非零时按 `/proc/modules` 判断）后等 20 秒 → ④ 仍无网才 `_enter_ap_locked()` 开热点。
- **网卡消失兜底（`_heal_wlan_missing_locked`）**：修复旧版 `_wifi_ready()` 为假时无限重计 `grace_until` 的干等；开机 2 分钟内不动驱动（`/proc/uptime`），之后每 45 秒重载驱动、90 秒仍无网卡重启 NM（冷却 120 秒）。
- **热点失败自愈（`_heal_ap_fail_locked`）**：连续 3 次启动失败重载驱动、6 次重启 NM；新增 `REBOOT_AFTER` 配置（默认 0=关）到期 `systemctl reboot`。
- **AP 状态自动退出**：若当前连接已是 `kelin-wifi` 且 `_network_ok()` 通过，直接 `_set_normal_locked()` 停门户，不再重开热点把已恢复网络踢掉。
- **省电**：`_connect_worker_inner` 新建 `kelin-wifi` 时加 `802-11-wireless.powersave=2`（两台设备现有连接也已 `nmcli connection modify` 生效）。
- **文档**：`public/docs/provisioning.md` 同步流程/状态机/配置项/日志速查；`kelin-provision.conf` 增加 `REBOOT_AFTER` 注释。
- **验证**：本地 fake nmcli 测试 13 项全过（正常/掉线宽限/重连成功/重连失败→射频→重载→热点/网卡消失重载/热点连续失败 3 次重载/链路探测 2 次失败/AP 连回原 WiFi 退出）；A+ 真机实测：`modprobe -r rtl8xxxu` 模拟网卡消失，守护 17 秒后检测到并重载驱动，3 秒后自动连回 `kelin-wifi`；期间还实测了热点模式下已连回 `kelin-wifi` 时的自动退出路径。
- **环境**：A+ 的 journald 改为 `Storage=persistent`（`/etc/systemd/journald.conf` + `journald.conf.d/99-kelin-persistent.conf`），`journalctl --flush` 后日志写入 `/var/log/journal`，重启后保留；并限制体积上限 `SystemMaxUse=200M`、`SystemKeepFree=1G`、`RuntimeMaxUse=64M`、`MaxRetentionSec=30day`（Pi 4 同步设置），超出自动轮转清理，不会占满存储卡。

## v3.1.3 (2027-01-02) · 一键升级回退备份三级兜底

- **修复旧版本无法一键升级**：`_update_run()` 原先要求必须从公开仓库下载到当前版本 deb 才继续，旧 Release 附件被撤下后会报「公开仓库找不到当前版本 vX 的 <arch> 安装包，无法备份，已中止升级」。现改为：远端当前版本包 → 本机现成的同版本 deb（升级缓存目录 / `/tmp` / apt 缓存，新增 `_find_local_deb()` 用 `dpkg-deb -f` 校验包名、版本与架构）→ 都没有时带「无回退备份」标记继续升级（运行日志与安装阶段提示写明原因）；远端下载或校验失败同样走本地兜底。
- **清理旧升级文件时保留待用的本机当前版本 deb**；升级成功/回退结果回传逻辑不变。
- **文档**：README / 公开 README / guide 更新一键升级备份说明；刷新 `packaging/pyc/py37`（server.py 改动）。
- **验证**：单元测试覆盖远端成功 / 远端缺失+本机 deb / 两边都没有 / 远端报错+本机 deb 四条路径；A+（3.1.1）先手动升至 3.1.2。

## v3.1.2 (2027-01-02) · 发布包改为单条虚拟示例开关库

- **发布包示例开关库**：新增 `packaging/switches.sample.json`（1 条虚拟示例：示例开关 / 示例按键，拨码 `101010101010101010000000`），`packaging/build.sh` 改用该文件写入 `/opt/kelin-remote/switches.default.json`；`txapp/switches.json` 的家庭测试库仅留在源码仓库，不再进入安装包。`postinst` 首次安装写入逻辑不变（已有 `switches.json` 不覆盖）。
- **前端默认地址**：`txapp/index.html` 的硬编码 13 位地址改为虚拟值 `1010101010101`；`openAdd()` 在已有开关库时优先沿用第一个已保存面板的地址前缀。
- **文档**：私有 README / packaging README 与公开 README / guide / pages 同步示例开关库与地址核对说明；当前版本安装示例更新到 3.1.2。
- **验证**：暂存构建核对 `switches.default.json` 仅 1 条示例且安装包内不含家庭拨码；Playwright 验证空库默认虚拟地址、有已保存面板时沿用其地址；Pi 4 真机核对；公开仓库旧版本安装包撤下。

## v3.1.1 (2027-01-01) · 控制台交互修复

- **N1 / N2 拨码固定单行**：`.n-grid` 改为 `repeat(auto-fit, minmax(min(222px,100%),1fr))`，`.n-grid .bits` 设 `flex-wrap:nowrap`；中等宽度（约 901–1250px）下不再把 4 个拨码折成两行，窄容器下两张卡自动单列上下排。
- **键盘拨码焦点保持**：`flipBit(i)` 记录触发拨码所在的 `.bits` 容器与索引，重渲染 `renderDial()` 后把焦点还回同一位，支持键盘连续拨码。
- **保存 / 删除防重复提交**：新增 `saving` 标志，`savePanel()` 与 `removeCurrent()` 入口拦截重入；请求期间禁用按钮（`.ghost:disabled` 置灰），`finally` 恢复。
- **单键 / 双键切换保留内容**：新增 `n2Stash`，切到单键时记住 N2 四位并清零显示，切回双键且当前为 0000 时恢复；`buildSaveLabels(keep)` 保留已填按键名并回填，`openAdd()` / `loadDial()` 重置 stash；`setType()` 同类型直接返回。
- **验证**：Pi 4 真机无头浏览器回归全页面 / 子页、拨码布局多宽度、键盘拨码、重复提交、切换保留，控制台无报错；A+ 与 Pi 4 升级后核对版本与服务状态。

## v3.1.0 (2027-01-01) · 控制台界面改版（按键墙 / 添加页双栏 / 设置四分组）

- **首页按键墙**：单键面板合并为整块可点卡片，名称与按键名重复只显示一次，10 组面板桌面 3 行放下、手机 2 列；双键面板紧凑卡内两个键；单键 / 双键卡片等高（桌面 118px），名称、类型徽标与双键头部对齐，均带「单键 / 双键」徽标；保留按键右上角圆形灯晕并避开编辑按钮；发射状态用卡片变色与底部 Toast 反馈。
- **添加开关**：桌面左右双栏（左拨码、右试发与保存），手机单列；N2 在单键模式下保持可读并提示「单键模式不生效」；试发按钮改为次要样式（深底 + 琥珀描边），主操作只留保存；删除增加二次确认。
- **设置四分组**：设备 / 联动 / 记录 / 关于；快捷触发链接内嵌复制按钮，手机端允许换行完整展示；记录子标签离开时停止日志轮询；日志筛选与展开样式整理。
- **性能监控**：趋势图样本少于 3 个时显示「采样中 n/30」，满 3 点后才画折线；小趋势线同样处理；进入页面重置时立即显示 0/30。
- **手机端触控**：菜单键 / 抽屉关闭键 44×44，筛选、子标签、切换与地址拨码等最小高度 44px；卡片编辑按钮视觉不变，透明伪元素将命中区扩大到约 48px。
- **视觉**：琥珀色为唯一主操作色，红色仅用于删除；提高次要文字对比度与统一字号；侧栏移除「免 SDR 直发」卡片。
- **已知现象**：A+ 等 USB 无线网卡设备空闲时可能每约 5 分钟有约 2 秒 WiFi 断连自动恢复，不影响功能，待排查（可通过关闭 `802-11-wireless.powersave` 验证）。
- **验证**：Pi 4 真机无头浏览器跑通桌面 1440 与手机 390 全页面/子页、发射状态、失败分支、日志筛选展开与增量轮询停止、导出下载、抽屉与前进后退；A+ 与 Pi 4 升级后核对版本、服务与网络状态。

## v3.0.2 (2026-12-31) · 收紧「判定超时 → 切热点」窗口

- **`_pick_autoconnect_wifi()` 按需调用**：超时分支仅在 `prev_conn` 为空时才查询（正常路径在宽限开始时已记录），少一次 nmcli。
- **`_network_ok()` 复查后移**：移到所有查询之后、紧贴 `_enter_ap_locked()` 动作前。
- **`_enter_ap_locked(ensure_radio=False)`**：超时路径与「无已存 WiFi」路径传 `ensure_radio=False`（本拍开头已调 `_ensure_radio_on()`），其余调用点保持默认 True。
- 效果：决策到动作之间的多余 nmcli 调用从 2 次降为 0，窗口从约 1–2 秒缩至单次 nmcli 调用本身（~0.5–1 秒）。

## v3.0.1 (2026-12-31) · 修复开机慢时过早切配网热点

- **网卡就绪才开始宽限**：`kelin-provision` 的 40 秒等待改为从 `wlan0` 被 NetworkManager 识别后就绪才开始计时（网卡未出现 / unavailable 时不消耗宽限）。
- **连接中延长**：已存 WiFi 处于 connecting（含关联后等待 DHCP）时，宽限延长从最多 3 次提高到 6 次（每次 10 秒）。
- **进入热点前复查**：超时判定后、切换热点前再调一次 `_network_ok()`，期间已连上则取消。
- **真机背景**：A+ 21:20 重启日志显示 111–117s wlan0 才出现、123s 自动连 `kelin-wifi`、124.8s 关联成功，DHCP 到 157.7s 仍未完成时守护进热点，把连接打断。

## v3.0.0 (2026-12-31) · 全量更名 kelin（包名 / 服务 / 路径 / 用户 / 热点 / 域名）

- **全量更名**：技术标识从 `wanke` 统一改为 `kelin`，与「可邻（Kelin）开关」品牌对齐；功能与 v2.8.7 一致。
- **包与命令**：`wanke-remote` → `kelin-remote`；`wanke-trigger` / `wanke-txapp` / `wanke-update` / `wanke-provision` → `kelin-*`；服务 `kelin-remote.service` / `kelin-provision.service`。
- **路径与用户**：`/opt/kelin-remote`、`/etc/kelin-remote.conf`、`/etc/kelin-remote.token`、`/etc/kelin-provision.conf`、`/var/lib/kelin-remote`、`/var/lib/kelin-provision`、`/run/kelin-*`、用户/组 `kelin`、环境变量 `KELIN_*`、sudoers `/etc/sudoers.d/kelin-remote`、NM drop-in `10-kelin-restart.conf`、dnsmasq 配置 `kelin-portal.conf`。
- **配网与访问**：热点 `Kelin-XXXX`、默认密码 `kelin1234`、固定域名 `kelin.local`；NetworkManager 连接 `kelin-wifi` / `kelin-ap`。
- **旧版自动迁移**：`kelin-remote` 声明 `Conflicts` / `Replaces: wanke-remote`；postinst 自动迁移数据目录、令牌、配置文件自定义项、WiFi 连接名、avahi 备份并清理旧服务/旧文件/旧用户 `wanke`。
- **升级注意**：旧版网页一键升级只认 `wanke-remote_` 前缀的安装包，跨包名无法自动升级，v2.8.x 需手动安装一次 v3.0.0，之后网页一键升级恢复正常；GitHub 仓库名保持不变。
- **验证**：两台设备真机安装迁移后核对服务、数据、令牌、配置、连接名与网页控制台。

## v2.8.7 (2026-12-31) · 网络守护三层加固（NetworkManager 自愈与看门狗）

- **问题**：配网与联网都依赖 NetworkManager（`nmcli`）。它崩了有 systemd 兜底，但如果是**进程卡死**（活着但不响应）或被 `systemctl stop` 停掉（`Restart=on-failure` 不拉起），守护进程只会一直重试 `nmcli` 并失败，设备既没网也没热点，且自己救不回来。
- **加固 1 · 守护主动救 NM**：`wanke_provision.py` 每 15 秒探测一次 `nmcli -t -f RUNNING general status`；连续 45 秒无响应时自动执行 `systemctl restart NetworkManager`（两次重启至少间隔 120 秒防抖）。给 systemd 自带的重启策略留出时间，不会打断正常的连接过程。
- **加固 2 · NM 退出即拉起**：随包安装 drop-in `/etc/systemd/system/NetworkManager.service.d/10-wanke-restart.conf`，把 NM 的 `Restart=on-failure` 改为 `Restart=always`（覆盖以退出码 0 退出的情况；不主动重启当前 NM，不打断网络）。
- **加固 3 · 守护自身看门狗**：`wanke-provision.service` 增加 `WatchdogSec=180` / `NotifyAccess=main`，守护主循环每 0.5 秒发心跳；若假死超过 180 秒，由 systemd 杀掉并重启。
- **验证**：模拟测试全套通过（假 nmcli 增加 `general status`）；新增单元测试覆盖「无响应 → 45 秒后重启一次 → 冷却期内不重复重启 → 恢复后清零 → 再次挂掉且冷却结束后可再重启」；发布后两台设备真机升级并核对 `WatchdogUSec=3min`、`Restart=always` 与 drop-in 文件。

## v2.8.6 (2026-12-31) · 自动打开被关闭的 WiFi 总开关

- **问题**：WiFi 总开关被关闭时（`nmcli radio wifi off`，NetworkManager 会把该状态持久化到下次开机），无线网卡既不联网也不能起热点；`wanke-provision` 仍每 8 秒重试 `nmcli connection up wanke-ap`，但因无线被禁用而一直失败，设备既没有网络也没有 `Wanke-XXXX` 热点，只能靠屏幕/串口手动执行 `nmcli radio wifi on` 恢复。
- **修复**：守护进程在**启动时、检测到无网络时、每次开启热点前**都会检查 `nmcli radio wifi`，若为 `disabled` 则自动执行 `rfkill unblock wifi` + `nmcli radio wifi on` 后继续；运行中总开关被关掉也会自动打开并连回已存 WiFi。
- **验证**：模拟测试新增两例（未联网设备 + 总开关关闭 → 自动打开并开热点；运行中总开关被关 → 自动打开并连回已存 WiFi）全部通过；A+ 真机实测 `nmcli radio wifi on` 后热点 `Wanke-9349` 立即出现。

## v2.8.5 (2026-12-31) · 更名「可邻（Kelin）开关」

- **品牌更名**：界面、配网页、文档、安装包描述中的旧名称全部替换为 **可邻（Kelin）开关**（不再出现原楼盘名）。
- **界面标识**：侧边栏品牌字与 PWA 图标字由「万」改为「可」，图标配色与样式保持不变；PWA 名称 / 描述、页面标题、配网页标题与页眉同步更新。
- **文档与发布说明**：README、guide、pages、release-notes、CHANGELOG、公众号稿件与截图统一更新为新名称。
- 功能与 v2.8.4 完全一致，无行为变化；`wanke-remote` 包名、`wanke.local` 域名与 `wanke` 系统用户保持不变（不涉及本次文案更名）。

## v2.8.4 (2026-12-31) · 修正开机时热点名后缀（网卡晚出现）

- **根因**：A+ 等设备开机后，无线网卡（USB RTL8188EU）要 40–60 秒才被驱动创建（`wlan0` 出现），此前守护进程启动时就读取 `/sys/class/net/wlan0/address` 失败，退回用主机名哈希当热点名后缀，结果热点开成了错误的名字（实测 A+ 开成 `Wanke-B02E` 而不是 `Wanke-9349`）；同时启动阶段还会空等网卡出现，拖慢进入配网。
- **修复**：去掉启动时阻塞等待；改为每次真正开启热点前才按网卡 MAC 刷新热点名（`_refresh_ap_ssid`）。网卡还没出现时先不建热点，每 8 秒重试（提示「无线网卡尚未就绪，正在重试…」），一旦网卡就绪就用正确的 `Wanke-XXXX` 开热点；网卡超过 90 秒仍未出现才接受主机名兜底。
- 其余同 v2.8.3（含 v2.8.2 的开机自动配网稳健性和 v2.8.3 的一键升级修复）。
- **实测**：A+ 重启（模拟无自动连接 WiFi 的全新设备）后自动进入配网热点、门户 `192.168.4.1:80` 监听；本版修正热点名后缀为 `Wanke-9349`。

## v2.8.3 (2026-12-31) · 修正一键升级 dpkg 参数

- **修正 v2.8.1 引入的错误**：`wanke-update` 调用 dpkg 时误用了 apt 专用的 `-o Dpkg::Options::=...` 写法，dpkg 报 `unknown option -o`，导致从 v2.8.1 起网页一键升级安装和回退都失败；现改为 dpkg 原生参数 `dpkg -i --force-confdef --force-confold`（配合 `DEBIAN_FRONTEND=noninteractive`）。
- **受影响范围**：已装 v2.8.1 的设备，其本地 `wanke-update` 仍是旧版，网页一键升级会失败，需要手动安装一次 v2.8.3（见下）；手动安装后后续一键升级恢复正常。v2.8.0 及更早版本的 `wanke-update` 不含此次改动（没有 conffile 冲突时可正常一键升级到 v2.8.3）。
- 其余改动同 v2.8.2（开机自动配网稳健性）。

手动安装一次（SSH 到树莓派执行）：

```bash
dpkg --print-architecture   # 输出 armhf 或 arm64
wget https://github.com/RealOuO/wanke-remote-app/releases/download/v2.8.3/wanke-remote_2.8.3-1_armhf.deb   # 32 位系统；64 位换成 arm64
sudo dpkg -i --force-confdef --force-confold ./wanke-remote_2.8.3-1_armhf.deb
```

## v2.8.2 (2026-12-31) · 开机自动配网稳健性

- **全新设备开机自动开热点**：没有任何已保存的 WiFi 时，服务启动后的第一次检查（几秒内）就会直接开热点 `Wanke-XXXX` 并一直等待配置，无需先联网；已保存的 WiFi 连不上时仍先给 `BOOT_WAIT`（默认 40 秒）再开热点；
- **不再把 nmcli 暂时失败当成「没有已存 WiFi」**：开机早期查询已存 WiFi 失败时不再直接抢开热点，而是稍后重试；
- **连接中自动延长宽限期**：`BOOT_WAIT` 到期时若 NetworkManager 仍在连接已存 WiFi（状态 `connecting`），每次自动再延 10 秒、最多 3 次，避免慢设备刚连上就被热点打断；
- **热点名后缀在网卡就绪后再取**：开机早期无线网卡尚未被驱动创建时先等待（最多 25 秒），确保用网卡 MAC 后 4 位生成热点名，而不是退回到主机名；
- **修复重试成功后残留错误提示**：热点首次启动失败、重试成功后会清除「热点启动失败，正在重试…」，设置页不再显示过期错误；
- 文档修正：全新设备为「服务启动后立即开热点」，宽限期到期仍在连接时会自动延长。

## v2.8.1 (2026-12-31) · 网页一键升级修复（conffile 冲突）

- **修正网页一键升级失败**：`wanke-update` 调用 `dpkg -i` 时未指定 conffile 冲突处理策略，部署上已有同名但内容不同的配置文件（例如手工创建/改过的 `/etc/NetworkManager/dnsmasq-shared.d/wanke-portal.conf` 或 `/etc/wanke-provision.conf`）时，dpkg 试图交互询问却读不到 stdin，直接报 `end of file on stdin at conffile prompt` 导致安装失败并回退；现统一加上 `--force-confdef --force-confold` 与 `DEBIAN_FRONTEND=noninteractive`（保留现场已有配置，不弹问询），主安装与回退调用都生效；
- 其余功能与 v2.8.0 相同（WiFi 热点配网）。
- **建议**：v2.8.0 如因上述原因一键升级失败，请升级到 v2.8.1（网页一键升级或命令行 `apt install ./wanke-remote_2.8.1-1_*.deb` 均可）。

## v2.8.0 (2026-12-31) · WiFi 热点配网

- **配网热点**：没有网络可用且没有已存 WiFi 时自动开启热点 `Wanke-XXXX`（WPA2，默认密码 `wanke1234`，网关 192.168.4.1）；也可在「设置 → 网络」点「切换 WiFi」主动进入（10 分钟无人配置自动切回原 WiFi）；
- **强制门户配网页**：dnsmasq 通配 DNS 把域名解析到 192.168.4.1，各平台探测地址（`generate_204` / `hotspot-detect.html` / `connecttest.txt` 等）302 跳转到配网页，并下发 DHCP option 114；页面列出附近 WiFi（2.4GHz 优先、5GHz 标记不支持、支持手动输入隐藏网络）；
- **提交与回退**：选网络 + 输密码后新建 `wanke-wifi` 连接并切换；成功则关闭热点、其它 WiFi 配置改为手动；失败（密码错 / 找不到 / 未拿到 IP / 超时）自动回到热点并显示中文原因，可重试；
- **独立守护进程** `wanke-provision.service`（root，仅标准库，与主程序互不影响）；热点限 2.4GHz、信道 6；A+ 单核上节流 nmcli 调用并复用热点配置；
- **设置页「网络」卡片**：当前 WiFi / 本机地址 / 信号 / 配网热点名；一键「切换 WiFi」（`/api/network`、`/api/network/setup`，sudoers 只放行 `wanke-provision enter-ap`）；
- **包内新增**：`/opt/wanke-provision/{wanke_provision.py,portal.html}`、`/usr/local/sbin/wanke-provision`、`/usr/lib/systemd/system/wanke-provision.service`、`/etc/wanke-provision.conf`、`/etc/NetworkManager/dnsmasq-shared.d/wanke-portal.conf`；
- **依赖**：`nmcli`（NetworkManager）与 `dnsmasq-base`（Raspberry Pi OS 默认自带，缺失时安装脚本提示，不影响主程序）；
- 其余功能与 v2.7.9 相同。

## v2.7.9 (2026-12-31) · 延迟锁定改用独立脚本补做

- 修正 v2.7.8 中延迟锁定命令经 `systemd-run` 传参时转义异常、未能真正锁定内核包的问题：改为生成 `/var/lib/wanke-remote/kmod/hold-pending.sh` 小脚本并在 dpkg 退出后由定时单元执行，完成后记录到 held.list；
- 直接调用（非 dpkg 期间）时改为一次 `apt-mark hold` 锁定全部候选包，减少耗时；
- 其余与 v2.7.8 相同（A+ RTL8188EU AP 模式补丁模块随 armhf 包携带，自动安装；arm64 包不含，Pi 4 不受影响）；
- 建议直接使用 v2.7.9；v2.7.6 – v2.7.8 请跳过。

## v2.7.8 (2026-12-31) · 内核锁定改为 dpkg 退出后补做

- 修正：安装/升级 wanke-remote 时（dpkg 维护脚本内）`apt-mark hold` 因 dpkg 锁被占用而失败，导致内核包未锁定；现改为失败时交由 dpkg 退出后的定时单元（`systemd-run --on-active=3`，无 systemd 时后台子进程）补做锁定并记录到 held.list；
- 其余与 v2.7.7 相同（A+ RTL8188EU AP 模式补丁随 armhf 包携带，自动安装并锁定内核；arm64 包不含，Pi 4 不受影响）；
- 建议直接使用 v2.7.8；v2.7.6 / v2.7.7 可跳过。

## v2.7.7 (2026-12-31) · 补丁模块判定修正

- 补丁模块安装脚本改为按「解压后模块内容的 sha256」判断是否已安装（原按压缩文件字节比较，同一模块用不同 xz 参数压缩会被误判为未安装，重复覆盖并把已有的补丁模块当成原版备份）；同时支持原模块未压缩（`.ko`）的情况；
- 其余与 v2.7.6 相同：A+ 的 RTL8188EU AP 模式补丁模块随 armhf 包携带、安装/升级时自动装入并锁定内核，arm64 包不受影响；v2.7.6 可跳过，直接用本版。

## v2.7.6 (2026-12-31) · A+ 无线网卡 AP 模式补丁随包

- **随包携带 rtl8xxxu AP 补丁模块（仅 armhf / 32 位安装包）**：树莓派 1 Model A+ 的 RTL8188EU 无线网卡在 Raspberry Pi OS 12 内核 `6.12.119+rpt-rpi-v6` 下默认不支持热点；安装包内置打好补丁的 `rtl8xxxu` 模块与同版本原版模块，安装或升级时若运行内核匹配则自动装入、`depmod` 并锁定相关内核包，重启后生效，不需要再手工编译；内核不匹配则自动跳过，不影响主程序；
- **还原与清理**：卸载时恢复原版模块并解除内核锁定；
- **其它设备不受影响**：arm64 安装包不含该模块，树莓派 4 无功能变化（可不升级）；热点配网页面尚未提供，本版是后续配网的前置准备；
- 其余功能与 v2.7.5 相同。

## v2.7.5 (2026-12-29) · 升级失败兜底加强

- **备份失败即中止**：一键升级会先下载并校验当前版本安装包作为回退包；获取失败、找不到当前版本资产或校验不通过时直接中止，不再在没有回退包的情况下进入安装；
- **磁盘空间预检**：下载前检查更新目录与系统盘剩余空间（至少 32 MB 且不少于安装包 3 倍），不足时提示并中止；
- **安装后健康检查**：安装完成后确认本机服务以新版本正常响应（约 40 秒内），起不来自动回退到上一版本；回退后同样确认旧版本服务恢复响应，否则显示回退失败及原因；
- **失败后可重试**：升级失败或回退后，「升级到 vX.Y.Z」按钮保持可见，可直接再次点击重试（此前需重新点「检查更新」）；
- **说明**：升级流程由设备上当前运行的版本执行，因此以上兜底（含安装后健康检查）从升级到 v2.7.5 之后的下一次升级起生效；
- 其余功能与 v2.7.4 相同。

## v2.7.4 (2026-12-29) · 关于卡过期结果修正

- 重新打开设置页时，若「上次升级成功」记录的版本与当前版本不一致（例如之后手动装过别的版本），不再显示「已升级到旧版本」；其余与 v2.7.3 相同。

## v2.7.3 (2026-12-29) · 验证网页一键升级

- 功能与 v2.7.2 相同；本版用于验证网页端「检查更新 → 升级」全流程（v2.7.2 → v2.7.3 在树莓派 4 上实测通过：网页点击后自动下载、SHA256 校验、升级助手安装、服务重启、页面刷新到新版本）；
- v2.7.2 及之后版本可直接在网页升级，不再需要命令行。

## v2.7.2 (2026-12-29) · 修复 GitHub 下载不稳定导致一键升级失败

- **下载改走 API 资产地址**：在树莓派上实测 `github.com/releases/download` 连接时常超时，但 `api.github.com` 稳定 → 改为用 `api.github.com/repos/.../releases/assets/<id>`（`Accept: application/octet-stream`）下载安装包，再自动重定向到 release-assets；原浏览器地址作为后备；
- **优先用 Release 的 `digest` 校验**：GitHub API 直接返回资产的 `sha256:` 摘要，不必再单独下载 `SHA256SUMS`（该请求同样可能因连接超时失败）；仅在 API 未给出摘要时回退读取 `SHA256SUMS`；
- **下载重试与校验**：资产下载失败自动重试最多 3 次；校验下载大小与 SHA256，不符则丢弃并报错；备份当前版本失败不阻塞升级；
- **状态判定修正**：开始升级时清除旧的结果文件，避免上一次升级的结果被误判为本次结果；
- **升级耗时提示**：改为「约 10–20 秒」（实测 dpkg 重装 + 服务重启约 18 秒）；
- **兼容性**：与 v2.7.0 相同；已装 v2.7.0 的设备本次需手动安装一次（旧版下载逻辑有上述问题），之后即可在网页直接升级。

## v2.7.1 (2026-12-29) · 升级耗时提示修正

- 网页升级提示与文档中的「短暂重启约 3–5 秒」改为「约 10–20 秒」（实测升级助手 + dpkg 重装全程约 18 秒）；
- 功能与接口与 v2.7.0 相同；v2.7.0 设备可直接在网页点「检查更新 → 升级」完成本次更新。

## v2.7.0 (2026-12-29) · 设置页一键升级

- **检查更新**：设置页「关于」卡新增「检查更新」按钮，查询 GitHub 最新 Release 并与当前版本比较；有新版时显示版本号、更新说明和「升级到 vX.Y.Z」按钮；
- **一键升级（网页点按钮，无需命令行）**：`POST /api/update` 后台完成：按 `dpkg --print-architecture` 选择 armhf / arm64 安装包 → 下载到 `/var/lib/wanke-remote/updates/` → 按 Release 的 `SHA256SUMS` 校验 → 备份当前版本 → 调用 sudoers 仅放行固定路径的升级助手 `/usr/local/sbin/wanke-update` 执行 `dpkg -i`；页面显示下载 / 校验 / 安装进度，完成自动刷新；安装失败自动回退到上一版本；
- **升级期间发射保护**：升级过程中 `/api/send`、`/api/trigger` 返回 409（正在升级），正在发射时不允许开始升级；
- **新增接口**：`GET /api/update/check`（`?force=1` 忽略 5 分钟缓存）、`POST /api/update`、`GET /api/update/status`，均仅允许局域网 / 本机访问；
- **升级助手**：安装包新增 `/usr/local/sbin/wanke-update` 与一条 sudoers 规则；助手只接受 `/var/lib/wanke-remote/updates/` 下属于 `wanke-remote` 的 deb，并把自己放进独立 systemd 单元执行，避免安装脚本重启服务时中断；
- **首次升级说明**：v2.6.1 及更早版本不含升级助手，需手动安装一次 v2.7.0；之后可在网页直接点按钮升级；
- **兼容性**：开关库、配置文件、访问令牌、快捷触发、运行日志与性能监控均保留。

## v2.6.1 (2026-12-29) · 设置页新增运行日志

- **运行日志（默认折叠）**：设置页「最近发射」下方新增折叠卡片；收起时只显示「最近 N 条 · 失败 N · HH:MM 更新」，不轮询；点开后每 2 秒增量拉取，收起 / 离开设置页 / 页面切到后台即停止；
- **记录范围**：每次发射（网页 `/api/send`、快捷指令或命令行 `/api/trigger`，含失败与 403 / 400 拒绝）以及配置变更（新增 / 删除 / 导入），每条含来源（网页 / 快捷指令 / 命令行）、目标面板·按键、结果、耗时、排队时长、退出码 / HTTP 状态与错误分类（参数 / 鉴权 / sudo / 超时 / IQ 合成 / sendiq 非零退出）；
- **现场信息**：命令执行后采集温度、内存可用、频率、欠压/降频标记、WiFi 信号；失败时额外保留 `sendiq` 输出末尾 300 字，点开日志行可看详情；
- **页面操作**：筛选（全部 / 发射 / 失败·拒绝 / 配置）、刷新、复制最近 50 条、清空；
- **内存与脱敏**：仅存内存环形队列（最多 200 条，约 100–160 KB，重启或手动清空即清零）；不记录访问令牌、拨码、码字与完整 IQ，错误文本中 13 位以上 0/1 串自动脱敏；
- **新增接口**：`GET /api/logs`（`?brief=1` 摘要、`?since=<id>` 增量）、`POST /api/logs/clear`，均仅允许局域网 / 本机访问；
- **兼容性**：发射、开关库、快捷触发、命令行、mDNS 与性能监控均不变；升级保留配置。

## v2.6.0 (2026-12-28) · 新增性能监控面板

- **新增「性能监控」页**：侧边栏新增入口（`#perf`），每 2 秒刷新，展示 CPU 使用率与趋势、SoC 温度、内存构成与使用率、平均负载、CPU 频率与调速器、降频/欠压标记、所有 `thermal_zone` 温度、存储占用、当前 IP/网卡/WiFi 信号、最近 10 次发射耗时；有风扇的设备额外显示转速；支持「复制摘要」；
- **新增只读接口 `/api/perf`**：采集自 `/proc/stat`、`/proc/meminfo`、`/proc/loadavg`、`/sys/class/thermal`、cpufreq、`/sys/class/hwmon`、`/proc/net/wireless` 等，无需额外依赖；首次请求补采 0.2 秒以立即给出 CPU 使用率；
- **发射计时**：服务端在每次发射成功后记录耗时（保留最近 10 次），供性能页面展示；
- **服务权限**：`wanke-remote.service` 增加 `SupplementaryGroups=video`，使服务用户可读取降频/欠压标记；`/sys/.../get_throttled` 可读时优先使用 sysfs；
- **兼容性**：开关控制、快捷触发、命令行、`wanke.local` 与开关库均不变；升级不丢配置；同步刷新 Python 3.7 字节码。

## v2.5.0 (2026-12-25) · 固定访问域名 wanke.local

- **新增 mDNS 固定域名**：安装后可在同一 WiFi 下用 `http://wanke.local:8080/` 访问发射台，树莓派换了 IP 也不用改地址；快捷触发的链接会自动使用当前打开的域名，手机快捷指令与主屏幕图标不再依赖 IP；
- **自动配置**：安装包会启用 `avahi-daemon` 并设置 mDNS 主机名为 `wanke`（原配置备份为 `/etc/avahi/avahi-daemon.conf.wanke-orig`，卸载（purge）时还原）；页面「接入指南」同步显示新地址；
- **兼容旧方式**：个别网络不支持 `.local`（AP 隔离、屏蔽组播等）时，继续用 `http://<树莓派IP>:8080/`，接口与命令行均不变。

## v2.4.2 (2026-12-24) · 双键第 2 键灯码为 0000 改为仅提示

- **不再拦截发射**：双键面板第 2 个按键的灯码为 `0000` 时，页面仍显示黄色提示「灯码为 0000（与单键面板默认值相同），请确认这是实际拨码」，但发射按钮不再置灰，点击可正常发射；接口与命令行也不再拒绝该按键；
- **原因**：`N=0000` 本身是实测可用的有效灯码（如洗手台灯），同时也是单键面板第 2 段的默认占位值，仅凭 `0000` 无法断定第 2 个键未配置；
- **接口微调**：`/api/encode` 返回的按键项不再带 `fireable` 字段；其它接口、开关库与配置均不变，升级不丢配置。

## v2.4.1 (2026-12-24) · 发射响应提速

- **单次发射耗时缩短**：去掉波形模板末尾多余的约 3.1 秒静音，只保留最后一帧后约 0.1 秒余量；实际发射的 3 帧信号、前缀与帧间隔完全不变，网页上从点按到结束由约 6.2 秒降到约 3 秒；
- **无其他行为变化**：接口、命令行、开关库与配置均不变，升级不丢配置。

## v2.4.0 (2026-12-24) · 快捷触发、命令行与 PWA

- **快捷触发接口**：新增带令牌的 `/api/trigger`，按面板名称或序号 + 按键序号或名称触发一次（单键可省略 `key`）；只允许家庭局域网与本机访问，不接收任何内部编码参数；
- **设置页快捷触发**：设置页新增「快捷触发」卡片，选择面板与按键即可生成触发链接并一键复制，可填进苹果「快捷指令」、安卓 HTTP 工具或自动化；
- **命令行工具 `wanke-trigger`**：随包安装到 `/usr/bin/wanke-trigger`，支持 `list` 查看面板、`wanke-trigger 厨房 1` 触发、`url` 打印快捷链接，也支持 `--url` / `--token` 从局域网其它设备调用；
- **可安装的 PWA**：新增 Web App Manifest、应用图标与 Service Worker，手机浏览器可「添加到主屏幕」独立窗口运行；页面访问始终网络优先、接口不缓存，升级后刷新即最新界面；
- **访问令牌自动生成**：首次安装随机生成到 `/etc/wanke-remote.token`，升级保留；未生成时仅允许本机触发，原有网页与接口行为不变；
- **双架构与兼容**：继续提供 `armhf`（32 位系统）与 `arm64`（64 位系统）安装包；现有开关库、配置与操作流程不变，升级不丢配置。

## v2.3.0 (2026-12-24) · 新增 64 位（arm64）安装包

- **双架构发布**：Releases 同时提供 `wanke-remote_2.3.0-1_armhf.deb`（32 位 Raspberry Pi OS）与 `wanke-remote_2.3.0-1_arm64.deb`（64 位 Raspberry Pi OS）；内置发射程序按对应架构打包，功能与依赖一致。
- **64 位系统可直接安装**：在树莓派上用 `dpkg --print-architecture` 查看系统架构，输出 `armhf` 装 `_armhf.deb`，输出 `arm64` 装 `_arm64.deb`；64 位系统不再需要改回 32 位系统。
- **文档更正**：修正此前“64 位 Raspberry Pi OS 默认兼容 armhf，可正常安装”的错误说明（64 位系统无法直接安装 `armhf` 包）；README、使用说明与发布说明同步更新。
- **页面内接入指南**：一键安装示例同时列出两种架构的安装命令。
- **升级兼容**：现有开关库、配置与操作流程不变；升级不丢配置。

## v2.2.0 (2026-12-20) · 界面与接口收敛

- **界面精简**：移除发射码预览、编码/校验标签，以及设置页的射频、采样与模板等调试信息；「试发确认」只保留按键标题与发射按钮，配置不完整的按键置灰提示。接入指南同步精简。
- **接口不再返回内部实现字段**：运行状态、开关库、拨码校验、保存与发射状态等接口只返回页面所需字段；发射改为由服务端按拨码配置生成，不再接受客户端提交的内部编码数据。
- **配置备份更干净**：导出的 `wanke-switches.json` 只包含面板名称、拨码与按键名称；导入旧版备份时按拨码重新生成所需数据，旧备份仍可正常使用。
- **升级后即时生效**：首页响应改为不缓存旧页面，升级后刷新即可看到新版界面，不会因浏览器缓存继续显示旧版。
- **兼容性**：现有开关库、已保存配置与操作流程不变；升级不丢配置。完整包依赖清单见 [README](../README.md)。

## v2.1.0 (2026-12-20) · 首个公开 `.deb`

- **发布 Deb 安装包** `wanke-remote_2.1.0-1_armhf.deb`：内置 `sendiq` 发射器与运行所需数据，装完即用，无需 RTL-SDR；发射程序已内置在包里，无需另行安装 rpitx。
- **支持 Python 3.7–3.15**：安装包按版本携带预编译运行组件，覆盖 Raspberry Pi OS buster / bullseye / bookworm / trixie 与常见 Ubuntu 版本。
- **不再写死路径 / 用户名**：统一安装到 `/opt/wanke-remote`，数据在 `/var/lib/wanke-remote`，由专用系统用户 `wanke` 运行 `wanke-remote.service`；任意用户名的树莓派均可直接安装。
- **安全边界更清晰**：仅授予 `wanke` 运行 `/opt/wanke-remote/bin/sendiq` 的免密 sudo；`switches.json` 权限为 `wanke:wanke 0640`。
- **升级不丢配置**：重装 / 升级保留 `/var/lib/wanke-remote/switches.json`；`apt remove` 保留数据，`apt purge` 才彻底清理。
- **界面同步更新**：侧边栏导航（窄屏抽屉）、隐藏滚动条、内置「接入指南」改为 Deb 安装说明。
- **已知限制**：部分配置及扩展功能尚无实测验证，当前版本对这类情况会给出提示，请保持默认设置。
