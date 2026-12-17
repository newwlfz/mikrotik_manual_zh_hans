---
title: "Device mode"
description: 'The device-mode feature restricts router access and limits configuration options to enhance security, available in advanced, home, basic, or ros modes depending on device type and RouterOS version. Changes require physical confirmation via power cycle or button press, with limited update attempts to prevent unauthorized mode changes.'
tags:
  - 'device-mode'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/device-mode
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:43:47.904Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

## Changing device-mode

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

There are four device modes available for configuration (*advanced* is the default), each mode has a subset of features that are not allowed when it is used. No mode has all features enabled — certain features need to be enabled even when you have *advanced* mode enabled. ROSE device-mode is very similar to advanced mode, but it is made for RDS and similar devices with a wider option to use disks, supporting container installations from the factory. See the table below for more details about what each feature controls. As the table below shows, **traffic-gen**, **container**, **partitions**, and **routerboard** features are always disabled, unless specifically enabled by the admin user.

| Feature / Property | Actions/unavailable menus | Home | Basic | Advanced | ROSE |
| :-- | :-- | :-- | :-- | :-- | :-- |
| [**Bandwidth Test**](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) | `/tool/bandwidth-test`, `/tool/bandwidth-server`, `/tool/speed-test` | No | No | Yes | Yes |
| [**Containers**](/docs/containers) | All container functionality. | No | No | No | Yes |
| [**Email**](/docs/system-information-and-utilities/e-mail) | `/tool/e-mail` | No | Yes | Yes | Yes |
| [**Fetch**](/docs/system-information-and-utilities/fetch) | `/tool/fetch` | No | Yes | Yes | Yes |
| [**Hotspot**](/docs/authentication-authorization-accounting/hotspot-captive-portal) | `/ip/hotspot` | No | No | Yes | Yes |
| **Install Any Version** | RouterOS will no longer allow installation of versions below the **allowed-versions** list. | No | No | No | No |
| [**IPsec**](/docs/virtual-private-networks/ipsec) | `/ip/ipsec` | Yes | Yes | Yes | Yes |
| [**L2TP**](/docs/virtual-private-networks/l2tp) | `/interface/l2tp-server`, `/interface/l2tp-client` | Yes | Yes | Yes | Yes |
| [**Partitions**](/docs/system-information-and-utilities/partitions) | `/partitions` — does not allow changing the count of partitions. If your router is unable to boot, it will still be able to boot into your other partitions. No restriction for crash recovery. | No | No | No | No |
| [**PPTP**](/docs/virtual-private-networks/pptp) | `/interface/pptp-server`, `/interface/pptp-client` | Yes | Yes | Yes | Yes |
| [**Proxy**](/docs/network-management/proxy/web-proxy) | `/ip/proxy` | No | No | Yes | Yes |
| [**RoMon**](/docs/management-tools/romon) | `/tool/romon` | No | Yes | Yes | Yes |
| [**Routerboard Settings**](/docs/hardware/routerboard) | `/system/routerboard/settings` (except auto-upgrade option) | No | No | No | No |
| [**Scheduler**](/docs/system-information-and-utilities/scheduler) | `/system/scheduler` | No | Yes | Yes | Yes |
| [**SMB**](/docs/storage/smb) | `/ip/smb` | Yes | Yes | Yes | Yes |
| [**Sniffer**](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) | `/tool/sniffer` | No | Yes | Yes | Yes |
| [**SOCKS Proxy**](/docs/network-management/socks) | `/ip/socks` | No | No | Yes | Yes |
| [**Traffic Generator**](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) | `/tool/traffic-generator`, `/tool/flood-ping`, `/tool/ping-speed` | No | No | No | No |
| [**ZeroTier**](/docs/virtual-private-networks/zerotier) | `/zerotier` | No | No | Yes | Yes |

More specific control over the available features is possible. Each of the features controlled by device-mode can be specifically turned on or off.

For instance, **scheduler** won't allow performing any action in `/system/scheduler`. The used device-mode disables all listed features, for instance, if **mode**=home is used, but **zerotier** is required for your setup, a device-mode update `/system/device-mode/update` zerotier=yes will be required with physical access to the device to push the button or cut the power.

## Allowed versions

Device mode lists in its parameters an argument called **allowed-versions**. This is a list of versions which MikroTik considers as secure and which do not include any serious vulnerabilities that an attacker could exploit.

This setting does not depend on the installed RouterOS version and works as a separate protection layer, to prevent an attacker from downgrading the version step-by-step to reach a known vulnerable RouterOS release. When you upgrade RouterOS to a release where a newer **allowed-versions** list is available, the oldest list will be overwritten. If you downgrade RouterOS, the **allowed-versions** list will not change and will remain updated to the latest list. The list is ignored if device-mode **install-any-version** is enabled.

## Flagged status

Along with the device-mode feature, RouterOS can analyze the whole configuration at system startup, to determine if there are any signs of unauthorized access to your router. If suspicious configuration is detected, it will be disabled and the **flagged** parameter will be set to *yes*. The device now has a flagged state and enforces certain limitations.

```ros
[admin@MikroTik] > /system/device-mode/print 
     mode: advanced
  flagged: yes
...
```

If the system has this flagged status, the current configuration works, but it is not possible to perform the following actions:

- bandwidth-test, traffic-generator, and sniffer
- Configuration actions that enable or create new entries (it will still be possible to disable or delete them) for: system scheduler, SOCKS proxy, PPTP, L2TP, IPsec, proxy, and SMB.

When performing the aforementioned actions while the router has the flagged state, you will receive an error message:

```ros
[admin@MikroTik] > /tool/sniffer/quick 
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
[admin@MikroTik] > /int l2tp-client/add connect-to=1.1.1.1 user=user
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
```

To exit the flagged state, you must perform the command `/system/device-mode/update flagged=no`. The system will ask you to either press a button, or issue a hard reboot (cut power physically or do a hard reboot of the virtual machine).

**Important!** Although the system has disabled any malicious-looking rules that triggered the flagged state, it is crucial to inspect all of your configuration for other unknown things before exiting the flagged state. If your system has been flagged, assume that your system has been compromised and do a full audit of all settings before re-enabling the system for use. After completing the audit, change all the system passwords and upgrade to the latest RouterOS version.

:::warning
Starting from RouterOS version 7.17, device-mode restricts SwOS/RouterOS transition for dual-boot devices. To enable it: `/system/device-mode/update` routerboard=yes
:::
