---
sidebar_key: "virtual-private-networks/openvpn"
sidebar_position: 7
title: "OpenVPN"
description: 'OpenVPN in RouterOS: set up an OpenVPN server with a certificate, connect a RouterOS client, choose the cipher and the transport, require client certificates, push routes, export and import .ovpn files, open the firewall, and the limits of the RouterOS implementation.'
tags:
  - 'openvpn'
  - 'tls'
source: https://manual.mikrotik.com/docs/virtual-private-networks/openvpn
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:11:35.278Z"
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

## Import a configuration file on a RouterOS client

A RouterOS client can be made from a `.ovpn` file. Copy the file to the router and import it with the user name, the password and the passphrase of the key:

```ros
/interface/ovpn-client/import-ovpn-configuration \
    file-name=office.ovpn ovpn-user=alice \
    ovpn-password=Example-pass-1 key-passphrase=Example-key-pass-1
```

- The command adds a disabled client interface with a name such as `ovpn-import1795166676`, and imports the certificates of the file. Check the settings and enable the interface.
- Import the file on a router that does not have its certificates yet. `skip-cert-import=yes` imports the settings without the certificates.
- A RouterOS client always sends a user name and a password. A server that authenticates with certificates only ignores them.

### TLS authentication keys

`tls-auth` and `tls-crypt` add a shared key that protects the TLS handshake. The RouterOS client supports them only through the import of a `.ovpn` file that has the key:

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

For `tls-crypt` and `tls-crypt v2`, the other system needs `auth SHA256` and no `key-direction` in the server configuration, and `auth SHA256` with `key-direction 1` in the client configuration.

## Carry Ethernet frames

With `mode=ethernet` on the server and on the client, the tunnel carries Ethernet frames. The client gets an address with the netmask set in `netmask` of the server (24 by default).

## Allow OpenVPN in the firewall

The default firewall drops connections that come from the internet. Accept the port of the server before the default drop rule, with the protocol that the server uses:

```ros
/ip/firewall/filter/add chain=input action=accept protocol=udp \
    dst-port=1194 in-interface-list=WAN comment="accept OpenVPN" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

## Use a VRF

`vrf` of a server sets the VRF in which it listens for connections. The default is `main`.

```ros
/interface/ovpn-server/server/set [find name=ovpn-server1] vrf=vrf1
```

## Troubleshoot

`monitor` on the client shows the reason of a failed connection in `status`, and the log has the same text under the topic `ovpn`.

| Status of the client | What to check |
| :-- | :-- |
| `disconnected`, or it stays at `link established` | The server is not reached. Check the address, the port, that the client and the server use the same `protocol`, and the firewall of the server. With `verify-server-certificate=yes`, also check that the address in `connect-to` is in the certificate of the server. |
| `terminating... - peer disconnected` | The cipher or the authentication of the client is not allowed on the server. |
| `TLS error: ssl: no trusted CA certificate found` | `verify-server-certificate=yes` is set and the CA of the server is not a trusted certificate on the client. |
| `TLS error: ssl: unknown certificate` | The server requires a client certificate and the client has none. |

## Read more

- [`/interface/ovpn-server/server`](/docs/cli-reference/interface/ovpn-server/server), [`/interface/ovpn-server`](/docs/cli-reference/interface/ovpn-server), [`/interface/ovpn-client`](/docs/cli-reference/interface/ovpn-client)
- [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)
- [Certificates](/docs/authentication-authorization-accounting/certificates)
