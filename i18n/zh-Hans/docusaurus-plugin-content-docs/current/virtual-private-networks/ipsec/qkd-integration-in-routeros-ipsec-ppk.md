---
sidebar_key: "virtual-private-networks/ipsec/qkd-integration-in-routeros-ipsec-ppk"
sidebar_position: 8
title: "RouterOS IPsec 中的 QKD 集成（PPK）"
description: "本页介绍 RouterOS IPsec 的后量子预共享密钥（PPK）功能，详细说明其与量子密钥分发（QKD）的集成、支持的密钥来源（static、PSK、QKD）、安全建议，以及双设备配置示例。"
tags:
  - 'ipsec'
  - 'qkd'
  - 'ppk'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipsec/qkd-integration-in-routeros-ipsec-ppk
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "RouterOS IPsec 中的 QKD 集成（PPK）"
---

## 1. 简介 {#1-introduction}

本手册介绍 RouterOS IPsec 中的后量子预共享密钥（Post-Quantum Pre-shared Key，RFC9867）功能，以及该功能与量子密钥分发（Quantum Key Distribution，QKD）的集成。

PPK 使用动态分发或静态配置的密钥，提供抵御量子攻击的前向安全性。所有 PPK 类型（静态、PSK、QKD）都适用 RFC 8784 的建议：密钥应至少具有 256 位熵，以提供约 128 位的后量子安全性。

RouterOS 支持三种 PPK 来源：

- 静态 PPK：手动为每个对端配置的密钥。
- PSK（预共享密钥）：一次性生成的密钥，可选择仅用于初始 IKE SA。
- QKD：从 QKD 服务器动态分发的密钥。

动态密钥（PSK/QKD）使用后会被消耗并失效。静态密钥可跨会话保持有效，但重复使用时安全性较低。

## ![Diagram of key exchange between Site A and Site B using SAE, KME and a QKD link](/img/7ff77fcd732d67a5.webp)

## 2. 概念 {#2-concepts}

- **PPK（后量子预共享密钥）：** 在 IKE 协商期间共享的额外密钥，用于抵御量子攻击。
- **QKD：** 基于量子的密钥分发，通过密钥管理实体（KME）提供新的对称密钥。

### IKE SA 与 ESP SA {#ike-sa-vs-esp-sa}

- IKE SA：控制隧道协商。
- ESP SA：承载加密的用户数据。

### 静态密钥与动态密钥 {#static-vs-dynamic-keys}

- 动态：临时 PSK 或由 QKD 分发的密钥，使用一次后即丢弃。
- 静态：按对等体手动设置，跨会话持久保留。

### 2.1 RouterOS PPK 来源 {#21-routeros-ppk-sources}

| PPK 来源 | 描述 |
| :-- | :-- |
| 静态 | 持久化、手动配置的密钥。 |
| PSK | 一次性动态生成的预共享密钥。可选择仅将其用于初始 IKE SA（`psk-ike-initial`）。 |
| QKD | 从 QKD 服务器动态获取密钥，使用后即被消耗。 |

## 3. 安全建议 {#3-security-recommendations}

- 所有 PPK 密钥都应满足 RFC 8784 的建议：熵不少于 256 位。
- 静态 PPK 密钥在足够长时可提升抗量子保护，但重复使用会降低安全性。
- 动态密钥（PSK/QKD）为一次性使用，因此安全性更强。同步失败可能导致密钥失步。

## 4. 双设备设置概述 {#4-two-device-setup-overview}

本手册聚焦于两台设备的最小化配置：

| 角色 | 设备 | 功能 |
| :-- | :-- | :-- |
| 服务器 | RouterOS | 托管 IPsec 隧道；提供 QKD/PPK 密钥 |
| 客户端 | ROS/LibreSwan | 使用 QKD/PPK 连接到服务器 |

QKD 需要在每个站点有一个密钥管理实体（KME），QKD 链路连接两个 KME。每个路由器向本站点的 KME 请求密钥。在 KME 配置中，请求密钥的设备称为安全应用实体（SAE），因此每个路由器都有一个 SAE ID。

没有 QKD 设备时，使用一次性 PSK 或静态 PPK。

