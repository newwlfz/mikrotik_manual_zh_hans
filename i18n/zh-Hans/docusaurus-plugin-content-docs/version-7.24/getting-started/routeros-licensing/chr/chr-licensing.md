---
title: "CHR：授权"
description: "CHR 提供四个许可证级别：Free、P1（Perpetual-1）、P10（Perpetual-10）和 P-Unlimited，付费选项可享试用期。许可证为永久有效，与 CHR 系统 ID 绑定，并需通过 MikroTik 账户服务器定期续期。试用许可证可在到期前升级，而已过期的实例"
tags:
  - 'licensing'
  - 'chr'
source: https://manual.mikrotik.com/docs/7.24/getting-started/routeros-licensing/chr/chr-licensing
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T15:02:38.837Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "CHR：授权"
---

## 概述 {#overview}

Cloud Hosted Router（CHR）提供四个许可证级别。许可证为永久许可证，即一次购买后可无限期使用。如有需要，永久许可证还可转移至另一个 CHR 实例。
CHR 默认包含完整的 RouterOS 功能集。但是，与其他 RouterOS 版本相比，它采用不同的许可模式。

### CHR 许可证级别 {#chr-license-levels}

CHR 是 RouterOS 的一个版本，专为在虚拟机中运行而设计。它包含四个许可级别，并提供一个 Trial 选项，允许您在 60 天内免费测试任意付费许可级别。

