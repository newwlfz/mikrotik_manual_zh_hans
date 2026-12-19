---
sidebar_key: "getting-started/routeros-licensing"
title: "RouterOS 许可证密钥"
description: "RouterOS 许可在 MikroTik 硬件、x86 和 Cloud Hosted Router（CHR）上的工作方式：Software ID 和 System ID、如何查看路由器的许可证，以及各平台的指南。"
tags:
  - 'licensing'
  - 'mikrotik-hardware'
  - 'chr'
source: https://manual.mikrotik.com/docs/getting-started/routeros-licensing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "RouterOS 许可证密钥"
---

每个 RouterOS 安装都以某个许可级别运行，该级别设定了若干限制：例如在 MikroTik 硬件和 x86 上，限制隧道数量和 HotSpot 用户数；在 Cloud Hosted Router（CHR）上，限制接口速度和云服务。

许可证绑定到安装的标识符：

- **Software ID** 用于 MikroTik 硬件（RouterBOARD）和 x86 系统。
- **System ID** 用于 CHR。

获取许可证的方式取决于平台：

| 平台 | 标识符 | 授权方式 | 指南 |
| :-- | :-- | :-- | :-- |
| MikroTik 硬件 | Software ID | 许可证已预装；可购买更高级别的许可证 | [MikroTik 硬件授权](/docs/getting-started/routeros-licensing/mikrotik-hardware) |
| x86（PC） | Software ID | 24 小时试用，之后可使用免费演示许可证，或将购买的许可证密钥粘贴到路由器中 | [x86 授权](/docs/getting-started/routeros-licensing/x86) |
| CHR | System ID | 默认使用免费级别；试用级别和付费级别可通过 MikroTik.com 账户获取 | [CHR 授权](/docs/getting-started/routeros-licensing/chr/chr-licensing) |

## 检查路由器许可证 {#check-the-license-of-a-router}

[`/system/license`](/docs/cli-reference/system/license) 菜单显示标识符和许可证级别。相同信息也可在 [WinBox](/docs/management-tools/winbox) 和 [WebFig](/docs/management-tools/webfig) 的 License 菜单中查看。

在 MikroTik 硬件上，`nlevel` 是许可证级别编号，`features` 列出已授权的额外功能：

```text
[admin@MikroTik] > /system/license/print
  software-id: ABCD-1234
       nlevel: 5
     features:
```

在 CHR 上，`level` 是 CHR 许可证级别：

```text
[admin@MikroTik] > /system/license/print
  system-id: HDlXorQ3f7L
      level: free
```

## 安装指南 {#installation-guides}

- [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)：在 MikroTik 硬件上重新安装或恢复 RouterOS。
- [x86 安装](/docs/getting-started/installation-and-upgrade/install/x86-installation)：通过 USB 驱动器或使用 Netinstall 进行 x86 安装。
- [CHR 安装](/docs/getting-started/installation-and-upgrade/install/chr-installation)：在受支持的虚拟化平台和云平台上安装 CHR。
