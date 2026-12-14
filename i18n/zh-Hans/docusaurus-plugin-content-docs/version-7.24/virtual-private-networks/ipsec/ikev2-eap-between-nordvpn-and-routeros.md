---
title: "IKEv2 EAP between NordVPN and RouterOS"
description: 'This page guides users through configuring an IKEv2 secured tunnel to NordVPN servers using EAP authentication in RouterOS v6.45+, covering root CA installation, server hostname lookup, IPsec tunnel setup with Phase 1/2 profiles and policies, mode configuration for EAP authentication, and peer/identity credential setup.'
tags:
  - 'ikev2'
  - 'ipsec'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/ipsec/ikev2-eap-between-nordvpn-and-routeros
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T02:22:59.878Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

从 RouterOS v6.45 开始，可以使用 EAP 认证与 NordVPN 服务器建立 IKEv2 安全隧道。本页介绍如何配置。

![](/img/fd0c91032452ce11.webp)

### 安装根 CA {#installing-the-root-ca}

首先下载并导入 NordVPN 根 CA 证书。

```
/tool/fetch url="https://downloads.nordvpn.com/certificates/root.der"
/certificate/import file-name=root.der

```

此时在 System/Certificates 菜单中应能看到受信任的 NordVPN Root CA 证书。

```
[admin@MikroTik] > /certificate/print where name~"root.der"
Flags: K - private-key, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, E - expired, T - trusted 
 #         NAME            COMMON-NAME            SUBJECT-ALT-NAME                                         FINGERPRINT           
 0       T root.der_0      NordVPN Root CA                                                                 8b5a495db498a6c2c8c...

```

### 查找服务器的主机名 {#finding-out-the-servers-hostname}

访问 [https://nordvpn.com/servers/tools/](https://nordvpn.com/servers/tools/) 并查找推荐服务器的主机名。在本例中为 lv20.nordvpn.com。

![](/img/691115748c0365fa.webp)

### 配置 IPsec 隧道 {#setting-up-the-ipsec-tunnel}

建议单独创建 Phase 1 配置文件和 Phase 2 提议配置，以免影响现有或将来的 IPsec 配置。

```
/ip/ipsec/profile
add name=NordVPN
/ip/ipsec/proposal
add name=NordVPN pfs-group=none

```

虽然可以使用默认策略模板生成策略，但建议创建新的策略组和模板，以将此配置与其他任何 IPsec 配置隔离开来。

```
/ip/ipsec/policy/group
add name=NordVPN
/ip/ipsec/policy
add dst-address=0.0.0.0/0 group=NordVPN proposal=NordVPN src-address=0.0.0.0/0 template=yes

```

创建一个新的 mode config 条目，设置 responder=no，用于从服务器请求配置参数。

```
/ip/ipsec/mode-config
add name=NordVPN responder=no

```

Lastly, create peer and identity configurations. Specify your NordVPN credentials in the username and password parameters.

```
/ip/ipsec/peer
add address=lv20.nordvpn.com exchange-mode=ike2 name=NordVPN profile=NordVPN
/ip/ipsec/identity
add auth-method=eap certificate="" eap-methods=eap-mschapv2 generate-policy=port-strict mode-config=NordVPN peer=NordVPN policy-template-group=NordVPN username=support@mikrotik.com password=secret

```

验证连接是否已成功建立。

```
/ip/ipsec
active-peers print
installed-sa print

```

### 选择通过隧道发送的内容 {#choosing-what-to-send-over-the-tunnel}

如果查看生成的动态策略，会发现只有具有特定源地址（由 mode config 接收）的流量才会通过隧道发送。但在大多数情况下，路由器需要将特定设备或网络通过隧道进行路由。此时，可以使用源 NAT 更改数据包的源地址，使其与 mode config 地址匹配。由于 mode config 地址是动态的，因此无法创建静态源 NAT 规则。在 RouterOS 中，可以为 mode config 客户端生成动态源 NAT 规则。

#### 选项 1：通过隧道发送所有流量 {#option-1-sending-all-traffic-over-the-tunnel}

在本示例中，路由器后有一个本地网络 10.5.8.0/24，我们希望将该网络的所有流量都通过隧道发送。首先，必须新建一个包含该本地网络的 IP/Firewall/Address list。

```
/ip/firewall/address-list
add address=10.5.8.0/24 list=local
```

也可以仅指定单个主机，使所有流量都通过隧道发送。示例：

```
/ip/firewall/address-list
add address=10.5.8.120 list=local
add address=10.5.8.23 list=local

```

完成后，即可将新建的 IP/Firewall/Address list 分配到 mode config 配置中。

```
/ip/ipsec/mode-config
set [ find name=NordVPN ] src-address-list=local
```

验证隧道建立后是否正确动态生成源 NAT 规则。

```
[admin@MikroTik] > /ip/firewall/nat/print 
Flags: X - disabled, I - invalid, D - dynamic 
 0  D ;;; ipsec mode-config
      chain=srcnat action=src-nat to-addresses=192.168.77.254 src-address-list=local dst-address-list=!local

```

:::info
Warning

确保动态 mode config 地址不属于本地网络。

**重要：**也可以组合两个选项（1 和 2），以仅允许特定本地地址/网络访问特定地址。
:::

#### Option 2: Accessing certain addresses over the tunnel

It is also possible to send only specific traffic over the tunnel by using the connection-mark parameter in the Mangle firewall. It works similarly to Option 1 - a dynamic NAT rule is generated based on the configured connection-mark parameter under mode config.

First of all, set the connection-mark under your mode config configuration.

```
/ip/ipsec/mode-config
set [ find name=NordVPN ] connection-mark=NordVPN

```

When it is done, a NAT rule is generated with the dynamic address provided by the server:

```
[admin@MikroTik] > /ip/firewall/nat/print 
Flags: X - disabled, I - invalid, D - dynamic 
 0  D ;;; ipsec mode-config
      chain=srcnat action=src-nat to-addresses=192.168.77.254 connection-mark=NordVPN 

```

After that, it is possible to apply this connection-mark to any traffic using the Mangle firewall. In this example, access to [mikrotik.com](http://mikrotik.com) and 8.8.8.8 is granted over the tunnel.

Create a new address list:

```
/ip/firewall/address-list
add address=mikrotik.com list=VPN
add address=8.8.8.8 list=VPN

```

Apply connection-mark to traffic matching the created address list:

```
/ip/firewall/mangle
add action=mark-connection chain=prerouting dst-address-list=VPN new-connection-mark=NordVPN passthrough=yes

```

:::info
It is also possible to combine both options (1 and 2) to allow access to specific addresses only for specific local addresses/networks
:::
