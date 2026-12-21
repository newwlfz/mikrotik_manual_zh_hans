---
title: "IPsec"
description: "本节介绍 IPsec 示例与集成。可用于配置 IKEv2、预共享密钥和后量子密钥工作流程，以及第三方 VPN 连接。"
tags:
  - 'ipsec'
  - 'ike'
  - 'diffie-hellman'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/ipsec
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-21T12:19:30.957Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本节介绍 IPsec 示例与集成。可用于配置 IKEv2、预共享密钥和后量子密钥工作流，以及第三方 VPN 连接。

**Internet Protocol Security (IPsec)** 是由互联网工程任务组（IETF）定义的一组协议，用于在 Internet 等未受保护的 IP/IPv6 网络上保障数据包交换的安全。

IPsec 协议套件可分为以下几组：

- **Internet Key Exchange (IKE)** 协议，用于动态生成并分发 AH 和 ESP 所需的加密密钥。
- **Authentication Header (AH)**，见 RFC 4302。
- **Encapsulating Security Payload (ESP)**，见 RFC 4303。

## Internet 密钥交换协议（IKE） {#internet-key-exchange-protocol-ike}

Internet Key Exchange（IKE）是一种协议，为 Internet Security Association and Key Management Protocol（ISAKMP）框架提供经过认证的密钥材料。其他密钥交换方案也可与 ISAKMP 配合使用，但 IKE 是使用最广泛的一种。二者共同提供了主机认证和安全关联（SA）自动管理的手段。

IKE 守护进程在大多数情况下处于空闲状态。它会在以下两种情况下被激活：

由策略规则匹配的流量需要加密或认证，但该策略没有任何 SA。策略会就此通知 IKE 守护进程，随后 IKE 守护进程向远程主机发起连接。IKE 守护进程也可以响应远程连接。无论哪种情况，对等方都会建立连接并执行 2 个阶段：

- **阶段 1**：对等方就后续 IKE 消息中使用的算法达成一致，并相互认证。同时还会生成密钥材料，用于为所有 SA 派生密钥，并保护主机之间后续的 ISAKMP 交换。此阶段应匹配以下设置：
  - 认证方法
  - DH 组
  - 加密算法
  - 交换模式
  - 哈希算法
  - NAT-T
  - DPD 和生存期（可选）

- **Phase 2** - 对等体建立一个或多个 SA，供 IPsec 加密数据使用。由 IKE 守护进程建立的所有 SA 都具有生命周期值（可以是限制 SA 失效前的时间、该 SA 可加密的数据量，或两者兼有）。此阶段应匹配以下设置：
  - IPsec protocol
  - Mode (tunnel or transport)
  - Authentication method
  - PFS (DH) group
  - lifetime

:::warning
存在两种生命周期值：soft 和 hard。当 SA 达到其 soft 生命周期阈值时，IKE 守护进程会收到通知，并发起另一次 Phase 2 交换，用新的 SA 替换该 SA。如果 SA 达到 hard 生命周期，则会被丢弃。

**注意：** 如果在生命周期到期时 DPD 处于禁用状态，Phase 1 不会重新生成密钥，只有 Phase 2 会重新生成密钥。要强制 Phase 1 重新生成密钥，请启用 DPD。

**注意：** 已知 PSK 认证在“aggressive”模式下容易受到离线攻击，但近期的发现表明，在“main”和“ike2”交换模式下也可能实施离线攻击。应避免使用 PSK 认证方式。
:::

IKE 可选地提供完美前向保密（PFS），这是密钥交换的一种特性；对 IKE 而言，这意味着即使长期使用的 Phase 1 密钥被泄露，也无法轻易获取由通过该 Phase 1 建立的 SA 所保护的全部 IPsec 数据。这意味着每个 Phase 2 都会生成额外的密钥材料。

密钥材料的生成在计算上开销很大。例如，即使在一台非常快的计算机上，modp8192 组交换也可能需要数秒。它通常每次 Phase 1 交换只进行一次，而 Phase 1 交换在任意一对主机之间只发生一次，随后会长期保持。PFS 也会将这一高开销操作添加到每次 Phase 2 交换中。

### Diffie-Hellman 组 {#diffie-hellman-groups}

Diffie-Hellman（DH）密钥交换协议允许两个最初没有共享密钥的参与方安全地建立一个共享密钥。支持以下 Modular Exponential（MODP）和 ECP Diffie-Hellman（也称为“Oakley”）组：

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

