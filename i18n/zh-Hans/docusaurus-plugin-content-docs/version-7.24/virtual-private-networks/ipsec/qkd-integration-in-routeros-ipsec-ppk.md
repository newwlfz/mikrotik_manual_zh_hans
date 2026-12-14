---
title: "QKD Integration in RouterOS IPsec (PPK)"
description: 'This page introduces RouterOS IPsec''s Post-Quantum Pre-shared Key (PPK) feature, detailing its integration with Quantum Key Distribution (QKD), supported key sources (static, PSK, QKD), security recommendations, and a two-device setup example.'
tags:
  - 'ipsec'
  - 'qkd'
  - 'ppk'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/ipsec/qkd-integration-in-routeros-ipsec-ppk
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T02:22:59.878Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### 1. Introduction

本手册介绍 RouterOS IPsec 中的后量子预共享密钥（Post-Quantum Pre-shared Key，RFC9867）功能，以及该功能与量子密钥分发（Quantum Key Distribution，QKD）的集成。

PPK 使用动态分发或静态配置的密钥，提供抵御量子攻击的前向安全性。所有 PPK 类型（静态、PSK、QKD）都适用 RFC 8784 的建议：密钥应至少具有 256 位熵，以提供约 128 位的后量子安全性。

RouterOS 支持三种 PPK 来源：

- 静态 PPK：手动为每个对端配置的密钥。
- PSK（预共享密钥）：一次性生成的密钥，可选择仅用于初始 IKE SA。
- QKD：从 QKD 服务器动态分发的密钥。

动态密钥（PSK/QKD）使用后会被消耗并失效。静态密钥可跨会话保持有效，但重复使用时安全性较低。

### ![](/img/7ff77fcd732d67a5.webp)

### 2. Concepts

- **PPK（后量子预共享密钥）：** 在 IKE 协商期间共享的额外密钥，用于抵御量子攻击。
- **QKD：** 基于量子的密钥分发，通过密钥管理实体（KME）提供新的对称密钥。

#### IKE SA 与 ESP SA {#ike-sa-vs-esp-sa}

- IKE SA：控制隧道协商。
- ESP SA：承载加密的用户数据。

#### 静态密钥与动态密钥 {#static-vs-dynamic-keys}

- 动态：临时 PSK 或由 QKD 分发的密钥，使用一次后即丢弃。
- 静态：按对等体手动设置，跨会话持久保留。

#### 2.1 RouterOS PPK 来源 {#21-routeros-ppk-sources}

| PPK 来源 | 描述 |
| :-- | :-- |
| Static | 持久化、手动配置的密钥。 |
| PSK | 一次性动态生成的预共享密钥。可选择仅用于初始 IKE SA（`psk-ike-initial`）。 |
| QKD | 从 QKD 服务器动态拉取密钥，使用后即被消耗。 |

### 3. Security Recommendations

- All PPK keys should meet RFC 8784 recommendations: ≥256 bits of entropy.
- Static PPK keys improve post-quantum protection if sufficiently long, but re-use reduces security.
- Dynamic keys (PSK/QKD) offer stronger security since they are one-time use. Synchronization failure may cause key desynchronization.

### 4. Two-Device Setup Overview

This manual focuses on a minimal setup with two devices:

| Role | Device | Function |
| :-- | :-- | :-- |
| Server | RouterOS | Hosts an IPsec tunnel; provides a QKD/PPK key |
| Client | ROS/LibreSwan | Connects to the server using QKD/PPK |

The RouterOS server may act as a QKD client to a KME, so no third device is required.

```routeros
# Example of pushing a configuration to a remote peer (IPsec)
/ip ipsec peer
add address=192.168.88.1/32 name=Server exchange-mode=ike2
/ip ipsec proposal
set [ find default=yes ] auth-algorithms=sha256 enc-algorithms=aes-256-gcm
```

### 5. Configuration Objects

#### 5.1 Certificates

QKD requires:

- CA certificate (to validate the server).
- SAE client certificate (for authentication to the QKD server).

```
/certificate/import file-name=ca.crt.pem
/certificate/import file-name=sae-server.crt.pem
/certificate/import file-name=sae-server.key.pem

```

#### 5.2 PSK Example

Generate one-time PSKs for PPK use:

```
/ip/ipsec/key/psk/generate count=10 key-size=32

```

- **count** → number of PSKs to generate.
- **key-size** → size of each key in bytes (32 bytes = 256 bits).

#### 5.3 QKD Key Manager

RouterOS server can act as a QKD client:

```
/ip/ipsec/key/qkd/set address=10.2.3.4:8020 \
    cache-size=1 \
    certificate=sae-server \
    key-size=32 \
    kme-id=server-kme-id \
    peer-sae-id=client-sae-id

```

Parameter descriptions:

| Parameter | Description |
| :-- | :-- |
| cache-size | Number of keys IPsec will prefetch from the QKD server. |
| cache-state | Current number of keys cached and available. |
| key-size | Requested size of each key in bytes (e.g., 32 bytes = 256 bits). |
| kme-id | Used for certificate validation. If not specified, the KME identity will not be validated. |
| peer-sae-id | Identifier for the peer SAE. |

#### 5.4 Profiles and Peers

```
/ip/ipsec/profile/add name=qkd-profile ppk=qkd
/ip/ipsec/peer/add address=10.2.1.2 exchange-mode=ike2 \
    name=peer-client profile=qkd-profile proposal-check=obey
/ip/ipsec/identity/add peer=peer-client profile=qkd-profile

```

PPK options for profiles:

