---
title: "默认配置密码"
description: "查找刚出厂或完全重置后的 MikroTik RouterOS 设备的默认登录凭据。"
source: https://manual.mikrotik.com/docs/7.25/getting-started/configuration-management/default-configuration-passwords
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "默认配置密码"
translated_at: "2026-12-17T03:12:23.456Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MikroTik 设备出厂时带有默认配置，其中包含预设密码。执行标准系统重置后，同一密码会重新应用。首次访问设备时，必须了解如何找到该密码。

:::tip[观看官方讲解视频]
[默认密码：为什么？！](https://www.youtube.com/watch?v=mq7nIIILrVc) — 简要说明 MikroTik 设备现在为何出厂即带有唯一密码。
:::

较早的 MikroTik 型号通常使用用户名 `admin`，且没有密码——登录时输入 `admin`，在提示时按 **Enter**。较新的型号在制造时为每台设备设置了唯一的默认密码。

:::note[定制品牌设备]
定制品牌或 OEM 设备的默认密码可能不同。如果找不到标准贴纸，仍可使用 **[Netinstall 工具](/docs/getting-started/installation-and-upgrade/netinstall)** 重置设备。
:::

## 在哪里找到密码 {#where-to-find-the-password}

默认密码会印在以下几个物理位置：

- 设备本体上，位于序列号贴纸上
- 设备包装上，同样位于序列号贴纸上
- 产品包装盒内随附的纸质 Quick Guide 上

部分 MikroTik [室内无线](https://mikrotik.com/products/indoor-wireless)设备（例如 [hAP ac³](https://mikrotik.com/product/hap_ac3) 和 [hAP ax³](https://mikrotik.com/product/hap_ax3)）设有专门的**产品信息仓**——设备底部的一小块面板，里面存放着印有默认凭据的贴纸。请在以太网端口附近或 RF 接头盖下方寻找该信息仓。打开面板，即可看到内侧贴纸上印有的序列号和默认密码。

:::warning

联系技术支持前，请务必检查这些贴纸。密码仅印在实物材料上，不会以数字形式存储在任何在线系统中。
:::

## 如果找不到密码 {#if-you-cannot-find-the-password}

如果贴纸缺失或无法辨认，请联系提供该设备的 MikroTik 经销商。请提供设备序列号，以及购买该设备时的卖家或店铺名称。经销商维护有密码数据库，可根据序列号检索默认密码。

:::tip

观看视频指南：[用于无缝配置的机密 CSV 密码文件](https://www.youtube.com/watch?v=q9F871KkGBw) ——了解如何使用 CSV 密码文件自动完成设备设置。
:::

如果无法联系经销商，或无法找回密码，仍可通过使用 **[Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)** **重新安装 RouterOS**，或执行 **[完全配置重置](/docs/getting-started/configuration-management/routeros-configuration-reset)**，以恢复访问。

:::tip[使用 Flashfig 批量配置]

批量部署多台设备时，请使用 Flashfig 工具：

- [使用 Flashfig 批量配置 MikroTik](https://www.youtube.com/watch?v=gticPeOdN54) (Windows)
- [在 Linux 上使用 Flashfig 批量配置 MikroTik](https://www.youtube.com/watch?v=xasM81Qc11g) (Linux)
:::
