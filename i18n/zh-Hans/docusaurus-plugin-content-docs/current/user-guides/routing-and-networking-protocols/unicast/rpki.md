---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/rpki"
sidebar_position: 7
title: "RPKI"
description: 'RPKI in RouterOS: connect to an RPKI validator with the RTR protocol, check prefixes, reject BGP routes with an invalid origin in a routing filter, and validate AS paths with ASPA. RTR versions, validator selection in a group, timers and states.'
tags:
  - 'rpki'
  - 'bgp'
  - 'aspa'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/rpki
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

资源公钥基础设施（RPKI）允许 IP 地址块持有者发布哪个自治系统（AS）被授权为该地址块始发路由。发布的对象是路由起源授权（ROA）：前缀、最大前缀长度和起源 AS。自治系统提供商授权（ASPA）对象列出客户 AS 的提供商 AS。

RPKI 验证器（依赖方软件）下载并检查这些对象。RouterOS 本身不验证 RPKI 对象：它是 RPKI to Router (RTR) 协议客户端。它连接到验证器，接收已验证的 ROA 和 ASPA 数据，并在路由过滤器中依据这些数据检查 BGP 路由：

- 前缀起源验证根据 ROA 检查路由的前缀和起源 AS。
- ASPA 验证根据 ASPA 对象检查路由的 AS 路径，以检测路由泄露。

验证仅设置路由上的状态。路由过滤器决定如何处理该状态，例如拒绝起源无效的路由。

Standards:

