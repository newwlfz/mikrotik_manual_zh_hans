---
title: "文档更新 - 2026 年 10 月 7 日"
date: 2026-10-07T00:00:00.000Z
slug: /changelog-2026-10-07
source: https://manual.mikrotik.com/changelog/changelog-2026-10-07
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 7 日"
---

2026 年 10 月 7 日文档变更摘要。

## 管理工具 {#management-tools}

-   **[SSH](/docs/management-tools/ssh/)**、**[ssh-exec](/docs/cli-reference/system/ssh-exec/)**：执行细节已在实验室路由器上验证：多行远程命令在 RouterOS 7.25 及更高版本上执行（SSH 服务器仍不提供伪终端）。`exit-code` 是远程命令 shell 报告的退出码，而 RouterOS 命令失败时会以错误文本形式返回到 `output` 中。`ssh-exec` 示例已更正，使用 `monitor ... once as-value` 读取链路状态。
-   **[CMR](/docs/management-tools/cmr/)**：新增“run-script 权限”章节：通过 `/cmr/device/run-script` 发送的脚本会在每个客户端上以 `read`、`write`、`test` 和 `reboot` 策略运行，无需用户会话。需要其他策略的命令会失败并提示“not enough permissions (9)”——例如 `/user add` 需要 `policy`，`/tool sniffer` 需要 `sniff`，因此 `/export` 也会失败。敏感值会掩码为 `*`，但可以设置。由 `run-script` 创建的脚本和调度器条目会以相同的四项策略和 `*sys` 所有者保存，更宽泛的策略会缩减回这四项策略。

## 无线 {#wireless}

-   **[Wi-Fi](/docs/wireless/wifi/)**：`authentication-types` 列表现已包含 `wpa3-psk-gd`，并重写了默认值说明：配置密码短语后，默认值集合取决于 Wi-Fi 标准、频段和模式——6-7 GHz AP 默认为 WPA3-PSK 和 GD，2.4/5 GHz 的 WiFi 7 AP 默认为 WPA2/WPA3-PSK 和 GD，WiFi 5/6 AP 默认为 WPA2-PSK，而 station 默认为 WPA/WPA2-PSK。

## 硬件 {#hardware}

-   **[PoE](/docs/hardware/poe-out/)**：全局设置和监控表已与 CLI 参考同步：新增了 `poe-in-max-power`、`jack-max-power` 和 `2pin-max-power` 变体、按供电来源划分的 `poe-out-max-power` 行，以及只读的 PoE 控制器固件 `version`。监控部分新增了 `port-type` 和 `poe-voltage` 字段、更新后的 `poe-out-status` 列表（`no-valid-PSU`、`lldp-power-off`、`low-voltage-pd-detected` 等），以及关于通过 PoE-In 供电的设备上“power-limiting port”状态的说明。
