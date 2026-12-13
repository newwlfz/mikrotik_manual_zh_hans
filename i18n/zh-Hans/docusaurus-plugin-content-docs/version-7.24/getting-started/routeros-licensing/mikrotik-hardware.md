---
title: "MikroTik 硬件许可"
description: "运行 RouterOS 的 MikroTik 硬件路由器预装许可证，这些许可证决定隧道数量上限、用户会话等功能。许可证级别从试用模式到无限制功能不等，价格随级别而异。用户可通过 CLI 或管理工具查看许可证，并通过预付费密钥或绑定设备 ID 的直接购买进行升级。"
tags:
  - 'licensing'
source: https://manual.mikrotik.com/docs/7.24/getting-started/routeros-licensing/mikrotik-hardware
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "MikroTik 硬件许可"
translated_at: "2026-12-13T15:02:38.837Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 许可证基础知识 {#licensing-basics}

运行 RouterOS 的 MikroTik 硬件路由器附带预装许可证。如果您已购买基于 RouterOS 的设备，则无需额外操作。

## RouterOS 许可证密钥级别 {#routeros-license-key-levels}

许可证信息可通过 CLI 系统控制台获取：

```text
[admin@MikroTik] > /system/license/print
    software-id: "ABCD-1234"
         nlevel: 6
       features:
[admin@MikroTik] >
```

相同的信息也可在 [WinBox](/docs/management-tools/winbox) 或 [WebFig](/docs/management-tools/webfig) 中查看。

```text
[admin@MikroTik] /system/license/print 
  software-id: TRPC-YYR2
   expires-in: 23h48m24s
```

各许可证级别之间的差异如下表所示：

:::info
Level 2 是旧版（2.8 之前）许可证格式的过渡许可证。此类许可证已不再提供。现有的 Level 2 许可证仍可继续使用，但升级需要购买新许可证。Level 3 许可证仅用于无线站点（客户端/CPE）。
:::

<WideTable>

