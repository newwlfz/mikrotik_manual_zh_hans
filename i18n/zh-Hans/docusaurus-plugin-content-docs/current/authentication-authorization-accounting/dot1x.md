---
sidebar_key: "authentication-authorization-accounting/dot1x"
sidebar_position: 2
title: "Dot1X"
description: "Dot1X 是 RouterOS 对 IEEE 802.1X 的实现：使用 RADIUS 对以太网端口上的设备进行认证，分配 VLAN，使用 guest VLAN、reject VLAN 和 server-fail VLAN，按 MAC 地址认证，添加动态交换机规则，并将 RouterOS 端口作为 supplicant 连接。"
tags:
  - 'dot1x'
  - 'radius'
  - 'authentication'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/dot1x
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T11:55:27.088Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Dot1X 是 RouterOS 对 IEEE 802.1X（基于端口的网络访问控制）的实现。设备必须先通过身份验证，其连接的以太网端口才会放行该设备的流量。身份验证使用 EAP over LAN（EAPOL）。802.1X 包含三种角色：

- 申请者（supplicant）是接入的设备，即客户端。RouterOS 可以作为申请者：`/interface/dot1x/client`。
- 认证者（authenticator）是带有该端口的交换机或路由器。RouterOS 可以作为认证者：`/interface/dot1x/server`。
- 认证服务器是用于校验凭据的 [RADIUS](/docs/authentication-authorization-accounting/radius) 服务器。RouterOS 可通过 [User Manager](/docs/authentication-authorization-accounting/user-manager) 软件包充当认证服务器。

:::note
Dot1X 在 SMIPS 设备（hAP lite、hAP lite TC 和 hAP mini）上不可用。
:::

## 在端口上认证设备 {#authenticate-the-devices-on-a-port}

为 `dot1x` 服务添加 RADIUS 服务器，并将端口添加到 Dot1X 服务器：

```ros
/radius/add address=10.1.2.3 secret=Radius-Secret-1 service=dot1x
/interface/dot1x/server/add interface=ether2
```

- RADIUS 服务器不必与认证器位于同一网络，但认证器必须能够访问它。当通往服务器的路径不可信时，请使用 RadSec：参见 [RADIUS](/docs/authentication-authorization-accounting/radius)。
- `interface` 是以太网接口或接口列表。对于多个端口，请使用列表（示例即如此）。
- 此后，在设备完成认证之前，该端口只传递 EAPOL 帧。不要添加用于管理路由器的端口。

一个带接口列表的服务器条目即可覆盖多个端口：

```ros
/interface/list/add name=dot1x-ports
/interface/list/member/add list=dot1x-ports interface=ether3
/interface/list/member/add list=dot1x-ports interface=ether4
/interface/dot1x/server/add interface=dot1x-ports
```

`/interface/dot1x/server/state` 显示每个端口的状态：

```ros
[admin@MikroTik] > /interface/dot1x/server/state/print
Columns: INTERFACE, STATUS
#  INTERFACE  STATUS       
0  ether2     un-authorized
```

当设备通过认证后，状态会变为 `authorized`，并且该设备会列在 `/interface/dot1x/server/active` 中：

```ros
[admin@MikroTik] > /interface/dot1x/server/active/print detail
0  interface=ether2 username="tst" client-mac=52:54:0B:7D:02:01
   session-id="00002086" auth-info="dot1x"
```

| 状态 | 含义 |
| :-- | :-- |
| `authorized` | 端口转发流量。 |
| `un-authorized` | 没有设备通过认证。端口仅转发 EAPOL 帧。 |
| `rejected-holding` | RADIUS 服务器拒绝了该设备。 |
| `iface-down` | 接口未运行。 |

已授权的端口会接受其收到的所有流量。如果该端口连接到包含多台设备的共享介质，那么其中一台设备通过认证后，所有设备都可以访问。动态交换机规则可将该端口限制为已认证设备的 MAC 地址。

在端口等待认证期间，其网桥端口处于非活动状态，并且 `/interface` 和 `/interface/bridge/port` 都会显示注释 `blocked by dot1x`。当链路断开时，不会显示该注释，这与被生成树阻塞的端口情况相同。

## 从 RADIUS 分配 VLAN {#assign-a-vlan-from-radius}

RADIUS 服务器可以将设备的端口划分到某个 VLAN。该端口必须位于启用 VLAN filtering 的网桥中。如果路由器上已有网桥，在开启 VLAN filtering 之前，请先阅读 [Bridge VLAN table](/docs/bridging-and-switching/user-guides/bridge-vlan-table)：步骤顺序错误可能会切断您对路由器的访问。

