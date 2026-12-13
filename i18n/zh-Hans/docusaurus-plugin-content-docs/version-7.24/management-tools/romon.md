---
title: "RoMON"
description: "RoMON 是一种路由器管理覆盖网络（Router Management Overlay Network），它通过 EtherType 0x88bf 和 DST-MAC 01:80:c2:00:88:bf 建立独立的 MAC 层网络，用于安全的路由器管理。它允许端口以可配置的 ID 和开销加入，支持用于数据包转发的动态 ACL 规则，并使用 MD5 哈希。"
tags:
  - 'romon'
  - 'mac-layer'
  - 'management'
source: https://manual.mikrotik.com/docs/7.24/management-tools/romon
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T19:00:22.695Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

RoMON 代表“Router Management Overlay Network”（路由器管理覆盖网络）。RoMON 通过建立独立的 MAC 层对等发现和数据转发网络来工作。RoMON 数据包使用 EtherType 0x88bf 和 DST-MAC 01:80:c2:00:88:bf 进行封装，其网络独立于 L2 或 L3 转发配置运行。启用 RoMON 后，任何接收到的 RoMON 数据包都不会被 sniffer 或 torch 工具显示。

RoMON 网络上的每台路由器都会被分配其 RoMON ID。RoMON ID 可以从端口 MAC 地址中选择，也可以由用户指定。

RoMON 协议不提供加密服务。加密由“应用”层提供，例如使用 ssh 或使用安全的 WinBox。

:::info
除非对组播流量有特定限制，否则 RoMON 数据包可以通过网络交换机或网桥转发。使用带硬件卸载的 MikroTik 网桥时，这些数据包会被视为常规组播数据包，并在网络中泛洪。

自 RouterOS v7.17 起，如果启用了 RoMON 服务且交换机芯片支持 ACL 规则，则会自动创建动态规则，将这些数据包重定向到 CPU，RoMON 服务就在 CPU 上运行。但是，如果交换机不支持 ACL 规则且配置不匹配，例如 CPU 与 RoMON 未标记数据包不在同一 VLAN 中，则 RoMON 服务可能无法按预期工作。

**RB5009**（交换机芯片 88E6393X）不支持此路径。该芯片的 frame‑types=admit‑only‑vlan‑tagged 过滤器会在应用任何 ACL 规则之前丢弃 RoMON 帧，因此数据包永远不会到达 CPU。
:::

## 配置 {#configuration}

设备要加入 RoMON 网络，必须启用 RoMON 功能，并指定加入 RoMON 网络的端口。

**子菜单：** `/tool/romon`

| 属性 | 描述 |
| :-- | :-- |
| **enabled**（*yes \| no*；默认值：**no**） | 启用或禁用 RoMON 功能。 |
| **id**（*MAC 地址*；默认值：**00:00:00:00:00:00**） | 用作此路由器 ID 的 MAC 地址。 |
| **secrets**（*字符串*；默认值：） *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于 RoMON 消息哈希的全局密钥列表。 |

启用 RoMON 但未指定 ID 时，将自动选择 ID：

```routeros
[admin@MikroTik] /tool/romon> print 
     enabled: yes              
          id: 00:00:00:00:00:00
     secrets:                  
  current-id: DC:2C:6E:9E:11:27
```

参与 RoMON 网络的端口在 `/tool/romon/port` 菜单中配置。端口列表由条目组成，每个条目匹配特定接口或 interface-list。每个条目定义匹配的接口是允许还是禁止参与 RoMON 网络。若允许参与，该条目还会指定端口的开销。

**子菜单：** `/tool/romon/port`

| 属性 | 说明 |
| :-- | :-- |
| **comment**（*string*；默认值：） | 条目的简短说明。 |
| **cost**（*integer: 0..4294967295*；默认值：**100**） | 更改端口的开销。 |
| **disabled**（*yes \| no*；默认值：**no**） | 更改该条目是否禁用。 |
| **interface**（*name*；默认值：） | 用于 RoMON 的接口名称或 interface-list。 |
| **secrets**（*string*；默认值：） *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于 RoMON 消息哈希的各个端口密钥列表。 |
| **forbid**（*yes \| no*；默认值：**no**） | 更改匹配的接口是允许还是禁止参与 RoMON 网络。|

:::info
已预配置一个 interface-list 为“all”的默认条目。这意味着启用 RoMON 服务后，默认允许所有接口参与 RoMON 网络。该默认条目无法删除，也无法启用或禁用，但仍可修改其 `cost`、将其设置为 `forbid` 以禁止参与，或配置 `secrets`。
:::

## Secrets

RoMON 协议使用密钥（secret）进行消息认证、完整性校验和防重放，其做法是使用 MD5 对消息内容进行哈希。

对每个接口，如果该接口专属的密钥列表为空，则使用全局密钥列表。发送时，若列表非空且第一项不是“空密钥”（空字符串 = ""），则使用列表中的第一个密钥对消息进行哈希；否则，消息以未哈希的形式发送。接收时，只有当密钥列表为空或包含“空密钥”时才接受未哈希的消息，而哈希消息只要是用列表中的任一密钥哈希的就会被接受。

