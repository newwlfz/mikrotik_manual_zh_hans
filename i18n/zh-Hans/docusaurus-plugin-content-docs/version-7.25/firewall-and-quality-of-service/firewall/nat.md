---
title: "NAT"
description: "MikroTik RouterOS 中的 NAT 用于在私有网络与公共网络之间进行 IPv4 地址转换，既支持用于隐藏内部 IP 的源 NAT（masquerading），也支持用于将外部流量重定向到特定内部设备的目的 NAT。本文档介绍了配置规则、NAT 的类型以及连接跟踪问题的排查技巧。"
tags:
  - 'nat'
  - 'source-nat'
  - 'destination-nat'
source: https://manual.mikrotik.com/docs/7.25/firewall-and-quality-of-service/firewall/nat
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T04:34:40.398Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "memory"
---

网络地址转换（NAT）是一种互联网标准，允许局域网中的主机使用一组 IP 地址进行内部通信，并使用另一组 IP 地址进行外部通信。使用 NAT 的局域网称为 *NAT 网络*。要使 NAT 正常工作，每个 *NAT 网络* 中都应有一个 NAT 网关。NAT 网关（NAT 路由器）在数据包往返局域网的过程中执行 IP 地址重写。在 RouterOS 中，NAT 支持 IPv4。RouterOS 不支持 NAT64。

NAT 仅匹配连接的第一个数据包，连接跟踪会记住该操作，并对属于同一连接的所有其他数据包执行该操作。

:::danger
每当更改或添加 NAT 规则时，都应清除连接跟踪表；否则，在连接条目过期之前，NAT 规则可能看起来未正常工作。
:::

## NAT 类型 {#types-of-nat}

![](/img/cb0fefc65cae6a3e.webp)

NAT 有两种类型：

- **源 NAT 或 srcnat。**此类 NAT 作用于源自经 NAT 转换的网络的数据包。NAT 路由器会在 IP 数据包经过路由器时，将其私有源地址替换为新的公网 IP 地址。对反向传输的应答数据包则应用相反的操作。
- **目标 NAT 或 dstnat。**此类 NAT 作用于发往经 NAT 转换的网络的数据包。它最常用于使私有网络中的主机可从互联网访问。执行 dstnat 的 NAT 路由器会在 IP 数据包经过路由器前往私有网络时，替换该数据包的目标 IP 地址。

自 RouterOS v7 起，防火墙 NAT 新增了 *INPUT* 和 *OUTPUT* 两条链，本机运行的应用程序接收和发送的数据包会经过这两条链：

- **input** - 用于处理从某个接口进入路由器、且目标 IP 地址为路由器自身某个地址的数据包。经过路由器的数据包不会按照 input 链的规则处理。
- **output** - 用于处理由路由器产生并通过某个接口离开路由器的数据包。经过路由器的数据包不会按照 output 链的规则处理。

### 目的地址 NAT {#destination-nat}

![](/img/6cea619bfc3c118c.webp)

网络地址转换通过修改数据包 IP 报头中的网络地址信息来完成。下面来看一个常见场景：网络管理员希望从互联网访问办公服务器。

要允许从互联网连接到本地 IP 为 10.0.0.3 的办公服务器，此时必须在办公网关路由器上配置一条目的地址转换规则：

```ros
/ip/firewall/nat/add chain=dstnat action=dst-nat dst-address=172.16.16.1 dst-port=22 to-addresses=10.0.0.3 protocol=tcp
```

上述规则的含义是：当入站连接请求 TCP 端口 22 且目的地址为 172.16.16.1 时，使用 *dst-nat* 动作，并将数据包重定向到本地 IP 地址为 10.0.0.3、端口为 22 的设备。

:::tip
若只想允许来自家中 PC 的访问，可以用 *“src-address=192.168.88.1”* 改进 *dst-nat* 规则，该地址（在本例中）是家中 PC 的公网 IP 地址。这样也被认为更安全！
:::

### 源 NAT {#source-nat}

如果希望把本地设备隐藏在上游 ISP 分配的公网 IP 地址之后，应配置 MikroTik 路由器的源网络地址转换（masquerading）功能。
假设要将办公室的计算机和服务器都隐藏在公网 IP 172.16.16.1 之后，规则将如下所示：

