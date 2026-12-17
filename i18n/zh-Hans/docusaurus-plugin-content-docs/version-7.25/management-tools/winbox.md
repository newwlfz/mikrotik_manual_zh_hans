---
title: "WinBox"
description: 'WinBox v4 is a native cross-platform GUI utility for administering MikroTik RouterOS on Windows, Linux, and macOS. It replaces the legacy Wine-based WinBox v3 with a native application, providing secure connections through AES128-CBC-SHA encryption and ECSRP authentication.'
tags:
  - 'winbox'
  - 'management'
  - 'v4'
  - 'native'
source: https://manual.mikrotik.com/docs/7.25/management-tools/winbox
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T07:12:59.075Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

WinBox 是一款实用工具，可通过快速、简洁的 GUI 管理 MikroTik RouterOS。WinBox v4 是一款原生应用程序，支持 Windows、Linux 和 macOS，无需 Wine 或模拟器。WinBox 的所有界面功能都尽可能贴近控制台功能，因此手册中没有单独的 WinBox 章节。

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

#### Windows

1. 下载包含 `WinBox.exe` 的 ZIP 压缩包。
2. 将压缩包解压到任意文件夹。
3. 运行 `WinBox.exe`，无需安装。

#### Linux

1. 下载包含 Linux 二进制文件的 ZIP 压缩包。
2. 将压缩包解压到任意文件夹。
3. 在终端或文件管理器中运行该二进制文件。

#### macOS

1. 下载 DMG 安装包。
2. 打开 `.dmg` 文件，将 WinBox 拖到 Applications 文件夹。
3. 从 Applications 文件夹启动 WinBox。

:::warning
将 ZIP 压缩包的内容解压到一个独立的子文件夹中，该文件夹不得包含其他文件。这是自更新功能正常工作的必要条件，并且适用于 Windows 和 Linux 版本的 WinBox。
:::

## 登录界面 {#login-interface}

