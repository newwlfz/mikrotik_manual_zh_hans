---
title: "RouterOS 降级"
description: "了解如何将 RouterOS 降级到先前的版本，包括降级前检查、架构验证以及分步操作说明。"
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/downgrading-routeros
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "降级 RouterOS"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

可以降级 RouterOS，**但只能降到出厂预装版本**，可用以下命令查看该版本：

```ros
/system/resource/print

          uptime: 1w1d11h11m1s
         version: 7.23.1 (stable)
      build-time: Jan/01/2026 11:11:11
factory-software: 7.20.8
```

:::warning
出厂软件版本是硬件引导程序支持的最旧版本。尝试安装比它更旧的版本可能导致系统严重不稳定，甚至使设备无法使用。
:::

## 降级前检查清单 {#pre-downgrade-checklist}

- **备份所有内容。** 不同主版本之间的配置语法会发生变化。直接降级可能导致配置损坏。继续操作前，请始终生成 [二进制备份（`.backup`）](../getting-started/configuration-management/backup.md) 和 [导出文件（`.rsc`）](../getting-started/configuration-management.md#configuration-export)。
- **安全与稳定性。** 回退到旧版本会使路由器暴露于旧版软件缺陷和已修补的安全漏洞之下。

## 分步降级步骤 {#step-by-step-downgrade-procedure}

1. **验证架构。** 通过 `/system/resource/print` 检查设备的架构类型（查找 `architecture` 字段，例如 `arm64`、`mipsbe`、`mmips`）。
2. **下载软件包。** 从 [MikroTik 下载页面](https://mikrotik.com/download) 下载与该确切架构和目标旧版本对应的“Extra packages”或主软件包 zip。
3. **上传文件。** 通过 WinBox、WebFig 或 FTP 客户端连接到路由器，打开 Files 菜单，然后上传所有必需的 `.npk` 文件。
4. **执行降级。** 在终端中运行降级序列：

   ```ros
   /system/package/downgrade
   ```

5. **重启。** 出现提示时确认该操作。执行 `/system/reboot` 重启路由器——它将解包旧版本，并在降级完成后重新上线。

重启后，运行 `/system/resource/print` 并确认 `version` 字段显示预期的降级目标版本，以验证新版本。
