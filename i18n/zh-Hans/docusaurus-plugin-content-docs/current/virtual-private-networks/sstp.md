---
sidebar_key: "virtual-private-networks/sstp"
sidebar_position: 10
title: "SSTP"
description: "RouterOS 中的 SSTP：设置 SSTP 服务器和客户端，使用服务器证书保护隧道，要求客户端证书，选择 TLS 设置，开放防火墙，并查明客户端无法连接的原因。"
tags:
  - 'sstp'
  - 'vpn'
  - 'tls'
source: https://manual.mikrotik.com/docs/virtual-private-networks/sstp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:40:13.013Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Secure Socket Tunneling Protocol（SSTP）在 TLS 会话中承载 PPP 链路。它使用 TCP 端口 443（即 HTTPS 的端口），因此能通过大多数防火墙、NAT 设备和 Web 代理。当网络阻止其他 VPN 协议时，使用 SSTP。

- 用户及其设置位于 PPP 用户数据库或 RADIUS 服务器中：请参阅 [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)。
- SSTP 运行在 TCP 之上。在链路质量差时它仍然可靠，但相比使用 UDP 的 VPN 协议，其开销更大。
- Microsoft Windows 带有 SSTP 客户端。

连接分四步建立：

```mermaid
sequenceDiagram
    participant C as SSTP client
    participant S as SSTP server
    C->>S: 1. TCP connection to port 443
    C->>S: 2. TLS handshake
    S->>C: server certificate
    C->>S: 3. SSTP control packets inside HTTPS
    S->>C: SSTP connection set up
    C->>S: 4. PPP: authentication and addresses
    Note over C,S: PPP traffic flows over SSTP
```

1. 客户端向服务器打开 TCP 连接，默认使用端口 443。
2. TLS 启动，如果客户端已设置为检查服务器证书，则执行检查。
3. 客户端在 HTTPS 会话中发送 SSTP 控制数据包，双方建立 SSTP 连接。
4. PPP 在 SSTP 之上启动：客户端进行身份验证，链路获得其地址。

## 配置服务器和客户端 {#set-up-a-server-and-a-client}

在此示例中，服务器具有公网地址 203.0.113.1，并在隧道内具有地址 10.0.0.1：

```mermaid
graph LR
    c["<b>SSTP client</b><br />public 203.0.113.2<br />tunnel 10.0.0.99"] ---|"SSTP over HTTPS<br />TCP 443"| s["<b>SSTP server</b><br />public 203.0.113.1<br />tunnel 10.0.0.1"]
```

在服务器上，添加地址池、配置文件和用户，并启用 SSTP 服务器：

```ros
/ip/pool/add name=vpn-pool ranges=10.0.0.10-10.0.0.100
/ppp/profile/add name=vpn local-address=10.0.0.1 \
    remote-address=vpn-pool
/ppp/secret/add name=alice password=Example-pass-1 profile=vpn \
    service=sstp
/interface/sstp-server/server/set enabled=yes default-profile=vpn
```

在 RouterOS 客户端上，添加一个 SSTP 客户端并指定服务器地址：

```ros
/interface/sstp-client/add name=sstp-office connect-to=203.0.113.1 \
    user=alice password=Example-pass-1 disabled=no
```

```ros
[admin@Client] > /interface/sstp-client/monitor sstp-office once
               status: connected            
               uptime: 11s                  
             encoding: AES256-CBC           
                  mtu: 1500                 
        local-address: 10.0.0.99            
       remote-address: 10.0.0.1             
   local-ipv6-address: fe80::885c:c65:0:8   
  remote-ipv6-address: fe80::c17c:122c:f0:18
```

服务器会为该用户添加一个动态接口：

```ros
[admin@Server] > /interface/sstp-server/print detail
Flags: D - DYNAMIC; R - RUNNING
0 DR name="<sstp-alice>" user="alice" mtu=1500 client-address="203.0.113.2"
     uptime=12s encoding="AES256-CBC"
```

:::warning
该隧道没有证书。它只能在两台 RouterOS 设备之间工作，且虽然经过加密，但无法防御路径上的攻击者，攻击者可以伪装成服务器。通过互联网建立隧道时，请使用服务器证书。
:::

## 使用服务器证书保护隧道 {#secure-the-tunnel-with-a-server-certificate}

有了证书，客户端就可以检查自己是否与正确的服务器通信。服务器需要一张包含其地址或 DNS 名称的证书，客户端需要签发该证书的证书颁发机构（CA）。[证书](/docs/authentication-authorization-accounting/certificates)介绍了如何创建、签发、导出和导入证书。在本示例中，服务器证书的名称为 `sstp-server`，其中包含地址 203.0.113.1。

在服务器上设置证书：

```ros
/interface/sstp-server/server/set certificate=sstp-server
```

