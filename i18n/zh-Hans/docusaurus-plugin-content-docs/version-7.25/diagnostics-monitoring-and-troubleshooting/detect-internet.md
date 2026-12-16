---
title: "Detect Internet"
description: 'Detect Internet gives each watched interface a state (lan, wan, internet and others) from its link, its routes and MikroTik cloud reachability, and keeps interface lists up to date with the result.'
tags:
  - 'detnet'
  - 'detect-internet'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/detect-internet
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T03:08:17.167Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

Detect Internet 监视 `detect-interface-list` 中的接口，并为每个接口确定状态：链路是否建立、路由器到 Internet 的路由是否经过该接口、MikroTik 云服务器是否可通过该接口应答。Detect Internet 会将每个接口加入您指定的 LAN、WAN 或 Internet 接口列表，从而使使用这些列表的设置和脚本随接口的当前状态变化。

Detect Internet 默认关闭（`detect-interface-list=none`），hAP ax² 的默认配置也不会启用该功能。运行时，路由器通过 UDP 端口 30000 联系 `cloud.mikrotik.com` 以检测 Internet 状态，详情参阅 [与 MikroTik 云服务通信](/docs/network-management/cloud/communication-mikrotik-cloud-servers)。

:::note
Detect Internet 会自动更改接口列表的成员。使用这些列表的规则和设置的效果会随接口状态变化而变化。
:::

## 查看哪个接口可访问 Internet {#see-which-interface-has-internet}

为接入互联网的接口创建列表，并监控所有接口：

```ros
/interface/list/add name=internet
/interface/detect-internet/set detect-interface-list=all \
    internet-interface-list=internet
```

每个接口的状态显示在 `state` 菜单中：

```ros
[admin@MikroTik] > /interface/detect-internet/state/print
Columns: NAME, STATE, STATE-CHANGE-TIME, CLOUD-RTT
#  NAME    STATE     STATE-CHANGE-TIME    CLOUD-RTT
0  lo      lan       2026-10-01 13:48:56
1  ether1  no-link   2026-10-01 13:48:56
2  ether2  slave     2026-10-01 13:48:56
3  ether3  slave     2026-10-01 13:48:56
4  ether4  slave     2026-10-01 13:48:56
5  ether5  slave     2026-10-01 13:48:56
6  wifi1   slave     2026-10-01 13:48:56
7  wifi2   slave     2026-10-01 13:48:56
8  bridge  internet  2026-10-01 13:49:02  12ms
```

该路由器通过 LAN 中的另一台路由器接入互联网，因此其 `bridge` 具有互联网状态。在典型家庭路由器上，互联网状态位于具有默认路由的接口，例如 `ether1`。网桥端口显示为 `slave`，此处 `ether1` 未连接网线（`no-link`）。`lo` 是该路由器的环回接口，显示为 `lan`。

具有互联网状态的接口是 `internet` 列表的动态成员：

```ros
[admin@MikroTik] > /interface/list/member/print where list=internet
Flags: D - DYNAMIC
Columns: LIST, INTERFACE
#   LIST      INTERFACE
;;; INTERNET detected
0 D internet  bridge
```

## 慎用这些列表 {#use-the-lists-with-care}

列表会自动变化：接口状态变化时，该接口会退出 `internet` 或 `wan` 列表；链路变化后，所有接口将再次成为 `lan`。不要将这些列表用于信任决策，例如在允许流量的防火墙规则中，也不要将它们设置为默认配置中的 `LAN` 和 `WAN` 列表。这些列表适用于信息用途，例如在报告哪条线路可访问互联网的脚本中。

按相同方式设置 `lan-interface-list` 和 `wan-interface-list`，为其他状态填充列表。

## 状态的工作原理 {#how-the-states-work}

