---
sidebar_key: "wired-connections/pwr-line"
sidebar_position: 3
title: "PWR Line"
description: "PWR-Line 页面介绍 MikroTik RouterOS 中利用 HomePlug AV 标准在电力线上实现类似以太网连接的设备，详细说明 ARP 模式、带宽限制等接口属性，以及用于 network-key 管理和设备配对的配置命令。"
tags:
  - 'pwr-line'
  - 'arp'
  - 'mac-address'
source: https://manual.mikrotik.com/docs/wired-connections/pwr-line
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:40:13.013Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

PWR-Line 系列设备支持在受支持的设备之间通过普通电力线实现类似以太网的连接。当接入同一电路时，PWR-Line 设备将使用 HomePlug AV 标准建立连接。

## 属性 {#properties}

|  |  |
| :-- | :-- |
| **arp** (*disabled \| enabled \| proxy-arp \| reply-only*; 默认：**enabled**) | ARP 模式：<ul><li>disabled - 接口不使用 ARP</li><li>enabled - 接口使用 ARP</li><li>proxy-arp - 接口使用 ARP 代理功能</li><li>reply-only - 接口仅应答来自匹配 IP 地址/MAC 地址组合的请求，这些组合已作为静态条目录入 <code>/ip/arp</code> 表中。动态条目不会自动存储到 ARP 表中。因此，为使通信成功，必须已存在有效的静态条目。</li></ul> |
| **arp-accept** (*yes \| no*; 默认：**no**) | 定义接受来自尚未存在于 ARP 表中的设备的免费 ARP（GARP）帧时的行为：<ul><li>no - 不会在 ARP 表中创建新条目</li><li>yes - 会在 ARP 表中创建新条目</li></ul> 该设置自 RouterOS 7.25.1 版本起可用。 |
| **bandwidth** (*integer/integer*; 默认：**unlimited/unlimited**) | 设置接口将处理的最大 rx/tx 带宽，单位为 kbps。所有 Atheros [switch-chip](/docs/bridging-and-switching/switch-chip-features) 端口均支持 TX 限制。仅 Atheros8327/QCA8337 switch-chip 端口支持 RX 限制。 |
| **comment** (*string*; 默认：) | 条目的描述性名称 |
| **l2mtu** (*integer [0..65536]*; 默认：) | 二层最大传输单元。[RouterOS 中的 MTU](/docs/hardware/mtu-in-routeros) |
| **mac-address** (*MAC*; 默认：) | 接口的 MAC 地址。 |
| **mtu** (*integer [0..65536]*; 默认：**1500**) | 三层最大传输单元 |
| **name** (*string*; 默认：) | 接口名称 |
| **orig-mac-address** (*MAC*; 默认：) |  |
| **rx-flow-control** (*on \| off \| auto*; 默认：**off**) | 当设置为 on 时，端口将处理接收到的暂停帧，并在需要时暂停发送。**auto** 与 **on** 相同，但当 auto-negotiation=yes 时，流控状态会结合对端所通告的信息来确定。该功能支持 AR724x、AR9xxx 和 QCA9xxx CPU 端口、所有 CCR 端口以及所有 Atheros 交换芯片端口。 |
| **tx-flow-control** (*on \| off \| auto*; 默认：**off**) | 当设置为 on 时，端口将在达到特定缓冲区使用阈值时发送暂停帧。**auto** 与 **on** 相同，但当 auto-negotiation=yes 时，流控状态会结合对端所通告的信息来确定。该功能支持 AR724x、AR9xxx 和 QCA9xxx CPU 端口、所有 CCR 端口以及所有 Atheros 交换芯片端口。 |

## 菜单专用命令 {#menu-specific-commands}

| Property | Description |
| :-- | :-- |
| **configure** () | The command configures the attached PWR-Line device's network-key, network-password, plc-cco-selection-mode. |
| **join** () | Initiates the pairing sequence which will look for other PWR-Line devices in the same electrical circuit that are also in the pairing mode. This mode lasts for 120 seconds. |
| **leave** () | Initiates the leaving sequence which essentially randomizes the device's network-key. |
| **monitor** () | Outputs PWR-Line-related statuses in real-time. |
| **upgrade-firmware** () | Upgrades the PWR-Line device with specified firmware-file and pib-file files. |

