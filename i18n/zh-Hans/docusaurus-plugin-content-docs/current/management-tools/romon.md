---
sidebar_key: "management-tools/romon"
sidebar_position: 10
title: "RoMON"
description: "RoMON（Router Management Overlay Network）在路由器之间构建独立的 MAC 层覆盖网络用于管理：对等体发现、MAC Ping、RoMON SSH、使用密钥的消息认证，以及按端口参与并设置开销。"
tags:
  - 'romon'
  - 'mac-layer'
  - 'management'
source: https://manual.mikrotik.com/docs/management-tools/romon
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:45:14.631Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RoMON（Router Management Overlay Network）在路由器之间构建独立的 MAC 层对等发现和数据转发网络。RoMON 数据包使用 EtherType 0x88bf 和目的组播 MAC 01:80:c2:00:88:bf，并且独立于 L2 或 L3 配置进行处理：即使路由器的 IP 配置、路由或防火墙出现故障，仍可通过 RoMON 访问该路由器。这使得 RoMON 成为进入配置错误路由器的恢复路径，每次经过一个覆盖跳。

RoMON 网络上的每台路由器都有一个 RoMON ID，可自动从端口 MAC 地址中选择，也可通过 `id` 配置。

RoMON 协议不对消息加密。加密由运行在其上的应用程序提供，例如 SSH 或安全的 WinBox 连接。

:::info
除非对组播流量有特定限制，否则 RoMON 数据包可通过网络交换机或网桥转发。使用启用了硬件卸载的 MikroTik 网桥时，这些数据包被视为常规组播数据包，并在网络中泛洪。

如果启用了 RoMON 服务且交换芯片支持 ACL 规则，系统会自动创建动态规则以将这些数据包重定向到 CPU，RoMON 服务在 CPU 上运行。但是，如果交换机不支持 ACL 规则且配置不一致，例如 CPU 和 RoMON 未标记数据包不在同一 VLAN 中，则 RoMON 服务可能无法按预期工作。

**RB5009**（switch-chip 88E6393X）不支持此路径。该芯片的 frame-types=admit-only-vlan-tagged 过滤器会在应用任何 ACL 规则之前丢弃 RoMON 帧，因此数据包永远无法到达 CPU。
:::

## Enable RoMON

在 [`/tool/romon`](/docs/management-tools/romon) 菜单中启用该服务：

```ros
/tool/romon/set enabled=yes
```

未配置 ID 时，将自动选择：

```ros
[admin@MikroTik] > /tool/romon/print
     enabled: yes
          id: 00:00:00:00:00:00
  current-id: DC:2C:6E:E7:10:6B
```

## 选择端口 {#choose-ports}

参与 RoMON 网络的端口在 [`/tool/romon/port`](/docs/cli-reference/tool/romon/port) 菜单中配置。每个条目匹配一个物理接口名称（或内置通配符 `all`），并禁止在该接口上使用 RoMON，或允许使用并指定端口开销。网桥或其他主接口不能作为 RoMON 端口——请指定与网络通信的物理端口。更具体的条目会覆盖通配符条目。

已预配置一个接口列表为 `all` 的默认条目，因此在更改之前，每个接口都会以开销 100 参与：

```ros
[admin@MikroTik] > /tool/romon/port/print
Flags: * - DEFAULT
Columns: INTERFACE, FORBID, COST
#   INTERFACE  FORBID  COST
0 * all        no       100
```

RoMON 不应在路由器的非受信侧监听（它接受基于 MAC 地址的管理连接）。禁止 WAN 端口并保留 LAN：

```ros
/tool/romon/port/add interface=ether1 forbid=yes
```

或者反过来：先用通配条目禁止所有接口，再逐个允许受信接口：

```ros
/tool/romon/port/set [find default=yes] forbid=yes
/tool/romon/port/add interface=ether2 forbid=no
/tool/romon/port/add interface=ether3 forbid=no
```

## 使用密钥保护 overlay {#protect-the-overlay-with-secrets}

RoMON 密钥通过对消息内容进行 MD5 哈希来验证消息、检查其完整性并防止重放。同一 RoMON 网络中的所有路由器应使用相同的密钥。在全新部署中，在所有路由器上设置密钥：

```ros
/tool/romon/set secrets="mysecret"
```

全局列表位于 `/tool/romon`；可在 `/tool/romon/port` 中为每个端口设置接口特定的列表（如果端口列表为空，则使用全局列表）。

发送时，消息使用列表中的第一个密钥进行哈希，除非列表为空或以空密钥开头（此时消息以未哈希形式发送）。接收时，未哈希消息仅在列表为空或列表包含空密钥时被接受；哈希消息只要携带列表中的任一密钥即被接受。

这一行为使得在不分割网络的情况下进行滚动更改成为可能——而且即使你正通过 RoMON 本身连接，密钥轮换也能正常工作：

```ros
# 1. every router still sends unhashed, but also accepts "mysecret"
/tool/romon/set secrets=("","mysecret")
# 2. every router sends hashed with "mysecret", but still accepts unhashed
/tool/romon/set secrets=("mysecret","")
# 3. every router sends and only accepts "mysecret"
/tool/romon/set secrets="mysecret"
```

若要稍后更改密钥，请在一段时间内让列表中同时包含旧密钥和新密钥，并运行相同的轮换。

:::note
在 CLI 中，包含空密钥的列表项需要加括号：`secrets=("","mysecret")`。在 WinBox 中，按下 **Secrets** 字段中的小 **+**，并将第一行留空。
:::

密钥不匹配的客户端不会收到任何响应：

