---
title: "Device-mode"
description: 'The device-mode feature restricts router access and limits configuration options to enhance security, available in advanced, home, basic, or ros modes depending on device type and RouterOS version. Changes require physical confirmation via power cycle or button press, with limited update attempts to prevent unauthorized mode changes.'
tags:
  - 'device-mode'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/device-mode
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T22:07:17.937Z"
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

There are four device modes available for configuration (mode=advanced is the default one), each mode has a subset of features that are not allowed when it is used. Note that there is no mode that has all features enabled. Certain features need to be enabled even if you have "advanced" mode enabled. ROSE device-mode is very similar to advanced mode, but it is made for RDS and similar devices with a wider option to use disks, therefore supporting container installations from the factory. See section "Feature clarification" for more details about what each option means. So, as per the below table it can be seen that "traffic-gen, container, partitions, routerboard" features are always disabled, unless specifically enabled by the admin user.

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

## List of available properties

| Property | Description |
| :-- | :-- |
| **scheduler, socks, fetch, pptp, l2tp, bandwidth-test, traffic-gen, sniffer, ipsec, romon, proxy, hotspot, smb, email, zerotier, container, install-any-version****, partitions, routerboard** (*yes \| no*) | The list of available features, which can be controlled with the **device-mode** option. See section "Feature clarification" for more details about what each option means. |
| **activation-timeout** (default: **5m**); | The reset button or power off activation timeout can be set in the range 00:00:10 .. 1d00:00:00. If the reset button is not pressed (or cold reboot is not performed) during this interval, the update will be canceled. |
| **flagging-enabled** (*yes \| no*; Default: **yes**) | The device will perform configuration analysis and if traces of suspicious code are found, flagged mode will be triggered, setting **flagged=yes**, enabling restrictions described in the **flagged=yes**. See the "[Flagged status](/docs/system-information-and-utilities/device-mode#flagged-status)" paragraph. |
| **flagged** (*yes \| no*; Default: **no**) | RouterOS employs various mechanisms to detect tampering with its system files. If the system has detected unauthorized access to RouterOS, the status "flagged" is set to yes. If "flagged" is set to yes, for your safety, certain limitations are put in place. See the chapter below for more information. |
| **mode:** (basic, home, advanced, ros; default: **advanced**); | Allows choosing from available modes that will limit device functionality. By default, <strong>advanced</strong> mode allows options except<strong>traffic-gen, container, partitions,</strong><strong>install-any-version</strong>**, routerboard.** So to use these features, you will need to turn it on by performing a device-mode update. <br/> By default, <strong>home</strong> mode disables the following features: <strong>scheduler, socks, fetch, bandwidth-test, traffic-gen, sniffer, romon, proxy, hotspot, email, zerotier, container,</strong><strong>install-any-version</strong>**, partitions, routerboard.** |

More specific control over the available features is possible. Each of the features controlled by device-mode can be specifically turned on or off.

For instance **scheduler** won't allow performing any action in the `/system/scheduler`. The used device-mode disables all listed features, for instance, if **mode**=home is used, but **zerotier** is required for your setup, a device-mode update `/system/device-mode/update` zerotier=yes will be required with physical access to the device to push the button or cut the power.

#### Advanced example of changing device-mode

```ros
[admin@MikroTik] > /system/device-mode/update mode=home email=yes
[admin@MikroTik] > /system/device-mode/update mode=advanced zerotier=no
```

If the update command specifies any of the mode parameters, this update replaces the entire device-mode configuration. In this case, all "per-feature" settings will be lost, except those specified with this command. For instance:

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

We see that fetch = yes and email = yes are missing, as they were overridden with the mode change. However, specifying only "per-feature" settings will change only those:

```ros
[admin@MikroTik] > /system/device-mode/update hotspot=no
-- reboot --
[admin@MikroTik] > /system/device-mode/print config
     mode: advanced
  sniffer: no
  hotspot: no
```

If the feature is disabled, an error message is displayed for interactive commands:

```ros
[admin@MikroTik] > /system/device-mode/print config
     mode: advanced
  sniffer: no
  hotspot: no
[admin@MikroTik] > /tool/sniffer/quick 
failure: not allowed by device-mode
```

However, it is possible to add the configuration to a disabled feature, but there will be a comment showing the disabled feature in the device-mode:

```ros
[admin@MikroTik] > /ip/hotspot/add interface=ether1 
[admin@MikroTik] > /ip/hotspot/print 
Flags: X, S - HTTPS
Columns: NAME, INTERFACE, PROFILE, IDLE-TIMEOUT
#   NAME      INTERFACE  PROFILE  IDLE-TIMEOUT
;;; inactivated, not allowed by device-mode
0 X hotspot1  ether1     default  5m          
```

