---
sidebar_key: "virtual-private-networks/openvpn"
sidebar_position: 7
title: "OpenVPN"
description: "RouterOS 中的 OpenVPN：使用证书设置 OpenVPN 服务器、连接 RouterOS 客户端、选择加密算法和传输方式、要求客户端证书、推送路由、导出和导入 .ovpn 文件、开放防火墙，以及 RouterOS 实现的限制。"
tags:
  - 'openvpn'
  - 'tls'
source: https://manual.mikrotik.com/docs/virtual-private-networks/openvpn
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

OpenVPN 是一种使用 TLS 的 VPN 协议。Linux、Windows、macOS 及其他系统均有客户端，因此它是计算机和手机远程访问的常用选择。RouterOS 有自己的 OpenVPN 服务器和客户端实现。

- 隧道承载路由 IP 流量（`mode=ip`，称为 `tun`）或以太网帧（`mode=ethernet`，称为 `tap`）。
- 它通过 TCP 或 UDP 运行，默认端口为 1194，支持 IPv4 和 IPv6。
- 用户及其设置位于 PPP 用户数据库或 RADIUS 服务器中：参见 [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)。

在示例中，办公室路由器的公网地址为 203.0.113.1，隧道内地址为 10.0.0.1，办公室网络为 192.168.88.0/24。客户端从地址池 10.0.0.10-10.0.0.100 获取地址：

```mermaid
graph LR
    c1["<b>RouterOS client</b><br />ovpn-office"] ---|"OpenVPN, UDP 1194"| s["<b>Office router</b><br />public 203.0.113.1<br />tunnel 10.0.0.1"]
    c2["<b>Laptop or phone</b><br />.ovpn file"] ---|"OpenVPN, UDP 1194"| s
    s --- lan["Office network<br />192.168.88.0/24"]
```

## Limitations

RouterOS 并不支持 OpenVPN 的所有功能，并且此处未列出所有不受支持的功能。最重要的几项：

- LZO 压缩。OpenVPN 已弃用压缩，且不建议使用：启用压缩的隧道容易受到 VORACLE 攻击。
- 加密算法协商（NCP）。连接到 RouterOS 服务器的客户端必须在 `.ovpn` 文件中设置加密算法。RouterOS 导出的文件已包含该设置。
- `tls-auth`、`tls-crypt` 和 `tls-crypt v2` 仅在 RouterOS 客户端中生效，且仅当从 `.ovpn` 文件导入配置时可用。

密码最多可包含 1000 个字符。

## 设置服务器 {#set-up-a-server}

服务器需要证书。[证书](/docs/authentication-authorization-accounting/certificates) 说明了如何创建和签名证书。在此示例中，证书的名称为 `ovpn-server`，并包含路由器地址 203.0.113.1。

添加地址池、配置文件和用户，然后添加服务器：

```ros
/ip/pool/add name=vpn-pool ranges=10.0.0.10-10.0.0.100
/ppp/profile/add name=vpn local-address=10.0.0.1 \
    remote-address=vpn-pool
/ppp/secret/add name=alice password=Example-pass-1 profile=vpn \
    service=ovpn
/interface/ovpn-server/server/add name=ovpn-server1 \
    certificate=ovpn-server default-profile=vpn protocol=udp \
    auth=sha256 cipher=aes256-gcm disabled=no
```

- 新服务器只允许使用 `blowfish128` 和 `aes128-cbc` 这两种加密算法，而 RouterOS 客户端默认使用 `blowfish128` 和 `sha1`。这些是旧算法：请按示例设置 `cipher` 和 `auth`。
- 新服务器使用 TCP。UDP 开销更小，是常用的选择。
- 证书有有效期限。请正确设置服务器和客户端的 [clock](/docs/system-information-and-utilities/clock)（例如使用 NTP），否则证书校验会失败。

## 连接 RouterOS 客户端 {#connect-a-routeros-client}

添加与服务器使用相同协议、加密算法和认证方式的客户端：

```ros
/interface/ovpn-client/add name=ovpn-office connect-to=203.0.113.1 \
    protocol=udp auth=sha256 cipher=aes256-gcm \
    user=alice password=Example-pass-1 disabled=no
```

