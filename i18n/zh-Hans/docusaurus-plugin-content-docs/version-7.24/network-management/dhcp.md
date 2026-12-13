---
title: "DHCP"
description: 'The MikroTik RouterOS documentation page describes the DHCP client functionality, explaining how to configure and manage IP address assignment via DHCP. It covers client properties such as default route handling, DNS/NTP integration, and VLAN priority settings, along with read-only status indicators like assigned IP addresses and DHCP server details.'
tags:
  - 'dhcp'
source: https://manual.mikrotik.com/docs/7.24/network-management/dhcp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T22:36:41.953Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## DHCP Client

### 摘要 {#summary}

**子菜单：** `/ip/dhcp-client`

DHCP（Dynamic Host Configuration Protocol）用于在网络中便捷地分发 IP 地址。MikroTik RouterOS 的实现同时包含服务器和客户端部分，并符合 RFC 2131。

MikroTik RouterOS DHCP Client 可在任意类似以太网的接口上启用。该客户端将接受一个地址、子网掩码、默认网关和两个 DNS 服务器地址。接收到的 IP 地址将连同相应的子网掩码添加到接口。默认网关将作为动态条目添加到路由表。如果 DHCP Client 被禁用或未续租地址，动态默认路由将被删除。如果在 DHCP Client 获取默认路由之前已安装默认路由，则 DHCP Client 获取的路由将显示为无效。

RouterOS DHCP Client 请求以下选项：

- Option 1 - 子网掩码。
- Option 3 - 网关地址。
- Option 6 - DNS 服务器地址。
- Option 15 - 域名。
- Option 33 - 静态路由。
- Option 42 - NTP 服务器地址。
- Option 43 - 厂商特定信息。
- Option 121 - 无类别静态路由。
- Option 138 - CAPWAP 访问控制器地址。

### DHCP 选项 {#dhcp-options}

DHCP Client 可以设置发送给 DHCP Server 的选项，例如主机名和 MAC 地址。语法与 DHCP Server 选项相同。

目前，选项中有三个变量可用：

- HOSTNAME。
- CLIENT\_MAC - 客户端接口 MAC 地址。
- CLIENT\_DUID - 路由器的客户端 DUID，与 DHCPv6 客户端所用的相同。符合 RFC4361。

DHCP Client 的默认选项包括以下内容：

| 名称 | 代码 | 值 |
| :-- | --: | :-- |
| clientid\_duid | 61 | 0xff$(CLIENT\_DUID) |
| clientid | 61 | 0x01$(CLIENT\_MAC) |
| hostname | 12 | $(HOSTNAME) |

