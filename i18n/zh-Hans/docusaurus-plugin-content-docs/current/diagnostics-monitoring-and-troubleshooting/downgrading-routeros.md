---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/downgrading-routeros"
sidebar_position: 20
title: "RouterOS 降级"
description: "了解如何将 RouterOS 降级到先前的版本，包括降级前检查、架构验证以及分步操作说明。"
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/downgrading-routeros
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "RouterOS 降级"
---

有两个限制决定可以降级到哪个版本。第一个是硬件支持的最低 RouterOS 版本；第二个是 Device-mode 的 `allowed-versions` 列表，不在该列表中的版本会被阻止安装，除非已启用 `install-any-version`。使用以下命令检查最低版本：

```ros
/system/resource/print
                   uptime: 2m18s
                  version: 7.26beta1
               build-time: 2026-10-01 13:29:47
          minimum-version: 7.0.9
              free-memory: 681.8MiB
             total-memory: 1024.0MiB
                      cpu: ARM64
                cpu-count: 4
            cpu-frequency: 864MHz
                 cpu-load: 3%
           free-hdd-space: 91.8MiB
          total-hdd-space: 128.0MiB
  write-sect-since-reboot: 64
         write-sect-total: 266154
               bad-blocks: 0%
        architecture-name: arm64
               board-name: hAP ax^2
                 platform: MikroTik
```

`minimum-version` 字段是硬件引导程序支持的最旧 RouterOS 版本。具体值取决于设备。在较旧的输出中，同一个值可能显示为 `factory-software`；请将其视为完全相同的字段。

:::warning
尝试安装低于 `minimum-version` 的版本可能导致严重的系统不稳定，甚至使设备无法启动。
:::

RouterOS 还会拒绝版本不在 Device-mode `allowed-versions` 列表中的软件包。在 `/system/device-mode/print` 中检查该列表；目标版本不在其中时会失败并提示 `will not install package ... not allowed by device-mode`。在 [Device mode](/docs/system-information-and-utilities/device-mode) 中启用 `install-any-version` 可允许安装此类目标版本。

## 开始之前 {#before-you-start}

- **备份所有内容。** 配置语法在不同主版本之间会发生变化。直接降级可能损坏设置。操作前请生成 [二进制备份（`.backup`）](/docs/getting-started/configuration-management/backup) 和 [导出文件（`.rsc`）](/docs/getting-started/configuration-management#export-the-configuration)。
- **安全与稳定性。** 请注意，回退到旧版本会使路由器面临旧版软件缺陷和已修复的安全漏洞。

## 降级步骤 {#downgrade-procedure}

1. **确认架构。** 检查 `/system/resource/print` 的 `architecture-name` 字段（例如 `arm64`、`arm`、`mipsbe`、`mmips`、`x86`）。
2. **下载软件包。** 从 [MikroTik 下载页面](https://mikrotik.com/download) 下载该架构和目标旧版本的**主软件包**——其中包含 `routeros-<version>-<architecture>.npk` 系统软件包。通过 `/system/package/print` 查看路由器上安装的其他软件包，并从“Extra packages”软件包中下载相同目标版本的每个软件包。在带 WiFi 的设备上，其中包括无线驱动程序包（`wifi-qcom`、`wifi-qcom-ac` 或 `wireless`，取决于设备）；其他常见的额外软件包有 container、calea 和 cmr。
3. **上传文件。** 通过 WinBox、WebFig 或 FTP 客户端连接到路由器，打开 Files 菜单，上传 `.npk` 文件：主 `routeros` 软件包以及第 2 步中的每个额外软件包。
4. **执行降级。** 运行命令并确认提示：

   ```ros
   /system/package/downgrade
   ```

   路由器会提示重启。重启期间，它会检查上传的软件包，并将 RouterOS 降级到这些软件包所包含的版本。
5. **等待重启。** 路由器重新启动，解包旧版本，然后重新上线，降级完成。

重启后，使用 `/system/resource/print` 验证新版本，并确认 `version` 字段显示预期的降级目标版本。
