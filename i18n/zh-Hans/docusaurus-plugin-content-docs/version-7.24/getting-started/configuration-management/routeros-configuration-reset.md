---
title: "RouterOS 配置重置"
description: "本页提供重置 MikroTik RouterOS 配置的完整说明，涵盖物理按钮方式和 GUI/CLI 命令。文中详细介绍了每种重置操作对应的 LED 指示灯、backup loader 流程、旧型号上跳线孔的用法，以及用于无线网络接入的 WPS 功能。"
tags:
  - 'reset-configuration'
  - 'led'
source: https://manual.mikrotik.com/docs/7.24/getting-started/configuration-management/routeros-configuration-reset
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "RouterOS 配置重置"
translated_at: "2026-12-13T11:39:08.886Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 如何重置配置 {#how-to-reset-configuration}

要将 RouterOS 恢复为出厂默认设置（包括移除当前密码），请按以下步骤操作：

1. 断开设备电源。
2. 按住复位按钮。

![Reset button](/img/5ead5bc05d6b5895.png)

1. 保持按住按钮的同时，重新为设备接通电源。
2. 观察 LED。其中一个 LED（通常是 USR/User LED）将开始闪烁。
3. 当 LED 开始闪烁时，松开复位按钮。

设备将使用默认配置重启。

## 从 RouterOS 重置 {#reset-from-routeros}

如果仍可访问设备，可以直接从 RouterOS 恢复默认配置：

- Run the following command in the terminal: **`/system/reset-configuration`**

- 或者在 **[WinBox](/docs/management-tools/winbox)** 或 **[WebFig](/docs/management-tools/webfig)** 中导航到 **System → Reset Configuration**。

## 使用复位按钮 {#using-the-reset-button}

MikroTik 设备配有复位按钮，启动时按住该按钮的时间长短不同，可执行多种功能。

:::tip
观看官方 MikroTips 系列视频：[复位序列](https://youtu.be/6Unz92rABs8)。
:::

### 加载备份 RouterBOOT 加载器 {#load-the-backup-routerboot-loader}

在接通电源前按住复位按钮，约 3 秒后松开。这将加载备份 RouterBOOT 加载器。

如果设备因 RouterBOOT 升级失败而无法启动，这会很有用。使用备份加载器启动后，可以在 RouterBOARD 设置中强制使用备份加载器，或从 `.fwf` 文件重新安装 RouterBOOT。

### 重置 RouterOS 配置 {#reset-the-routeros-configuration}

按住 reset 按钮，直到 LED 开始闪烁，然后松开。设备会将 RouterOS 配置重置为出厂默认值。

### Enable CAPs Mode

LED 开始闪烁后，继续按住按钮约 **5 秒**。当 LED 变为常亮时，松开按钮以启用 **[CAPs 模式](/docs/wireless/abgn/capsman)**。

**CAPs mode** 也可以通过命令行启用：`/system/reset-configuration caps-mode=yes`

### 启动 Netinstall 模式 {#start-netinstall-mode}

在给设备上电的同时，按住 reset 按钮。保持按住，直到 LED 序列完成（通常为闪烁 → 常亮 → 熄灭），然后松开。

设备将进入 Netinstall 模式，并开始在网络上搜索 Netinstall 服务器。

:::tip
观看官方 MikroTips 系列视频：[Netinstall](https://youtu.be/gzlLbIf3Dbk)。
:::

有关 Netinstall 的详细说明，请参阅 **[Netinstall 文档](/docs/getting-started/installation-and-upgrade/netinstall)**。

## 复位跳线方法 {#reset-jumper-method}

较旧的 RouterBOARD 型号也配有复位跳线孔。某些设备可能需要打开外壳。RB750/RB951/RB751 的跳线孔位于外壳的其中一个橡胶脚垫下方。

使用金属螺丝刀短接复位跳线，然后启动板卡，直到配置清除：  

![](/img/61678bee6d9ce0df.jpg) ![](/img/1427924e57ac32a1.jpg)

### 旧型号的跳线复位 {#jumper-reset-for-older-models}

The image below shows the location of the Reset Jumper on older RouterBOARDs like RB133C:

![](/img/7710f08056600f89.jpg)

:::danger
配置复位后，请务必取下跳线，否则每次重启都会触发复位！
:::

### WPS

部分设备配有 WPS 按钮，或带有 WPS 功能的复位按钮，可用于简化无线客户端连接，无需手动输入密码。部分型号还支持设备之间的 WPS 同步。
有关特定型号的 WPS 和复位按钮功能信息，请参阅设备的[用户手册](/hardware/)。
