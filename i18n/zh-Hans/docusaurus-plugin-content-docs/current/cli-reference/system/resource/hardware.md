---
sidebar_key: "cli-reference/system/resource/hardware"
title: "hardware"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/hardware
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/resource/hardware 
**条件：** !powerpc, !smips
**类型：** 目录
通过 PCI、USB 或 SCSI 总线检测到的硬件设备。在没有此类总线的板卡上为空（例如 hAP ax²）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">inactive: the device is present but not active</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="device-name" typ="string">Name of the device as reported by its firmware (name column refinement)</ArgTableRow>
<ArgTableRow arg="location" typ="string">Device location in the system topology</ArgTableRow>
<ArgTableRow arg="parent" typ="enum">Parent bus or controller</ArgTableRow>
<ArgTableRow arg="type" typ="enum (usb | pci | scsi | serial)">Bus type of the device: `usb`, `pci`, `scsi` or `serial`</ArgTableRow>
<ArgTableRow arg="vendor" typ="string">Device vendor name</ArgTableRow>
<ArgTableRow arg="name" typ="string">Device name or model</ArgTableRow>
<ArgTableRow arg="category" typ="string">Device category</ArgTableRow>
<ArgTableRow arg="serial-number" typ="string">Device serial number</ArgTableRow>
<ArgTableRow arg="vendor-id" typ="string">Vendor identifier (VID)</ArgTableRow>
<ArgTableRow arg="device-id" typ="string">Device identifier (PID / Device ID)</ArgTableRow>
<ArgTableRow arg="speed" typ="string">Negotiated device speed</ArgTableRow>
<ArgTableRow arg="ports" typ="num">Number of ports provided by the device</ArgTableRow>
<ArgTableRow arg="usb-version" typ="string">Supported USB version</ArgTableRow>
<ArgTableRow arg="manufacturer-reported-max-power" typ="string">Maximum power draw reported by the device (for example a USB modem)</ArgTableRow>
<ArgTableRow arg="overcurrent" typ="num" syscap="usb-hub"></ArgTableRow>
<ArgTableRow arg="irq" typ="num">Assigned interrupt number</ArgTableRow>
<ArgTableRow arg="memory" typ="multi { range: composite { min: num
, max: num
 }
 }">Memory window assigned to the device</ArgTableRow>
<ArgTableRow arg="io" typ="multi { range: composite { min: num
, max: num
 }
 }">I/O window assigned to the device</ArgTableRow>
<ArgTableRow arg="owner" typ="string">Subsystem or driver owning the device</ArgTableRow>
<ArgTableRow arg="device-path" typ="multi { path: string
 }">Device path from root bus to endpoint</ArgTableRow>
</ArgTable>
