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
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T10:14:42.937Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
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
| Static | 持久化、手动配置的密钥。 |
| PSK | 动态生成的一次性预共享密钥。可选择仅用于初始 IKE SA（`psk-ike-initial`）。 |
| QKD | 从 QKD 服务器动态拉取的密钥，使用后即被消耗。 |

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

RouterOS 服务器可以作为 KME 的 QKD 客户端，因此不需要第三台设备。

```routeros
# 向远程对等体推送配置的示例（IPsec）
/ip ipsec peer
add address=192.168.88.1/32 name=Server exchange-mode=ike2
/ip ipsec proposal
set [ find default=yes ] auth-algorithms=sha256 enc-algorithms=aes-256-gcm
```

## 5. 配置对象 {#5-configuration-objects}

### 5.1 证书 {#51-certificates}

QKD 需要：

- CA 证书（用于验证服务器）。
- SAE 客户端证书（用于向 QKD 服务器进行身份验证）。

```ros
/certificate/import file-name=ca.crt.pem
/certificate/import file-name=sae-server.crt.pem
/certificate/import file-name=sae-server.key.pem

```

### 5.2 PSK 示例 {#52-psk-example}

生成用于 PPK 的一次性 PSK：

```ros
/ip/ipsec/key/psk/generate count=10 key-size=32

```

- **count** → 要生成的 PSK 数量。
- **key-size** → 每个密钥的大小，以字节为单位（32 字节 = 256 位）。

### 5.3 QKD 密钥管理器 {#53-qkd-key-manager}

RouterOS 服务器可充当 QKD 客户端：

```ros
/ip/ipsec/key/qkd/set address=10.2.3.4:8020 \
    cache-size=1 \
    certificate=sae-server \
    key-size=32 \
    kme-id=server-kme-id \
    peer-sae-id=client-sae-id

```

参数说明：

| 参数 | 说明 |
| :-- | :-- |
| cache-size | IPsec 将从 QKD 服务器预取的密钥数量。 |
| cache-state | 当前已缓存且可用的密钥数量。 |
| key-size | 每个密钥的请求大小，以字节为单位（例如，32 字节 = 256 位）。 |
| kme-id | 用于证书验证。如果未指定，则不会验证 KME 身份。 |
| peer-sae-id | 对端 SAE 的标识符。 |

### 5.4 配置文件与对等体 {#54-profiles-and-peers}

```ros
/ip/ipsec/profile/add name=qkd-profile ppk=qkd
/ip/ipsec/peer/add address=10.2.1.2 exchange-mode=ike2 \
    name=peer-client profile=qkd-profile proposal-check=obey
/ip/ipsec/identity/add peer=peer-client profile=qkd-profile

```

配置文件的 PPK 选项：

| 选项 | 说明 |
| :-- | :-- |
| no | PPK 已禁用。 |
| psk | 用于 IKE 和 ESP 密钥更新的一次性 PSK。 |
| psk-ike-initial | 仅用于初始 IKE SA 的 PSK（由 `psk-ike-only` 重命名而来）。 |
| qkd | 从 QKD 服务器获取的密钥。 |

### 5.5 提议 / 策略 {#55-proposal--policy}

```ros
/ip/ipsec/proposal/add name=qkd-proposal auth-algorithms=sha256 \
    enc-algorithms=aes-256-gcm pfs-group=modp2048
/ip/ipsec/policy/add src-address=10.1.0.0/24 dst-address=10.2.0.0/24 \
    peer=peer-client proposal=qkd-proposal tunnel=yes

```

## 6. 行为 {#6-behaviour}

- 动态密钥：从 `/ip/ipsec/key/psk/` 或 QKD 服务器获取，使用一次后即删除。
- 静态密钥：按对等体配置，可重复使用。
- 一次性动态密钥可提供最强保护，但需要同步。
- 静态回退可确保隧道建立，但密钥应足够长（≥256 位熵）。
- 可选将 PPK 的使用限制为仅 IKE SA（`psk-ike-initial`），以减少密钥消耗。

