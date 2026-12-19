---
sidebar_key: "management-tools/winbox"
sidebar_position: 2
title: "WinBox"
description: 'WinBox v4 is a native cross-platform GUI utility for administering MikroTik RouterOS on Windows, Linux, and macOS. It replaces the legacy Wine-based WinBox v3 with a native application, providing secure connections through AES128-CBC-SHA encryption and ECSRP authentication.'
tags:
  - 'winbox'
  - 'management'
  - 'v4'
  - 'native'
source: https://manual.mikrotik.com/docs/management-tools/winbox
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:45:14.631Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 摘要 {#summary}

WinBox 是一款实用工具，可通过快速、简洁的 GUI 管理 MikroTik RouterOS。WinBox v4 是一款原生应用程序，支持 Windows、Linux 和 macOS，无需 Wine 或模拟器。WinBox 的所有界面功能都尽可能贴近控制台功能，因此手册中没有单独的 WinBox 章节。

WinBox 通过 TCP 端口 8291 连接到路由器的 `winbox` 服务。要将 WinBox 更改为其他端口，请更改该服务的端口，然后在连接时在地址后添加该端口，例如 `192.168.88.1:9999`：

```routeros
/ip/service/set winbox port=9999
```

要限制允许连接的地址，请参阅 [服务](/docs/system-information-and-utilities/services#limit-who-can-use-a-service)。

使用以下安全功能：

- WinBox 使用由 SIA Mikrotīkls（MikroTik）签发的扩展验证证书进行签名。
- WinBox 使用 ECSRP 进行密钥交换和身份验证。
- 双方都会验证对方是否知道密码（无法进行中间人攻击）。
- WinBox 使用 AES128-CBC-SHA 作为加密算法。

:::info
WinBox v4 取代了基于 Windows 的旧版 WinBox v3。如果仍在使用旧版本，请参阅 [WinBox v3（旧版）](/docs/management-tools/winbox-legacy) 页面。
:::

## 下载与安装 {#download-and-installation}

从 [MikroTik 下载页面](https://mikrotik.com/download/winbox) 下载 WinBox。

### Windows

1. 下载包含 `WinBox.exe` 的 ZIP 压缩包。
2. 将压缩包解压到任意文件夹。
3. 运行 `WinBox.exe`，无需安装。

### Linux

1. 下载包含 Linux 二进制文件的 ZIP 压缩包。
2. 将压缩包解压到任意文件夹。
3. 在终端或文件管理器中运行该二进制文件。

### macOS

1. 下载 DMG 安装包。
2. 打开 `.dmg` 文件，将 WinBox 拖到 Applications 文件夹。
3. 从 Applications 文件夹启动 WinBox。

:::warning
将 ZIP 压缩包的内容解压到一个独立的子文件夹中，该文件夹不得包含其他文件。这是自更新功能正常工作的必要条件，并且适用于 Windows 和 Linux 版本的 WinBox。
:::

## 命令行 {#command-line}

WinBox v4 可在 shell 中启动，连接信息以位置参数形式提供。命令行只是启动 GUI 的便捷方式，并非自动化接口，且没有无头模式。

```text
Usage: WinBox [options] connect-to username password workspace
```

可执行文件名称因平台而异：Windows 上为 `WinBox.exe`，Linux 上为 `./WinBox`，macOS 上为 `/Applications/WinBox.app/Contents/MacOS/WinBox`。

**Options:**

| 选项 | 说明 |
| :-- | :-- |
| `-h`, `--help` | 显示命令行选项的帮助。 |
| `--help-all` | 显示包含通用 Qt 选项的帮助。这些选项不影响登录。 |
| `-v`, `--version` | 显示版本信息。 |
| `--force-update` | 不比较版本直接更新，因此 WinBox 会更新到最新可用版本。 |

**Arguments:**

| 参数 | 说明 |
| :-- | :-- |
| `connect-to` | 地址：IPv4、MAC、[IPv6] 或主机名，可附带 `:port`。 |
| `username` | 登录用户名。 |
| `password` | 密码。空密码使用 `""`。 |
| `workspace` | 工作区名称。 |

这些参数按以下顺序位置对应：地址、用户名、密码、工作区。可以按相同顺序只提供其中前几个参数。由于工作区位于第四位，因此只有在填写密码位置后才能设置工作区。对于没有密码的账户，请使用 `""`。

同时提供地址、用户名和密码时，WinBox 会尝试建立连接。只提供地址时，WinBox 会在登录界面中选中该设备并等待点击 **Connect**。

Examples:

```shell
./WinBox 192.168.88.1 admin 'S3cret!pass'
./WinBox 192.168.88.1 admin "" myworkspace
./WinBox 192.168.88.1:8291 admin 'S3cret!pass'
WinBox.exe 192.168.88.1 admin "S3cret!pass"
/Applications/WinBox.app/Contents/MacOS/WinBox 192.168.88.1 admin 'S3cret!pass'
```

如果密码中包含 shell 会解释的字符（例如 `$`、`!`、空格、`?` 或 `&`），请为该密码加引号。

:::warning
在命令行中传递的凭据会出现在 shell 历史和进程列表中。优先使用启用了 **with password** 的已保存条目，并使用 **Set file password** 保护已保存列表。
:::

WinBox v4 没有专用的 `--connect` 或自动登录开关，也没有 `--romon` 命令行选项。`--romon` 形式属于 WinBox v3。在 v4 中通过 RoMON 连接时，请在登录界面中选择 **RoMON Agent**。

## 登录界面 {#login-interface}

本节介绍登录界面。启动 WinBox 应用程序后首先看到的就是该界面。在此可以通过登录区域手动连接到 RouterOS 设备，也可以使用 **Saved** 选项卡中保存的凭据。若要更方便地发现在运行 WinBox 的 PC 所连接的 L2 网络中的设备，可使用 **Neighbors** 选项卡。
登录界面可分为两个部分：

**登录区域**：左侧部分，用于连接到 RouterOS。
**设备列表区域**：右侧部分，包含已保存或发现的设备，并可进一步分为三个标签页。
  - **已保存**：用户保存的设备。
  - **邻居**：发现的设备。
  - **RoMON**：通过 RoMON 发现的设备。

上述章节未涵盖的元素在 General WinBox settings and more 中介绍。

![WinBox login interface](/img/e5b14400c07856b6.webp)

### 登录区域 {#login-section}

Login 部分用于输入设备凭据并连接到设备。其元素包括：

![WinBox login section](/img/bbe8c5cff10d0a59.webp)

**Login 部分元素：**

| Element | Description |
| :-- | :-- |
| ![Connect to](/img/ba6119c88366e59f.webp) | **Connect to** - Address field. Supported address formats are: MAC, IPv4, [IPv6], domain name. (IPv6 should specifically be used in square brackets) You can also enter a custom port after the IP address, separated by a colon (e.g., `192.168.88.1:9999`). The port can be changed in the RouterOS [Services](/docs/system-information-and-utilities/services) menu.|
| ![Login](/img/48b728812eb60cb5.webp) | **Login** - Username field. |
| ![Password](/img/4c715bee1070dff3.webp) | **Password** - Password field. The Remember password check mark can be used to save passwords between sessions.|
| ![Workspace](/img/12aefa4d5651b1ce.webp) | **Workspace** - Workspace selection dropdown menu. (see Workspaces section)|
| ![RoMON Agent](/img/dea95d1cb5b5575b.webp) | **RoMON Agent** - RoMON Agent selection dropdown menu. Allows to connect to the device using MAC address through RoMON "proxy". For more information see [RoMON documentation](/docs/management-tools/romon). |
| ![Connect](/img/56461866eb1dea40.webp) | <strong>Connect</strong> - connect button cluster: <br/> - <strong>Connect</strong> - initiates connection to the router <br/> - <strong>Connect to RoMON</strong> - initiates connection to the RoMON "proxy". For more information see <a href="/docs/management-tools/romon">RoMON documentation</a>. <br/> - <strong>Open in new</strong> - when enabled, opens the router's configuration interface in a new window. (works only with the <strong>Connect</strong> button, not with <strong>Connect to RoMON</strong> button) |
| ![Save to list](/img/655213734ab64f3e.webp) | <strong>Save to list</strong> - Allows to save router credentials to the Saved list. Additional parameters: <br/> - <strong>Group</strong> - the group the entry will belong to, which allows for easier sorting of saved entries <br/> - <strong>Comment</strong> - allows to add device description or other useful information <br/> - <strong>with password</strong> - when enabled, the password is saved along with other credentials. If disabled, the password must be entered manually each time a saved entry is used. |

:::warning
连接设备时，请尽可能使用 IP 地址。MAC 会话使用网络广播，并非 100% 可靠。
:::

### 设备列表部分 {#device-list-section}

设备列表部分用于浏览已保存和已发现设备的列表。

![WinBox saved device list](/img/a8f52a86752298fa.webp)

在 **Saved** 选项卡中保存经常访问的路由器。每个条目可包含：

- **Address** - 地址字段。支持的地址格式包括：MAC、IPv4、[IPv6]、域名。（IPv6 应专门放在方括号中）还可以在 IP 地址后输入自定义端口，并用冒号分隔（例如 `192.168.88.1:9999`）。端口可在 RouterOS 的 [Services](/docs/system-information-and-utilities/services) 菜单中更改。
- **User** - 用于身份验证的用户名。
- **Password** - 用于身份验证的密码。（出于安全原因，表中不显示）
- **Group** - 条目所属的组。
- **Comment** - 设备描述或其他有用信息。

数据库路径（位于右下角）显示当前打开的设备列表的 .cdb 文件在 PC 上的存储位置。此列表中的所有 **Actions** 均用于管理该数据库。

此列表可用的**操作**：

- **Open**：从所选的已导出 .cdb 文件中打开已保存的设备列表
- **Move**：将当前 .cdb 文件移动到所选的其他目录
- **Import**：用所选已导出 .cdb 文件中的已保存设备列表覆盖当前 .cdb 文件
- **Export**：从当前 .cdb 文件导出已保存的设备列表，以便与 **Import** 或 **Open** 配合使用
- **Set file password**：使用密码加密当前 .cdb 文件

#### 已保存设备列表加密 {#saved-device-list-encryption}

WinBox 提供 **Set file password** 操作，可对当前 `.cdb` 文件中所有已保存的密码进行加密。最近使用过的密码无法加密。如需避免存储该密码，请取消勾选 **Remember password** 复选框。

如需额外保护，可使用操作系统内置工具（例如 Windows 上的 BitLocker 或 EFS、macOS 上的 FileVault）加密 WinBox 文件夹，防止未经授权的访问。

![WinBox neighbors device list](/img/f861803256688a4f.webp)

使用 **Neighbors** 选项卡发现网络中的可用路由器。从列表中选择路由器，然后选择 **Connect**。单击 IP 或 MAC 地址列，选择连接时要使用的地址。

此列表可用的**操作**：

- **Refresh** - 刷新已发现的设备列表

:::info
邻居发现也会显示与 WinBox 不兼容的设备，例如使用 CDP（Cisco Discovery Protocol）的 Cisco 路由器。连接 SwOS 设备时会改为打开 Web 浏览器。
:::

![WinBox RoMON Neighbor device list](/img/70c9d9bc33e0ea08.webp)

使用 **RoMON Neighbors** 选项卡可以发现通过 RoMON 覆盖网络可达的路由器。在列表中选中一个路由器，然后选择 **Connect**，即可通过所选代理使用 MAC 地址打开 RoMON 会话。有关代理选择，请参阅 Login 部分中的 **RoMON Agent** 字段。详情请参阅专门的 [RoMON 文档](/docs/management-tools/romon)。

## 配置界面 {#configuration-interface}

输入路由器凭据或使用已保存的凭据，并通过**登录界面**连接后，将进入如下图所示的“配置”界面。WinBox v4 的配置界面包含：

- 顶部的**工具栏区域** - 包含 WinBox 的常用导航按钮。
- 左侧的**侧边栏区域** - 列出所有可用菜单和子菜单。该列表会随已安装的软件包而变化（例如，启用 container 软件包后会添加 Container 和 App 菜单）。
- 中间的**工作区区域** - 所有内部窗口都在此区域打开。
- 底部的**资源区域** - 包含设备的基本信息。

![WinBox configuration interface](/img/9487ac4fc8b26c67.webp)

### 工具栏区域 {#toolbar-section}

![WinBox toolbar section](/img/a1c460b7b30803b1.webp)

**Toolbar section elements:**

| Element | Description |
| :-- | :-- |
| ![Workspace](/img/82d638632d765377.webp) | **Workspace** - Workspace selection dropdown menu. (see Workspaces section) |
| ![Opened windows list](/img/c5590c05291411a9.webp) | **Opened windows list** - list of all currently opened internal WinBox windows. This list allows to easily select the necessary window or close the unnecessary ones.  **Sub-menu:**  ![Opened windows list with the open windows](/img/31a6ee2e3745027e.webp) |
| ![Menu search](/img/ca4dde25f5a3d02f.webp) | **Menu search** - Allows to search for the menu using its name. For search to work you need to enter **at least three symbols**.  **Sub-menu:**  ![Menu search with results](/img/e8cfa85a2dbd7ae0.webp) |
| ![Undo](/img/1a16e9dba6871eee.webp) | **Undo** and **Redo** - **Undo** (left button) reverts the last change, **Redo** (right button) adds this change back. Maximum possible amount of the commands that can be undone is 100. For more information you can see [**Configuration Management** documentation](/docs/getting-started/configuration-management#undo-and-redo-changes). |
| ![Safe Mode toggle](/img/7772d6a7b2259bff.webp) | **Safe Mode toggle** - allows to enable **Safe Mode** to prevent accidental session disconnects. For more information please see [**Safe Mode** documentation](/docs/management-tools/console#safe-mode). |
| ![Disconnect](/img/73de7b2a545bddb3.webp) | **Disconnect** - end current session and return to **Login interface**. |

### Sidebar section

Sidebar contains a list of all available menus and sub-menus. This list changes depending on what packages are installed.

![WinBox sidebar section](/img/cfba656236b5208e.webp)

### Work area section

The Work area is the central part of the WinBox window where all internal (child) windows are displayed.

### Working with Child Windows

WinBox has an MDI interface meaning that all menu configuration (child) windows are attached to the main (parent) WinBox window and are shown in the work area.

#### Tab Toolbar

Each tab has a toolbar with common actions:

- **New** - add a new item to the list.
- **Enable** - enable the selected item.
- **Disable** - disable the selected item.
- **Remove** - remove the selected item from the list.
- **Comment** - add or edit a comment.
- **Find** - search through all items and highlight matches.
- **Filter** - show only the items that match conditions.

#### Sorting and Filtering

Select **Filter** to show the filter row:

1. Choose a column from the first drop-down box.
2. Choose a comparison operator from the second drop-down box (e.g., **is**, **in**, **is not**, **contains**).
3. Enter the value to compare against.
4. Select **Apply**.

WinBox supports stacking multiple filters. Select **[+]** to add another filter and **[-]** to remove one.

#### Column Customization

To customize displayed columns:

1. Select the arrow button on the right side of column titles, or right-click the item list.
2. Go to **Show Columns** and pick the desired column.

Changes are saved and persist between sessions.

### Resources section

Shows general router information and resources. Some fields are interactive - clicking a field opens the relevant section in the configuration interface.

![WinBox resources section](/img/7d693f711275df43.webp)

From left to right fields as follows:

- Router Identity
- Router IP address
- Router Architecture
- Router Model
- RouterOS version installed on the router
- Router CPU utilization in percents
- Router RAM free/used/total
- Router Uptime
- Router Clock

## General WinBox settings and more

This section covers WinBox GUI settings and miscellaneous elements that are not covered in other paragraphs.

**Miscellaneous elements:**

| Element | Description |
| :-- | :-- |
| ![Create new session](/img/656345c7a9ef49c4.webp) | **Create new session** - Located on the top right. This button opens new WinBox window. |
| ![Settings/App information](/img/07c12793af5f66be.webp) | <strong>Settings/App information</strong> - Located on the top right. Opens dropdown menu with the following elements: <br/> - <strong>Settings</strong> - GUI Settings menu <br/> - <strong>Shortcuts</strong> - information about available shortcut combinations <br/> - <strong>About</strong> - application information such as version, useful links, licenses information <br/> - <strong>Quit</strong> - close WinBox application |
| ![WinBox update notification](/img/2c3ee497272e4f8b.webp) | **WinBox update notification** - Located on the top right. **Appears only when WinBox update is available**, allows to download latest version of WinBox without accessing [MikroTik website](https://mikrotik.com/winbox). |
| ![RouterOS update notification](/img/8ce5670532f5a0cd.webp) | **RouterOS update notification** - Located on the top right. **Appears only in configuration interface when RouterOS update is available**, allows to download latest version of RouterOS without accessing [package menu](/docs/getting-started/installation-and-upgrade/packages#install-a-package-from-the-router) or manually uploading packages. |

### GUI Settings menu

WinBox v4 features an advanced GUI customization menu that allows to change multiple attributes of how WinBox displays information. Its settings:

![WinBox GUI Settings menu](/img/d6ea2ce7ebb027b4.webp)

**GUI Settings elements:**

| Element | Description |
| :-- | :-- |
| ![Hide password](/img/0071d3c081c5a292.webp) | **Hide password** - replaces contents of RouterOS sensitive fields with asterisks. ([list of sensitive parameters](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)) |
| ![Comment Type](/img/06422c69914305bc.webp) | **Comment Type** - selects whether comments are displayed as a header for the entry or as a separate column. |
| ![Comment column in front](/img/e67aafe2f19cae6f.webp) | **Comment column in front** - when column Comment type is selected ensures that comment is placed before all other columns. |
| ![Table tools position](/img/73aae9524b6ca127.webp) | **Table tools position** - selects whether tools for the specific table are displayed on the right side of the internal WinBox window or as a single button with dropdown menu in the toolbar of the internal WinBox window. |
| ![Table column separator](/img/075ca22f0c8c32e9.webp) | **Table column separator** - selects if vertical lines separating columns should be displayed or not.|
|  | **Confirm item removal** - asks for confirmation before items are removed from tables. |
| ![Table row height](/img/210763d1255cb84f.webp) | **Table row height** - value from 0 to 20, changes row's vertical padding, higher values provide more padding improving distinction between rows.|
|  | **Theme** - **Auto**, **Dark** or **Light** color scheme for the application. |
| ![Resource panel](/img/88c1305c38d4babe.webp) | **Resource panel** - selects whether to display router resource/identity information at the bottom of the WinBox window in the configuration interface.|
| ![GUI font](/img/391a3e5a7443b343.webp) | <strong>GUI font</strong> - allows to select which font will be used all across the WinBox application. Additional parameters: <br/> - <strong>Regular</strong> - value from 300 to 600, allows to change thickness of regular text all across the WinBox application <br/> - <strong>Bold</strong> - value from -100 to 300, allows to change thickness of bold text all across the WinBox application <br/> - <strong>Spacing</strong> - value from -1 to 1, allows to change spacing between characters. |
| ![GUI scaling](/img/be14a9269e933e94.webp) | **GUI scaling** - values from 67% to 250%, allows to change size of the UI. Opens sub-menu in the bottom right corner.  **Sub-menu:**  ![GUI scaling sub-menu with Global zoom, UI size and Spacing](/img/1b600d643de7ea0e.webp)  - **Global zoom** - Changes both **UI size** and **Spacing**  - **UI size** - changes size of the UI elements  - **Spacing** - changes spacing between UI elements |
| ![Buffer size](/img/ee1eeeac8942be20.png) | **Buffer size** - maximum number of lines kept in terminal scrollback (100 to 100000). Applies to newly opened terminals. |
|  | **GUI file cache** - WinBox caches the GUI files downloaded from routers locally and cleans them automatically; **Clear cache** removes them. |

### Workspaces

WinBox v4 introduces workspaces, replacing the session system from WinBox v3. Workspaces allow you to organize connections into separate environments. Each workspace maintains its own set of open connections and windows.

## Keyboard Shortcuts

This section covers keyboard shortcuts for different versions of WinBox depending on the operating system.

### Linux/Windows Shortcuts

| Shortcut | Description |
| :-- | :-- |
| **Application** | |
| Ctrl + + / Ctrl + = / Ctrl + Scroll up | Zoom in |
| Ctrl + - / Ctrl + Scroll down | Zoom out |
| Ctrl + 0 | Zoom reset |
| F11 | Toggle fullscreen |
| **Workspace** | |
| Alt + F | Menu search |
| Alt + W / Ctrl + F4 / Esc | Close active window |
| Alt + S | Switch active window |
| Alt + A | Switch active window backwards |
| Alt + T | Open new terminal window |
| Ctrl + Tab | Next tab in active window |
| Ctrl + Shift + Tab | Previous tab in active window |
| **Table** | |
| Ctrl + F | Find text |
| Ctrl + A | Select all rows |
| Insert / Ctrl + N | Add new item |
| Delete | Remove selected rows |
| Ctrl + E | Enable selected rows |
| Ctrl + Shift + E | Disable selected rows |
| Ctrl + M | Comment selected rows |
| Enter | Open current row |
| F5 | Reload |
| End | Move cursor to bottom |
| Home | Move cursor to top |
| Page Down | Move cursor page down |
| Page Up | Move cursor page up |
| Shift + Click | Multi column sort |
| **Form** | |
| Shift + Click | Multi tab expand |

### macOS Shortcuts

| Shortcut | Description |
| :-- | :-- |
| **Application** | |
| ⌘ + + / ⌘ + = / ⌘ + Scroll up | Zoom in |
| ⌘ + - / ⌘ + Scroll down | Zoom out |
| ⌘ + 0 | Zoom reset |
| F11 | Toggle fullscreen |
| ⌘ + M | Minimize app |
| **Workspace** | |
| ⌥ + ⌘ + F | Menu search |
| ⌘ + W / ⌘ + F4 / Esc | Close active window |
| ⌘ + S | Switch active window |
| ⌘ + Shift + S | Switch active window backwards |
| ⌘ + T | Open new terminal window |
| Ctrl + Tab | Next tab in active window |
| Ctrl + Shift + Tab | Previous tab in active window |
| **Table** | |
| ⌘ + F | Find text |
| ⌘ + A | Select all rows |
| Insert / ⌘ + N | Add new item |
| Fn + Backspace | Remove selected rows |
| ⌘ + E | Enable selected rows |
| ⌘ + Shift + E | Disable selected rows |
| ⌘ + Shift + M | Comment selected rows |
| Enter | Open current row |
| F5 | Reload |
| End | Move cursor to bottom |
| Home | Move cursor to top |
| Page Down | Move cursor page down |
| Page Up | Move cursor page up |
| Shift + Click | Multi column sort |
| **Form** | |
| Shift + Click | Multi tab expand |

## Troubleshooting

### WinBox cannot connect to the router's IP address, devices do not show up in the Neighbors list

Make sure the firewall is set to allow WinBox connections through Private and/or Public network interfaces. On Windows, this can be configured in *Control Panel\System and Security\Windows Defender Firewall\Allowed applications*.

### MAC connection fails with error "(port 20561) timed out"

Windows does not allow MAC connection if file and print sharing is disabled.

### MAC connection fails with "ERROR could not connect to XX-XX-XX-XX-XX-XX"

Most network drivers require an IP configuration before enabling the IP stack. Set an IPv4 configuration on the host device.

:::warning
WinBox MAC address connection requires an MTU value set to 1500, unfragmented. Other values may cause poor performance or connectivity loss.

:::
