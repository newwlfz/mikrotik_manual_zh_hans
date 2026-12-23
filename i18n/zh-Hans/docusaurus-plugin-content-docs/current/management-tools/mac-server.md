---
sidebar_key: "management-tools/mac-server"
sidebar_position: 11
title: "MAC 服务器"
description: "RouterOS MAC 服务器可让你在同一二层网段内通过路由器的 MAC 地址访问路由器，无需配置 IP：使用 MAC Telnet 连接，使用 MAC scan 查找路由器，将 MAC Telnet 和 MAC WinBox 限制在受信任接口上，并使用 MAC ping。"
tags:
  - 'mac-server'
  - 'mac-telnet'
  - 'mac-winbox'
source: https://manual.mikrotik.com/docs/management-tools/mac-server
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "MAC 服务器"
---

MAC 服务器允许你从同一二层网段上的设备通过路由器的 MAC 地址访问路由器，而双方都无需进行任何 IP 配置。它提供以下三项功能：

- MAC Telnet：控制台会话，类似于基于 IP 的 Telnet。RouterOS 客户端为 `/tool/mac-telnet`。
- MAC WinBox：[WinBox](./winbox.md) 通过路由器的 MAC 地址连接到路由器。
- MAC ping：应答发往路由器 MAC 地址的 ping 请求。

