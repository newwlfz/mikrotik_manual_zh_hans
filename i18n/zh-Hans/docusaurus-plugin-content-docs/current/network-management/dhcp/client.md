---
sidebar_key: "network-management/dhcp/client"
sidebar_position: 1
title: "DHCP Client"
description: "RouterOS DHCP Client 从 DHCP Server 获取接口的 IPv4 地址和网络设置。本页说明客户端从租约中应用的内容、请求和发送的选项、添加的路由，以及租约脚本示例。"
tags:
  - 'dhcp'
source: https://manual.mikrotik.com/docs/network-management/dhcp/client
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Sub-menu:** `/ip/dhcp-client`

DHCP Client 从 DHCP Server 获取接口的 IPv4 地址和网络设置。它通常用于将路由器连接到 ISP 或其他上游网络的接口，并且可在任何类以太网接口上启用。有关 DHCP 交互、租约和续租的工作方式，请参阅 [DHCP 概念](/docs/network-management/dhcp)。

当客户端获得租约时，它会将收到的设置应用到路由器：

- IP 地址和子网掩码作为动态地址添加到接口。
- 通过收到的网关生成的动态默认路由，或收到的无类静态路由（option 121），会添加到路由表。`add-default-route` 属性控制此行为。
- 收到的 DNS 服务器会添加到 DNS 解析器的动态服务器中（`use-peer-dns`），收到的 NTP 服务器会添加到 NTP 客户端的服务器中（`use-peer-ntp`）。

客户端会在租约到期前续租。当租约丢失或客户端被禁用时，动态地址和路由会被移除。

## 配置示例 {#configuration-examples}

### 简单的 DHCP 客户端 {#simple-dhcp-client}

在 ether1 接口上添加 DHCP 客户端：

```ros
/ip/dhcp-client/add interface=ether1
```

使用 `print detail` 查看客户端获取的租约及其收到的设置：

```ros
[admin@MikroTik] > /ip/dhcp-client/print detail
 0   name="client1" interface=ether1 add-default-route=yes default-route-distance=1
     default-route-tables=default check-gateway=none use-peer-dns=yes use-peer-ntp=yes
     allow-reconfigure=no use-broadcast=both dhcp-options=hostname,clientid
     status=bound address=192.168.0.65/24 gateway=192.168.0.1 dhcp-server=192.168.0.1
     primary-dns=192.168.0.1 primary-ntp=192.168.0.1 expires-after=9m44s
```

## DHCP 选项 {#dhcp-options}

客户端向 DHCP Server 请求以下选项：

- Option 1 - 子网掩码。
- Option 3 - 网关地址。
- Option 6 - DNS 服务器地址。
- Option 15 - 域名。
- Option 33 - 静态路由。
- Option 42 - NTP 服务器地址。
- Option 43 - 厂商特定信息。
- Option 121 - 无类别静态路由。
- Option 138 - CAPWAP 访问控制器地址。

客户端发送其 `dhcp-options` 属性中列出的选项，这些选项从 `/ip/dhcp-client/option` 中定义的选项里选取。有三个预定义选项：

| Name | Code | Value |
| :-- | --: | :-- |
| clientid\_duid | 61 | 0xff$(CLIENT\_DUID) |
| clientid | 61 | 0x01$(CLIENT\_MAC) |
| hostname | 12 | $(HOSTNAME) |

默认情况下，客户端发送 `hostname` 和 `clientid`：前者是作为主机名的路由器标识，后者是基于客户端接口 MAC 地址的客户端标识符。若要改用路由器的 DUID 来标识客户端（RFC 4361），请在 `dhcp-options` 中将 `clientid` 替换为 `clientid_duid`。选项值的语法与 DHCP Server 选项相同。这些选项值可包含的变量列于 [`/ip/dhcp-client/option`](/docs/cli-reference/ip/dhcp-client/option) 参考中。

## 属性 {#properties}

DHCP Client 的所有属性、状态值和命令均已在 [`/ip/dhcp-client`](/docs/cli-reference/ip/dhcp-client) CLI 参考中说明。客户端添加的路由还需要进一步说明。

### 来自租约的路由 {#routes-from-the-lease}

`add-default-route` 属性控制客户端从接收到的路由中添加哪些：

- `yes`（默认）：当服务器发送无类静态路由（选项 121）时，客户端会添加这些路由；否则，客户端会通过获取到的网关添加一条默认路由（选项 3）。当存在选项 121 时，按照 RFC 3442 的要求，选项 3 中的网关会被忽略，因此服务器必须在选项 121 中包含默认路由。
- `special-classless`：客户端会同时添加无类静态路由，并通过获取到的网关添加一条默认路由。当服务器发送不带默认路由的无类静态路由，而默认路由仍应来自选项 3 时，请使用该值。
- `no`：客户端不添加任何路由。

