---
title: "WinBox v3 (Legacy)"
description: 'WinBox v3 is a GUI utility for administering MikroTik RouterOS with Linux/macOS support via Wine. This legacy page covers the Wine-based WinBox v3 — use WinBox v4 for a native cross-platform experience.'
tags:
  - 'winbox'
  - 'legacy'
  - 'v3'
  - 'management'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/7.25/management-tools/winbox-legacy
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T06:44:48.351Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::warning
本页介绍旧版 WinBox v3（基于 Wine）应用程序。MikroTik 现已提供 **WinBox v4**，这是一个适用于 Windows、Linux 和 macOS 的原生跨平台应用。当前版本说明请参阅 [WinBox v4 文档](/docs/management-tools/winbox)。
:::

WinBox 是一款小型实用工具，通过快速、简洁的图形界面管理 MikroTik RouterOS。它是原生的 Win32/Win64 二进制程序，但可通过 Wine 在 **Linux** 和 **macOS (OSX)** 上运行。WinBox 的所有界面功能都尽可能与控制台功能保持一致，因此手册中没有 WinBox 相关章节。某些高级配置和系统关键配置无法通过 WinBox 完成，例如修改接口的 MAC 地址。

从 WinBox v3.14 开始，使用以下安全功能：

- WinBox.exe 由 SIA Mikrotīkls（MikroTik）签发的扩展验证（Extended Validation）证书签名。
- WinBox 使用 ECSRP 进行密钥交换和身份验证（需要较新版本的 WinBox）。
- 双方都会验证对方是否知道密码（因此不可能发生中间人攻击）。
- RoMON 模式下的 WinBox 要求 agent 为最新版本，才能连接到运行最新版本的路由器。
- WinBox 使用 AES128-CBC-SHA 作为加密算法（需要 WinBox v3.14 及更高版本）。

## Starting WinBox