在客户端，将 CA 证书导入为受信任的证书并启用检查：

```ros
/interface/sstp-client/set sstp-office verify-server-certificate=yes
```

- 只有当服务器的证书由受信任的 CA 签发时，客户端才会连接。
- 使用 `verify-server-address-from-certificate=yes`（默认值）时，`connect-to` 中的地址或名称也必须出现在证书中。
- 客户端使用该证书将 TLS 会话与 PPP 认证绑定，这使服务器能够检查两者都是安全的。为此，请使用 MS-CHAPv2 认证。
- Windows 客户端始终检查服务器证书。由 Windows 已信任的 CA 签发的证书可立即使用。对于自建 CA，请将 CA 证书导入 Windows 计算机的受信任根存储。
- SSTP 证书的 RSA 密钥必须至少为 472 位。
- 客户端上的 `add-sni=yes` 会将服务器名称（TLS SNI）添加到首个 TLS 数据包中。

## 要求客户端证书 {#require-a-client-certificate}

服务器也可以要求每个客户端提供证书。向客户端提供一个由服务器 CA 信任的证书及其私钥：

```ros
/interface/sstp-client/set sstp-office certificate=sstp-client
```

在服务器端，CA 必须是受信任的证书。开启该检查：

```ros
/interface/sstp-server/server/set verify-client-certificate=yes
```

此时没有证书的客户端会被拒绝，服务器日志中会出现 `ssl: empty certificate chain received`。Windows 客户端无法发送客户端证书，因此此设置适用于 RouterOS 客户端。

## 选择 TLS 设置 {#choose-the-tls-settings}

- 服务器端和客户端的 `tls-version`：`any`、`only-1.2`、`only-1.3`、`min-1.2` 或 `min-1.3`。
- `pfs` 用于选择密钥交换方式。`yes` 使用 ECDHE-RSA 和 DHE-RSA，可提供完全前向保密；`required` 仅使用 ECDHE。
- `ciphers` 用于选择加密算法。
- 服务器端和客户端的 `port` 用于更改 TCP 端口。
- 客户端的 `http-proxy` 和 `proxy-port` 用于通过 Web Proxy 连接。

使用双方都允许的设置，例如在服务器和客户端上使用 `tls-version=only-1.2 pfs=yes`。

## 在防火墙中允许 SSTP {#allow-sstp-in-the-firewall}

默认防火墙会丢弃来自互联网的连接。请在默认丢弃规则之前放行 SSTP 服务器的端口：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=tcp \
    dst-port=443 in-interface-list=WAN comment="accept SSTP" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

## 通过隧道桥接以太网 {#bridge-ethernet-over-the-tunnel}

与其他 PPP 隧道一样，SSTP 可以通过 Bridge Control Protocol（BCP）承载以太网帧，从而使两侧网络构成同一个二层网络。请在两侧的 PPP 配置文件中设置 `bridge`：具体步骤请参阅 [L2TP](/docs/virtual-private-networks/l2tp)。

## 故障排查 {#troubleshoot}

RouterOS 客户端会将连接失败的原因写入日志。在以下输出中，客户端连接的服务器地址与证书中的地址不同：

```ros
[admin@Client] > /log/print where topics~"sstp"
 2026-11-20 09:11:23 sstp,ppp,info sstp-office: terminating... - ssl: name verification failed for: "CN=203.0.113.1" (6)
 2026-11-20 09:11:23 sstp,ppp,info sstp-office: disconnected
```

| 消息 | 含义 |
| :-- | :-- |
| `name verification failed` | `connect-to` 中的地址或名称不在服务器证书中。请使用证书中的名称连接，或设置 `verify-server-address-from-certificate=no`。 |
| `empty certificate chain received`（在服务器上） | 服务器要求提供客户端证书，而客户端没有。 |
| `Certificate is not yet valid` | 证书的起始日期在未来。请检查路由器的时间。 |
| `Certificate has expired` | 证书的结束日期已过去。请检查路由器的时间。 |
| `Invalid certificate purpose` | 该证书不能用于此用途。 |
| `Self signed certificate in a chain` | 证书链在此路由器上没有受信任的根证书。 |
| `Unable to get issuer certificate locally` | 此路由器上未导入 CA 证书。 |

当客户端保持 `disconnected` 状态且没有消息时，请检查客户端上的 CA 证书是否受信任、服务器防火墙是否接受该端口，以及用户名和密码是否正确。

## 阅读更多 {#read-more}

- [`/interface/sstp-server/server`](/docs/cli-reference/interface/sstp-server/server), [`/interface/sstp-server`](/docs/cli-reference/interface/sstp-server), [`/interface/sstp-client`](/docs/cli-reference/interface/sstp-client)
- [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)
- [Certificates](/docs/authentication-authorization-accounting/certificates)
- [L2TP](/docs/virtual-private-networks/l2tp)