```ros
/interface/bridge/add name=bridge1 vlan-filtering=yes
/interface/bridge/port/add bridge=bridge1 interface=ether1
/interface/bridge/port/add bridge=bridge1 interface=ether2
/interface/bridge/vlan/add bridge=bridge1 tagged=ether1 vlan-ids=12
```

`ether1` 是上行链路，以 tagged 方式承载 VLAN 12。

当端口较多时，RADIUS 服务器可将每台设备划分到各自的 VLAN。下图中，ether12 上的 Supplicant 1 获得 VLAN 12，ether2 上的 Supplicant 2 获得 VLAN 2，上行链路 ether1 以 tagged 方式承载这两个 VLAN。本页示例为 ether2 这一个端口配置 VLAN 12。

![Authenticator with Supplicant 1 on ether12 in untagged VLAN 12, Supplicant 2 on ether2 in untagged VLAN 2, ether1 uplink with VLAN 12 and VLAN 2 tagged, and the authentication server 10.1.2.3](/img/dab2179e067f1308.webp)

服务器通过 Access-Accept 的三个属性发送 VLAN。在 FreeRADIUS 的 `users` 文件中：

```text
vlanuser  Cleartext-Password := "Example-pass-1"
          Tunnel-Type = VLAN,
          Tunnel-Medium-Type = IEEE-802,
          Tunnel-Private-Group-Id = "12"
```

使用 `radius,debug` [日志](/docs/diagnostics-monitoring-and-troubleshooting/log) 主题时，这些属性会出现在认证器的日志中：

```ros
/system/logging/add topics=radius,debug action=memory
```

```text
09:51:45 radius,debug,packet received Access-Accept with id 64 from 10.1.2.3:1812
09:51:45 radius,debug,packet     Tunnel-Type = 13 
09:51:45 radius,debug,packet     Tunnel-Medium-Type = 6 
09:51:45 radius,debug,packet     Tunnel-Private-Group-ID = "12" 
(..)
09:51:45 radius,debug,packet     User-Name = "dot1x-user" 
```

认证后，会话会带有 VLAN ID：

```ros
[admin@MikroTik] > /interface/dot1x/server/active/print detail
0  interface=ether2 username="vlanuser" client-mac=52:54:0B:7D:02:01
   session-id="0f002086" vlan-id=12 auth-info="dot1x"
```

网桥将该端口作为 untagged 端口添加到 VLAN 12。`/interface/bridge/vlan/print` 会在一条注释为 `added by pvid` 的动态条目中显示这一点。

- 只有具备硬件卸载 VLAN 过滤功能的设备才会在交换芯片中执行此操作。
- 使用 EAP-PEAP 或 EAP-TTLS 进行认证的服务器必须在外层应答中发送属性。在 FreeRADIUS 中，此项为 `use_tunneled_reply = yes`。

## 将认证失败的设备放入 VLAN {#put-devices-that-fail-into-a-vlan}

当认证未成功时，端口可以获取 VLAN。典型用途是访客网络。这三项设置都要求网桥启用 VLAN 过滤，且默认均处于关闭状态。

```ros
/interface/dot1x/server/set [find interface=ether2] \
    guest-vlan-id=50 reject-vlan-id=30 server-fail-vlan-id=40
```

| 设置 | 端口获得 VLAN 的条件 | 会话的 `auth-info` |
| :-- | :-- | :-- |
| `guest-vlan-id` | 设备不应答 EAP 请求，因为它没有请求方。经过三个 `retrans-timeout` 周期后设置 VLAN。 | `dot1x (guest vlan)` |
| `reject-vlan-id` | RADIUS 服务器以 Access-Reject 应答。 | `dot1x (reject vlan)` |
| `server-fail-vlan-id` | RADIUS 服务器不应答。 | `dot1x (server fail vlan)` |

在每种情况下，端口状态均为 `authorized`，并且会话中会显示 VLAN：

```ros
[admin@MikroTik] > /interface/dot1x/server/active/print detail
0  interface=ether2 username="vlanuser" client-mac=52:54:0B:7D:02:01
   session-id="11002086" vlan-id=30 auth-info="dot1x (reject vlan)"
```