### 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **add-default-route** (*yes \| no \| special-classless*; Default: **yes**) | 是否在路由表中安装从 DHCP Server 收到的默认路由。默认情况下，RouterOS 客户端遵循 RFC，如果收到无类选项 121，则忽略选项 3。要强制客户端不忽略选项 3，请设置 <em>special-classless</em>。此参数在 v6rc12+ 中可用<ul><li><strong>yes</strong> - 如果收到无类路由则添加，否则添加默认路由（旧行为）</li><li><strong>special-classless</strong> - 如果收到无类路由，则同时添加无类路由和默认路由（MS 风格）</li></ul> |
| **allow-reconfigure** (*yes \| no*; Default: **no**) | 允许接收来自 DHCP Server 的 Reconfigure（forcerenew）消息。现有 dhcp-client 发生更改时，请续订租约。 |
| **check-gateway** *(none \| arp \| bfd \| ping***;** Default: **none)** | 检查路由[网关可达性](/docs/user-guides/routing-and-networking-protocols/routing-decision)的方法。 |
| **client-id** (*string*; Default: ) | 对应于网络管理员或 ISP 建议的设置。如果未指定，将发送客户端的 MAC 地址。 |
| **comment** (*string*; Default: ) | 客户端的简短描述。 |
| **default-route-tables** (*table:distance*; Default: *default*) | 必须添加默认路由的路由表列表。表名前面可以加上“:x”，其中 x 表示安装该路由时使用的距离。 |
| **default-route-distance** (*integer:0..255*; Default: ) | 默认路由距离。 |
| **disabled** (*yes \| no*; Default: **yes**) | 客户端是否已禁用。 |
| **dscp** (*integer:0..63*; Default: **0**) | 设置发出的 DHCP Client 数据包的 DSCP（Differentiated Services Code Point）值。该值是 IP 头的一部分，用于指示网络流量所需的服务质量（QoS）级别。 |
| **host-name** (*string*; Default: ) | 客户端的主机名会发送给 DHCP Server。如果未指定，将使用客户端的系统标识。 |
| **interface** (*string*; Default: ) | DHCP Client 运行的接口。 |
| **name** (*string;*Default:) | DHCP Client 的名称；如果未指定，由 RouterOS 生成。 |
| **script** (*script*; Default: ) | 当 DHCP Client 获取新租约或丢失现有租约、收到的网关地址或 DNS 服务器列表发生变化时，执行脚本。事件脚本可访问的变量：<ul><li>bound - 1 - 已添加/更改租约；0 - 已删除租约</li><li>server-address - 服务器地址</li><li>lease-address - 服务器提供的租约地址</li><li>interface - 配置客户端的接口名称</li><li>gateway-address - 服务器提供的网关地址</li><li>vendor-specific - 存储从 DHCP Server 收到的选项 43 的值</li><li>lease-options - 从服务器收到的选项数组</li></ul><a href="#example"><code>Example &gt;&gt;</code></a> |
| **use-broadcast** (*always* \| *both* \| *never*; Default: **both**) | 是否在 DHCPDISCOVER 和 DHCPREQUEST 消息中设置 <em>broadcast</em> 位。<br/><em>always - broadcast</em> 位始终设置<br/><em>both - broadcast</em> 位仅在前 15 秒设置<br/><em>never - broadcast</em> 位不设置 |
| **use-peer-dns** (*yes \| no*; Default: **yes**) | 是否接受 [DHCP Server](/docs/network-management/dhcp#dhcp-server) 通告的 [DNS](/docs/network-management/dns) 设置。（将覆盖 `/ip/dns` 子菜单中的设置。） |
| **use-peer-ntp** (*yes \| no*; Default: **yes**) | 是否接受 [DHCP Server](/docs/network-management/dhcp#dhcp-server) 通告的 [NTP](/docs/system-information-and-utilities/ntp) 设置。（将覆盖 `/system/ntp/client` 子菜单中的设置。） |
| **vlan-priority** (*integer:0..7*; Default: **0**) | 如果 DHCP Client 运行在 [VLAN 接口](/docs/bridging-and-switching/vlan)（/interface/vlan）上，可以指定优先级代码点（PCP）值。PCP 是 VLAN 头中的 3 位字段，用于标记 VLAN 内数据包的优先级，从而对流量进行相应的优先级排序。此设置仅适用于 VLAN 接口，并影响发出的 DHCP Client 数据包的优先级。 |

#### 只读属性 {#read-only-properties}

| 属性 | 描述 |
| :-- | :-- |
| **address** (*IP/Netmask*) | 由 DHCP Server 分配给 DHCP Client 的 IP 地址和子网掩码。 |
| **dhcp-server** (*IP*) | DHCP Server 的 IP 地址。 |
| **expires-after** (*time*) | 租约到期的时间（由 DHCP Server 指定）。 |
| **gateway** (*IP*) | 由 DHCP Server 分配的网关 IP 地址。 |
| **invalid** (*yes \| no*) | 显示配置是否无效。 |
| **netmask** (*IP*) |  |
| **primary-dns** (*IP*) | 由 DHCP Server 分配的第一个 DNS 解析器的 IP 地址。 |
| **primary-ntp** (*IP*) | 由 DHCP Server 分配的主 NTP 服务器的 IP 地址。 |
| **secondary-dns** (*IP*) | 由 DHCP Server 分配的第二个 DNS 解析器的 IP 地址。 |
| **secondary-ntp** (*IP*) | 由 DHCP Server 分配的辅助 NTP 服务器的 IP 地址。 |
| **status** (*bound \| error \| rebinding... \| requesting... \| searching... \| stopped*) | 显示 DHCP Client 的状态。 |
| **reconfigure-key**(string) | 重新配置认证密钥。 |
| **reconfigure-last-counter** *(integer)* | 已接收的 Reconfigure（forcerenew）消息计数。 |
| **custom-source-mac-address** *(MAC)* | DHCP Client 使用的自定义源 MAC 地址。 |
| **custom-hostname-suffix** *(string)* | 追加到发送给 DHCP Server 的主机名后的后缀。 |
| **caps-managers** *(string)* | 通过 DHCP 选项 138 发现的 CAPsMAN 控制器地址列表。 |

#### 菜单特定命令 {#menu-specific-commands}

| 属性 | 说明 |
| :-- | :-- |
| **release** (*numbers*) | 释放当前绑定并重启 DHCP 客户端 |
| **renew** (*numbers*) | 续租当前租约。如果续租操作未成功，客户端会尝试重新初始化租约（即启动租约请求过程（rebind），如同尚未收到 IP 地址一样） |

### 配置示例 {#configuration-examples}

#### 简单的 DHCP 客户端 {#simple-dhcp-client}

在 ether1 接口上添加 DHCP 客户端：

```ros
/ip/dhcp-client/add interface=ether1 disabled=no
```

接口添加后，可使用“print”或“print detail”命令查看 DHCP Client 获取了哪些参数：

```ros
[admin@MikroTik] /ip/dhcp-client> print detail
Flags: X - disabled, I - invalid 
 0   interface=ether1 add-default-route=yes use-peer-dns=yes use-peer-ntp=yes
     status=bound address=192.168.0.65/24 gateway=192.168.0.1
     dhcp-server=192.168.0.1 primary-dns=192.168.0.1 primary-ntp=192.168.0.1
     expires-after=9m44s 
[admin@MikroTik] /ip/dhcp-client>
```

:::warning
如果 DHCP Client 使用的接口属于 VRF 配置的一部分，则默认路由以及从 DHCP Server 接收的其他路由将添加到 VRF 路由表中。
:::

DHCP Client 状态可通过以下命令查看：

```ros
/ip/dhcp-client/print detail 
```

#### 租约脚本示例 {#lease-script-example}

当 DHCP client 获取新租约或丢失现有租约时，可以执行脚本。以下示例脚本会自动添加一条带有 routing-table=WAN1 的默认路由，并在租约到期或被移除时将其删除。

:::warning
请注意，某些变量在特定菜单中可能为保留变量，无法在这些菜单中使用。更多信息请见[此处](/docs/developer-guides/scripting#reserved-variable-names)。
:::

```ros
/ip/dhcp-client
add add-default-route=no dhcp-options=hostname,clientid disabled=no interface=ether2 script="{\r\
    \n    :local rmark \"WAN1\"\r\
    \n    :local count [/ip/route/print count-only where comment=\"WAN1\"]\r\
    \n    :if (\$bound=1) do={\r\
    \n        :if (\$count = 0) do={\r\
    \n            /ip/route/add gateway=\$\"gateway-address\" comment=\"WAN1\" routing-table=\$rmark\r\
    \n        } else={\r\
    \n            :if (\$count = 1) do={\r\
    \n                :local test [/ip/route/find where comment=\"WAN1\"]\r\
    \n                :if ([/ip/route/get \$test gateway] != \$\"gateway-address\") do={\r\
    \n                    /ip/route/set \$test gateway=\$\"gateway-address\"\r\
    \n                }\r\
    \n            } else={\r\
    \n                :error \"Multiple routes found\"\r\
    \n            }\r\
    \n        }\r\
    \n    } else={\r\
    \n        /ip/route/remove [find comment=\"WAN1\"]\r\
    \n    }\r\
    \n}\r\
    \n"
```

#### 使用收到的 Option 43 设置 ACS URL {#using-received-option-43-to-set-the-acs-url}

当 DHCP client 租约绑定后，如果 DHCP server 发送的选项已配置为发送该 URL，则可以在 TR069 客户端设置中设置 *自动配置服务器（ACS）* URL。示例如下：

```ros
:if ($bound=1) do={
/tr069-client/set acs-url=$"vendor-specific"
}
```

#### 当 “router”（option3）来自不同子网时解析默认网关 {#resolve-default-gateway-when-router-option3-is-from-a-different-subnet}

在某些情况下，管理员往往会设置 “router” 选项，而该选项无法通过所提供的 IP 子网解析。例如，DHCP Server 向客户端提供 192.168.88.100/24，并将 option 3 设置为 172.16.1.1。这将导致默认路由无法解析：

```ros
 #      DST-ADDRESS        PREF-SRC        GATEWAY            DISTANCE
 0  DS  0.0.0.0/0                          172.16.1.1              1
 1 ADC  192.168.88.0/24    192.168.88.100  ether1 
```

要解决此问题，需要添加一条 /32 路由，以便通过 ether1 解析网关；每次 DHCP Client 获取地址时，运行下方脚本即可完成此操作。

```ros
/system/script/add name="dhcpL" source={ /ip/address/add address=($"lease-address" . "/32") network=$"gateway-address" interface=$interface }
```

现在可以进一步扩展脚本，检查该地址是否已存在，并在需要更改时移除旧地址。

```ros
/system/script/add name="dhcpL" source={ 
  /ip/address {
    :local ipId [find where comment="dhcpL address"]
    :if ($ipId != "") do={
      :if (!([get $ipId address] = ($"lease-address" . "/32") && [get $ipId network]=$"gateway-address" )) do={
        remove $ipId;
        add address=($"lease-address" . "/32") network=$"gateway-address" \
          interface=$interface comment="dhcpL address"
      }
    } else={
      add address=($"lease-address" . "/32") network=$"gateway-address" \
        interface=$interface comment="dhcpL address"
    }
  }
}
```

## DHCPv6 客户端 {#dhcpv6-client}

### 摘要 {#summary-1}

**子菜单：** `/ipv6/dhcp-client`

RouterOS 中的 DHCP-client 既可作为 DHCPv6-client，也可作为 DHCP-PD 客户端。因此，它既能从 DHCP-PD 服务器获取前缀，也能从 DHCPv6 服务器获取 DHCPv6 有状态地址。

### 属性 {#properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **add-default-route** (*yes \| no*; Default: **no**) | 是否在客户端连接后添加默认 IPv6 路由。 |
| **allow-reconfigure** (*yes \| no*; Default: **no**) | 允许接收来自 DHCP Server 的 Reconfigure（forcerenew）消息。 |
| **default-route-tables** (*table:distance*; Default: main) | 默认路由需要添加到的路由表列表。表名可加上 “:x” 前缀，其中 x 表示安装该路由时使用的距离。 |
| **comment** (*string*; Default: ) | 客户端的简短描述 |
| **disabled** (*yes \| no*; Default: **no**) |  |
| **interface** (*string*; Default: ) | 运行 DHCPv6 客户端的接口。 |
| **pool-name** (*string*; Default: ) | 用于添加接收到的 IPv6 前缀的 [IPv6 pool](/docs/cli-reference/ipv6/pool) 名称 |
| **pool-prefix-length** (*integer*; Default: ) | 为 [IPv6 pool](/docs/cli-reference/ipv6/pool) 设置的前缀长度参数，接收到的 IPv6 前缀将添加到该池中。前缀长度必须大于或等于所接收前缀的长度。如果未设置该值，则按从服务器接收到的长度添加前缀。 |
| **prefix-address-lists**(*string*; Default: ) | 接收到的前缀将添加到的防火墙地址列表的名称。 |
| **prefix-hint** (*string*; Default: ) | 包含首选前缀长度。 |
| **request** (*prefix, address*; Default: ) | 用于选择 DHCPv6 请求所请求的内容：地址、IPv6 前缀或两者。 |
| **script** (*string*; Default: ) | 在 DHCP 客户端状态变化时运行此脚本。可用变量：<ul><li>pd-valid - 客户端是否已获取前缀；</li><li>pd-prefix - 客户端获取到的前缀（如有）；</li><li>na-valid - 客户端是否已获取地址；</li><li>na-address - 客户端获取到的地址（如有）。</li><li>options - 接收到的选项数组（仅 ROSv7）</li></ul> |
| **use-peer-dns** (*yes \| no*; Default: **yes**) | 是否接受 IPv6 DHCP Server 通告的 DNS 设置。 |
| **custom-duid** (*hex string*; Default: ) | 允许指定自定义 DUID。 |
| **use-interface-duid**(*yes \| no*; Default: **no**) | 根据 RFC，DHCPv6 客户端基于路由器首个接口的 MAC 地址生成 DUID，而不是客户端所配置的接口。启用此选项后，将覆盖该要求，并使用客户端上指定的“interface”对应的 MAC 地址。 |
| ****validate-server-duid**** (*yes \| no*; Default: **yes**) | 允许忽略 DHCPv6 Server 提供的格式不正确的 DUID。仍会检查最小 DUID 长度是否正确。 |
| **custom-iapd-id**(integer; Default: ) | 允许指定自定义 IAPD ID。 |
| **custom-iana-id**(*integer*; Default: ) | 允许指定自定义 IANA ID。 |

### 只读属性 {#read-only-properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **duid** (*string*) | 自动生成的 DUID，会发送到服务器。DUID 使用路由器上可用的某个 MAC 地址生成。 |
| **request** (*list*) | 指定所请求的内容：前缀、地址或两者。 |
| **dynamic** (*yes \| no*) |  |
| **expires-after** (*time*) | IPv6 前缀过期的时间（由 DHCPv6 Server 指定）。 |
| **invalid** (*yes \| no*) | 显示配置是否无效。 |
| **prefix** (*IPv6 prefix*) | 显示从 DHCPv6-PD 服务器接收到的 IPv6 前缀 |
| **status** (*stopped \| searching \| requesting... \| bound \| renewing \| rebinding \| error \| stopping*) | 显示 DHCPv6 Client 的状态：<ul><li><strong>stopped</strong> - dhcpv6 客户端已停止</li><li><strong>searching</strong> - 发送“solicit”并尝试获取“advertise”</li><li><strong>requesting</strong> - 已发送“request”，等待“reply”</li><li><strong>bound</strong> - 已收到“reply”。前缀已分配。</li><li><strong>renewing</strong> - 已发送“renew”，等待“reply”</li><li><strong>rebinding</strong> - 已发送“rebind”，等待“reply”</li><li><strong>error</strong> - 未及时收到“reply”，或发生了其他错误。</li><li><strong>stopping</strong> - 已发送“release”</li></ul> |
| **reconfigure-key**(string) | 重新配置认证密钥 |
| **reconfigure-last-counter** (integer) | 已接收的 forcerenew 消息计数 |
| dhcp-server-v6  | |
| address  | |

### 菜单专用命令 {#menu-specific-commands-1}

| 属性 | 说明 |
| :-- | :-- |
| **release** (*numbers*) | 释放当前的绑定并重启 DHCPv6 客户端 |
| **renew** (*numbers*) | 续租当前的租约。如果续租操作未成功，客户端会尝试重新初始化租约（即启动租约请求流程（rebind），就像尚未收到 IP 地址一样） |

### 脚本 {#script}

可以添加脚本，使其在使用 DHCP 客户端获取并应用前缀或地址、或者前缀或地址过期并被移除时执行。存在若干独立的变量集，客户端会根据前缀或地址状态的变化为它们赋值，因为客户端可以同时获取前缀和地址，而两者对路由器配置的影响可能不同。

#### dhcp-client 可用的变量 {#available-variables-for-dhcp-client}

- pd-valid - 值 - 1 或 0 - 前缀是否已获取并应用
- pd-prefix - 值 ipv6/num（带掩码的 IPv6 前缀）- 前缀本身
- na-valid - 值 - 1 或 0 - 地址是否已获取并应用
- na-address - 值 - IPv6 地址 - 该地址

### IAID

要确定将使用哪个 IAID，请将运行 DHCP Client 的接口的内部 ID 从十六进制转换为十进制。

例如，DHCP Client 运行在接口 PPPoE-out1 上。要获取内部 ID，请使用以下命令：

```ros
[admin@t36] /interface> :put [find name="pppoe-out1"] 
*15
```

现在将十六进制值 15 转换为十进制，即可得到 IAID=21。

### 配置示例 {#configuration-examples-1}

#### 简单 DHCPv6 客户端 {#simple-dhcpv6-client}

此简单示例演示如何启用 DHCP Client 以接收 IPv6 前缀并将其添加到地址池中。

```ros
/ipv6/dhcp-client/add request=prefix pool-name=test-ipv6 pool-prefix-length=64 interface=ether13 

```

详细的 print 输出应显示客户端的状态，并可据此验证是否已收到前缀。

```ros
[admin@x86-test] /ipv6/dhcp-client> print detail 
Flags: D - dynamic, X - disabled, I - invalid
 0 interface=bypass pool-name="test-ipv6" pool-prefix-length=64 status=bound 
prefix=2001:db8:7501:ff04::/62 expires-after=2d23h11m53s request=prefix
```

请注意，服务器分配的前缀为 2001:db8:7501:ff04::/62。该前缀还应添加到 ipv6 pools 中。

```ros
[admin@MikroTik] /ipv6/pool> print 
Flags: D - dynamic 
# NAME PREFIX REQUEST PREFIX-LENGTH
0 D test-ipv6 2001:db8:7501:ff04::/62 prefix 64

```

已正常工作！现在可以将该地址池用于 PPPoE 客户端等场景。

#### 使用收到的前缀进行本地 RA {#use-received-prefix-for-local-ra}

假设有以下设置：

![](/img/443bb0b3b79cfaa3.webp)

- ISP 将前缀 2001:DB8::/62 路由到路由器 R1。
- 路由器 R1 运行 DHCPv6 server，向客户路由器 CE1 和 CE2 委派 /64 前缀。
- 路由器 CE1 和 CE2 上的 DHCP client 从 DHCP server（R1）接收委派的 /64 前缀。
- 客户端路由器使用接收到的前缀在本地接口上配置 RA。

**Configuration**

**R1**

```ros
/ipv6/route 
add gateway=fe80::1:1%to-ISP 

/ipv6/pool 
add name=myPool prefix=2001:db8::/62 prefix-length=64 

/ipv6/dhcp-server
 add prefix-pool=myPool disabled=no interface=to-CE-routers lease-time=3m name=server1
```

**CE1**

```ros
/ipv6/dhcp-client
add interface=to-R1 request=prefix pool-name=my-ipv6

/ipv6/address
add address=::1/64 from-pool=my-ipv6 interface=to-clients advertise=yes

```

**CE2**

```ros
/ipv6/dhcp-client
 add interface=to-R1 request=prefix pool-name=my-ipv6 
/ipv6/address/add address=::1/64 from-pool=my-ipv6 interface=to-clients advertise=yes
```

**检查状态**

配置完成后，即可验证各 CE 路由器是否收到了各自的前缀。

在服务器上：

```ros
[admin@R1] /ipv6/dhcp-server/binding> print
 Flags: X - disabled, D - dynamic 
# ADDRESS DUID IAID SERVER STATUS
 1 D 2001:db8:1::/64 0019d1393536 566 server1 bound 
2 D 2001:db8:2::/64 0019d1393535 565 server1 bound
```

在客户端上：

```ros
[admin@CE1] /ipv6/dhcp-client> print 
Flags: D - dynamic, X - disabled, I - invalid 
# INTERFACE STATUS REQUEST PREFIX 
0 to-R1 bound prefix 2001:db8:1::/64 

[admin@CE1] /ipv6/dhcp-client> /ipv6/pool/print 
Flags: D - dynamic 
# NAME PREFIX PREFIX-LENGTH
0 D my-ipv6 2001:db8:1::/64 64
```

还可以看到，IPv6 地址已从前缀池自动添加：

```ros
[admin@CE1] /ipv6/address> print 
Flags: X - disabled, I - invalid, D - dynamic, G - global, L - link-local 
# ADDRESS FROM-POOL INTERFACE ADVERTISE 0 G 2001:db8:1::1/64 to-clients yes 
..
```

池使用情况显示，“Address”正在分配该池

```ros
[admin@CE1] /ipv6/pool/used> print
 POOL PREFIX OWNER INFO 
my-ipv6 2001:db8:1::/64 Address to-clients
```

## DHCP Server

### 摘要 {#summary-2}

DHCP（动态主机配置协议）用于在网络中轻松分发 IP 地址。MikroTik RouterOS 的实现同时包含服务器端和客户端部分，并符合 RFC 2131。

路由器支持为每个类似 Ethernet 的接口提供独立的服务器。MikroTik RouterOS DHCP Server 支持以下基本功能：为每个发出请求的 DHCP Client 分配 IP 地址/子网掩码租约、默认网关、域名、DNS 服务器和 WINS 服务器（供 Windows 客户端使用）信息（在 DHCP networks 子菜单中设置）。

要使 DHCP Server 正常工作，还必须配置 IP 地址池（不要将 DHCP Server 自身的 IP 地址包含在地址池范围内），并且还必须配置 DHCP networks。

也可以通过 RADIUS 服务器为 DHCP Client 分配租约；RADIUS 服务器支持的参数如下：

#### Access-Request

- NAS-Identifier - 路由器标识。
- NAS-IP-Address - 路由器自身的 IP 地址。
- NAS-Port - 配置 DHCP Server 的接口 ID。该值与 IF-MIB::ifIndex 相同。
- NAS-Port-Id - 配置 DHCP Server 的接口名称。
- NAS-Port-Type - Ethernet。
- Calling-Station-Id - 客户端标识（active-client-id）。
- Framed-IP-Address - 客户端的 IP 地址（active-address）。
- Called-Station-Id - DHCP Server 的名称。
- User-Name - 客户端的 MAC 地址（active-mac-address）。
- Password - " "。

#### Access-Accept

- Framed-IP-Address - 将分配给客户端的 IP 地址。
- Framed-Pool - 用于向客户端分配 IP 地址的 IP 地址池。
- Rate-Limit - DHCP 客户端的数据速率限制。格式为：rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time][priority] [rx-rate-min[/tx-rate-min]]]]。所有速率应为数字，可带 'k'（1,000）或 'M'（1,000,000）。如果未指定 tx-rate，则 rx-rate 也用作 tx-rate。tx-burst-rate、tx-burst-threshold 和 tx-burst-time 同理。如果 rx-burst-threshold 和 tx-burst-threshold 均未指定（但指定了 burst-rate），则使用 rx-rate 和 tx-rate 作为突发阈值。如果 rx-burst-time 和 tx-burst-time 均未指定，则默认使用 1s。priority 取值为 1..8，其中 1 表示最高优先级，8 表示最低优先级。如果未指定 rx-rate-min 和 tx-rate-min，则使用 rx-rate 和 tx-rate 的值。rx-rate-min 和 tx-rate-min 的值不能超过 rx-rate 和 tx-rate 的值。
- Ascend-Data-Rate - TX/RX 数据速率限制。如果提供多个属性，第一个限制 tx 数据速率，第二个限制 RX 数据速率。如果与 Ascend-Xmit-Rate 一起使用，则指定 RX 速率。0 表示不限制。
- Ascend-Xmit-Rate - tx 数据速率限制。它可用于仅指定 TX 限制，而不发送两个连续的 Ascend-Data-Rate 属性（此时 Ascend-Data-Rate 将指定接收速率）。0 表示不限制。
- Session-Timeout - 最大租约时间（lease-time）。