```ros
/ip/firewall/nat/add chain=srcnat src-address=10.0.0.0/24 action=src-nat to-addresses=172.16.16.1 out-interface=WAN
```

现在，ISP 将看到所有以 IP 172.16.16.1 发出的请求，而看不到你 LAN 网络的 IP 地址。

#### Masquerade

防火墙 NAT `action=masquerade` 是 `action=srcnat` 的一个独特变体。它专为公网 IP 可能随机变化的场景而设计，例如 DHCP 服务器更改了分配的 IP，或 PPPoE 隧道在断开连接后获得不同的 IP，简而言之——**当公网 IP 为动态时**。

```ros
/ip/firewall/nat/add chain=srcnat src-address=10.0.0.0/24 action=masquerade out-interface=WAN
```

每当接口断开连接和/或其 IP 地址发生变化时，路由器都会清除与该接口相关的所有 masquerade 连接跟踪条目，从而缩短公网 IP 变化后的系统恢复时间。如果使用 `srcnat` 而不是 `masquerade`*,* 连接跟踪条目会保留，链路故障后连接可以直接恢复。

遗憾的是，当主链路断开后连接被路由到其他链路时，这可能会给不稳定的链路带来一些问题。在这种情况下，可能会发生以下情况：

- 断开连接时，所有相关的连接跟踪条目都会被清除。
- 来自每个已清除（先前经过 masquerade）的连接的下一个数据包会以 *new* 状态进入防火墙；并且，如果主接口尚未恢复，该数据包将通过备用路由（如果有）发出，从而创建一个新的 masquerade 连接。
- 主链路恢复，路由重新走主链路，因此属于现有连接的数据包会经主接口发送而不再经过 masquerade，从而将本地 IP 泄露到公网。

为规避这种情况，可以创建一条 **blackhole** 路由，用以替代在断开连接时可能消失的路由。

位于启用 NAT 的路由器之后的主机不具备真正的端到端连通性。因此，在存在 NAT 的场景中，部分互联网协议可能无法正常工作。需要从私有网络外部发起 TCP 连接的服务，或无状态协议（如 UDP），都可能受到影响。

为克服这些限制，RouterOS 内置了许多所谓的 NAT helpers，可为各种协议实现 NAT 穿越。

:::tip
尽管 Source NAT 与 masquerading 执行相同的基本功能：将一个地址空间映射到另一个地址空间，但具体细节略有不同。最明显的是，masquerading 会从数据包出口接口所绑定的 IP 地址中，为出站数据包选择源 IP 地址。
:::

#### CGNAT (NAT444)

![](/img/835ed7e13ebaaa1f.webp)

为应对 IPv4 地址枯竭，部署了 RFC 6598。其思路是在运营商网络内部使用共享的 100.64.0.0/10 地址空间，并在运营商的边缘路由器上执行 NAT，转换为单个公网 IP 或公网 IP 段。

由于此类部署的特性，它也被称为 NAT444，以区别于“普通”NAT 环境下的 NAT44 网络。其中涉及三个不同的 IPv4 地址空间。

在 RouterOS 上配置 CGNAT 与任何其他常规源 NAT 配置并无不同：

```ros
/ip/firewall/nat
 add chain=srcnat action=src-nat src-address=100.64.0.0/10 to-address=2.2.2.2 out-interface=<public_if>
```

Where:

- 2.2.2.2 - 公网 IP 地址。
- public\_if - 运营商边缘路由器上连接互联网的接口。

NAT444 的优势显而易见：使用的公共 IPv4 地址更少。但该技术也存在重大缺点：

- 执行 CGNAT 的服务提供商路由器需要为所有地址转换维护状态表：这会占用大量内存和 CPU 资源。
- 主机游戏问题。当两个使用同一外部公共 IPv4 地址的用户尝试互相连接时，某些游戏会失败。
- 出于法律原因跟踪用户意味着需要额外记录日志，因为多个家庭共用一个公共地址。
- 任何需要入站连接的功能都会失效。虽然普通 NAT 下已是如此，但最终用户通常仍可在其 NAT 路由器上设置端口转发。CGNAT 使这不再可能。这意味着此处无法托管 Web 服务器，且 IP 电话默认也无法接听呼入电话。
- 一些 Web 服务器只允许来自同一公共 IP 地址的最大连接数，以此抵御 SYN floods 等 DoS 攻击。使用 CGNAT 时，该限制会更频繁地达到，某些服务的质量可能较差。
- 6to4 需要全球可达的地址，在采用拓扑范围受限地址的网络中无法工作。

