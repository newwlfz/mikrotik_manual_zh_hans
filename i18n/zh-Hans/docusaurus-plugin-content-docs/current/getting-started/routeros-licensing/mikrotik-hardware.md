---
sidebar_key: "getting-started/routeros-licensing/mikrotik-hardware"
sidebar_position: 2
title: "MikroTik 硬件许可"
description: "MikroTik 硬件预装 RouterOS 许可证。本页列出各许可证级别的限制（无线 AP 模式、隧道、HotSpot 用户、User Manager 会话），如何购买更高级别的许可证或转换预付费密钥，以及路由器丢失许可证时该怎么做。"
tags:
  - 'licensing'
source: https://manual.mikrotik.com/docs/getting-started/routeros-licensing/mikrotik-hardware
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "MikroTik 硬件许可"
---

运行 RouterOS 的 MikroTik 硬件预装了许可证。如果购买的是基于 RouterOS 的设备，无需执行任何许可证操作。

许可证通过 **Software ID** 绑定到设备存储。它无法迁移到另一台设备，并且应用于路由器的许可证级别升级会保留在该路由器上。

## RouterOS 许可证密钥级别 {#routeros-license-key-levels}

[`/system/license`](/docs/cli-reference/system/license) 菜单显示 Software ID 和许可证级别编号（`nlevel`）；示例请参阅[检查路由器许可证](/docs/getting-started/routeros-licensing#check-the-license-of-a-router)。

Level 2 是来自旧版（2.8 之前）许可证格式的过渡性许可证。此类许可证已不再提供。现有的 Level 2 许可证仍可继续使用，但升级需要新的许可证。Level 3 许可证仅用于无线站点（客户端或 CPE）。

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

表中未列出的功能不受许可证限制。

:::note
使用 **wifi-qcom** 驱动的设备在所有许可证级别均支持点到多点运行：
**mode=ap** 在所有 **wifi-qcom** 设备上均可用，并可接受多个客户端站点的连接。
:::

所有许可证：

- 永不过期：运行中的已授权路由器可无时间限制使用。
- 支持无限数量的接口。
- 每个许可证仅对一个安装有效。
- 包含无限次软件升级。

### 自定义无线信道 {#custom-wireless-channels}

`/system/license` 的 `features` 字段列出了额外的已授权功能。自定义无线信道功能（`extra-channels`，仅适用于 Atheros 92xx 设备）扩展了无线接口配置：

- **扩展扫描列表**：同时覆盖多个频段和信道宽度。
- **自定义频率**：在支持的硬件上设置非标准信道中心频率，精度为 kHz。
- **自定义信道宽度**：在支持的硬件上设置非标准信道宽度，精度为 kHz。

## 升级许可证级别 {#upgrade-the-license-level}

要将设备的许可证级别提高，请购买更高级别的许可证，可以是预付费密钥，也可以是直接为该设备的 **Software ID** 购买的 RouterOS 许可证密钥。

许可证密钥是一串字符。请从您的 MikroTik 账户或购买后收到的电子邮件中复制该密钥，然后将其粘贴到路由器中：可直接粘贴到终端，或在 WinBox 的 License 菜单中使用 **Paste Key**。许可证生效需要重启路由器。

### 购买许可证密钥 {#buy-a-license-key}

1. 访问 [mikrotik.com](https://mikrotik.com) 并登录您的账户。
2. 打开 **Purchase a RouterOS License Key** 部分。
3. 选择许可证密钥级别。
4. 将密钥类型设置为 **License key**。
5. 在 License Key Information 字段中，粘贴您设备的 Software ID。
6. 选择所需的任何可选密钥功能。
7. 选择 **Place key in the cart**。
8. 选择 **Proceed to checkout**。

   ![Purchase a RouterOS License Key form](/img/8bbe36f9bc0a6d5f.png)

9. 检查订单并使用信用卡或 PayPal 支付。

   ![Order review and payment](/img/bcf666707f80bd5b.png)

### 将预付费密钥转换为许可密钥 {#convert-a-prepaid-key-to-a-license-key}

预付费密钥是预先购买、未分配给设备的许可。它可用于升级 CHR 实例，也可转换为对应 RouterBOARD 设备或 x86 系统 Software ID 的许可密钥。

1. 登录你的 [mikrotik.com](https://mikrotik.com) 账户。如尚未购买 RouterOS 预付费密钥，请先购买。
2. 打开 **Make a key from prepaid key** 部分。
3. 选择预付费密钥，并输入需要升级许可级别的路由器的 **Software ID**。

   ![Make a key from prepaid key form](/img/e711992d34ff1204.png)

4. 选择 **Generate**。将显示确认消息“Successfully converted prepaid key to a new licence!”。

   ![Confirmation of the converted prepaid key](/img/b2441fab5c176c43.png)

5. 复制生成的许可证密钥，并将其粘贴到路由器中。

## 许可证丢失 {#lost-license}

如果路由器丢失了许可证，请将其升级到最新的可用 RouterOS 版本，并使用 [mikrotik.com](https://mikrotik.com) 账户中的 **Request license key** 选项。该请求需要提供 Software ID（`/system/license/print`）和序列号（`/system/routerboard/print` 中的 `serial-number`）。将收到的许可证密钥应用到路由器。如果请求功能无法使用，请联系 [support@mikrotik.com](mailto:support@mikrotik.com)。

更换密钥仅适用于 x86，不适用于 MikroTik 硬件。

:::warning
如果许可证因经销商在保修范围之外进行的维修而丢失，则必须以全价购买新的 RouterOS 许可证。
:::

## 转移许可证 {#transfer-a-license}

MikroTik 硬件许可证嵌入在设备中，在任何情况下均无法转移到其他设备、x86 系统或 CHR。这一规定同样适用于对路由器应用的许可证升级。

## 相关指南 {#related-guides}

- [x86 安装](/docs/getting-started/installation-and-upgrade/install/x86-installation)：通过 USB 驱动器或使用 Netinstall 进行 x86 安装。
- [x86 授权](/docs/getting-started/routeros-licensing/x86) 和 [CHR 授权](/docs/getting-started/routeros-licensing/chr/chr-licensing)。
