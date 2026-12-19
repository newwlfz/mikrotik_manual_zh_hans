---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/downgrading-routeros"
sidebar_position: 20
title: "Downgrading RouterOS"
description: 'Learn how to downgrade RouterOS to a previous version, including pre-downgrade checks, architecture verification, and step-by-step instructions.'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/downgrading-routeros
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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

- **Back up everything.** Configuration syntax changes between major versions. A direct downgrade can corrupt settings. Generate a [binary backup (`.backup`)](/docs/getting-started/configuration-management/backup) and an [export file (`.rsc`)](/docs/getting-started/configuration-management#export-the-configuration) before proceeding.
- **Security and stability.** Keep in mind that reverting to legacy versions exposes your router to older software bugs and patched security vulnerabilities.

## Downgrade procedure

1. **Verify the architecture.** Check the `architecture-name` field of `/system/resource/print` (for example `arm64`, `arm`, `mipsbe`, `mmips`, `x86`).
2. **Download the packages.** From the [MikroTik download page](https://mikrotik.com/download), download the **main bundle** for that architecture and your targeted older version — it contains the `routeros-<version>-<architecture>.npk` system package. Check `/system/package/print` for the other packages installed on the router and download each of them in the same target version from the "Extra packages" bundle. On a device with WiFi, this includes the wireless driver package (`wifi-qcom`, `wifi-qcom-ac` or `wireless`, depending on the device); other common extra packages are container, calea and cmr.
3. **Upload the files.** Connect to your router via WinBox, WebFig, or an FTP client, open the Files menu, and upload the `.npk` files: the main `routeros` package and every extra package from step 2.
4. **Run the downgrade.** Execute the command and confirm the prompt:

   ```ros
   /system/package/downgrade
   ```

   The router prompts for a reboot. During the reboot it checks the uploaded packages and downgrades RouterOS to the version they contain.
5. **Wait for the reboot.** The router restarts, unpacks the older version, and comes back online with the downgrade complete.

After the reboot, verify the new version with `/system/resource/print` and confirm that the `version` field shows the expected downgrade target.