具有共享地址空间源地址或目的地址的数据包不得跨服务提供商边界转发。服务提供商必须在入站链路上过滤此类数据包。在 RouterOS 中，可通过边缘路由器上的防火墙过滤器轻松实现：

```ros
/ip/firewall/filter
 add chain=input src-address=100.64.0.0/10 action=drop in-interface=<public_if>
 add chain=output dst-address=100.64.0.0/10 action=drop out-interface=<public_if>
 add chain=forward src-address=100.64.0.0/10 action=drop in-interface=<public_if>
 add chain=forward src-address=100.64.0.0/10 action=drop out-interface=<public_if>
 add chain=forward dst-address=100.64.0.0/10 action=drop out-interface=<public_if>
```

服务提供商可能被要求记录映射地址，而在大型 CGN 部署网络中，这可能是个问题。幸运的是，RFC 7422 提出了一种管理 CGN 转换的方法，可显著减少所需的日志记录量，同时为滥用响应提供可追溯性。

RFC 规定，CGN 不必记录每个连接，而是可以确定性地将客户私有地址（在 CGN 面向客户的接口上收到，又称内部侧）映射到扩展了端口范围的公共地址。

这意味着必须添加单独的 NAT 规则来实现各个映射，如下例所示：

|  |  |
| :-- | :-- |
| **内部 IP** | **外部 IP/端口范围** |
| 100.64.0.1 | 2.2.2.2:5000-5199 |
| 100.64.0.2 | 2.2.2.2:5200-5399 |
| 100.64.0.3 | 2.2.2.2:5400-5599 |
| 100.64.0.4 | 2.2.2.2:5600-5799 |
| 100.64.0.5 | 2.2.2.2:5800-5999 |

建议改用脚本，而不是手动编写规则。以下示例可适配您环境中的任何需求。

```ros
{
######## Adjustable values #########
:local StartingAddress 100.64.0.1
:local ClientCount 5
:local AddressesPerClient 2
:local PublicAddress 2.2.2.2
:local StartingPort 5000
:local PortsPerAddress 200
####################################

# All client chain jump
/ip/firewall/nat/add chain=srcnat action=jump jump-target=clients \
    src-address="$StartingAddress-$($StartingAddress + ($ClientCount * $AddressesPerClient) - 1)"

:local currentPort $StartingPort

:for c from=1 to=$ClientCount do={
    # Specific client chain jumps
    :if ($AddressesPerClient > 1) do={
      /ip/firewall/nat/add chain=clients action=jump jump-target="client-$c" \
      src-address="$($StartingAddress + ($AddressesPerClient * ($c - 1)))-$($StartingAddress + ($AddressesPerClient * $c -1))"
    } else={
      /ip/firewall/nat/add chain=clients action=jump jump-target="client-$c" \
      src-address="$($StartingAddress + ($AddressesPerClient * ($c - 1)))"
    }

    # Translation rules
    :for a from=1 to=$AddressesPerClient do={
      /ip/firewall/nat/add chain="client-$c" action=src-nat protocol=tcp \
      src-address="$($StartingAddress + (($c -1) * $AddressesPerClient) + $a - 1)" to-address=$PublicAddress to-ports="$currentPort-$($currentPort + $PortsPerAddress - 1)"
      /ip/firewall/nat/add chain="client-$c" action=src-nat protocol=udp \
      src-address="$($StartingAddress + (($c -1) * $AddressesPerClient) + $a - 1)" to-address=$PublicAddress to-ports="$currentPort-$($currentPort + $PortsPerAddress - 1)"
      :set currentPort ($currentPort + $PortsPerAddress)
    }
}
}
```

六个本地值均可调整。脚本既可以直接粘贴到终端中，也可以保存在系统的脚本（Script）部分，以便日后需要重新生成配置时使用。

执行后，应得到一组规则：