在使用默认防火墙的路由器上，先接受来自互联网的 IPsec 数据包，参见 [Allow IKE and ESP](./firewall-and-routing.md#allow-ike-and-esp)。默认配置中的 NAT 和 FastTrack 规则必须排除隧道流量，参见 [站点到站点隧道](./site-to-site.md#keep-nat-away-from-the-tunnel-traffic)。

## 5. 配置对象 {#5-configuration-objects}

### 5.1 证书 {#51-certificates}

QKD 需要：

- CA 证书（用于验证服务器）。
- SAE 客户端证书（用于向 QKD 服务器进行身份验证）。

从 KME 运营商获取文件并上传到路由器。服务器命令：

```ros
/certificate/import file-name=ca.crt.pem
/certificate/import file-name=sae-server.crt.pem name=sae-server
/certificate/import file-name=sae-server.key.pem name=sae-server
```

`name` 设置本页其他命令引用证书时使用的名称。客户端拥有自己的证书和密钥：使用 `name=sae-client` 导入它们。

### 5.2 QKD 密钥管理器 {#52-qkd-key-manager}

RouterOS 服务器可以作为 QKD 客户端。密钥服务器被配置为密钥材料的提供者：

```ros
/system/keymat-provider
add name=kme type=qkd key-size=256 qkd-address=10.2.3.4:8020 \
    qkd-cache-size=1 qkd-certificate=sae-server \
    qkd-kme-id=server-kme-id qkd-peer-sae-id=client-sae-id
```

- `key-size` 以比特为单位。
- `qkd-cache-size` 是路由器预先从 KME 获取的密钥数量。`print detail` 输出中的 `qkd-cache-state` 显示其中有多少可用。
- `qkd-kme-id` 用于验证 KME 的证书。如果未指定，则不验证 KME 身份。

所有参数请参阅 [CLI 参考](../../cli-reference/system/keymat-provider.md)。

### 5.3 配置文件与对等体 {#53-profiles-and-peers}

配置文件通过其名称引用提供程序：

```ros
/ip/ipsec/profile
add name=qkd-profile ppk=kme
/ip/ipsec/peer
add address=10.2.1.2 exchange-mode=ike2 name=peer-client \
    profile=qkd-profile
/ip/ipsec/identity
add peer=peer-client secret="Replace-With-A-Long-Random-Secret"
```

对等体使用 `secret` 相互认证，该值在两台设备上必须相同。PPK 在此基础上额外使用。

配置文件的 PPK 选项：

| 选项 | 描述 |
| :-- | :-- |
| no | PPK 已禁用。 |
| psk | 用于 IKE 和 ESP 重密钥的一次性 PSK。 |
| psk-ike-initial | 仅用于初始 IKE SA 的 PSK（从 `psk-ike-only` 重命名而来）。 |
| 提供程序名称 | 来自 `/system/keymat-provider` 中该条目的密钥，例如来自 QKD 服务器。 |

### 5.4 提案 / 策略 {#54-proposal--policy}

AES-GCM 自行对数据包进行认证，因此 `auth-algorithms` 必须为空。路由器会拒绝同时包含两者的提案。

```ros
/ip/ipsec/proposal
add name=qkd-proposal auth-algorithms="" enc-algorithms=aes-256-gcm \
    pfs-group=modp2048
/ip/ipsec/policy
add src-address=10.1.0.0/24 dst-address=10.2.0.0/24 peer=peer-client \
    proposal=qkd-proposal tunnel=yes
```

要检查隧道，请在两个网络之间发送流量并查看活动对等体。标志 `P` 表示该连接使用 PPK：

```ros
/ip/ipsec/active-peers/print
```

该标志不指示 PPK 的来源。`/system/keymat-provider/print detail` 输出中的 `qkd-total-keys-received` 统计从 KME 接收的密钥数量。

### 5.5 使用一次性 PSK 代替 QKD {#55-one-time-psks-instead-of-qkd}

在两台路由器上设置 profile 的 PPK 选项：

```ros
/ip/ipsec/profile/set qkd-profile ppk=psk
```

在一台路由器上生成密钥：

```ros
/ip/ipsec/key/psk/generate peer=peer-client count=10 size=256
```

- **peer** → 使用这些 PSK 的对端。
- **count** → 要生成的 PSK 数量。
- **size** → 每个密钥的大小，单位为字节而非比特，范围为 256 到 1024。

另一台路由器需要相同的密钥和相同的 ID。显示它们：

```ros
/ip/ipsec/key/psk/print detail show-sensitive
```

通过安全通道传输输出，并在另一台路由器上使用该处对端的名称添加每个密钥：

```ros
/ip/ipsec/key/psk/add peer=peer-server id="ID-Of-The-Key" \
    key="Value-Of-The-Key"
```

每个已使用的密钥会在两台路由器上删除。当没有剩余密钥时，新连接将失败，日志显示 `ppk: no psk available`，除非该对端具有静态 PPK。

### 5.6 静态 PPK 作为回退 {#56-static-ppk-as-a-fallback}

当 KME 无响应或没有一次性 PSK 可用时，使用静态 PPK。在两台路由器上设置相同的值：

```ros
/ip/ipsec/peer/set peer-client \
    ppk-secret="Replace-With-Another-Long-Random-Secret"
```

在客户端，对端为 `peer-server`。如果配置文件设置了 PPK 选项且没有任何密钥，则不会建立隧道。

## 6. 行为 {#6-behaviour}

- 动态密钥：从 `/ip/ipsec/key/psk/` 或 QKD 服务器拉取，使用一次后删除。
- 静态密钥：按对端配置，可重复使用。
- 一次性动态密钥提供最强保护，但需要同步。
- 静态回退在没有动态密钥可用时保持隧道工作，但应足够长（≥256 位熵）。
- PPK 用法可选地仅限制为 IKE SA（`psk-ike-initial`），以减少密钥消耗。

## 7. 调试与故障排查 {#7-debugging-and-troubleshooting}

如果 KME 无响应，日志会显示主题为 `ipsec` 的错误：

```text
2026-12-23 11:30:49 ipsec,error qkd error: timeout connecting
```

如需查看更多信息，启用 IPsec 调试日志：

```ros
/system/logging/add topics=ipsec,debug action=memory
```

:::warning
调试日志包含密钥。请勿共享，完成后移除日志规则。
:::

```ros
/system/logging/remove [find topics="ipsec,debug"]
```

如果密钥未被添加到缓存，请检查与 KME 的网络连通性、证书验证，以及 `qkd-kme-id` 和 `qkd-peer-sae-id` 配置是否正确。

## 8. 导出示例（双设备配置） {#8-example-export-two-device-setup}

先在两台路由器上导入证书。每台路由器都有其所在站点的 KME 地址。

### RouterOS 服务器 {#routeros-server}

```ros
/system/keymat-provider
add name=kme type=qkd key-size=256 qkd-address=10.2.3.4:8020 \
    qkd-cache-size=1 qkd-certificate=sae-server \
    qkd-kme-id=server-kme-id qkd-peer-sae-id=client-sae-id
/ip/ipsec/profile
add name=qkd-profile ppk=kme
/ip/ipsec/proposal
add name=qkd-proposal auth-algorithms="" enc-algorithms=aes-256-gcm \
    pfs-group=modp2048
/ip/ipsec/peer
add address=10.2.1.2 exchange-mode=ike2 name=peer-client \
    profile=qkd-profile
/ip/ipsec/identity
add peer=peer-client secret="Replace-With-A-Long-Random-Secret"
/ip/ipsec/policy
add src-address=10.1.0.0/24 dst-address=10.2.0.0/24 peer=peer-client \
    proposal=qkd-proposal tunnel=yes
```

### 客户端设备 {#client-device}

```ros
/system/keymat-provider
add name=kme type=qkd key-size=256 qkd-address=10.2.4.4:8020 \
    qkd-cache-size=1 qkd-certificate=sae-client \
    qkd-kme-id=client-kme-id qkd-peer-sae-id=server-sae-id
/ip/ipsec/profile
add name=qkd-profile ppk=kme
/ip/ipsec/proposal
add name=qkd-proposal auth-algorithms="" enc-algorithms=aes-256-gcm \
    pfs-group=modp2048
/ip/ipsec/peer
add address=10.2.1.1 exchange-mode=ike2 name=peer-server \
    profile=qkd-profile
/ip/ipsec/identity
add peer=peer-server secret="Replace-With-A-Long-Random-Secret"
/ip/ipsec/policy
add src-address=10.2.0.0/24 dst-address=10.1.0.0/24 peer=peer-server \
    proposal=qkd-proposal tunnel=yes
```

## 9. 参考资料 {#9-references}

- IETF 草案：IKEv2 Post-Quantum PPK：[https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-qr-alt/](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-qr-alt/)
- [https://datatracker.ietf.org/doc/html/rfc9867](https://datatracker.ietf.org/doc/html/rfc9867)

## 备注 {#notes}

### QKD 作为分发机制 {#qkd-as-a-distribution-mechanism}

- RouterOS 中的 QKD 本身并不是一种新的加密方法，而是一种**密钥分发机制**。
- 它通过**密钥管理实体（KME）**提供动态生成的密钥，双方对等体均可安全地获取这些密钥。

### 动态源与静态源 {#dynamic-vs-static-sources}

- *动态源*：由 QKD 分发的密钥，以及来自 `/ip/ipsec/key/psk/` 的一次性 PSK。
- *静态源*：按对等体配置的静态 PPK 密钥。
- 建议：为保障长期安全性，优先使用**动态密钥**；同时保留**静态备用密钥**，以防动态密钥耗尽时隧道中断。

### 安全指南（RFC 8784） {#security-guidelines-rfc-8784}

- 后量子预共享密钥应包含**至少 256 位熵**，以提供 128 位后量子安全性。
- 仅使用一个静态密钥来保护 IKE SA 是可行的，但重复使用时会带来风险。

### 运维注意事项 {#operational-considerations}

- **密钥耗尽**：在激进重密钥（IKE + ESP）过程中，一次性 PSK 会被快速消耗。QKD 通过持续提供新密钥避免此问题。
- **中心辐射型拓扑**：动态 PSK 需要对等体关联，以避免分支间不同步。
- **回退行为**：在两台对等体上设置静态 PPK，以便在动态密钥不可用时建立隧道。

### 兼容性说明 {#compatibility-notes}

- **RouterOS - RouterOS**：同时支持 PSK 和 QKD PPK。
- **RouterOS - LibreSwan**：可与静态 PPK 配合使用；动态 PSK 可能需要自定义构建。
- **RouterOS - StrongSwan**：需要进行适配，因为不同草案版本之间的标识符有所不同。
