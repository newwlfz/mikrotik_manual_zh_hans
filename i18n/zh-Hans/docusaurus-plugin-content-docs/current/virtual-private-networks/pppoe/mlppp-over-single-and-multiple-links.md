---
sidebar_key: "virtual-private-networks/pppoe/mlppp-over-single-and-multiple-links"
sidebar_position: 2
title: "MLPPP over single and multiple links"
description: 'Multilink PPP in RouterOS: use MRRU on a single PPP link to carry full-size packets without lowering the TCP MSS, and join several PPPoE links to one provider into a single connection.'
tags:
  - 'mlppp'
  - 'ppp'
  - 'lcp'
source: https://manual.mikrotik.com/docs/virtual-private-networks/pppoe/mlppp-over-single-and-multiple-links
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:11:35.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

多链路 PPP（MP、MLPPP、[RFC 1990](https://tools.ietf.org/html/rfc1990)）将数据包拆分为分片，通过一条或多条 PPP 链路发送，并在对端重新组合。两端都必须支持该功能：链路启动时双方通过 LCP 选项协商启用。RouterOS 以两种方式使用该功能：

- 在单条链路上，用于承载大于该链路 MTU 的数据包。
- 在连接到同一台服务器的多条链路上，将它们作为一条连接使用。

## 单条链路上的 MLPPP {#mlppp-over-a-single-link}

PPP 链路的 MTU 低于以太网：例如 PPPoE 为 1492 字节。在两端都设置 Maximum Received Reconstructed Unit（`mrru`）后，链路会拆分较大的数据包，由对端重新组合，因此完整的 1500 字节数据包可以通过。

在服务器和客户端上设置 `mrru`：

```ros
/interface/pppoe-server/server/set [find service-name=internet] \
    mrru=1600
```

```ros
/interface/pppoe-client/set pppoe-out1 mrru=1600
```

客户端再次连接后，`monitor` 会显示该链路的 MTU 更大（`mrru=1600` 时为 1596），并且一个不允许分片的 1500 字节数据包可以通过。

- 两端都启用 MRRU 时，无需通过防火墙 mangle 规则降低 TCP MSS，并且 MRRU 所需的 CPU 比每个客户端使用两条 mangle 规则更少。
- `mrru` 最大可为 65535 字节。
- Windows 在连接的 Networking 选项卡设置中将其称为“Negotiate multi-link for single link connections”。其 MRRU 始终为 1614，因此为 Windows 客户端提供服务的服务器应使用 `mrru=1614`。
- 启用 MPPE 加密时，链路的 MTU 会降低 4 字节。

## 多链路 MLPPP {#mlppp-over-multiple-links}

A PPPoE client can use several physical links to one provider as a single connection, for example two DSL lines. All links must end on the same server, the server must support MLPPP over multiple links, and all links use the same user name and password.

RouterOS supports this as a client only. A RouterOS PPPoE server does not join several links.

In this example the router has two links to the provider, on ether1 and ether2. The PPPoE client pppoe-out1 uses both as one connection:

```mermaid
graph LR
    lan["LAN"] --- r["<b>Router</b><br />PPPoE client pppoe-out1<br />over ether1 and ether2"]
    r ---|"ether1, link 1"| isp["<b>Provider</b><br />PPPoE server<br />with MLPPP"]
    r ---|"ether2, link 2"| isp
    isp --- net(("Internet"))
```

Name all the interfaces in `interface` of the client:

```ros
/interface/pppoe-client/add name=pppoe-out1 service-name=ISP \
    interface=ether1,ether2 user=alice password=Example-pass-1 \
    add-default-route=yes use-peer-dns=yes disabled=no
```

`active-links` in the output of `/interface/pppoe-client/monitor` shows how many links the connection uses. If it is 1 with two interfaces, the server does not support MLPPP over multiple links.

The rest of the configuration is the same as for a client on one link: the PPPoE client interface is the WAN interface of the router. See [PPPoE](/docs/virtual-private-networks/pppoe) and, for the firewall, [Filter](/docs/firewall-and-quality-of-service/firewall/filter).

## Read more

- [`/interface/pppoe-client`](/docs/cli-reference/interface/pppoe-client), [`/interface/pppoe-server/server`](/docs/cli-reference/interface/pppoe-server/server)
- [PPPoE](/docs/virtual-private-networks/pppoe)
