---
title: "CME22-2n-BG77"
slug: /cme22-2n-bg77
source: https://manual.mikrotik.com/hardware/cme22-2n-bg77
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/cme22-2n-bg77-d526c6030e99db740f8481f8d47777e7.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CME22-2n-BG77](/img/67393146bd5122a7.jpg)

一款坚固耐用、低成本、低带宽的调制解调器，用于将以太网设备连接到 CAT-M 移动网络……在史无前例的紧张预算下也可实现！完整规格和宣传册请参阅 [CME Gateway 产品页面](https://mikrotik.com/product/cme_gateway)。

## [CME Gateway](https://mikrotik.com/product/cme_gateway) (CME22-2n-BG77)

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计为安装在机架中。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 本产品设计为室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些电源和附件可在本产品的原始包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 连接 {#connecting}

- 确保 Internet 服务提供商允许更换硬件，并会自动分配 IP 地址。
- 将 ISP 线缆连接到第一个 Ethernet 端口；如果需要蜂窝 CAT-M 连接，请打开底部盖板，并将 SIM 卡插入相应的 SIM 卡槽；
- 将设备连接到电源；
- 在计算机上打开网络连接，搜索 MikroTik 无线网络并连接，或将 PC 连接到第二个 Ethernet 端口；
- 可以通过无线网络使用 Web 浏览器或移动应用进行配置，也可以通过 Ethernet 连接使用 Web 浏览器进行配置。或者，可以使用 WinBox 配置工具 https://mt.lv/winbox。在 Web 浏览器中打开 `192.168.88.1` 开始配置，用户名为 admin，默认没有密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 单击 Check for updates 按钮，将 RouterOS 软件更新到最新版本，需要有效的 Internet 连接；
- 在 Quick Set 中选择所在国家/地区，并应用国家/地区法规和无线设置；
- 设置无线网络密码；
- 设置路由器密码。

## 安装与底盖 {#mounting-and-bottom-lid}

- 设备背面有 2 个孔，可将金属环穿入其中。
- 拧松金属环，将金属环的一端插入孔中，把环缠绕在杆或桅杆上，然后拧紧金属环——参见图 1。

![CME22-2n-BG77 pole mounting: numbered arrows at the clamp ring on the pole and at the bottom lid screws](/img/718b6077ac5c5a05.webp)

- 拧下底盖下方的两颗螺钉。螺钉松动后，轻轻向下拉底盖，以打开 Ethernet 端口、SIM 卡槽和复位按钮的检修口——参见图 2。

## 供电 {#powering}

- Ethernet 端口支持 802.3af/at 以太网供电，电压 18-57 V DC。
- 2 针端子输入电压 12-57 V DC。
连接附件时，最大负载下的功耗可达 31 W。未连接附件时的最大功耗为 6 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 接地 {#grounding}

接地线应连接到 RouterBOARD 的接地线连接点，然后该导线应连接到安装位置的基座，确保连接符合接地标准。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保获得最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家，以符合当地法规。
RouterOS 除本文档所述内容外还包含许多配置选项。建议从此处开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
如需恢复，可将设备引导以重新安装，请参阅“按钮和跳线”一节。

## 扩展槽和端口 {#extension-slots-and-ports}

- 2.4 GHz，802.11b/g/n，天线增益 2 dBi。
- 内置 GPS 模块（GPS、GLONASS、BeiDou、Galileo）。
- 两个 10/100 以太网端口，支持自动纠正交叉线/直通线（Auto MDI/X）。连接其他网络设备时，直通线或交叉线均可使用。以太网端口可从 802.3af/at PoE 注入器接受 18-57 V DC 电源。
- 一个 nano SIM 插槽。

## GPS 和 CAT-M {#gps-and-cat-m}

CME22-2n-BG77 支持 CAT-M 和 GNSS。两者不能同时使用。

用于自动切换蜂窝和 GNSS 优先级的配置示例见下文“**蜂窝与 GNSS 优先级切换自动化**”章节。另请参阅指南：WWAN 与 GNSS 优先级自动化。

名为 “modem” 的端口用于蜂窝连接（串行/PPP 连接）和 GNSS NMEA 数据：

```ros
/port print
Flags: I - INACTIVE
Columns: NAME, CHANNELS, BAUD-RATE
# NAME CHANNELS BAUD-RATE
0 modem 4 115200
```

默认调制解调器端口通道分配：

1 - GNSS NMEA 输出端口；

2 - AT/modem port;

### 蜂窝调制解调器配置 {#cellular-modem-configuration}

与 LTE 设备不同，BG77 调制解调器默认不提供直接的 IP 调制解调器接口（LTE 接口），而是提供 AT/调制解调器串口，用于串行/PPP 连接。

BG77 调制解调器的 AT 命令可通过该链接查看。

设备预设了串行/PPP 连接：

```ros
/interface ppp-client print
Flags: X - disabled; R - running
 0 R name="ppp-out1" max-mtu=1500 max-mru=1500 mrru=disabled port=modem data-channel=2 info-channel=2 apn="internet"
 pin="" user="" password="" profile=default phone="" dial-command="ATDT" modem-init="AT+QGPSCFG="priority",1"
 null-modem=no dial-on-demand=yes add-default-route=yes default-route-distance=2 use-peer-dns=yes keepalive-timeout=30
 allow=pap,chap,mschap1,mschap2
```

有关串行/PPP 连接的更多详情，请查看该链接。

### GNSS 配置 {#gnss-configuration}

更多信息可查看此处的指南。

BG77 modem 共用同一个接收器来处理 IoT 蜂窝连接和 GNSS 信号接收。可以通过 **modem-init** 字符串（在 `/interface ppp-client` 下配置）和 GNSS 服务 **init-string**（在 `/system gps` 下配置）来设置优先使用的服务。

AT 命令如下：

AT+QGPSCFG="priority",0 → 优先使用 GNSS；
AT+QGPSCFG="priority",1 → 优先使用蜂窝 IoT 连接；

AT+QGPSEND → 停止 GNSS 接收；
AT+QGPS=1 → 启动 GNSS 接收。

此外，还可以借助 AT 命令配置 Supported GNSS Constellations：

AT+QGPSCFG="gnssconfig"[,&lt;GNSS_config>]

，该配置仅在模块重启后生效，其中 &lt;GNSS_config> 表示星座本身（可取 "1" 至 "5"）：

- 1 → GPS + GLONASS
- 2 → GPS + BeiDou
- 3 → GPS + Galileo
- 4 → GPS + QZSS
- 5 → 可变：根据驻留网络的 MCC 选择选项（1–4）之一

### 蜂窝调制解调器固件升级 {#cellular-modem-firmware-upgrade}

请注意：

- 通过任意互联网连接（包括 Wi-Fi 和以太网上行链路）均可执行 DFOTA 固件检查/升级。因此，即使 BG77 不具备蜂窝网络连接（例如仅用作 GPS 接收器），也可升级该设备的调制解调器固件。
- 当 BG77 调制解调器的 serial/PPP 接口使用主 AT/调制解调器通道（data-channel=2）时，支持固件升级。
要检查当前安装的 BG77 固件版本，请使用以下命令指定 “upgrade=no” 参数：

```ros
/interface/ppp-client/firmware-upgrade ppp-out1 upgrade=no
 installed: BG77LAR02A04_01.001.01.001
 latest: BG77LAR02A04_01.009.01.009
```

要更新 BG77 调制解调器固件，请将参数设置为 “upgrade=yes”：

```ros
/interface/ppp-client/firmware-upgrade ppp-out1 upgrade=yes
```

### 蜂窝网络与 GNSS 优先级切换自动化 {#cellular-and-gnss-priority-switch-automation}

可通过 ppp profile 的 "**on-down**" 脚本、"**idle-timeout**" 功能和 PPP 接口的 "**dial on demand**" 设置实现自动化。

启用后，BG77 调制解调器在有互联网流量时将使用蜂窝数据（在此期间不接收 GNSS 坐标），并在未检测到互联网流量时自动启用 GPS 接收。

**Idle-timeout** 参数指定链路在无活动时经过多长时间后被终止。

**On-down** script 字段可用于配置脚本，每次 PPP 接口断开时（包括因 **idle-timeout** 空闲超时后）都会运行该脚本。该脚本会将调制解调器的优先级设置为 GNSS 接收。

**Dial-on-demand** 可确保 PPP 接口仅在存在出站流量时才尝试建立连接（此外，调制解调器还会自动设置 WWAN/蜂窝连接优先级）。这样可确保在发生 **idle-timeout** 后，除非检测到出站数据包，否则连接不会自动重新建立。

通过组合这三个功能，可以实现以下场景：

- 当存在出站流量时，PPP 接口将处于 up 状态（因为“**dial on demand**”），并将优先级设置为蜂窝连接。此时会发送用于 WWAN 优先级的 PPP 接口调制解调器初始化 AT 命令（该命令在 PPP 接口的 `modem-init="AT+QGPSCFG="priority",1"` 设置下配置）。在此期间，将不会接收 GPS 坐标。
- 如果在“**idle-timeout**”无活动时间过后未检测到流量，PPP 接口将转为 down 状态，并且由于“**dial on demand**”设置，在检测到出站数据包之前不会建立连接。此时会运行“**on-down**”脚本，将 WWAN 优先级切换为 GNSS 优先级。
要实现该场景，只需添加一个新的 PPP 配置文件：

```ros
/ppp profile add idle-timeout=30s name=BG77 on-down="/interface ppp-client at-chat [find where modem-init=\"AT+QGPSCFG=\\\"priority\\\",1\"] input=\"AT+QGPSCFG=\\\"priority\\\",0\""
```

上述示例创建了一个名为“BG77”的新配置文件，将 **idle-timeout** 设置为 30 秒，并启用 **on-down** 脚本，该脚本将发送 GNSS 优先级 AT 命令。

之后，请确保将此新建的配置文件应用到 PPP 接口：

```ros
/interface ppp-client set [find] profile=BG77
```

并确认已应用（`profile=BG77`）：

```ros
/interface ppp-client print
Flags: X - disabled; R - running
0 R name="ppp-out1" max-mtu=1500 max-mru=1500 mrru=disabled port=modem data-channel=2 info-channel=2
apn="internet" pin="" user="" password="" profile=BG77 phone="" dial-command="ATDT"
modem-init="AT+QGPSCFG="priority",1" null-modem=no dial-on-demand=yes add-default-route=yes
default-route-distance=1 use-peer-dns=yes keepalive-timeout=30 allow=pap,chap,mschap1,mschap2
```

## 按钮和跳线 {#buttons-and-jumpers}

### 复位按钮 {#reset-button}

- 启动时按住该按钮，直到 LED 灯开始闪烁，松开按钮即可重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开以启用 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在设备通电之前按下该按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![CME22-2n-BG77 accessories: 48 V 0.95 A power adapter, Gigabit PoE injector, metal ring](/img/59434738aabaa7c4.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解将设备妥善运送至所在地区指定处置场所的相关流程。
