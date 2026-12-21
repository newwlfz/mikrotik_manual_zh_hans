---
title: "设备模式"
description: "Device-mode 功能可限制对路由器的访问并限制配置选项，以增强安全性；根据设备类型和 RouterOS 版本，可使用 advanced、home、basic 或 ros 模式。更改模式需要通过断电重启或按下按钮进行物理确认，且更新尝试次数有限，以防止未经授权的模式更改。"
tags:
  - 'device-mode'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/device-mode
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "设备模式"
---

**device-mode** 是一项功能，用于对设备设置特定限制，或限制对特定配置选项的访问。它有助于保护您的路由器和网络，防止攻击者获得未经授权的访问并将其用作攻击其他网络的网关。

可用的 Device-mode 为 `advanced`、`home`、`basic` 和 `rose`。Device-mode 配置在路由器上出厂预装（适用于运行 MikroTik RouterOS v7.17 或更高版本的设备）。`Advanced`（以前称为 `enterprise`）模式用于 CCR 和 1100 系列设备，`home` 模式用于家用路由器，`basic` 模式用于任何其他类型的设备。对于运行 RouterOS 7.17 之前版本的设备，所有设备均使用 *advanced/enterprise* 模式。

Device-mode 通过 [`/system/device-mode`](/docs/cli-reference/system/device-mode) 菜单配置。

```ros
[admin@MikroTik] > /system/device-mode/print 
                 mode: advanced     
     allowed-versions: 7.13+,6.49.8+
              flagged: no           
     flagging-enabled: yes          
            scheduler: yes          
                socks: yes          
                fetch: yes          
                 pptp: yes          
                 l2tp: yes          
       bandwidth-test: yes          
          traffic-gen: no           
              sniffer: yes          
                ipsec: yes          
                romon: yes          
                proxy: yes          
              hotspot: yes          
                  smb: yes          
                email: yes          
             zerotier: yes          
            container: no           
  install-any-version: no           
           partitions: no           
          routerboard: yes          
        attempt-count: 0   
```

已授权的 RouterOS 用户可以更改 Device-mode 参数，但批准更改需要物理接触设备。  
更改 Device-mode 后，需要按下设备本身的按钮进行确认，或执行“冷重启”（即拔掉电源）。确认更改后，无论采用哪种确认方式，**设备都会重启**。

## 在 WinBox 中检查 Device-mode {#check-device-mode-in-winbox}

打开 **System > Device Mode** 以查看限制：

1. **Mode** 和 **Allowed Versions** 用于标识已配置的模式以及允许的 RouterOS 版本。
2. 各工具字段显示允许的操作。例如，当 **Scheduler**、**Fetch** 或 **Email** 中某个工具报告 Device-mode 限制时，请检查对应项。

![WinBox Device Mode overview with the current mode and per-tool restrictions](/img/8bc9340a46cf09de.webp)

截图显示的是此路由器现有的 `rose` 配置；这并不是每台设备的出厂默认配置。概览为只读。**Update** 操作会启动模式更改流程，该流程需要物理确认，并如下一节所述重启设备。

## 更改 device-mode {#changing-device-mode}

可使用 [`update`](/docs/cli-reference/system/device-mode/update) 命令更改可用模式或特定功能。

例如，将 mode 更改为 `home`：

```ros
[admin@MikroTik] > /system/device-mode/update mode=home 
  update: please activate by turning power off or pressing reset or mode button 
          in 5m00s
-- [Q quit|D dump|C-z pause]
```

如果在指定时间内未执行断电或按键操作，模式更改将被取消。如果并行运行了另一条更新命令，则两者都会被取消。

:::danger
有若干 EOL 产品在按下复位按钮时不会确认模式更改。这些路由器只能通过断电重启来确认模式更改。
:::

为保护设备免遭攻击者侵害——攻击者可能悄悄获取路由器的访问权限，用一些脚本滥用它，然后只需等到您重启路由器，而您甚至不知道当时正在接受入侵者请求的更改——您只能更新模式三次。计数器会跟踪已进行多少次更新尝试，并禁止后续更新。只有管理员断电重启，或在看到模式设置更新尝试警告时按下按钮（与接受任何更新时相同），该计数器才会重置。

```ros
[admin@MikroTik] > /system/device-mode/update container=yes 
  update: too many unsuccessful attempts, turn off power or reboot by pressing reset or mode button in 4m55s to reset attempt-count
```