`/interface/ovpn-client/monitor ovpn-office once` 显示 `status: connected`，并在 `encoding` 中显示算法，此处为 `AES-256-GCM/SHA256`。服务器会为该用户添加动态接口 `<ovpn-alice>`，`/ppp/active` 会列出该用户，其服务为 `ovpn`。

- 当服务器不允许该客户端的加密算法或认证方式时，客户端显示 `terminating... - peer disconnected`。
- 使用 GCM 加密算法时，`auth=null` 也可用，因为该算法自身会对数据包进行认证。
- 要访问服务器后面的网络，请在客户端上添加路由，将客户端接口作为网关，或让服务器推送路由。

## 检查服务器证书并要求客户端证书 {#check-the-server-certificate-and-require-client-certificates}

在未做更多设置的情况下，客户端不会检查服务器的证书。要检查该证书，请在客户端上将签发该证书的证书颁发机构（CA）导入为受信任证书，并设置：

```ros
/interface/ovpn-client/set ovpn-office verify-server-certificate=yes
```

随后，客户端还会检查 `connect-to` 中的地址或名称是否包含在证书中。

服务器可以要求每个客户端提供证书。客户端证书必须由服务器信任的 CA 签发：

```ros
/interface/ovpn-server/server/set [find name=ovpn-server1] \
    require-client-certificate=yes
```

```ros
/interface/ovpn-client/set ovpn-office certificate=ovpn-client
```

未提供证书的客户端会被拒绝，并显示 `TLS error: ssl: unknown certificate`。

## 向客户端推送路由 {#push-routes-to-the-clients}

服务器可以向客户端发送路由，这样客户端就无需配置静态路由。每条路由的格式为 `network netmask gateway`，多条路由之间用逗号分隔：

```ros
/interface/ovpn-server/server/set [find name=ovpn-server1] \
    push-routes="192.168.88.0 255.255.255.0 10.0.0.1"
```

客户端在连接时添加路由：

```ros
[admin@Client] > /ip/route/print where gateway~"ovpn|10.0.0.1"
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, v - VPN
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY      ROUTING-TABLE  DISTANCE
DAc 10.0.0.0/24      ovpn-office  main                  0
DAv 192.168.88.0/24  10.0.0.1     main                  1
```

- `push-routes` 最多可包含 1400 个字符或 37 条路由。`push-routes-ipv6` 用于 IPv6 路由，例如 `push-routes-ipv6="fdaa::/64,2001:db8::/32"`。
- `redirect-gateway=def1` 将客户端的全部流量通过隧道发送。客户端会添加 0.0.0.0/1 和 128.0.0.0/1 这两条路由，其优先级高于客户端的默认路由。
- 在 RouterOS 客户端上设置 `route-nopull=yes` 会忽略服务器发送的路由。

## 为其他客户端导出配置文件 {#export-a-configuration-file-for-other-clients}

`export-client-configuration` 会写入一个 `.ovpn` 文件，计算机和手机上的 OpenVPN 客户端均可导入该文件。它需要 CA 证书、客户端证书及其密钥以文件形式存在，并且服务器必须设置 `require-client-certificate=yes`。在本示例中，`vpn-ca` 是签发服务器证书的 CA，`ovpn-client` 是该 CA 签发的客户端证书；请为每个用户各创建一个客户端证书。首先导出客户端证书及其密钥：

```ros
/certificate/export-certificate ovpn-client file-name=client1 \
    export-passphrase=Example-key-pass-1
/certificate/export-certificate vpn-ca file-name=vpn-ca
/interface/ovpn-server/server/export-client-configuration \
    server=ovpn-server1 server-address=203.0.113.1 \
    ca-certificate=vpn-ca.crt client-certificate=client1.crt \
    client-cert-key=client1.key
```

该命令写入的文件名形如 `client1795166484.ovpn`。文件中包含服务器的地址、端口、协议和加密算法，以及三份证书。用户还需要输入自己的用户名和密码：文件会提示输入（`auth-user-pass`）。从路由器的 [files](/docs/system-information-and-utilities/files) 中复制该文件。