| Option | Description |
| :-- | :-- |
| no | PPK disabled. |
| psk | One-time PSK used for IKE and ESP rekey. |
| psk-ike-initial | PSK used only for the initial IKE SA (renamed from `psk-ike-only`). |
| qkd | Keys retrieved from a QKD server. |

#### 5.5 Proposal / Policy

```
/ip/ipsec/proposal/add name=qkd-proposal auth-algorithms=sha256 \
    enc-algorithms=aes-256-gcm pfs-group=modp2048
/ip/ipsec/policy/add src-address=10.1.0.0/24 dst-address=10.2.0.0/24 \
    peer=peer-client proposal=qkd-proposal tunnel=yes

```

### 6. Behaviour

- Dynamic keys: Pulled from `/ip/ipsec/key/psk/` or QKD server, consumed once, then deleted.
- Static key: Configured per peer, used repeatedly.
- One-time dynamic keys ensure the strongest protection but require synchronization.
- Static fallback guarantees tunnel establishment but should be long enough (≥256 bits entropy).
- PPK usage can optionally be restricted to IKE SA only (`psk-ike-initial`) to reduce key consumption.

### 7. Debugging and Troubleshooting

To verify QKD integration and key retrieval, enable IPsec debug logging:

```
/system/logging/add topics=ipsec,debug action=memory

```

Sample debug output showing QKD key retrieval:

```
2025-10-11 17:32:38 ipsec,debug,packet POST
2025-10-11 17:32:38 ipsec,debug,packet Host: 10.2.3.4\r\n
2025-10-11 17:32:38 ipsec,debug,packet {"number":1,"size":16}
2025-10-11 17:32:38 ipsec,debug,packet HTTP/1.1 200 OK\r\n
2025-10-11 17:32:38 ipsec,debug,packet {"keys":[{"key_ID":"37f4c842-dd82-4c49-8dfc-52a3793e5331","key":"m/JIEIUCzAE="}]}
2025-10-11 17:32:38 ipsec,debug,packet qkd: add to cache key 37f4c842-dd82-4c49-8dfc-52a3793e5331: 9bf24
```

If keys are not being added to the cache, check network connectivity to the KME, certificate validation, and correct `kme-id` and `peer-sae-id` configuration.

### 8. Example Export (Two-Device Setup)

#### RouterOS Server

```
/ip/ipsec/key/qkd
set address=10.2.3.4:8020 cache-size=1 certificate=sae-server key-size=32 \
    kme-id=server-kme-id peer-sae-id=client-sae-id
/ip/ipsec/profile/add name=qkd-profile ppk=qkd
/ip/ipsec/proposal/add name=qkd-proposal auth-algorithms=sha256 enc-algorithms=aes-256-gcm pfs-group=modp2048
/ip/ipsec/peer/add address=10.2.1.2 exchange-mode=ike2 name=peer-client profile=qkd-profile proposal-check=obey
/ip/ipsec/identity/add peer=peer-client profile=qkd-profile
/ip/ipsec/policy/add src-address=10.1.0.0/24 dst-address=10.2.0.0/24 peer=peer-client proposal=qkd-proposal tunnel=yes

```

#### Client Device

```
/ip/ipsec/key/qkd
set address=10.2.3.4:8020 cache-size=1 certificate=sae-client key-size=32 \
    kme-id=client-kme-id peer-sae-id=server-sae-id
/ip/ipsec/profile/add name=qkd-profile ppk=qkd
/ip/ipsec/proposal/add name=qkd-proposal auth-algorithms=sha256 enc-algorithms=aes-256-gcm pfs-group=modp2048
/ip/ipsec/peer/add address=10.2.1.1 exchange-mode=ike2 name=peer-server profile=qkd-profile proposal-check=obey
/ip/ipsec/identity/add peer=peer-server profile=qkd-profile
/ip/ipsec/policy/add src-address=10.2.0.0/24 dst-address=10.1.0.0/24 peer=peer-server proposal=qkd-proposal tunnel=yes

```

### 9. References

- IETF Draft: IKEv2 Post-Quantum PPK: [https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-qr-alt/](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-qr-alt/)
- [https://datatracker.ietf.org/doc/html/rfc9867](https://datatracker.ietf.org/doc/html/rfc9867)

### Notes

#### QKD as a Distribution Mechanism

- QKD in RouterOS is not a new encryption method itself - it’s a **key distribution mechanism**.
- It provides dynamically generated keys via the **Key Management Entity (KME)**, which both peers retrieve securely.

#### Dynamic vs Static Sources

- *Dynamic sources*: QKD-distributed keys, one-time PSKs from `/ip/ipsec/key/psk/`.
- *Static sources*: Per-peer configured static PPK secret.
- Recommendation: prefer **dynamic keys** for long-term security; keep a **static fallback** to prevent tunnel drops if dynamic keys run out.

#### Security Guidelines (RFC 8784)

- Post-quantum preshared keys should contain **at least 256 bits of entropy** to provide 128-bit post-quantum security.
- Using only one static key for IKE SA protection is possible, but carries risk if reused.

#### Operational Considerations

- **Key exhaustion**: one-time PSKs are consumed quickly during aggressive rekeying (IKE + ESP). QKD avoids this by continuously providing fresh keys.
- **Hub-and-spoke topologies**: dynamic PSKs need peer association to avoid desynchronization between spokes.
- **Fallback behavior**: ensure the system can gracefully switch to static PPK if dynamic keys are unavailable.

#### Compatibility Notes

- **RouterOS - RouterOS**: supports both PSK and QKD PPK.
- **RouterOS - LibreSwan**: works with static PPK; dynamic PSK may require custom builds.
- **RouterOS - StrongSwan**: requires adaptation, as identifiers differ between draft versions.