WinBox loader 可从 [MikroTik 下载页面](https://www.mikrotik.com/download) 下载。下载 WinBox.exe 后，双击该文件，即会弹出 WinBox loader 窗口。WinBox loader 有两种模式：simple（默认启用）和 advanced。

### 简单模式 {#simple-mode}

首次打开 WinBox 加载器时，将使用简单模式布局：

![](/img/2386fa4e45dcbbe8.webp)

要连接到路由器，请输入路由器的 IP 或 MAC 地址，指定用户名和密码（如有），然后选择 **Connect** 按钮。还可以在 IP 地址后输入端口号，并用冒号分隔，例如 192.168.88.1:9999。端口可在 RouterOS 的 **services** 菜单中更改。

:::warning
建议尽可能使用 IP 地址。MAC 会话使用网络广播，并非 100% 可靠。
:::

您也可以使用邻居发现来列出可用路由器。使用 **Neighbors** 选项卡：

![](/img/8458e9e261d09be6.webp)

在发现的路由器列表中，可以选择 IP 或 MAC 地址列来连接该路由器。如果选择 IP 地址，则使用 IP 进行连接；如果选择 MAC 地址，则使用 MAC 地址连接该路由器。

:::info
邻居发现还会显示与 WinBox 不兼容的设备，例如 Cisco 路由器或任何使用 CDP（Cisco Discovery Protocol）的其他设备。如果尝试连接 SwOS 设备，则通过 Web 浏览器建立连接
:::

#### 按钮/复选框及其他字段 {#buttonscheck-boxes-and-other-fields}

- **Connect** - 连接到路由器。
- **Connect To RoMON** - 连接到 [RoMON](/docs/management-tools/romon) Agent。
- **Add/set** - 在 **Managed** 选项卡中保存/编辑任意已保存的路由器条目。
- **Open In New Window** - 使加载器在后台保持打开，并为每个建立连接的设备打开新窗口。
- **Connect To:** - 路由器的目标 IP 或 MAC 地址。
- **Login** - 用于身份验证的用户名。
- **Password** - 用于身份验证的密码。
- **Keep Password** - 如果未勾选，密码不会保存到列表中。

#### 菜单项 {#menu-items}

- **File**
  - **New** - 在指定位置创建新的受管路由器列表
  - **Open** - 打开受管路由器列表文件
  - **Save As** - 将当前受管路由器列表保存到文件
  - **Exit** - 退出 WinBox loader

- **Tools**
  - **Advanced Mode** - 启用/禁用高级模式视图
  - **Import** - 导入已保存的会话文件
  - **Export** - 导出已保存的会话文件
  - **Move Session Folder** - 更改存储会话文件的路径
  - **Clear cache** - 清除 WinBox 缓存
  - **Check For Updates** - 检查 WinBox loader 的更新

### 高级模式 {#advanced-mode}

启用 **高级模式**（*Tools → Advanced Mode:*）后，将显示更多 WinBox loader 参数：

![](/img/65025ace540ede2e.webp)

#### 按钮/复选框及其他字段 {#buttonscheck-boxes-and-other-fields-1}

Buttons/check-boxes

- **Browse** - Browse file directory for some specific session.
- **Keep Password** - If unchecked, the password is not saved to the list.
- **Secure mode** - If checked, WinBox uses DH-2048 for key exchange and modified and hardened RC4-drop3072 encryption to secure the session.
- **Autosave session** - Saves sessions automatically for devices to which connections are made.

Fields:

- **Session** - Saved router session.
- **Note** - Note that is assigned to saved router entry.
- **Group** - Group to which saved router entry is assigned.
- **RoMON Agent** - Select RoMON Agent from the available device list.

:::danger
The Managed routers list is encrypted, but it can still be loaded with another WinBox, **IF** the master password is not set for it!

:::

### Command Line

It is possible to use the command line to pass connect to, user, password and session ("workspace" for WinBox 4) parameters automatically:

```
winbox.exe [<connect-to> [<login> [<password>]] <session|workspace>]

```

For example (with no password):

```
winbox.exe 10.5.101.1 admin "" "<own>"

```

This connects to the router 10.5.101.1 with user "admin" without a password and use session|workspace "```<own>```".

It is possible to use the command line to pass the connect to, user, and password parameters automatically to connect to the router through RoMON. In this case, RoMON Agent must be saved on the Managed routers list so WinBox knows the user and password for this device:

```
winbox.exe --romon [<romon-agent> [<connect-to> [<login> [<password>]]] <session|workspace>]

```

For example (with no password):

```
winbox.exe --romon 10.5.101.1 D4:CA:6D:E1:B5:7D admin "" "<own>"

```

Connects to the router D4:CA:6D:E1:B5:7D, through 10.5.101.1 by using RoMON Agent with user "admin" without a password and apply session|workspace called "```<own>```".

### IPv6 connectivity

WinBox supports IPv6 connectivity. To connect to the router's IPv6 address, it must be placed in square brackets the same as in web browsers when connecting to the IPv6 server. Example:

[db8::1]

when connecting to the link-local address, the interface index must be entered after the %:

[0:a00:27ff:fe70::e88c%2]

Port number is set after the square brace when it is necessary to connect WinBox to a port other than the default:

WinBox neighbor discovery is capable of discovering IPv6 enabled routers. There are two entries for each IPv6 enabled router, one entry is with an IPv4 address and another one with an IPv6 link-local address. You can easily choose which one you want to connect to.

### Run WinBox on macOS

Starting with macOS 10.15 Catalina, Apple has removed support for 32bit applications, meaning it is no longer possible to use regular Wine and regular WinBox in this OS. Wine has made available a 64bit version for macOS, and MikroTik has released a special [WinBox64.exe](https://mt.lv/winbox64) version as well.

To run WinBox64 the following steps are required:

1. Install the latest Wine from the [Wine macOS builds page](https://github.com/Gcenx/macOS_Wine_builds/releases) ( wine-devel-7.X-osx64.tar.xz) and make sure you have downloaded the [WinBox64.exe executable](https://mt.lv/winbox64) from the MikroTik download page.
2. Launch WinBox64.exe with "open file with" > Wine64.app.

### Run WinBox on Linux

It is possible to run WinBox on Linux by using Wine emulation software. Make sure that the Microsoft font pack is installed, otherwise, you may see distortions.

## Interface Overview

The WinBox interface has been designed to be intuitive for most of the users. The interface consists of:

- The main toolbar at the top where users can add various info fields, like CPU and memory usage.
- The menu bar on the left - list of all available menus and sub-menus. This list changes depending on what packages are installed. For example, if the IPv6 package is disabled, then the **IPv6** menu and all its sub-menus are not displayed.
- Work area - an area where all menu windows are opened.

![](/img/4364a0cd0d4b63d0.webp)

The title bar shows information to identify with which router the WinBox session is opened. Information is displayed in the following format:

```
[username]@[Router's IP or MAC] ( [RouterID] ) - WinBox [ROS version] on [RB model] ([platform])

```

From the screenshot, we can see that user **krisjanis** is logged into the router with IPv4/IPv6 address **[fe80::4e5e:cff:fef6:c0ab%3]**. Router's ID is **3C18-Krisjanis\_GW**, currently installed RouterOS version is **v6.36rc6**, RouterBoard is **CCR1036-12G-4S** and platform is **tile**.

On the Main toolbar's left side is located:

- **Undo**
- **Redo**
- **Safe Mode**
- Currently loaded session

More about Safe mode and undoing performed actions can be read [in this article](/docs/getting-started/configuration-management).

On the right side is located:

- An indicator that shows whether the WinBox session uses encryption.
- A WinBox traffic indicator displayed as a green bar.
- Custom info fields that can be added by the user by right-clicking on the toolbar and picking available info fields from the list.

## Work Area and Child Windows

WinBox has an MDI interface meaning that all menu configuration (child) windows are attached to the main (parent) WinBox window and are shown in the work area.

![](/img/f29744586ba9cec8.webp)

Child windows can not be dragged out of the working area. In the screenshot, the **Interface** window is dragged out of the visible working area and a horizontal scroll bar appeared at the bottom. If any window is outside the visible work area boundaries the vertical and/or horizontal scrollbars appear.

### Child window menu bar

Each child window has its own toolbar. Most of the windows have the same set of toolbar buttons:

- ![](/img/883766965d361780.webp) **Add** - add a new item to the list.
- ![](/img/93d58ae7b5d3ef41.webp) **Remove** - remove the selected item from the list.
- ![](/img/75ed54893c8f6bc2.png) **Enable** - enable the selected item (the same as **enable** command from console).
- ![](/img/d7e0e7b8749d2475.png) **Disable** - disable the selected item (the same as **disable** command from console).
- ![](/img/d5c7e3b62122a731.png) **Comment** - add or edit a comment.
- ![](/img/53e2f89ba914e7ef.png)  **Sort** - allows you to sort out items depending on various parameters.  [Sorting out displayed items](#sorting-out-displayed-items)

Almost all windows have a quick search input field on the right side of the toolbar. Any text entered in this field is searched through all the items and highlighted as illustrated in the following screenshot.

![](/img/be58bd09dcf01eb9.webp)

Notice that on the right side next to the quick find input field there is a drop-down box. For the currently opened (IP Route) window, this drop-down box allows to quickly sort out items by routing tables. For example, if the **main** is selected, then only routes from the main routing table are listed.
A similar drop-down box is also in all firewall windows to quickly sort out rules by chains.

### Sorting out displayed items

Almost every window has a **Sort** button. When selecting this button, several options appear as illustrated in the following screenshot.

![](/img/e027e597d0b92801.webp)

The example shows how to quickly filter out routes that are in the 10.0.0.0/8 range:

1. Press the **Sort** button.
2. Choose **Dst.Address** from the first drop-down box.
3. Choose **in** from the second drop-down box. "in" means that the filter checks if DST address value is in range of the specified network.
4. Enter the network against which values are compared (in our example enter "10.0.0.0/8").
5. These buttons are to add or remove another filter to the stack.
6. Press the **Filter** button to apply our filter.

As you can see from the screenshot, WinBox sorted out only routes that are within the 10.0.0.0/8 range.

Comparison operators (Number **3** in the screenshot) may be different for each window. For example, the "IP Route" window has only two: **is** and **in**. Other windows may have operators such as "is not", "contains", "contains not".

WinBox allows building a stack of filters. For example, if there is a need to filter by destination address and gateway, then:

- Set the first filter as described in the previous example.
- Press the **[+]** button to add another filter bar in the stack.
- Set up a second filter to filter by the gateway.
- Press the **Filter** button to apply filters.

You can also remove unnecessary filters from the stack by pressing the **[-]** button.

### Customizing list of displayed columns

By default, WinBox shows the most commonly used parameters. However, sometimes it is needed to see other parameters, for example, "BGP AS Path" or other BGP attributes to monitor if routes are selected properly.

WinBox allows you to customize displayed columns for each individual window. For example, to add the BGP AS path column:

- Select the little arrow button (**1**) on the right side of the column titles or right-click on the route list.
- From the pop-up menu move to **Show Columns** (**2**) and from the sub-menu pick the desired column, in our case select **BGP AS Path** (**3**).

![](/img/a5ce6d59141eb183.webp)

Changes made to the window layout are saved and the next time WinBox is opened the same column order and size are applied.

#### Detail mode

It is also possible to enable **Detail mode**. In this mode all parameters are displayed in columns, the first column is the parameter name, the second column is the parameter's value.

To enable detail mode, right-click on the item list and from the popup menu pick **Detail mode**

![](/img/8cf7d463cef428ca.webp)

#### Category view

It is possible to list items by categories. In this mode, all items are grouped alphabetically or by another category. For example, items may be categorized alphabetically if sorted by name, and items can also be categorized by type like in the following screenshot.

To enable Category view, right-click on the item list and from the popup menu pick **Show Categories**.

![](/img/2d2eb1dc56fd6db0.webp)

### Drag & Drop

It is possible to upload and download files to/from the router using WinBox drag & drop functionality. You can also download the file by pressing the right mouse button on it and selecting "Download".

:::info
Drag & Drop works if WinBox is running on Linux using wine4. Drag and drop between two WinBox windows may fail.

:::

### Traffic monitoring

WinBox can be used as a tool to monitor the traffic of every interface, queue, or firewall rule in real-time. The following screenshot shows Ethernet traffic monitoring graphs.

![](/img/48c48d00be75a9d1.webp)

### Item copy

This shows how easy it is to copy an item in WinBox. In this example, use the COPY button to make a Dynamic PPPoE server interface into a Static interface.

This image shows us the initial state. As you see, DR indicates "D" which means Dynamic:

![](/img/19ac0a67df718be8.webp)

Double-click on the interface and select COPY:

![](/img/79bc5f683b6c8c5e.webp)

A new interface window appears, and a new name is created automatically (in this case pppoe-in1).

![](/img/28de9385ebb17cb8.webp)

After this Down/Up event this interface is Static:

![](/img/2ae520a470539e86.webp)

## Transferring Settings

- Managed router transfer - In the File menu, use Save As and Open functions to save the managed router list to a file and open it up again on a new workstation.

- Router sessions transfer - In the Tools menu, use Export and Import functions to save existing sessions to a file and import them again on a new workstation.

## WinBox v3 Keyboard Shortcuts

| Shortcut | Description |
| :-- | :-- |
| <kbd>Control</kbd>+<kbd>F</kbd> | Find |
| <kbd>Control</kbd>+<kbd>G</kbd> | Find Next |
| <kbd>F3</kbd> | Find / Find next |
| <kbd>Control</kbd>+<kbd>M</kbd> | Add or edit a comment |
| <kbd>Control</kbd>+<kbd>E</kbd> or <kbd>Num+</kbd> | Enables a selected setting |
| <kbd>Control</kbd>+<kbd>D</kbd> or <kbd>Num-</kbd> | Disables a selected setting |
| <kbd>Control</kbd>+<kbd>+</kbd> | Zoom in WinBox |
| <kbd>Control</kbd>+<kbd>-</kbd> | Zoom out WinBox |
| <kbd>Tab</kbd> | Choose next control |
| <kbd>Tab</kbd>+<kbd>Shift</kbd> | Choose previous control |
| <kbd>Space</kbd> | Select focused control |
| <kbd>F4</kbd> or <kbd>Esc</kbd> | Close window |
| <kbd>F6</kbd> | Focus previous window |
| <kbd>F6</kbd>+<kbd>Shift</kbd> | Focus next window |
| <kbd>Insert</kbd> | Add new entry into list |
| <kbd>Delete</kbd> | Delete entry from list |

## WinBox v4 Keyboard Shortcuts

| Shortcut | Description |
| :-- | :-- |
| <kbd>Control</kbd>+<kbd>E</kbd> | Enables a selected setting |
| <kbd>Control</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> | Disables a selected setting |
| <kbd>Control/CMD</kbd>+<kbd>+</kbd> | Zoom in WinBox |
| <kbd>Control/CMD</kbd>+<kbd>-</kbd> | Zoom out WinBox |
| <kbd>Control/CMD</kbd>+<kbd>0</kbd> | Reset zoom |
| <kbd>Control</kbd>+<kbd>Tab</kbd> | Choose next tab |
| <kbd>Control</kbd>+<kbd>Shift</kbd>+<kbd>Tab</kbd> | Choose previous tab |
| <kbd>Tab</kbd> | Choose next control |
| <kbd>Shift</kbd>+<kbd>Tab</kbd> | Choose previous control |
| <kbd>Space</kbd> | Select focused control |
| <kbd>Control</kbd>+<kbd>F4</kbd> or <kbd>Alt</kbd>/<kbd>Cmd</kbd>+<kbd>W</kbd> | Close window |
| <kbd>Alt</kbd>+<kbd>A</kbd> / <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> | Focus previous window |
| <kbd>Alt</kbd>/<kbd>Cmd</kbd>+<kbd>S</kbd> | Focus next window |
| <kbd>Delete</kbd> | Delete entry from the list |
| <kbd>Alt</kbd>/<kbd>Cmd</kbd>+<kbd>Opt</kbd>+<kbd>F</kbd> | Global menu search |
| <kbd>Alt</kbd>/<kbd>Cmd</kbd>+<kbd>T</kbd> | Open a new Terminal window |

## Troubleshooting

### WinBox cannot connect to the router's IP address, devices do not show up in the Neighbors list

Make sure that the Windows firewall is set to allow WinBox connections through Private and/or Public network interfaces in the Windows firewall. It can be changed in *Control Panel\System and Security\Windows Defender Firewall\Allowed applications*. Or disable the Windows firewall.

### I get an error '(port 20561) timed out' when connecting to the router's MAC address

Windows (7/8) does not allow MAC connection if file and print sharing is disabled.

### I can't find my device in WinBox IPv4 Neighbors list or MAC connection fails with "ERROR could not connect to XX-XX-XX-XX-XX-XX"

Most of the network drivers do not enable IP stack unless your host device has an IP configuration. Set IPv4 configuration on your host device.

*Sometimes the device is discovered due to caching, but MAC connection still fails with "ERROR: could not connect to XX:XX:XX:XX:XX:XX".*

:::warning
WinBox MAC-ADDRESS connection requires an MTU value set to 1500, unfragmented. Other values can perform poorly - loss of connectivity can occur.

:::
