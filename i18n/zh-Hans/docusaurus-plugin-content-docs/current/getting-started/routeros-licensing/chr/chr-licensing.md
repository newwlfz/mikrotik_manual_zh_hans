---
sidebar_key: "getting-started/routeros-licensing/chr/chr-licensing"
sidebar_position: 1
title: "CHR：许可"
description: "CHR 许可证级别（free、P1、P10、P-Unlimited）和 60 天试用：各级别的限制、如何开始试用、许可证如何续订、过期许可证会阻止哪些功能，以及如何升级、支付和转让 CHR 许可证。"
tags:
  - 'licensing'
  - 'chr'
source: https://manual.mikrotik.com/docs/getting-started/routeros-licensing/chr/chr-licensing
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "CHR：许可"
---

安装后，Cloud Hosted Router（CHR）以免费许可证级别运行。付费级别提高接口速度限制，付费永久许可证还会增加云服务；其他所有 RouterOS 功能在所有级别均可用。许可证绑定到 CHR System ID，试用许可证和付费许可证通过 [MikroTik.com](https://mikrotik.com/) 账户管理。

## CHR 许可证级别 {#chr-license-levels}

| 许可证 | 每个接口的速度限制（发送流量） | 价格 |
| :-- | :-- | :-- |
| Free | 1 Mbit/s | 免费 |
| P1 (Perpetual-1) | 1 Gbit/s | $45 |
| P10 (Perpetual-10) | 10 Gbit/s | $95 |
| P-Unlimited (Perpetual-Unlimited) | 无限制 | $250 |
| P1、P10 或 P-Unlimited 的 60 天试用 | 与试用级别相同 | 免费 |

- **Free**：CHR 以此级别运行，无时间限制。每个接口最多发送 1 Mbit/s；接收流量不受限制。[云服务](../../../network-management/cloud.md) 需要付费永久许可证，在免费级别和试用期间均不可用。要开始使用，请下载磁盘镜像，并将其部署为虚拟机或云实例。
- **P1、P10 和 P-Unlimited** 是永久许可证：购买一次即可无时间限制使用。速度限制适用于每个接口发送的流量（上传）。P1 可升级到 P10 或 P-Unlimited，P10 可升级到 P-Unlimited。P-Unlimited 是最高级别，没有强制限制。
- **60 天试用**：每个付费级别均可免费试用 60 天。试用需要已注册的 MikroTik.com 账户，并将 CHR System ID 关联到该账户；这也会为该实例启用许可证管理和购买功能。

免费级别仅显示 System ID 和级别：

```text
[admin@MikroTik] > /system/license/print
  system-id: HDlXorQ3f7L
      level: free
```

在免费级别下，云服务菜单会提示这些服务不可用：

```text
[admin@MikroTik] > /ip/cloud/print
                    ;;; Cloud services not supported on CHR free license
          ddns-enabled: auto
  ddns-update-interval: none
           update-time: no
```

license 菜单的属性在
[`/system/license`](../../../cli-reference/system/license.md) CLI 参考中有说明。

## 开始试用 {#start-a-trial}

新的 CHR 实例以免费级别运行。要获得付费级别的试用，请使用您的 MikroTik.com 账户注册该实例：在 CHR 上运行 [`/system/license/renew`](../../../cli-reference/system/license/renew.md)（或在 WinBox 中选择 **Renew License**）。这会将 CHR System ID 关联到该账户，并开始所选级别的 60 天试用；该试用不会自动开始。该命令会要求输入 MikroTik.com 账户名和密码（一个[敏感](../../configuration-management/list-of-menus-with-sensitive-parameters.md)参数）。

### 在 WinBox 中开始试用 {#start-a-trial-in-winbox}

1. 打开 WinBox 并连接到 CHR 实例。
2. 打开 **System > License** 并选择 **Renew License**。

   ![WinBox License window of a free CHR with the Renew License button](/img/1ece3433b0f958d3.png)
   ![WinBox Renew License dialog](/img/1406e98c414a2426.png)

3. 输入 MikroTik.com 账户名和密码，并选择许可证级别。

   ![WinBox Renew License dialog with the account, password and level fields](/img/49c64ffd70ac6937.png)

4. 确认升级。

   ![WinBox License window after the trial started](/img/17c5392525189eba.png)

### 从命令行启动试用 {#start-a-trial-from-the-command-line}

1. 检查当前许可级别：

   ```text
   [admin@MikroTik] > /system/license/print
     system-id: HDlXorQ3f7L
         level: free
   ```

2. 运行 [`renew`](../../../cli-reference/system/license/renew.md)，输入账户名、
   密码和级别：

   ```text
   [admin@MikroTik] > /system/license/renew
   account: mymikrotikcomaccount
   password: *********************
   level: p1
     status: done
   ```

3. 检查结果：

   ```text
   [admin@MikroTik] > /system/license/print
            system-id: HDlXorQ3f7L
                level: p1
     limited-upgrades: no
      next-renewal-at: 2026-06-11 10:55:29
          deadline-at: 2026-07-11 10:55:29
   ```

   许可证级别现在为 P1，同时显示下次续订时间和续订截止时间。

### 在账户中检查注册信息 {#check-the-registration-in-your-account}

1. 使用你的 MikroTik.com 账户登录 [mikrotik.com/client](https://mikrotik.com/client/)。
2. 在 **CHR LICENCES** 区域中，选择 **All CHR keys**。
3. 列表按 System ID 显示你的 CHR 实例及其许可证级别。

### 试用规则 {#trial-rules}

- 试用期为激活后的 60 天。所有付费级别均可试用。
- 试用仅更改许可证级别。System ID 保持不变，并且在购买付费许可证之前，云服务仍不可用。
- 实例的试用级别无法提升。要试用更高级别，请部署新的 CHR 实例，并在注册时选择该级别。
- 试用期结束后，许可证到期，其状态变为 **limited upgrades**（参见“Expired license”）：CHR 会以相同级别继续运行，但无法升级 RouterOS。如果打算保留该实例，请在试用期结束前购买许可证。
- 如果试用期结束后的两个月内未购买许可证，该实例将从你的 MikroTik.com 账户中移除，并且需要重新安装 CHR。
- 克隆或复制的 CHR 会保留原实例的试用状态，因此复制不会延长试用期。每个副本仍可单独获得许可证。要开始新的试用，请安装全新的 CHR 并重新配置 RouterOS。

## 许可证续订 {#license-renewal}

拥有试用或付费许可证的 CHR 会联系 MikroTik 许可证服务器 `licence.mikrotik.com` 来续订其许可证。[`/system/license`](../../../cli-reference/system/license.md) 菜单会显示两个时间：

- **next-renewal-at**：路由器下次联系许可证服务器的时间。
- **deadline-at**：必须成功连接许可证服务器的最晚时间。

超过 `next-renewal-at` 时间后，路由器每小时尝试续订一次许可证，直到服务器响应。续订成功后会同时更新这两个时间。

### 许可证已过期 {#expired-license}

如果路由器在 `deadline-at` 之前无法连接许可证服务器，或者 60 天试用期结束，许可证即过期：

- 路由器保持当前许可证级别继续运行。
- `limited-upgrades` 变为 `yes`：RouterOS 无法升级，软件包也无法启用、禁用、安装或移除。

要为已过期的 CHR 实例授权，请使用预付费密钥（参见“购买预付费密钥”）；永久许可证无法转移至已过期实例。已过期实例若在一定时间内未联系许可证服务器，将从您的 MikroTik.com 账户中移除。

## 将试用版升级为付费许可证 {#upgrade-a-trial-to-a-paid-license}

1. 前往 [MikroTik 账户服务器](https://www.mikrotik.com/client)。
2. 在 **CHR LICENCES** 部分，选择 **All CHR keys**。

   ![CHR LICENCES section of the MikroTik account with the All CHR keys link](/img/0796c8d96fffb212.png)

3. 列表显示你的 CHR 实例及其许可证级别。

   ![List of CHR instances in the MikroTik account](/img/1f7ff45a8b581dc5.png)

4. 选择该实例旁的 **Upgrade**。
5. 选择许可证级别。它可以与试用版的级别不同。

   ![License level selection for a CHR upgrade](/img/4d67533fee64632e.png)

6. 选择 **Upgrade** 确认。
7. 如果有预付费密钥，选择 **Pay using Prepaid key**。否则，选择 **Proceed to checkout**，并使用信用卡或 PayPal 付款。

   ![Pay using Prepaid key option](/img/632dab99c602c771.png)
   ![Checkout with the credit card and PayPal options](/img/96c08bb88da550cb.png)

8. 在 CHR 上，使用你的账户运行 [`renew`](../../../cli-reference/system/license/renew.md)（WinBox 中的 **Renew License**）。路由器仅在续订时应用已购买的许可证：重启不会应用。

   ```text
   [admin@MikroTik] > /system/license/renew
   account: mymikrotikcomaccount
   password: *********************
   level: p1
     status: done
   ```

System ID 保持不变。在 **All CHR keys** 中，级别从 *P1-Perpetual (Trial)* 变为 *P1-Perpetual*，**Expires** 显示 `---`。路由器保留 `next-renewal-at` 和 `deadline-at`，并每月联系许可证服务器（参阅“License renewal”）。续订后，云服务即可正常工作。

## 升级永久许可证级别 {#upgrade-a-perpetual-license-level}

支持以下升级：

- P1 至 P10 或 P-Unlimited。
- P10 至 P-Unlimited。

P-Unlimited 是最高级别，无法进一步升级。

开始之前，请准备好你的 MikroTik.com 账户名和密码，以及所需级别的预付费密钥，或在结账时付款。

:::note
预付费密钥不能组合使用以达到更高级别。更高级别需要该级别全价的预付费密钥：两个 P1 预付费密钥加额外付款无法组成一个 P10 许可证。
:::

1. 登录 MikroTik 账户并打开 **All CHR keys**。
2. 选择要升级的 CHR 实例。
3. 选择 **Upgrade**。

   ![All CHR keys list with the Upgrade button](/img/21542650d93ae02a.png)

4. 选择等级（P10 或 P-Unlimited），然后选择 **Upgrade**。

   ![Target license level selection](/img/b39f329808146f9b.png)

5. 选择支付方式：
   - **Pay using Prepaid key**，前提是已有预付费密钥。

     ![Pay using Prepaid key option for a level upgrade](/img/f36142266c66ad06.png)

   - **Proceed to checkout**，以其他方式支付。

     ![Proceed to checkout option for a level upgrade](/img/c7085a9318d31441.png)

6. 选择支付方式：信用卡或 PayPal。

   ![Payment method selection](/img/552157a8db4dc24d.png)

7. 完成付款。

CHR 许可证将升级到所选级别。在 CHR 上运行 `/system/license/renew` 以应用新级别。

## 转移许可证 {#transfer-a-license}

当两个实例都注册在**同一** MikroTik.com 账户下时，可以将永久许可证转移到另一个 CHR 实例。

| 许可证类型 | 可转移 | 备注 |
| :-- | :-- | :-- |
| 永久许可证 | 是 | 仅可转移到同一账户下的另一个 CHR 实例 |
| 预付费密钥（已购买） | 是 | 使用 **Transfer prepaid keys** 转移到另一个账户 |
| 预付费密钥（来自培训） | 否 | 这些密钥无法转移 |

转移后，许可证转出的实例会恢复为试用状态，结束日期为最初 60 天试用的结束日期。试用结束后，其状态变为 **limited upgrades**（参见“Expired license”）：实例仍以相同级别运行，但 RouterOS 无法升级。

永久许可证无法转移到已过期的实例；请使用预付费密钥为已过期的实例授权。

转移前，需要：

- 持有许可证的 CHR 实例。
- 在同一 MikroTik.com 账户下注册的目标 CHR 实例。如果没有，请先创建并注册。

要转移许可证：

1. 使用 [`renew`](../../../cli-reference/system/license/renew.md) 将新的 CHR 实例注册到旧实例的账户下：

   ```text
   /system/license/renew
   ```

2. 检查两个实例是否都列在账户的 **All CHR keys** 部分中。
3. 在 **All CHR keys** 中，为持有许可证的 System ID 选择 **Transfer**。

   ![Transfer button in the All CHR keys list](/img/058eb33e404b299c.png)

4. 选择接收许可证的 System ID。

   ![Selection of the target CHR instance](/img/65c83e778685e8ae.png)

5. 选择 **Transfer subscription**。

   ![Transfer subscription confirmation](/img/d24a244f88c412dd.png)

6. 在两个实例上运行 `/system/license/renew`（WinBox 中的 **Renew License**）。每个路由器仅在续订时应用更改。

如果传输失败并显示 *"This key is not eligible for transfer as there is no other valid CHR key that could be upgraded to the license level of this key."*，则说明没有处于试用模式的 CHR 实例可接收该许可证。创建一个新的 CHR 实例，将其注册到您的账户，然后将许可证传输到该实例。

## 购买预付费密钥 {#buy-a-prepaid-key}

预付费密钥是预先购买的许可证，无需分配给设备。可用于升级 CHR System ID，或将其转换为 MikroTik 设备或 x86 系统的 Software ID 对应的许可证密钥。

1. 访问 [mikrotik.com](https://mikrotik.com/) 并登录账户。
2. 打开 **Purchase a RouterOS License Key** 部分。
3. 选择许可证级别。
4. 将密钥类型选择为 **Prepaid key**。
5. 输入预付费密钥的数量。
6. 可选：选择额外的密钥功能。
7. 选择 **Place key in the cart**。
8. 选择 **Proceed to checkout**。

   ![Purchase a RouterOS License Key form with the Prepaid key type](/img/f4486a42a4b502b8.png)

9. 检查订单，并使用信用卡或 PayPal 付款。

   ![Order review and payment](/img/bcf666707f80bd5b.png)

预付费密钥现已存入你的账户。

![Prepaid key in the MikroTik account](/img/90b7ec9f73f89c97.png)

## 部署多个 CHR 实例 {#deploy-several-chr-instances}

一个许可证只属于一个 System ID，因此每个 CHR 实例都需要自己的许可证。要运行多个实例：

1. 从 MikroTik 网站下载 CHR 磁盘镜像。
2. 为每台虚拟机分别复制一份镜像。
3. 在虚拟机监控程序或云平台中将每份副本部署为独立的虚拟机。

在引导或注册镜像**之前**创建副本。

某些云服务提供商（例如 Linode）可能会为从同一磁盘镜像部署的多台机器授予相同的 System ID。为避免此问题，请在首次引导后、申请试用许可证之前运行
[`/system/license/generate-new-id`](../../../cli-reference/system/license/generate-new-id.md)。

:::warning
仅在免费级别的 CHR 上使用 `generate-new-id`。不要在已应用试用或付费许可证之后使用：这可能会阻止后续的许可证更新。
:::