- [RFC 6811 BGP 前缀起源验证](https://datatracker.ietf.org/doc/rfc6811/)
- [RFC 6810 RTR 协议版本 0](https://datatracker.ietf.org/doc/rfc6810/) 和
  [RFC 8210 RTR 协议版本 1](https://datatracker.ietf.org/doc/rfc8210/)
- [draft-ietf-sidrops-8210bis](https://datatracker.ietf.org/doc/draft-ietf-sidrops-8210bis/)，RTR
  协议版本 2，新增 ASPA 数据
- [draft-ietf-sidrops-aspa-verification](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/)，
  使用 ASPA 进行 AS 路径验证
- [RFC 9234 使用角色防止和检测路由泄漏](https://datatracker.ietf.org/doc/rfc9234/)

## 连接到验证器 {#connect-to-a-validator}

需要一台在网络中提供 RTR 服务的验证器，例如 Routinator 或 StayRTR。
验证器配置示例请参阅 [APNIC 博客](https://blog.apnic.net/2019/10/28/how-to-installing-an-rpki-validator/)。

在本示例中，验证器监听 10.0.0.10 的 TCP 端口 3323。使用它创建名为 `rpki1`
的 RPKI 组：

```ros
/routing/rpki
add group=rpki1 address=10.0.0.10 port=3323
```

`address` 参数接受 IP 地址而非主机名，且 `port` 没有默认值：请设置验证器监听的端口（RTR 没有固定的端口号）。

检查会话。`sync` 状态表示路由器已收到验证器数据：

```ros
[admin@MikroTik] > /routing/rpki/session/print detail
0  group=rpki1 address=10.0.0.10 port=3323 state=sync version=2 session=41287
   serial=17 expires=1h59m53s
```

`version` 字段显示正在使用的 RTR 协议版本。RouterOS 首先使用版本 2 建立连接。当验证器拒绝版本 2 时，RouterOS 会再次使用较早的版本（1 或 0）连接，因此无需配置即可与较旧的验证器配合工作。ASPA 数据仅可通过版本 2 获取。

`route,rpki` 日志主题显示会话进度：

```text
[admin@MikroTik] > /log/print where topics~"rpki"
 2026-12-01 10:57:07 route,rpki,info Group rpki1 reconfigure
 2026-12-01 10:57:07 route,rpki,info Session { rpki1 10.0.0.10:3323 Idle } configured
 2026-12-01 10:57:07 route,rpki,info Session { rpki1 10.0.0.10:3323 Idle } state change to Connecting
 2026-12-01 10:57:07 route,rpki,info Session { rpki1 10.0.0.10:3323 Connecting } state change to Prepare
 2026-12-01 10:57:07 route,rpki,info Session { rpki1 10.0.0.10:3323 Prepare } send reset query version: 2
 2026-12-01 10:57:07 route,rpki,info Session { rpki1 10.0.0.10:3323 Prepare } session start 41287
 2026-12-01 10:57:07 route,rpki,info Group rpki1 cache reset start
 2026-12-01 10:57:07 route,rpki,info Session { rpki1 10.0.0.10:3323 Prepare } state change to Loading
 2026-12-01 10:57:07 route,rpki,info Group rpki1 cache reset done
 2026-12-01 10:57:07 route,rpki,info Session { rpki1 10.0.0.10:3323 Loading } sync created version: 2 id: 41287 serial: 17
 2026-12-01 10:57:07 route,rpki,info Session { rpki1 10.0.0.10:3323 Loading } state change to Sync
```

### 使用多个验证器 {#use-several-validators}

一个 RPKI 组可以有多个验证器：使用相同的 `group` 添加更多条目。该组一次只使用一个会话，其他条目保持 `idle` 状态。

- 使用 [`preference`](/docs/user-guides/routing-and-networking-protocols/unicast/rpki#preference) 最高的条目。设置了首选值的条目优先于未设置首选值的条目。
- 未设置首选值时，使用地址最小的条目；地址相同时，使用端口最小的条目。
- 禁用正在使用的条目后，该组会连接到下一个条目。
- 当正在使用的条目的验证器停止响应时，会话进入 `error` 状态，该组保留其数据。经过 `retry-interval` 后，路由器会再次尝试该验证器。如果该尝试也失败，则该组连接到下一个条目。
- 首选验证器恢复响应后，该组不会切换回去。若要返回该验证器，请禁用并启用正在使用的条目。

## 检查前缀 {#check-a-prefix}

[`rpki-check`](/docs/cli-reference/routing/rpki/rpki-check) 显示某组数据中某个前缀及其源 AS 的前缀源验证状态。在本示例中，验证器数据包含：前缀 192.0.2.0/24、源 AS 64497、最大长度 24 的 ROA；前缀 198.51.100.0/24、源 AS 64511 的 ROA；以及 203.0.113.0/24 没有 ROA：

```ros
[admin@MikroTik] > /routing/rpki/rpki-check group=rpki1 prefix=192.0.2.0/24 origin-as=64497
 valid
[admin@MikroTik] > /routing/rpki/rpki-check group=rpki1 prefix=192.0.2.128/25 origin-as=64497
 invalid
[admin@MikroTik] > /routing/rpki/rpki-check group=rpki1 prefix=198.51.100.0/24 origin-as=64497
 invalid
[admin@MikroTik] > /routing/rpki/rpki-check group=rpki1 prefix=203.0.113.0/24 origin-as=64497
 unknown
```

[`rpki-query`](/docs/cli-reference/routing/rpki/rpki-query) 列出覆盖某个前缀的 ROA：ROA 前缀、其最大长度和其源 AS。当 ROA 前缀与之相同或更短时，该 ROA 覆盖此前缀。使用 `exact` 时，仅列出与该前缀完全一致的 ROA。

当组中没有数据时（例如没有会话完成同步），这两个命令都会输出 `rpki group not ready`。

## 按源筛选 BGP 路由 {#filter-bgp-routes-by-origin}

在此示例中，路由器（AS 64496，10.0.12.1）从其上游提供商（AS 64497，10.0.12.2）接收路由。BGP 连接的 input filter 会针对 `rpki1` 组检查每条路由，并拒绝来源无效的路由：

```ros
/routing/filter/rule
add chain=bgp-in rule="rpki-verify rpki1"
add chain=bgp-in rule="if (rpki invalid) { reject } else { accept }"
/routing/bgp/instance
add name=bgp1 as=64496 router-id=10.0.12.1
/routing/bgp/connection
add name=upstream instance=bgp1 remote.address=10.0.12.2 \
    local.role=ebgp-customer input.filter=bgp-in
```

`rpki-verify` 为链中后续部分选择组。请将其放在匹配 `rpki` 的规则之前。如果链中没有 `rpki-verify`，则任何 `rpki` 状态都不会匹配，连 `unverified` 也不会匹配。所选组同样适用于 `jump` 和 `return`：既适用于所跳转到的链，也适用于返回后的调用链。详情请参阅 [Route Selection and Filtering](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering) 页面中的 `rpki-verify` 命令。

检查结果。每条路由的 `rpki` 属性显示其状态。被拒绝的路由仍保留在表中，并带有 `F`（filtered）标志：

```ros
[admin@MikroTik] > /routing/route/print where bgp
Flags: F - FILTERED, A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE,
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS      GATEWAY    AFI  ROUT  DISTANCE  SCOPE  TA  IMMEDIATE-GW
Ab 192.0.2.0/24     10.0.12.2  ip   main        20     40  10  10.0.12.2%ether2
Fb 192.0.2.128/25   10.0.12.2  ip   main        20     40  10  10.0.12.2%ether2
Ab 198.18.0.0/24    10.0.12.2  ip   main        20     40  10  10.0.12.2%ether2
Ab 198.18.1.0/24    10.0.12.2  ip   main        20     40  10  10.0.12.2%ether2
Fb 198.51.100.0/24  10.0.12.2  ip   main        20     40  10  10.0.12.2%ether2
Ab 203.0.113.0/24   10.0.12.2  ip   main        20     40  10  10.0.12.2%ether2
[admin@MikroTik] > /routing/route/print detail proplist=dst-address,rpki,bgp.as-path where bgp
Flags: F - FILTERED, A - ACTIVE; b - BGP
Ab dst-address=192.0.2.0/24 rpki=valid bgp.as-path="64497"

Fb dst-address=192.0.2.128/25 rpki=invalid bgp.as-path="64497"

Ab dst-address=198.18.0.0/24 rpki=valid bgp.as-path="64497,64498,64499"

Ab dst-address=198.18.1.0/24 rpki=unknown bgp.as-path="64497,64498"

Fb dst-address=198.51.100.0/24 rpki=invalid bgp.as-path="64497"

Ab dst-address=203.0.113.0/24 rpki=unknown bgp.as-path="64497"
```

192.0.2.128/25 为 `invalid`，因为其前缀长度超过 192.0.2.0/24 ROA 的最大长度。198.51.100.0/24 为 `invalid`，因为其 ROA 指定了另一个源 AS。验证器数据中还包含一条针对 198.18.0.0/24、源 AS 为 64499 的 ROA：源 AS 是路径的最后一个 AS，因此该路由为 `valid`。AS 路径为空的路由（例如来自 iBGP 对等体的路由）以本地 AS 作为其源 AS。源 AS 为 0 的 ROA 会使其覆盖的路由变为 `invalid`。

前缀起源验证状态如下：

- `valid` - 一个 ROA 覆盖该前缀，其起源 AS 是该路由的起源 AS，且前缀长度不超过 ROA 的最大长度。
- `invalid` - 至少有一个 ROA 覆盖该前缀，但没有任何一个对该路由有效：起源 AS 不同，或前缀长度超过最大长度。
- `unknown` - 没有 ROA 覆盖该前缀（RFC 6811 中的 NotFound）。
- `unverified` - 该组没有数据，例如因为其会话均未同步或数据已过期。路由上不显示 `rpki` 属性。匹配此状态以决定在缺少 RPKI 数据时路由的处理方式。`/routing/route/print` 不接受 `rpki=unverified`：使用 `where bgp and !rpki` 列出这些路由。

当验证器数据发生变化时，RouterOS 会重新检查路由：无需重置 BGP 会话，路由状态即可改变。

示例中的 `else { accept }` 分支接受 `valid`、`unknown` 和 `unverified` 路由。

## ASPA validation

ASPA 对象为客户 AS 授权一组提供商 AS。RouterOS 依据 ASPA 对象验证 BGP AS 路径，以检测前缀源验证无法检测的路由泄漏。ASPA 验证是前缀源验证的补充。同时使用两者可检测无效源和路由泄漏。

Prerequisites:

- 支持 RTR 协议版本 2 并提供经校验的 ASPA 数据的验证器。会话 `version` 为 `2`。
- 在 eBGP 连接上使用 [`local.role`](/docs/cli-reference/routing/bgp/connection#local.role) 设置的 RFC 9234 角色集：`ebgp-provider`、`ebgp-customer`、`ebgp-peer`、`ebgp-rs` 或 `ebgp-rs-client`。`ibgp`、`ibgp-rr` 和 `ebgp` 角色不提供 ASPA 验证所需的角色信息，因此使用这些角色的会话不会运行 ASPA 验证。ASPA 验证使用本地角色：对端无需确认该角色，且当对端不发送角色时会话同样能建立。参见[路由泄漏防护](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention)。
- 输入过滤链中的 `rpki-aspa-verify`。

以下示例为上一示例的连接添加 ASPA 验证。新链同时验证来自上游提供商的路由的前缀源和 AS 路径：

```ros
/routing/filter/rule
add chain=bgp-in-aspa rule="rpki-verify rpki1"
add chain=bgp-in-aspa rule="rpki-aspa-verify rpki1"
add chain=bgp-in-aspa rule="if (rpki invalid || rpki-aspa invalid) { reject } else { accept }"
/routing/bgp/connection
set [find name=upstream] input.filter=bgp-in-aspa
```

`rpki-verify` 命令选择用于前缀源验证的组。`rpki-aspa-verify` 命令选择用于 ASPA 验证的组。两个命令可使用同一个组。若链中没有 `rpki-aspa-verify`，则任何 `rpki-aspa` 状态都不匹配，`unverified` 也不例外。

该角色描述本地路由器：`local.role=ebgp-customer` 表示此路由器是客户，而对等体是其提供商。

### ASPA 验证状态 {#aspa-validation-states}

`rpki-aspa` 过滤属性和 [`rpki-aspa`](/docs/cli-reference/routing/route#rpki-aspa) 路由属性具有以下值：

检查取决于路由的来源方向，该方向由角色给出。对于来自客户、横向对等体、路由服务器或路由服务器客户端的路由，预期路径仅向上：路径中的每个 AS 都是其前一个 AS 的提供商。对于来自提供商的路由，预期路径先向上到达一个顶部 AS，然后仅向下。

- `valid` - The ASPA data authorizes each hop of the AS path for its direction.
- `invalid` - The ASPA data proves that the path breaks this rule: for a path that is expected to only
  go up, at least one AS is not an authorized provider of the AS before it; for a route from a provider,
  the path goes down and then up again. The route is likely a route leak.
- `unknown` - The path is neither proven valid nor invalid, because ASes of the path have no ASPA object.
- `unverified` - ASPA validation did not run, for example because the BGP session has no RFC 9234 role.
  The `/routing/route` output does not show the `rpki-aspa` attribute in this state.

ASPA validation only provides the state. The filter rules define the action. The `else` branch of the
example accepts routes with the `valid`, `unknown` and `unverified` state. Add stricter rules to handle
those states according to your routing policy.

### Verify ASPA validation

Check that the session uses version 2 with `/routing/rpki/session/print detail`, then check the ASPA
state of the routes:

```ros
/routing/route/print detail where rpki-aspa=invalid
```

The `rpki-check` and `rpki-query` commands check prefix origin data only. The ASPA state depends on the
complete AS path and the BGP role, so use the `rpki-aspa` route attribute or a filter rule to check it.

## Technical details

### Session states

The `state` field of [`/routing/rpki/session`](/docs/cli-reference/routing/rpki/session) shows:

- `idle` - The session is not connected, for example another entry of the group is used.
- `connecting` - The router opens the TCP connection to the validator.
- `prepare` - The router sent a Reset Query (for the complete data) or a Serial Query (for the changes)
  and waits for the Cache Response.
- `loading` - The router receives data.
- `sync` - The data is complete. The `session`, `serial` and `version` fields are shown.
- `error` - The connection failed, for example the validator does not listen on the port. A session
  that has not synchronized yet tries again after a few seconds. When a query of a synchronized session
  fails, the session connects again after `retry-interval`.

### Timers

- `refresh-interval` (default 3600 seconds, range 1 to 86400) - How often the router asks the validator
  for new data (an RTR serial query).
- `expire-interval` (default 7200 seconds, range 600 to 172800) - How long the data of a session stays
  valid when no update arrives. The `expires` field of the session counts it down, and each successful
  query starts it again.
- `retry-interval` (default 600 seconds, range 1 to 7200) - How long the router waits before it connects
  again after a failed query.

The router uses the configured intervals. The timer values that a version 1 or 2 validator sends
with its data do not change them.

When the validator stops answering, the session goes to the `error` state and the group keeps its data
until `expires` reaches zero. Then the group has no data: `rpki-check` prints `rpki group not ready` and
the routes are `unverified`.

A validator can also notify the router of new data. The router then asks for the changes without
waiting for the refresh interval.

### Where the connection goes

The RTR session is a TCP connection from the router to the validator, in the routing table of the
[`vrf`](/docs/user-guides/routing-and-networking-protocols/unicast/rpki#vrf) parameter (default `main`). The
[VRF](/docs/user-guides/routing-and-networking-protocols/vrf) page lists RPKI among the VRF-aware services. The connection is plain TCP: RouterOS has
no settings for an SSH, TLS or TCP-AO transport.

Properties of all menus: [`/routing/rpki`](/docs/user-guides/routing-and-networking-protocols/unicast/rpki),
[`/routing/rpki/session`](/docs/cli-reference/routing/rpki/session),
[`rpki-check`](/docs/cli-reference/routing/rpki/rpki-check),
[`rpki-query`](/docs/cli-reference/routing/rpki/rpki-query).