- 使用默认的 `retrans-timeout`（30 秒）时，没有请求者的设备会在 90 秒后获得访客 VLAN。
- 带有请求者的访客设备会收到 Access-Reject，而不是访客 VLAN。要让所有访客使用同一网络，请将 `reject-vlan-id` 设置为与 `guest-vlan-id` 相同的 VLAN。
- 在网桥的 VLAN 表中，将这些 VLAN 以 tagged 方式添加到上行端口。
- 当请求者在处于访客 VLAN 的端口上启动并完成认证时，该端口会离开访客 VLAN。
- 当 RADIUS 服务器不应答时，不使用 `reject-vlan-id`。如果没有 `server-fail-vlan-id`，认证随后会超时，端口将保持关闭。

## 通过 MAC 地址认证设备 {#authenticate-devices-by-mac-address}

打印机、摄像头和其他没有请求者的设备可以通过其 MAC 地址进行认证。认证者会将设备的 MAC 地址作为用户名向 RADIUS 服务器发起请求：

```ros
/interface/dot1x/server/set [find interface=ether2] \
    auth-types=mac-auth
```

在 FreeRADIUS 的 `users` 文件中，针对使用默认设置的设备的条目会接受不带密码的 MAC 地址：

```text
52:54:0B:7D:02:01  Auth-Type := Accept
```

- 认证器从设备发送的帧中获知 MAC 地址。不发送任何内容的设备不会通过认证。
- 当 `mac-auth-mode=mac-as-username`（默认值）时，请求的密码为空。当为 `mac-as-username-and-password` 时，MAC 地址同时也是密码。
- `radius-mac-format` 设置 MAC 地址的书写格式。默认值为 `XX:XX:XX:XX:XX:XX`。
- RADIUS 服务器可以采用与 Dot1X 设备相同的方式发送 VLAN。

该会话包含 `auth-info="mac-auth"`：

```ros
[admin@MikroTik] > /interface/dot1x/server/active/print detail
0  interface=ether2 username="52:54:0B:7D:02:01" client-mac=52:54:0B:7D:02:01
   session-id="17002086" vlan-id=12 auth-info="mac-auth"
```

对于这两种类型，认证器会先尝试 Dot1X。如果设备在三个 `retrans-timeout` 周期内没有响应，则尝试 MAC 地址：

```ros
/interface/dot1x/server/set [find interface=ether2] \
    auth-types=dot1x,mac-auth
```

MAC 地址很容易从其他设备复制。只授予通过 MAC 认证的设备所需的访问权限，例如其自身的 VLAN。

## 重新认证并发送计费信息 {#re-authenticate-and-send-accounting}

- `reauth-period` 使认证器在此时间后重新认证每台设备。Dot1X 设备会收到新的 EAP 请求，而通过 MAC 认证的设备会再次由 RADIUS 服务器校验。默认情况下，不会对设备重新认证。
- `accounting=yes`（默认值）会将每个会话的开始和结束发送到 RADIUS 服务器。`interim-update` 还会按此间隔发送更新。

```ros
/interface/dot1x/server/set [find interface=ether2] \
    reauth-period=1h interim-update=5m
```

## 为设备添加交换机规则 {#add-switch-rules-for-a-device}

RADIUS 服务器可以限制已认证设备可访问的范围。它通过 Mikrotik-Switching-Filter 属性下发规则，认证器会将这些规则作为动态[交换机规则](/docs/bridging-and-switching/switch-chip-features)添加到设备的端口上。规则在会话处于活动状态且接口运行时存在。

:::warning
动态交换机规则需要支持规则的交换芯片：配备 Marvell Prestera 交换芯片的 MikroTik 设备，以及 QCA8337、Atheros8327 和 Atheros8316 交换芯片。CRS1xx 和 CRS2xx 系列交换机不支持这些规则。每台设备都有最大规则数：请参阅[配备 Marvell Prestera 交换芯片的 MikroTik 设备](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)和[交换芯片表](/docs/bridging-and-switching/switch-chip-features)。
:::

该属性的格式：

- 条件包括 `mac-protocol`、`src-mac-address`、`src-address`（IPv4 地址和掩码）、`dst-address`（IPv4 地址和掩码）、`protocol`（IPv4）、`src-port` 和 `dst-port`。
- `mac-protocol` 和 `protocol` 接受十进制或十六进制数字，例如 `protocol 17` 或 `protocol 0x11`。
- `src-port` 和 `dst-port` 接受单个端口或范围，例如 `src-port 10` 或 `src-port 10-20`。
- `src-mac-address` 接受 `xx:xx:xx:xx:xx:xx` 或 `xxxxxxxxxxxx` 格式。单词 `none` 表示规则不带源 MAC 地址：`src-mac-address none`。
- 认证器会设置每条规则的 `switch` 和 `ports`。除非属性中已设置 `src-mac-address`，否则认证器还会将其设置为设备的地址。
- 规则以 `action drop` 或 `action allow` 结尾。未指定操作时，规则允许通过。
- 多条规则用逗号分隔。