这种设计允许在网络中逐步引入和/或更换密钥，而不会中断 RoMON 服务，并且该过程可以通过 RoMON 本身完成，例如：

- 初始状态下，所有路由器都没有密钥。
- 逐台将路由器配置为 secrets="","mysecret"：这会使所有路由器仍然发送未受保护的帧，但它们都已准备好接受使用密钥 "mysecret" 保护的帧。
- 逐台将路由器配置为 secrets="mysecret",""：这会使所有路由器使用密钥 "mysecret"，但同时仍接受未受保护的帧（来自尚未修改的路由器）。
- 将每台路由器配置为 secrets="mysecret"：这会使所有路由器使用密钥 "mysecret"，并且只接受使用 "mysecret" 保护的帧。

在网络中更改密钥时，应采用类似的方式：在一段时间内，网络中同时使用新旧两个密钥。

## 对等体发现 {#peer-discovery}

要发现 RoMON 网络中的所有路由器，必须使用 RoMON discover 命令：

```ros
[admin@MikroTik] > /tool/romon/discover 
Flags: A - active
Columns: ADDRESS, COST, HOPS, PATH, L2MTU, IDENTITY, VERSION, BOARD
   ADDRESS            COS  H  PATH               L2MT  IDENTITY   VERSION    BOARD              
A  6C:3B:6B:48:0E:8B  200  1  6C:3B:6B:48:0E:8B  1500  hEX        6.47beta7  RB750Gr3           
A  6C:3B:6B:ED:83:69  200  1  6C:3B:6B:ED:83:69  1500  CCR1009    6.47beta7  CCR1009-7G-1C-1S+  
A  B8:69:F4:B3:1B:D2  200  1  B8:69:F4:B3:1B:D2  1500  4K11       6.47beta7  RB4011iGS+5HacQ2HnD
A  CC:2D:E0:26:22:4D  200  1  CC:2D:E0:26:22:4D  1500  CCR1036    6.47beta7  CCR1036-8G-2S+     
A  CC:2D:E0:8D:01:88  200  1  CC:2D:E0:8D:01:88  1500  CRS328     6.47beta7  CRS328-24P-4S+     
A  E4:8D:8C:1C:D3:0E  200  1  E4:8D:8C:1C:D3:0E  1500  MikroTik   6.47beta7  RB2011iLS          
A  E4:8D:8C:49:49:DB  200  1  E4:8D:8C:49:49:DB  1500  hAP        6.47beta7  RB962UiGS-5HacT2HnT

```

## 配置示例 {#configuration-examples}

设备要加入 RoMON 网络，必须先启用 RoMON 功能，并指定参与 RoMON 网络的端口。

```ros
/tool/romon/set enabled=yes secrets=testing
```

参与 RoMON 网络的端口在 **RoMON port** 菜单中配置。端口列表由若干条目组成，每个条目匹配特定端口或所有端口，并指定匹配的端口是否被禁止加入 RoMON 网络；如果允许该端口加入 RoMON 网络，条目还会指定端口开销。请注意，所有特定端口条目的优先级都高于 **interface=all** 的通配条目。

例如，以下列表指定所有端口以开销 100 加入 RoMON 网络，而 ether7 接口以开销 200 加入：

```ros
[admin@MikroTik] > /tool/romon/port/print
Flags: * - default
Columns: INTERFACE, FORBID, COST
#     INTERF  FO  COS
0  *  all     no  100
1     ether7  no  200
```

默认会创建一个 **forbid=no**、**cost=100** 的通配条目。

### Applications

多个应用可以在 RoMON 网络上运行。

要测试 RoMON 网络中特定路由器的可达性，可以使用 RoMON ping 命令：

```ros
[admin@MikroTik] > /tool/romon/ping id=6C:3B:6B:48:0E:8B count=5
  SEQ HOST                                    TIME  STATUS                                                    
    0 6C:3B:6B:48:0E:8B                       1ms                                                             
    1 6C:3B:6B:48:0E:8B                       0ms                                                             
    2 6C:3B:6B:48:0E:8B                       1ms                                                             
    3 6C:3B:6B:48:0E:8B                       0ms                                                             
    4 6C:3B:6B:48:0E:8B                       1ms                                                             
    sent=5 received=5 packet-loss=0% min-rtt=0ms avg-rtt=0ms max-rtt=1ms
```

要建立到 RoMON 网络中路由器的安全终端连接，可以使用 RoMON SSH 命令：

```ros
[admin@MikroTik] > /tool/romon/ssh 6C:3B:6B:48:0E:8B
```

### 在 WinBox 中使用 CLI 运行 RoMON {#run-romon-in-winbox-by-using-cli}

要在计算机上通过命令行直接建立 RoMON 会话，必须指定 RoMON 代理和所需的路由器地址。要成功连接，必须在 WinBox 的 Managed routers 列表中保存 RoMON 代理：

```ros
winbox.exe --romon 192.168.88.1 6C:3B:6B:48:0E:8B admin ""
```

### 通过 WinBox 图形界面连接 RoMON {#connect-to-romon-through-winbox-gui}

观看视频[此处](https://www.youtube.com/watch?v=Peg6UcSJ_eA)。
