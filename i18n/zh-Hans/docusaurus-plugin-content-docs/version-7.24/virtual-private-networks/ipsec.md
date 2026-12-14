---
title: "IPsec"
description: "本节介绍 IPsec 示例与集成。可用于配置 IKEv2、预共享密钥和后量子密钥工作流程，以及第三方 VPN 连接。"
tags:
  - 'ipsec'
  - 'ike'
  - 'diffie-hellman'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/ipsec
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T04:00:57.402Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 IPsec 示例与集成。可用于配置 IKEv2、预共享密钥和后量子密钥工作流，以及第三方 VPN 连接。

<DocCardList />

**Internet Protocol Security (IPsec)** 是由互联网工程任务组（IETF）定义的一组协议，用于在 Internet 等未受保护的 IP/IPv6 网络上保障数据包交换的安全。

IPsec 协议套件可分为以下几组：

- **Internet Key Exchange (IKE)** 协议，用于动态生成并分发 AH 和 ESP 所需的加密密钥。
- **Authentication Header (AH)**，见 RFC 4302。
- **Encapsulating Security Payload (ESP)**，见 RFC 4303。

## Internet 密钥交换协议（IKE） {#internet-key-exchange-protocol-ike}

Internet Key Exchange（IKE）是一种协议，为 Internet Security Association and Key Management Protocol（ISAKMP）框架提供经过认证的密钥材料。还有其他可与 ISAKMP 配合使用的密钥交换方案，但 IKE 是使用最广泛的一种。两者结合，可为主机认证和安全关联（SA）的自动管理提供手段。

大多数时候，IKE 守护进程处于空闲状态。有两种情况会激活它：

有被策略规则匹配的流量需要加密或认证，但该策略没有任何 SA。策略会就此通知 IKE 守护进程，IKE 守护进程随即发起与远程主机的连接。IKE 守护进程也可以响应远程连接。在这两种情况下，对等体都会建立连接并执行 2 个阶段：

- **Phase 1** - 对等体就后续 IKE 消息中使用的算法达成一致，并相互进行身份验证。同时还会生成密钥材料，用于为所有 SA 派生密钥，并保护主机之间后续的 ISAKMP 交换。此阶段应匹配以下设置：
  - 认证方法
  - DH 组
  - 加密算法
  - 交换模式
  - 哈希算法
  - NAT-T
  - DPD 和生命周期（可选）

- **Phase 2** - 对等体建立一个或多个 SA，供 IPsec 用于加密数据。IKE 守护进程建立的所有 SA 都具有生命周期值（可以是限制 SA 失效的时间、此 SA 可加密的数据量，或两者兼有）。此阶段应匹配以下设置：
  - IPsec 协议
  - 模式（隧道或传输）
  - 认证方法
  - PFS（DH）组
  - 生命周期

:::warning
生命周期值有两种：软生命周期和硬生命周期。当 SA 达到软生命周期阈值时，IKE 守护进程会收到通知，并发起另一次 phase 2 交换，用新的 SA 替换此 SA。如果 SA 达到硬生命周期，则会被丢弃。

**注意：** 如果生命周期到期时 DPD 已禁用，Phase 1 不会重新生成密钥，只有 Phase 2 会重新生成密钥。要强制 Phase 1 重新生成密钥，请启用 DPD。

**注意：** PSK 认证曾在“aggressive”模式下被认为易受离线攻击，但近期的发现表明，在“main”和“ike2”交换模式下同样可能发生离线攻击。一般建议是避免使用 PSK 认证方法。
:::

IKE 可以选择性地提供完全前向保密（PFS），这是密钥交换的一种特性，对 IKE 而言意味着：即使长期使用的 Phase 1 密钥被泄露，也无法轻易访问通过此 Phase 1 建立的 SA 所保护的全部 IPsec 数据。这意味着每个 Phase 2 都会生成额外的密钥材料。

生成密钥材料的计算开销非常大。例如，即使在一台非常快的计算机上，使用 modp8192 组也可能需要数秒。该操作通常在每个第 1 阶段交换中执行一次；第 1 阶段交换在任意主机对之间只发生一次，随后会长期保留。PFS 还会将这一昂贵操作添加到每次第 2 阶段交换中。

### Diffie-Hellman 组 {#diffie-hellman-groups}

Diffie-Hellman（DH）密钥交换协议允许两个最初没有共享密钥的参与方安全地建立一个共享密钥。支持以下 Modular Exponential（MODP）和 ECP Diffie-Hellman（也称为“Oakley”）组：

| Diffie-Hellman 组 | 名称 | 参考 |
| :-- | :-- | :-- |
| 组 1 | 768 位 MODP 组 | RFC 2409 |
| 组 2 | 1024 位 MODP 组 | RFC 2409 |
| 组 5 | 1536 位 MODP 组 | RFC 3526 |
| 组 14 | 2048 位 MODP 组 | RFC 3526 |
| 组 15 | 3072 位 MODP 组 | RFC 3526 |
| 组 16 | 4096 位 MODP 组 | RFC 3526 |
| 组 17 | 6144 位 MODP 组 | RFC 3526 |
| 组 18 | 8192 位 MODP 组 | RFC 3526 |
| 组 19 | 256 位随机 ECP 组 | RFC 5903 |
| 组 20 | 384 位随机 ECP 组 | RFC 5903 |
| 组 21 | 521 位随机 ECP 组 | RFC 5903 |