丢弃 ARP 帧（EtherType 0x0806，十进制 2054）：

```text
Mikrotik-Switching-Filter = "mac-protocol 2054 action drop"
```

```ros
/interface/ethernet/switch/rule/print
Flags: X - disabled, I - invalid, D - dynamic 
 0  D ;;; dot1x dynamic
      switch=switch1 ports=ether1 src-mac-address=CC:2D:E0:11:22:33/FF:FF:FF:FF:FF:FF mac-protocol=arp copy-to-cpu=no redirect-to-cpu=no mirror=no new-dst-ports=""
```

允许 UDP（IP 协议 17）访问目标端口 100，并丢弃其余所有流量：

```text
Mikrotik-Switching-Filter = "protocol 17 dst-port 100 action allow, action drop"
```

```ros
/interface/ethernet/switch/rule/print
Flags: X - disabled, I - invalid, D - dynamic 
 0  D ;;; dot1x dynamic
      switch=switch1 ports=ether1 src-mac-address=CC:2D:E0:11:22:33/FF:FF:FF:FF:FF:FF protocol=udp dst-port=100 copy-to-cpu=no redirect-to-cpu=no mirror=no 

 1  D ;;; dot1x dynamic
      switch=switch1 ports=ether1 src-mac-address=CC:2D:E0:11:22:33/FF:FF:FF:FF:FF:FF copy-to-cpu=no redirect-to-cpu=no mirror=no new-dst-ports=""
```

仅允许已认证设备的 MAC 地址，丢弃其他所有源地址：

```text
Mikrotik-Switching-Filter = "action allow, src-mac-address none action drop"
```

```ros
/interface/ethernet/switch/rule/print 
Flags: X - disabled, I - invalid; D - dynamic 
 0  D ;;; dot1x dynamic
      switch=switch1 ports=ether1 src-mac-address=CC:2D:E0:01:6D:EB/FF:FF:FF:FF:FF:FF copy-to-cpu=no redirect-to-cpu=no mirror=no 

 1  D ;;; dot1x dynamic
      switch=switch1 ports=ether1 copy-to-cpu=no redirect-to-cpu=no mirror=no new-dst-ports="" 
```

### 示例 {#example}

`ether2` 上的设备只能访问 UDP 端口 50 上的网络 192.168.50.0/24。交换机规则作用于硬件卸载的网桥端口，因此请先检查 `H` 标志：

```ros
/interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE                   BRIDGE                   HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0   H ether1                      bridge1                  yes    1     0x80         10                 10       none
 1   H ether2                      bridge1                  yes    1     0x80         10                 10       none
 2   H ether12                     bridge1                  yes    1     0x80         10                 10       none
```

RADIUS 服务器在 Access-Accept 中发送该属性：

```text
02:35:38 radius,debug,packet received Access-Accept with id 121 from 10.1.2.3:1812 
(..)
02:35:38 radius,debug,packet     MT-Switching-Filter = "mac-protocol 2048 dst-address 192.168.50.0/24 dst-port 50 protocol 17 action allow,action drop"
```

认证方添加两条规则：

```ros
/interface/ethernet/switch/rule/print 
Flags: X - disabled, I - invalid; D - dynamic 
 0  D ;;; dot1x dynamic
      switch=switch1 ports=ether2 src-mac-address=CC:2D:E0:11:22:33/FF:FF:FF:FF:FF:FF mac-protocol=ip dst-address=192.168.50.0/24 protocol=udp dst-port=50 copy-to-cpu=no redirect-to-cpu=no mirror=no 

 1  D ;;; dot1x dynamic
      switch=switch1 ports=ether2 src-mac-address=CC:2D:E0:11:22:33/FF:FF:FF:FF:FF:FF copy-to-cpu=no redirect-to-cpu=no mirror=no new-dst-ports="" 
```

## 将 RouterOS 端口作为请求方连接 {#connect-a-routeros-port-as-a-supplicant}

路由器或交换机可以将自身的端口认证到 802.1X 网络。认证方法有 EAP-MSCHAPv2、EAP-PEAP（PEAPv0 配合 EAP-MSCHAPv2）、EAP-TTLS 和 EAP-TLS。

