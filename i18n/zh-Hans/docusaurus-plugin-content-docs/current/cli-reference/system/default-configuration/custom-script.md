---
sidebar_key: "cli-reference/system/default-configuration/custom-script"
sidebar_position: 2
title: "custom-script"
source: https://manual.mikrotik.com/docs/cli-reference/system/default-configuration/custom-script
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T19:50:39.624Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/default-configuration/custom-script
**类型：** 设置目录

显示自定义默认配置脚本（如果已安装）。自定义脚本会替换 MikroTik 的默认配置：在重置配置时运行（`/system/reset-configuration`，即 TR-069 FactoryReset RPC）。可通过 Netinstall 或 TR-069 Download RPC（`X MIKROTIK Factory Configuration File`）安装。下载该脚本后，`/system/default-configuration/print` 仍会显示 MikroTik 的脚本，而 `/export` 的开头会有一条注释，说明已安装自定义脚本。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="custom-script" typ="string">Text of the custom default configuration script. Empty when none is installed.</ArgTableRow>
</ArgTable>