:::warning
DHCP Server 需要真实接口来接收原始以太网数据包。如果接口是 Bridge 接口，则该 Bridge 必须将一个真实接口作为端口连接到该 Bridge，以接收原始以太网数据包。它无法在虚拟（空 Bridge）接口上正常工作。
:::

### DHCP Server 属性 {#dhcp-server-properties}

| 属性 | 说明 |
| :-- | :-- |
| **add-arp** (*yes \| no*；默认值：**no**) | 是否添加动态 ARP 条目。如果设置为 **no**，则必须在该接口上启用某个 ARP 模式，或者在 *`/ip/arp`* 子菜单中以管理员方式定义静态 ARP 条目。 |
| **add-dns-entries** (*yes \| no*；默认值：**no**) | 设置为 **yes** 时，DHCP Server 会使用客户端的主机名为每个租约自动创建动态 DNS A 记录。主机名取自客户端发送的 DHCP option 12。最终的 FQDN 由主机名追加 **add-dns-entries-suffix**（若未设置后缀，则使用 DHCP 网络配置中的 **domain**）构成。 |
| **add-dns-entries-suffix** (*string*；默认值：**""**) | 创建动态 DNS 条目时追加到主机名后的后缀。例如，若设置为 `example.lan` 且客户端主机名为 `laptop`，则会创建 DNS 条目 `laptop.example.lan`。若留空，则改用 DHCP 网络配置中的 **domain** 值。 |
| **address-pool** (*string \| static-only*；默认值：**static-only**) | IP 地址池，从中为客户端分配 IP 地址。如果设置为 **static-only**，则只允许拥有静态租约（在 lease 子菜单中添加）的客户端。 |
| **allow-dual-stack-queue** (*yes \| no*；默认值：**yes**) | 为 IPv4 和 IPv6 地址创建单个 simple queue 条目，并使用 MAC 地址和 DUID 进行标识。需要 IPv6 DHCP Server 也启用此选项才能正常工作。 |
| **always-broadcast** (*yes \| no*；默认值：**no**) | 更改是否强制以广播方式发送 DHCP 回复：<br/><ul><li>no - 根据客户端的广播标志发送回复。如果服务器连续发送三次 offer，则第三次和第四次 offer 将以广播方式发送；</li><li>yes - 即使客户端未指定广播标志，回复也始终以广播方式发送。</li></ul> |
| **authoritative** (*after-10sec-delay \| after-2sec-delay \| yes \| no*；默认值：**yes**) | 该选项改变服务器响应 DHCP 请求的方式：<ul><li>yes - 对于客户端请求的、本服务器无法提供的地址，DHCP Server 将发送否定确认（DHCPNAK）；</li><li>no - DHCP Server 忽略客户端请求的、本服务器无法提供的地址；</li></ul><ul><li>after-10sec-delay - “secs &lt; 10”的请求按“no”设置的情况处理，“secs &gt;= 10”的请求按“yes”的情况处理；</li></ul><ul><li>after-2sec-delay - “secs &lt; 2”的请求按“no”设置的情况处理，“secs &gt;= 2”的请求按“yes”的情况处理；</li></ul><br/>如果需要忽略所有“secs &lt; x”的请求，则应使用 <strong>delay-threshold=x</strong> 设置。 |
| **bootp-lease-time** (*forever \| lease-time \| time*；默认值：**forever**) | 接受两个预定义选项或时间值：<ul><li>forever - 租约永不过期</li><li>lease-time - 使用 lease-time 参数中的时间</li></ul> |
| **bootp-support** (*none \| static \| dynamic*；默认值：**static**) | 对 BOOTP 客户端的支持：<ul><li>none - 不响应 BOOTP 请求</li><li>static - 仅向 BOOTP 客户端提供静态租约</li><li>dynamic - 为 BOOTP 客户端提供静态和动态租约</li></ul> |
| **client-mac-limit** (*integer \| unlimited*；默认值：**unlimited**) | 指定是否限制每个 MAC 地址的客户端数量，或保持不限制。注意，此设置不应在 relay 部署中使用。 |
| **conflict-detection** (*yes \| no*；默认值：**yes**) | 允许禁用/启用冲突检测。如果启用该选项，则每当服务器尝试分配租约时，都会发送 ICMP 和 ARP 消息以检测网络中是否已存在该地址。如果上述任一消息得到回复，则认为该地址已被使用。 |
| **delay-threshold** (*time \| none*；默认值：**none**) | 如果 DHCP 数据包中的 secs 字段小于延迟阈值，则忽略该数据包。如果设置为 **none**，则没有阈值（处理所有 DHCP 数据包） |
| **dhcp-option-set** (*name \| none*；默认值：**none**) | 使用在 option sets 菜单中定义的自定义 DHCP 选项集。 |
| **dynamic-lease-identifiers** (*list of client-id, client-mac, opt-82*；默认值：**client-id,client-mac**) | 指定在生成动态 DHCP 租约时使用和存储哪些参数。 |
| **insert-queue-before** (*bottom \| first \| name*；默认值：**first**) | 指定将设置了 rate-limit 参数的静态 DHCP 租约的动态 simple queue 条目放置在何处。 |
| **interface** (*string*；默认值：) | 运行 DHCP Server 的接口。 |
| **lease-script** (*string*；默认值：**""**) | 在分配或解除租约后执行的脚本。脚本中可使用的内部“全局”变量：<ul><li>leaseBound - 绑定为“1”，否则为“0”</li><li>leaseServerName - DHCP Server 名称</li><li>leaseActMAC - 活动 MAC 地址</li><li>leaseActIP - 活动 IP 地址</li><li>lease-agent-circuit-id - 租约代理 circuit ID</li><li>lease-agent-remote-id - 租约代理 remote ID</li><li>lease-hostname - 客户端主机名</li><li>lease-options - 发送给客户端的选项数组</li></ul> |
| **lease-time** (*time*；默认值：**30m**) | 客户端可以使用所分配地址的时间。客户端将在此时间过半后尝试续约该地址，并在时间限制到期后请求新地址。 |
| **name** (*string*；默认值：) | 引用名称 |
| **parent-queue** (*string \| none*；默认值：**none**) | 为此租约动态创建的队列将配置为指定父队列的子队列。 |
| **relay** (*IP*；默认值：**0.0.0.0**) | 此 DHCP Server 应处理其请求的 relay 的 IP 地址：<ul><li>0.0.0.0 - DHCP Server 仅用于客户端的直接请求（不允许 DHCP Relay）</li><li>255.255.255.255 - 除了由 <code><code>/ip/dhcp-server</code></code> 子菜单中存在的其他 DHCP Server 处理的请求外，DHCP Server 应用于来自 DHCP Relay 的任何传入请求。</li></ul> |
| **server-address** (*IP*；默认值：**0.0.0.0**) | 在客户端引导过程的下一步中使用的服务器 IP 地址（例如，在接口分配了多个地址的情况下，指定特定的服务器地址） |
| **support-broadband-tr101** (*yes \| no*；默认值：**no**) | 按照 RFC 4679 和 Broadband Forum TR-101 所述，启用或禁用将附加的 Option 82 子选项（例如 0x81 实际上行、0x82 实际下行）包含在 RADIUS Access-Request 和 Accounting-Request 消息中。<br/> 启用后，DHCP Server 会在 DHCP Option 82（Relay Agent Information）下包含特定子选项，供 RADIUS 服务器识别宽带接入网络（尤其是基于 DSL 基础设施的网络）中的用户线路参数。<br/> 此属性仅在 <code>use-radius</code> 设置为 <code>yes</code> 或 <code>accounting</code> 时生效。 |
| **use-framed-as-classless** (*yes \| no*；默认值：**yes**) | 将 RADIUS Framed-Route 作为 DHCP Classless-Static-Route 转发给 DHCP 客户端。当同时收到 Framed-Route 和 Classless-Static-Route 时，优先使用 Classless-Static-Route。 |
| **use-radius** (*yes \| no \| accounting*；默认值：**no**) | 是否使用 RADIUS 服务器：<ul><li>no - 不使用 RADIUS；</li><li>yes - 使用 RADIUS 进行计费和租约管理；</li><li>accounting - 仅使用 RADIUS 进行计费。</li></ul> |
| **use-reconfigure** (*yes \| no*；默认值：**no**) | 允许服务器向客户端发送 Reconfigure（*forcerenew*）消息，提示客户端续约其配置而无需等待租约到期。 |
| **address-lists** (*string*；默认值：**none**） | 租约绑定后要将地址添加到的地址列表。 |

:::info[动态 DNS 条目的 DNS 区域要求]
当 **add-dns-entries** 设置为 `yes` 时，DHCP Server 会使用客户端的主机名为每个租约创建动态 DNS 记录。这些记录使用的域取自 **add-dns-entries-suffix** 参数，或回退到 DHCP 网络配置（`/ip/dhcp-server/network`）中设置的 **domain** 值。该域必须已在 DNS 静态条目（`/ip/dns/static`）中存在，或由路由器的 DNS 服务处理。DHCP Server 不会自动创建父区域。
:::

### Leases

**子菜单：** `/ip/dhcp-server/lease`

DHCP Server 租约子菜单用于监控和管理服务器租约。已发出的租约在此显示为动态条目。您也可以添加静态租约，为特定客户端（由 MAC 地址标识）分配特定的 IP 地址。

通常，DHCP 租约的分配过程如下：

- 未使用的租约处于“waiting”状态。
- 当客户端请求 IP 地址时，服务器会选择一个地址。
- 如果客户端获得静态分配的地址，租约将变为 offered，然后按相应的租约时间进入 bound 状态。
- 如果客户端获得动态地址（从 IP 地址池中获取），路由器会发送一个 Ping 数据包，并等待应答 0.5 秒。在此期间，租约被标记为 testing。
- 如果该地址无响应，租约将变为 offered，然后按相应的租约时间进入 bound 状态。
- 在其他情况下，租约将在租约时间内处于 busy 状态（有命令可重新测试所有 busy 地址），而客户端请求仍得不到应答（客户端稍后会重试）。

客户端可以释放已租用的地址。动态租约会被移除，已分配的地址会返回地址池。但静态租约将变为 busy，直到客户端重新获取该地址。

:::warning
静态分配的 IP 地址不会被探测！
:::

| Property | Description |
| :-- | :-- |
| **address** (*IP*; Default: **0.0.0.0**) | 为静态租约指定 IP 地址（或 IP 地址池）。若设为 **0.0.0.0**，将使用 DHCP Server 的地址池 |
| **address-lists** (*string*; Default: **none**) | 租约绑定后，地址将被添加到的地址列表。 |
| **agent-circuit-id** (*hex string;*Default **none***)* | 若指定，其值必须与请求中的 Option 82 Agent Circuit ID 子选项匹配。 |
| **agent-remote-id** (*hex string;*Default **none***)* | 若指定，其值必须与请求中的 Option 82 Agent Remote ID 子选项匹配。 |
| **allow-dual-stack-queue** (*yes \| no*; Default: **yes**) | 为 IPv4 和 IPv6 地址创建单条 simple queue 条目，并使用 MAC 地址和 DUID 进行标识。需要 [IPv6 DHCP Server](/docs/network-management/dhcp#dhcpv6-server) 也启用此选项才能正常工作。 |
| **always-broadcast** (*yes \| no*; Default: **no**) | 更改是否强制广播 DHCP 应答：<br/><ul><li>no - 根据客户端的广播标志发送应答。如果服务器连续发送三个 offer，则第三个和第四个 offer 将以广播方式发送；</li><li>yes - 即使客户端未设置广播标志，应答也始终以广播方式发送。</li></ul> |
| **block-access** (*yes \| no*; Default: **no**) | 阻止此客户端访问 |
| **client-id** (*string*; Default: **none**) | 若指定，必须与请求中的 DHCP “client identifier” 选项匹配 |
| **dhcp-option** (*string*; Default: **none**) | 从 [选项列表](/docs/network-management/dhcp#dhcp-options-1) 添加额外的 DHCP 选项。 |
| **dhcp-option-set** (*string*; Default: **none**) | 添加一组额外的 DHCP 选项。 |
| **insert-queue-before** (*bottom \| first \| name*; Default: **first**) | 指定为设置了 rate-limit 参数的静态 DHCP 租约放置动态 simple queue 条目的位置。 |
| **lease-time** (*time*; Default: **0s**) | 客户端可使用该地址的时间。若设为 **0s**，租约永不过期。 |
| **mac-address** (*MAC*; Default: **00:00:00:00:00:00**) | 若指定，必须与客户端的 MAC 地址匹配 |
| **parent-queue** (*string \| none*; Default: **none**) | 为此租约动态创建的队列将配置为指定父队列的子队列。 |
| **queue-type** (*default, ethernet-default, multi-queue-ethernet-default, pcq-download-default, synchronous-default, default-small, hotspot-default, only-hardware-queue, pcq-upload-default, wireless-default*) | 可分配给特定租约的队列类型 |
| **rate-limit** (*integer[/integer] [integer[/integer] [integer[/integer] [integer[/integer]]]];*; Default: ) | 添加一条动态 simple queue，将 IP 的带宽限制为指定速率。要求租约为静态。格式为：rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time]]]]。所有速率应为数字，可选用 'k'（1,000 倍）或 'M'（1,000,000 倍）。若未指定 tx-rate，则 rx-rate 也用作 tx-rate。tx-burst-rate、tx-burst-threshold 和 tx-burst-time 同理。若 rx-burst-threshold 和 tx-burst-threshold 均未指定（但已指定 burst-rate），则 rx-rate 和 tx-rate 用作突发阈值。若 rx-burst-time 和 tx-burst-time 均未指定，默认使用 1s。 |
| ***routes*** ([dst-address/mask] [gateway] [distance]; Default: ***none***) | 客户端连接时在服务器上出现的路由。可以指定多条路由，以逗号分隔。此设置对 OpenVPN 将被忽略。 |
| **server** (*string*) | 为此客户端提供服务的服务器名称 |
| **use-src-mac**(*yes \| no*; Default: **no**) | 设置此选项后，服务器使用源 MAC 地址而非收到的 CHADDR 来分配地址。 |
| **status** (waiting \| testing \| declined \| offered \| bound \| authorizing \| conflict) | 显示 DHCP <code>lease</code> 的状态：<ul><li><strong>waiting </strong>- 等待静态 DHCP 租约绑定</li><li><strong>testing </strong>- 检查 ARP 冲突</li><li><strong>declined </strong>- DHCP 客户端回复 decline 数据包</li><li><strong>offered </strong>- 服务器已向 DHCP 客户端提供地址，但尚未收到 DHCP 请求</li><li><strong>bound </strong>- DHCP 客户端已接受 DHCP 租约</li><li><strong>authorizing </strong>- 正在与 RADIUS 通信</li><li><strong>conflict </strong>- 检测到 ARP 冲突</li></ul> |