```ros
[admin@MikroTik] > ip firewall nat print
Flags: X - disabled, I - invalid; D - dynamic
 0    chain=srcnat action=jump jump-target=clients
      src-address=100.64.0.1-100.64.0.10

 1    chain=clients action=jump jump-target=client-1
      src-address=100.64.0.1-100.64.0.2

 2    chain=client-1 action=src-nat to-addresses=2.2.2.2 to-ports=5000-5199
      protocol=tcp src-address=100.64.0.1

 3    chain=client-1 action=src-nat to-addresses=2.2.2.2 to-ports=5000-5199
      protocol=udp src-address=100.64.0.1

 4    chain=client-1 action=src-nat to-addresses=2.2.2.2 to-ports=5200-5399
      protocol=tcp src-address=100.64.0.2

 5    chain=client-1 action=src-nat to-addresses=2.2.2.2 to-ports=5200-5399
      protocol=udp src-address=100.64.0.2

 6    chain=clients action=jump jump-target=client-2
      src-address=100.64.0.3-100.64.0.4

 7    chain=client-2 action=src-nat to-addresses=2.2.2.2 to-ports=5400-5599
      protocol=tcp src-address=100.64.0.3

 8    chain=client-2 action=src-nat to-addresses=2.2.2.2 to-ports=5400-5599
      protocol=udp src-address=100.64.0.3

 9    chain=client-2 action=src-nat to-addresses=2.2.2.2 to-ports=5600-5799
      protocol=tcp src-address=100.64.0.4

10    chain=client-2 action=src-nat to-addresses=2.2.2.2 to-ports=5600-5799
      protocol=udp src-address=100.64.0.4

11    chain=clients action=jump jump-target=client-3
      src-address=100.64.0.5-100.64.0.6

12    chain=client-3 action=src-nat to-addresses=2.2.2.2 to-ports=5800-5999
      protocol=tcp src-address=100.64.0.5

13    chain=client-3 action=src-nat to-addresses=2.2.2.2 to-ports=5800-5999
      protocol=udp src-address=100.64.0.5

14    chain=client-3 action=src-nat to-addresses=2.2.2.2 to-ports=6000-6199
      protocol=tcp src-address=100.64.0.6

15    chain=client-3 action=src-nat to-addresses=2.2.2.2 to-ports=6000-6199
      protocol=udp src-address=100.64.0.6

[...]
```

#### Hairpin NAT

发夹网络地址转换（*NAT Loopback*）指的是 LAN 中的设备通过网关路由器的公网 IP 地址访问 LAN 中的另一台主机。

![](/img/6cea619bfc3c118c.webp)

在上面的示例中，网关路由器具有以下 `dst-nat` 配置规则：

```ros
/ip/firewall/nat/add chain=dstnat action=dst-nat dst-address=172.16.16.1 dst-port=443 to-addresses=10.0.0.3 to-ports=443 protocol=tcp
```

当家庭 PC 上的用户与 Web 服务器建立连接时，路由器按配置执行 DST NAT：

1. 客户端发送一个数据包，其源 IP 地址为 192.168.88.1，目的 IP 地址为 172.16.16.1，端口为 443，以请求一些 Web 资源。
2. 路由器对该数据包执行目的 NAT，将其目的地址转换为 10.0.0.3，并相应替换数据包中的目的 IP 地址。源 IP 地址保持不变：192.168.88.1。
3. 服务器对客户端的请求作出应答，应答数据包的源 IP 地址为 10.0.0.3，目的 IP 地址为 192.168.88.1。
4. 路由器判断该数据包属于之前的连接，撤销目的 NAT，并将原始目的 IP 地址写入源 IP 地址字段。目的 IP 地址为 192.168.88.1，源 IP 地址为 172.16.16.1。
5. 客户端收到其期望的应答数据包，连接建立。

![](/img/8e40bd6d38f0e7d5.webp)

但当与 Web 服务器处于同一网络的客户端请求连接到 Web 服务器的**公网** IP 地址时，会出现一个**问题**：

