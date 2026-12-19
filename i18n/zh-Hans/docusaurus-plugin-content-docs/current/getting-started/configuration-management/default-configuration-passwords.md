---
sidebar_key: "getting-started/configuration-management/default-configuration-passwords"
sidebar_position: 2
title: "默认配置密码"
description: "查找刚出厂或完全重置后的 MikroTik RouterOS 设备的默认登录凭据。"
source: https://manual.mikrotik.com/docs/getting-started/configuration-management/default-configuration-passwords
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:45:46.251Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "默认配置密码"
---

MikroTik 设备出厂时带有默认配置，其中包括为 `admin` 用户预设的密码。除非重置时保留用户，否则[配置重置](/docs/getting-started/configuration-management/routeros-configuration-reset)会再次应用相同的密码。首次登录需要此密码。

:::tip[观看官方讲解]
[默认密码：为什么？！](https://www.youtube.com/watch?v=mq7nIIILrVc) — 简要概述 MikroTik 设备如今为何出厂即带有唯一密码。
:::

较早的 MikroTik 型号通常使用用户名 `admin` 且没有密码：登录时输入 `admin`，在提示输入密码时按 **Enter**。较新的型号在出厂时为每台设备生成唯一的默认密码。对于没有默认密码的设备，RouterOS 会在首次登录时要求你设置密码。

:::note[定制品牌设备]
定制品牌或 OEM 设备可能使用不同的默认密码。如果找不到标准贴纸，仍可使用 **[Netinstall 工具](/docs/getting-started/installation-and-upgrade/netinstall)**重置设备。
:::

如果贴纸上的密码在他人之前配置过的设备上无法使用，请使用 [reset button](/docs/getting-started/configuration-management/routeros-configuration-reset) 重置配置。除非安装了自定义默认配置，否则重置后会重新应用默认密码。

## 在哪里查找密码 {#where-to-find-the-password}

默认密码会印在以下几个物理位置：

- 设备本体上，位于序列号贴纸上
- 设备包装上，同样位于序列号贴纸上
- 产品包装盒内随附的纸质 Quick Guide 上

部分 MikroTik [室内无线](https://mikrotik.com/products/indoor-wireless)设备（例如 [hAP ac³](https://mikrotik.com/product/hap_ac3) 和 [hAP ax³](https://mikrotik.com/product/hap_ax3)）设有专门的**产品信息仓**——设备底部的一小块面板，里面存放着印有默认凭据的贴纸。请在以太网端口附近或 RF 接头盖下方寻找该信息仓。打开面板，即可看到内侧贴纸上印有的序列号和默认密码。

:::warning

联系支持前，务必检查这些贴纸。默认密码不存在公开查询渠道。唯一的数字来源是供应设备的经销商所保存的密码数据库（见下一节）。
:::

## 如果找不到密码 {#if-you-cannot-find-the-password}

如果贴纸缺失或无法辨认，请联系提供该设备的 MikroTik 经销商。请提供设备序列号，以及购买该设备时的卖家或店铺名称。经销商维护有密码数据库，可根据序列号检索默认密码。

:::tip

观看视频指南：[用于无缝配置的机密 CSV 密码文件](https://www.youtube.com/watch?v=q9F871KkGBw) — 了解如何使用 CSV 密码文件实现设备自动配置。
:::

如果无法联系到经销商，或者无法找回密码，仍可通过使用 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 重新安装 RouterOS 来重新获得访问权限。仅当密码是在交付之后被更改的情况下，[配置重置](/docs/getting-started/configuration-management/routeros-configuration-reset) 才有帮助：它会恢复默认密码，而不是其他密码。

## 在脚本中使用默认密码 {#use-the-default-password-in-a-script}

默认配置脚本从只读变量 `$defconfPassword` 中获取密码，当该变量为空时不设置密码。
要查看这一点，请在 `/system/default-configuration/print` 的输出中查找 `$defconfPassword`。使用 Netinstall 安装的自定义默认配置脚本可以使用同一变量，因此自定义配置会保留设备上打印的密码。

:::tip[使用 FlashFig 批量配置]

如需大规模部署多台设备，请使用 FlashFig 工具：

- [使用 FlashFig 批量配置 MikroTik](https://www.youtube.com/watch?v=gticPeOdN54)（Windows）
- [在 Linux 上使用 FlashFig 批量配置 MikroTik](https://www.youtube.com/watch?v=xasM81Qc11g)（Linux）
:::