## 7. 调试与故障排查 {#7-debugging-and-troubleshooting}

要验证 QKD 集成和密钥获取，请启用 IPsec 调试日志记录：

```ros
/system/logging/add topics=ipsec,debug action=memory

```

显示 QKD 密钥获取的调试输出示例：

```text
2025-10-11 17:32:38 ipsec,debug,packet POST
2025-10-11 17:32:38 ipsec,debug,packet Host: 10.2.3.4\r\n
2025-10-11 17:32:38 ipsec,debug,packet {"number":1,"size":16}
2025-10-11 17:32:38 ipsec,debug,packet HTTP/1.1 200 OK\r\n
2025-10-11 17:32:38 ipsec,debug,packet {"keys":[{"key_ID":"37f4c842-dd82-4c49-8dfc-52a3793e5331","key":"m/JIEIUCzAE="}]}
2025-10-11 17:32:38 ipsec,debug,packet qkd: add to cache key 37f4c842-dd82-4c49-8dfc-52a3793e5331: 9bf24
```

如果密钥未添加到缓存，请检查与 KME 的网络连通性、证书验证，以及 `kme-id` 和 `peer-sae-id` 配置是否正确。

## 8. 导出示例（双设备配置） {#8-example-export-two-device-setup}

### RouterOS 服务器 {#routeros-server}

```ros
/ip/ipsec/key/qkd
set address=10.2.3.4:8020 cache-size=1 certificate=sae-server key-size=32 \
    kme-id=server-kme-id peer-sae-id=client-sae-id
/ip/ipsec/profile/add name=qkd-profile ppk=qkd
/ip/ipsec/proposal/add name=qkd-proposal auth-algorithms=sha256 enc-algorithms=aes-256-gcm pfs-group=modp2048
/ip/ipsec/peer/add address=10.2.1.2 exchange-mode=ike2 name=peer-client profile=qkd-profile proposal-check=obey
/ip/ipsec/identity/add peer=peer-client profile=qkd-profile
/ip/ipsec/policy/add src-address=10.1.0.0/24 dst-address=10.2.0.0/24 peer=peer-client proposal=qkd-proposal tunnel=yes

```

### 客户端设备 {#client-device}

```ros
/ip/ipsec/key/qkd
set address=10.2.3.4:8020 cache-size=1 certificate=sae-client key-size=32 \
    kme-id=client-kme-id peer-sae-id=server-sae-id
/ip/ipsec/profile/add name=qkd-profile ppk=qkd
/ip/ipsec/proposal/add name=qkd-proposal auth-algorithms=sha256 enc-algorithms=aes-256-gcm pfs-group=modp2048
/ip/ipsec/peer/add address=10.2.1.1 exchange-mode=ike2 name=peer-server profile=qkd-profile proposal-check=obey
/ip/ipsec/identity/add peer=peer-server profile=qkd-profile
/ip/ipsec/policy/add src-address=10.2.0.0/24 dst-address=10.1.0.0/24 peer=peer-server proposal=qkd-proposal tunnel=yes

```

## 9. 参考资料 {#9-references}

- IETF Draft: IKEv2 Post-Quantum PPK: [https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-qr-alt/](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-qr-alt/)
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

- **密钥耗尽**：在频繁的密钥重协商（IKE + ESP）过程中，一次性 PSK 会被迅速消耗。QKD 通过持续提供新密钥来避免这一问题。
- **Hub-and-spoke 拓扑**：动态 PSK 需要与对端关联，以避免各分支节点之间失去同步。
- **回退行为**：确保在动态密钥不可用时，系统能够平稳切换到静态 PPK。

### 兼容性说明 {#compatibility-notes}

- **RouterOS - RouterOS**：同时支持 PSK 和 QKD PPK。
- **RouterOS - LibreSwan**：可与静态 PPK 配合使用；动态 PSK 可能需要自定义构建。
- **RouterOS - StrongSwan**：需要进行适配，因为不同草案版本之间的标识符有所不同。