1. 客户端发送一个数据包，其源 IP 地址为 10.0.0.2，目的 IP 地址为 172.16.16.1，端口为 443，以请求一些 Web 资源。
2. 路由器对该数据包执行目的 NAT，将其目的地址转换为 10.0.0.3，并相应替换数据包中的目的 IP 地址。源 IP 地址保持不变：10.0.0.2。
3. 服务器对客户端的请求作出应答。然而，该请求的源 IP 地址与 Web 服务器处于同一子网。Web 服务器不会将应答发回路由器，而是直接发回 10.0.0.2，且应答中的源 IP 地址为 10.0.0.3。
4. 客户端收到该应答数据包，但将其丢弃，因为它期望收到来自 172.16.16.1 的数据包，而不是来自 10.0.0.3 的数据包。

要解决此问题，将按如下方式配置一条新的 *src-nat* 规则（即 hairpin NAT 规则）：

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat dst-address=10.0.0.3 out-interface=LAN protocol=tcp src-address=10.0.0.0/24
```

配置上述规则后：

1. 客户端向目的 IP 地址 172.16.16.1 的 443 端口发送一个源 IP 地址为 10.0.0.2 的数据包，以请求某些 Web 资源。
2. 路由器对数据包执行目的 NAT，将其转换为 10.0.0.3，并相应地替换数据包中的目的 IP 地址。同时，路由器对数据包执行源 NAT，并用其 LAN 接口上的 IP 地址替换数据包中的源 IP 地址。此时目的 IP 地址为 10.0.0.3，源 IP 地址为 10.0.0.1。
3. Web 服务器响应该请求，并将源 IP 地址为 10.0.0.3 的应答发送回路由器 LAN 接口的 IP 地址 10.0.0.1。
4. 路由器判断该数据包属于先前的连接，于是撤销源 NAT 和目的 NAT 转换，并将原始目的 IP 地址 172.16.16.1 填入源 IP 地址字段，将原始源 IP 地址 10.0.0.2 填入目的 IP 地址字段。

### Endpoint-Independent NAT

端点无关 NAT 会在源 NAT 中创建映射，并对所有源 IP 和端口相同的后续数据包使用同一映射。该映射通过以下规则创建：

```ros
/ip/firewall/nat
add action=endpoint-independent-nat chain=srcnat out-interface=WAN protocol=udp
```

目标 NAT 映射允许执行源无关过滤，从而可将来自任意源的数据包从 WAN 转发到映射的内部 IP 和端口。以下规则启用过滤：

```ros
/ip/firewall/nat
add action=endpoint-independent-nat chain=dstnat in-interface=WAN protocol=udp
```

:::danger
端点无关 NAT 仅适用于 UDP 协议。
:::

此外，endpoint-independent-nat 还可接受其他几个参数：

- `randomize-port` - 随机化连接将映射到的公网端口。

更多信息请参阅 [RFC 5128](https://www.ietf.org/rfc/rfc5128.txt) 第 2.2.3 节和第 2.2.5 节

## NAT 助手 {#nat-helpers}

位于启用 NAT 的路由器后面的主机不具备真正的端到端连通性。因此，某些 Internet 协议在 NAT 场景中可能无法正常工作。为克服这些限制，RouterOS 内置了多个 NAT 助手，可为各种协议实现 NAT 穿越。

NAT 助手可通过 `/ip/firewall/service-ports` 菜单管理。

可用的 NAT 助手列表：

| 助手 | 说明 |
| :-- | :-- |
| **FTP** | FTP 服务助手 |
| **H323** | H323 服务助手 |
| **IRC** | IRC 服务助手 |
| **PPTP** | PPTP (GRE) 隧道助手 |
| **UDPLITE** | UDP-Lite 服务助手 |
| **DCCP** | DCCP 服务助手 |
| **SCTP** | SCTP 服务助手 |
| **SIP** | SIP 助手。附加选项：`sip-direct-media` 允许将 RTP 媒体流重定向为直接从主叫方发送到被叫方。默认值为 `yes`。`sip-timeout` 允许调整 SIP UDP 连接的 TTL。默认值：1 小时。在某些环境中，需要减小该值。 |
| **TFTP** | TFTP 服务助手 |
| **RTSP** | RTSP 服务助手 |

:::warning
如果未启用连接跟踪，防火墙服务端口将显示为不活动。

**警告：** **udplite**、**dccp** 和 **sctp** 是连接跟踪的内置服务。由于它们不是单独加载的模块，因此无法单独禁用；它们会随连接跟踪一起被禁用。
:::