使用名称和密码时：

```ros
/interface/dot1x/client/add interface=ether2 \
    eap-methods=eap-peap identity=tst password=Example-pass-1
```

- EAP-PEAP、EAP-TTLS 和 EAP-TLS 会校验 RADIUS 服务器的证书。请先导入签发该证书的证书颁发机构，作为受信任的[证书](/docs/authentication-authorization-accounting/certificates)。缺少该证书时，认证会被拒绝，日志中会出现 `rejected: ssl: no trusted CA certificate found`。
- EAP-MSCHAPv2 不需要证书，但它也不校验服务器。
- `check-certificate` 决定客户端如何处理服务器证书。默认为 `yes`。设为 `no` 时，客户端接受任意服务器证书，即使客户端不信任该证书颁发机构，认证也能成功。设为 `yes` 时，签发者必须受信任，并且启用吊销检查时，已吊销的证书会被拒绝。`yes-without-crl` 会校验签发者，但跳过吊销列表。
- `anon-identity` 是 EAP-PEAP 和 EAP-TTLS 在加密隧道之外显示的名称。未设置时，使用 `identity`。设置后，认证方以外层名称列出该会话。
- `eap-methods` 可以列出多种方法。

EAP-TLS 使用客户端证书代替密码。请连同私钥一起导入证书，并在 `certificate` 中指定其名称：

```ros
/interface/dot1x/client/add interface=ether2 eap-methods=eap-tls \
    identity=tst certificate=dot1x-client
```

```ros
[admin@MikroTik] > /interface/dot1x/client/print detail
0  ;;; d1x
   interface=ether2 eap-methods=eap-tls identity="tst" anon-identity=""
   certificate=dot1x-client check-certificate=yes status="authenticated"
```

| 状态 | 含义 |
| :-- | :-- |
| `authenticated` | 认证成功。 |
| `authenticating` | 客户端已连接到认证器，认证正在进行中。 |
| `rejected` | 服务器拒绝了客户端。 |
| `disabled` | 客户端已禁用。 |
| `interface is down` | 接口未运行。 |
| `error` | 内部错误。 |

## 检查与故障排除 {#check-and-troubleshoot}

| 现象 | 检查内容 |
| :-- | :-- |
| 端口保持 `un-authorized`。 | 设备没有 supplicant。对于此类设备，请使用 `guest-vlan-id` 或 `auth-types=dot1x,mac-auth`。 |
| 端口为 `rejected-holding`，客户端为 `rejected`。 | RADIUS 服务器拒绝了名称、密码或证书。请检查服务器的日志。 |
| 客户端为 `rejected`，其日志中有 `no trusted CA certificate found`。 | 在客户端上导入 RADIUS 服务器的证书颁发机构作为受信任证书，或设置 `check-certificate=no` 以接受任意服务器证书。 |
| 客户端一直停留在 `authenticating`，且 RADIUS 服务器未收到请求。 | 认证方无法访问服务器。请检查 `/radius` 条目：它需要 `service=dot1x`、地址和密钥。请参阅 [RADIUS](/docs/authentication-authorization-accounting/radius)。 |
| 设备已通过认证，但不在 VLAN 中。 | 网桥需要 `vlan-filtering=yes`，且 Access-Accept 必须包含三个隧道属性。请使用 `radius,debug` 日志主题检查它们。 |

在带有 Dot1X 端口的网桥上保持启用 RSTP 或 MSTP：没有生成树协议，来自设备的 EAP 数据包可能不被接受。网桥默认具有 `protocol-mode=rstp`。对于不得发送 BPDU 或必须忽略收到的 BPDU 的端口，请在网桥端口上设置 `edge=yes`。

## 阅读更多 {#read-more}

- [`/interface/dot1x/server`](/docs/cli-reference/interface/dot1x/server), [`/interface/dot1x/server/active`](/docs/cli-reference/interface/dot1x/server/active), [`/interface/dot1x/server/state`](/docs/cli-reference/interface/dot1x/server/state), [`/interface/dot1x/client`](/docs/cli-reference/interface/dot1x/client)
- [RADIUS](/docs/authentication-authorization-accounting/radius)
- [User Manager](/docs/authentication-authorization-accounting/user-manager)
- [Certificates](/docs/authentication-authorization-accounting/certificates)
- [Switch chip features](/docs/bridging-and-switching/switch-chip-features)