路由的距离由 `default-route-distance` 设置（默认为 1），并进入 `default-route-tables` 中列出的路由表。`default` 条目表示主路由表；当客户端接口属于某个 VRF 时，则表示该 VRF 的路由表。条目也可以单独设置自己的距离，例如 `default-route-tables=backup:5`。

如果已存在另一条默认路由，则使用距离较小的路由。当距离相同时，两条路由都处于活动状态，流量在两者之间分担（ECMP）。使用 `default-route-distance` 控制优先使用哪条路由，并使用 `check-gateway` 在网关无响应时停止使用该路由。

## 脚本示例 {#script-examples}

租约脚本可获取的变量列在 [`/ip/dhcp-client`](/docs/cli-reference/ip/dhcp-client) CLI 参考的 `script` 属性中。

### 租约脚本示例 {#lease-script-example}

本示例通过收到的网关为 `WAN1` 路由表添加默认路由，在网关发生变化时更新该路由，并在租约结束时将其删除。请先创建路由表，然后使用脚本添加客户端：

:::warning
请注意，某些变量在特定菜单中可能已被保留，无法在那里使用。详情请参阅[保留的变量名](/docs/developer-guides/scripting#reserved-variable-names)。
:::

```ros
/routing/table/add name=WAN1 fib
/ip/dhcp-client/add interface=ether2 add-default-route=no script={
    :local count [/ip/route/print count-only where comment="WAN1"]
    :if ($bound=1) do={
        :if ($count = 0) do={
            /ip/route/add gateway=$"gateway-address" comment="WAN1" routing-table=WAN1
        } else={
            :if ($count = 1) do={
                :local test [/ip/route/find where comment="WAN1"]
                :if ([/ip/route/get $test gateway] != $"gateway-address") do={
                    /ip/route/set $test gateway=$"gateway-address"
                }
            } else={
                :error "Multiple routes found"
            }
        }
    } else={
        /ip/route/remove [find comment="WAN1"]
    }
}
```

### 使用收到的 option 43 设置 ACS URL {#using-received-option-43-to-set-the-acs-url}

DHCP Server 可以在供应商特定信息选项（option 43）中发送 TR-069 自动配置服务器（ACS）的 URL。客户端脚本通过 `vendor-specific` 变量接收该选项，因此可以在租约绑定时设置 TR-069 客户端的 ACS URL。TR-069 客户端是一个单独的软件包。

```ros
/ip/dhcp-client/set [find interface=ether1] script={
    :if ($bound=1) do={
        /tr069-client/set acs-url=$"vendor-specific"
    }
}
```

### 租约子网之外的默认网关 {#default-gateway-outside-the-leased-subnet}

某些 DHCP Server 会发送不在租约子网内的网关（option 3）。例如，服务器提供 192.168.88.100/24，网关为 172.16.1.1。此时客户端添加的默认路由会保持非活动状态，因为无法访问该网关：

```ros
[admin@MikroTik] > /ip/route/print
Flags: D - DYNAMIC; I - INACTIVE, A - ACTIVE; c - CONNECT, d - DHCP
Columns: DST-ADDRESS, GATEWAY, DISTANCE
    DST-ADDRESS      GATEWAY     DISTANCE
DId 0.0.0.0/0        172.16.1.1         1
DAc 192.168.88.0/24  ether1             0
```

为使网关可达，请将租约地址再次添加为 /32 地址，并以该网关作为其网络。这会创建一条到网关的直连路由。请在客户端脚本中执行此操作，该脚本会接收租约地址、网关和接口：

```ros
/ip/dhcp-client/set [find interface=ether1] script={
    /ip/address/add address=($"lease-address" . "/32") network=$"gateway-address" interface=$interface
}
```

这个简短的脚本会在每次新租约时添加另一个地址。以下脚本只保留一个地址，并在租用地址或网关发生变化时替换它：

```ros
/ip/dhcp-client/set [find interface=ether1] script={
    /ip/address {
        :local ipId [find where comment="dhcpL address"]
        :if ($ipId != "") do={
            :if (!([get $ipId address] = ($"lease-address" . "/32") && [get $ipId network]=$"gateway-address")) do={
                remove $ipId
                add address=($"lease-address" . "/32") network=$"gateway-address" interface=$interface comment="dhcpL address"
            }
        } else={
            add address=($"lease-address" . "/32") network=$"gateway-address" interface=$interface comment="dhcpL address"
        }
    }
}
```
