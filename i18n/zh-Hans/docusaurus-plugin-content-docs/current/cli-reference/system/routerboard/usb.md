---
sidebar_key: "cli-reference/system/routerboard/usb"
title: "usb"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/usb
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/routerboard/usb 
**条件：** !i386, !i386, !powerpc
**类型：** 设置目录

RouterBOARD 设备的 USB 设置。这些设置仅出现在具备相应硬件的板卡上（可切换的 USB 路由、micro USB 端口）；在其他板卡上，`print` 不显示任何内容。详情请参阅 [USB 功能](../../../hardware/usb-features.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum (USB-type-A | mini-PCIe | auto)">
Routing of the shared USB lines on boards with switchable USB port routing:
- `auto` (default) - During RouterOS startup, check whether a USB device is present in the mini-PCIe slot. If present, use the device in the mini-PCIe slot; if not, use the external USB Type-A port.
- `USB-type-A` - Use the USB devices connected to the USB Type-A connector.
- `mini-PCIe` - Route the USB lines to the mini-PCIe slot.
</ArgTableRow>
<ArgTableRow arg="usb-mode" typ="enum (automatic | force-host) { automatic:0, force-host:1 }">
Mode of the micro USB port (RB2011 series, CRS1xx series, mAP):
- `automatic` (default) - The port works in host mode when a USB device is attached through a USB OTG cable.
- `force-host` - Force host mode, which some vendor cables need before the connected device is recognized.
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="auto-type" typ="enum (USB-type-A | mini-PCIe)"></ArgTableRow>
<ArgTableRow arg="bootstrap" typ="enum (host-mode | device-mode) { host-mode:0, device-mode:1 }"></ArgTableRow>
</ArgTable>
