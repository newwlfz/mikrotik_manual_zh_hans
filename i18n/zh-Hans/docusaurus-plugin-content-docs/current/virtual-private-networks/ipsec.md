---
sidebar_key: "virtual-private-networks/ipsec"
title: "IPsec"
description: "RouterOS 中的 IPsec：各菜单的作用、应选择哪种配置、IKE 及其两个阶段的工作方式、Diffie-Hellman 组、AH 和 ESP、隧道模式和传输模式、支持的算法以及硬件加速。"
tags:
  - 'ipsec'
  - 'ike'
  - 'diffie-hellman'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipsec
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T10:01:56.280Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Internet Protocol Security（IPsec）是互联网工程任务组（IETF）的一套协议，用于在互联网等不受信任的网络上保护 IP 数据包。它对两台路由器之间，或路由器与远程设备之间的流量进行加密和认证，并可与大多数厂商的设备配合使用。

这些协议分为三组：

- **Internet Key Exchange (IKE)** 用于生成和更新密钥。
- **Encapsulating Security Payload (ESP)**，RFC 4303，用于加密和认证数据包。
- **Authentication Header (AH)**，RFC 4302，仅用于认证数据包。

## 选择部署方案 {#choose-a-setup}

| 您想要 | 请参阅 |
| :-- | :-- |
| 连接两个办公室的网络 | [站点到站点隧道](/docs/virtual-private-networks/ipsec/site-to-site) |
| 在隧道上运行动态路由，或将流量路由到隧道中 | [使用 XFRM 的基于路由的 IPsec](/docs/virtual-private-networks/ipsec/route-based-ipsec-xfrm) |
| 让远程计算机和手机使用证书连接 | [使用证书的 Road warrior](/docs/virtual-private-networks/ipsec/road-warrior-ikev2-certificates) |
| 让远程用户使用用户名和密码连接 | [使用 EAP 和 User Manager 的 Road warrior](/docs/virtual-private-networks/ipsec/road-warrior-ikev2-eap) |
| 使用共享密钥保护 L2TP、GRE、IPIP 或 EoIP 隧道 | 隧道的 `ipsec-secret`：请参阅 [L2TP](/docs/virtual-private-networks/l2tp)、[GRE](/docs/virtual-private-networks/gre)、[IPIP](/docs/virtual-private-networks/ipip)、[EoIP](/docs/virtual-private-networks/eoip) |
| 仅允许加密流量，或使用特定的 WAN 地址 | [IPsec 的防火墙和路由](/docs/virtual-private-networks/ipsec/firewall-and-routing) |
| 排查隧道无法工作的原因 | [故障排除](/docs/virtual-private-networks/ipsec/troubleshooting) |
| 连接到 NordVPN | [NordVPN 与 RouterOS 之间的 IKEv2 EAP](/docs/virtual-private-networks/ipsec/ikev2-eap-between-nordvpn-and-routeros) |
| 使用量子密钥分发添加抗量子预共享密钥（PPK） | [RouterOS IPsec 中的 QKD 集成](/docs/virtual-private-networks/ipsec/qkd-integration-in-routeros-ipsec-ppk) |

## 配置菜单 {#the-configuration-menus}

RouterOS 中的 IPsec 连接由 `/ip/ipsec` 下的若干条目组成：

