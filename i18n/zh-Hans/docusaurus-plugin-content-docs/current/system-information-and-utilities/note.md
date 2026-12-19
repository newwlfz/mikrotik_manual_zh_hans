---
sidebar_key: "system-information-and-utilities/note"
sidebar_position: 9
title: "注意"
description: "系统备注是 RouterOS 在登录时向管理员显示的文本：路由器的用途、联系方式或警告。可在 CLI、WinBox 中或通过 sys-note.txt 文件设置，并在 Telnet 登录提示符前显示。"
tags:
  - 'system-note'
  - 'cli'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/note
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "注意"
---

系统备注是 RouterOS 向每位登录的管理员显示的文本：在命令行中位于横幅之后，在 WinBox 中则在登录后的窗口中显示。可用它说明路由器的作用、应联系谁，或在维护窗口期间不应进行哪些操作。该备注默认为空。

## 设置备注 {#set-a-note}

使用 `note` 设置文本。在双引号字符串中，`\n` 表示换行：

```ros
/system/note/set \
    note="Office gateway. IT: +371 0000000\nNo reboots 08:00-18:00"
```

下次交互式登录时（例如通过 SSH 或 MAC Telnet），备注会显示在横幅之后：

```text
  MikroTik RouterOS 7.25beta5 (c) 1999-2026       https://www.mikrotik.com/

Press F1 for help

Office gateway. IT: +371 0000000
No reboots 08:00-18:00
```

通过 SSH 运行的非交互式会话命令（例如 `ssh admin@router '/system/resource/print'`）不会显示备注。对于较长的文本，`/system/note/edit note` 会在内置编辑器中打开备注。若要在不删除备注的情况下停止显示，请设置 `show-at-login=no`。

## 在 WinBox 中配置备注 {#configure-the-note-in-winbox}

打开 **System > Note**：

1. 使用 **Show At Login** 和 **Show At CLI Login** 选择备注出现的时间。**Show At Login** 在登录后显示备注；**Show At CLI Login** 还会在 Telnet 登录提示符之前显示备注。
2. 在 **Note** 中输入消息，然后选择 **OK**。例如，记录路由器的用途和维护联系人。文本区域支持多行。

![WinBox System Note dialog with Show At Login selected and a two-line note](/img/a490dc3fcc20009b.webp)

## 登录前显示备注 {#show-the-note-before-login}

使用 `show-at-cli-login=yes` 时，路由器还会在 Telnet 登录提示符前打印备注，以下是在另一台路由器上通过 `/system/telnet 192.168.88.1` 看到的效果：

```text
Connecting to 192.168.88.1
Connected to 192.168.88.1
Office gateway. IT: +371 0000000
No reboots 08:00-18:00
Login:
```

此功能独立于 `show-at-login`。任何连接到 Telnet 端口的人无需登录即可看到此文本，因此请勿在备注中放入仅限管理员查看的信息。Telnet 默认启用；请参阅[服务](/docs/system-information-and-utilities/services)。SSH 在登录前不显示备注，而 MAC Telnet 会在连接前要求输入用户名和密码，因此只在登录后显示备注。

## 从文件设置备注 {#set-the-note-from-a-file}

位于路由器文件存储根目录、名为 `sys-note.txt` 的纯文本文件会在下次启动时替换 note 内容，随后路由器会删除该文件。要在新路由器上以这种方式设置 note，请上传该文件（例如通过 SFTP 或 FTP），然后重启路由器。

有关参数说明，请参阅 [`/system/note` CLI 参考](/docs/system-information-and-utilities/note)。
