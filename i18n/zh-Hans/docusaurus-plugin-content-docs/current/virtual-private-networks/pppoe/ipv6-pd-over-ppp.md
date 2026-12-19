---
sidebar_key: "virtual-private-networks/pppoe/ipv6-pd-over-ppp"
sidebar_position: 1
title: "PPP 上的 IPv6 PD"
description: "在 RouterOS 中通过 PPP 进行 IPv6 前缀委派：从地址池中为每个 PPPoE 用户分配一个 IPv6 前缀，并配合动态 DHCPv6 Server，在客户端请求该前缀并在 LAN 上使用。"
tags:
  - 'ipv6'
  - 'dhcpv6'
  - 'ppp'
source: https://manual.mikrotik.com/docs/virtual-private-networks/pppoe/ipv6-pd-over-ppp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:11:35.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "PPP 上的 IPv6 PD"
---

PPP 服务器可以为每个用户的用户路由器后面的网络分配一个 IPv6 前缀。这就是通过 PPP 链路的 DHCPv6 前缀委派（PD）：当用户连接时，服务器在该用户的接口上添加一个动态 [DHCPv6 服务器](/docs/network-management/dhcp/dhcpv6-server)，而用户的用户路由器通过 DHCPv6 客户端向它请求前缀。

本示例使用 PPPoE。

## Server

添加 IPv6 地址池。该地址池从 /56 地址块中为每个用户分配一个 /60 前缀：

```ros
/ipv6/pool/add name=pd-pool prefix=2001:db8:7501:ff00::/56 \
    prefix-length=60
```

在用户所属 PPP profile 的 `dhcpv6-pd-pool` 中设置该地址池：

```ros
/ppp/profile/set subscribers dhcpv6-pd-pool=pd-pool
```

该设置仅对更改后连接的用户生效。[PPPoE](/docs/virtual-private-networks/pppoe) 页面介绍如何添加服务器、配置文件和用户。

## 客户端 {#client}

在用户的路由器上，在 PPPoE 客户端接口上添加 DHCPv6 客户端。该客户端请求前缀并将其放入 IPv6 地址池：

```ros
/ipv6/dhcp-client/add interface=pppoe-out1 request=prefix \
    pool-name=lan-pool pool-prefix-length=64 add-default-route=yes
```

为 LAN 分配地址池中的地址。`advertise=yes` 会向前缀通告到 LAN 中的设备：

```ros
/ipv6/address/add interface=bridge from-pool=lan-pool advertise=yes
```

## 检查 {#check}

在服务器上，存在一个针对该用户的动态 DHCPv6 Server，绑定信息显示该前缀：

```ros
[admin@Server] > /ipv6/dhcp-server/print
Flags: D - DYNAMIC
Columns: NAME, INTERFACE, ADDRESS-POOL, PREFIX-POOL, PREFERENCE, LEASE-TIME
#   NAME           INTERFACE      ADDRESS-POOL  PREFIX-POOL  PREFERENCE  LE
0 D <pppoe-alice>  <pppoe-alice>  static-only   pd-pool             255  1d

[admin@Server] > /ipv6/dhcp-server/binding/print
Flags: D - DYNAMIC
Columns: ADDRESS, DUID, SERVER, STATUS
#   ADDRESS                  DUID                    SERVER         STATUS
0 D 2001:db8:7501:ff00::/60  0x0003000152540b7e0101  <pppoe-alice>  bound 
```

服务器还会通过该用户的接口为该前缀添加一条路由。

在客户端上，DHCPv6 客户端处于 `bound` 状态，且地址池中已有该前缀：

```ros
[admin@Client] > /ipv6/dhcp-client/print
Columns: INTERFACE, STATUS, REQUEST, PREFIX
# INTERFACE   STATUS  REQUEST  PREFIX                            
0 pppoe-out1  bound   prefix   2001:db8:7501:ff00::/60, 23h59m45s

[admin@Client] > /ipv6/pool/print
Flags: D - DYNAMIC
Columns: NAME, PREFIX, PREFIX-LENGTH, ACTUAL-PREFIX, VALID-LIFETIME
#   NAME      PREFIX                   PR  ACTUAL-PREFIX            VALID-LIF
0 D lan-pool  2001:db8:7501:ff00::/60  64  2001:db8:7501:ff00::/60  23h59m44s
```

随后，LAN 接口会从地址池中获得一个 /64 前缀（此处为 2001:db8:7501:ff00::/64），请查看 `/ipv6/address/print`。

## 阅读更多 {#read-more}

- [`/ppp/profile`](/docs/cli-reference/ppp/profile), [`/ipv6/dhcp-client`](/docs/cli-reference/ipv6/dhcp-client), [`/ipv6/pool`](/docs/cli-reference/ipv6/pool)
- [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)
- [PPPoE](/docs/virtual-private-networks/pppoe)
- [DHCPv6 server](/docs/network-management/dhcp/dhcpv6-server)
