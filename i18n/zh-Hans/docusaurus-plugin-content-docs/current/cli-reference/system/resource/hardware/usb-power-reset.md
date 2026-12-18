---
sidebar_key: "cli-reference/system/resource/hardware/usb-power-reset"
sidebar_position: 5
title: "usb-power-reset"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/hardware/usb-power-reset
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/resource/hardware/usb-power-reset 
**条件：** !powerpc, !smips, i386
**类型：** 命令
对 USB 端口执行断电重启：断电 `duration` 后重新上电（无需重启路由器即可复位工作异常的调制解调器和驱动器）。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="duration" typ="time">Power-off duration before re-enabling USB</ArgTableRow>
<ArgTableRow arg="bus" typ="num">USB bus number (as shown by `/system/resource/hardware`)</ArgTableRow>
<ArgTableRow arg="slot" typ="num">USB slot number on the bus</ArgTableRow>
</ArgTable>
