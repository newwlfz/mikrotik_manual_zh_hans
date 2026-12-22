---
sidebar_key: "cli-reference/system/resource/hardware/usb-power-reset"
sidebar_position: 5
title: "usb-power-reset"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/hardware/usb-power-reset
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/resource/hardware/usb-power-reset 
**条件：** !powerpc, !smips, i386
**类型：** 命令
对 USB 端口执行断电重启：断电 `duration` 后重新上电（无需重启路由器即可复位工作异常的调制解调器和驱动器）。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="duration" typ="time">重新启用 USB 前的断电持续时间</ArgTableRow>
<ArgTableRow arg="bus" typ="num">USB 总线编号（如 `/system/resource/hardware` 所示）</ArgTableRow>
<ArgTableRow arg="slot" typ="num">总线上的 USB 插槽编号</ArgTableRow>
</ArgTable>