#### 菜单特定命令 {#menu-specific-commands-2}

|  |  |
| :-- | :-- |
| **check-status** (*id*) | 检查指定繁忙（状态为 conflict 或 declined）动态租约的状态，并在无响应时释放该租约 |
| **make-static** (*id*) | 将动态租约转换为静态租约 |
| **send-reconfigure** (*id*) | 发送 Reconfigure（*forcerenew*）消息 |

#### 存储配置 {#store-configuration}

**子菜单：** `/ip/dhcp-server/config`

**将租约存储到磁盘：** 该配置决定 DHCP 租约写入磁盘的频率。如果每次租约变更都将租约保存到磁盘，就会产生大量磁盘写入，这对 Compact Flash 非常不利（尤其是在租约时间非常短的情况下）。为尽量减少磁盘写入，所有变更每隔 store-leases-disk 秒保存到磁盘一次。此外，在正常关机或重启时，租约始终会保存到磁盘。

对租约的手动更改（添加/删除静态租约、删除动态租约）会触发将此租约的更改推送到存储。

**Accounting：** DHCP Server 配置中的 accounting 参数用于启用或禁用 DHCP 租约的计费。启用计费后，DHCP Server 会记录有关 IP 地址分配和租约续期的信息。这些信息可用于跟踪和监控网络使用情况、分析流量模式，或生成 IP 地址分配报告。

**Interim-update：** interim-update 参数决定 DHCP Server 是否在租约期间向计费服务器发送定期更新。这些更新包含租约时长、使用情况及其他相关信息。启用 interim-update 后，可以更准确地跟踪租约活动。

**Radius-password：** radius-password 参数用于设置 RADIUS（Remote Authentication Dial-In User Service）服务器的密码。RADIUS 是一种网络协议，通常用于为网络访问提供集中式认证、授权和计费。将 DHCP Server 配置为与 RADIUS 服务器通信以进行认证或计费时，需要指定正确的密码以建立安全连接。该参数确保 DHCP Server 能使用指定的密码与 RADIUS 服务器进行认证。

#### 速率限制 {#rate-limiting}

可以通过 DHCPv4 租约为特定 IPv4 地址设置带宽。具体做法是在 DHCPv4 租约本身上设置速率限制；这样，系统会为与该 DHCPv4 租约对应的 IPv4 地址添加一条动态简单队列规则。使用 *rate-limit* 参数，可以方便地限制用户带宽。

:::warning
为了让任何队列正常工作，流量不得经过 FastTrack；请确保防火墙不会对需要限制的流量执行 FastTrack。
:::

首先，将 DHCPv4 租约设为静态，否则将无法为 DHCPv4 租约设置速率限制：

```ros
[admin@MikroTik] > /ip/dhcp-server/lease/print 
Flags: X - disabled, R - radius, D - dynamic, B - blocked 
 #   ADDRESS               MAC-ADDRESS       HOST-NAME               SERVER               RATE-LIMIT               STATUS 
 0 D 192.168.88.254        6C:3B:6B:7C:41:3E MikroTik                DHCPv4_Server                                 bound 

[admin@MikroTik] > /ip/dhcp-server/lease/make-static 0

[admin@MikroTik] > /ip/dhcp-server/lease/print 
Flags: X - disabled, R - radius, D - dynamic, B - blocked 
 #   ADDRESS               MAC-ADDRESS       HOST-NAME               SERVER               RATE-LIMIT               STATUS 
 0   192.168.88.254        6C:3B:6B:7C:41:3E MikroTik                DHCPv4_Server                                 bound
```

然后，可以为 DHCPv4 租约设置速率，这将创建一个新的动态简单队列条目：

```ros
[admin@MikroTik] > /ip/dhcp-server/lease/set 0 rate-limit=10M/10M

[admin@MikroTik] > /queue/simple/print 
Flags: X - disabled, I - invalid, D - dynamic 
 0  D name="dhcp-ds<6C:3B:6B:7C:41:3E>" target=192.168.88.254/32 parent=none packet-marks="" priority=8/8 queue=default-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s 
      bucket-size=0.1/0.1
```