本节介绍登录界面。这是启动 WinBox 应用程序后看到的第一个界面。你可以在此通过登录区域手动连接到 RouterOS 设备，或使用 **Saved** 标签页中保存的凭据。要更方便地发现与运行 WinBox 的 PC 相连的 L2 网络中的设备，可以使用 **Neighbors** 标签页。
登录界面（[参见图 1](#figure-1---login-interface)）可分为两个部分：

**登录区域**：左侧部分，用于连接到 RouterOS。
**设备列表区域**：右侧部分，包含已保存或发现的设备，并可进一步分为三个标签页。
  - **已保存**：用户保存的设备。
  - **邻居**：发现的设备。
  - **RoMON**：通过 RoMON 发现的设备。

上述部分未涵盖的元素可在[表 3](#table-3---miscellaneous-elements)中找到。

#### 图 1 - 登录界面 {#figure-1---login-interface}

![](/img/e5b14400c07856b6.webp)

### 登录区域 {#login-section}

Login 部分（[参见图 2](#figure-2---login-section)）用于输入设备凭据并连接设备。每个 Login 部分元素的详细说明请参见[表 1](#table-1---login-section-elements)。

#### 图 2 - Login 部分 {#figure-2---login-section}

![](/img/bbe8c5cff10d0a59.webp)

#### 表 1 - Login 部分元素 {#table-1---login-section-elements}

| 元素 | 说明 |
| :-- | :-- |
| ![](/img/ba6119c88366e59f.webp) | **Connect to** - 地址字段。支持的地址格式包括：MAC、IPv4、[IPv6]、域名。（IPv6 必须放在方括号内使用）也可以在 IP 地址后输入自定义端口，以冒号分隔（例如 `192.168.88.1:9999`）。端口可在 RouterOS 的 [Services](/docs/system-information-and-utilities/services) 菜单中更改。|
| ![](/img/48b728812eb60cb5.webp) | **Login** - 用户名字段。 |
| ![](/img/4c715bee1070dff3.webp) | **Password** - 密码字段。可使用 Remember password 复选框在会话之间保存密码。|
| ![](/img/12aefa4d5651b1ce.webp) | **Workspace** - 工作区选择下拉菜单。（参见 [Workspaces](#workspaces) 部分）|
| ![](/img/dea95d1cb5b5575b.webp) | **RoMON Agent** - RoMON Agent 选择下拉菜单。允许通过 RoMON“代理”使用 MAC 地址连接设备。详情请参阅 [RoMON 文档](/docs/management-tools/romon)。 |
| ![](/img/56461866eb1dea40.webp) | <strong>Connect</strong> - 连接按钮组： <br/> - <strong>Connect</strong> - 发起与路由器的连接 <br/> - <strong>Connect to RoMON</strong> - 发起与 RoMON“代理”的连接。详情请参阅 <a href="/docs/management-tools/romon">RoMON 文档</a>。 <br/> - <strong>Open in new</strong> - 启用后，在新窗口中打开路由器的配置界面。（仅对 <strong>Connect</strong> 按钮有效，对 <strong>Connect to RoMON</strong> 按钮无效） |
| ![](/img/655213734ab64f3e.webp) | <strong>Save to list</strong> - 允许将路由器凭据保存到 Saved 列表。附加参数： <br/> - <strong>Group</strong> - 条目所属的组，便于对已保存的条目进行排序 <br/> - <strong>Comment</strong> - 可添加设备说明或其他有用信息 <br/> - <strong>with password</strong> - 启用后，密码将与其他凭据一同保存。若未启用，则每次使用已保存的条目时都必须手动输入密码。 |

:::warning
连接设备时，请尽可能使用 IP 地址。MAC 会话使用网络广播，并非 100% 可靠。
:::

### 设备列表部分 {#device-list-section}

设备列表部分用于浏览已保存和已发现设备的列表。

#### 图 3 - 已保存的设备列表 {#figure-3---saved-device-list}

![](/img/a8f52a86752298fa.webp)

在 **Saved** 选项卡中保存经常访问的路由器。每个条目可包含：

- **Address** - 地址字段。支持的地址格式包括：MAC、IPv4、[IPv6]、域名。（IPv6 应专门放在方括号中）还可以在 IP 地址后输入自定义端口，并用冒号分隔（例如 `192.168.88.1:9999`）。端口可在 RouterOS 的 [Services](/docs/system-information-and-utilities/services) 菜单中更改。
- **User** - 用于身份验证的用户名。
- **Password** - 用于身份验证的密码。（出于安全原因，表中不显示）
- **Group** - 条目所属的组。
- **Comment** - 设备描述或其他有用信息。

数据库路径显示（在[图 3](#figure-3---saved-device-list) 的右下角）当前打开的设备列表的 .cdb 文件在您 PC 上的存储位置。此列表中的所有 **Actions** 均用于该数据库管理。

此列表可用的 **Actions**：

- **Open**：从所选的已导出 .cdb 文件中打开已保存的设备列表
- **Move**：将当前 .cdb 文件移动到所选的其他目录
- **Import**：用所选已导出 .cdb 文件中的已保存设备列表覆盖当前 .cdb 文件
- **Export**：从当前 .cdb 文件导出已保存的设备列表，以便与 **Import** 或 **Open** 配合使用
- **Set file password**：使用密码加密当前 .cdb 文件

#### 图 4 - Neighbors 设备列表 {#figure-4---neighbors-device-list}

![](/img/f861803256688a4f.webp)

使用 **Neighbors** 选项卡发现网络中的可用路由器。从列表中选择路由器，然后选择 **Connect**。单击 IP 或 MAC 地址列，选择连接时要使用的地址。

此列表可用的**操作**：

- **Refresh** - 刷新已发现的设备列表

:::info
邻居发现也会显示与 WinBox 不兼容的设备，例如使用 CDP（Cisco Discovery Protocol）的 Cisco 路由器。连接 SwOS 设备时会改为打开 Web 浏览器。
:::

#### 图 5 - RoMON 邻居设备列表 {#figure-5---romon-neighbor-device-list}

![](/img/70c9d9bc33e0ea08.webp)

使用 **RoMON Neighbors** 选项卡可发现通过 RoMON 覆盖网络可达的路由器。在列表中选中路由器，然后选择 **Connect**，即可通过所选代理按 MAC 地址建立 RoMON 会话。代理选择请参阅[表 1](#table-1---login-section-elements)中的 **RoMON Agent** 字段说明。更多信息请参阅专门的 [RoMON 文档](/docs/management-tools/romon)。

## 配置界面 {#configuration-interface}

输入路由器凭据或使用已保存的凭据，并通过 [**登录界面**](#login-interface) 连接后，将进入配置界面，如[图 6](#figure-6---configuration-interface) 所示。WinBox v4 配置界面包括：

- 顶部的**工具栏区域** - 包含 WinBox 的常用导航按钮。
- 左侧的**侧边栏区域** - 列出所有可用菜单和子菜单。该列表会随已安装的软件包而变化（例如，启用 container 软件包后会添加 Container 和 App 菜单）。
- 中间的**工作区区域** - 所有内部窗口都在此区域打开。
- 底部的**资源区域** - 包含设备的基本信息。

#### 图 6 - 配置界面 {#figure-6---configuration-interface}

![](/img/9487ac4fc8b26c67.webp)

### 工具栏区域 {#toolbar-section}

#### 图 7 - 工具栏区域 {#figure-7---toolbar-section}

![](/img/a1c460b7b30803b1.webp)

#### 表 2 - 工具栏区域元素 {#table-2---toolbar-section-elements}

| 元素 | 说明 |
| :-- | :-- |
| ![](/img/82d638632d765377.webp) | **Workspace** - 工作区选择下拉菜单。（参见 [Workspaces](#workspaces) 部分） |
| ![](/img/c5590c05291411a9.webp) | **Opened windows list** - 当前所有已打开的 WinBox 内部窗口的列表。通过该列表可以轻松选择需要的窗口或关闭不需要的窗口。  **子菜单：**  ![](/img/31a6ee2e3745027e.webp) |
| ![](/img/ca4dde25f5a3d02f.webp) | **Menu search** - 允许按名称搜索菜单。要使用搜索功能，需输入**至少三个字符**。  **子菜单：**  ![](/img/e8cfa85a2dbd7ae0.webp) |
| ![](/img/1a16e9dba6871eee.webp) | **Undo** 和 **Redo** - **Undo**（左侧按钮）撤销上一次更改，**Redo**（右侧按钮）重新应用该更改。最多可撤销 100 条命令。更多信息请参阅 [**Configuration Management** 文档](/docs/getting-started/configuration-management#configuration-undo-and-redo)。 |
| ![](/img/7772d6a7b2259bff.webp) | **Safe Mode toggle** - 允许启用 **Safe Mode**，以防止会话意外断开。更多信息请参阅 [**Safe Mode** 文档](/docs/management-tools/console#safe-mode)。 |
| ![](/img/73de7b2a545bddb3.webp) | **Disconnect** - 结束当前会话并返回 [**Login interface**](#login-interface)。 |

### 侧边栏区域 {#sidebar-section}

侧边栏（[见图 8](#figure-8---sidebar-section)）包含所有可用菜单和子菜单的列表。该列表会随已安装的软件包而变化。

#### 图 8 - 侧边栏区域 {#figure-8---sidebar-section}

![](/img/cfba656236b5208e.webp)

### 工作区区域 {#work-area-section}

工作区是 WinBox 窗口的中央部分，所有内部（子）窗口都显示在此处。

#### 图 9 - 工作区区域 {#figure-9---work-area-section}

![](/img/0eeeabd5a073c0a3.webp)

### 使用子窗口 {#working-with-child-windows}

WinBox 采用 MDI 界面，这意味着所有菜单配置（子）窗口都附加到主（父）WinBox 窗口，并显示在工作区中。

#### 选项卡工具栏 {#tab-toolbar}

每个选项卡都带有一个包含常用操作的工具栏：

- **New**：向列表中添加新项目。
- **Remove**：从列表中删除选中项目。
- **Enable**：启用选中项目。
- **Disable**：禁用选中项目。
- **Comment**：添加或编辑备注。
- **Sort**：对显示的项目进行排序和筛选。

几乎所有选项卡的工具栏右侧都有一个快速搜索框。输入文本即可搜索所有项目，并高亮显示匹配项。

#### 排序与筛选 {#sorting-and-filtering}

选择 **Sort** 按钮以显示筛选选项：

1. 从第一个下拉框中选择一列。
2. 从第二个下拉框中选择比较运算符（例如 **is**、**in**、**is not**、**contains**）。
3. 输入用于比较的值。
4. 选择 **Filter** 应用。

WinBox 支持叠加多个筛选器。选择 **[+]** 添加另一个筛选器，选择 **[-]** 删除一个。

#### 自定义列 {#column-customization}

要自定义显示的列：

1. 选择列标题右侧的箭头按钮，或右键单击项目列表。
2. 转到 **Show Columns** 并选择所需的列。

更改会保存，并在各会话之间保留。

### 资源部分 {#resources-section}

显示路由器的一般信息和资源。

#### 图 10 - 资源部分 {#figure-10---resources-section}

![](/img/7d693f711275df43.webp)

从左到右的字段如下：

- 路由器标识
- 路由器 IP 地址
- 路由器架构
- 路由器型号
- 路由器上安装的 RouterOS 版本
- 路由器 CPU 使用率（百分比）
- 路由器 RAM 空闲/已用/总计
- 路由器运行时间
- 路由器时钟

## WinBox 常规设置及其他 {#general-winbox-settings-and-more}

本节介绍 WinBox GUI 设置以及其他段落未涵盖的其他元素（[参见表 3](#table-3---miscellaneous-elements)）。

#### 表 3 - 其他元素 {#table-3---miscellaneous-elements}

| 元素 | 说明 |
| :-- | :-- |
| ![](/img/656345c7a9ef49c4.webp) | **Create new session** - 位于右上角。该按钮会打开新的 WinBox 窗口。 |
| ![](/img/07c12793af5f66be.webp) | <strong>Settings/App information</strong> - 位于右上角。打开包含以下元素的下拉菜单： <br/> - <strong>Settings</strong> - <a href="#gui-settings-menu">GUI 设置菜单</a><br/> - <strong>Shortcuts</strong> - 有关可用快捷键组合的信息（<a href="#keyboard-shortcuts">请参阅键盘快捷键</a>） <br/> - <strong>About</strong> - 应用程序信息，例如版本、实用链接、许可证信息 <br/> - <strong>Quit</strong> - 关闭 WinBox 应用程序 |
| ![](/img/2c3ee497272e4f8b.webp) | **WinBox 更新通知** - 位于右上角。**仅在 WinBox 有更新时显示**，无需访问 [MikroTik 网站](https://mikrotik.com/winbox) 即可下载最新版本的 WinBox。 |
| ![](/img/8ce5670532f5a0cd.webp) | **RouterOS 更新通知** - 位于右上角。**仅在 RouterOS 有更新时于[配置界面](#configuration-interface)中显示**，无需访问[软件包菜单](/docs/getting-started/installation-and-upgrade/packages#download-directly-from-the-router)或手动上传软件包，即可下载最新版本的 RouterOS。 |

### GUI 设置菜单 {#gui-settings-menu}

WinBox v4 提供高级 GUI 自定义菜单（[见图 11](#figure-11---gui-settings-menu)），可更改 WinBox 显示信息的多个属性。每项设置的详细说明见[表 4](#table-4---gui-settings-elements)。

#### 图 11 - GUI 设置菜单 {#figure-11---gui-settings-menu}

![](/img/e6a73a80d0319a42.webp)

#### Table 4 - GUI Settings elements

| Element | Description |
| :-- | :-- |
| ![](/img/0071d3c081c5a292.webp) | **Hide password** - replaces contents of RouterOS sensitive fields with asterisks. ([list of sensitive parameters](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)) |
| ![](/img/06422c69914305bc.webp) | **Comment Type** - selects whether comments are displayed as a header for the entry or as a separate column. |
| ![](/img/e67aafe2f19cae6f.webp) | **Comment column in front** - when column Comment type is selected ensures that comment is placed before all other columns. |
| ![](/img/73aae9524b6ca127.webp) | **Table tools position** - selects whether tools for the specific table are displayed on the right side of the internal WinBox window or as a single button with dropdown menu in the toolbar of the internal WinBox window. |
| ![](/img/075ca22f0c8c32e9.webp) | **Table column separator** - selects if vertical lines separating columns should be displayed or not.|
| ![](/img/210763d1255cb84f.webp) | **Table row height** - value from 0 to 20, changes row's vertical padding, higher values provide more padding improving distinction between rows.|
| ![](/img/bd0d81c08a1832e3.webp) | **Dark mode** - enables darker color scheme for the application. |
| ![](/img/88c1305c38d4babe.webp) | **Resource panel** - selects whether to display router resource/identity information at the bottom of the WinBox window in the configuration interface.|
| ![](/img/391a3e5a7443b343.webp) | <strong>GUI font</strong> - allows to select which font will be used all across the WinBox application. Additional parameters: <br/> - <strong>Regular</strong> - value from 300 to 600, allows to change thickness of regular text all across the WinBox application <br/> - <strong>Bold</strong> - value from -100 to 300, allows to change thickness of bold text all across the WinBox application <br/> - <strong>Spacing</strong> - value from -1 to 1, allows to change spacing between characters. |
| ![](/img/be14a9269e933e94.webp) | **GUI scaling** - values from 67% to 250%, allows to change size of the UI. Opens sub-menu in the bottom right corner.  **Sub-menu:**  ![](/img/1b600d643de7ea0e.webp)  - **Global zoom** - Changes both **UI size** and **Spacing**  - **UI size** - changes size of the UI elements  - **Spacing** - changes spacing between UI elements |
| ![](/img/ee1eeeac8942be20.png) | **Buffer size** - maximum number of lines kept in terminal scrollback (100 to 100000). Applies to newly opened terminals. |

### Workspaces

WinBox v4 introduces workspaces, replacing the session system from WinBox v3. Workspaces allow you to organize connections into separate environments. Each workspace maintains its own set of open connections and windows.

## Keyboard Shortcuts

This section covers keyboard shortcuts for different versions of WinBox depending on the operating system.

#### Linux/Windows Shortcuts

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

#### macOS Shortcuts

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

##### WinBox cannot connect to the router's IP address, devices do not show up in the Neighbors list

Make sure the firewall is set to allow WinBox connections through Private and/or Public network interfaces. On Windows, this can be configured in *Control Panel\System and Security\Windows Defender Firewall\Allowed applications*.

##### MAC connection fails with error "(port 20561) timed out"

Windows does not allow MAC connection if file and print sharing is disabled.

##### MAC connection fails with "ERROR could not connect to XX-XX-XX-XX-XX-XX"

Most network drivers require an IP configuration before enabling the IP stack. Set an IPv4 configuration on the host device.

:::warning
WinBox MAC address connection requires an MTU value set to 1500, unfragmented. Other values may cause poor performance or connectivity loss.

:::
