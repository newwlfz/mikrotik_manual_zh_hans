---
sidebar_key: "cli-reference/system/routerboard/usb"
title: "usb"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/usb
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/routerboard/usb 
**Conditions:** !i386, !i386, !powerpc
**类型：** Settings Directory

RouterBOARD 设备的 USB 设置。这些设置仅出现在具备相应硬件的板卡上（可切换的 USB 路由、micro USB 端口）；在其他板卡上，`print` 不显示任何内容。详情请参阅 [USB 功能](/docs/hardware/usb-features)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum (USB-type-A | mini-PCIe | auto)">
在支持 USB 端口路由切换的板卡上，共享 USB 线路的路由方式：
- `auto`（默认）：RouterOS 启动时检查 mini-PCIe 插槽中是否存在 USB 设备。若存在，则使用 mini-PCIe 插槽中的设备；若不存在，则使用外部 USB Type-A 端口。
- `USB-type-A`：使用连接到 USB Type-A 连接器的 USB 设备。
- `mini-PCIe`：将 USB 线路路由到 mini-PCIe 插槽。
</ArgTableRow>
<ArgTableRow arg="usb-mode" typ="enum (automatic | force-host) { automatic:0, force-host:1 }">
micro USB 端口模式（RB2011 系列、CRS1xx 系列、mAP）：
- `automatic`（默认）：通过 USB OTG 线缆连接 USB 设备时，该端口以主机模式工作。
- `force-host`：强制使用主机模式；某些厂商的线缆需要此模式才能识别已连接的设备。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="auto-type" typ="enum (USB-type-A | mini-PCIe)"></ArgTableRow>
<ArgTableRow arg="bootstrap" typ="enum (host-mode | device-mode) { host-mode:0, device-mode:1 }"></ArgTableRow>
</ArgTable>