:::warning
默认情况下，allow-dual-stack-queue 处于启用状态；这会为 DHCPv6 绑定和 DHCPv4 租约添加一个动态简单队列条目；如果未启用该选项，则会为 IPv6 和 IPv4 分别添加动态简单队列条目。
:::

如果启用了 *allow-dual-stack-queue*，则将创建一个同时包含 IPv4 和 IPv6 地址的动态简单队列条目：

```ros
[admin@MikroTik] > /queue/simple/print 
Flags: X - disabled, I - invalid, D - dynamic 
 0  D name="dhcp-ds<6C:3B:6B:7C:41:3E>" target=192.168.88.254/32,fdb4:4de7:a3f8:418c::/66 parent=none packet-marks="" priority=8/8 queue=default-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 burst-threshold=0/0 
      burst-time=0s/0s bucket-size=0.1/0.1 
```

### Network

**子菜单：** `/ip/dhcp-server/network`

## 属性 {#properties-2}

| 属性 | 说明 |
| :-- | :-- |
| **address** (*IP/netmask*; Default: ) | DHCP Server 将从中租用地址的网络 |
| **boot-file-name** (*string*; Default: ) | 引导文件名 |
| **caps-manager** (*string*; Default: ) | 一个或多个 CAPsMAN 系统管理器的以逗号分隔的 IP 地址列表。将使用 DHCP Option 138（capwap）。 |
| **dhcp-option** (*string*; Default: ) | 从选项列表中添加其他 DHCP 选项。 |
| **dhcp-option-set** (*string*; Default: ) | 添加一组额外的 DHCP 选项。 |
| **dns-none** (*yes \| no*; Default: **no**) | 如果设置，则 DHCP Server 不会将路由器上配置的 DNS 服务器传递给 DHCP Client。 |
| **dns-server** (*string*; Default: ) | 将传递给 DHCP Client 的 DNS 服务器。可以指定两个以逗号分隔的 DNS 服务器，供 DHCP Client 用作主 DNS 服务器和辅助 DNS 服务器 <br/> 默认情况下，如果没有配置 DNS 服务器，则来自 IP&gt;DNS 的路由器动态 DNS 服务器将传递给 DHCP Client；如果没有配置动态 DNS 服务器，则来自 IP&gt;DNS 的路由器静态 DNS 服务器将传递给 DHCP Client。 |
| **domain** (*string*; Default: ) | DHCP Client 会将其用作网络适配器的“DNS 域”设置。 |
| **gateway** (*IP*; Default: **0.0.0.0**) | DHCP Client 使用的默认网关。 |
| **netmask** (*integer: 0..32*; Default: **0**) | DHCP Client 使用的实际网络掩码。如果设置为“0”，则将使用网络地址中的网络掩码。 |
| **next-server** (*IP*; Default: ) | 引导过程中使用的下一个服务器的 IP 地址。 |
| **ntp-none** (*yes \| no*; Default: **no**) | 如果设置，则 DHCP Server 不会将路由器上配置的 NTP 服务器传递给 DHCP Client。 |
| **ntp-server** (*IP*; Default: ) | DHCP Client 会将其用作默认 NTP 服务器。可以指定两个以逗号分隔的 NTP 服务器，供 DHCP Client 用作主 NTP 服务器和辅助 NTP 服务器 |
| **wins-server** (*IP*; Default: ) | Windows DHCP Client 会将其用作默认 WINS 服务器。可以指定两个以逗号分隔的 WINS 服务器，供 DHCP Client 用作主 WINS 服务器和辅助 WINS 服务器 |

### RADIUS 支持 {#radius-support}

从 RouterOS v6.43 开始，可以使用 RADIUS 为每个租约分配速率限制。为此，需要从 RADIUS Server 为租约传递 Mikrotik-Rate-Limit 属性。要实现这一点，首先需要将 DHCPv4 Server 设置为使用 RADIUS 分配租约。以下是如何设置的示例：

```ros
/radius
add address=10.0.0.1 secret=VERYsecret123 service=dhcp
/ip/dhcp-server
set dhcp1 use-radius=yes
```

之后，需要让 RADIUS Server 传递 Mikrotik-Rate-Limit 属性。如果使用 FreeRADIUS 和 MySQL，则需要为 DHCPv4 Client 使用的 MAC 地址向 **radcheck** 和 **radreply** 表中添加相应条目。以下是表条目示例：

```routeros
INSERT INTO `radcheck` (`username`, `attribute`, `op`, `value`) VALUES
('00:0C:42:00:D4:64', 'Auth-Type', ':=', 'Accept'),

INSERT INTO `radreply` (`username`, `attribute`, `op`, `value`) VALUES
('00:0C:42:00:D4:64', 'Framed-IP-Address', '=', '192.168.88.254'),
('00:0C:42:00:D4:64', 'Mikrotik-Rate-Limit', '=', '10M'),
```

### Alerts

要在非法 DHCP 服务器一出现在网络中时立即发现它们，可以使用 DHCP Alert 工具。该工具会监控接口上的所有 DHCP 应答，并检查该应答是否来自有效的 DHCP Server。如果检测到来自未知 DHCP Server 的应答，就会触发警报：

```ros
[admin@MikroTik] /ip/dhcp-server/alert> /log/print
00:34:23 dhcp,critical,error,warning,info,debug dhcp alert on Public:
    discovered unknown dhcp server, mac 00:02:29:60:36:E7, ip 10.5.8.236
[admin@MikroTik] /ip/dhcp-server/alert>
```

当系统发出关于非法 DHCP 服务器的警报时，可以执行自定义脚本。

由于 DHCP 应答可能是单播的，非法 DHCP 检测器可能完全接收不到发往其他 DHCP Client 的任何 offer。为应对此情况，非法 DHCP 检测器也会充当 DHCP Client：它每分钟发送一次 DHCP discover 请求。

:::warning
不建议在配置为 DHCP Client 的设备上使用 DHCP Alert。由于警报本身会生成 DHCP 发现数据包，因此可能影响 DHCP Client 自身的运行。仅在作为 DHCP Server 或使用静态 IP 地址的设备上使用此功能。
:::

**子菜单：** `/ip/dhcp-server/alert`

## 属性 {#properties-3}

| 属性 | 说明 |
| :-- | :-- |
| **alert-timeout**(none \| time; Default: 1h) | 超过该时间后，告警将被清除。若之后再次检测到同一服务器，将生成新的告警。若设置为 **none**，则超时永不过期。 |
| **interface** (*string*; Default: ) | 用于运行非法 DHCP 服务器查找器的接口。 |
| **on-alert** (*string*; Default: ) | 检测到未知 DHCP 服务器时运行的脚本。 |
| **valid-server**(*string*; Default: ) | 有效 DHCP 服务器的 MAC 地址列表。 |

## 只读属性 {#read-only-properties-2}

| 属性 | 说明 |
| :-- | :-- |
| **unknown-server**(*string*) | 检测到的未知 DHCP Server 的 MAC 地址列表。alert-timeout 超时后，该服务器将从此列表中移除。 |

## 菜单专用命令 {#menu-specific-commands-3}

| 属性 | 说明 |
| :-- | :-- |
| **reset-alert**(*id*) | 清除接口上的所有告警 |

### DHCP 选项 {#dhcp-options-1}

**子菜单：** `/ip/dhcp-server/option`

借助 DHCP Option 列表，可以为 DHCP Server 定义要通告的额外自定义选项。选项的优先级如下：

- radius.
- lease.
- server.
- network.

客户端选项请求将按此顺序填充。

根据 DHCP 协议，只有当 DHCP 客户端请求某个参数，并在 DHCP 请求的 Parameter-List（代码 55）属性中指定相应代码时，该参数才会返回给 DHCP 客户端。如果该代码未包含在 Parameter-List 属性中，DHCP 服务器不会将其发送给 DHCP 客户端，但**自 RouterOS v7.1rc5 起，即使 DHCP 客户端未请求该参数，也可以从服务器端强制下发 DHCP 选项**：

```ros
/ip/dhcp-server/option/set force=yes
```

**Properties**

| 属性 | 描述 |
| :-- | :-- |
| **code** (*integer:1..254*; Default: ) | DHCP 选项代码。所有代码见 '[链接](http://www.iana.org/assignments/bootp-dhcp-parameters)'。 |
| **name** (*string*; Default: ) | 选项的描述性名称 |
| **value** (*string*; Default: ) | 参数值。选项可用的数据类型包括：<ul><li><ul><li>'test' -&gt; ASCII 转十六进制 0x74657374</li><li>'10.10.10.10' -&gt; Unicode IP 转十六进制 0x0a0a0a0a</li><li>s'10.10.10.10' -&gt; ASCII 转十六进制 0x31302e31302e31302e3130</li><li>s'160' -&gt; ASCII 转十六进制 0x313630</li><li>'10' -&gt; 十进制转十六进制 0x0a</li><li>0x0a0a -&gt; 不转换</li><li>$(VARIABLE) -&gt; 硬编码值</li></ul></li></ul> RouterOS 预定义了一些可用的变量： <br/><ul><li>HOSTNAME - 客户端主机名</li><li>RADIUS_MT_STR1 - 来自 RADIUS MT 属性编号 24</li><li>RADIUS_MT_STR2 - 来自 RADIUS MT 属性编号 25</li><li>REMOTE_ID - 代理 remote-id</li><li>NETWORK_GATEWAY - 来自 '<em><code>/ip/dhcp-server/network</code></em>' 的第一个网关，请注意，该选项在 lease 中使用时不会生效</li></ul> 现在还可以将多种数据类型组合在一起，例如：“0x01'vards'$(HOSTNAME)” <br/> 例如，如果 HOSTNAME 为 'kvm'，则原始值为 0x0176617264736b766d。 |
| **raw-value** (*HEX string* ) | 只读字段，用于显示 DHCP 选项的原始值（实际发送出去的格式） |
| force  | |

#### DHCP 选项集 {#dhcp-option-sets}

**子菜单：** `/ip/dhcp-server/option/sets`

This menu allows combining multiple options in option sets, which later can be used to override the default DHCP server option set.

#### Example

**Classless Route**

A classless route adds a specified route in the client's routing table. In our example, it will add:

- dst-address=160.0.0.0/24 gateway=10.1.101.1
- dst-address=0.0.0.0/0 gateway=10.1.101.1

According to RFC 3442: The first part is the netmask ("18" = netmask /24). The second part is the significant part of destination network ("A00000" = 160.0.0). The third part is the IP address of gateway ("0A016501" = 10.1.101.1). Then there are parts of the default route, destination netmask (0x00 = 0.0.0.0/0) followed by default route (0x0A016501 = 10.1.101.1)

```ros
/ip/dhcp-server/option
add code=121 name=classless value=0x18A000000A016501000A016501
/ip/dhcp-server/network
set 0 dhcp-option=classless
```

Result:

```ros
[admin@MikroTik] /ip/route> print
Flags: X - disabled, A - active, D - dynamic, C - connect, S - static, r - rip, b - bgp, o - ospf,
m - mme, B - blackhole, U - unreachable, P - prohibit
 #      DST-ADDRESS        PREF-SRC        GATEWAY            DISTANCE
 0 ADS  0.0.0.0/0                          10.1.101.1         0
 1 ADS  160.0.0.0/24                       10.1.101.1         0
```

A much more robust way would be to use built-in variables. The previous example can be rewritten as:

```ros
/ip/dhcp-server/option
add name=classless code=121 value="0x18A00000\$(NETWORK_GATEWAY)0x00\$(NETWORK_GATEWAY)"
```

**Auto proxy config**

```ros
/ip/dhcp-server/option 
  add code=252 name=auto-proxy-config value="'https://autoconfig.something.lv/wpad.dat'"
```