有关标准的更多信息可查看[此处](https://www.iana.org/assignments/ipsec-registry/ipsec-registry.xhtml)。

更大的 DH 组可提供更强的安全性，但会占用更多 CPU 资源。以下是几种常用 DH 组及其对应的安全级别与 CPU 影响：

DH Group 14（2048 位）- 在安全性与 CPU 占用之间实现了实用的平衡。它提供 2048 位密钥交换，对大多数现代应用而言被认为是安全的，并得到广泛支持。

DH Group 5（1536 位）- 安全性略低于 DH Group 14，但因密钥更小，CPU 开销更低。在许多场景中仍被认为可接受。

DH Group 2（1024 位）——应谨慎使用，因为它在常用组中安全性最低。虽然它对 CPU 的要求较低，但随着计算能力的提升，它更容易受到攻击。通常不建议在新的部署中使用。

为获得最佳安全性，建议使用 **DH Group 19**。它通常被认为既快速又安全。一般应避免使用 DH Group 2，除非需要与旧设备兼容。

:::info
为网络基础设施计算合适安全级别的推荐方法是：先确定所需的安全位数，并估算解密受保护数据应花费的时间。根据这些需求，再选择相应的算法。参考资料请见 [https://www.keylength.com/en/4/](https://www.keylength.com/en/4/)。
:::

### IKE 流量 {#ike-traffic}

为避免命中某条 SPD 规则且需要使用尚未建立的 SA（该数据包可能正试图建立此 SA）进行加密的 IKE 数据包出现问题，UDP 源端口为 500 的本地始发数据包不由 SPD 处理。同样，要交付到本地的 UDP 目的端口为 500 的数据包也不在入站策略检查中处理。

### 配置步骤 {#setup-procedure}

要让 IPsec 使用 IKE-ISAKMP 进行自动密钥交换并正常工作，必须配置 policy、peer 和 proposal（可选）条目。

:::danger
IPsec 对时间变化非常敏感。如果 IPsec 隧道两端的时间同步不一致（例如，不同的 NTP 服务器未以相同时间戳更新时间），隧道将中断，并且必须重新建立。
:::

### EAP 认证方法 {#eap-authentication-methods}

| 外部认证 | 内部认证 |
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
目前尚不支持 IKEv2 认证的 AES-GCM 加密。

**重要：** 将 IPsec 与 X.509 证书配合使用时，证书必须包含“SubjectKeyIdentifier”扩展，该扩展仅在版本 3 中受支持。

**重要：** 尚不支持使用 ed25519 认证。
:::

## 认证头（AH） {#authentication-header-ah}

AH 是一种协议，它通过添加根据数据报中的值计算出的报头，为数据报的全部或部分内容提供认证。计算时使用数据报的哪些部分，以及报头的位置，取决于使用的是隧道模式还是传输模式。

AH 报头的存在可以验证消息的完整性，但不会对消息进行加密。因此，AH 提供认证，但不提供保密性。另一种协议（ESP）被认为更优；它提供数据保密性，并且也有自己的认证方法。

RouterOS 支持以下用于 AH 的认证算法：

- SHA2（256、512）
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
- **SHA2（256 位、512 位）**

#### Encryption

- **AES** - 128 位、192 位和 256 位密钥的 AES-CBC、AES-CTR 和 AES-GCM 算法。
- **Blowfish** - 自 v4.5 起新增。
- **Twofish** - 自 v4.5 起新增。
- **Camellia** - 自 v4.5 起新增的 128 位、192 位和 256 位密钥 Camellia 加密算法。
- **DES** - 56 位 DES-CBC 加密算法。
- **3DES** - 168 位（3 x 56 位）DES 加密算法。

### 硬件加速 {#hardware-acceleration}

硬件加速通过使用 CPU 内置的加密引擎，加快加密处理速度。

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

## Policies

策略表用于确定是否应将安全设置应用于数据包。

## 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **action** (*discard \| encrypt \| none*; Default: **encrypt**) | 指定对策略所匹配的数据包执行的操作。<ul><li>none - 原样放行数据包。</li><li>discard - 丢弃数据包。</li><li>encrypt - 应用此策略及其 SA 中指定的转换。</li></ul> |
| **comment** (*string*; Default: ) | 策略的简短说明。 |
| **disabled** (*yes \| no*; Default: **no**) | 策略是否用于匹配数据包。 |
| **dst-address** (*IP/IPv6 prefix*; Default: **0.0.0.0/32**) | 数据包中要匹配的目标地址。在隧道模式（tunnel=yes）或模板（template=yes）下适用。 |
| **dst-port** (*integer:0..65535 \| any*; Default: **any**) | 数据包中要匹配的目标端口。若设为 any，则匹配所有端口。 |
| **group** (*string*; Default: **default**) | 此模板所属策略组的名称。 |
| **ipsec-protocols** (*ah \| esp*; Default: **esp**) | 指定对匹配的流量应用 Authentication Header 和 Encapsulating Security Payload 协议的哪种组合。 |
| **level** (*require \| unique \| use*; Default: **require**) | 指定当找不到此策略的部分 SA 时应执行的操作：<ul><li>use - 跳过此转换，不丢弃数据包，也不从 IKE 守护进程获取 SA；</li><li>require - 丢弃数据包并获取 SA；</li><li>unique - 丢弃数据包并获取一个仅用于此特定策略的唯一 SA。当多个客户端位于同一公网 IP 地址之后（NAT 后的客户端）时使用。</li></ul> |
| **peer** (*string*; Default: ) | 此策略所应用的 peer 名称。 |
| **proposal** (*string*; Default: **default**) | IKE 守护进程为建立此策略的 SA 而发送的 proposal 模板名称。 |
| **protocol** (*all \| egp \| ggp\| icmp \| igmp \| ...*; Default: **all**) | 要匹配的 IP 数据包协议。 |
| **src-address** (*ip/ipv6 prefix*; Default: **0.0.0.0/32**) | 数据包中要匹配的源地址。在隧道模式（tunnel=yes）或模板（template=yes）下适用。 |
| **src-port** (*any \| integer:0..65535*; Default: **any**) | 数据包中要匹配的源端口。若设为 any，则匹配所有端口。 |
| **template** (*yes \| no*; Default: **no**) | 创建模板并将其分配给指定的策略组。模板使用以下参数： <br/><ul><li>group - 此模板所属策略组的名称；</li><li>src-address、dst-address - 请求的子网必须在两个方向上均匹配（例如 0.0.0.0/0 表示允许全部）；</li><li>protocol - 要匹配的协议，若设为 all，则接受任何协议；</li><li>proposal - 此模板使用的 SA 参数；</li><li>level - 在多个客户端位于 NAT 之后的场景中需要 unique 时很有用。</li></ul> |
| **tunnel** (*yes \| no*; Default: **no**) | 指定是否使用隧道模式。 |

## 只读属性 {#read-only-properties}

| 属性 | 描述 |
| :-- | :-- |
| **active** (*yes \| no*) | 该策略当前是否处于使用状态。 |
| **default** (*yes \| no*) | 是否为默认系统条目。 |
| **dynamic** (*yes \| no*) | 是否为动态添加或生成的条目。 |
| **invalid** (*yes \| no*) | 该策略是否无效，可能原因是存在具有相同 src-address 和 dst-address 的重复策略。 |
| **ph2-count** (*integer*) | 与该策略关联的活跃第 2 阶段会话数。 |
| **ph2-state** (*expired \| no-phase2 \| established*) | 密钥建立进度的指示。 |
| **sa-dst-address** (*ip/ipv6 address*; 默认值：**::**) | SA 目的 IP/IPv6 地址（远程对等体）。 |
| **sa-src-address** (*ip/ipv6 address*; 默认值：**::**) | SA 源 IP/IPv6 地址（本地对等体）。 |

:::info
策略顺序很重要。其工作方式类似于防火墙过滤器：策略从上到下执行（priority 参数已被移除）。

在隧道模式下，所有数据包都会进行 IPIP 封装，其新的 IP 头中的 src-address 和 dst-address 会被设置为该策略的 sa-src-address 和 sa-dst-address 值。如果不使用隧道模式（即使用传输模式），则只有源地址和目的地址分别与 sa-src-address 和 sa-dst-address 相同的数据包才能由该策略处理。传输模式只能处理由 IPsec 对等体（即建立了安全关联的主机）发起并以其为目的地的数据包。要加密网络之间（或网络与主机之间）的流量，必须使用隧道模式。
:::

### 统计信息 {#statistics}

此菜单显示各种 IPsec 统计信息和错误。

#### 只读属性 {#read-only-properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **in-errors**（*整数*） | 所有未被其他计数器统计的入站错误。 |
| **in-buffer-errors**（*整数*） | 无空闲缓冲区。 |
| **in-header-errors**（*整数*） | 头部错误。 |
| **in-no-states**（*整数*） | 未找到状态，即入站 SPI、地址或 SA 上的 IPsec 协议有误。 |
| **in-state-protocol-errors**（*整数*） | 转换协议特定的错误，例如 SA 密钥错误或硬件加速器无法处理该数量的数据包。 |
| **in-state-mode-errors**（*整数*） | 转换模式特定的错误。 |
| **in-state-sequence-errors**（*整数*） | 序列号超出窗口范围。 |
| **in-state-expired**（*整数*） | 状态已过期。 |
| **in-state-mismatches**（*整数*） | 状态存在不匹配的选项，例如 UDP 封装类型不匹配。 |
| **in-state-invalid**（*整数*） | 状态无效。 |
| **in-template-mismatches**（*整数*） | 未找到与状态匹配的模板，例如入站 SA 正确，但 SP 规则错误。可能的原因是 sa-source 或 sa-destination 地址不匹配。 |
| **in-no-policies**（*整数*） | 未找到与状态匹配的策略，例如入站 SA 正确，但未找到 SP。 |
| **in-policy-blocked**（*整数*） | 策略丢弃。 |
| **in-policy-errors**（*整数*） | 策略错误。 |
| **out-errors**（*整数*） | 所有未被其他计数器统计的出站错误。 |
| **out-bundle-errors**（*整数*） | 捆绑包生成错误。 |
| **out-bundle-check-errors**（*整数*） | 捆绑包检查错误。 |
| **out-no-states**（*整数*） | 未找到状态。 |
| **out-state-protocol-errors**（*整数*） | 转换协议特定的错误。 |
| **out-state-mode-errors**（*整数*） | 转换模式特定的错误。 |
| **out-state-sequence-errors**（*整数*） | 序列错误，例如序列号溢出。 |
| **out-state-expired**（*整数*） | 状态已过期。 |
| **out-policy-blocked**（*整数*） | 策略丢弃。 |
| **out-policy-dead**（*整数*） | 策略已失效。 |
| **out-policy-errors**（*整数*） | 策略错误。 |

## Proposals

IKE 守护进程为特定策略建立 SA 时将发送的提议信息。

### 属性 {#properties-1}

| 属性 | 描述 |
| :-- | :-- |
| **auth-algorithms** (*md5\|null\|sha1\|sha256\|sha512*; 默认值：**sha1**) | 授权允许使用的算法。SHA（安全哈希算法）更强但更慢。MD5 使用 128 位密钥，SHA1 使用 160 位密钥。 |
| **comment** (*string*; 默认值： ) |  |
| **disabled** (*yes \| no*; 默认值：**no**) | 该项是否已禁用。 |
| **enc-algorithms** (*null\|des\|3des\|aes-128-cbc\|aes-128-ctr\|aes-128-gcm\|aes-192-cbc\|aes-192-ctr\|aes-192-gcm\|aes-256-cbc\|aes-256-ctr\|aes-256-gcm\|blowfish\|camellia-128\|camellia-192\|camellia-256\|twofish*; 默认值：**aes-256-cbc,aes-192-cbc,aes-128-cbc**) | SA 允许使用的算法和密钥长度。 |
| **lifetime** (*time*; 默认值：**30m**) | SA 使用多长时间后丢弃。 |
| **name** (*string*; 默认值： ) |  |
| **pfs-group** (*ecp256 \| ecp384 \| ecp521 \| modp768 \| modp1024 \| modp1536 \| modp2048 \| modp3072 \| modp4096 \| modp6144 \| modp8192 \| none*; 默认值：**modp1024**) | 用于完美前向保密的 Diffie-Hellman 组。 |

### 只读属性 {#read-only-properties-2}

| 属性 | 描述 |
| :-- | :-- |
| **default** (*yes \| no*) | 是否为默认系统条目。 |

## Groups

在此菜单中，可以创建供策略模板使用的其他策略组。

### 属性 {#properties-2}

| 属性 | 描述 |
| :-- | :-- |
| **name** (*string*; Default: ) |  |
| **comment** (*string*; Default: ) |  |

## Peers

对等体配置设置用于在 IKE 守护进程之间建立连接。随后该连接将用于为 SA 协商密钥和算法。Exchange mode 是对等体之间唯一的标识符，这意味着只要使用不同的 exchange-mode，就可以存在多个 remote-address 相同的对等体配置。

## 属性 {#properties-3}

| 属性 | 说明 |
| :-- | :-- |
| **address** (*IP/IPv6 Prefix*; 默认值：**0.0.0.0/0**) | 如果远端对等体的地址与此前缀匹配，则使用该对等体配置进行身份验证并建立 **Phase 1**。如果多个对等体地址与多个配置项匹配，将使用最具体的一项（即网络掩码最长的一项）。 |
| **comment** (*string*; 默认值：) | 对等体的简短描述。 |
| **disabled** (*yes \| no*; 默认值：**no**) | 该对等体是否用于匹配远端对等体的前缀。 |
| **exchange-mode** (*aggressive \| base \| main \| ike2*; 默认值：**main**) | 根据 RFC [2408](https://datatracker.ietf.org/doc/html/rfc2408#section-4.1) 定义的不同 ISAKMP Phase 1 交换模式。**main** 模式放宽了 RFC 2409 第 5.4 节的要求，以允许在 main 模式下进行预共享密钥身份验证。ike2 模式启用 IKEv2（RFC 7296）。被 IKEv2 忽略的参数：proposal-check、compatibility-options、lifebytes、dpd-maximum-failures、nat-traversal。 |
| **local-address** (*IP/IPv6 Address*; 默认值：) | 路由器上用于绑定 Phase 1 的本地地址。 |
| **name** (*string*; 默认值：) |  |
| **passive** (*yes \| no*; 默认值：**no**) | 启用被动模式后，将等待远端对等体发起 IKE 连接。启用被动模式还表示该对等体是 xauth 响应方，而禁用被动模式则表示它是 xauth 发起方。禁用被动模式时，如果策略已配置或在 Phase 1 期间创建，对等体会尝试自动建立 Phase 1 以及 Phase 2。 |
| **port** (*integer:0..65535*; 默认值：**500**) | 当远端对等体使用非默认端口时，用于（路由器作为发起方时）连接远端对等体的通信端口。 |
| **profile** (*string*; 默认值：**default**) | 在 IKE 协商期间使用的 profile 模板名称。 |
| **send-initial-contact** (*yes \| no*; 默认值：**yes**) | 指定是发送“initial contact”IKE 数据包，还是等待远端；该数据包应触发删除当前源地址的旧对等体 SA。通常在 road warrior 部署中，客户端是发起方，此参数应设置为 no。如果为 ikev1 启用了 modecfg 或 xauth，则不会发送 initial contact。 |

## 只读属性 {#read-only-properties-3}

| 属性 | 描述 |
| :-- | :-- |
| **dynamic** (*yes \| no*) | 该条目是否由其他服务（例如 L2TP）动态添加。 |
| **responder** (*yes \| no*) | 该对端是否仅作为响应方（监听传入请求），而不主动发起连接。 |

### Profiles

配置文件定义了一组参数，这些参数将在第 1 阶段用于 IKE 协商。这些参数可能与其他对端配置共用。

## 属性 {#properties-4}

| 属性 | 说明 |
| :-- | :-- |
| **dh-group** (*modp768 \| modp1024  \| modp1536 \| modp2048 \| modp3072 \| modp4096 \| modp6144 \| modp8192 \| ecp256 \| ecp384 \| ecp521*; Default: **modp1024,modp2048**) | Diffie-Hellman 组（加密强度） |
| **dpd-interval** (*time \| disable-dpd*; Default: **2m**) | 对端失效检测间隔。若设置为 disable-dpd，则不使用对端失效检测。 |
| **dpd-maximum-failures** (*integer: 1..100*; Default: **5**) | 在对端被判定为失效之前的最大失败次数。仅在启用 DPD 时适用。 |
| **enc-algorithm** (*3des \| aes-128 \| aes-192 \| aes-256 \| blowfish \| camellia-128 \| camellia-192 \| camellia-256 \| des*; Default: **aes-128**) | 对端将使用的加密算法列表。 |
| **hash-algorithm** (*md5 \| sha1 \| sha256 \| sha512*; Default: **sha1**) | 哈希算法。SHA（Secure Hash Algorithm）更强，但速度更慢。MD5 使用 128 位密钥，sha1 使用 160 位密钥。 |
| **lifebytes** (*Integer: 0..4294967295*; Default: **0**) | 阶段 1 的 lifebytes 仅作为管理值使用，该值会被添加到提议中。适用于远程对端要求特定 lifebytes 值才能建立阶段 1 的情况。 |
| **lifetime** (*time*; Default: **1d**) | 阶段 1 生命周期：指定 SA 的有效时长。 |
| **name** (*string*; Default: ) |  |
| **nat-traversal** (*yes \| no*; Default: **yes**) | 使用 Linux NAT-T 机制解决 IPsec 对端之间存在 NAT 路由器时的 IPsec 不兼容问题。该选项只能与 ESP 协议配合使用（AH 在设计上不受支持，因为它会签署整个数据包，包括 IP 头，而 IP 头会被 NAT 修改，从而使 AH 签名失效）。该方法将 IPsec ESP 流量封装到 UDP 流中，以克服导致 ESP 与 NAT 不兼容的一些小问题。 |
| **proposal-check** (*claim \| exact \| obey \| strict*; Default: **obey**) | 阶段 2 生命周期检查逻辑：<ul><li>claim - 取提议的生命周期与配置的生命周期中最短的一个，并通知发起方</li><li>exact - 要求生命周期完全相同</li><li>obey - 接受发起方发送的任何内容</li><li>strict - 如果提议的生命周期长于默认值，则拒绝该提议，否则接受提议的生命周期</li></ul> |

## Identities

identity 是特定于远程对端的配置参数。identity 的主要用途是处理认证并验证对端的完整性。

### 属性 {#properties-5}

| 属性 | 说明 |
| :-- | :-- |
| **auth-method** (*digital-signature \| eap \| eap-radius \| pre-shared-key \| pre-shared-key-xauth \| rsa-key \| rsa-signature-hybrid*; Default: **pre-shared-key**) | 认证方法：<ul><li>digital-signature：使用一对 RSA 证书进行认证；</li><li>eap：用于发起方的 IKEv2 EAP 认证（子网掩码为 /32 的对端）。必须与 eap-methods 一起使用；</li><li>eap-radius：用于响应方的 IKEv2 EAP RADIUS 透传认证（RFC 3579）。这种情况下需要服务器证书。如果未指定服务器证书，则只有支持 EAP-only（RFC 5998）的客户端才能连接。请注意，EAP 方法应与 EAP-only 兼容；</li><li>pre-shared-key：通过对端之间共享的密码（预共享密钥）字符串进行认证（由于可能对预共享密钥进行离线攻击，因此不建议使用）；</li><li>rsa-key：使用在 keys 菜单中导入的 RSA 密钥进行认证。仅支持 IKEv1；</li><li>pre-shared-key-xauth：通过对端之间共享的密码（预共享密钥）字符串以及 XAuth 用户名和密码进行认证。仅支持 IKEv1；</li><li>rsa-signature-hybrid：使用发起方 XAuth 进行响应方证书认证。仅支持 IKEv1。</li></ul> |
| **certificate** (*string*; Default: ) | System/Certificates 中列出的证书名称（用于对数据包签名；证书必须包含私钥）。适用于使用数字签名认证方法（auth-method=digital-signature）或 EAP（auth-method=eap）的情况。 |
| **comment** (*string*; Default: ) | 身份的简短描述。 |
| **disabled** (*yes \| no*; Default: **no**) | 该身份是否用于匹配远端对端。 |
| **eap-methods** (*eap-mschapv2 \| eap-peap \| eap-tls \| eap-ttls*; Default: **eap-tls**) | 所有 EAP 方法都要求 System/Certificates 菜单中存在完整的证书链，包括中间 CA 证书和根 CA 证书。此外，还必须指定用户名和密码（如果认证服务器要求）。可以指定多个 EAP 方法，并将按指定顺序使用。当前支持的 EAP 方法：<ul><li>eap-mschapv2；</li><li>eap-peap：也称为 PEAPv0/EAP-MSCHAPv2；</li><li>eap-tls：要求在 certificate 参数下指定额外的客户端证书；</li><li>eap-ttls。</li></ul> |
| **generate-policy** (*no \| port-override \| port-strict*; Default: **no**) | 允许此对端为非现有策略建立 SA。此类策略会在 SA 生命周期内动态创建。自动策略例如允许创建受 IPsec 保护的 L2TP 隧道，或任何在配置时不知道远端对端 IP 地址的其他设置。<ul><li>no：不生成策略；</li><li>port-override：生成策略并强制策略使用<strong>任意</strong>端口（旧行为）；</li><li>port-strict：使用对端提议中的端口，这些端口应与对端策略匹配。</li></ul> |
| **key** (*string*; Default: ) | keys 菜单中的私钥名称。适用于使用 RSA 密钥认证方法（auth-method=rsa-key）的情况。 |
| **match-by** (*remote-id \| certificate*; Default: **remote-id**) | 定义用于对端身份验证的逻辑。<ul><li>remote-id：将根据 remote-id 设置验证对端的 ID。</li><li>certificate 将使用 remote-certificate 设置中指定的内容验证对端证书。</li></ul> |
| **mode-config** (*none \| \*request-only \| string*; Default: **none**) | mode-config 菜单中的配置参数名称。设置该参数后，将启用 mode-config。 |
| **my-id** (*auto \| address \| fqdn \| user-fqdn \| key-id*; Default: **auto**) | 在发起方上，此参数控制发送给响应方的 ID_i。在响应方上，此参数控制发送给发起方的 ID_r。在 IKEv2 中，响应方还期望从发起方收到的 ID_r 中包含此 ID。<ul><li>auto：尝试自动使用正确的 ID：预共享密钥使用 IP，基于证书的连接使用 SAN（如果不存在则使用 DN）；</li><li>address：使用 IP 地址作为 ID；</li><li>dn：ASN.1 X.500 可分辨名称的二进制可分辨编码规则（DER）编码；</li><li>fqdn：完全限定域名；</li><li>key-id：为身份使用指定的密钥 ID；</li><li>user fqdn：指定完全限定用户名字符串，例如“<a href="mailto:user@domain.com" target="_blank" rel="noopener noreferrer">user@domain.com</a>”。</li></ul> |
| **notrack-chain** (*string*; Default: ) | 将与 IPsec 策略匹配的 IP/Firewall/Raw 规则添加到指定链。请与 generate-policy 一起使用。 |
| **password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | XAuth 或 EAP 密码。适用于使用带 XAuth 的预共享密钥认证方法（auth-method=pre-shared-key-xauth）或 EAP（auth-method=eap）的情况。 |
| **peer** (*string*; Default: ) | 该身份适用的对端名称。 |
| **policy-template-group** (*none \| string*; Default: **default**) | 如果启用了 generate-policy，则会根据同一组中的模板检查流量选择器。如果没有任何模板匹配，则不会建立第 2 阶段 SA。 |
| **remote-certificate** (*string*; Default: ) | System/Certificates 中列出的证书名称，用于对远端进行认证（验证数据包；无需私钥）。如果未指定 remote-certificate，则使用从远端对端收到的证书，并将其与证书菜单中的 CA 进行核对。必须在证书存储中导入正确的 CA。如果指定了 remote-certificate 和 match-by=certificate，则只会匹配特定的客户端证书。适用于使用数字签名认证方法（auth-method=digital-signature）的情况。 |
| **remote-id** (*auto \| fqdn \| user-fqdn \| key-id \| ignore*; Default: **auto**) | 此参数控制期望从远端对端收到什么 ID 值。请注意，除 ignore 外，所有类型都会使用收到的证书验证远端对端的 ID。如果对端将其证书名称作为 ID 发送，则会将该 ID 与证书进行核对；否则将 ID 与主题备用名称进行核对。<ul><li>auto：接受所有 ID；</li><li>address：使用 IP 地址作为 ID；</li><li>dn：ASN.1 X.500 可分辨名称的二进制可分辨编码规则（DER）编码；</li><li>fqdn：完全限定域名。仅支持 IKEv2；</li><li>user fqdn：完全限定用户名字符串，例如“<a href="mailto:user@domain.com" target="_blank" rel="noopener noreferrer">user@domain.com</a>”。仅支持 IKEv2；</li><li>key-id：用于该身份的特定密钥 ID。仅支持 IKEv2；</li><li>ignore：不使用证书验证收到的 ID（危险）。</li></ul> * 通配符密钥 ID 匹配<strong>不受支持</strong>，例如 remote-id="key-id:CN=*.domain.com" |
| **remote-key** (*string*; Default: ) | keys 菜单中的公钥名称。适用于使用 RSA 密钥认证方法（auth-method=rsa-key）的情况。 |
| **secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 密钥字符串。如果以 '0x' 开头，则将其解析为十六进制值。适用于使用预共享密钥认证方法（auth-method=pre-shared-key 或 auth-method=pre-shared-key-xauth）的情况。 |
| **username** (*string*; Default: ) | XAuth 或 EAP 用户名。适用于使用带 XAuth 的预共享密钥认证方法（auth-method=pre-shared-key-xauth）或 EAP（auth-method=eap）的情况。 |

### 只读属性 {#read-only-properties-4}

| 属性 | 说明 |
| :-- | :-- |
| **dynamic** (*yes \| no*) | 该条目是否由其他服务（例如 L2TP）动态添加。 |

## 活跃对等端 {#active-peers}

此菜单提供有关当前已建立第 1 阶段连接的远程对等体的各种统计信息。

### 只读属性 {#read-only-properties-5}

| 属性 | 描述 |
| :-- | :-- |
| **dynamic-address** (*ip/ipv6 address*) | 由模式配置动态分配的 IP 地址 |
| **last-seen** (*time*) | 自该对等体上次收到消息以来的时长。 |
| **local-address** (*ip/ipv6 address*) | 此对等体使用的路由器本地地址。 |
| **natt-peer** (*yes \| no*) | 此对等体是否使用 NAT-T。 |
| **ph2-total** (*integer*) | 活动 IPsec 安全关联的总数。 |
| **remote-address** (*ip/ipv6 address*) | 远程对等体的 ip/ipv6 地址。 |
| **responder** (*yes \| no*) | 连接是否由远程对等体发起。 |
| **rx-bytes** (*integer*) | 从此对等体接收的总字节数。 |
| **rx-packets** (*integer*) | 从此对等体接收的总数据包数。 |
| **side** (*initiator \| responder*) | 显示哪一侧发起了阶段 1 协商。 |
| **state** (*string*) | 与对等体进行阶段 1 协商的状态。例如，当阶段 1 和阶段 2 完成协商后，将显示“established”状态。 |
| **tx-bytes** (*integer*) | 向此对等体发送的总字节数。 |
| **tx-packets** (*integer*) | 向此对等体发送的总数据包数。 |
| **uptime** (*time*) | 对等体处于已建立状态的时长。 |

### 命令 {#commands}

| 属性 | 描述 |
| :-- | :-- |
| **kill-connections** () | 手动断开所有远程对等体。 |

## 模式配置 {#mode-configs}

ISAKMP 和 IKEv2 的配置属性在此菜单中配置。

### 属性 {#properties-6}

| 属性 | 描述 |
| :-- | :-- |
| **address** (*none \| string*; Default: ) | 用于发起方的单个 IP 地址，而不是指定整个地址池。 |
| **address-pool** (*none \| string*; Default: ) | 地址池的名称；启用 mode-config 时，响应方将尝试从该地址池分配地址。 |
| **address-prefix-length** (*integer [1..32]*; Default: ) | 从地址池分配的地址的前缀长度（子网掩码）。 |
| **comment** (*string*; Default: ) |  |
| **name** (*string*; Default: ) |  |
| **responder** (*yes \| no*; Default: **no**) | 指定该配置将作为发起方（客户端）还是响应方（服务器）工作。发起方将从响应方请求 mode-config 参数。 |
| **split-dns** (*list of DNS names*; Default: ) | 将使用 system-dns=yes 或 static-dns= 设置解析的 DNS 名称列表。 |
| **split-include** (*list of IP prefix*; Default: ) | 以 CIDR 格式表示的子网列表，这些子网将通过隧道传输。子网将使用 CISCO UNITY 扩展发送给对端。远程对端将创建特定的动态策略。 |
| **src-address-list** (*address list*; Default: ) | 指定地址列表将生成动态源 NAT 规则。该参数仅在 responder=no 时可用。使用 NAT 的 roadWarrior 客户端 |
| **static-dns** (*list of IP*; Default: ) | 手动指定要发送给客户端的 DNS 服务器 IP 地址。 |
| **system-dns** (*yes \| no*; Default: ) | 启用该选项后，DNS 地址将从 `/ip/dns` 获取。 |

### 只读属性 {#read-only-properties-6}

| 属性 | 说明 |
| :-- | :-- |
| **default** (*yes \| no*) | 是否为系统默认条目。 |

:::warning
并非所有 IKE 实现都支持 split-include 选项提供的多个拆分网络。

**警告：** 如果 RouterOS 客户端是发起方，它将始终发送 CISCO UNITY 扩展，而 RouterOS 从该扩展中仅支持 split-include。

Cisco Unity Split DNS（属性类型 28675）和 RFC8598（属性类型 25）这两个属性均受支持，ROS 会响应这些属性，但仅作为响应方。

**警告：** 不能同时使用 system-dns 和 static-dns；ROS 只能使用一个 DNS。
:::

## 已安装的 SA {#installed-sas}

该菜单提供已安装的安全关联的信息，包括密钥。

### 只读属性 {#read-only-properties-7}

| 属性 | 说明 |
| :-- | :-- |
| **AH** (*yes \| no*) | 此 SA 是否使用 AH 协议。 |
| **ESP** (*yes \| no*) | 此 SA 是否使用 ESP 协议。 |
| **add-lifetime** (*time/time*) | SA 的附加生命周期，格式为 soft/hard：<ul><li>soft：在此时段后，IKE 将尝试建立新的 SA；</li><li>hard：在此时段后，SA 将被删除。</li></ul> |
| **addtime** (*time*) | 添加此 SA 的日期和时间。 |
| **auth-algorithm** (*md5 \| null \| sha1 \| ...*) | 当前使用的认证算法。 |
| **auth-key** (*string*) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 使用的认证密钥。 |
| **current-bytes** (*64-bit integer*) | 此 SA 已处理的字节数。 |
| **dst-address** (*IP*) | 此 SA 的目标地址。 |
| **enc-algorithm** (*des \| 3des \| aes-cbc \| ...*) | 当前使用的加密算法。 |
| **enc-key** (*string*) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 使用的加密密钥。 |
| **enc-key-size** (*number*) | 使用的加密密钥长度。 |
| **expires-in** (*time*) | 距重新生成密钥的剩余时间。 |
| **hw-aead** (*yes \| no*) | 此 SA 是否启用硬件加速。 |
| **replay** (*integer*) | 重放窗口的大小（以数据包计）。 |
| **spi** (*string*) | 安全参数索引（SPI）标识标签。 |
| **src-address** (*IP*) | 此 SA 的源地址。 |
| **state** (*string*) | 显示 SA 的当前状态（“mature”、“dying”等）。 |

### 命令 {#commands-1}

| 属性 | 说明 |
| :-- | :-- |
| **flush** () | 手动删除所有已安装的安全关联。 |

## Keys

此菜单列出所有已导入的、可用于对等端身份验证的公钥和私钥。该菜单提供若干用于处理密钥的命令。

### 属性 {#properties-7}

| 属性 | 描述 |
| :-- | :-- |
| **name** (*string*; Default: ) |  |

### 只读属性 {#read-only-properties-8}

| 属性 | 描述 |
| :-- | :-- |
| **key-size** (*1024 \| 2048 \| 4096*) | 该密钥的大小。 |
| **private-key** (*yes \| no*) | 是否为私钥。 |
| **rsa** (*yes \| no*) | 是否为 RSA 密钥。 |

### 命令 {#commands-2}

| 属性 | 说明 |
| :-- | :-- |
| **export-pub-key** (*file-name; key*) | 从现有的私钥中导出公钥到文件。 |
| **generate-key** (*key-size; name*) | 生成私钥。需要两个参数：新生成密钥的名称和密钥长度 1024、2048 和 4096。 |
| **import** (*file-name; name*) | 从文件导入密钥。 |

## 设置 {#settings}

| 属性 | 描述 |
| :-- | :-- |
| **accounting**（*yes \| no*；默认：） | 是否向 RADIUS 服务器发送 RADIUS 计费请求。在使用 EAP Radius（auth-method=eap-radius）或带 XAuth 认证方式的预共享密钥（auth-method=pre-shared-key-xauth）时适用。 |
| **interim-update**（*time*；默认：） | 连续两次 RADIUS 计费临时更新之间的间隔。必须启用计费。 |
| **xauth-use-radius**（*yes \| no*；默认：） | 是否为 XAuth 用户使用 RADIUS 客户端。该属性仅适用于使用 **IKEv1** 交换模式的对等体。 |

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

目前，只有源地址为 192.168.77.254/32 的数据包才会匹配 IPsec 策略。为使本地网络能够访问远程子网，需要将本地主机的源地址改为动态分配的 mode config IP 地址。可以动态生成源 NAT 规则。具体做法是创建一个新的地址列表，其中包含需要应用该 NAT 规则的所有本地网络。在本例中为 192.168.88.0/24。

```ros
/ip/firewall/address-list/add address=192.168.88.0/24 list=local-RW
```

在 mode-config initiator 配置中指定该地址列表后，系统将动态生成一组源 NAT 规则。

```ros
/ip/ipsec/mode-config/set [ find name="request-only" ] src-address-list=local-RW
```

IPsec 隧道建立后，可以看到为每个网络动态创建的源 NAT 规则。现在 192.168.88.0/24 中的每台主机都能访问 Office 的内部资源。

```ros
[admin@mikrotik] > ip firewall nat print 
Flags: X - disabled, I - invalid, D - dynamic 
0 D ;;; ipsec mode-config
chain=srcnat action=src-nat to-addresses=192.168.77.254 dst-address=192.168.55.0/24 src-address-list=local-RW

1 D ;;; ipsec mode-config
chain=srcnat action=src-nat to-addresses=192.168.77.254 dst-address=10.5.8.0/24 src-address-list=local-RW
```

### 仅允许 IPsec 封装的流量 {#allow-only-ipsec-encapsulated-traffic}

在某些场景中，出于安全原因，如果传入/传出数据包未加密，您可能希望丢弃来自/发往特定网络的访问。例如，在 L2TP/IPsec 部署中，可丢弃未加密的 L2TP 连接尝试。

有以下几种方式可以实现：

- 在防火墙中使用 IPsec 策略匹配器。
- 使用通用 IPsec 策略，将 action 设置为 **drop** 并降低优先级（可用于动态策略生成的 Road Warrior 场景）。
- 在 mangle 中设置 DSCP 或优先级，并在解封装后于防火墙中匹配相同的值。

#### IPsec 策略匹配器 {#ipsec-policy-matcher}

设置 IPsec policy matcher，使其接受与任一 IPsec policy 匹配的所有数据包，并丢弃其余数据包：

```ros
add chain=input comment="ipsec policy matcher" in-interface=WAN ipsec-policy=in,ipsec
add action=drop chain=input comment="drop all" in-interface=WAN log=yes
```

IPsec policy matcher 接受两个参数：**direction、policy**。这里使用了 incoming 方向和 IPsec policy。IPsec policy 选项允许在解封装后检查数据包，因此，例如，如果只想允许来自特定源地址的 GRE 封装数据包并丢弃其余数据包，可以设置以下规则：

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

此方法的诀窍在于添加一条动作为 drop 的默认策略。假设在公网地址 1.1.1.1 上运行 L2TP/IPsec 服务器，并希望丢弃所有未加密的 L2TP：

```ros
/ip/ipsec/policy
add src-address=1.1.1.1 dst-address=0.0.0.0/0 sa-src-address=1.1.1.1 protocol=udp src-port=1701 tunnel=yes action=discard
```

这样，路由器便会丢弃所有未加密的 L2TP 入站流量；但在 L2TP/IPsec 连接成功后，会创建一条优先级高于默认静态规则的动态策略，匹配该动态规则的数据包即可被转发。

:::warning
策略顺序很重要！为使此方法生效，请确保静态 drop 策略位于动态策略下方。如有必要，请将其移至策略模板下方。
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

IPsec 与 RouterOS 中的其他服务一样，无论 Peer 配置中使用了哪个 local-address 参数，都使用主路由表。必须为 IKE 和 IPsec 流量都添加路由标记。

以下示例包含两条默认路由：一条位于主路由表，另一条位于 “backup” 路由表。此时需要使用备份链路承载 IPsec 站点到站点隧道。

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

目前，日志中会出现“phase1 negotiation failed due to time up”错误。这是因为 IPsec 尝试使用主路由表并携带错误的源地址连接远端对等体。需要使用 Mangle 标记 UDP/500、UDP/4500 和 ipsec-esp 数据包：

```ros
/ip/firewall/mangle
add action=mark-connection chain=output connection-mark=no-mark dst-address=10.155.130.136 dst-port=500,4500 new-connection-mark=ipsec passthrough=yes protocol=udp
add action=mark-connection chain=output connection-mark=no-mark dst-address=10.155.130.136 new-connection-mark=ipsec passthrough=yes protocol=ipsec-esp
add action=mark-routing chain=output connection-mark=ipsec new-routing-mark=backup passthrough=no
```

#### 多个 IP 地址共用同一路由表 {#using-the-same-routing-table-with-multiple-ip-addresses}

请看以下示例。公网接口上存在同一子网的多个 IP 地址。Masquerade 规则配置在 out-interface 上。此时需要显式使用其中一个 IP 地址。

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

目前，阶段 1 连接使用的源地址与我们指定的不同，并且日志中会出现 “phase1 negotiation failed due to time up” 错误。这是因为 masquerade 正在更改该连接的源地址，使其与已连接路由的 pref-src 地址匹配。解决方法是将来自公网 IP 地址的连接排除在 masquerade 之外。

```ros
/ip/firewall/nat
add action=accept chain=srcnat protocol=udp src-port=500,4500 place-before=0
```

## 应用示例 {#application-examples}

### 站点到站点 IPsec（IKEv1）隧道 {#site-to-site-ipsec-ikev1-tunnel}

以下图所示的设置为例。两台远程办公室路由器连接到互联网，办公室工作站位于 NAT 之后。每个办公室都有自己的本地子网：Office1 为 10.1.202.0/24，Office2 为 10.1.101.0/24。两个远程办公室都需要通过安全隧道连接到路由器后方的本地网络。

![](/img/e82d4ebd9d1188e7.webp)

#### **站点 1 配置** {#site-1-configuration}

首先，使用适合您需求的更强或更弱的加密参数，创建新的 Phase 1 profile 和 Phase 2 proposal 条目。建议为每个菜单创建单独的条目，以便这些条目对每个 peer 都是唯一的，以防将来需要调整任何设置。这些参数必须在各站点之间保持一致，否则连接将无法建立。

```ros
/ip/ipsec/profile
add dh-group=modp2048 enc-algorithm=aes-128 name=ike1-site2
/ip/ipsec/proposal
add enc-algorithms=aes-128-cbc name=ike1-site2 pfs-group=modp2048
```

接下来配置 peer。指定远程路由器的地址。该地址应可通过 UDP/500 和 UDP/4500 端口访问，因此请确保针对路由器防火墙采取适当的操作。指定此 peer 的名称以及新建的 profile。

```ros
/ip/ipsec/peer
add address=192.168.80.1/32 name=ike1-site2 profile=ike1-site2
```

下一步是创建 identity。对于基本的预共享密钥保护的隧道，除了 **强** secret 和此 identity 所适用的 peer 之外，没有太多需要设置的内容。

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

此时，如果尝试通过 IPsec 隧道发送流量，将无法正常工作；数据包会丢失。这是因为两台路由器都配置了 NAT 规则（masquerade），这些规则会在数据包加密前修改源地址。由于源地址与策略配置中指定的地址不匹配，路由器无法加密该数据包。详情请参阅 IPsec 数据包流示例。

要解决此问题，需要在 IP/Firewall/NAT 中设置一条 bypass 规则。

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

旁路规则必须放在所有其他 NAT 规则的最前面，这一点非常重要。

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

本示例说明：当一个或两个站点都没有静态 IP 地址时，如何在两台 RouterOS 设备之间建立安全且加密的 GRE 隧道。在进行此配置之前，需要为其中一台将充当响应方（服务器）的设备分配 DNS 名称。为简单起见，这里使用 RouterOS 内置的 DDNS 服务 IP/Cloud。

![](/img/a4224852afe39ede.webp)

#### 站点 1（服务器）配置 {#site-1-server-configuration}

这是将监听传入连接并充当响应方的一端。我们将使用 mode config 为第二个站点提供 IP 地址，但首先请创建一个 loopback（空白）网桥，并为其分配一个稍后用于建立 GRE 隧道的 IP 地址。

```ros
/interface/bridge 
add name=loopback
/ip/address
add address=192.168.99.1 interface=loopback
```

继续配置 IPsec，首先创建新的 Phase 1 配置文件和 Phase 2 提议条目，并使用适合您需求的更强或更弱的加密参数。请注意，此配置示例将监听所有传入的 IKEv2 请求，这意味着该配置文件的设置将与其他所有配置（例如 RoadWarrior）共享。

```ros
/ip/ipsec/profile
add dh-group=ecp256,modp2048,modp1024 enc-algorithm=aes-256,aes-192,aes-128 name=ike2
/ip/ipsec/proposal
add auth-algorithms=null enc-algorithms=aes-128-gcm name=ike2-gre pfs-group=none
```

接下来，创建一个包含 responder=yes 的新 mode config 条目。这将为另一个站点提供 IP 配置，并为策略生成提供主机（loopback 地址）。

```ros
/ip/ipsec/mode-config
add address=192.168.99.2 address-prefix-length=32 name=ike2-gre split-include=192.168.99.1/32 system-dns=no
```

建议创建一个新的策略组，以将此配置与任何现有或将来的 IPsec 配置分开。

```ros
/ip/ipsec/policy/group
add name=ike2-gre
```

现在设置新的策略模板，使其匹配远程对等体的新动态地址和环回地址。

```ros
/ip/ipsec/policy
add dst-address=192.168.99.2/32 group=ike2-gre proposal=ike2-gre src-address=192.168.99.1/32 template=yes
```

下一步是创建对等体配置，用于监听所有 IKEv2 请求。如果已有此类条目，可跳过此步骤。

```ros
/ip/ipsec/peer
add exchange-mode=ike2 name=ike2 passive=yes profile=ike2
```

最后，设置一个身份，通过使用特定密钥的 pre-shared-key 认证来匹配远程对等体。

```ros
/ip/ipsec/identity
add generate-policy=port-strict mode-config=ike2-gre peer=ike2 policy-template-group=ike2-gre secret=test
```

服务器端现已配置完成，并正在监听所有 IKEv2 请求。请确保防火墙未阻止 UDP/4500 端口。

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

与服务器配置类似，首先创建新的阶段 1 配置文件和阶段 2 提议配置。由于此站点将作为发起方，可以使用更具体的配置文件配置来控制具体使用哪些加密参数，只需确保这些参数与服务器端配置的参数有重叠即可。

```ros
/ip/ipsec/profile
add dh-group=ecp256 enc-algorithm=aes-256 name=ike2-gre
/ip/ipsec/proposal
add auth-algorithms=null enc-algorithms=aes-128-gcm name=ike2-gre pfs-group=none
```

接下来，创建一个新的 mode config 条目，并设置 responder=no。这样可以确保对端向服务器请求 IP 和 split-network 配置。

```ros
/ip/ipsec/mode-config
add name=ike2-gre responder=no
```

还建议创建一个新的策略组，将此配置与任何现有或将来的 IPsec 配置隔离开。

```ros
/ip/ipsec/policy/group
add name=ike2-gre
```

同样在客户端侧创建一个新的策略模板。

```ros
/ip/ipsec/policy
add dst-address=192.168.99.1/32 group=ike2-gre proposal=ike2-gre src-address=192.168.99.2/32 template=yes
```

接下来配置对端。现在可以在 address 参数下为服务器指定 DNS 名称。当然，也可以使用 IP 地址。

```ros
/ip/ipsec/peer
add address=n.mynetname.net exchange-mode=ike2 name=p1.ez profile=ike2-gre
```

最后，为新建的对等体创建身份。

```ros
/ip/ipsec/identity
add generate-policy=port-strict mode-config=ike2-gre peer=p1.ez policy-template-group=ike2-gre secret=test
```

如果一切操作正确，应会出现一条新的动态策略。

```ros
/ip/ipsec/policy/print 
Flags: T - template, X - disabled, D - dynamic, I - invalid, A - active, * - default 
0 T * group=default src-address=::/0 dst-address=::/0 protocol=all proposal=default template=yes

1 T group=ike2-gre src-address=192.168.99.2/32 dst-address=192.168.99.1/32 protocol=all proposal=ike2-gre template=yes

2 DA src-address=192.168.99.2/32 src-port=any dst-address=192.168.99.1/32 dst-port=any protocol=all action=encrypt level=unique ipsec-protocols=esp 
tunnel=yes sa-src-address=192.168.90.1 sa-dst-address=(current IP of n.mynetname.net) proposal=ike2-gre ph2-count=1 
```

现在两个站点之间已建立安全隧道，该隧道将加密 192.168.99.2 \<=> 192.168.99.1 地址之间的所有流量。可以使用这些地址创建 GRE 隧道。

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

在配置 IPsec 之前，需要先设置证书。可以使用单独的证书颁发机构来管理证书；但在本示例中，自签名证书是在 RouterOS 的 System/Certificates 菜单中生成的。要将各种设备连接到服务器，应满足一些证书要求：

- Common name 中应包含服务器的 IP 或 DNS 名称。
- SAN（subject alternative name）中应包含服务器的 IP 或 DNS 名称。
- EKU（extended key usage）需要包含 tls-server 和 tls-client。

综合考虑上述所有要求，生成 CA 和服务器证书：

```ros
/certificate
add common-name=ca name=ca
sign ca ca-crl-host=2.2.2.2
add common-name=2.2.2.2 subject-alt-name=IP:2.2.2.2 key-usage=tls-server name=server1
sign server1 ca=ca
```

现在路由器上已创建有效证书，接下来添加新的 Phase 1 profile 和 Phase 2 proposal 条目，并设置 pfs-group=none：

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

由于必须调整策略模板以仅允许特定的网络策略，建议创建单独的策略组和模板。

```ros
/ip/ipsec/policy/group
add name=ike2-policies
/ip/ipsec/policy
add dst-address=192.168.77.0/24 group=ike2-policies proposal=ike2 src-address=0.0.0.0/0 template=yes
```

创建一个新的 IPsec 对等体条目，用于监听所有传入的 IKEv2 请求。

```ros
/ip/ipsec/peer
add exchange-mode=ike2 name=ike2 passive=yes profile=ike2
```

##### Identity 配置 {#identity-configuration}

Identity 菜单允许匹配特定的远程对等体，并为每个对等体分配不同的配置。首先，创建一个默认 identity，使其接受所有对等体，但会使用对等体的证书验证其身份。

```ros
/ip/ipsec/identity
add auth-method=digital-signature certificate=server1 generate-policy=port-strict mode-config=ike2-conf peer=ike2 policy-template-group=ike2-policies
```

:::warning
如果对端的 ID（ID\_i）与其发送的证书不匹配，身份查找将失败。请参阅 identities 部分中的 remote-id。
:::

例如，需要为用户“A”分配不同的 mode config，该用户使用证书“rw-client1”向服务器验证自身身份。首先，请确保已创建新的 mode config，并已准备好将其应用到该特定用户。

```ros
/ip/ipsec/mode-config
add address=192.168.66.2 address-prefix-length=32 name=usr_A split-include=192.168.55.0/24 system-dns=no
```

使用 match-by=certificate 参数并通过 remote-certificate 指定其证书，即可为用户“A”应用此配置。

```ros
/ip/ipsec/identity
add auth-method=digital-signature certificate=server1 generate-policy=port-strict match-by=certificate mode-config=usr_A peer=ike2 policy-template-group=ike2-policies remote-certificate=rw-client1
```

##### （可选）拆分隧道配置 {#optional-split-tunnel-configuration}

拆分隧道是一种方法，允许 road warrior 客户端仅访问特定的受保护网络，同时根据其内部路由表发送其余流量（而不是通过隧道发送所有流量）。要配置拆分隧道，需要更改 mode config 参数。

例如，仅允许 road warrior 客户端访问 10.5.8.0/24 网络。

```ros
/ip/ipsec/mode-conf
set [find name="rw-conf"] split-include=10.5.8.0/24
```

也可以为客户端指定要使用的特定 DNS 服务器。默认使用 system-dns=yes，即发送路由器自身在 IP/DNS 中配置的 DNS 服务器。通过 static-dns 参数，可以强制客户端使用不同的 DNS 服务器。

```ros
/ip/ipsec/mode-conf
set [find name="rw-conf"] system-dns=no static-dns=10.5.8.1
```

虽然可以调整 IPsec 策略模板，仅允许 road warrior 客户端生成指向 split-include 参数所配置网络的策略，但这可能导致与不同厂商实现之间的兼容性问题（请参阅已知限制）。与其调整策略模板，不如在 IP/Firewall/Filter 中允许访问受保护网络，并丢弃其他所有流量。

```ros
/ip/firewall/filter
add action=drop chain=forward src-address=192.168.77.0/24 dst-address=!10.5.8.0/24
```

:::warning
分离网络并非安全措施。客户端（发起方）仍可请求不同的 Phase 2 流量选择器。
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

通常，PKCS12 捆绑包中还包含 CA 证书，但某些厂商可能不会安装该 CA，因此必须使用 PEM 格式单独导出自签名 CA 证书。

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

- Windows 始终会忽略通过 split-include 接收的网络，并请求目标为 0.0.0.0/0（TSr）的策略。生成 IPsec-SA 时，Windows 会请求 DHCP option 249，RouterOS 将自动以已配置的 split-include 网络进行响应。

- Apple macOS 和 iOS 均只接受第一个 split-include 网络。

- 仅当使用 0.0.0.0/0 split-include 时，Apple macOS 和 iOS 才会使用 system-dns 和 static-dns 参数中的 DNS 服务器。

- 尽管某些实现可在阶段 2 使用不同的 PFS 组，但建议在 proposals 下使用 pfs-group=none，以避免任何兼容性问题。

#### RouterOS 客户端配置 {#routeros-client-configuration}

在 RouterOS 中导入 PKCS12 格式的证书。

```ros
/certificate/import file-name=cert_export_RouterOS_client.p12 passphrase=1234567890
```

此时 Certificate 菜单中应当已有自签名 CA 证书和客户端证书。查看客户端证书的名称。

```ros
/certificate/print
```

**cert\_export\_RouterOS\_client.p12\_0** 即为客户端证书。

建议单独创建 Phase 1 profile 和 Phase 2 proposal 配置，以免干扰任何现有的 IPsec 配置。

```ros
/ip/ipsec/profile
add name=ike2-rw
/ip/ipsec/proposal
add name=ike2-rw pfs-group=none
```

虽然可以使用默认策略模板生成策略，但建议创建新的策略组和模板，以将此配置与其他任何 IPsec 配置隔离开来。

```ros
/ip/ipsec/policy/group
add name=ike2-rw
/ip/ipsec/policy
add group=ike2-rw proposal=ike2-rw template=yes
```

创建一个新的 mode config 条目，设置 responder=no，用于从服务器请求配置参数。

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

查看生成的动态策略可以发现，只有源地址为特定地址（由 mode config 获取）的流量才会通过隧道发送。但在大多数情况下，路由器需要让特定设备或网络的流量通过隧道转发。此时，可以使用源 NAT 将数据包的源地址转换为与 mode config 地址一致。由于 mode config 地址是动态的，因此无法创建静态的源 NAT 规则。在 RouterOS 中，可以为 mode config 客户端生成动态的源 NAT 规则。

![](/img/f2c4abd8b00ecd03.webp)

例如，路由器后方有一个本地网络 192.168.88.0/24，我们希望该网络的所有流量都通过隧道发送。首先，需要新建一个 IP/Firewall/Address list，并将本地网络加入其中。

```ros
/ip/firewall/address-list
add address=192.168.88.0/24 list=local
```

完成后，即可将新建的 IP/Firewall/Address list 指定给 mode config 配置。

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

在 Windows 计算机上打开 PKCS12 格式的证书文件。按照说明安装证书。确保选择 Local Machine 存储位置。![](/img/7f0720a59f02c365.webp) 现在可以转到 Network and Internet settings -> VPN 并添加新配置。填写 Connection name、Server name 或 address 参数。在 VPN type 下选择 IKEv2。完成后，需要选择“Use machine certificates”。可以在 Network and Sharing Center 中单击该 VPN 连接的 Properties 菜单来完成。该设置位于 Security 选项卡下。

![](/img/d60e9d2292526217.webp)

目前，Windows 10 兼容以下第 1 阶段（配置文件）和第 2 阶段（提议）提议集：

| 阶段 1 |  |  |
| :-- | :-- | :-- |
| 哈希算法 | 加密算法 | DH 组 |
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
| 哈希算法 | 加密算法 | PFS 组 |
| SHA1 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |
| SHA1 | DES | none |
| SHA1 | none | none |

#### macOS 客户端配置 {#macos-client-configuration}

在 macOS 计算机上打开 PKCS12 格式的证书文件，并将证书安装到“System”钥匙串中。由于 CA 证书为自签名证书，必须手动将其标记为受信任。在 macOS 的 Keychain Access 应用中，于“System”标签页下找到该证书，并将其标记为“Always Trust”。

![](/img/ae8f9610163925e0.webp)

现在，前往 System Preferences -> Network，然后单击 + 按钮添加新配置。选择 Interface: VPN、VPN Type: IKEv2，并为连接命名。Remote ID 必须设置为服务器证书的 common-name 或 subjAltName。Local ID 可以留空。在 Authentication Settings 下选择 None，并选择客户端证书。现在可以测试连通性。

![](/img/98ab138f5ea6d75a.webp)

目前，macOS 兼容以下阶段 1（配置文件）和阶段 2（提议）提议集：

| 阶段 1 |  |  |
| :-- | :-- | :-- |
| 哈希算法 | 加密算法 | DH 组 |
| SHA256 | AES-256-CBC | modp2048 |
| SHA256 | AES-256-CBC | ecp256 |
| SHA256 | AES-256-CBC | modp1536 |
| SHA1 | AES-128-CBC | modp1024 |
| SHA1 | 3DES | modp1024 |

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| 哈希算法 | 加密算法 | PFS 组 |
| SHA256 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |

#### iOS 客户端配置 {#ios-client-configuration}

通常，PKCS12 捆绑包中还包含一个 CA 证书，但 iOS 不会安装该 CA，因此必须使用 PEM 格式单独安装自签名 CA 证书。在 iOS 设备上打开这些文件，并按照说明安装这两个证书。必须在 iOS 设备上将自签名 CA 证书标记为受信任。此操作可在 Settings -> General -> About -> Certificate Trust Settings 菜单中完成。完成后，请在 Settings -> General -> Profiles 菜单下检查这两个证书是否都标记为“verified”。

![](/img/b5ea33be6cc87db1.webp)

现在可以进入 Settings -> General -> VPN 菜单并添加新配置。Remote ID 必须设置为等于服务器证书的 common-name 或 subjAltName。Local ID 可以留空。

![](/img/a0ba071bd82f918b.webp)

目前，iOS 兼容以下 Phase 1（profiles）和 Phase 2（proposals）提议集：

| 阶段 1 |  |  |
| :-- | :-- | :-- |
| 哈希算法 | 加密算法 | DH 组 |
| SHA256 | AES-256-CBC | modp2048 |
| SHA256 | AES-256-CBC | ecp256 |
| SHA256 | AES-256-CBC | modp1536 |
| SHA1 | AES-128-CBC | modp1024 |
| SHA1 | 3DES | modp1024 |

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| 哈希算法 | 加密算法 | PFS 组 |
| SHA256 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |

:::warning
如果通过 WiFi 连接 VPN，iOS 设备可能会进入睡眠模式并断开与网络的连接。
:::

#### Android（strongSwan）客户端配置 {#android-strongswan-client-configuration}

目前，Android 原生并不支持 IKEv2，但可以使用 Google Play Store 中的 strongSwan，为 Android 带来 IKEv2 支持。strongSwan 接受 PKCS12 格式的证书，因此在 strongSwan 中建立 VPN 连接之前，请先将 PKCS12 证书包下载到 Android 设备上。完成后，在 strongSwan 中新建 VPN 配置文件，输入服务器 IP，并选择“IKEv2 Certificate”作为 VPN Type。选择用户证书时，点击 Install，并按照证书提取流程指定 PKCS12 证书包。保存配置文件，然后点击该 VPN 配置文件测试连接。

![](/img/f1154362a91b750c.webp)

勾选“Show advanced settings”复选框，即可在 strongSwan 中自定义加密设置。目前，strongSwan 默认兼容以下阶段 1（profiles）和阶段 2（proposals）提议集：

| 阶段 1 |  |  |
| :-- | :-- | :-- |
| 哈希算法 | 加密算法 | DH 组 |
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

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| 哈希算法 | 加密算法 | PFS 组 |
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

本示例说明如何在连接到 Internet 的设备（Road Warrior 客户端）与运行 RouterOS、充当 IKEv2 服务器和 User Manager 的设备之间建立安全的 IPsec 连接。User Manager 也可以运行在网络中的独立设备上，但本示例将 User Manager 和 IKEv2 服务器配置在同一台设备（Office）上。

![](/img/15261a1aca9285d4.webp)

#### RouterOS 服务器配置 {#routeros-server-configuration-1}

##### 前提条件 {#requirements}

要使此设置正常工作，路由器需要满足以下几个前提条件：

1. 路由器的 IP 地址应具有有效的公共 DNS 记录，可通过 IP Cloud 实现。
2. 路由器应可通过互联网上的 TCP/80 端口访问；如果服务器位于 NAT 之后，则应配置端口转发。
3. 路由器上应安装 User Manager 软件包。

##### 生成 Let's Encrypt 证书 {#generating-lets-encrypt-certificate}

在 EAP-MSCHAPv2 认证过程中，必须进行 TLS 握手，这意味着服务器必须拥有客户端可验证的证书。为简化此步骤，将使用 Let's Encrypt 证书，大多数操作系统无需用户干预即可验证该证书。要生成证书，只需在 Certificates 菜单下启用 SSL 证书即可。默认情况下，该命令使用 IP Cloud 提供的动态 DNS 记录，但也可以指定自定义 DNS 名称。请注意，该 DNS 记录应指向路由器。

```ros
/certificate/enable-ssl-certificate
```

如果证书生成成功，你应能在 Certificates 菜单下看到已安装的 Let's Encrypt 证书。

```ros
/certificate/print detail where name~"letsencrypt"
```

##### 配置 User Manager {#configuring-user-manager}

首先，允许从 localhost（即路由器本身）接收 RADIUS 请求：

```ros
/user-manager/router
add address=127.0.0.1 comment=localhost name=local shared-secret=test
```

启用 User Manager，并指定用于认证用户的 Let's Encrypt 证书（将证书名称替换为你设备上已安装的证书）。

```ros
/user-manager
set certificate="letsencrypt_2021-04-09T07:10:55Z" enabled=yes
```

最后，添加用户及其凭据，客户端将使用这些凭据向服务器进行身份验证。

```ros
/user-manager/user
add name=user1 password=password
```

##### 配置 RADIUS 客户端 {#configuring-radius-client}

要使路由器使用 RADIUS 服务器进行用户身份验证，必须添加新的 RADIUS 客户端，并使其共享密钥与已在 User Manager 上配置的共享密钥相同。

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

由于必须调整策略模板，使其仅允许特定的网络策略，建议创建单独的策略组和模板。

```ros
/ip/ipsec/policy/group
add name=ike2-policies
/ip/ipsec/policy
add dst-address=192.168.77.0/24 group=ike2-policies proposal=ike2 src-address=0.0.0.0/0 template=yes
```

创建新的 IPsec 对等体条目，用于监听所有传入的 IKEv2 请求。

```ros
/ip/ipsec/peer
add exchange-mode=ike2 name=ike2 passive=yes profile=ike2
```

最后，创建一个新的 IPsec 身份条目，用于匹配所有尝试使用 EAP 认证的客户端。请注意，必须指定生成的 Let's Encrypt 证书。

```ros
/ip/ipsec/identity
add auth-method=eap-radius certificate="letsencrypt_2021-04-09T07:10:55Z" generate-policy=port-strict mode-config=ike2-conf peer=ike2 \
policy-template-group=ike2-policies
```

##### （可选）拆分隧道配置 {#optional-split-tunnel-configuration-1}

拆分隧道是一种方法，允许远程接入客户端仅访问特定的受保护网络，同时根据其内部路由表发送其余流量（而不是通过隧道发送所有流量）。要配置拆分隧道，需要更改 mode config 参数。

例如，我们将仅允许远程接入客户端访问 10.5.8.0/24 网络。

```ros
/ip/ipsec/mode-conf
set [find name="rw-conf"] split-include=10.5.8.0/24
```

也可以向客户端发送指定的 DNS 服务器供其使用。默认使用 system-dns=yes，即发送路由器自身在 IP/DNS 中配置的 DNS 服务器。通过 static-dns 参数，可以强制客户端使用其他 DNS 服务器。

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

要跟踪每个用户的上线时长以及下载和上传统计信息，可以使用 RADIUS 计费。默认情况下，IPsec 已启用 RADIUS 计费，但建议配置 Interim Update 定时器，以便定期向 RADIUS 服务器发送统计信息。如果路由器需要处理大量并发会话，建议增大更新定时器的值，以避免 CPU 占用升高。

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

use-ipsec 设置为 **required**，以确保只接受经 IPsec 封装的 L2TP 连接。

其作用是启用 L2TP 服务器，并使用指定的密钥创建动态 IPsec 对等体。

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

它将自动创建动态的 IPsec 对等体和策略配置。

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

对等体之间存在通信问题。可能的原因包括：Phase 1 IP 地址配置错误；防火墙阻止 UDP 端口 500 和 4500；对等体之间的 NAT 未正确转换 IPsec 协商数据包。当 local-address 参数使用不当时，也会出现此错误消息。更多信息可在此处获取。

#### 隧道上出现随机丢包或连接非常缓慢，启用数据包嗅探器/Torch 后问题就解决了？ {#random-packet-drops-or-connections-over-the-tunnel-are-very-slow-enabling-packet-sniffertorch-fixes-the-problem}

问题在于，数据包在封装前会被发送到 Fasttrack/FastPath，从而绕过 IPsec 策略检查。解决方法是将需要封装/解封装的数据流量从 Fasttrack 中排除。

#### 如何启用 ike2？ {#how-to-enable-ike2}

对于基本配置，启用 ike2 非常简单。只需在 peer 设置中将 exchange-mode 改为 ike2。

#### fatal NO-PROPOSAL-CHOSEN notify 消息？ {#fatal-no-proposal-chosen-notify-message}

远程对端发送了一条 notify，表示其无法接受所提议的算法。要查明问题的确切原因，请查看远程对端的调试日志或配置，并确认客户端和服务器使用相同的算法集合。

#### 我只能单向 ping 通？ {#i-can-ping-only-in-one-direction}

此类情况下的典型问题是防火墙规则过于严格：防火墙规则只允许在一个方向上建立新连接。解决方法是重新检查防火墙规则，或显式接受所有需要封装/解封装的流量。

#### 能否仅允许加密流量？ {#can-i-allow-only-encrypted-traffic}

可以，请参阅“仅允许 IPsec 封装的流量”示例。

#### 在 StrongSwan 上启用 IKEv2 REAUTH 后出现错误 'initiator did not reauthenticate as requested' {#i-enable-ikev2-reauth-on-strongswan-and-got-the-error-initiator-did-not-reauthenticate-as-requested}

RouterOS 不支持 rfc4478，必须在 StrongSwan 上禁用 reauth。
