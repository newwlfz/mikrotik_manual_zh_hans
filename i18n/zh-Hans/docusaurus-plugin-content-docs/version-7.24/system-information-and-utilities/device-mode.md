---
title: "Device-mode"
description: "Device-mode 功能可限制对路由器的访问并限制配置选项，以增强安全性；根据设备类型和 RouterOS 版本，可使用 advanced、home、basic 或 ros 模式。更改模式需要通过断电重启或按下按钮进行物理确认，且更新尝试次数有限，以防止未经授权的模式更改。"
tags:
  - 'device-mode'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/device-mode
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T23:10:54.023Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 描述 {#description}

**device-mode** 是一项功能，用于对设备设置特定限制，或限制对特定配置选项的访问。它有助于保护您的路由器和网络，防止攻击者获得未经授权的访问并将其用作攻击其他网络的网关。

可用的 device-mode 包括 *advanced*、*home*、*basic* 和 *ros*。Device-mode 配置在路由器上出厂预装（适用于搭载 MikroTik RouterOS v7.17 或更高版本的设备）。CCR 和 1100 系列设备配置为 *Advanced*（原称 *enterprise*）模式，家庭路由器配置为 *home* 模式，其他任何类型的设备配置为 basic 模式。对于运行低于 RouterOS 7.17 版本的设备，所有设备均使用 *advanced/enterprise* 模式。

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

已获授权的 RouterOS 用户可更改 device-mode，但更改它需要对设备进行物理访问。更改 device-mode 后，您需要确认更改：按下设备本身的按钮，或执行“冷重启”（即拔掉电源）。确认更改后，无论采用哪种确认方式，**设备都将重启**！

## 更改 device-mode 的模式 {#changing-mode-of-device-mode}

```ros
[admin@MikroTik] > /system/device-mode/update mode=home 
  update: please activate by turning power off or pressing reset or mode button 
          in 5m00s
-- [Q quit|D dump|C-z pause]
```

如果在指定时间内未执行断电或按键操作，模式更改将被取消。如果并行运行了另一条更新命令，则两者都会被取消。

:::danger
有些 EOL 产品不会通过按下复位按钮来“确认”模式更改。这些路由器只能通过断电重启来确认模式更改。
:::

为防止攻击者悄悄获取路由器访问权限、用一些脚本滥用设备，并只是等待您重启路由器，而您甚至不知道当时正在接受某个入侵者请求的更改，您只能“更新”模式三次。有一个计数器会统计已进行多少次更新尝试，并在达到上限后不再允许任何更新。只有管理员对路由器执行断电重启，或在模式设置更新尝试时看到此类警告后按下按钮（与接受任何更新时相同），才能重置该计数器。

## 使用 Netinstall 或 FlashFig 更改 device-mode 设置 {#changing-device-mode-settings-using-netinstall-or-flashfig}

从 RouterOS 7.22 开始，可以配置 **device‑mode**、**protected‑routerboot** 及其他设置。

详情请参阅 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 和 [FlashFig](/docs/management-tools/flashfig) 文档。

## Enabling device-mode feature

```ros
[admin@MikroTik] > /system/device-mode/update container=yes 
  update: too many unsuccessful attempts, turn off power or reboot by pressing reset or mode button in 4m55s to reset attempt-count
```

以下命令可在 /**system/device-mode** 菜单中使用：

| 属性 | 说明 |
| :-- | :-- |
| get | 返回一个值，可将其赋给变量或打印到屏幕上。 |
| print | 显示当前的活动模式及其属性。 |
| update | 将更改应用到指定的属性，详见下文。 |

## 可用的 device-mode 模式 {#available-device-mode-modes}

共有四种可用于配置的设备模式（mode=advanced 为默认模式），每种模式都有一组在使用时不允许的功能。请注意，没有任何一种模式会启用所有功能。即使已启用“advanced”模式，某些功能仍需启用。ROSE device-mode 与 advanced 模式非常相似，但它是为 RDS 及类似设备而设计的，这类设备具有更广泛的磁盘使用选项，因此出厂即支持 container 安装。有关各选项含义的更多详细信息，请参阅“功能说明”一节。因此，从下表可以看出，“traffic-gen、container、partitions、routerboard”功能始终处于禁用状态，除非管理员用户明确启用。

| **功能 / 属性** | **Home** | **Basic** | **Advanced** | **ROSE** |
| :-- | :-- | :-- | :-- | :-- |
| **Bandwidth Test** (/tool/bandwidth-test) | No | No | Yes | Yes |
| **Containers** (/container) | No | No | No | Yes |
| **Email** (/tool/e-mail) | No | Yes | Yes | Yes |
| **Fetch** (/tool/fetch) | No | Yes | Yes | Yes |
| **Hotspot** (/ip/hotspot) | No | No | Yes | Yes |
| **Install Any Version** (`install-any-version`) | No | No | No | No |
| **IPsec** (/ip/ipsec) | Yes | Yes | Yes | Yes |
| **L2TP** (/interface/l2tp) | Yes | Yes | Yes | Yes |
| **Partitions** (/`partitions`) | No | No | No | No |
| **PPTP** (/interface/pptp) | Yes | Yes | Yes | Yes |
| **Proxy** (/ip/proxy) | No | No | Yes | Yes |
| **RoMon** (/tool/romon) | No | Yes | Yes | Yes |
| **Routerboard Settings** (/system/routerboard) | No | No | No | No |
| **Scheduler** (`scheduler`) | No | Yes | Yes | Yes |
| **SMB** (/ip/smb) | Yes | Yes | Yes | Yes |
| **Sniffer** (/tool/sniffer) | No | Yes | Yes | Yes |
| **SOCKS Proxy** (/ip/socks) | No | No | Yes | Yes |
| **Traffic Generator** (/tool/traffic-gen) | No | No | No | No |
| **ZeroTier** (`zerotier`) | No | No | Yes | Yes |

## 可用属性列表 {#list-of-available-properties}

| 属性 | 说明 |
| :-- | :-- |
| **scheduler, socks, fetch, pptp, l2tp, bandwidth-test, traffic-gen, sniffer, ipsec, romon, proxy, hotspot, smb, email, zerotier, container, install-any-version****, partitions, routerboard** (*yes \| no*) | 可用功能列表，可通过 **device-mode** 选项进行控制。有关各选项含义的更多详细信息，请参阅“功能说明”一节。 |
| **activation-timeout** (default: **5m**); | 复位按钮或关机激活超时可设置为 00:00:10 .. 1d00:00:00 范围内的值。如果在此时间间隔内未按下复位按钮（或未执行冷重启），则更新将被取消。 |
| **flagging-enabled** (*yes \| no*; Default: **yes**) | 设备将执行配置分析；如果发现可疑代码的痕迹，将触发 flagged 模式，设置 **flagged=yes**，并启用 **flagged=yes** 中所述的限制。请参阅“[已标记状态](/docs/system-information-and-utilities/device-mode#flagged-status)”段落。 |
| **flagged** (*yes \| no*; Default: **no**) | RouterOS 采用多种机制来检测其系统文件是否被篡改。如果系统检测到对 RouterOS 的未经授权访问，状态“flagged”将设置为 yes。如果“flagged”设置为 yes，为保障安全，将实施某些限制。详情请参阅下文。 |
| **mode:** (basic, home, advanced, ros; default: **advanced**); | 允许从可用模式中进行选择，这些模式将限制设备功能。默认情况下，<strong>advanced</strong> 模式允许除 <strong>traffic-gen, container, partitions,</strong><strong>install-any-version</strong>**, routerboard.** 之外的选项。因此，要使用这些功能，需要通过执行 device-mode 更新来启用它们。<br/> 默认情况下，<strong>home</strong> 模式禁用以下功能：<strong>scheduler, socks, fetch, bandwidth-test, traffic-gen, sniffer, romon, proxy, hotspot, email, zerotier, container,</strong><strong>install-any-version</strong>**, partitions, routerboard.** |

可以对可用功能进行更具体的控制。device-mode 控制的每个功能都可以单独开启或关闭。

例如，**scheduler** 不允许在 `/system/scheduler` 中执行任何操作。所使用的 device-mode 会禁用所有列出的功能，例如，如果使用 **mode**=home，但你的设置需要 **zerotier**，则需要通过物理接触设备来按下按钮或切断电源，以完成 device-mode 更新 `/system/device-mode/update` zerotier=yes。

#### 更改 device-mode 的高级示例 {#advanced-example-of-changing-device-mode}

```ros
[admin@MikroTik] > /system/device-mode/update mode=home email=yes
[admin@MikroTik] > /system/device-mode/update mode=advanced zerotier=no
```

如果 update 命令指定了任何 mode 参数，则此更新将替换整个 device-mode 配置。在这种情况下，除该命令指定的设置外，所有“per-feature”设置都将丢失。例如：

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

可以看到，fetch = yes 和 email = yes 缺失，因为它们被 mode 的更改覆盖了。但是，仅指定“per-feature”设置时，只会更改这些设置：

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

不过，仍可将配置添加到已禁用的功能，但 device-mode 中会显示一条注释，指明该功能已禁用：

```ros
[admin@MikroTik] > /ip/hotspot/add interface=ether1 
[admin@MikroTik] > /ip/hotspot/print 
Flags: X, S - HTTPS
Columns: NAME, INTERFACE, PROFILE, IDLE-TIMEOUT
#   NAME      INTERFACE  PROFILE  IDLE-TIMEOUT
;;; inactivated, not allowed by device-mode
0 X hotspot1  ether1     default  5m          
```

## 功能说明 {#feature-clarification}

| 功能 | 关于哪些菜单将不可更改的说明 |
| :-- | :-- |
| [bandwidth-test](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) | <em><code>/tool/bandwidth-test</code></em><em><code>/tool/bandwidth-server</code></em><br/><em><code>/tool/speed-test</code></em> |
| [routerboard](/docs/hardware/routerboard) | *`/system/routerboard/settings`*（auto-upgrade 选项除外） |
| [container](/docs/containers) | 所有 Container 功能 |
| install-any-version | RouterOS 将不再允许安装低于“allowed-versions”属性所列版本的 RouterOS 版本。 |
| [email](/docs/system-information-and-utilities/e-mail) | *`/tool/e-mail`* |
| [fetch](/docs/system-information-and-utilities/fetch) | *`/tool/fetch`* |
| [hotspot](/docs/authentication-authorization-accounting/hotspot-captive-portal) | *`/ip/hotspot`* |
| [ipsec](/docs/virtual-private-networks/ipsec) | *`/ip/ipsec`* |
| [l2tp](/docs/virtual-private-networks/l2tp) | <em><code>/interface/l2tp-server</code></em><br/><em><code>/interface/l2tp-client</code></em> |
| [partitions](/docs/system-information-and-utilities/partitions) | <em>/partitions</em><br/> 不允许更改分区数量。如果路由器无法启动，仍可启动到其他分区。崩溃恢复不受限制。 |
| [pptp](/docs/virtual-private-networks/pptp) | <em><code>/interface/pptp-server</code></em><br/><em><code>/interface/pptp-client</code></em> |
| [proxy](/docs/network-management/proxy) | *`/ip/proxy`* |
| [romon](/docs/management-tools/romon) | *`/tool/romon`* |
| [scheduler](/docs/system-information-and-utilities/scheduler) | *`/system/scheduler`* |
| [smb](/docs/storage/smb) | *`/ip/smb`* |
| [sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) | *`/tool/sniffer`* |
| [socks](/docs/network-management/socks) | *`/ip/socks`* |
| [traffic-gen](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) | <em><code>/tool/traffic-generator</code></em><br/><em><code>/tool/flood-ping</code></em><br/><em><code>/tool/ping-speed</code></em> |
| [zerotier](/docs/virtual-private-networks/zerotier) | */zerotier* |

## 允许的版本 {#allowed-versions}

Device mode 的参数列表中包含一个名为“allowed-versions”的参数。该列表由 MikroTik 认为安全、且不包含任何可被攻击者利用的严重漏洞的版本组成。
  
此设置不依赖于已安装的 RouterOS 版本，而是作为单独的保护层运行，以防止攻击者逐步降级版本，从而触达任何已知存在漏洞的 RouterOS 版本。当您将 RouterOS 升级到提供较新“allowed-versions”列表的版本时，最旧的列表将被覆盖。如果降级 RouterOS，“allowed-versions”列表不会改变，并会保持为最新列表。如果 device-mode 的“install-any-version”已启用，则忽略该列表。

## 标记状态 {#flagged-status}

除 device-mode 功能外，RouterOS 现在还可在系统启动时分析整个配置，以确定是否存在任何未经授权访问路由器的迹象。如果检测到可疑配置，该可疑配置将被禁用，并将 **flagged** 参数设置为“yes”。设备现在具有 Flagged 状态，并会实施某些限制。

```ros
[admin@MikroTik] > /system/device-mode/print 
     mode: advanced
  flagged: yes
...
```

如果系统处于该 flagged 状态，当前配置仍可正常工作，但无法执行以下操作：
  
bandwidth-test、traffic-generator、sniffer，以及为以下程序启用或创建新配置项的操作（仍可禁用或删除这些配置项）：*system scheduler、SOCKS proxy、pptp、l2tp、ipsec、proxy、smb*。  
  
当路由器处于 flagged 状态时执行上述操作，将收到错误消息：

```ros
[admin@MikroTik] > /tool/sniffer/quick 
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
[admin@MikroTik] > /int l2tp-client/add connect-to=1.1.1.1 user=user
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
```

要退出 flagged 状态，必须执行命令“/system/device-mode/update flagged=no”。系统将要求您按下按钮，或执行硬重启（物理断开电源，或对虚拟机执行硬重启）。
  
**重要！** 尽管系统已禁用所有看似恶意的规则（这些规则触发了 flagged 状态），但在退出 flagged 状态之前，务必检查整个配置中是否存在其他未知内容。如果系统已被标记为 flagged，请假定系统已遭入侵，并在重新启用系统投入使用之前对所有设置进行全面审计。完成审计后，更改所有系统密码，并升级到最新的 RouterOS 版本。

:::warning
从 RouterOS 7.17 版本开始，device-mode 会限制双系统的 SwOS/RouterOS 切换；如需启用：`/system/device-mode/update` routerboard=yes
:::