### Option matcher

The Option matcher allows identifying DHCP clients by any of the DHCP options and assigning an IP address from a specific IP pool.

It is possible to perform `exact` (provided *value* should match exactly ) or  `substring` matching (will look for *value* match anywhere in the option string — it can match values at the start, middle, or end).

Substring matching is useful in cases where the value can change depending on the end device, for example, if the class-identifier sent by the device contains not only vendor information, but also the exact MAC or other additional information.

:::info
It's possible to define two substring matches for the same option, for example, one that matches "ABC" and another one that matches "ABCDE". If there is a DHCP option with the value of "ABCDEF", both entries would match it, but the matcher that will get applied will be selected randomly.

:::

:::warning
Clients with a static lease will continue to receive their static address, even when matched by the option matcher.

:::

#### **Properties** {#properties-4}

| Property | Description |
| :-- | :-- |
| **address-pool** (*string \| static-only*; Default: **static-only**) | IP pool, from which to take IP addresses for the clients. If set to **static-only**, then only clients that have a static lease (added in the lease submenu) will be allowed. |
| **code** (*integer:1..254*; Default: ) | DHCP option code. All codes are available at '[link](http://www.iana.org/assignments/bootp-dhcp-parameters)'. |
| **comment** (*string*; Default: ) | Short description of the option matcher. |
| **disabled** (*yes \| no*; Default: **no**) | Whether an item is disabled |
| **matching-type** (*exact \| substring*; Default: ) | Matching method: <br/><ul><li><em>exact </em>- option should match exactly the <em>value;</em></li><li><em>substring </em>- <em>value </em>can match anywhere in the option string — at the start, middle, or end.</li></ul> |
| **name** (*string*; Default: ) | Descriptive name for the option matcher. |
| **option-set** (*name \| none*; Default: **none**) | A custom set of DHCP options defined in the Option Sets menu. |
| **server** (*string* \| *all*; Default: ) | Server name which serves the option matcher. |
| **value** (*string*; Default: ) | A value that will be searched for in the option. <br/> Available data types for value are: <br/><ul><li>string;</li><li>HEX.</li></ul> |

#### Option matcher examples

Match *dhcp1* server clients by *exact* Vendor class identifier (DHCP option 60) and assign an address from the *pool1*:

```ros
/ip/dhcp-server/matcher
add address-pool=pool1 code=60 matching-type=exact name=test1 server=dhcp1 value=android-dhcp-11
```

Match clients on all DHCP servers by *exact* Client Id (DHCP option 61) configured as hex value and assign address from the *pool2*:

```ros
/ip/dhcp-server/matcher
add address-pool=pool2 code=61 matching-type=exact name=test2 server=all value=0x016c3b6bed8364
```

Match *dhcp2* server clients *partially* by Hostname (DHCP option 12) and assign an address from the *pool3*:

```ros
/ip/dhcp-server/matcher
add address-pool=pool3 code=12 matching-type=substring name=test3 server=dhcp2 value=MikroTik
```

### Configuration Examples {#configuration-examples-2}

#### Setup

To simply configure a DHCP server you can use a `setup` command.

First, you configure an IP address on the interface:

```ros
[admin@MikroTik] > /ip/address/add address=192.168.88.1/24 interface=ether3 disabled=no
```

Then you use `setup`, a command which will automatically ask for necessary parameters:

```ros
[admin@MikroTik] > /ip/dhcp-server/setup 
Select interface to run DHCP server on 

dhcp server interface: ether3
Select network for DHCP addresses 

dhcp address space: 192.168.88.0/24
Select gateway for given network 

gateway for dhcp network: 192.168.88.1
Select pool of ip addresses given out by DHCP server 

addresses to give out: 192.168.88.2-192.168.88.254
Select DNS servers 

dns servers: 10.155.126.1,10.155.0.1,                               
Select lease time 

lease time: 10m
```

That is all. You have configured an active DHCP server.

#### Manual configuration

To configure the DHCP server manually to respond to local requests you have to configure the following:

- An **IP pool** for addresses to be given out. Make sure that your gateway/DHCP server address is not part of the pool.

```ros
/ip/pool/add name=dhcp_pool0 ranges=192.168.88.2-192.168.88.254
```

- A **network** indicating subnets that DHCP-server will lease addresses from, among other information, like a gateway, DNS-server, NTP-server, DHCP options, etc.

```ros
/ip/dhcp-server/network/add address=192.168.88.0/24 dns-server=192.168.88.1 gateway=192.168.88.1
```

- In our case, the device itself is serving as the gateway, so we'll add the **address** to the bridge interface:

```ros
/ip/address/add address=192.168.88.1/24 interface=bridge1 network=192.168.88.0
```

- And finally, add **DHCP Server**, here we will add the previously created address **pool**, and specify on which **interface** the DHCP server should work.

```ros
/ip/dhcp-server/add address-pool=dhcp_pool0 disabled=no interface=bridge1 name=dhcp1
```

## DHCPv6 Server

### Summary {#summary-3}

**Standards:** `RFC 3315, RFC 3633`

A single DUID is used for client and server identification; only IAID will vary between clients corresponding to their assigned interface.

Client binding creates a dynamic pool with a timeout set to binding's expiration time (note that now dynamic pools can have a timeout), which will be updated every time the binding gets renewed.

When a client is bound to a prefix, the DHCP server adds routing information to know how to reach the assigned prefix.

### General

**Sub-menu:** `/ipv6/dhcp-server`

This sub-menu lists and allows configuring DHCP-PD servers.

### DHCPv6 Server Properties