## 配置示例 {#configuration-example}

两台或更多设备要能够相互连接，必须使用相同的 network-key 值。当前配置的 network-key 可通过 monitor 命令查看，显示为 plc-actual-network-key。

```ros
[admin@MikroTik] > /interface/pwr-line/monitor pwr-line1 
name: pwr-line1
connection-to-plc: ok
tx-flow-control: no
rx-flow-control: no
plc-actual-network-key: c973947c200e1540b0f84b571d92bebe
plc-hw-platform: QCA7420
plc-sw-platform: MAC
plc-fw-version: 1.4.0(24-20180515-CS)
plc-line-freq: 50Hz
plc-zero-crossing: detected
plc-mac: B8:69:F4:C4:34:68
```

### Method 1

在不同设备上设置相同 network-key 有两种方法。你可以使用 network-key 参数（它是 network-password 参数的哈希版本），也可以使用 network-password 参数，由路由器对可读字符串应用哈希。

例如：

```ros
/interface/pwr-line/configure pwr-line1 network-password=mynetwork
```

等同于：

```ros
/interface/pwr-line/configure pwr-line1 network-key=cb01fcc6167bf3d1edb1433c2ebde4b3
```

必须在所有希望相互通信的设备上设置相同的密钥或密码。

### Method 2

可以使用 join 和 leave 命令，使 PWR-Line 设备自动同步 network-key 值。建议在执行 join 命令前先执行 leave 命令，以确保随机生成新的 network-key，并确保设备不属于任何旧网络。

```ros
/interface/pwr-line/leave pwr-line1
```

然后可以执行 join 命令。执行时，配对流程会启用 120 秒，这意味着必须在 120 秒内在另一台设备上启用配对模式，才能成功配对。

```ros
/interface/pwr-line/join pwr-line1
```

### Method 3

还可以通过 plc-cco-selection-mode 参数为 PWR-Line 设备设置指定角色（主设备或从设备）。

| Property | Description |
| :-- | :-- |
| **plc-cco-selection-mode** (*auto \| always \| never*; Default: **auto**) | Sets the PWR-Line device mode:<ul><li>auto - PWR-Line will automatically decide what role to take depending on the situation upon joining a PWR-Line network.</li><li>always - PWR-Line will always be forced to act as a "central-coordinator" or master device.</li><li>never - PWR-Line will always be forced to act as a slave device.</li></ul> |

Example:

```ros
/interface/pwr-line/configure pwr-line1 plc-cco-selection-mode=auto
```

```ros
/interface/pwr-line/configure pwr-line1 plc-cco-selection-mode=always
```

```ros
/interface/pwr-line/configure pwr-line1 plc-cco-selection-mode=never
```

## Sync 按钮用法 {#sync-button-usage}

- 按住 0.5 – 3 秒以开启同步模式。在 120 秒内，它将尝试与另一台 PWR-LINE 设备通信。橙色 LED 指示灯闪烁表示设备处于搜索模式。还必须在另一台 PWR-LINE 设备上执行相同操作，以便两者同步。再次按下按钮可取消搜索。也可以在 RouterOS 设置中手动设置安全密钥。

- 按住 5 – 8 秒以生成新的安全密钥。需要这样做才能从现有 PWR-LINE 网络中移除 PWR-LINE 设备。

- 按住 10 – 15 秒以重置所有与 PWR-LINE 相关的设置。

## 支持的硬件 {#supported-hardware}

本设备与我们的 PWR-LINE AP 完全兼容，并且带有 MicroUSB 端口的最新产品修订版（例如 hAP lite、hAP lite tower、hAP mini、mAP 和 mAP lite）也具有 pwr-line 接口。只需将软件升级到 v6.44+ 即可启用此功能（上述设备中序列号以 /9xx 结尾的型号支持此功能）。部分此前制造的设备也支持 PWR-LINE 功能：如果您的设备序列号以 /8xx 结尾，请升级到 6.44+，并查看 pwr-line 接口是否出现。