| 菜单 | 内容 |
| :-- | :-- |
| [`profile`](/docs/cli-reference/ip/ipsec/profile) | IKE 连接（阶段 1）的算法和计时器。 |
| [`proposal`](/docs/cli-reference/ip/ipsec/proposal) | 加密流量的算法和生存时间（阶段 2）。 |
| [`peer`](/docs/cli-reference/ip/ipsec/peer) | 对端：其地址、IKE 版本（`exchange-mode`）和 profile。`passive=yes` 的 peer 等待连接。 |
| [`identity`](/docs/cli-reference/ip/ipsec/identity) | 双方相互认证的方式：预共享密钥、证书或 EAP。它还为 peer 选择 mode config 和策略组。 |
| [`policy`](/docs/cli-reference/ip/ipsec/policy) | 加密哪些流量：源地址、目标地址以及 peer。`template=yes` 的 policy 是动态生成的策略的模式。 |
| [`policy/group`](/docs/cli-reference/ip/ipsec/policy/group) | 将策略模板与 identity 关联起来的名称。 |
| [`mode-config`](/docs/cli-reference/ip/ipsec/mode-config) | 服务器提供给远程客户端的地址、DNS 服务器和网络，或客户端请求的地址、DNS 服务器和网络。 |
| [`active-peers`](/docs/cli-reference/ip/ipsec/active-peers) | 当前存在的 IKE 连接。 |
| [`installed-sa`](/docs/cli-reference/ip/ipsec/installed-sa) | 当前用于加密流量的安全关联（SA）。 |

安装后，profile、proposal 和 policy template 的 `default` 条目即存在。示例会添加各自的条目，因此针对某条连接的更改不会影响另一条。

:::warning
IPsec 对时间变化很敏感。如果两端时钟以不同方式变化，隧道会中断，必须重新建立。请在两端使用 NTP 客户端。
:::

## IKE 的工作方式 {#how-ike-works}

IKE 自动验证两端身份并管理安全关联。IKE 服务在大多数时间不执行任何操作，仅在以下两种情况下开始工作：

- 流量匹配到尚无 SA 的策略。随后，路由器连接到该策略的对端。
- 远程对端建立连接。

在两种情况下，对端都分两个阶段建立连接：

- **阶段 1。** 对端就 IKE 消息的算法达成一致，并相互认证。它们还会为所有 SA 生成密钥材料。以下设置必须在两端匹配：
  - 认证方法
  - DH 组
  - 加密算法
  - 交换模式
  - 哈希算法
  - NAT-T
  - DPD 和生命周期（可选）
- **阶段 2。** 对端创建一个或多个 SA，IPsec 使用这些 SA 来加密数据。以下设置必须匹配：
  - IPsec 协议
  - 模式（tunnel 或 transport）
  - 认证方法
  - PFS（DH）组
  - 生命周期

每个 SA 都有一个生命周期：时间、数据量，或两者兼有。有两个限制。在软生命周期时，IKE 服务会创建新的 SA 来替换旧的 SA。在硬生命周期时，该 SA 会被移除。

:::warning

- 如果禁用 DPD，阶段 1 在生存期结束时不重新生成密钥；只有阶段 2 会重新生成密钥。要重新生成阶段 1 的密钥，请启用 DPD。
- 使用预共享密钥（PSK）进行认证容易受到离线攻击。这一点在 `aggressive` 交换模式下早已为人所知，在 `main` 和 `ike2` 模式下也同样可能发生。尽可能不要使用预共享密钥，而应使用证书。如果确实要使用密钥，请使其足够长且随机。
:::

IKE 可以提供完全前向保密（PFS）：为每个阶段 2 生成新的密钥材料，这样即使有人获得了阶段 1 的长期密钥，也无法读取用它建立的 SA 的全部数据。生成密钥材料对 CPU 的开销很大。即使在非常快的计算机上，一次 `modp8192` 交换也可能耗时数秒。没有 PFS 时，每个阶段 1 会进行一次；有 PFS 时，每个阶段 2 也会进行一次。

为避免 IKE 数据包在策略对应的 SA 尚不存在时就匹配到该策略，路由器从 UDP 端口 500 发出的数据包以及发往路由器 UDP 端口 500 的数据包不进行策略检查。

### Diffie-Hellman 组 {#diffie-hellman-groups}

Diffie-Hellman（DH）密钥交换使双方在没有共享密钥的情况下也能安全地协商出一个密钥。RouterOS 支持以下 Modular Exponential（MODP）组和 ECP 组，也称为 Oakley 组：

