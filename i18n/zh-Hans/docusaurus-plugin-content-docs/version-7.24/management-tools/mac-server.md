---
title: "MAC 服务器"
description: "RouterOS 中的 MAC server 部分用于配置 MAC Telnet、WinBox 和 Ping 服务器，以便在没有 IP 地址的情况下访问路由器。它可以将访问限制在指定接口，并提供管理会话的工具；示例展示了如何启用/禁用 MAC Telnet 以及通过客户端进行连接。"
tags:
  - 'mac-server'
  - 'mac-telnet'
  - 'mac-winbox'
source: https://manual.mikrotik.com/docs/7.24/management-tools/mac-server
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "MAC 服务器"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

MAC server 小节可用于在 RouterOS 设备上配置 MAC Telnet Server、MAC WinBox Server 和 MAC Ping Server。

MAC Telnet 用于为未设置 IP 地址的路由器提供访问，其工作方式与 IP telnet 相同。MAC telnet 仅在两台 MikroTik RouterOS 路由器之间可用。

MAC WinBox 用于通过 MAC 地址为路由器提供 WinBox 访问。

MAC Ping 用于允许向路由器的 MAC 地址发送 MAC ping。

:::info
**MAC-server** 设置包含在 “system” 包中。
:::

### MAC Telnet 服务器 {#mac-telnet-server}

可以为属于[接口列表](../getting-started/configuration-management/list-of-menus-with-sensitive-parameters.md)的特定接口设置 MAC Telnet 访问：

```ros
[admin@device] /tool/mac-server/set allowed-interface-list=listBridge
[admin@device] /tool/mac-server/print
  allowed-interface-list: listBridge
```

在上面的示例中，MAC Telnet 已针对接口列表 “listBridge” 进行配置，因此 MAC Telnet 只能通过该列表中的接口工作（可以向列表中添加多个接口）。

要禁用 MAC Telnet 访问，请执行以下命令（将 "allowed-interface-list" 设为 "none"）：

```ros
[admin@device] /tool/mac-server/set allowed-interface-list=none
[admin@device] /tool/mac-server/print
  allowed-interface-list: none
```

可以使用以下命令查看活动的 MAC Telnet 会话（即设备已接受的会话）：

```ros
[admin@device] > /tool/mac-server/sessions/print
Columns: INTERFACE, SRC-ADDRESS, UPTIME
#  INTERFACE  SRC-ADDRESS        UPTIME
0  ether5     64:D1:54:FB:E3:E6  17s 
```

#### MAC Telnet 客户端 {#mac-telnet-client}

启用 MAC Telnet Server 后，可以使用另一台 RouterOS 设备通过 mac-telnet 客户端连接到该服务器：

```ros
[admin@device2] > tool mac-telnet B8:69:F4:7F:F2:E7    
Login: admin
Password: 
Trying B8:69:F4:7F:F2:E7...
Connected to B8:69:F4:7F:F2:E7

  MMM      MMM       KKK                          TTTTTTTTTTT      KKK
  MMMM    MMMM       KKK                          TTTTTTTTTTT      KKK
  MMM MMMM MMM  III  KKK  KKK  RRRRRR     OOOOOO      TTT     III  KKK  KKK
  MMM  MM  MMM  III  KKKKK     RRR  RRR  OOO  OOO     TTT     III  KKKKK
  MMM      MMM  III  KKK KKK   RRRRRR    OOO  OOO     TTT     III  KKK KKK
  MMM      MMM  III  KKK  KKK  RRR  RRR   OOOOOO      TTT     III  KKK  KKK

  MikroTik RouterOS 7.1rc3 (c) 1999-2021       https://www.mikrotik.com/

Press F1 for help
  
[admin@device] > 
```

根据你的配置修改 MAC 地址，即可进入服务器的 CLI（如上例所示）。

:::tip
默认情况下，MAC Telnet 客户端会尝试通过所有活动接口访问目标。这可能会产生不必要的流量。要将 MAC Telnet 客户端限制到特定接口，请使用 `interface` 属性（自 RouterOS v7.22 起可用）。例如：`/tool/mac-telnet 00:11:22:33:44:55 interface=ether1`
:::

#### MAC 扫描 {#mac-scan}

MAC 扫描功能会发现指定网络上所有支持 MAC Telnet 协议的设备。该命令要求你选择要扫描的接口：

```ros
[admin@Sw_Denissm] > /tool/mac-scan interface=all           
MAC-ADDRESS       ADDRESS                AGE
B8:69:F4:7F:F2:E7 192.168.69.1            26
2C:C8:1B:FD:F2:C3 192.168.69.3            56
```

上例中已选择所有接口，扫描将无限运行，除非按“q”将其停止。

也可以添加“duration”参数，用于指定扫描的持续时间：

```ros
[admin@Sw_Denissm] > /tool/mac-scan interface=all duration=1
MAC-ADDRESS       ADDRESS                AGE
B8:69:F4:7F:F2:E7 192.168.69.1            48
2C:C8:1B:FD:F2:C3 192.168.69.3            17
```

上例中，将“duration”参数设置为 1 秒。

### MAC WinBox 服务器 {#mac-winbox-server}

与 MAC Telnet 相同，也可以将 MAC WinBox 访问设置为属于[接口列表](../getting-started/configuration-management/list-of-menus-with-sensitive-parameters.md)的特定接口：

```ros
[admin@device] > /tool/mac-server/mac-winbox/set allowed-interface-list=listBridge 
[admin@device] > /tool/mac-server/mac-winbox/print                   
  allowed-interface-list: listBridge
```

在上面的示例中，已为接口列表“listBridge”配置 MAC WinBox 访问，因此 MAC WinBox 只能通过属于该列表的接口工作。

要禁用 MAC WinBox 访问，请执行以下命令（将“allowed-interface-list”设置为“none”）：

```ros
[admin@device] > /tool/mac-server/mac-winbox/set allowed-interface-list=none
[admin@device] > tool mac-server mac-winbox print                   
  allowed-interface-list: none
```

### MAC Ping 服务器 {#mac-ping-server}

MAC Ping Server 可设置为“disabled”或“enabled”：

```ros
[admin@device] > /tool/mac-server/ping/print
  enabled: yes
```

可通过以下命令启用或禁用 MAC ping（**enable=yes** → 启用该功能；**enable=no** → 禁用该功能）：

```ros
[admin@device] > /tool/mac-server/ping/set enabled=yes
[admin@device] > /tool/mac-server/ping/set enabled=no
```

启用 MAC Ping 后，同一广播域中的其他主机可使用 ping 工具对该 MAC 地址执行 ping。例如，可执行以下命令查看 MAC ping 结果：

```ros
[admin@device] > /ping 00:0C:42:72:A1:B0
HOST                                    SIZE  TTL TIME  STATUS                                         
00:0C:42:72:A1:B0                       56        0ms  
00:0C:42:72:A1:B0                       56        0ms  
    sent=2 received=2 packet-loss=0% min-rtt=0ms avg-rtt=0ms max-rtt=0ms 
```

:::warning
如果禁用 **MAC server ping** 功能，主机的 **ARP ping** 功能也将被禁用。
:::

:::tip
默认情况下，MAC ping 会尝试通过所有活动接口到达目标。如果目标可通过多个接口到达，则可能产生不必要的流量和重复的应答。如需将 MAC ping 限制在特定接口，请使用接口选择器（在 MAC 地址后追加 `%`，再接接口名称）。例如：`/ping 00:11:22:33:44:55%ether1`
:::