```ros
[admin@MikroTik] > /tool/romon/ping id=DC:2C:6E:E7:10:6B count=3
  SEQ HOST                                    TIME  SIZE STATUS
    0 DC:2C:6E:E7:10:6B                           32 timeout
    1 DC:2C:6E:E7:10:6B                           32 timeout
    2 DC:2C:6E:E7:10:6B                           32 timeout
    sent=3 received=0 packet-loss=100%
```

## 在 overlay 中查找路由器 {#find-routers-in-the-overlay}

运行 [`/tool/romon/discover`](/docs/cli-reference/tool/romon/discover) 列出可达的路由器：

```ros
[admin@MikroTik] > /tool/romon/discover
Flags: A - ACTIVE
Columns: ADDRESS, COST, HOPS, PATH, L2MTU, IDENTITY, VERSION
  ADDRESS            COST  HOPS  PATH               L2MTU  IDENTITY  VERSION
A F4:1E:57:46:89:89   200     1  F4:1E:57:46:89:89   1500  Router-B  7.26beta1
```

发现表会持续刷新；使用 `duration` 后，它会在指定时间后停止刷新。`address` 列保存所发现路由器的 RoMON ID，其他 RoMON 工具使用的正是该 ID。

## 使用 RoMON Ping 测试连通性 {#test-connectivity-with-romon-ping}

```ros
[admin@MikroTik] > /tool/romon/ping id=F4:1E:57:46:89:89 count=5
  SEQ HOST                                    TIME   SIZE STATUS
    0 F4:1E:57:46:89:89                       1ms      32
    1 F4:1E:57:46:89:89                       0ms      32
    ...
    sent=5 received=5 packet-loss=0% min-rtt=0ms avg-rtt=0ms max-rtt=1ms
```

## 通过 RoMON 打开 SSH 会话 {#open-an-ssh-session-over-romon}

[`/tool/romon/ssh`](/docs/management-tools/ssh) 通过覆盖网络打开 SSH 会话，即使远程路由器没有 IP 地址也是如此：

```ros
[admin@MikroTik] > /tool/romon/ssh F4:1E:57:46:89:89 user=admin
```

## 使用 WinBox 连接 {#connect-with-winbox}

在 WinBox 中，于登录界面选择 **Connect To > RoMON Agent**，选择一个已保存且启用 RoMON 的路由器作为代理，然后按目标路由器的 RoMON ID 进行连接（请参阅 [WinBox](/docs/management-tools/winbox)）。观看[视频教程](https://www.youtube.com/watch?v=Peg6UcSJ_eA)。

也可以在命令行中启动 WinBox，并指定 RoMON 代理和目标路由器的 ID。要成功连接，该代理路由器必须已保存在 WinBox 的受管路由器列表中：

```bash
winbox.exe --romon 192.168.88.24 F4:1E:57:46:89:89 admin ""
```

## 技术细节 {#technical-details}

- Discovery、Ping 和 RoMON SSH 都通过原始以太网帧运行，因此无需任何 IP 配置即可正常工作。
- [packet sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) 和 [Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch) 仅显示路由器发出的 RoMON 帧；收到的 RoMON 帧不会显示。
- 发现表中的 `hops`、`path` 和 `cost` 描述 RoMON 路径：运行 RoMON 的路由器会转发叠加流量，因此相隔多个网段的目标会在 `path` 中显示中间 ID。
- 始终存在一个 `[find default=yes]` 通配端口条目：无法删除、禁用或启用它，只能更改其 `cost`、`forbid` 和 `secrets`（“failure: only cost, forbid and secrets can be changed for preset”）。将其设置为 `forbid=yes` 会使默认条目变为“拒绝全部”。

sniffer 和 Torch 仅在 `tx` 方向看到 RoMON 帧（EtherType 0x88BF）。收到的 RoMON 帧不会出现在捕获结果或 Torch 中，即使使用 `mac-protocol=romon` 或 `direction=rx` 也是如此，因此在应答另一台路由器发现请求的路由器上执行捕获，只能得到它发送的帧：

```ros
[admin@MikroTik] > /tool/sniffer/start interface=ether2 mac-protocol=romon
[admin@MikroTik] > /tool/sniffer/stop
[admin@MikroTik] > /tool/sniffer/packet/print proplist=time,direction,src-mac,dst-mac,protocol,size
Columns: TIME, DIRECTION, SRC-MAC, DST-MAC, PROTOCOL, SIZE
#  TIME      DIRECTION  SRC-MAC            DST-MAC            PROTOCOL  SIZE
0  0.449619  tx         DC:2C:6E:E7:10:6B  F4:1E:57:46:89:89  romon      171
1  0.44973   tx         DC:2C:6E:E7:10:6B  F4:1E:57:46:89:89  romon      145
2  0.950712  tx         DC:2C:6E:E7:10:6B  F4:1E:57:46:89:89  romon      171
3  0.951016  tx         DC:2C:6E:E7:10:6B  F4:1E:57:46:89:89  romon      145
```

要查看 RoMON 交互的两个方向，请在两台路由器之间的设备上执行捕获，例如通过交换机的镜像端口。

有关所有参数，请参阅 [`/tool/romon`](/docs/management-tools/romon)、[`/tool/romon/port`](/docs/cli-reference/tool/romon/port)、[`/tool/romon/discover`](/docs/cli-reference/tool/romon/discover)、[`/tool/romon/ping`](/docs/cli-reference/tool/romon/ping) 和 [`/tool/romon/ssh`](/docs/management-tools/ssh) CLI 参考页。
