---
sidebar_key: "bridging-and-switching/swos/troubleshooting"
sidebar_position: 5
title: "无法升级 SwOS"
tags:
  - 'swos'
  - 'switchos'
source: https://manual.mikrotik.com/docs/bridging-and-switching/swos/troubleshooting
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "无法升级 SwOS"
---

---

## 概述 {#overview}

支持 SwOS 的 MikroTik 交换机在闪存中存储两个独立的固件镜像：一个**主**（活动）镜像和一个**备份**镜像。启动菜单将备份镜像称为 *primary SwOS*，其版本号以字母 `p` 结尾。正常情况下，设备从主镜像启动。启动固件升级时（无论是通过 Web 界面自动升级，还是通过文件上传手动升级），设备都会将新镜像写入主槽位并重启进入该镜像。

升级失败通常由以下原因之一导致：

- 选择了错误的固件文件（型号或固件分支错误）
- 写入操作中断，导致主镜像损坏
- 网络连接问题导致自动下载无法访问 MikroTik 服务器（Web 浏览器下载固件文件并将其传递给交换机，因此运行浏览器的计算机需要能够访问互联网）
- 在双启动设备上：device-mode 策略限制操作系统切换

仅支持 SwOS 的设备和 dual-boot 设备需要不同的恢复步骤，下文分别说明。

---

## 开始之前 {#before-you-begin}

> **警告：** 本文所述的复位按钮操作将清除当前配置并加载出厂默认设置。继续操作前，请从 **System** 选项卡导出配置备份。

在尝试手动升级前，请确认需要哪个固件文件。每个交换机系列都使用专用的固件二进制文件：跨系列固件文件不可互换，会被拒绝或导致启动失败。设备对应的正确文件可从以下位置获取：

[mikrotik.com Software download centre](https://mikrotik.com/download)

---

## Resolution

### 仅支持 SwOS 的设备（CSS 系列） {#swos-only-devices-css-series}

这些设备不运行 RouterOS，也没有串口控制台启动菜单。恢复依赖于存储在受保护的 flash 分区中的硬件备份固件。

**第 1 步 — 尝试手动上传固件**

在 SwOS Web 界面中转到 **Upgrade** 选项卡，在 **Manual Upgrade** 下选择适用于你的设备型号的正确 `.bin` 固件文件，然后选择 **Upgrade**。写入过程中请勿断电。上传完成后，设备将自动重启。重新加载 Web 界面，并在 **Upgrade** 选项卡中核对 **Current Installed Version** 显示的固件版本。

**第 2 步 — 通过硬件复位启动到备份固件**

如果手动上传失败，或在升级尝试后设备无法访问，可使用复位按钮强制加载备份（主）固件：

1. 断开设备电源。
2. 按住 **Reset** 按钮并重新接通电源。
3. 继续按住该按钮约 5 秒，直到设备完成启动过程。
4. 松开按钮。

设备将加载备份固件并应用出厂默认配置。可通过 **192.168.88.1** 或 DHCP 分配的地址访问。

**第 3 步 — 重试手动上传固件**

设备在备用固件上可访问后，从步骤 1 开始重复手动升级过程。备用固件环境提供一个干净的状态，在此基础上升级更有可能成功。

---

### 备份镜像正在运行 {#backup-image-is-running}

当设备运行备份镜像时，Web 界面会显示消息“正在运行 SwOS 的备份版本，请更新 SwOS 以获得完整功能。”，并且版本号在 **Upgrade** 选项卡中显示为以字母 `p` 结尾。请从 **Upgrade** 选项卡安装主镜像。

如果备份镜像的版本与最新发行版相同，自动检查会报告“SwOS 已是最新版本”，并且 **Download & Upgrade** 按钮会保持禁用。此时，请下载该型号所属固件系列的 `.bin` 文件，然后通过 **Manual Upgrade** 安装。对于 CRS 型号，文件名中同样包含 `css`：CRS326-24G-2S+ 对应的文件名为 `swos-css326-<version>.bin`。

---

### 双启动设备（CRS 系列） {#dual-boot-devices-crs-series}

双启动设备同时存储 SwOS 和 RouterOS，可启动进入任一操作系统。这提供了额外的恢复途径，包括通过 RouterOS CLI 进行升级。

**第 1 步 — 尝试手动上传固件**

与仅运行 SwOS 的设备一样，首先通过 SwOS Web 界面中的 **Upgrade** 选项卡，使用适用于你的设备的正确固件文件尝试手动升级。

**步骤 2 — 通过串口控制台启动进入备用 SwOS**

如果手动上传失败，请使用串口控制台线缆连接到设备，参数如下：

| 参数 | 值 |
| --- | --- |
| 波特率 | 115200 |
| 数据位 | 8 |
| 停止位 | 1 |
| 校验位 | 无 |
| 流控制 | 无 |

在启动菜单提示符处，选择：

```text
p - boot primary SwOS
```

这会加载出厂备份的 SwOS 镜像。设备可访问后，按第 1 步所述重新尝试手动上传固件。

**第 3 步 — 通过复位按钮启动到 RouterOS（无控制台访问）**

如果没有可用的串口控制台端口，或者手边没有线缆，可以使用复位按钮强制设备进入 RouterOS：

1. 在设备通电的情况下，按住 **Reset** 按钮。
2. 保持按住，直到 user LED 开始闪烁（约 5 秒）。
3. 松开按钮。

设备会将 RouterOS 配置恢复为出厂默认值，并引导进入 RouterOS。

> **警告：** 此操作会重置 RouterOS 配置。如果设备此前运行 RouterOS，请在继续操作前确认已有 RouterOS 配置备份。

**第 4 步 — 从 RouterOS CLI 升级 SwOS**

启动进入 RouterOS 后，即可直接升级 SwOS，无需使用 Web 界面。以下命令会为设备获取并安装可用的最新 SwOS 固件：

```ros
/system swos upgrade
```

此命令需要访问互联网，以便从 MikroTik 的更新服务器解析并下载正确的固件包。执行前请确认网络连通性。

**步骤 5：Device-mode 限制**

`device-mode` 策略限制双启动硬件上 SwOS 与 RouterOS 之间的操作系统切换。如果升级命令失败或系统切换被阻止，请使用以下命令显式允许该切换：

```ros
/system/device-mode/update routerboard=yes
```

在重新尝试 SwOS 升级或切回 SwOS 之前，必须在 RouterOS 中执行该命令。请通过对设备的物理操作（按键或断电重启）确认该更改，具体请参阅[设备模式](../../system-information-and-utilities/device-mode.md)。

**步骤 6 — 返回 SwOS**

通过 RouterOS 成功更新 SwOS 固件后，将默认启动目标设置回 SwOS 并重启设备：

```ros
/system routerboard settings set boot-os=swos
/system reboot
```

设备将重新启动并加载新安装的 SwOS 固件。