有关标准的更多信息可查看[此处](https://www.iana.org/assignments/ipsec-registry/ipsec-registry.xhtml)。

较大的 DH 组提供更强的安全性，但需要更多 CPU 资源。以下是几种常见 DH 组及其不同的安全级别和 CPU 开销：

DH Group 14（2048 位）- 在安全性与 CPU 占用之间实现了实用的平衡。它提供 2048 位密钥交换，对大多数现代应用而言被认为是安全的，并得到广泛支持。

DH Group 5（1536 位）- 安全性略低于 DH Group 14，但因密钥更小，CPU 开销更低。在许多场景中仍被认为可接受。

DH Group 2（1024 位）— 应谨慎使用，因为它在常用组中安全性最低。虽然它对 CPU 的要求较低，但随着计算能力提升，它更容易受到攻击。请勿将其用于新部署。

为获得最佳安全性，应使用 **DH Group 19**。它通常被认为既快速又安全。除非需要与旧设备兼容，否则通常应避免使用 DH Group 2。

:::info
要为网络基础设施计算适当的安全级别，请先确定所需的安全位数，并估算解密受保护数据所需的时间。根据这些要求，选择适当的算法。参考资料请见 [https://www.keylength.com/en/4/](https://www.keylength.com/en/4/)。
:::

### IKE 流量 {#ike-traffic}

为避免 IKE 数据包命中某些 SPD 规则、且需要用尚未建立的 SA 加密（该数据包可能正试图建立此 SA）而引发的问题，源 UDP 端口为 500 的本地发起数据包不经过 SPD 处理。同样，要交付给本地的、目的 UDP 端口为 500 的数据包也不经过入站策略检查。

### 配置步骤 {#setup-procedure}

要使 IPsec 通过 IKE-ISAKMP 进行自动密钥协商正常工作，必须配置 policy、peer 和 proposal（可选）条目。

:::danger
IPsec 对时间变化非常敏感。如果 IPsec 隧道两端的时间同步不一致（例如，不同的 NTP 服务器未使用相同的时间戳更新时间），隧道将中断，并且必须重新建立。
:::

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

在 Windows 上，**EAP-TLS** 称为“Smart Card or other certificates”。

:::info
IKEv2 认证不支持 AES-GCM 加密。

**重要：** 如果将 IPsec 与 X.509 证书配合使用，证书必须包含 “SubjectKeyIdentifier” 扩展，该扩展仅在版本 3 中受支持。

**重要：** 不支持使用 ed25519 认证。
:::

## 认证头（AH） {#authentication-header-ah}

AH 是一种协议，它通过添加根据数据报中的值计算出的报头，为数据报的全部或部分内容提供认证。计算时使用数据报的哪些部分，以及报头的位置，取决于使用的是隧道模式还是传输模式。

AH 报头的存在可以验证消息的完整性，但不会对消息进行加密。因此，AH 提供认证，但不提供保密性。另一种协议（ESP）被认为更优；它提供数据保密性，并且也有自己的认证方法。

RouterOS 支持以下用于 AH 的认证算法：

- SHA2 (256, 512)
- SHA1
- MD5

### 传输模式 {#transport-mode}

在传输模式下，AH 头插入到 IP 头之后。使用 IP 数据和 IP 头计算认证值。传输过程中可能发生变化的 IP 字段（如 TTL 和跳数）在认证前会被置为零值。

### 隧道模式 {#tunnel-mode}

在隧道模式下，原始 IP 数据包会被封装到一个新的 IP 数据包中。所有原始 IP 数据包都会经过认证。

## Encapsulating Security Payload (ESP)

封装安全载荷（ESP）使用共享密钥加密来提供数据隐私。ESP 还支持自身的认证方案，与 AH 中所用的方案类似。

ESP 的字段打包方式与 AH 截然不同。它并非只有一个报头，而是将字段划分为三个组成部分：

- **ESP Header**：位于加密数据之前，其位置取决于 ESP 是用于传输模式还是隧道模式。
- **ESP Trailer**：该部分位于加密数据之后。它包含用于对齐加密数据的填充。
- **ESP Authentication Data**：该字段包含完整性校验值（ICV）；当使用 ESP 的可选认证功能时，该值按与 AH 协议类似的方式计算得出。

### 传输模式 {#transport-mode-1}

在传输模式下，ESP 头插入到原始 IP 头之后。ESP 尾部和认证值添加到数据包末尾。在此模式下，仅对 IP 载荷进行加密和认证；IP 头不受保护。

![](/img/e820cafb5508d83a.webp)

### 隧道模式 {#tunnel-mode-1}

在隧道模式下，原始 IP 数据包被封装在新的 IP 数据包中，从而保护 IP 载荷和 IP 头。

![](/img/53ccf4c24f574ee8.webp)

### Encryption algorithms

RouterOS ESP 支持各种加密和认证算法。

#### Authentication

- **MD5**
- **SHA1**
- **SHA2 (256-bit, 512-bit)**

#### Encryption

- **AES** - 128 位、192 位和 256 位密钥的 AES-CBC、AES-CTR 和 AES-GCM 算法。
- **Blowfish** - 自 v4.5 起新增。
- **Twofish** - 自 v4.5 起新增。
- **Camellia** - 自 v4.5 起新增的 128 位、192 位和 256 位密钥 Camellia 加密算法。
- **DES** - 56 位 DES-CBC 加密算法。
- **3DES** - 168 位（3 x 56 位）DES 加密算法。

### 硬件加速 {#hardware-acceleration}

硬件加速利用 CPU 内置的加密引擎，加快加密速度。

支持硬件加速的设备列表见[此处](https://mikrotik.com/products?filter&s=c&f=%5B%22ipsec%22%5D)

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

### 带 NAT 的 RoadWarrior 客户端 {#roadwarrior-client-with-nat}

考虑如下图所示的设置。RouterOS 作为 RoadWarrior 客户端连接到办公网络，从而允许访问其内部资源。

![](/img/dc6b627dbef3d1f7.webp)

建立隧道，接收本地 mode-config IP 地址，并生成一组动态策略。

```ros
[admin@mikrotik] > ip ipsec policy print 
Flags: T - template, X - disabled, D - dynamic, I - invalid, A - active, * - default 
0 T * group=default src-address=::/0 dst-address=::/0 protocol=all proposal=default template=yes 

1 DA src-address=192.168.77.254/32 src-port=any dst-address=10.5.8.0/24 dst-port=any protocol=all 
action=encrypt level=unique ipsec-protocols=esp tunnel=yes sa-src-address=10.155.107.8 
sa-dst-address=10.155.107.9 proposal=default ph2-count=1 

2 DA src-address=192.168.77.254/32 src-port=any dst-address=192.168.55.0/24 dst-port=any protocol=all 
action=encrypt level=unique ipsec-protocols=esp tunnel=yes sa-src-address=10.155.107.8 
sa-dst-address=10.155.107.9 proposal=default ph2-count=1 
```

只有源地址为 192.168.77.254/32 的数据包才匹配 IPsec 策略。要使本地网络能够访问远程子网，必须将本地主机的源地址改为动态分配的 mode config IP 地址。源 NAT 规则可以动态生成。新建一个地址列表，包含该 NAT 规则应适用的所有本地网络。在本例中为 192.168.88.0/24。

```ros
/ip/firewall/address-list/add address=192.168.88.0/24 list=local-RW
```

在 mode-config 发起方配置下指定地址列表，将动态生成源 NAT 规则。

```ros
/ip/ipsec/mode-config/set [ find name="request-only" ] src-address-list=local-RW
```

IPsec 隧道建立后，每个网络都会出现动态创建的源 NAT 规则。192.168.88.0/24 中的每台主机现在都可以访问 Office 的内部资源。

```ros
[admin@mikrotik] > ip firewall nat print 
Flags: X - disabled, I - invalid, D - dynamic 
0 D ;;; ipsec mode-config
chain=srcnat action=src-nat to-addresses=192.168.77.254 dst-address=192.168.55.0/24 src-address-list=local-RW

1 D ;;; ipsec mode-config
chain=srcnat action=src-nat to-addresses=192.168.77.254 dst-address=10.5.8.0/24 src-address-list=local-RW
```

### 仅允许 IPsec 封装的流量 {#allow-only-ipsec-encapsulated-traffic}

在某些场景中，出于安全考虑，当入站/出站数据包未加密时，需要丢弃来自/发往特定网络的访问。例如，在 L2TP/IPsec 部署中，需要丢弃未加密的 L2TP 连接尝试。

可通过以下几种方式实现：

- 在防火墙中使用 IPsec 策略匹配器。
- 使用通用 IPsec 策略，将 action 设置为 **drop** 并设置较低优先级（可用于动态策略生成的 Road Warrior 部署）。
- 在 mangle 中设置 DSCP 或优先级，并在解封装后于防火墙中匹配相同的值。

#### IPsec 策略匹配器 {#ipsec-policy-matcher}

设置 IPsec policy matcher，使其接受与任一 IPsec policy 匹配的所有数据包，并丢弃其余数据包：

```ros
add chain=input comment="ipsec policy matcher" in-interface=WAN ipsec-policy=in,ipsec
add action=drop chain=input comment="drop all" in-interface=WAN log=yes
```

IPsec policy 匹配器接受两个参数 **direction、policy**。本示例使用 incoming 方向和 IPsec policy。IPsec policy 选项允许您在解封装后检查数据包，例如仅允许来自特定源地址的 GRE 封装数据包，并丢弃其余数据包：

```ros
add chain=input comment="ipsec policy matcher" in-interface=WAN ipsec-policy=in,ipsec protocol=gre src-address=192.168.33.1
add action=drop chain=input comment="drop all" in-interface=WAN log=yes
```

对于 L2TP，规则集如下：

```ros
add chain=input comment="ipsec policy matcher" in-interface=WAN ipsec-policy=in,ipsec protocol=udp dst-port=1701
add action=drop chain=input protocol=udp dst-port=1701 comment="drop l2tp" in-interface=WAN log=yes
```

#### 使用通用 IPsec policy {#using-generic-ipsec-policy}

此方法通过添加一条动作为 drop 的默认策略来生效。本示例假设 L2TP/IPsec 服务器位于公网地址 1.1.1.1，并丢弃所有未加密的 L2TP：

```ros
/ip/ipsec/policy
add src-address=1.1.1.1 dst-address=0.0.0.0/0 sa-src-address=1.1.1.1 protocol=udp src-port=1701 tunnel=yes action=discard
```

路由器会丢弃所有未加密的 L2TP 入站流量，但在 L2TP/IPsec 连接成功后，会创建一条动态策略，其优先级高于默认静态规则，匹配该动态规则的数据包可被转发。

:::warning
策略顺序很重要！为此，请确保静态 drop 策略位于动态策略下方。如有必要，将其移到策略模板下方。
:::

```ros
[admin@rack2_10g1] /ip/ipsec/policy> print
Flags: T - template, X - disabled, D - dynamic, I - inactive, * - default
0 T * group=default src-address=::/0 dst-address=::/0 protocol=all
proposal=default template=yes

1 D src-address=1.1.1.1/32 src-port=1701 dst-address=10.5.130.71/32
dst-port=any protocol=udp action=encrypt level=require
ipsec-protocols=esp tunnel=no sa-src-address=1.1.1.1
sa-dst-address=10.5.130.71

2 src-address=1.1.1.1/32 src-port=1701 dst-address=0.0.0.0/0
dst-port=any protocol=udp action=discard level=unique
ipsec-protocols=esp tunnel=yes sa-src-address=1.1.1.1
sa-dst-address=0.0.0.0 proposal=default manual-sa=none
```

### 在 Peer 配置中手动指定 local-address 参数 {#manually-specifying-local-address-parameter-under-peer-configuration}

#### 使用不同的路由表 {#using-different-routing-table}

IPsec 与 RouterOS 中的其他服务一样，无论 Peer 配置使用哪个 local-address 参数，都使用主路由表。必须为 IKE 和 IPSec 流量都应用路由标记。

考虑以下示例。存在两条默认路由：一条位于主路由表，另一条位于路由表“backup”。IPsec 站点到站点隧道必须使用备用链路。

```ros
[admin@pair_r1] > /ip/route/print detail 
Flags: X - disabled, A - active, D - dynamic, C - connect, S - static, r - rip, b - bgp, o - ospf, m - mme, B - blackhole, U - unreachable, P - prohibit 
0 A S dst-address=0.0.0.0/0 gateway=10.155.107.1 gateway-status=10.155.107.1 reachable via ether1 distance=1 scope=30 target-scope=10 routing-mark=backup 

1 A S dst-address=0.0.0.0/0 gateway=172.22.2.115 gateway-status=172.22.2.115 reachable via ether2 distance=1 scope=30 target-scope=10 

2 ADC dst-address=10.155.107.0/25 pref-src=10.155.107.8 gateway=ether1 gateway-status=ether1 reachable distance=0 scope=10 

3 ADC dst-address=172.22.2.0/24 pref-src=172.22.2.114 gateway=ether2 gateway-status=ether2 reachable distance=0 scope=10 

4 ADC dst-address=192.168.1.0/24 pref-src=192.168.1.1 gateway=bridge-local gateway-status=ether2 reachable distance=0 scope=10 

[admin@pair_r1] > /ip/firewall/nat/print 
Flags: X - disabled, I - invalid, D - dynamic 
0 chain=srcnat action=masquerade out-interface=ether1 log=no log-prefix="" 

1 chain=srcnat action=masquerade out-interface=ether2 log=no log-prefix="" 
```

IPsec peer 与 policy 配置，以及用于 IPsec 隧道流量的 NAT bypass 规则，均使用备份链路的源地址创建。

```ros
/ip/ipsec/peer
add address=10.155.130.136/32 local-address=10.155.107.8 secret=test
/ip/ipsec/policy
add sa-src-address=10.155.107.8 src-address=192.168.1.0/24 dst-address=172.16.0.0/24 sa-dst-address=10.155.130.136 tunnel=yes
/ip/firewall/nat
add action=accept chain=srcnat src-address=192.168.1.0/24 dst-address=172.16.0.0/24 place-before=0
```

日志中出现“phase1 negotiation failed due to time up”错误。这是因为 IPsec 使用主路由表并携带错误的源地址尝试访问远程对端。必须使用 Mangle 标记 UDP/500、UDP/4500 和 ipsec-esp 数据包：

```ros
/ip/firewall/mangle
add action=mark-connection chain=output connection-mark=no-mark dst-address=10.155.130.136 dst-port=500,4500 new-connection-mark=ipsec passthrough=yes protocol=udp
add action=mark-connection chain=output connection-mark=no-mark dst-address=10.155.130.136 new-connection-mark=ipsec passthrough=yes protocol=ipsec-esp
add action=mark-routing chain=output connection-mark=ipsec new-routing-mark=backup passthrough=no
```

#### 多个 IP 地址共用同一路由表 {#using-the-same-routing-table-with-multiple-ip-addresses}

公网接口上存在同一子网的多个 IP 地址。masquerade 规则配置在 out-interface 上。必须显式使用其中一个 IP 地址。

```ros
[admin@pair_r1] > /ip/address/print 
Flags: X - disabled, I - invalid, D - dynamic 
# ADDRESS NETWORK INTERFACE
0 192.168.1.1/24 192.168.1.0 bridge-local
1 172.22.2.1/24 172.22.2.0 ether1
2 172.22.2.2/24 172.22.2.0 ether1
3 172.22.2.3/24 172.22.2.0 ether1

[admin@pair_r1] > /ip/route/print 
Flags: X - disabled, A - active, D - dynamic, C - connect, S - static, r - rip, b - bgp, o - ospf, m - mme, B - blackhole, U - unreachable, P - prohibit 
# DST-ADDRESS PREF-SRC GATEWAY DISTANCE
1 A S 0.0.0.0/0 172.22.2.115 1
3 ADC 172.22.2.0/24 172.22.2.1 ether1 0
4 ADC 192.168.1.0/24 192.168.1.1 bridge-local 0

[admin@pair_r1] /ip/firewall/nat> print 
Flags: X - disabled, I - invalid, D - dynamic 
0 chain=srcnat action=masquerade out-interface=ether1 log=no log-prefix="" 
```

IPsec 对等体和策略配置使用其中一个公网 IP 地址创建。

```ros
/ip/ipsec/peer
add address=10.155.130.136/32 local-address=172.22.2.3 secret=test
/ip/ipsec/policy
add sa-src-address=172.22.2.3 src-address=192.168.1.0/24 dst-address=172.16.0.0/24 sa-dst-address=10.155.130.136 tunnel=yes
/ip/firewall/nat
add action=accept chain=srcnat src-address=192.168.1.0/24 dst-address=172.16.0.0/24 place-before=0
```

phase 1 连接使用的源地址与指定地址不同，并且日志中会出现“phase1 negotiation failed due to time up”错误。这是因为 masquerade 会更改该连接的源地址，使其与直连路由的 pref-src 地址匹配。请将来自公网 IP 地址的连接排除在 masquerade 之外。

```ros
/ip/firewall/nat
add action=accept chain=srcnat protocol=udp src-port=500,4500 place-before=0
```

## 应用示例 {#application-examples}

### 站点到站点 IPsec（IKEv1）隧道 {#site-to-site-ipsec-ikev1-tunnel}

以下图所示的设置为例。两台远程办公室路由器连接到互联网，办公室工作站位于 NAT 之后。每个办公室都有自己的本地子网：Office1 为 10.1.202.0/24，Office2 为 10.1.101.0/24。两个远程办公室都需要通过安全隧道连接到路由器后方的本地网络。

![](/img/e82d4ebd9d1188e7.webp)

#### **站点 1 配置** {#site-1-configuration}

首先，使用符合自身需求的更强或更弱的加密参数，创建新的 Phase 1 profile 和 Phase 2 proposal 条目。应为每个菜单分别创建条目，使其对每个 peer 都是唯一的，以便日后需要调整任何设置。这些参数在各站点之间必须一致，否则连接无法建立。

```ros
/ip/ipsec/profile
add dh-group=modp2048 enc-algorithm=aes-128 name=ike1-site2
/ip/ipsec/proposal
add enc-algorithms=aes-128-cbc name=ike1-site2 pfs-group=modp2048
```

接下来配置 peer。指定远程路由器的地址。该地址应能通过 UDP/500 和 UDP/4500 端口访问，因此请确保针对路由器防火墙采取相应措施。同时指定该 peer 的名称以及新建的 profile。

```ros
/ip/ipsec/peer
add address=192.168.80.1/32 name=ike1-site2 profile=ike1-site2
```

下一步是创建 identity。对于基本的使用预共享密钥保护的隧道，只需设置一个 **足够强** 的 secret，并指定该 identity 所适用的 peer。

```ros
/ip/ipsec/identity
add peer=ike1-site2 secret=thisisnotasecurepsk
```

:::danger
如果安全很重要，请考虑使用 IKEv2 和不同的 auth-method。
:::

最后，创建策略，用于控制哪些网络/主机之间的流量应被加密。

```ros
/ip/ipsec/policy
add src-address=10.1.202.0/24 src-port=any dst-address=10.1.101.0/24 dst-port=any tunnel=yes action=encrypt proposal=ike1-site2 peer=ike1-site2
```

#### **站点 2 配置** {#site-2-configuration}

办公室 2 的配置与办公室 1 几乎相同，只需正确配置 IP 地址。首先创建新的 Phase 1 配置文件和 Phase 2 提议条目：

```ros
/ip/ipsec/profile
add dh-group=modp2048 enc-algorithm=aes-128 name=ike1-site1
/ip/ipsec/proposal
add enc-algorithms=aes-128-cbc name=ike1-site1 pfs-group=modp2048
```

接下来是 peer 和 identity：

```ros
/ip/ipsec/peer
add address=192.168.90.1/32 name=ike1-site1 profile=ike1-site1
/ip/ipsec/identity
add peer=ike1-site1 secret=thisisnotasecurepsk
```

完成后，创建 policy：

```ros
/ip/ipsec/policy
add src-address=10.1.101.0/24 src-port=any dst-address=10.1.202.0/24 dst-port=any tunnel=yes action=encrypt proposal=ike1-site1 peer=ike1-site1
```

此时，隧道应已建立，并且两台路由器上都应已创建两个 IPsec 安全关联：

```ros
/ip/ipsec
active-peers print
installed-sa print
```

#### **NAT 和 Fasttrack 绕过** {#nat-and-fasttrack-bypass}

此时，如果尝试通过 IPsec 隧道发送流量，将无法正常工作；数据包会丢失。这是因为两台路由器都配置了 NAT 规则（masquerade），会在数据包被加密前修改源地址。由于源地址与策略配置中指定的地址不匹配，路由器无法加密该数据包。详情请参阅 IPsec 数据包流示例。

要解决此问题，需要设置一条 IP/Firewall/NAT 旁路规则。

办公室 1 路由器：

```ros
/ip/firewall/nat
add chain=srcnat action=accept place-before=0 src-address=10.1.202.0/24 dst-address=10.1.101.0/24
```

办公室 2 路由器：

```ros
/ip/firewall/nat
add chain=srcnat action=accept place-before=0 src-address=10.1.101.0/24 dst-address=10.1.202.0/24
```

:::warning
如果之前在尚未添加 NAT 旁路规则时就尝试建立 IP 连接，则必须从连接表中清除现有连接，或重启两台路由器。
:::

确保将旁路规则置于所有其他 NAT 规则的最上方。

另一个问题是，如果启用了 IP/Fasttrack，数据包会绕过 IPsec 策略。因此，需要在 FastTrack 之前添加一条 accept 规则。

```ros
/ip/firewall/filter
add chain=forward action=accept place-before=1
src-address=10.1.101.0/24 dst-address=10.1.202.0/24 connection-state=established,related
add chain=forward action=accept place-before=1
src-address=10.1.202.0/24 dst-address=10.1.101.0/24 connection-state=established,related
```

不过，如果隧道数量较多，且每条隧道上的流量都很大，这可能会显著增加路由器 CPU 的负载。

解决方案是使用 IP/Firewall/Raw 绕过连接跟踪，从而无需上述过滤规则，并将 CPU 负载降低约 30%。

```ros
/ip/firewall/raw
add action=notrack chain=prerouting src-address=10.1.101.0/24 dst-address=10.1.202.0/24
add action=notrack chain=prerouting src-address=10.1.202.0/24 dst-address=10.1.101.0/24
```

### 使用 DNS 的 IPsec（IKEv2）站点到站点 GRE 隧道 {#site-to-site-gre-tunnel-over-ipsec-ikev2-using-dns}

本示例说明当一侧或两侧站点没有静态 IP 地址时，如何在两台 RouterOS 设备之间建立安全且加密的 GRE 隧道。要进行此配置，必须先为其中一台充当响应方（服务器）的设备分配 DNS 名称。为简化说明，本示例使用 RouterOS 内置的 DDNS 服务 IP/Cloud。

![](/img/a4224852afe39ede.webp)

#### 站点 1（服务器）配置 {#site-1-server-configuration}

本端用于侦听传入连接并充当响应方。使用 mode config 为第二个站点提供 IP 地址。首先，创建一个 loopback（空白）网桥，并为其分配一个 IP 地址，该地址稍后将用于建立 GRE 隧道。

```ros
/interface/bridge 
add name=loopback
/ip/address
add address=192.168.99.1 interface=loopback
```

继续配置 IPsec，首先创建新的 Phase 1 配置文件和 Phase 2 提议条目，使用适合需求的较强或较弱加密参数。此配置示例会侦听所有传入的 IKEv2 请求，这意味着该配置文件配置与其他所有配置（例如 RoadWarrior）共享。

```ros
/ip/ipsec/profile
add dh-group=ecp256,modp2048,modp1024 enc-algorithm=aes-256,aes-192,aes-128 name=ike2
/ip/ipsec/proposal
add auth-algorithms=null enc-algorithms=aes-128-gcm name=ike2-gre pfs-group=none
```

接下来，创建一个新的 mode config 条目，设置 `responder=yes`。这既为对方站点提供 IP 配置，也提供用于策略生成的主机（loopback 地址）。

```ros
/ip/ipsec/mode-config
add address=192.168.99.2 address-prefix-length=32 name=ike2-gre split-include=192.168.99.1/32 system-dns=no
```

应创建一个新的策略组，将此配置与任何现有或将来的 IPsec 配置区分开。

```ros
/ip/ipsec/policy/group
add name=ike2-gre
```

现在，设置一个新的策略模板，使其匹配远程对端的新动态地址和环回地址。

```ros
/ip/ipsec/policy
add dst-address=192.168.99.2/32 group=ike2-gre proposal=ike2-gre src-address=192.168.99.1/32 template=yes
```

下一步是创建对端配置，监听所有 IKEv2 请求。如果已有此类条目，可跳过此步骤。

```ros
/ip/ipsec/peer
add exchange-mode=ike2 name=ike2 passive=yes profile=ike2
```

最后，设置一个身份，通过使用特定密钥的 pre-shared-key 认证来匹配远程对端。

```ros
/ip/ipsec/identity
add generate-policy=port-strict mode-config=ike2-gre peer=ike2 policy-template-group=ike2-gre secret=test
```

服务器端现已配置完成，并正在监听所有 IKEv2 请求。确保防火墙未阻止 UDP/4500 端口。

最后一步是创建 GRE 接口本身。也可以在之后从客户端建立 IPsec 连接时再进行此操作。

```ros
/interface/gre
add local-address=192.168.99.1 name=gre-tunnel1 remote-address=192.168.99.2
```

配置 IP 地址以及经由 GRE 接口到远程网络的路由。

```ros
/ip/address
add address=172.16.1.1/30 interface=gre-tunnel1
/ip/route
add dst-address=10.1.202.0/24 gateway=172.16.1.2
```

#### Site 2（客户端）配置 {#site-2-client-configuration}

与服务器配置类似，首先创建新的 Phase 1 配置文件和 Phase 2 提议配置。由于此站点是发起方，你可以使用更具体的配置文件配置来控制具体使用哪些加密参数，只需确保它们与服务器端配置的参数有重叠。

```ros
/ip/ipsec/profile
add dh-group=ecp256 enc-algorithm=aes-256 name=ike2-gre
/ip/ipsec/proposal
add auth-algorithms=null enc-algorithms=aes-128-gcm name=ike2-gre pfs-group=none
```

接下来，创建新的 mode config 条目并设置 responder=no。这可确保对端向服务器请求 IP 和 split-network 配置。

```ros
/ip/ipsec/mode-config
add name=ike2-gre responder=no
```

还应创建新的策略组，以将此配置与任何现有或将来的 IPsec 配置分开。

```ros
/ip/ipsec/policy/group
add name=ike2-gre
```

同样在客户端侧创建一个新的策略模板。

```ros
/ip/ipsec/policy
add dst-address=192.168.99.1/32 group=ike2-gre proposal=ike2-gre src-address=192.168.99.2/32 template=yes
```

接下来配置对等体。在 address 参数中指定服务器的 DNS 名称。也可以使用 IP 地址。

```ros
/ip/ipsec/peer
add address=n.mynetname.net exchange-mode=ike2 name=p1.ez profile=ike2-gre
```

最后，为新建的对等体创建身份。

```ros
/ip/ipsec/identity
add generate-policy=port-strict mode-config=ike2-gre peer=p1.ez policy-template-group=ike2-gre secret=test
```

如果一切配置正确，将出现一个新的动态策略。

```ros
/ip/ipsec/policy/print 
Flags: T - template, X - disabled, D - dynamic, I - invalid, A - active, * - default 
0 T * group=default src-address=::/0 dst-address=::/0 protocol=all proposal=default template=yes

1 T group=ike2-gre src-address=192.168.99.2/32 dst-address=192.168.99.1/32 protocol=all proposal=ike2-gre template=yes

2 DA src-address=192.168.99.2/32 src-port=any dst-address=192.168.99.1/32 dst-port=any protocol=all action=encrypt level=unique ipsec-protocols=esp 
tunnel=yes sa-src-address=192.168.90.1 sa-dst-address=(current IP of n.mynetname.net) proposal=ike2-gre ph2-count=1 
```

现在两个站点之间已建立安全隧道，对 192.168.99.2 \<=> 192.168.99.1 地址之间的所有流量进行加密。使用这些地址创建 GRE 隧道。

```ros
/interface/gre
add local-address=192.168.99.2 name=gre-tunnel1 remote-address=192.168.99.1
```

通过 GRE 接口配置 IP 地址和到远程网络的路由。

```ros
/ip/address
add address=172.16.1.2/30 interface=gre-tunnel1
/ip/route
add dst-address=10.1.101.0/24 gateway=172.16.1.1
```

### 使用 IKEv2 和 RSA 认证配置 Road Warrior {#road-warrior-setup-using-ikev2-with-rsa-authentication}

本示例说明如何在连接到互联网的设备（Road Warrior 客户端）与运行 RouterOS 并充当服务器的设备之间建立安全的 IPsec 连接。

![](/img/15261a1aca9285d4.webp)

#### RouterOS 服务器配置 {#routeros-server-configuration}

配置 IPsec 之前，必须先设置证书。可以使用独立的证书颁发机构来管理证书；不过在本示例中，自签名证书是在 RouterOS 的 System/Certificates 菜单中生成的。要将各种设备连接到服务器，必须满足以下证书要求：

- 通用名称必须包含服务器的 IP 或 DNS 名称。
- SAN（subject alternative name）必须包含服务器的 IP 或 DNS 名称。
- 需要 EKU（extended key usage）tls-server 和 tls-client。

根据上述要求，生成 CA 证书和服务器证书：

```ros
/certificate
add common-name=ca name=ca
sign ca ca-crl-host=2.2.2.2
add common-name=2.2.2.2 subject-alt-name=IP:2.2.2.2 key-usage=tls-server name=server1
sign server1 ca=ca
```

在路由器上创建有效证书后，添加新的 Phase 1 profile 和 Phase 2 proposal 条目，并设置 pfs-group=none：

```ros
/ip/ipsec/profile
add name=ike2
/ip/ipsec/proposal
add name=ike2 pfs-group=none
```

Mode config 用于从 IP/Pools 分配地址：

```ros
/ip/pool
add name=ike2-pool ranges=192.168.77.2-192.168.77.254
/ip/ipsec/mode-config
add address-pool=ike2-pool address-prefix-length=32 name=ike2-conf
```

由于必须调整策略模板以仅允许特定的网络策略，因此应创建单独的策略组和模板。

```ros
/ip/ipsec/policy/group
add name=ike2-policies
/ip/ipsec/policy
add dst-address=192.168.77.0/24 group=ike2-policies proposal=ike2 src-address=0.0.0.0/0 template=yes
```

创建新的 IPsec 对等体条目，监听所有传入的 IKEv2 请求。

```ros
/ip/ipsec/peer
add exchange-mode=ike2 name=ike2 passive=yes profile=ike2
```

##### Identity 配置 {#identity-configuration}

identity 菜单可用于匹配特定的远程对端，并为每个对端分配不同的配置。首先，创建一个默认 identity，使其接受所有对端，但使用对端的证书验证其身份。

```ros
/ip/ipsec/identity
add auth-method=digital-signature certificate=server1 generate-policy=port-strict mode-config=ike2-conf peer=ike2 policy-template-group=ike2-policies
```

:::warning
如果对端的 ID（ID\_i）与其发送的证书不匹配，identity 查找将失败。请参阅 identities 部分中的 remote-id。
:::

例如，要为使用证书“rw-client1”向服务器认证的用户“A”分配不同的 mode config，请先确保已创建好适用于该用户的新的 mode config。

```ros
/ip/ipsec/mode-config
add address=192.168.66.2 address-prefix-length=32 name=usr_A split-include=192.168.55.0/24 system-dns=no
```

使用 match-by=certificate 为用户“A”应用此配置，并通过 remote-certificate 指定证书。

```ros
/ip/ipsec/identity
add auth-method=digital-signature certificate=server1 generate-policy=port-strict match-by=certificate mode-config=usr_A peer=ike2 policy-template-group=ike2-policies remote-certificate=rw-client1
```

##### （可选）拆分隧道配置 {#optional-split-tunnel-configuration}

拆分隧道是一种方法，允许远程接入客户端仅访问特定的受保护网络，同时根据其内部路由表发送其余流量（而不是通过隧道发送所有流量）。要配置拆分隧道，请更改 mode config 参数。

例如，仅允许远程接入客户端访问 10.5.8.0/24 网络。

```ros
/ip/ipsec/mode-conf
set [find name="rw-conf"] split-include=10.5.8.0/24
```

还可以发送指定的 DNS 服务器供客户端使用。默认使用 system-dns=yes，这会发送路由器自身在 IP/DNS 中配置的 DNS 服务器。使用 static-dns 参数强制客户端使用其他 DNS 服务器。

```ros
/ip/ipsec/mode-conf
set [find name="rw-conf"] system-dns=no static-dns=10.5.8.1
```

尽管可以调整 IPsec 策略模板，仅允许远程接入客户端生成指向由 split-include 参数配置的网络的策略，但这会导致与不同厂商实现的兼容性问题（参见已知限制）。与其调整策略模板，不如在 IP/Firewall/Filter 中允许访问受保护网络，并丢弃其他所有流量。

```ros
/ip/firewall/filter
add action=drop chain=forward src-address=192.168.77.0/24 dst-address=!10.5.8.0/24
```

:::warning
拆分网络并非安全措施。客户端（发起方）仍可请求不同的 Phase 2 流量选择器。
:::

##### 生成客户端证书 {#generating-client-certificates}

为客户端生成新证书，并使用之前创建的 CA 对其进行签名。

```ros
/certificate
add common-name=rw-client1 name=rw-client1 key-usage=tls-client
sign rw-client1 ca=ca
```

**PKCS12 格式**受大多数客户端实现支持，因此导出证书时，请确保指定 PKCS12。

```ros
/certificate
export-certificate rw-client1 export-passphrase=1234567890 type=pkcs12
```

名为 *cert\_export\_rw-client1.p12* 的文件现位于路由器的 System/File 菜单中。该文件应安全地传输到客户端设备。

PKCS12 包中还包含 CA 证书，但部分厂商不会安装该 CA，因此需要以 PEM 格式单独导出自签名 CA 证书。

```ros
/certificate
export-certificate ca type=pem
```

名为 *cert\_export\_ca.crt* 的文件现位于路由器的 System/File 菜单中。该文件同样应安全地传输到客户端设备。

**PEM** 是另一种证书格式，供不支持 PKCS12 的客户端软件使用。其原理基本相同。

```ros
/certificate
export-certificate ca
export-certificate rw-client1 export-passphrase=1234567890
```

现在路由器 Files 部分中有三个文件：*cert\_export\_ca.crt*、*cert\_export\_rw-client1.crt* 和 *cert\_export\_rw-client1.key*，应将这些文件安全地传输到客户端设备。

##### 已知限制 {#known-limitations}

以下列出常见客户端软件 IKEv2 实现中的已知限制。

- Windows 始终忽略通过 split-include 下发的网络，并以目标地址 0.0.0.0/0 请求策略（TSr）。生成 IPsec-SA 时，Windows 会请求 DHCP 选项 249，RouterOS 则自动以已配置的 split-include 网络作为响应。

- Apple macOS 和 iOS 均只接受第一个 split-include 网络。

- Apple macOS 和 iOS 仅在使 0.0.0.0/0 split-include 时，才会使用来自 system-dns 和 static-dns 参数的 DNS 服务器。

- 尽管某些实现可在 phase 2 使用不同的 PFS 组，但请在 proposals 下使用 pfs-group=none，以避免任何兼容性问题。

#### RouterOS 客户端配置 {#routeros-client-configuration}

在 RouterOS 中导入 PKCS12 格式的证书。

```ros
/certificate/import file-name=cert_export_RouterOS_client.p12 passphrase=1234567890
```

自签名 CA 证书和客户端证书现已显示在 Certificate 菜单中。找到客户端证书的名称。

```ros
/certificate/print
```

**cert\_export\_RouterOS\_client.p12\_0** 即为客户端证书。

应创建单独的 Phase 1 profile 和 Phase 2 proposal 配置，以免干扰现有的 IPsec 配置。

```ros
/ip/ipsec/profile
add name=ike2-rw
/ip/ipsec/proposal
add name=ike2-rw pfs-group=none
```

虽然可以使用默认的 policy template 生成策略，但请创建新的 policy group 和 template，以将此配置与其他任何 IPsec 配置隔离。

```ros
/ip/ipsec/policy/group
add name=ike2-rw
/ip/ipsec/policy
add group=ike2-rw proposal=ike2-rw template=yes
```

创建一个新的 mode config 条目，并设置 `responder=no`，以便从服务器请求配置参数。

```ros
/ip/ipsec/mode-config
add name=ike2-rw responder=no
```

最后，创建 peer 和 identity 配置。

```ros
/ip/ipsec/peer
add address=2.2.2.2/32 exchange-mode=ike2 name=ike2-rw-client
/ip/ipsec/identity
add auth-method=digital-signature certificate=cert_export_RouterOS_client.p12_0 generate-policy=port-strict mode-config=ike2-rw peer=ike2-rw-client policy-template-group=ike2-rw
```

验证连接是否已成功建立。

```ros
/ip/ipsec
active-peers print
installed-sa print
```

##### Enabling dynamic source NAT rule generation

生成的动态策略表明，只有源地址特定（通过 mode config 获取）的流量才会通过隧道发送。在大多数情况下，路由器需要将特定设备或网络通过隧道路由。此时，可使用源 NAT 将数据包的源地址改为与 mode config 地址一致。由于 mode config 地址是动态的，因此无法创建静态源 NAT 规则。在 RouterOS 中，可以为 mode config 客户端生成动态源 NAT 规则。

![](/img/f2c4abd8b00ecd03.webp)

例如，本地网络 192.168.88.0/24 位于路由器后方，并且来自该网络的所有流量都应通过隧道发送。首先，新建一个包含该本地网络的 IP/Firewall/Address list。

```ros
/ip/firewall/address-list
add address=192.168.88.0/24 list=local
```

完成后，将新建的 IP/Firewall/Address list 分配给 mode config 配置。

```ros
/ip/ipsec/mode-config
set [ find name=ike2-rw ] src-address-list=local
```

验证隧道建立时会动态生成正确的源 NAT 规则。

```ros
[admin@MikroTik] > /ip/firewall/nat/print 
Flags: X - disabled, I - invalid, D - dynamic 
0 D ;;; ipsec mode-config
chain=srcnat action=src-nat to-addresses=192.168.77.254 src-address-list=local dst-address-list=!local
```

:::danger
确保动态模式配置地址不属于本地网络。
:::

#### Windows 客户端配置 {#windows-client-configuration}

在 Windows 计算机上打开 PKCS12 格式的证书文件。按照说明安装证书。选择 Local Machine 存储位置。![](/img/7f0720a59f02c365.webp) 现在可以转到 Network and Internet settings -> VPN 并添加新配置。填写 Connection name、Server name, or address 参数。在 VPN type 下选择 IKEv2。完成后，选择“Use machine certificates”。可在 Network and Sharing Center 中单击 VPN 连接的 Properties 菜单完成此操作。该设置位于 Security 选项卡下。

![](/img/d60e9d2292526217.webp)

Windows 10 与以下 Phase 1（profiles）和 Phase 2（proposals）提议集兼容：

| Phase 1 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | DH Group |
| SHA1 | 3DES | modp1024 |
| SHA256 | 3DES | modp1024 |
| SHA1 | AES-128-CBC | modp1024 |
| SHA256 | AES-128-CBC | modp1024 |
| SHA1 | AES-192-CBC | modp1024 |
| SHA256 | AES-192-CBC | modp1024 |
| SHA1 | AES-256-CBC | modp1024 |
| SHA256 | AES-256-CBC | modp1024 |
| SHA1 | AES-128-GCM | modp1024 |
| SHA256 | AES-128-GCM | modp1024 |
| SHA1 | AES-256-GCM | modp1024 |
| SHA256 | AES-256-GCM | modp1024 |

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | PFS Group |
| SHA1 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |
| SHA1 | DES | none |
| SHA1 | none | none |

#### macOS 客户端配置 {#macos-client-configuration}

在 macOS 电脑上打开 PKCS12 格式的证书文件，并将证书安装到“System”钥匙串中。由于该 CA 证书为自签名证书，需手动将其标记为受信任。在 macOS 的 Keychain Access 应用中，于 System 标签页下找到该证书，并将其标记为 Always Trust。

![](/img/ae8f9610163925e0.webp)

现在，前往 System Preferences -> Network，然后单击 + 按钮添加新配置。选择 Interface: VPN、VPN Type: IKEv2，并为连接命名。Remote ID 必须设置为服务器证书的 common-name 或 subjAltName。Local ID 可以留空。在 Authentication Settings 下选择 None，并选择客户端证书。现在可以测试连通性。

![](/img/98ab138f5ea6d75a.webp)

macOS 兼容以下 Phase 1（profiles）和 Phase 2（proposals）提案集：

| Phase 1 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | DH Group |
| SHA256 | AES-256-CBC | modp2048 |
| SHA256 | AES-256-CBC | ecp256 |
| SHA256 | AES-256-CBC | modp1536 |
| SHA1 | AES-128-CBC | modp1024 |
| SHA1 | 3DES | modp1024 |

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | PFS Group |
| SHA256 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |

#### iOS 客户端配置 {#ios-client-configuration}

通常，PKCS12 证书包中还会包含一张 CA 证书，但 iOS 不会安装该 CA 证书，因此需要以 PEM 格式单独安装自签名 CA 证书。在 iOS 设备上打开这些文件，并按提示安装这两张证书。在 iOS 设备上将自签名 CA 证书标记为受信任。此操作可在 Settings -> General -> About -> Certificate Trust Settings 菜单中完成。完成后，在 Settings -> General -> Profiles 菜单下检查这两张证书是否都标记为“verified”。

![](/img/b5ea33be6cc87db1.webp)

现在可以进入 Settings -> General -> VPN 菜单并添加新配置。Remote ID 必须设置为等于服务器证书的 common-name 或 subjAltName。Local ID 可以留空。

![](/img/a0ba071bd82f918b.webp)

iOS 兼容以下 Phase 1（配置文件）和 Phase 2（提案）提案集：

| Phase 1 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | DH Group |
| SHA256 | AES-256-CBC | modp2048 |
| SHA256 | AES-256-CBC | ecp256 |
| SHA256 | AES-256-CBC | modp1536 |
| SHA1 | AES-128-CBC | modp1024 |
| SHA1 | 3DES | modp1024 |

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | PFS Group |
| SHA256 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |

:::warning
如果通过 WiFi 连接 VPN，iOS 设备可能会进入睡眠模式并断开与网络的连接。
:::

#### Android（strongSwan）客户端配置 {#android-strongswan-client-configuration}

Android 没有原生 IKEv2 支持，但你可以使用 Google Play Store 中的 strongSwan，它为 Android 带来了 IKEv2 支持。StrongSwan 接受 PKCS12 格式的证书，因此在 strongSwan 中设置 VPN 连接之前，请先将 PKCS12 证书包下载到 Android 设备。完成后，在 strongSwan 中新建 VPN 配置文件，输入服务器 IP，并选择“IKEv2 Certificate”作为 VPN Type。选择 User certificate 时，点击 Install，并按证书提取流程指定 PKCS12 证书包。保存配置文件，然后点击该 VPN 配置文件测试连接。

![](/img/f1154362a91b750c.webp)

勾选“Show advanced settings”复选框，即可在 strongSwan 中指定自定义加密设置。StrongSwan 默认兼容以下 Phase 1（profiles）和 Phase 2（proposals）提议集：

| Phase 1 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | DH Group |
| SHA\* | AES-\*-CBC | modp2048 |
| SHA\* | AES-\*-CBC | ecp256 |
| SHA\* | AES-\*-CBC | ecp384 |
| SHA\* | AES-\*-CBC | ecp521 |
| SHA\* | AES-\*-CBC | modp3072 |
| SHA\* | AES-\*-CBC | modp4096 |
| SHA\* | AES-\*-CBC | modp6144 |
| SHA\* | AES-\*-CBC | modp8192 |
| SHA\* | AES-\*-GCM | modp2048 |
| SHA\* | AES-\*-GCM | ecp256 |
| SHA\* | AES-\*-GCM | ecp384 |
| SHA\* | AES-\*-GCM | ecp521 |
| SHA\* | AES-\*-GCM | modp3072 |
| SHA\* | AES-\*-GCM | modp4096 |
| SHA\* | AES-\*-GCM | modp6144 |
| SHA\* | AES-\*-GCM | modp8192 |

| Phase 2 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | PFS Group |
| none | AES-256-GCM | none |
| none | AES-128-GCM | none |
| SHA256 | AES-256-CBC | none |
| SHA512 | AES-256-CBC | none |
| SHA1 | AES-256-CBC | none |
| SHA256 | AES-192-CBC | none |
| SHA512 | AES-192-CBC | none |
| SHA1 | AES-192-CBC | none |
| SHA256 | AES-128-CBC | none |
| SHA512 | AES-128-CBC | none |
| SHA1 | AES-128-CBC | none |

#### Linux（strongSwan）客户端配置 {#linux-strongswan-client-configuration}

下载 PKCS12 证书包，并将其移动到 `/etc/ipsec`.d/private 目录。

将导出的私钥密码短语添加到 `/etc/ipsec`.secrets 文件，其中 “strongSwan\_client.p12” 为文件名，“1234567890” 为密码短语。

```bash
: P12 strongSwan_client.p12 "1234567890"
```

在 `/etc/ipsec`.conf 文件中添加新连接。

```bash
conn "ikev2"
keyexchange=ikev2
ike=aes128-sha1-modp2048
esp=aes128-sha1
leftsourceip=%modeconfig
leftcert=strongSwan_client.p12
leftfirewall=yes
right=2.2.2.2
rightid="CN=2.2.2.2"
rightsubnet=0.0.0.0/0
auto=add
```

现在可以重启（或启动）IPsec 守护进程并初始化连接。

```bash
ipsec restart
ipsec up ikev2
```

### 使用 IKEv2 并由 User Manager 处理 EAP-MSCHAPv2 认证的 Road Warrior 设置（RouterOS v7） {#road-warrior-setup-using-ikev2-with-eap-mschapv2-authentication-handled-by-user-manager-routeros-v7}

本示例说明如何在连接到互联网的设备（road warrior 客户端）与运行 RouterOS 并充当 IKEv2 服务器和 User Manager 的设备之间建立安全的 IPsec 连接。User Manager 可以运行在网络中的另一台设备上，但在本示例中，User Manager 和 IKEv2 服务器都配置在同一台设备（Office）上。

![](/img/15261a1aca9285d4.webp)

#### RouterOS 服务器配置 {#routeros-server-configuration-1}

##### 前提条件 {#requirements}

要使此配置正常工作，必须满足以下先决条件：

1. 路由器的 IP 地址必须具有有效的公共 DNS 记录，IP Cloud 可以提供该记录。
2. 必须能够通过互联网上的 TCP/80 端口访问路由器。如果服务器位于 NAT 之后，请配置端口转发。
3. 路由器上必须安装 User Manager 软件包。

##### 生成 Let's Encrypt 证书 {#generating-lets-encrypt-certificate}

EAP-MSCHAPv2 认证需要 TLS 握手，因此服务器必须持有客户端可验证的证书。为简化这一步，可使用 Let's Encrypt 证书，大多数操作系统无需用户干预即可验证该证书。要生成证书，请在 Certificates 菜单下启用 SSL 证书。默认情况下，该命令使用 IP Cloud 提供的动态 DNS 记录，但也可以指定自定义 DNS 名称。该 DNS 记录应指向路由器。

```ros
/certificate/enable-ssl-certificate
```

如果证书生成成功，Let's Encrypt 证书会显示为已安装在 Certificates 菜单下。

```ros
/certificate/print detail where name~"letsencrypt"
```

##### 配置 User Manager {#configuring-user-manager}

首先，允许来自 localhost（即路由器本身）的 RADIUS 请求：

```ros
/user-manager/router
add address=127.0.0.1 comment=localhost name=local shared-secret=test
```

启用 User Manager，并指定用于验证用户身份的 Let's Encrypt 证书（将证书名称替换为设备上已安装的证书）。

```ros
/user-manager
set certificate="letsencrypt_2021-04-09T07:10:55Z" enabled=yes
```

最后，添加用户及其凭据，供客户端向服务器进行身份验证。

```ros
/user-manager/user
add name=user1 password=password
```

##### 配置 RADIUS 客户端 {#configuring-radius-client}

要让路由器使用 RADIUS 服务器进行用户认证，必须添加一个新的 RADIUS 客户端，且该客户端的共享密钥应与 User Manager 上已配置的共享密钥相同。

```ros
/radius
add address=127.0.0.1 secret=test service=ipsec
```

##### IPsec（IKEv2）服务器配置 {#ipsec-ikev2-server-configuration}

添加新的 Phase 1 配置文件和 Phase 2 提议条目，使用 pfs-group=none：

```ros
/ip/ipsec/profile
add name=ike2
/ip/ipsec/proposal
add name=ike2 pfs-group=none
```

Mode config 用于从 IP/Pools 分配地址。

```ros
/ip/pool
add name=ike2-pool ranges=192.168.77.2-192.168.77.254
/ip/ipsec/mode-config
add address-pool=ike2-pool address-prefix-length=32 name=ike2-conf
```

由于必须调整策略模板以仅允许特定的网络策略，因此应创建单独的策略组和模板。

```ros
/ip/ipsec/policy/group
add name=ike2-policies
/ip/ipsec/policy
add dst-address=192.168.77.0/24 group=ike2-policies proposal=ike2 src-address=0.0.0.0/0 template=yes
```

新建一个 IPsec peer 条目，用于监听所有传入的 IKEv2 请求。

```ros
/ip/ipsec/peer
add exchange-mode=ike2 name=ike2 passive=yes profile=ike2
```

最后，新建一个 IPsec identity 条目，用于匹配所有尝试通过 EAP 进行身份验证的客户端。必须指定生成的 Let's Encrypt 证书。

```ros
/ip/ipsec/identity
add auth-method=eap-radius certificate="letsencrypt_2021-04-09T07:10:55Z" generate-policy=port-strict mode-config=ike2-conf peer=ike2 \
policy-template-group=ike2-policies
```

##### （可选）拆分隧道配置 {#optional-split-tunnel-configuration-1}

拆分隧道是一种方法，允许漫游客户端仅访问特定的受保护网络，同时根据其内部路由表发送其余流量（而不是将所有流量都通过隧道发送）。要配置拆分隧道，请更改 mode config 参数。

例如，仅允许漫游客户端访问 10.5.8.0/24 网络。

```ros
/ip/ipsec/mode-conf
set [find name="rw-conf"] split-include=10.5.8.0/24
```

还可以为客户端指定要使用的 DNS 服务器。默认使用 system-dns=yes，它会发送路由器自身在 IP/DNS 中配置的 DNS 服务器。使用 static-dns 参数强制客户端改用其他 DNS 服务器。

```ros
/ip/ipsec/mode-conf
set [find name="rw-conf"] system-dns=no static-dns=10.5.8.1
```

:::warning
拆分网络并非安全措施。客户端（发起方）仍可请求不同的 Phase 2 流量选择器。
:::

##### （可选）为用户分配静态 IP 地址 {#optional-assigning-static-ip-address-to-user}

通过 RADIUS Framed-IP-Address 属性，可以为任意用户分配静态 IP 地址。

```ros
/user-manager/user
set [find name="user1"] attributes=Framed-IP-Address:192.168.77.100 shared-users=1
```

:::danger
为避免冲突，应从其他用户的 IP 池中排除该静态 IP 地址，并针对特定用户将 shared-users 设置为 1。
:::

#####（可选）计费配置

要跟踪每个用户的上线时长以及下载、上传统计，可使用 RADIUS accounting。默认情况下，IPsec 已启用 RADIUS accounting，但应配置 Interim Update 计时器，以便定期向 RADIUS 服务器发送统计数据。如果路由器同时处理大量会话，请增大该计时器，以避免 CPU 占用过高。

```ros
/ip/ipsec/settings
set interim-update=1m
```

### L2TP/IPsec 基本设置 {#basic-l2tpipsec-setup}

本示例演示如何在 RouterOS 上轻松搭建用于漫游客户端（road warrior）连接的 L2TP/IPsec 服务器（适用于 Windows、Android、iOS、macOS 以及其他厂商的 L2TP/IPsec 实现）。

#### RouterOS 服务器配置 {#routeros-server-configuration-2}

第一步是启用 L2TP 服务器：

```ros
/interface/l2tp-server/server
set enabled=yes use-ipsec=required ipsec-secret=mySecret default-profile=default
```

将 `use-ipsec` 设置为 **required**，以确保仅接受经 IPsec 封装的 L2TP 连接。

这将启用 L2TP 服务器，并使用指定的密钥创建动态 IPsec 对等体。

```ros
[admin@MikroTik] /ip/ipsec/peer> print 
0 D address=0.0.0.0/0 local-address=0.0.0.0 passive=yes port=500 
auth-method=pre-shared-key secret="123" generate-policy=port-strict 
exchange-mode=main-l2tp send-initial-contact=yes nat-traversal=yes 
hash-algorithm=sha1 enc-algorithm=3des,aes-128,aes-192,aes-256 
dh-group=modp1024 lifetime=1d dpd-interval=2m dpd-maximum-failures=5 
```

:::warning
如果存在静态 IPsec 对等体配置，必须谨慎操作。
:::

下一步是创建 VPN 地址池并添加一些用户。

```ros
/ip/pool/add name=vpn-pool range=192.168.99.2-192.168.99.100

/ppp/profile
set default local-address=192.168.99.1 remote-address=vpn-pool

/ppp/secret
add name=user1 password=123
add name=user2 password=234
```

现在路由器已准备好接受 L2TP/IPsec 客户端连接。

#### RouterOS 客户端配置 {#routeros-client-configuration-1}

要让 RouterOS 作为 L2TP/IPsec 客户端工作，只需添加一个新的 L2TP 客户端即可。

```ros
/interface/l2tp-client
add connect-to=1.1.1.1 disabled=no ipsec-secret=mySecret name=l2tp-out1 \
password=123 use-ipsec=yes user=user1
```

这会自动创建动态 IPsec 对等体和策略配置。

### 使用 XFRM 接口的基于路由的 IPsec {#route-based-ipsec-with-xfrm-interfaces}

基于策略的 IPsec 通过策略中的源地址和目的地址来选择流量。XFRM 接口则增加了基于路由的模式：IPsec 策略组绑定到虚拟接口，流量被路由到该接口，而不再仅由策略选择器匹配。这样便可以在隧道上运行动态路由协议，并使用路由表决定哪些流量进入隧道。

XFRM 接口是其所属策略组中各策略的隧道端点；使用 [`/interface/xfrm`](/docs/cli-reference/interface/xfrm) 进行配置。它的行为与普通接口相同：具有 IP 地址、最大传输单元和运行状态。当使用该接口的 IPsec SA 建立后，会出现 running 标志。

考虑以下场景：两台路由器通过 IPsec 隧道连接。R1 的 underlay 地址为 203.0.113.1，LAN 为 192.168.51.0/28，XFRM 地址为 192.168.50.1/24。R2 的 underlay 地址为 203.0.113.2，LAN 为 192.168.52.0/28，XFRM 地址为 192.168.50.2/24。R1 发起连接，R2 为响应方。请将地址和预共享密钥替换为您自己的值。

#### 使用场景 {#use-cases}

- 通过 IPsec 进行动态路由：分支机构有多个 LAN，并且会随时间新增子网。使用基于策略的 IPsec 时，每个本地和远程子网对都需要有自己的策略。使用 XFRM 接口时，分支机构通过隧道运行 OSPF，并通过 `xfrm1` 路由总部网络；无需添加 IPsec 策略，新子网也会被通告并保持可达。
- 多 WAN 与策略路由：由于隧道是一条路由，可以使用路由标记或 VRF 将选定流量引导到 `xfrm1`，并且隧道可以在 WAN 链路之间进行故障切换，而无需更改 IPsec 策略。

#### R1 配置 {#r1-configuration}

首先创建本地网桥、XFRM 接口及其 IP 地址：

```ros
/interface/bridge
add name=lan
/interface/xfrm
add name=xfrm1
/ip/address
add address=192.168.51.1/28 interface=lan
add address=192.168.50.1/24 interface=xfrm1
```

创建 Phase 1 配置文件和 Phase 2 提议条目。这些参数在两台路由器上必须一致：

```ros
/ip/ipsec/profile
add name=xfrm-example hash-algorithm=sha256 enc-algorithm=aes-256 dh-group=modp2048
/ip/ipsec/proposal
add name=xfrm-example auth-algorithms=sha256 enc-algorithms=aes-256-cbc pfs-group=none
```

创建专用策略组，并将其绑定到 XFRM 接口。专用组可将这些策略与路由器上的其他 IPsec 策略隔离开：

```ros
/ip/ipsec/policy/group
add name=xfrm1-group interface=xfrm1
```

配置对端和身份。身份必须使用与其 `policy-template-group` 相同的策略组：

```ros
/ip/ipsec/peer
add name=xfrm-example address=203.0.113.2/32 local-address=203.0.113.1 exchange-mode=ike2 profile=xfrm-example
/ip/ipsec/identity
add peer=xfrm-example auth-method=pre-shared-key secret=example-secret generate-policy=port-strict policy-template-group=xfrm1-group
```

为 LAN-to-LAN 流量添加策略，并通过该接口路由远程 LAN：

```ros
/ip/ipsec/policy
add peer=xfrm-example group=xfrm1-group tunnel=yes src-address=192.168.51.0/28 dst-address=192.168.52.0/28 protocol=all action=encrypt level=require proposal=xfrm-example
/ip/route
add dst-address=192.168.52.0/28 gateway=xfrm1
```

#### R2 配置 {#r2-configuration}

R2 上的配置与 R1 相同。创建网桥、XFRM 接口及其 IP 地址：

```ros
/interface/bridge
add name=lan
/interface/xfrm
add name=xfrm1
/ip/address
add address=192.168.52.1/28 interface=lan
add address=192.168.50.2/24 interface=xfrm1
```

创建相同的 profile 和 proposal：

```ros
/ip/ipsec/profile
add name=xfrm-example hash-algorithm=sha256 enc-algorithm=aes-256 dh-group=modp2048
/ip/ipsec/proposal
add name=xfrm-example auth-algorithms=sha256 enc-algorithms=aes-256-cbc pfs-group=none
```

创建 policy group、peer 和 identity：

```ros
/ip/ipsec/policy/group
add name=xfrm1-group interface=xfrm1
/ip/ipsec/peer
add name=xfrm-example address=203.0.113.1/32 local-address=203.0.113.2 exchange-mode=ike2 passive=yes profile=xfrm-example
/ip/ipsec/identity
add peer=xfrm-example auth-method=pre-shared-key secret=example-secret generate-policy=port-strict policy-template-group=xfrm1-group
```

添加 policy 和 route：

```ros
/ip/ipsec/policy
add peer=xfrm-example group=xfrm1-group tunnel=yes src-address=192.168.52.0/28 dst-address=192.168.51.0/28 protocol=all action=encrypt level=require proposal=xfrm-example
/ip/route
add dst-address=192.168.51.0/28 gateway=xfrm1
```

#### 验证 {#verification}

检查 XFRM 接口是否正在运行：

```ros
/interface/xfrm/print
```

`R` 标志在 IPsec SA 建立后出现。在此之前，分配给该接口的 IP 地址会显示为无效。

检查策略和活动对端：

```ros
/ip/ipsec/policy/print detail
/ip/ipsec/active-peers/print detail
```

活动策略显示 `active-interface=xfrm1` 和 `ph2-state=established`。通过 ping 远程 LAN 测试隧道：

```ros
/ping 192.168.52.1 src-address=192.168.51.1
```

#### MTU

`mtu` 属性用于设置 XFRM 接口的三层 MTU。默认值为 `1400` 字节，为 ESP 开销留出空间。只读属性 `actual-mtu` 报告当前使用的值。对 `mtu` 的更改会立即生效。使用 `/interface print detail` 验证实际生效的值；如果 `actual-mtu` 与配置的值不匹配，请重新设置 `mtu`。

#### 基于 XFRM 的 OSPF {#ospf-over-xfrm}

OSPF 可以在 XFRM 接口上运行。IPsec 策略必须匹配 OSPF 流量（包括组播 hello 报文），因此请在 XFRM 组中将 LAN-to-LAN 策略替换为全匹配策略。两台路由器还必须使用相同的有效 MTU；MTU 不匹配会使 OSPF 邻居停留在 `ExStart` 状态。

在 R1 上，替换策略并添加 OSPF 配置：

```ros
/ip/ipsec/policy
remove [find peer=xfrm-example]
add peer=xfrm-example group=xfrm1-group tunnel=yes src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=all action=encrypt level=require proposal=xfrm-example

/routing/ospf/instance
add name=xfrm-ospf version=2 router-id=192.168.50.1
/routing/ospf/area
add name=backbone instance=xfrm-ospf area-id=0.0.0.0
/routing/ospf/interface-template
add interfaces=xfrm1 area=backbone type=ptp
add networks=192.168.51.0/28 area=backbone
```

在 R2 上，使用相同配置，并将路由器 ID 和 LAN 网络改为 R2 的：

```ros
/ip/ipsec/policy
remove [find peer=xfrm-example]
add peer=xfrm-example group=xfrm1-group tunnel=yes src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=all action=encrypt level=require proposal=xfrm-example

/routing/ospf/instance
add name=xfrm-ospf version=2 router-id=192.168.50.2
/routing/ospf/area
add name=backbone instance=xfrm-ospf area-id=0.0.0.0
/routing/ospf/interface-template
add interfaces=xfrm1 area=backbone type=ptp
add networks=192.168.52.0/28 area=backbone
```

检查邻居状态：

```ros
/routing/ospf/neighbor/print
```

:::warning
XFRM 接口必须处于运行状态，流量才能通过它。如果 SA 建立后接口仍未启动，请重新创建接口或重启路由器。
:::

:::info
一个策略组只能绑定到一个 XFRM 接口。使用专用组时，将 identity 的 `policy-template-group` 设置为该组，以便为该组中的策略创建 Phase 2 SA。

示例使用预共享密钥。生产环境请使用证书认证。
:::

### Troubleshooting/FAQ

#### 阶段 1 无法获取有效的提议 {#phase-1-failed-to-get-a-valid-proposal}

```ros
[admin@MikroTik] /log> print
(..)
17:12:32 ipsec,error no suitable proposal found. 
17:12:32 ipsec,error 10.5.107.112 failed to get valid proposal. 
17:12:32 ipsec,error 10.5.107.112 failed to pre-process ph1 packet (side: 1, status 1). 
17:12:32 ipsec,error 10.5.107.112 phase1 negotiation failed. 
(..)
```

对等体无法协商加密参数，导致连接断开。要解决此问题，请启用 IPsec 调试日志，查明远端对等体提议了哪些参数，并相应调整配置。

```ros
[admin@MikroTik] /system/logging> add topics=ipsec,!debug
```

```ros
[admin@MikroTik] /log> print
(..)
17:21:08 ipsec rejected hashtype: DB(prop#1:trns#1):Peer(prop#1:trns#1) = MD5:SHA 
17:21:08 ipsec rejected enctype: DB(prop#1:trns#2):Peer(prop#1:trns#1) = 3DES-CBC:AES-CBC 
17:21:08 ipsec rejected hashtype: DB(prop#1:trns#2):Peer(prop#1:trns#1) = MD5:SHA 
17:21:08 ipsec rejected enctype: DB(prop#1:trns#1):Peer(prop#1:trns#2) = AES-CBC:3DES-CBC 
17:21:08 ipsec rejected hashtype: DB(prop#1:trns#1):Peer(prop#1:trns#2) = MD5:SHA 
17:21:08 ipsec rejected hashtype: DB(prop#1:trns#2):Peer(prop#1:trns#2) = MD5:SHA 
17:21:08 ipsec,error no suitable proposal found. 
17:21:08 ipsec,error 10.5.107.112 failed to get valid proposal. 
17:21:08 ipsec,error 10.5.107.112 failed to pre-process ph1 packet (side: 1, status 1). 
17:21:08 ipsec,error 10.5.107.112 phase1 negotiation failed. 
(..)
```

在本示例中，远端要求使用 SHA1 作为哈希算法，但本地路由器上配置的是 MD5。冒号（:）之前的设置项在本地侧配置，冒号（:）之后的参数在远端侧配置。

#### “phase1 negotiation failed due to time up” 是什么意思？ {#phase1-negotiation-failed-due-to-time-up-what-does-it-mean}

对等体之间存在通信问题。可能的原因包括：Phase 1 IP 地址配置错误；防火墙阻止 UDP 端口 500 和 4500；对等体之间的 NAT 未正确转换 IPsec 协商数据包。当 local-address 参数未正确使用时，也可能出现此错误消息。

#### 隧道上出现随机丢包或连接非常缓慢，启用数据包嗅探器/Torch 后问题就解决了？ {#random-packet-drops-or-connections-over-the-tunnel-are-very-slow-enabling-packet-sniffertorch-fixes-the-problem}

问题在于，数据包在封装前会被发送到 Fasttrack/FastPath，从而绕过 IPsec 策略检查。解决方法是将需要封装/解封装的数据流量从 Fasttrack 中排除。

#### 如何启用 ike2？ {#how-to-enable-ike2}

要在基本配置中启用 ike2，请在 peer 设置中将 exchange-mode 改为 ike2。

#### fatal NO-PROPOSAL-CHOSEN notify 消息？ {#fatal-no-proposal-chosen-notify-message}

远程对端发送了一条 notify，表示其无法接受所提议的算法。要查明问题的确切原因，请查看远程对端的调试日志或配置，并确认客户端和服务器使用相同的算法集合。

#### 我只能单向 ping 通？ {#i-can-ping-only-in-one-direction}

此类情况下的典型问题是防火墙规则过于严格：防火墙规则只允许在一个方向上建立新连接。解决方法是重新检查防火墙规则，或显式接受所有需要封装/解封装的流量。

#### 能否仅允许加密流量？ {#can-i-allow-only-encrypted-traffic}

可以，请参阅“仅允许 IPsec 封装的流量”示例。

#### 在 StrongSwan 上启用 IKEv2 REAUTH 后出现错误 'initiator did not reauthenticate as requested' {#i-enable-ikev2-reauth-on-strongswan-and-got-the-error-initiator-did-not-reauthenticate-as-requested}

RouterOS 不支持 rfc4478，必须在 StrongSwan 上禁用 reauth。

#### XFRM 接口无法启动 {#xfrm-interface-does-not-come-up}

只有在使用该接口的 IPsec SA 建立之后，才会出现 `R` 标志。如果 SA 已建立但接口仍处于关闭状态，请重新创建接口或重启路由器。在接口正常运行之前，其上的 IP 地址会显示为无效。

#### XFRM 策略停留在 no-phase2 状态 {#xfrm-policy-stays-in-no-phase2}

请检查策略组是否已绑定到 XFRM 接口、identity 是否使用与其 `policy-template-group` 相同的组，以及流量是否通过 XFRM 接口路由。如果使用默认策略组，请检查该组中没有其他策略覆盖该流量。

#### OSPF over XFRM 停留在 ExStart {#ospf-over-xfrm-stays-in-exstart}

两侧的 XFRM 接口必须使用相同的有效 MTU。在两台路由器上通过 `/interface print detail` 检查 `actual-mtu`，如果值不同，请重新设置 `mtu`。MTU 不匹配会导致 OSPF 数据库描述交换无法完成。