| 状态 | 含义 |
| :-- | :-- |
| `no-link` | 该接口无链路。 |
| `slave` | 该接口是网桥或其他接口的端口，例如网桥端口或网桥中的 Wi-Fi 接口。 |
| `lan` | 二层接口的初始状态，链路变化后也恢复为该状态。 |
| `unknown` | 路由器正在检查该接口。持续时间约为 6 秒。 |
| `wan` | 路由器到 8.8.8.8 的活动路由经由该接口。第 3 层隧道（如 IPIP）在链路建立时变为 `wan`。 |
| `internet` | 通过该 `wan` 接口，路由器可在 UDP 端口 30000 上访问 `cloud.mikrotik.com`。到云服务器的路由必须经由该接口。 |

在链路变化、路由变化或更改 Detect Internet 设置后，路由器将重新检查接口。以下规则决定状态的变更：

- 接口持续为 `lan` 1 小时后即锁定。仅在链路变化后才会变更，即使随后有到 8.8.8.8 的路由经由该接口。
- `wan` 接口仅在链路变化后才恢复为 `lan`。
- 当云服务器停止响应（默认 `request-interval` 下约为 4 分钟后），或到云服务器的路由不再经由该接口时，`internet` 接口将回退为 `wan`。服务器恢复响应后，该接口将再次获得 `internet` 状态。
- 当到 8.8.8.8 的两条等开销路由经由不同接口时，任一接口都不会变为 `wan`。

链路变化是指接口链路断开后再次建立，例如拔出并重新插入网线，或禁用并重新启用接口。

:::note
Detect Internet 显示路由器活动路由使用的接口，而不是每条线路的健康状态。备用线路的路由如果未处于活动状态，该线路将保持 `lan` 状态，1 小时后即被锁定，因此 Detect Internet 不能用作故障转移的健康检查。某些故障转移配置会通过一条线路配置指向 8.8.8.8 的 /32 路由，从而使该线路保持 `wan` 状态。若要检查备用线路，请使用带 `check-gateway` 的路由（详见 [故障转移（WAN 备份）](/docs/high-availability-solutions/load-balancing/failover-wan-backup)）或 [Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch)。
:::

每次状态变更都以 `interface` 为主题记录到日志，例如 `ether1 detect WAN`。

## 故障排查 {#troubleshoot}

当所有接口都保持 `lan` 状态时：

- 检查路由器到互联网的活动路由是否经过该接口：

  ```ros
  /ip/route/print where active and dst-address=0.0.0.0/0
  ```

- 接口持续保持 `lan` 一小时后即锁定。禁用并重新启用该接口，或拔下并重新插入其网线，以便路由器重新检查该接口。
- 通过不同接口到 8.8.8.8 的两条等成本路由均不会成为 `wan`。

当接口为 `wan` 但从未成为 `internet` 时，检查路由器到 `cloud.mikrotik.com` 的路由是否经过该接口，并确认路径上到云服务器的 UDP 端口 30000 未被阻止。

## 技术细节 {#technical-details}

### 云检查 {#cloud-check}

对于 `wan` 接口，路由器向 `cloud.mikrotik.com` 的端口 30000 发送一条 32 字节的 UDP 消息，服务器随即将该消息返回。路由器按 `request-interval` 的一半发送该消息，因此默认值为 2 分钟时，约每分钟发送一次。`request-interval` 的取值范围为 1 分钟至 1 天。`state` 菜单中的 `CLOUD-RTT` 显示上次应答的往返时间。

### 动态列表成员 {#dynamic-list-members}

列表中每个动态成员的注释均注明将其添加的状态：`LAN detected`、`WAN detected` 或 `INTERNET detected`。

### Settings changes

A change of the Detect Internet settings checks all watched interfaces again. Each interface shows `unknown` for a few seconds and then its state.

## Turn it off

Stop watching the interfaces:

```ros
/interface/detect-internet/set detect-interface-list=none
```

This also removes the dynamic members from the lists. With no interfaces to watch, Detect Internet no longer contacts the cloud server.

For all parameters, see the CLI reference for [`/interface/detect-internet`](/docs/cli-reference/interface/detect-internet) and [`/interface/detect-internet/state`](/docs/cli-reference/interface/detect-internet/state).