该文件包含客户端的私钥。请以安全的方式将其发送给用户，并通过另一途径告知密钥的口令。

另外两个示例文件，分别用于客户端和运行在其他系统上的 OpenVPN 服务器：[client-1.ovpn](pathname:///assets/291241994_client-1.ovpn)、[server-1.conf](pathname:///assets/291241995_server-1.conf)。

## 在 RouterOS 客户端上导入配置文件 {#import-a-configuration-file-on-a-routeros-client}

RouterOS 客户端可通过 `.ovpn` 文件创建。将该文件复制到路由器，并使用用户名、密码和密钥的 passphrase 进行导入：

```ros
/interface/ovpn-client/import-ovpn-configuration \
    file-name=office.ovpn ovpn-user=alice \
    ovpn-password=Example-pass-1 key-passphrase=Example-key-pass-1
```

- 该命令会添加一个已禁用的客户端接口，其名称类似 `ovpn-import1795166676`，并导入该文件中的证书。检查设置并启用该接口。
- 在尚无证书的路由器上导入该文件。`skip-cert-import=yes` 仅导入设置而不导入证书。
- RouterOS 客户端始终发送用户名和密码。仅使用证书进行身份验证的服务器会忽略它们。

### TLS 认证密钥 {#tls-authentication-keys}

`tls-auth` 和 `tls-crypt` 会添加一个用于保护 TLS 握手的共享密钥。RouterOS 客户端仅支持通过导入包含该密钥的 `.ovpn` 文件来使用它们：

```text
key-direction 1
<tls-auth>
#
# 2048 bit OpenVPN static key
#
-----BEGIN OpenVPN Static key V1-----
-----END OpenVPN Static key V1-----
</tls-auth>
```

对于 `tls-crypt` 和 `tls-crypt v2`，另一端的系统需要在服务器配置中设置 `auth SHA256` 且不设置 `key-direction`，并在客户端配置中设置 `auth SHA256` 和 `key-direction 1`。

## 承载以太网帧 {#carry-ethernet-frames}

当服务器和客户端都使用 `mode=ethernet` 时，隧道承载以太网帧。客户端获得的地址使用服务器 `netmask` 中设置的子网掩码（默认为 24）。

## 在防火墙中允许 OpenVPN {#allow-openvpn-in-the-firewall}

默认防火墙会丢弃来自互联网的连接。在默认丢弃规则之前，使用服务器所用的协议接受该服务器的端口：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=udp \
    dst-port=1194 in-interface-list=WAN comment="accept OpenVPN" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

## 使用 VRF {#use-a-vrf}

服务器的 `vrf` 用于设置其监听连接所在的 VRF。默认为 `main`。

```ros
/interface/ovpn-server/server/set [find name=ovpn-server1] vrf=vrf1
```

## 故障排查 {#troubleshoot}

在客户端上运行 `monitor` 时，`status` 会显示连接失败的原因，日志中也会在 `ovpn` 主题下显示相同的文本。

| 客户端状态 | 需要检查的内容 |
| :-- | :-- |
| `disconnected`，或一直停留在 `link established` | 无法访问服务器。请检查地址、端口、客户端和服务器是否使用相同的 `protocol`，以及服务器的防火墙。如果设置了 `verify-server-certificate=yes`，还要检查 `connect-to` 中的地址是否包含在服务器的证书中。 |
| `terminating... - peer disconnected` | 服务器不允许客户端使用的加密方式或身份验证方式。 |
| `TLS error: ssl: no trusted CA certificate found` | 设置了 `verify-server-certificate=yes`，并且服务器的 CA 在客户端上不是受信任的证书。 |
| `TLS error: ssl: unknown certificate` | 服务器要求提供客户端证书，而客户端没有。 |

## 阅读更多 {#read-more}

- [`/interface/ovpn-server/server`](/docs/cli-reference/interface/ovpn-server/server), [`/interface/ovpn-server`](/docs/cli-reference/interface/ovpn-server), [`/interface/ovpn-client`](/docs/cli-reference/interface/ovpn-client)
- [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)
- [Certificates](/docs/authentication-authorization-accounting/certificates)