使用 MAC 访问可恢复 IP 设置错误或缺失的路由器，也可用于新路由器的首次设置。默认配置仅允许 MAC Telnet 和 MAC WinBox 在 `LAN` 接口列表中的接口上使用，该列表包含 LAN 网桥：在大多数路由器上，这包括除 WAN 端口 `ether1` 外的所有端口，以及 Wi-Fi 接口。若没有默认配置，则它们可在所有接口上使用。MAC ping 服务器默认启用。在生产网络中，应关闭 MAC 访问，或将其限制为仅允许可信接口；请参阅[保护路由器](../getting-started/securing-your-router.md#routeros-mac-access)。要通过 MAC 地址访问同一二层网段之外的路由器，请使用 [RoMON](./romon.md)。

## 使用 MAC Telnet 连接 {#connect-with-mac-telnet}

从计算机上使用 [WinBox](./winbox.md#device-list-section)：**Neighbors** 选项卡会列出网络中的路由器，选择 MAC 地址即可通过 MAC WinBox 连接。WinBox 还提供终端。从另一台 RouterOS 设备上，可通过 MAC scan 或在[邻居列表](../system-information-and-utilities/neighbor-discovery.md)中找到该路由器的 MAC 地址，然后使用 MAC Telnet 连接：

```ros
/tool/mac-telnet FE:F1:E6:82:D5:B6
```

```text
Login: admin
Password:
Trying FE:F1:E6:82:D5:B6...
Connected to FE:F1:E6:82:D5:B6

  MMM      MMM       KKK                          TTTTTTTTTTT      KKK
  MMMM    MMMM       KKK                          TTTTTTTTTTT      KKK
  MMM MMMM MMM  III  KKK  KKK  RRRRRR     OOOOOO      TTT     III  KKK  KKK
  MMM  MM  MMM  III  KKKKK     RRR  RRR  OOO  OOO     TTT     III  KKKKK
  MMM      MMM  III  KKK KKK   RRRRRR    OOO  OOO     TTT     III  KKK KKK
  MMM      MMM  III  KKK  KKK  RRR  RRR   OOOOOO      TTT     III  KKK  KKK

  MikroTik RouterOS 7.25beta5 (c) 1999-2026       https://www.mikrotik.com/

Press F1 for help

[admin@Test2] >
```

MAC Telnet 使用用户名和密码登录；SSH 密钥不适用。用户所属组需要 `telnet` 策略。登录后，请修正 IP 设置，例如在 [`/ip/address`](../cli-reference/ip/address.md) 中。当目标不响应或拒绝连接时，例如接收请求的接口不允许使用 MAC Telnet，客户端会输出 `Trying ...` 并返回本地提示符，而不显示错误消息。

未指定 `interface` 时，客户端会从路由器的每个接口发出连接尝试。如需从单个接口发出，或仅从接口列表中的接口发出：

```ros
/tool/mac-telnet FE:F1:E6:82:D5:B6 interface=ether1
```

```ros
/tool/mac-telnet FE:F1:E6:82:D5:B6 interface=<list>
```

`interface=none` 会阻止客户端流量，而 `interface=all` 允许所有接口，与省略 `interface` 相同。

所连接的路由器会列出已打开的 MAC Telnet 会话，并显示会话到达的接口和客户端的 MAC 地址：

```ros
/tool/mac-server/sessions/print
```

```text
Columns: INTERFACE, SRC-ADDRESS, UPTIME
#  INTERFACE  SRC-ADDRESS        UPTIME
0  ether2     DC:2C:6E:E7:10:6A  2s
```

该列表仅显示 MAC Telnet 会话，不显示 MAC WinBox 连接。这些会话也会出现在 `/user/active` 中，其 `VIA` 列为 `mac-telnet`。

## 使用 MAC 扫描查找路由器 {#find-routers-with-mac-scan}

MAC 扫描会列出在接口上发送 MikroTik 邻居发现（MNDP）通告的设备，并显示其 MAC 地址和 IPv4 地址：

```ros
/tool/mac-scan interface=ether2 duration=8s
```

```text
Columns: MAC-ADDRESS, ADDRESS, AGE
MAC-ADDRESS        ADDRESS      AGE
FE:F1:E6:82:D5:B6  203.0.113.1   17
```

`AGE` 是自设备上次通告以来经过的时间，单位为秒。该列表来自[邻居发现](../system-information-and-utilities/neighbor-discovery.md)，而不是来自 MAC 服务器：无论设备的 MAC 服务器设置如何，设备都会出现，而在该接口上关闭邻居发现的设备不会出现。该列表包含扫描开始前已收到的设备，因此 `AGE` 可能大于 `duration`；默认情况下，设备每 30 秒通告一次。`/ip/neighbor/print` 会显示相同的设备，并提供更多详细信息，例如设备标识和 RouterOS 版本。

在网桥上扫描其某个端口或使用 `interface=all`：网桥接口本身不会显示任何设备。如果未指定 `duration`，扫描会持续运行，直到按 <kbd>Control</kbd>+<kbd>C</kbd> 将其停止。SMIPS 架构的设备不支持 MAC 扫描。

## 仅在可信接口上允许 MAC 访问 {#allow-mac-access-only-on-trusted-interfaces}

MAC Telnet 和 MAC WinBox 各自都有独立的 `allowed-interface-list` 设置：MAC Telnet 对应 `/tool/mac-server`，MAC WinBox 对应 `/tool/mac-server/mac-winbox`。两者均接受一个[接口列表](../cli-reference/interface/list.md)。

要仅在 LAN 上允许 MAC Telnet 和 MAC WinBox：

```ros
/tool/mac-server/set allowed-interface-list=LAN
/tool/mac-server/mac-winbox/set allowed-interface-list=LAN
```

默认配置中已有 `LAN` 列表，且其中包含 LAN 网桥。若路由器上没有该列表，请先创建：

```ros
/interface/list/add name=LAN
/interface/list/member/add list=LAN interface=bridge
```

使用 `/tool/mac-server/print` 和 `/tool/mac-server/mac-winbox/print` 检查当前设置。

请将网桥加入列表，而不是将其端口加入：列表中的网桥允许经由其任意端口到达的连接，而仅将网桥端口加入列表则不允许这些连接。更改会立即对下一个连接生效；已打开的会话保持打开。

若要将网桥的某个端口排除在外，例如访客 Wi-Fi 网络的端口，可使用网桥过滤规则丢弃该端口上的 MAC 访问，或将访客置于单独的网桥中：

```ros
/interface/bridge/filter/add chain=input in-interface=wifi2 \
    mac-protocol=ip ip-protocol=udp dst-port=20561 action=drop
```

要关闭 MAC Telnet 和 MAC WinBox，将列表设置为 `none`：

```ros
/tool/mac-server/set allowed-interface-list=none
/tool/mac-server/mac-winbox/set allowed-interface-list=none
```

创建的接口列表若不含成员，也会以相同方式阻止 MAC 访问。

:::note
IP 防火墙不保护 MAC 访问：丢弃 UDP 端口 20561 的 IP 过滤规则无法阻止 MAC Telnet 或 MAC Ping。可通过 `allowed-interface-list` 限制 MAC 访问，或在网桥端口上使用网桥过滤规则。RouterOS 使用的其他端口，请参阅 [服务](../system-information-and-utilities/services.md)。

在网桥上启用 [IP Source Guard](../bridging-and-switching.md#arp-inspection-and-ip-source-guard) 后，其非信任端口上的 MAC Telnet、MAC WinBox 和 MAC Ping 会被阻止。
:::

## MAC ping

MAC ping 服务器（`/tool/mac-server/ping`）会应答发送到路由器 MAC 地址的 ping。该服务默认启用。要对 MAC 地址执行 ping，请参阅 [Ping MAC 地址](../diagnostics-monitoring-and-troubleshooting/ping.md#ping-a-mac-address)。

关闭 MAC ping 服务器：

```ros
/tool/mac-server/ping/set enabled=no
```

关闭服务器后，路由器不再响应 MAC ping，也无法发送 MAC ping：其自身的 MAC ping 会失败，状态为 `unknown interface`。无论此设置如何，ARP ping 均可双向正常工作。

## 技术细节 {#technical-details}

### Transport

MAC Telnet、MAC WinBox 和 MAC ping 在发往目标 MAC 地址的 Ethernet 帧内使用 UDP 端口 20561。IP 头携带地址 0.0.0.0 和 255.255.255.255，因此数据包不依赖 IP 配置。MAC 服务器直接从接口接收这些数据包，因此 IP 防火墙规则不会阻止它们。

### Security

MAC Telnet 不加密。输入的命令和路由器的输出以明文通过链路传输。密码不会以明文发送：登录采用质询与响应。在可信链路上使用 MAC Telnet，例如用于恢复路由器；日常访问请使用 SSH。

MAC 登录没有 IP 地址，因此 `/user` 中用户的 `address` 设置对其不适用：受限于特定 IP 地址的用户仍可通过 MAC Telnet 登录。组策略仍然适用。

有关所有参数，请参阅 CLI 参考中的 [`/tool/mac-server`](./mac-server.md)、[`/tool/mac-telnet`](../cli-reference/tool/mac-telnet.md) 和 [`/tool/mac-scan`](../cli-reference/tool/mac-scan.md)。