## Feature clarification

| Feature | Clarification of which menus become unavailable to change |
| :-- | :-- |
| [bandwidth-test](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) | <em><code>/tool/bandwidth-test</code></em><em><code>/tool/bandwidth-server</code></em><br/><em><code>/tool/speed-test</code></em> |
| [routerboard](/docs/hardware/routerboard) | *`/system/routerboard/settings`* (except auto-upgrade option) |
| [container](/docs/containers) | all container functionality |
| install-any-version | RouterOS will no longer allow you to install RouterOS version below versions listed under the "allowed-versions" attribute. |
| [email](/docs/system-information-and-utilities/e-mail) | *`/tool/e-mail`* |
| [fetch](/docs/system-information-and-utilities/fetch) | *`/tool/fetch`* |
| [hotspot](/docs/authentication-authorization-accounting/hotspot-captive-portal) | *`/ip/hotspot`* |
| [ipsec](/docs/virtual-private-networks/ipsec) | *`/ip/ipsec`* |
| [l2tp](/docs/virtual-private-networks/l2tp) | <em><code>/interface/l2tp-server</code></em><br/><em><code>/interface/l2tp-client</code></em> |
| [partitions](/docs/system-information-and-utilities/partitions) | <em>/partitions</em><br/> does not allow changing the count of partitions. If your router is unable to boot, it will still be able to boot into your other partitions. No restriction for crash recovery. |
| [pptp](/docs/virtual-private-networks/pptp) | <em><code>/interface/pptp-server</code></em><br/><em><code>/interface/pptp-client</code></em> |
| [proxy](/docs/network-management/proxy) | *`/ip/proxy`* |
| [romon](/docs/management-tools/romon) | *`/tool/romon`* |
| [scheduler](/docs/system-information-and-utilities/scheduler) | *`/system/scheduler`* |
| [smb](/docs/storage/smb) | *`/ip/smb`* |
| [sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) | *`/tool/sniffer`* |
| [socks](/docs/network-management/socks) | *`/ip/socks`* |
| [traffic-gen](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) | <em><code>/tool/traffic-generator</code></em><br/><em><code>/tool/flood-ping</code></em><br/><em><code>/tool/ping-speed</code></em> |
| [zerotier](/docs/virtual-private-networks/zerotier) | */zerotier* |

## Allowed versions

Device mode lists in its parameters an argument called "allowed-versions". This is a list of versions which MikroTik considers as secure and which do not include any serious vulnerabilities which could be used by an attacker.
  
This setting does not depend on the installed RouterOS version and works as a separate protection layer, in order to disallow an attacker to downgrade version step-by-step to reach any known vulnerable RouterOS release. When you upgrade RouterOS to a release where a newer "allowed-versions" list is available, the oldest list will be overwritten. If you downgrade RouterOS, "allowed-versions" list will not change and will remain updated to the latest list. The list is ignored, if device-mode "install-any-version" is enabled.

## Flagged status

Along with the device-mode feature, RouterOS now can analyze the whole configuration at system startup, to determine if there are any signs of unauthorized access to your router. If suspicious configuration is detected, the suspicious configuration will be disabled and the **flagged** parameter will be set to "yes". The device now has a Flagged state and enforces certain limitations.

```ros
[admin@MikroTik] > /system/device-mode/print 
     mode: advanced
  flagged: yes
...
```

If the system has this flagged status, the current configuration works, but it is not possible to perform the following actions:
  
bandwidth-test, traffic-generator, sniffer, as well as configuration actions that enable or create new configuration entries (it will still be possible to disable or delete them) for the following programs: *system scheduler, SOCKS proxy, pptp, l2tp, ipsec, proxy, smb*.  
  
When performing the aforementioned actions while the router has the flagged state, you will receive an error message:

```ros
[admin@MikroTik] > /tool/sniffer/quick 
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
[admin@MikroTik] > /int l2tp-client/add connect-to=1.1.1.1 user=user
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
```

To exit the flagged state, you must perform the command "/system/device-mode/update flagged=no". The system will ask you to either press a button, or issue a hard reboot (cut power physically or do a hard reboot of the virtual machine).
  
**Important!** Although the system has disabled any malicious looking rules, which triggered the flagged state, it is crucial to inspect all of your configuration for other unknown things, before exiting the flagged state. If your system has been flagged, assume that your system has been compromised and do a full audit of all settings before re-enabling the system for use. After completing the audit, change all the system passwords and upgrade to the latest RouterOS version.

:::warning
Starting from RouterOS version 7.17, device-mode restricts SwOS/RouterOS transition for dual-boot; in order to enable: `/system/device-mode/update` routerboard=yes
:::