如果 update 命令指定了任何模式参数，则该更新会替换整个 Device-mode 配置。在这种情况下，除该命令指定的设置外，所有按功能设置都将丢失。例如：

```ros
[admin@MikroTik] > /system/device-mode/update mode=home email=yes fetch=yes
[admin@MikroTik] > /system/device-mode/print config
   mode: home
  fetch: yes
  email: yes
[admin@MikroTik] > /system/device-mode/update mode=advanced sniffer=no
-- reboot --
[admin@MikroTik] > /system/device-mode/print config
     mode: advanced
  sniffer: no

```

可以看到，`fetch` = yes 和 `email` = yes 缺失，因为它们已被模式更改覆盖。但是，仅指定按功能设置时，只会更改这些设置：

```ros
[admin@MikroTik] > /system/device-mode/update hotspot=no
-- reboot --
[admin@MikroTik] > /system/device-mode/print config
     mode: advanced
  sniffer: no
  hotspot: no
```

如果功能已禁用，交互式命令会显示错误消息：

```ros
[admin@MikroTik] > /system/device-mode/print config
     mode: advanced
  sniffer: no
  hotspot: no
[admin@MikroTik] > /tool/sniffer/quick 
failure: not allowed by device-mode
```

不过，可以为已禁用的功能添加配置，但 device-mode 中会有一条注释显示该已禁用的功能：

```ros
[admin@MikroTik] > /ip/hotspot/add interface=ether1 
[admin@MikroTik] > /ip/hotspot/print 
Flags: X, S - HTTPS
Columns: NAME, INTERFACE, PROFILE, IDLE-TIMEOUT
#   NAME      INTERFACE  PROFILE  IDLE-TIMEOUT
;;; inactivated, not allowed by device-mode
0 X hotspot1  ether1     default  5m          
```

## 使用 Netinstall 或 FlashFig 更改 device-mode 设置 {#changing-device-mode-settings-using-netinstall-or-flashfig}

从 RouterOS 7.22 起，可以配置 **device-mode**、**protected-routerboot** 及其他设置。

详情请参阅 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 和 [FlashFig](/docs/management-tools/flashfig) 文档。

## 可用的 device-mode 模式 {#available-device-mode-modes}

可配置的 device mode 共有四种（默认为 *advanced*），每种模式在使用时都有一组不被允许的功能。没有任何模式会启用全部功能 —— 即使已启用 *advanced* 模式，某些功能仍需单独启用。ROSE device-mode 与 advanced 模式非常相似，但它面向 RDS 及类似设备，提供更广泛的磁盘使用选项，并支持出厂即安装 Container。各功能具体控制什么，详见下表。如下表所示，**traffic-gen**、**container**、**partitions** 和 **routerboard** 功能始终处于禁用状态，除非管理员用户专门启用。

| 功能/属性 | 操作/不可用的菜单 | Home | Basic | Advanced | ROSE |
| :-- | :-- | :-- | :-- | :-- | :-- |
| [**Bandwidth Test**](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) | `/tool/bandwidth-test`, `/tool/bandwidth-server`, `/tool/speed-test` | 否 | 否 | 是 | 是 |
| [**Containers**](/docs/containers) | 所有 Container 功能。 | 否 | 否 | 否 | 是 |
| [**Email**](/docs/system-information-and-utilities/e-mail) | `/tool/e-mail` | 否 | 是 | 是 | 是 |
| [**Fetch**](/docs/system-information-and-utilities/fetch) | `/tool/fetch` | 否 | 是 | 是 | 是 |
| [**Hotspot**](/docs/authentication-authorization-accounting/hotspot-captive-portal) | `/ip/hotspot` | 否 | 否 | 是 | 是 |
| **安装任意版本** | RouterOS 将不再允许安装低于 **allowed-versions** 列表的版本。 | 否 | 否 | 否 | 否 |
| [**IPsec**](/docs/virtual-private-networks/ipsec) | `/ip/ipsec` | 是 | 是 | 是 | 是 |
| [**L2TP**](/docs/virtual-private-networks/l2tp) | `/interface/l2tp-server`, `/interface/l2tp-client` | 是 | 是 | 是 | 是 |
| [**Partitions**](/docs/system-information-and-utilities/partitions) | `/partitions` —— 不允许更改分区数量。如果路由器无法启动，仍可引导进入其他分区。崩溃恢复不受限制。 | 否 | 否 | 否 | 否 |
| [**PPTP**](/docs/virtual-private-networks/pptp) | `/interface/pptp-server`, `/interface/pptp-client` | 是 | 是 | 是 | 是 |
| [**Proxy**](/docs/network-management/proxy/web-proxy) | `/ip/proxy` | 否 | 否 | 是 | 是 |
| [**RoMon**](/docs/management-tools/romon) | `/tool/romon` | 否 | 是 | 是 | 是 |
| [**Routerboard Settings**](/docs/hardware/routerboard) | `/system/routerboard/settings`（auto-upgrade 选项除外） | 否 | 否 | 否 | 否 |
| [**Scheduler**](/docs/system-information-and-utilities/scheduler) | `/system/scheduler` | 否 | 是 | 是 | 是 |
| [**SMB**](/docs/storage/smb) | `/ip/smb` | 是 | 是 | 是 | 是 |
| [**Sniffer**](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) | `/tool/sniffer` | 否 | 是 | 是 | 是 |
| [**SOCKS Proxy**](/docs/network-management/socks) | `/ip/socks` | 否 | 否 | 是 | 是 |
| [**Traffic Generator**](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) | `/tool/traffic-generator`, `/tool/flood-ping`, `/tool/ping-speed` | 否 | 否 | 否 | 否 |
| [**ZeroTier**](/docs/virtual-private-networks/zerotier) | `/zerotier` | 否 | 否 | 是 | 是 |