所有付费许可证级别均可享受 60 天免费试用。要获取试用许可证，您必须在 [MikroTik.com](https://mikrotik.com/) 上拥有已注册账户，因为所有 CHR 许可证管理均通过 MikroTik 账户系统进行。

永久许可证是终身许可证：一次购买，即可无限期使用。如有需要，这些许可证也可以转移到另一个 CHR 实例。

许可证直接与 CHR 系统 ID 绑定。

运行中的 CHR 实例会定期连接 MikroTik 账户服务器，以续订其许可证状态。系统会显示必须完成续订的截止时间。如果 CHR 实例无法在截止时间前续订许可证，则会表现得如同 Trial 期限已过，并且不再允许将 RouterOS 升级到较新版本。

要在处于 Free 许可证级别的 CHR 实例上激活 Trial 许可证，**必须**手动运行 `/system/license/renew` 命令，并将 CHR 实例注册到你的 MikroTik.com 账户。

| 许可证 | 速度限制 | 价格 | 说明 |
| :-- | :-- | :-- | :-- |
| Free | 1Mbit | FREE | Free 许可证级别允许 CHR 无限期运行，每个接口的上传限制为 1 Mbps。其他所有 RouterOS 功能均可无限制使用。开始使用时，请下载磁盘镜像，并将其部署为虚拟机或云实例。|
| P1 (Perpetual-1) | 1Gbit | $45 | P1 (Perpetual-1) 允许 CHR 无限期运行。每个接口的上传限制为 1 Gbps。其他所有 RouterOS 功能均可无限制使用。可从 P1 升级到 P10 或 P-Unlimited。以全价购买升级后，先前的许可证会在您的 MikroTik 账户中重新可用。|
| P10 (Perpetual-10) | 10Gbit | $95 | P10 (Perpetual-10) 允许 CHR 无限期运行。每个接口的上传限制为 10 Gbps。其他所有 RouterOS 功能均可无限制使用。P10 可升级到 P-Unlimited。以全价购买升级后，先前的许可证会在您的 MikroTik 账户中重新可用。|
| P-Unlimited | Unlimited | $250 | P-Unlimited (Perpetual-Unlimited) 允许 CHR 无限期运行。它是最高级别的许可证，没有强制限制。|
| 60-day Trial |  | FREE | 除了 Free 许可证外，您还可以使用 60 天试用版评估更高性能级别（P1、P10 或 P-Unlimited）。<br/>需要注册 <a href="https://mikrotik.com" target="_blank" rel="noopener noreferrer">MikroTik.com</a> 账户。可从 CHR 实例申请试用许可证。这会将实例的 System ID 与您的 MikroTik 账户关联，并启用许可证管理和购买功能。<br/>所有付费许可证级别均可试用。试用期自激活之日起 60 天内有效。<br/>到期后，许可证状态将变为 <strong>“Limited upgrades”</strong>，这意味着 RouterOS 无法升级。<br/><strong>注意：</strong>如果您打算购买许可证，请在试用期结束前完成购买。如果到期后 2 个月内未购买，CHR 实例将从您的 MikroTik 账户中移除。在这种情况下，需要重新安装 CHR。<br/>要申请试用许可证，请在 CHR 实例上运行以下命令：<code>/system license renew</code> 系统将提示您输入 MikroTik.com 账户的用户名和密码。（<em><a href="/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters">敏感</a></em>）。 |

:::warning
如果要将永久许可证升级到更高级别，请先将现有许可证转移到另一个 CHR 实例。这样可以防止许可证在升级过程中丢失。
:::

### 许可证说明 {#licensing-notes}

可以克隆或复制正在运行的 CHR 系统，但克隆出的实例会保留原始试用状态。这意味着无法通过创建副本来延长试用期。不过，每个系统仍可独立获得许可证。

要开始新的试用期，请全新安装 CHR，并重新配置 RouterOS。

## System ID 与克隆注意事项 {#system-id-and-cloning-considerations}

从同一磁盘镜像部署多个 CHR 实例时，某些云服务提供商（例如 Linode）可能会为多台机器分配相同的 System ID。
为避免此情况，请在首次启动后、申请试用许可证之前运行以下命令：`/system/license/generate-new-id`

:::warning
该命令只能在运行 Free 许可证级别的 CHR 上使用。在已应用试用或付费许可证后请勿使用，否则可能会阻止后续许可证更新。
:::

## 部署多个实例 {#deploying-multiple-instances}

要运行多个 CHR 实例：

1. 从 MikroTik 网站下载 CHR 磁盘镜像。
2. 为每个虚拟机创建该镜像的独立副本。
3. 在虚拟机监控程序或云平台中，将每个副本部署为独立的虚拟机。

Ensure that copies are created **before** booting or registering the image.

## 永久许可证要求 {#perpetual-license-requirements}

运行中的 CHR 实例必须定期连接 MikroTik 账户服务器，以续订其许可证状态。系统会指示必须完成此操作的截止时间。

> **重要：** 如果 CHR 实例在截止时间前无法访问账户服务器，则其行为将如同试用期已过期。在此状态下，您将无法将 RouterOS 升级到较新版本，也无法修改软件包（例如启用或禁用软件包）。

## IP/Cloud 要求 {#ipcloud-requirement}

IP/Cloud functionality requires a **paid perpetual CHR license**.

## 许可证过期 {#expired-license}

当 CHR 实例未能在“deadline-at”时间之前联系 MikroTik 服务器续订许可证，或 60 天试用期已结束时，即发生 CHR 许可证过期。

许可证过期后，路由器仍以相同级别继续运行，但软件更新和软件包变更将被禁用。

**为已过期的 CHR 实例授权：** 必须使用预付费密钥。

若已过期实例在一定时间内未连接到许可证服务器，将自动从 MikroTik 账户中移除。

## 为 CHR 授权购买预付费密钥 {#purchasing-a-prepaid-key-for-chr-licensing}

### 什么是预付费密钥？ {#what-is-a-prepaid-key}

Prepaid Key 是一种许可证密钥，可提前为 MikroTik 产品（包括 Cloud Hosted Router (CHR)）购买。借助该密钥，您无需立即将其分配给特定设备即可购买许可证。

获得 Prepaid Key 后，您可以使用它升级现有的 CHR System ID，或通过提供设备的 Software ID 将其转换为完整许可证密钥。

### 购买 Prepaid Key {#purchasing-a-prepaid-key}

按照以下步骤购买 Prepaid Key：

1. 访问 [mikrotik.com](https://mikrotik.com/) 并登录账户。
2. 转到**购买 RouterOS 许可证密钥**区域。
3. 选择所需的许可证级别。
4. 选择**预付费密钥**作为密钥类型。
5. 输入要购买的预付费密钥数量。
6. （可选）选择密钥所需的附加功能。
7. 单击**将密钥加入购物车**。
8. 单击**前往结账**完成购买。

![Prepaid Key Purchase](/img/f4486a42a4b502b8.png)

### 完成购买 {#completing-your-purchase}

1. 查看订单详情。
2. 使用**信用卡**（CC）或 **PayPal** 完成付款。

![Prepaid Key Purchase Complete](/img/bcf666707f80bd5b.png)

恭喜！你已成功购买预付费密钥。

![Prepaid Key](/img/90b7ec9f73f89c97.png)

## 注册 CHR 实例 {#registering-a-chr-instance}

首次设置 Cloud Hosted Router（CHR）实例时，该实例会自动获得 Free 许可证。如需获取更高级别的许可证，必须使用您的 MikroTik 账户注册该 CHR 实例。

此注册会将 CHR 的 System ID 关联到您的 MikroTik.com 账户，并为所选许可证级别激活 60 天的 Trial 试用期。

### 开始 Trial 许可证 {#starting-a-trial-license}

#### 使用 WinBox {#using-winbox}

1. 打开 WinBox 并连接到 CHR 实例。
2. 导航到 `/system/license`，然后点击 **Renew License**。

![Free to Trial upgrade](/img/1ece3433b0f958d3.png)
![Free to Trial upgrade](/img/1406e98c414a2426.png)

1. 输入 MikroTik.com 账户凭据，并选择所需的许可证级别。

![Free to Trial upgrade](/img/49c64ffd70ac6937.png)

1. 确认升级。

![Free to Trial upgrade](/img/17c5392525189eba.png)

#### 使用命令行界面（CLI） {#using-the-command-line-interface-cli}

1. 检查当前许可证状态：

```
[admin@MikroTik] > /system/license/print
  system-id: HDlXorQ3f7L
      level: free
```

1. 使用账户凭据和所需级别运行 renew 命令：

```
[admin@MikroTik] > /system/license/renew
account: mymikrotikcomaccount
password: *********************
level: p1
  status: done
```

1. 验证升级是否成功：

```
[admin@MikroTik] > /system/license/print
         system-id: HDlXorQ3f7L        
             level: p1                 
  limited-upgrades: no                 
   next-renewal-at: 2026-06-11 10:55:29
       deadline-at: 2026-07-11 10:55:29
```

>输出确认许可证已升级至 P1，并显示下次续订日期和 Trial 截止日期。

#### 验证 CHR 注册 {#verify-chr-registration}

1. 访问 [mikrotik.com/client](https://mikrotik.com/client/) 并使用你的 mikrotik.com 凭据登录。
2. 在 **CHR LICENCES** 部分中，选择 **All CHR keys**。
3. 将显示你的 CHR 实例及其对应许可证级别的列表。

注册后，CHR System ID 会出现在你的 MikroTik.com 账户的 **All CHR keys** 部分中。

### 获取更高级别的试用 {#acquiring-a-higher-level-trial}

:::warning
无法在同一实例上升级试用许可证级别。
:::

要试用更高许可证级别，请部署新的 CHR 实例，并在注册时选择所需的试用许可证级别。

## 将试用许可证升级为付费许可证 {#upgrading-a-trial-license-to-a-paid-license}

### 付款与许可证升级 {#payment-and-license-upgrade}

从 Trial 许可证升级到 Paid 许可证：

1. 前往 [MikroTik 账户服务器](https://www.mikrotik.com/client)。
2. 在 **CHR LICENCES** 部分，选择 **All CHR keys**。

![All CHR Keys](/img/0796c8d96fffb212.png)

1. 将显示你的 CHR 实例列表及其对应的许可证级别。

![Trial to Paid upgrade](/img/1f7ff45a8b581dc5.png)

1. 在要升级的实例旁，点击 **Upgrade**。

2. 选择所需的许可证级别（可以与当前的试用许可证级别不同）。

![Trial to Paid upgrade](/img/4d67533fee64632e.png)

1. 单击 **Upgrade** 确认。

### 使用预付密钥 {#using-prepaid-keys}

如果有可用的**预付密钥**，可以用它们支付 CHR 许可证费用：

1. 点击 **Pay using Prepaid key**。

![Trial to Paid upgrade](/img/632dab99c602c771.png)

1. 如果没有预付费密钥，或不想使用它们，请点击 **Proceed to checkout**。

### 支付方式 {#payment-methods}

您可以使用以下任一方式付款：

- 信用卡 (CC)。
- PayPal。

![Trial to Paid upgrade](/img/96c08bb88da550cb.png)

## 升级永久许可证等级 {#upgrading-a-perpetual-license-level}

### 前提条件 {#prerequisites}

在开始升级前，请确保您已具备：

- 有效的 MikroTik.com 账户（用户名和密码）。
- 已购买所需 license level 的 Prepaid key。

:::warning
如果要将永久许可证升级到更高级别，请先将现有许可证转移到另一个 CHR 实例。这样可以防止许可证在升级过程中丢失。
:::

你可以将 Cloud Hosted Router（CHR）的 **perpetual** 许可证升级到更高等级。支持以下升级：

- **P1 → P10** 或 **P1 → P-Unlimited**。
- **P10 → P-Unlimited**。

以全价购买升级后，原有许可证仍可在你的账户中使用。

:::info
P-Unlimited（perpetual-unlimited）许可证是当前可用的最高等级。它允许 CHR 无限期运行，且不受强制限制。
:::

### 升级付费永久 CHR 许可证级别 {#upgrading-the-paid-perpetual-chr-license-level}

1. 登录 MikroTik 账户并前往 **All CHR keys**。
2. 选择要升级的 CHR 实例。
3. 点击 **Upgrade**。

    ![License Upgrade Level](/img/21542650d93ae02a.png)

4. 选择所需的许可证级别（P10 或 P-Unlimited），然后点击 **Upgrade**。

    ![License Upgrade Level Select target](/img/b39f329808146f9b.png)

5. 选择支付方式：

- **使用预付费密钥支付** — 如果您有可用的预付费密钥

    ![License Upgrade Level](/img/f36142266c66ad06.png)

- **继续结账** — 如果您希望改用其他付款方式

    ![License Upgrade Level](/img/c7085a9318d31441.png)

1. 选择支付方式：

- 信用卡（CC）。
- PayPal。
    ![许可证升级级别](/img/552157a8db4dc24d.png)

1. 完成支付流程。

您的 CHR 许可证将升级到所选级别，之前的许可证仍会保留在您的账户中，以备日后使用。

:::warning
除 *p-unlimited* 外，您可以升级到任何许可证层级。该层级代表可用的最高级别，无法再升级。
:::

## 许可证转移 {#license-transfer}

每个 Cloud Hosted Router (CHR) 安装都直接绑定到您的 MikroTik 账户。您可以将永久许可证转移到另一个 CHR 实例，前提是两个实例都注册在**同一**账户下。

### 转移限制 {#transfer-restrictions}

| 许可证类型 | 是否可转移？ | 说明 |
|---|---|---|
| 永久许可证 | 是 | 仅可转移到**同一**账户下的另一个 CHR 实例 |
| 预付费密钥（已购买） | 是 | 可通过“Transfer prepaid keys”转移到其他账户 |
| 预付费密钥（来自培训） | 否 | 这些密钥不可转移 |

:::warning
无法将永久许可证转移到已过期的实例。要为已过期的 CHR 实例授权，必须使用预付费密钥。
:::

:::info
转移许可证所依据的实例将保留相同的许可证级别，但状态会变为 **Limited upgrades**（已过期）。该实例仍会以该许可证级别运行，但将无法再获得 RouterOS 升级。
:::

### 前提条件：所需的 CHR 实例 {#prerequisites-required-chr-instances}

转移永久许可证之前，必须具备：

- 拥有要从中转移许可证的原始 CHR 实例。
- 一个注册在 **同一** MikroTik 账户下的目标 CHR 实例。

如果没有第二个 CHR 实例，请先创建一个，然后将其添加到您的账户。

### 转移许可证 {#transferring-a-license}

按照以下步骤转移许可证：

1. **Register the new instance**

  将新的 CHR 实例注册到旧 CHR 所在的同一 MikroTik 账户下。使用以下 CLI 命令：

   ```
   /system/license/renew
   ```

1. **Verify both instances appear in your account**

   确认旧 CHR 机器和新 CHR 机器在您的 MikroTik 账户的 **All CHR keys** 部分中均可见。

2. **Initiate the transfer**

- 前往账户的 **All CHR keys** 部分。

    ![Transfer button location](/img/058eb33e404b299c.png)

  - 对要转移的 System ID，点击 **Transfer** 按钮。

1. **Select the target instance**

   从列表中选择要将许可证转移到的 System ID。

   ![Select target instance](/img/65c83e778685e8ae.png)

2. **Confirm the transfer**

   单击 **Transfer subscription** 完成该过程。

   ![Confirm transfer](/img/d24a244f88c412dd.png)

### 转移错误故障排除 {#troubleshooting-transfer-errors}

如果收到以下错误：
:::danger
*"This key is not eligible for transfer as there is no other valid CHR key that could be upgraded to the license level of this key."*
:::
这意味着您的账户中没有处于试用模式的 CHR 实例来接收该许可证。

:::tip
**解决方法：** 创建一个新的 CHR 实例并将其添加到您的账户。添加后，即可将现有许可证转移到该新实例。
:::

## 许可证续期 {#license-renewal}

CHR 许可需要定期与 MikroTik 许可服务器通信，以保持许可有效。

在 **System > License** 菜单中，路由器会显示两个重要的时间戳：

- **next-renewal-at** — 路由器下次尝试联系 MikroTik 许可服务器的时间。
- **deadline-at** — 必须在此时间之前成功与许可服务器完成通信。

CHR 实例与许可服务器通信的地址为：

`licence.mikrotik.com`

### 续订流程 {#renewal-process}

- **next-renewal-at** 时间过后，路由器每小时尝试续订许可证一次。
- 续订尝试会持续进行，直到服务器成功响应。

### 许可证过期 {#license-expiration}

如果路由器在 **deadline-at** 时间之前无法联系许可证服务器：

- 许可证进入过期状态。
- 不再允许升级 RouterOS。
- 不再允许更改软件包（启用/禁用/安装/移除）。
- 路由器继续以当前许可证级别运行。

### 成功续订 {#successful-renewal}

与许可证服务器成功通信后：

- **next-renewal-at** 时间戳会更新。
- **deadline-at** 时间戳会更新。
