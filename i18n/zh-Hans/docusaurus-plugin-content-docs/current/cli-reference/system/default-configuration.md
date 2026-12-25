---
sidebar_key: "cli-reference/system/default-configuration"
title: "default-configuration"
source: https://manual.mikrotik.com/docs/cli-reference/system/default-configuration
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## system/default-configuration 
**类型：** 设置目录

显示设备的默认配置脚本。请参阅[默认配置](../../getting-started/configuration-management/default-configurations.md)。

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="script" typ="string">设备的默认配置脚本。RouterOS 在安装后以及在不使用 `no-defaults=yes` 或 `run-after-reset` 的情况下重置配置后运行该脚本。以 `#|` 开头的行概述该脚本所设置的内容。`:if ($action = "apply")` 下的命令用于创建配置，`:if ($action = "revert")` 下的命令用于移除配置。</ArgTableRow>
<ArgTableRow arg="caps-mode-script" typ="string">CAP 配置脚本，当重置启动 CAPs 模式（`/system/reset-configuration caps-mode=yes` 或使用重置按钮）时，使用该脚本代替 `script`。它将以太网接口添加到网桥 `bridgeLocal`，在网桥上添加 DHCP Client，并将无线接口设置为由 CAPsMAN 管理。</ArgTableRow>
<ArgTableRow arg="wps-sync-mode-script" typ="string" syscap="wpssync"></ArgTableRow>
<ArgTableRow arg="custom-script" typ="string">自定义默认配置脚本（如果已安装，例如通过 Netinstall 或 TR-069 安装）。它会替换 `script`。未安装时为空。</ArgTableRow>
</ArgTable>