可以对可用功能进行更具体的控制。device-mode 控制的每个功能都可以单独开启或关闭。

例如，**scheduler** 不允许在 `/system/scheduler` 中执行任何操作。所使用的 device-mode 会禁用所有列出的功能，例如，如果使用的是 **mode**=home，但你的设置需要 **zerotier**，则需要执行 device-mode 更新 `/system/device-mode/update` zerotier=yes，并且需要物理接触设备以按下按钮或切断电源。

## 允许的版本 {#allowed-versions}

Device mode 的参数列表中包含一个名为 **allowed-versions** 的参数。该参数是一个版本列表，其中的版本被 MikroTik 视为安全，且不包含攻击者可利用的严重漏洞。

该设置不依赖于已安装的 RouterOS 版本，而是作为独立的防护层起作用，防止攻击者逐步降级版本，以触及已知存在漏洞的 RouterOS 发行版。将 RouterOS 升级到提供较新 **allowed-versions** 列表的版本时，最旧的列表将被覆盖。如果降级 RouterOS，**allowed-versions** 列表不会改变，并将保持为最新列表。如果 device-mode **install-any-version** 已启用，则忽略该列表。

## 标记状态 {#flagged-status}

借助 device-mode 功能，RouterOS 可以在系统启动时分析整个配置，以确定是否存在未经授权访问路由器的迹象。如果检测到可疑配置，该配置将被禁用，并将 **flagged** 参数设置为 *yes*。此时设备处于 flagged 状态，并会强制执行某些限制。

```ros
[admin@MikroTik] > /system/device-mode/print 
     mode: advanced
  flagged: yes
...
```

如果系统处于该 flagged 状态，当前配置仍可正常工作，但无法执行以下操作：

- bandwidth-test、traffic-generator 和 sniffer
- 对以下项执行启用或创建新条目的配置操作（仍可禁用或删除这些条目）：system scheduler、SOCKS proxy、PPTP、L2TP、IPsec、proxy 和 SMB。

当路由器处于 flagged 状态时执行上述操作，将收到错误消息：

```ros
[admin@MikroTik] > /tool/sniffer/quick 
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
[admin@MikroTik] > /int l2tp-client/add connect-to=1.1.1.1 user=user
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
```

要退出被标记状态，必须执行命令 `/system/device-mode/update flagged=no`。系统会要求你按下按钮，或执行硬重启（物理断电，或对虚拟机执行硬重启）。

**重要！** 尽管系统已禁用触发被标记状态的看似恶意规则，但在退出被标记状态之前，务必检查整个配置中是否存在其他未知项。如果系统已被标记，请假定系统已遭入侵，并在重新启用系统前对所有设置进行全面审计。完成审计后，请更改所有系统密码，并升级到最新 RouterOS 版本。

:::warning
从 RouterOS 7.17 版本开始，Device-mode 会限制双启动设备的 SwOS/RouterOS 切换。要启用该功能：`/system/device-mode/update` routerboard=yes
:::