| **级别编号** | **0（试用模式）** | **1（免费演示）** | **3（WISP CPE）** | **4（WISP）** | **5（WISP）** | **6（控制器）** |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **价格** | [无需密钥](https://www.mikrotik.com/download.html) | [免费（需要注册）](https://mikrotik.com/client/) | 不出售 | $45 | $95 | $250 |
| **Wireless4 AP 模式（PtMP）** | 24 小时试用 | - | 否 | 是 | 是 | 是 |
| **Wireless6 AP 模式** | - | - | 是 | 是 | 是 | 是 |
| **PPPoE 隧道** | 24 小时试用 | 1 | 200 | 200 | 500 | 不限 |
| **PPTP 隧道** | 24 小时试用 | 1 | 200 | 200 | 500 | 不限 |
| **L2TP 隧道** | 24 小时试用 | 1 | 200 | 200 | 500 | 不限 |
| **OVPN 隧道** | 24 小时试用 | 1 | 200 | 200 | 不限 | 不限 |
| **HotSpot 活跃用户** | 24 小时试用 | 1 | 1 | 200 | 500 | 不限 |
| **User Manager 活跃会话** | 24 小时试用 | 1 | 10 | 20 | 50 | 不限 |

</WideTable>

:::info
如果某项功能未列出，则不受许可证限制。
:::

:::info
**RouterBOARD Software ID** 与设备存储绑定。
:::

### 所有许可证 {#all-licenses}

- 永不过期：只要路由器处于运行状态并持有许可证，即可无限期使用。
- 支持无限数量的接口。
- 每个许可证仅对一次安装有效。
- 包含无限次软件升级。

:::warning
**wifi-qcom** 驱动不受许可证级别限制，均支持 PTMP 操作。**Mode: AP** 在所有 **wifi-qcom** 设备上均可用，允许多个客户端站点连接。
:::

## 升级设备许可证级别 {#upgrading-the-device-license-level}

如需升级设备许可证级别，必须购买更高级别的许可证：可以是 [预付费密钥](#prepaid-key)，也可以直接购买与设备 **Software ID** 绑定的 [RouterOS 许可证](#how-to-purchase-a-routeros-license-key)。

许可证密钥以一串字符的形式提供。可从 MikroTik 账户或购买后收到的邮件中复制，然后粘贴到路由器中。可将密钥直接粘贴到终端，或使用 WinBox 中 License 菜单的 **Paste Key** 选项。许可证生效需要重启设备。

### 预付费密钥 {#prepaid-key}

Prepaid Key 是一种可提前为 MikroTik 产品购买的许可证类型。它允许你在不立即将许可证分配到特定设备的情况下获取许可证。获取后，Prepaid Key 可用于升级 CHR 实例，或使用目标 Software ID 将其转换为 x86 系统或 RouterBOARD 设备的许可证密钥。

## 如何购买 RouterOS 许可证密钥 {#how-to-purchase-a-routeros-license-key}

1. 访问 [mikrotik.com](https://mikrotik.com) 并登录账户。
2. 进入 **“Purchase a RouterOS License Key”** 部分。
3. 选择所需的许可证 Key Level。
4. 将 Key Type 设置为 **“License key”**。
5. 在 License Key Information 字段中，粘贴设备的 Software ID。
6. 选择部署所需的可选 Key Features。
7. 单击 **“Place key in the cart”** 按钮。
8. 单击 **“Proceed to checkout”** 完成购买。

![Purchase a RouterOS License Key](/img/8bbe36f9bc0a6d5f.png)

## 查看并完成购买 {#review-and-complete-your-purchase}

请仔细核对订单详情，然后使用 **信用卡**（CC）或 **PayPal** 进行支付。

![Purchase a RouterOS License Key](/img/bcf666707f80bd5b.png)

恭喜！您已成功购买 RouterOS 许可证密钥。

## 自定义无线信道（仅适用于 Atheros 92xx 设备） {#custom-wireless-channels-only-for-atheros-92xx-devices}

高级信道功能可为无线接口配置提供更多可能性：

- **扩展扫描列表：** 同时覆盖多个频段与信道宽度，以便进行全面的无线接口配置。
- **精确的频率定制：** 对兼容硬件支持非标准的信道中心频率（以 kHz 为粒度指定）。
- **灵活的信道宽度：** 在硬件支持的情况下，可配置非标准的信道宽度（以 kHz 为粒度指定）。

## 如何将预付费密钥转换为 RouterOS 许可证密钥 {#how-to-convert-a-prepaid-key-to-a-routeros-license-key}

1. **Purchase a RouterOS [Prepaid Key](#prepaid-key).**

   - 登录您的 [mikrotik.com](https://mikrotik.com) 账户。
   - 如果尚未购买 RouterOS 预付费密钥，请先购买。

2. **Access the "Make a Key from Prepaid Key" Section.**

   - 在账户中前往“Make a key from prepaid key”部分。

3. **Select and Convert the Prepaid Key.**

   - 从列表中选择所需的 Prepaid Key。
   - 输入要升级许可证级别的路由器的 **Software ID**。

![](/img/e711992d34ff1204.png)

1. **Generate the License Key.**

   - 点击“Generate”。
   - 将显示确认消息：“已成功将预付费密钥转换为新许可证！”

![](/img/b2441fab5c176c43.png)

1. **Apply the License Key.**

   - 复制生成的许可证密钥。
   - 将其粘贴到设备中以应用许可证。

您已成功将 Prepaid Key 转换为路由器的许可证密钥。

## 获取和管理许可证 {#obtaining-and-managing-licenses}

### 在哪里可以购买 RouterOS 许可证密钥？ {#where-can-i-buy-a-routeros-license-key}

所有 MikroTik 硬件设备均包含预装的 RouterOS 许可证。

### 如果设备上的许可证已丢失 {#if-you-have-lost-a-license-on-your-device}

如果由于任何原因导致路由器上的许可证丢失，请将路由器升级到最新的 RouterOS 版本，并在 [mikrotik.com](https://mikrotik.com) 账户中使用 **“Request license key”** 选项。提交申请时，请使用 RouterOS 中 `/system/license` 菜单下的 Software ID 和序列号。收到后，将许可证密钥应用到设备上。如果申请功能无法使用，请联系 [support@mikrotik.com](mailto:support@mikrotik.com) 寻求帮助。

### 我的路由器丢失了许可证，可以申请替换密钥吗？ {#my-router-has-lost-the-license-can-i-request-a-replacement-key}

不，替换密钥仅适用于 x86。

:::warning
*If the license was lost due to repairs that were not performed by a distributor under warranty, you will be required to purchase a new RouterOS license at full price.*
:::

## 使用许可证 {#using-the-license}

### 我可以转让 MikroTik 硬件许可证吗？ {#can-i-transfer-a-mikrotik-hardware-license}

MikroTik 硬件包含一个永久绑定到设备的嵌入式许可证。该许可证在任何情况下都无法转移到其他系统。此限制同样适用于路由器运行期间所应用的所有许可证升级。

### 是否可以将路由器许可证升级或转移到 x86 系统或 CHR 许可证？ {#is-it-possible-to-upgrade-or-transfer-the-router-license-to-an-x86-system-or-a-chr-license}

无法转移设备许可证。

## 相关指南 {#related-guides}

### x86 Installation

涵盖 RouterOS x86 系统要求与安装方法，包括 USB 和 Netinstall 部署。

[x86 Installation Guide](/docs/getting-started/installation-and-upgrade/install/x86-installation)
