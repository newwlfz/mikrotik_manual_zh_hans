---
sidebar_key: "getting-started/configuration-management/routeros-configuration-reset"
sidebar_position: 5
title: "RouterOS 配置重置"
description: "使用 reset 按钮或从 RouterOS 将 MikroTik 设备重置为默认配置，并使用该按钮加载备份 RouterBOOT loader、启动 CAPs 模式或 Netinstall。"
tags:
  - 'reset-configuration'
  - 'led'
source: https://manual.mikrotik.com/docs/getting-started/configuration-management/routeros-configuration-reset
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "RouterOS 配置重置"
---

配置重置会删除当前配置，包括用户及其密码（除非通过 `keep-users=yes` 保留），并让设备以其[默认配置](/docs/getting-started/configuration-management/default-configurations)启动（若已安装自定义默认配置，则使用该配置）。`admin` 用户会恢复其默认密码：设备上印制的密码；若设备未印制密码，则为空（参见[默认配置密码](/docs/getting-started/configuration-management/default-configuration-passwords)）。

- 若仍能登录，请从 RouterOS 执行重置。
- 若无法登录（例如密码丢失），请使用 reset 按钮。

## 从 RouterOS 重置 {#reset-from-routeros}

如果仍可访问设备，可以直接从 RouterOS 恢复默认配置：

- 在终端中运行 `/system/reset-configuration`。
- 或者在 [WinBox](/docs/management-tools/winbox) 或 [WebFig](/docs/management-tools/webfig) 中打开 **System → Reset Configuration**。

该命令会重置用户和 `admin` 密码，先保存备份，并提供保留用户、跳过默认配置或运行自定义脚本的选项。详情请参阅 [重置配置](./docs/getting-started/configuration-management/#reset-the-configuration)。

## 使用复位按钮复位 {#reset-with-the-reset-button}

要通过复位按钮将 RouterOS 恢复为出厂默认设置：

1. 断开设备电源。
2. 按住 reset 按钮。
3. 按住按钮的同时，为设备重新通电。
4. 观察 LED。其中一个 LED（通常是 USR 或 User LED）开始闪烁。
5. 当 LED 开始闪烁时，松开 reset 按钮。

![Back panel of a router with the Reset button between the Power and User LEDs](/img/5ead5bc05d6b5895.png)

设备将以默认配置启动。

## reset 按钮的其他功能 {#other-reset-button-functions}

`reset` 按钮的作用不止是重置配置。具体行为取决于设备启动时按住按钮的时长。

:::tip
观看官方 MikroTips 系列视频：[复位序列](https://youtu.be/6Unz92rABs8)。
:::

### 加载备份 RouterBOOT 引导程序 {#load-the-backup-routerboot-loader}

在接通电源前按住复位按钮，约 3 秒后松开。这将加载备份 RouterBOOT 加载器。

当设备因 RouterBOOT 升级失败而无法启动时使用此方法。设备通过备份加载器启动后，可以在 RouterBOARD 设置中强制使用备份加载器，或从 `.fwf` 文件重新安装 RouterBOOT。

### 重置 RouterOS 配置 {#reset-the-routeros-configuration}

在设备上电时按住复位按钮，直到 LED 开始闪烁，然后松开。设备会将 RouterOS 配置重置为出厂默认设置。

### Enable CAPs mode

LED 开始闪烁后，再继续按住按钮约 **5 秒**。当 LED 变为常亮时，松开按钮以启用 CAPs 模式（请参阅 [WiFi CAPsMAN](/docs/wireless/wifi/capsman)；对于 `wireless` 软件包，请参阅 [CAPsMAN](/docs/wireless/abgn/capsman)）。

**CAPs mode** 也可以通过命令行启用：`/system/reset-configuration caps-mode=yes`

### 启动 Netinstall 模式 {#start-netinstall-mode}

在给设备上电的同时，按住 reset 按钮。保持按住，直到 LED 序列完成（通常为闪烁 → 常亮 → 熄灭），然后松开。

设备进入 Netinstall 模式，并在网络中搜索 Netinstall 服务器。

:::tip
观看官方 MikroTips 系列视频：[Netinstall](https://youtu.be/gzlLbIf3Dbk)。
:::

有关 Netinstall 步骤，请参阅 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)。

## 较旧型号上的复位跳线 {#reset-jumper-on-older-models}

较旧的 RouterBOARD 型号还带有复位跳线孔。在部分设备上，需要打开外壳才能接触到该跳线孔。RB750、RB951 和 RB751 的跳线孔位于外壳的某个橡胶脚垫下方。

用金属螺丝刀短接复位跳线，然后启动主板，直到配置被清除：

![Circuit board with an arrow to the reset jumper hole](/img/bde13670593ea5b8.jpg) ![Screwdriver shorting the reset jumper hole on a circuit board](/img/1427924e57ac32a1.jpg)

在较旧的 RouterBOARD（如 RB133C）上，复位功能通过板上的跳线实现：

![RB133 circuit board with an arrow to the Soft Reset jumper](/img/7710f08056600f89.jpg)

:::danger
配置复位后，请取下跳线。否则每次重启时配置都会被复位。
:::

## WPS 按钮 {#wps-button}

部分设备带有 WPS 按钮，或带有同时可用作 WPS 按钮的复位按钮。WPS 无需输入密码即可连接无线客户端。部分型号还支持设备之间的 WPS 同步。
有关某型号的 WPS 和复位按钮功能，请参阅设备的[用户手册](/docs/getting-started/configuration-management/hardware)。