| Diffie-Hellman 组 | 名称 | 参考 |
| :-- | :-- | :-- |
| Group 1 | 768-bit MODP group | RFC 2409 |
| Group 2 | 1024-bit MODP group | RFC 2409 |
| Group 5 | 1536-bit MODP group | RFC 3526 |
| Group 14 | 2048-bit MODP group | RFC 3526 |
| Group 15 | 3072-bit MODP group | RFC 3526 |
| Group 16 | 4096-bit MODP group | RFC 3526 |
| Group 17 | 6144-bit MODP group | RFC 3526 |
| Group 18 | 8192-bit MODP group | RFC 3526 |
| Group 19 | 256-bit random ECP group | RFC 5903 |
| Group 20 | 384-bit random ECP group | RFC 5903 |
| Group 21 | 521-bit random ECP group | RFC 5903 |

该配置文件也接受 `x25519`。[IANA 注册表](https://www.iana.org/assignments/ipsec-registry/ipsec-registry.xhtml)提供了有关这些标准的更多信息。

较大的组更安全，但需要更多 CPU：

- **Group 19**（256 位 ECP，`ecp256`）速度快且安全。当双方都支持时使用该组。
- **Group 14**（2048 位 MODP）在安全性与 CPU 占用之间取得了实用的平衡，并且得到广泛支持。
- **Group 5**（1536 位）的安全性略低于 Group 14，占用的 CPU 也更少。
- **Group 2**（1024 位）是常见组中安全性最低的。不要在新的部署中使用它；仅在旧设备需要时才使用。

要为所需的安全级别选择算法，请参阅 [https://www.keylength.com/en/4/](https://www.keylength.com/en/4/)。

### EAP 认证方法 {#eap-authentication-methods}

| Outer Auth | Inner Auth |
| :-- | :-- |
| EAP-GTC |  |
| EAP-MD5 |  |
| EAP-MSCHAPv2 |  |
| EAP-PEAPv0 | EAP-MSCHAPv2 EAP-GPSK EAP-GTC EAP-MD5 EAP-TLS |
| EAP-SIM |  |
| EAP-TLS |  |
| EAP-TTLS | PAP  CHAP  MS-CHAP  MS-CHAPv2  EAP-MSCHAPv2 EAP-GTC EAP-MD5 EAP-TLS |

EAP-TLS 在 Windows 中称为“智能卡或其他证书”。

:::info

- 不支持使用 AES-GCM 对 IKEv2 连接本身（阶段 1）进行加密。
- 用于 IPsec 的证书必须是带有 SubjectKeyIdentifier 扩展的 X.509 版本 3 证书。
- 不支持使用 ed25519 进行认证。
:::

## 认证头（AH） {#authentication-header-ah}

AH 会添加一个报头，其值根据数据包内容计算得出。接收方可以检查数据包是否未被更改，但数据包未加密：AH 提供身份验证但不提供隐私保护。ESP 通常是更好的选择，因为它会加密，并且也可以进行身份验证。

RouterOS 支持以下用于 AH 的身份验证算法：SHA2（256、512）、SHA1 和 MD5。

- 在**传输模式**下，AH 报头放在 IP 报头之后。IP 数据和报头用于计算。传输过程中可能变化的 IP 字段（例如 TTL）在计算时设为零。
- 在**隧道模式**下，原始 IP 数据包被放入新的 IP 数据包中，整个原始数据包都会进行身份验证。

## Encapsulating Security Payload (ESP)

ESP 使用共享密钥加密数据，并且可以像 AH 一样对数据包进行身份验证。ESP 会向数据包添加三个部分：

- **ESP 头部** - 位于加密数据之前。其位置取决于模式。
- **ESP 尾部** - 位于加密数据之后。它包含用于对齐数据的填充。
- **ESP 认证数据** - 完整性校验值（ICV），在使用认证时出现。

在**传输模式**下，ESP 头部放在原始 IP 头部之后，尾部与认证值添加在末尾。仅 IP 载荷被加密和认证；IP 头部不受保护。

![An ESP packet in transport mode: the original IP header, the ESP header, the encrypted payload, the ESP trailer and the authentication data](/img/e820cafb5508d83a.webp)

在**隧道模式**下，原始 IP 数据包被放入一个新的 IP 数据包中，因此载荷和原始 IP 头部均受到保护。

![An ESP packet in tunnel mode: a new IP header, the ESP header, the encrypted original packet, the ESP trailer and the authentication data](/img/53ccf4c24f574ee8.webp)

### 算法 {#algorithms}

Authentication:

- MD5
- SHA1
- SHA2（256 位、512 位；IKE 连接还支持 384 位）

Encryption:

- **AES** - AES-CBC、AES-CTR 和 AES-GCM，支持 128 位、192 位和 256 位密钥。AES-GCM 自身对数据包进行认证：使用 AES-GCM 算法的提议需要 `auth-algorithms=""`。
- **ChaCha20-Poly1305**
- **Blowfish**
- **Twofish**
- **Camellia** - 128 位、192 位和 256 位密钥。
- **DES** - 56 位 DES-CBC。
- **3DES** - 168 位（3 x 56 位）DES。

DES、3DES、Blowfish 和 MD5 是旧算法。仅在设备不支持其他算法时使用它们。

## 硬件加速 {#hardware-acceleration}

硬件加速利用 CPU 内置的加密引擎，加快加密速度。

支持硬件加速的设备列表见 [MikroTik 产品页面](https://mikrotik.com/products?filter&s=c&f=%5B%22ipsec%22%5D)。

<WideTable>

| CPU | DES 和 3DES |  |  |  | AES-CBC |  |  |  | AES-CTR |  |  |  | AES-GCM |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
|  | MD5 | SHA1 | SHA256 | SHA512 | MD5 | SHA1 | SHA256 | SHA512 | MD5 | SHA1 | SHA256 | SHA512 | MD5 | SHA1 | SHA256 | SHA512 |
| 88F7040 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 |
| AL21400 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 |
| AL32400 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 |
| AL52400 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 |
| AL73400 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 |
| IPQ-4018 / IPQ-4019 | 否 | 是 | 是 | 否 | 否 | 是\* | 是\* | 否 | 否 | 是\* | 是\* | 否 | 否 | 否 | 否 | 否 |
| IPQ-5018 | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 否 | 否 | 否 | 否 |
| IPQ-6010 | 否 | 否 | 否 | 否 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 |
| IPQ-8064 | 否 | 是 | 是 | 否 | 否 | 是\* | 是\* | 否 | 否 | 是\* | 是\* | 否 | 否 | 否 | 否 | 否 |
| IPQ-8072 | 否 | 否 | 否 | 否 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 |
| MT7621A | 是\*\*\*\* | 是\*\*\*\* | 是\*\*\*\* | 否 | 是 | 是 | 是 | 否 | 否 | 否 | 否 | 否 | 否 | 否 | 否 | 否 |
| EN7562CT | 是\*\*\*\* | 是\*\*\*\* | 是\*\*\*\* | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 否 | 否 | 否 | 否 |
| P1023NSN5CFB | 否 | 否 | 否 | 否 | 是\*\* | 是\*\* | 是\*\* | 是\*\* | 否 | 否 | 否 | 否 | 否 | 否 | 否 | 否 |
| P202ASSE2KFB | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 是 | 否 | 否 | 否 | 否 | 否 | 否 | 否 | 否 |
| PPC460GT | 否 | 否 | 否 | 否 | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 否 | 否 | 否 | 否 |
| TLR4 (TILE) | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 是 | 是 | 是 | 否 | 否 | 否 | 否 | 否 |
| x86 (AES-NI) | 否 | 否 | 否 | 否 | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* | 是\*\*\* |

</WideTable>

\* 仅支持 128 位和 256 位密钥长度。

\*\* 仅限 2016 年起生产的设备，即序列号以数字 5 和 7 开头的设备

\*\*\* 仅加速 AES-CBC 和 AES-CTR 加密，哈希运算由软件完成

\*\*\*\* 不支持 DES，仅支持 3DES 和/或 AES-CBC

各种加密与哈希算法组合的 IPsec 吞吐量结果发布在 [MikroTik 产品页面](https://mikrotik.com/products) 上。

## 本节内容 {#in-this-section}

<DocCardList />