| Property | Description |
| :-- | :-- |
| **address-pool** (*enum \| static-only*; Default: **static-only**) | [IPv6 pool](/docs/cli-reference/ipv6/pool), from which to take an IPv6 address for the clients, pool prefix-length must be specified as /128. |
| **prefix-pool (*enum \| static-only*; Default: static-only)** | [IPv6 pool](/docs/cli-reference/ipv6/pool), from which to take IPv6 prefixes for the clients. |
| ****allow-dual-stack-queue****(*yes \| no*; Default:****yes****) | Creates a single simple queue entry for both IPv4 and IPv6 addresses, and uses the MAC address and DUID for identification. Requires IPv6 DHCP Server to have this option enabled as well to work properly. |
| **address-lists** (*string*; Default:) | Comma-separated list of address-lists. Address or prefix issued by the server will be added to these lists. |
| **binding-script** (*string*; Default: ) | A script that will be executed after binding is assigned or de-assigned. Internal "global" variables that can be used in the script:<ul><li>bindingBound - set to "1" if bound, otherwise set to "0"</li><li>bindingServerName - dhcp server name</li><li>bindingDUID - DUID</li><li>bindingAddress - active address</li><li>bindingPrefix - active prefix</li></ul> |
| **dhcp-option** (*string*; Default: **none**) | Adds additional DHCP options from [option list](/docs/network-management/dhcp#dhcp-options-1). |
| **insert-queue-before** (*bottom \| first \| name*; Default: **first**) | Specifies where to place dynamic simple queue entries for static DHCP leases with a rate-limit parameter set. |
| **parent-queue** (*string \| none*; Default: **none**) | A dynamically created queue for this lease will be configured as a child queue of the specified parent queue. |
| **preference** (*integer [0..255]*; Default: 255) | Defines the server priority level in client selection when multiple servers respond. |
| **disabled** (*yes \| no*; Default: **no**) | Whether the DHCP-PD server participates in the prefix assignment process. |
| **interface** (*string*; Default: ) | The interface on which the server will be running. |
| **lease-time** (*time*; Default: **3d**) | The time that a client may use the assigned address. The client will try to renew this address after half of this time and will request a new address after the time limit expires. |
| **rapid-commit (**yes \| no; Default: **yes)** | Enables a two-message exchange (Solicit and Reply) for quicker client configuration by skipping the standard four-message process. |
| ****route-distance****(*integer [0..255]*; Default:**1**) | Specifies the distance to set for dynamically installed routes towards DHCPv6 clients. |
| **use-radius** (*yes \| no \| accounting*; Default: **no**) | Whether to use a RADIUS server:<ul><li>no - do not use RADIUS;</li><li>yes - use RADIUS for accounting and lease;</li><li>accounting - use RADIUS for accounting only.</li></ul> |
| ****use-reconfigure****(*yes \| no*; Default: **no**) | Allows the server to send Reconfigure messages to clients, prompting them to renew or update their configuration without waiting for their lease to expire. |
| **name** (*string*; Default: ) | Reference name |
| **address-lists** (*string*; Default: **none**) | Address list to which the address will be added if the lease is bound. |
| **ignore-ia-na-bindings** (*yes \| no*; Default: **no**) | Does not reply to DHCPv6 address requests and processes only prefixes. Without this setting, even if the server does not have address-pool configured, it has to respond to the client that there is no address available for the client. That can lead to the situation when DHCPv6 client requests address and prefix in a loop. |

#### Read-only Properties {#read-only-properties-3}

| Property | Description |
| :-- | :-- |
| **dynamic** (*yes \| no*) |  |
| **invalid** (*yes \| no*) |  |

### Bindings

**Sub-menu:** `/ipv6/dhcp-server/binding`

DUID is used only for dynamic bindings, so if it changes then the client will receive a different prefix than previously.

| Property | Description |
| :-- | :-- |
| **address** (*IPv6 prefix*; Default: ) | IPv6 prefix that will be assigned to the client |
| **allow-dual-stack-queue** (*yes \| no*; Default: **yes**) | Creates a single simple queue entry for both IPv4 and IPv6 addresses, uses the MAC address and DUID for identification. Requires IPv4 DHCP Server to have this option enabled as well to work properly. |
| **comment** (*string*; Default: ) | Short description of an item. |
| **disabled** (*yes \| no*; Default: **no**) | Whether an item is disabled |
| **dhcp-option** (*string*; Default: ) | Adds additional DHCP options from the option list. |
| **life-time** (*time*; Default: **3d**) | The time period after which binding expires. |
| **duid** (*hex string*; Default: ) | DUID value. Should be specified only in hexadecimal format. |
| **iaid** (*integer [0..4294967295]*; Default: ) | Identity Association Identifier, part of the Client ID. |
| **prefix-pool** (*string*; Default: ) | Prefix pool that is being advertised to the DHCPv6 Client. |
| **rate-limit** (*integer[/integer] [integer[/integer] [integer[/integer] [integer[/integer]]]]*; Default: ) | Adds a dynamic simple queue to limit IP's bandwidth to a specified rate. Requires the lease to be static. Format is: rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time]]]]. All rates should be numbers with optional 'k' (1,000s) or 'M' (1,000,000s). If tx-rate is not specified, rx-rate is used as tx-rate too. Same goes for tx-burst-rate and tx-burst-threshold and tx-burst-time. If both rx-burst-threshold and tx-burst-threshold are not specified (but burst-rate is specified), rx-rate and tx-rate are used as burst thresholds. If both rx-burst-time and tx-burst-time are not specified, 1s is used as default. |
| **server** (*string \| all*; Default: **all**) | Name of the server. If set to **all**, then binding applies to all created DHCP-PD servers. |
| ia-type  | |
| address-lists  | |
| insert-queue-before  | |
| parent-queue  | |
| queue-type  | |

## Read-only properties {#read-only-properties-4}

| Property | Description |
| :-- | :-- |
| <strong>dynamic</strong> (<em>yes &#124; no</em>) | Whether an item is dynamically created. |
| <strong>expires-after</strong> (<em>time</em>) | The time period after which binding expires. |
| <strong>last-seen</strong> (<em>time</em>) | Time period since the client was last seen. |
| <strong>status</strong> (<em>waiting &#124; offered &#124; bound</em>) | Three status values are possible:<ul><li><strong>waiting</strong> - Shown for static bindings if it is not used. For dynamic bindings this status is shown if it was used previously. The server will wait 10 minutes to allow an old client to get this binding, otherwise binding will be cleared and prefix will be offered to other clients.</li><li><strong>offered</strong> - if a <strong>solicit</strong> message was received, and the server responded with <strong>advertise</strong> a message, but the <strong>request</strong> was not received. During this state client has 2 minutes to get this binding, otherwise, it is freed or changes status to <strong>waiting</strong> for static bindings.</li><li><strong>bound</strong> - currently bound.</li></ul> |
| <strong>reconfigure-key</strong> (string) | Reconfiguration authentication key |
| <strong>reconfigure-last-sent</strong>(integer) | Count of sent Reconfigure (<em>forcerenew</em>) messages |
| <strong>reconfigure-status</strong> |  |
| active-server |  |
| client-address |  |
| For example, dynamically assigned /62 prefix |  |
For example, dynamically assigned /62 prefix

```ros
[admin@RB493G] /ipv6/dhcp-server/binding> print detail
 Flags: X - disabled, D - dynamic 
0 D address=2a02:610:7501:ff00::/62 duid="1605fcb400241d1781f7" iaid=0
 server=local-dhcp life-time=3d status=bound expires-after=2d23h40m10s 
last-seen=19m50s 
1 D address=2a02:610:7501:ff04::/62 duid="0019d1393535" iaid=2 
server=local-dhcp life-time=3d status=bound expires-after=2d23h43m47s 
last-seen=16m13s
```

## Menu specific commands {#menu-specific-commands-4}

| Property | Description |
| :-- | :-- |
| **make-static** () | Set dynamic binding as static. |
| **send-reconfigure** (*id*) | Send a Reconfigure (*forcerenew*) message |

#### Rate limiting {#rate-limiting-1}

It is possible to set the bandwidth to a specific IPv6 address by using DHCPv6 bindings. This can be done by setting a rate limit on the DHCPv6 binding itself, by doing this, a dynamic simple queue rule will be added for the IPv6 address that corresponds to the DHCPv6 binding. By using the `rate-limit` parameter you can conveniently limit a user's bandwidth.

:::warning
For any queues to work properly, the traffic must not be FastTracked, make sure your Firewall does not FastTrack traffic that you want to limit.

:::

First, make the DHCPv6 binding static; otherwise, it will not be possible to set a rate limit to a DHCPv6 binding:

```ros
[admin@MikroTik] > /ipv6/dhcp-server/binding/print 
Flags: X - disabled, D - dynamic 
# ADDRESS DUID SERVER STATUS 
0 D fdb4:4de7:a3f8:418c::/66 0x6c3b6b7c413e DHCPv6_Server bound

[admin@MikroTik] > /ipv6/dhcp-server/binding/make-static 0

[admin@MikroTik] > /ipv6/dhcp-server/binding/print
Flags: X - disabled, D - dynamic 
# ADDRESS DUID SERVER STATUS 
0 fdb4:4de7:a3f8:418c::/66 0x6c3b6b7c413e DHCPv6_Server bound 

```

Then you can set a rate to a DHCPv6 binding that will create a new dynamic simple queue entry:

```ros
[admin@MikroTik] > /ipv6/dhcp-server/binding/set 0 rate-limit=10M/10 
[admin@MikroTik] > /queue/simple/print 
Flags: X - disabled, I - invalid, D - dynamic 
0 D name="dhcp<6c3b6b7c413e fdb4:4de7:a3f8:418c::/66>" target=fdb4:4de7:a3f8:418c::/66 parent=none packet-marks="" priority=8/8 queue=default
-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 
burst-threshold=0/0 burst-time=0s/0s bucket-size=0.1/0.1
```

:::warning
By default `allow-dual-stack-queue` is enabled; this will add a single dynamic simple queue entry for both DHCPv6 binding and DHCPv4 lease. Without this option enabled, separate dynamic simple queue entries will be added for IPv6 and IPv4.

:::

If `allow-dual-stack-queue` is enabled, then a single dynamic simple queue entry will be created containing both IPv4 and IPv6 addresses:

```ros
[admin@MikroTik] > /queue/simple/print 
Flags: X - disabled, I - invalid, D - dynamic
 0 D name="dhcp-ds<6C:3B:6B:7C:41:3E>" target=192.168.1.200/32,fdb4:4de7:a3f8:418c::/66 parent=none packet-marks="" priority=8/8 queue=default
-small/default-small limit-at=10M/10M max-limit=10M/10M 
burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s bucket-size=0.1/0.1
```

### RADIUS Support {#radius-support-1}

Since RouterOS v6.43 it is possible to use RADIUS to assign a rate-limit per DHCPv6 binding. To do so you need to pass the Mikrotik-Rate-Limit attribute from your RADIUS Server for your DHCPv6 binding. To achieve this you first need to set your DHCPv6 Server to use RADIUS for assigning bindings. Below is an example of how to set it up:

```ros
/radius 
add address=10.0.0.1 secret=VERYsecret123 service=dhcp 
/ipv6/dhcp-server 
set dhcp1 use-radius=yes
```

After that, you need to tell your RADIUS Server to pass the Mikrotik-Rate-Limit attribute. In case you are using FreeRADIUS with MySQL, then you need to add appropriate entries into **radcheck** and **radreply** tables for a MAC address that is being used for your DHCPv6 Client. Below is an example for table entries:

```ros
INSERT INTO `radcheck` (`username`, `attribute`, `op`, `value`) VALUES 
('000c4200d464', 'Auth-Type', ':=', 'Accept'),
 INSERT INTO `radreply` (`username`, `attribute`, `op`, `value`) VALUES 
('000c4200d464', 'Delegated-IPv6-Prefix', '=', 'fdb4:4de7:a3f8:418c::/66'), 
('000c4200d464', 'Mikrotik-Rate-Limit', '=', '10M');
```

:::warning
By default allow-dual-stack-queue is enabled and will add a single dynamic queue entry if the MAC address from the IPv4 lease (or DUID, if the DHCPv4 Client supports `Node-specific Client Identifiers` from RFC4361), but DUID from DHCPv6 Client is not always based on the MAC address from the interface on which the DHCPv6 client is running, DUID is generated on a per-device basis. For this reason, a single dynamic queue entry might not be created, separate dynamic queue entries might be created instead.

:::

### Configuration Example

#### Enabling IPv6 Prefix delegation

Let's consider that we already have a running DHCP server.

To enable IPv6 prefix delegation, first, we need to create an address pool:

```ros
/ipv6/pool/add name=myPool prefix=2001:db8:7501::/60 prefix-length=62

```

Notice that prefix-length is 62 bits, which means that clients will receive /62 prefixes from the /60 pool.

The next step is to enable DHCP-PD:

```ros
/ipv6/dhcp-server/add name=myServer prefix-pool=myPool interface=local
```

To test our server we will set up wide-dhcpv6 on an Ubuntu machine:

- Install wide-dhcpv6-client.
- Edit "/etc/wide-dhcpv6/dhcp6c.conf" as above.

:::tip
You can also use RouterOS as a DHCP-PD client.

:::

```ros
interface eth2{
send ia-pd 0;
};

id-assoc pd {
prefix-interface eth3{
sla-id 1;
sla-len 2;
};
};
```

- Run DHCP-PD client.

```ros
sudo dhcp6c -d -D -f eth2
```

- Verify that the prefix was added to the:

```ros
mrz@bumba:/media/aaa$ ip -6 addr
 .. 
2: eth3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qlen 1000
 inet6 2001:db8:7501:1:200:ff:fe00:0/64 scope global
 valid_lft forever preferred_lft forever
 inet6 fe80::224:1dff:fe17:81f7/64 scope link
 valid_lft forever preferred_lft forever
```

- You can make the binding to a specific client static so that it always receives the same prefix.

```ros
[admin@RB493G] /ipv6/dhcp-server/binding> print 
Flags: X - disabled, D - dynamic 
# ADDRESS DU IAID SER.. STATUS 0 D 2001:db8:7501:1::/62 16 0 loc.. bound 
[admin@RB493G] /ipv6/dhcp-server/binding> make-static 0
```

- DHCP-PD also installs a route to the assigned prefix into the IPv6 routing table:

```ros
[admin@RB493G] /ipv6/route> print
 Flags: X - disabled, A - active, D - dynamic, C - connect, S - static, r - rip, o - ospf, b - bgp, U - unreachable
 # DST-ADDRESS GATEWAY DISTANCE 
... 
2 ADS 2001:db8:7501:1::/62 fe80::224:1dff:fe17:8... 1
```

#### Enabling IPv6 Address delegation

Address delegation on the DHCPv6 server side works almost in the exact same way as when you configure a prefix server. The only difference is that you must specify in the configuration address-pool instead of prefix-pool and the pool used for this server must be defined to use /128 prefix-length. Of course, you can create a server which only assigns static addresses and skip using the pool.

```ros
[admin@MikroTik] > /ipv6/pool/print detail 
Flags: D - dynamic 
 0   name="myAddressPool" prefix=2001:db8:7501::/120 prefix-length=128 
[admin@MikroTik] > /ipv6/dhcp-server/print detail                                 
Flags: D - dynamic; X - disabled, I - invalid 
 0    name="myDHCP" interface=ether2 prefix-pool=static-only 
      address-pool=myAddressPool lease-time=3d rapid-commit=yes use-radius=no 
      preference=255 dhcp-option="" route-distance=1 use-reconfigure=no 
      address-lists="" duid="0x00030001b813f4840556" 
```

This configuration is already enough to work with DHCPv6 clients such as, for example, a RouterOS client.

```ros
[admin@MikroTik] > /ipv6/dhcp-client/print detail 
Flags: D - dynamic; X - disabled, I - invalid 
 0    interface=ether2 status=bound duid="0x00030001b123f48407f0" 
      dhcp-server-v6=fe80::ba69:f4af:fe14:558 request=address 
      add-default-route=no use-peer-dns=yes allow-reconfigure=no 
      dhcp-options="" pool-name="" pool-prefix-length=64 prefix-hint=::/0 
      prefix-address-lists="" dhcp-options="" 
      address=2001:db8:7501::, 2d23h59m51s
```

However, usually end-devices such as computers do not know if their network is managed by a DHCP server or not. That is why DHCPv6 server configuration is combined with SLAAC functionality. You can even avoid using SLAAC in order to advertise a prefix for local network devices, all you need to do is advertise the "managed-address-configuration" option to your network devices.

```ros
[admin@MikroTik] > /ipv6/nd/print detail 
Flags: X - disabled, I - invalid; * - default 
 0    interface=ether2 ra-interval=3m20s-10m ra-delay=3s mtu=unspecified 
      reachable-time=unspecified retransmit-interval=unspecified 
      ra-lifetime=30m ra-preference=medium hop-limit=unspecified 
      advertise-mac-address=yes advertise-dns=yes 
      managed-address-configuration=yes other-configuration=no
[admin@MikroTik] > /ipv6/nd/prefix/print detail 
Flags: X - disabled, I - invalid; D - dynamic 
 0    prefix=::/64 6to4-interface=none interface=ether2 on-link=yes 
      autonomous=yes valid-lifetime=4w2d preferred-lifetime=1w 
```

Now, for example, your computer which will be connected to the router ether2 interface will receive an advertisement message from RouterOS ND configuration stating that this network is using "managed-address-configuration" which normally on end user devices will enable a DHCPv6 client requesting an IPv6 address.

Full configuration backup from the server with several comments is provided here.

```ros
#Address pool to be used for 'bridge', must have prefix-length 128
/ipv6/pool
add name=myLocalLan prefix=2001:db8::/100 prefix-length=128
#DHCPv6 server with spcified 'address' pool
/ipv6/dhcp-server
add address-pool=myLocalLan interface=bridge name=myLocalServer prefix-pool=""
#We must 'advertise' that this is managed network so LAN devices use DHCPv6 clients
#RFC 4861, RFC 4862, RFC 8415 'M - Managed address configuration'
/ipv6/nd
add interface=bridge managed-address-configuration=yes
#We must enable advertising on our 'bridge' interface
#We can even add interface without specified prefix, because we here need only
#to advertise 'option' that tells this is managed network
/ipv6/nd/prefix
add interface=bridge
```

:::warning
Server configuration might vary based on operating systems used by clients. For example, macOS will get an address on initialisation with such configuration but might not renew the lease after sleep, if the prefix is set to "none", since macOS does not use DHCPv6 client without a SLAAC address. Other clients might also need the "autonomous" option to be set to "no" in order to trigger DHCPv6 client usage. This is just a configuration example - settings might need adjustments depending on client devices.

:::

## DHCP Relay

### Summary {#summary-4}

**Sub-menu:** `/ip/dhcp-relay`

The purpose of the DHCP relay is to act as a proxy between DHCP clients and the DHCP server. It is useful in networks where the DHCP server is not on the same broadcast domain as the DHCP client.

DHCP relay does not choose a particular DHCP server in the DHCP-server list; it just sends the incoming request to all the listed servers.

### Properties {#properties-5}

| Property | Description |
| :-- | :-- |
| **add-relay-info** (*yes \| no*; Default: **no**) | Adds DHCP relay agent information if enabled according to RFC 3046. Agent Circuit ID Sub-option contains mac address of an interface, Agent Remote ID Sub-option contains MAC address of the client from which the request was received. |
| **delay-threshold** (*time \| none*; Default: **none**) | If the secs field in the DHCP packet is smaller than delay-threshold, then this packet is ignored |
| **dhcp-server** (IPv4 address [IPv4]*; Default: ) | List of DHCP servers' IP addresses which the DHCP requests should be forwarded to |
| **interface** (interface; Default: ) | Interface name the DHCP relay will be working on. |
| **local-address** (*IP*; Default: **0.0.0.0**) | The unique IP address of this DHCP relay needed for the DHCP server to distinguish relays. If set to **0.0.0.0** - the IP address will be chosen automatically from addresses that are assigned to an interface a relay is running on |
| **relay-info-remote-id** (*string*; Default: ) | The specified string will be used to construct Option 82 instead of client's MAC address. Option 82 consists of: interface from which packets were received + client mac address or **relay-info-remote-id** |
| **name** (*string*; Default: ) | Descriptive name for the relay |
| **local-address-as-src-ip(**yes \| no; Default: **no**) | Use local address as source address for Discover/Request packets sent to the DHCP server |
| **disabled** (yes \| no; Default: no) | Whether the relay is disabled or not. By default, it is not disabled |
| **dhcp-server-vrf**(vrf; Default: main) | Specifies the VRF on which the DHCP relay should operate. |

### Configuration Example

Let us consider that you have several IP networks 'behind' other routers, but you want to keep all DHCP servers on a single router. To do this, you need a DHCP relay on your network which will relay DHCP requests from clients to the DHCP server.

This example will show you how to configure a DHCP server and a DHCP relay that serves 2 IP networks - 192.168.1.0/24 and 192.168.2.0/24 that are behind a router DHCP-Relay.

![](/img/84cd8b761999e3b8.webp)

## IP Address Configuration

IP addresses of DHCP-Server:

```ros
[admin@DHCP-Server] /ip/address> print
Flags: X - disabled, I - invalid, D - dynamic
 #   ADDRESS            NETWORK         BROADCAST       INTERFACE
 0   192.168.0.1/24     192.168.0.0     192.168.0.255   To-DHCP-Relay
 1   10.1.0.2/24	10.1.0.0	10.1.0.255	Public
[admin@DHCP-Server] /ip/address>
```

IP addresses of DHCP-Relay:

```ros
[admin@DHCP-Relay] /ip/address> print
Flags: X - disabled, I - invalid, D - dynamic
 #   ADDRESS            NETWORK         BROADCAST       INTERFACE
 0   192.168.0.2/24     192.168.0.0     192.168.0.255   To-DHCP-Server
 1   192.168.1.1/24     192.168.1.0     192.168.1.255   Local1
 2   192.168.2.1/24     192.168.2.0     192.168.2.255   Local2
[admin@DHCP-Relay] /ip/address>
```

## DHCP Server Setup

To set up 2 DHCP Servers on the DHCP-Server router add 2 pools. For networks 192.168.1.0/24 and 192.168.2.0:

```ros
/ip/pool/add name=Local1-Pool ranges=192.168.1.11-192.168.1.100
/ip/pool/add name=Local2-Pool ranges=192.168.2.11-192.168.2.100
[admin@DHCP-Server] /ip/pool> print
 # NAME                                         RANGES
 0 Local1-Pool                                  192.168.1.11-192.168.1.100
 1 Local2-Pool                                  192.168.2.11-192.168.2.100
[admin@DHCP-Server] /ip/pool>
```

Create DHCP Servers:

```ros
/ip/dhcp-server/add interface=To-DHCP-Relay relay=192.168.1.1 \
   address-pool=Local1-Pool name=DHCP-1 disabled=no
/ip/dhcp-server/add interface=To-DHCP-Relay relay=192.168.2.1 \
   address-pool=Local2-Pool name=DHCP-2 disabled=no
[admin@DHCP-Server] /ip/dhcp-server> print
Flags: X - disabled, I - invalid
 #   NAME         INTERFACE     RELAY           ADDRESS-POOL LEASE-TIME ADD-ARP
 0   DHCP-1       To-DHCP-Relay 192.168.1.1     Local1-Pool  3d00:00:00
 1   DHCP-2       To-DHCP-Relay 192.168.2.1     Local2-Pool  3d00:00:00
[admin@DHCP-Server] /ip/dhcp-server>
```

Configure respective networks:

```ros
/ip/dhcp-server/network/add address=192.168.1.0/24 gateway=192.168.1.1 \
   dns-server=159.148.60.20
/ip/dhcp-server/network/add address=192.168.2.0/24 gateway=192.168.2.1 \
   dns-server=159.148.60.20
[admin@DHCP-Server] /ip/dhcp-server/network> print
 # ADDRESS            GATEWAY         DNS-SERVER      WINS-SERVER     DOMAIN
 0 192.168.1.0/24     192.168.1.1     159.148.60.20
 1 192.168.2.0/24     192.168.2.1     159.148.60.20
[admin@DHCP-Server] /ip/dhcp-server/network>
```

## DHCP Relay Config

Configuration of DHCP-Server is done. Now let's configure DHCP-Relay:

```ros
/ip/dhcp-relay/add name=Local1-Relay interface=Local1 \
   dhcp-server=192.168.0.1 local-address=192.168.1.1 disabled=no
/ip/dhcp-relay/add name=Local2-Relay interface=Local2 \
   dhcp-server=192.168.0.1 local-address=192.168.2.1 disabled=no
[admin@DHCP-Relay] /ip/dhcp-relay> print
Flags: X - disabled, I - invalid
 #   NAME                        INTERFACE      DHCP-SERVER     LOCAL-ADDRESS
 0   Local1-Relay                Local1         192.168.0.1     192.168.1.1
 1   Local2-Relay                Local2         192.168.0.1     192.168.2.1
[admin@DHCP-Relay] /ip/dhcp-relay>
```

### DHCP Relay with VRF (introduced in 7.15)

Let's take the previous setup but we'll consider that the interface to the DHCP server and interfaces to DHCP clients are added in a VRF:

```ros
/ip/vrf
add interfaces=To-DHCP-Server name=vrf_server
add interfaces=Local2 name=vrf2
add interfaces=Local1 name=vrf1
```

In the DHCP-relay configuration dhcp-server-vrf should be added:

```ros
/ip/dhcp-relay/set dhcp-server-vrf=vrf_server numbers=0,1
```

Due to VRF configuration there are several routing-tables - we should add additional routes:

```ros
/ip/route
add disabled=no distance=1 dst-address=192.168.0.0/24 gateway=To-DHCP-Server@vrf_server pref-src="" routing-table=vrf1 scope=10 suppress-hw-offload=no \
    target-scope=10
add disabled=no distance=1 dst-address=192.168.0.0/24 gateway=To-DHCP-Server@vrf_server pref-src="" routing-table=vrf2 scope=10 suppress-hw-offload=no \
    target-scope=10
add disabled=no dst-address=192.168.1.0/24 gateway=Local1@vrf1 routing-table=vrf_server suppress-hw-offload=no
add disabled=no distance=1 dst-address=192.168.2.0/24 gateway=Local2@vrf2 pref-src="" routing-table=vrf_server scope=30 suppress-hw-offload=no \
    target-scope=10
```

To achieve successful DHCP-server - DHCP-relay communication we should add NAT rules:

```ros
/ip/firewall/nat
add action=dst-nat chain=dstnat dst-address=192.168.2.1 dst-port=67 in-interface=To-DHCP-Server protocol=udp src-address=192.168.0.1 to-addresses=\
    192.168.0.2
add action=dst-nat chain=dstnat dst-address=192.168.1.1 dst-port=67 in-interface=To-DHCP-Server protocol=udp src-address=192.168.0.1 to-addresses=\
    192.168.0.2
```

## DHCPv6 Relay

### Summary {#summary-5}

**Sub-menu:** `/ipv6/dhcp-relay`

DHCPv6 Relay in RouterOS acts as an intermediary that forwards DHCPv6 client solicitations received on a local interface to a remote DHCPv6 server. The relay adds a Hop‑By‑Hop option containing its own link‑local address, enabling the server to know the client’s network location. Responses from the server are returned to the relay, which removes the Hop‑By‑Hop option and delivers the reply to the originating client. This allows a single DHCPv6 server to service multiple subnets without being directly connected to each, while preserving proper address assignment and prefix delegation. The relay requires IPv6 forwarding to be enabled and appropriate firewall allowances for UDP ports 546 (client) and 547 (server).

### Properties {#properties-6}

| Property | Description |
| :-- | :-- |
| **comment** (*string*; Default: ) | Descriptive name of an item. |
| **delay-threshold** (*time \| none*; Default: **none**) | If the secs field in the DHCP packet is smaller than delay-threshold, then this packet is ignored. |
| **dhcp-server** (*IPv6 address [IPv6]%interface*; Default: ) | A list of DHCP server IP addresses to which DHCP requests should be forwarded (optionally, the interface can also be specified together with the IPv6 address). |
| **interface** (*interface*; Default: ) | Interface name the DHCP relay will be working on. |
| **name** (*string*; Default: ) | Descriptive name for the relay |
| **dhcp-options**(*DHCPv6 option*; Default: **client\_mac**) | A list of DHCPv6 options to be inserted by the relay into forwarded DHCPv6 packets. By default, relay inserts option 79. |
| **disabled** (*yes \| no*; Default: no) | Whether the relay is disabled or not. By default, it is not disabled. |
| **link-address**(*IPv6 address [IPv6]*; Default: :: ) | An IPv6 address that may be used by the server to identify the link on which the client is located. |
| **store-relayed-bindings**(*yes \| no*; Default: **no**) | Inspects relayed DHCP advertisements and stores assigned prefixes. Should be used, for example, to avoid loss of routing information on relay reboot. By default, it is disabled. |
