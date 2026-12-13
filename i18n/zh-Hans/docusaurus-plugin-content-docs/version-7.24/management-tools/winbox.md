---
title: "WinBox"
description: 'WinBox is a GUI utility for administering MikroTik RouterOS with Linux/macOS support via Wine, offering secure connections through AES128-CBC-SHA encryption and ECSRP authentication. It provides simple and advanced modes for connecting to routers, with neighbor discovery for discovering nearby devices while avoiding incompatible protocols.'
tags:
  - 'winbox'
  - 'management'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/7.24/management-tools/winbox
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T19:00:22.695Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

:::info
**适用于 Linux 和 macOS 的原生 WinBox Beta 版**现已在 [MikroTik 下载页面](https://mikrotik.com/download) 上提供！
:::

WinBox 是一款小巧的工具，可通过快速而简单的图形界面管理 MikroTik RouterOS。它是原生 Win32/Win64 二进制文件，但可借助 Wine 在 **Linux** 和 **macOS (OSX)** 上运行。WinBox 的所有界面功能都尽可能与控制台功能保持一致，因此手册中没有 WinBox 相关章节。某些高级配置和系统关键配置无法通过 WinBox 完成，例如更改接口的 MAC 地址。

从 WinBox v3.14 开始，使用以下安全功能：

- WinBox.exe 使用扩展验证证书签名，该证书由 SIA Mikrotīkls（MikroTik）签发。
- WinBox 使用 ECSRP 进行密钥交换和认证（需要新版 WinBox）。
- 双方均验证对方知道密码（因此不可能发生中间人攻击）。
- 在 RoMON 模式下，WinBox 要求代理为最新版本，才能连接到最新版本的路由器。
- WinBox 使用 AES128-CBC-SHA 作为加密算法（需要 WinBox 3.14 或更高版本）。

## 启动 WinBox {#starting-winbox}

WinBox 加载器可从 [MikroTik 下载页面](https://www.mikrotik.com/download) 下载。下载 WinBox.exe 后，双击该文件，便会弹出 WinBox 加载器窗口。WinBox 加载器有两种模式：简单模式（默认启用）和高级模式。

### 简单模式 {#simple-mode}

首次打开 WinBox 加载器时，将使用简单模式布局：

![](/img/2386fa4e45dcbbe8.webp)

要连接到路由器，请输入路由器的 IP 或 MAC 地址，指定用户名和密码（如有），然后单击 **Connect** 按钮。您也可以在 IP 地址后输入端口号，并用冒号分隔，例如 192.168.88.1:9999。端口可在 RouterOS 的 **services** 菜单中更改。

:::warning
建议尽可能使用 IP 地址。MAC 会话使用网络广播，并非 100% 可靠。
:::

您也可以使用邻居发现来列出可用路由器。使用 **Neighbors** 选项卡：

![](/img/8458e9e261d09be6.webp)

在发现的路由器列表中，您可以单击 IP 或 MAC 地址列来连接到该路由器。如果单击 IP 地址，则将使用 IP 进行连接；如果单击 MAC 地址，则将使用 MAC 地址连接到路由器。

:::info
邻居发现还会显示与 WinBox 不兼容的设备，例如 Cisco 路由器或任何使用 CDP（Cisco Discovery Protocol）的其他设备。如果尝试连接到 SwOS 设备，则连接将通过 Web 浏览器建立
:::

#### 按钮/复选框和其他字段 {#buttonscheck-boxes-and-other-fields}

- **Connect** - 连接到路由器。
- **Connect To RoMON** - 连接到 [RoMON](/docs/management-tools/romon) 代理。
- **Add/set** - 保存/编辑 **Managed** 选项卡中的任何已保存路由器条目。
- **Open In New Window** - 使加载器在后台保持打开，并为每个已建立连接的设备打开新窗口。
- **Connect To:** - 路由器的目标 IP 或 MAC 地址。
- **Login** - 用于身份验证的用户名。
- **Password** - 用于身份验证的密码。
- **Keep Password** - 如果未选中，密码不会保存到列表中。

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

按钮/复选框

- **Browse** - 浏览文件目录以查找特定会话。
- **Keep Password** - 若未勾选，密码不会保存到列表中。
- **Secure mode** - 若勾选，WinBox 将使用 DH-2048 进行密钥交换，并使用经过修改和强化的 RC4-drop3072 加密来保护会话安全。
- **Autosave session** - 自动为已建立连接的设备保存会话。

Fields:

- **Session** - 已保存的路由器会话。
- **Note** - 分配给已保存路由器条目的备注。
- **Group** - 已保存路由器条目所属的组。
- **RoMON Agent** - 从可用设备列表中选择 RoMON Agent。

:::danger
受管路由器列表是加密的，但若未为其设置主密码，仍可使用另一个 WinBox 加载，**前提是**未为其设置主密码！
:::

### 命令行 {#command-line}

也可以使用命令行自动传入连接目标、用户名、密码和会话（WinBox 4 中称为“workspace”）参数：

```
winbox.exe [<connect-to> [<login> [<password>]] <session|workspace>]

```

例如（无密码）：

```
winbox.exe 10.5.101.1 admin "" "<own>"

```

这将使用用户 “admin” 且不使用密码连接到路由器 10.5.101.1，并使用 session|workspace “```<own>```”。

可以通过命令行自动传入 connect to、user 和 password 参数，以便通过 RoMON 连接到路由器。在这种情况下，必须将 RoMON Agent 保存到 Managed routers 列表中，这样 WinBox 才能知道此设备的用户和密码：

```
winbox.exe --romon [<romon-agent> [<connect-to> [<login> [<password>]]] <session|workspace>]

```

例如（不设密码）：

```
winbox.exe --romon 10.5.101.1 D4:CA:6D:E1:B5:7D admin "" "<own>"

```

将通过 RoMON Agent 经 10.5.101.1 连接到路由器 D4:CA:6D:E1:B5:7D，以用户 “admin” 身份且不使用密码，并应用名为 “```<own>```” 的 session|workspace。

### IPv6 连接 {#ipv6-connectivity}

WinBox 支持 IPv6 连接。要连接到路由器的 IPv6 地址，必须将该地址放在方括号中，与在 Web 浏览器中连接 IPv6 服务器时相同。示例：

[db8::1]

连接到链路本地地址时，必须在 % 之后输入接口索引：

[0:a00:27ff:fe70::e88c%2]

当需要将 WinBox 连接到非默认端口时，端口号设置在方括号之后：

WinBox 邻居发现功能能够发现启用了 IPv6 的路由器。对于每台启用了 IPv6 的路由器，都会有两个条目：一个条目使用 IPv4 地址，另一个使用 IPv6 链路本地地址。可轻松选择要连接哪一个。

### 在 macOS 上运行 WinBox {#run-winbox-on-macos}

从 macOS 10.15 Catalina 开始，Apple 已移除对 32 位应用程序的支持，这意味着在该操作系统中不再可以使用常规 Wine 和常规 WinBox。Wine 已为 macOS 提供 64 位版本，MikroTik 也发布了特殊的 [WinBox64.exe](https://mt.lv/winbox64) 版本。

要运行 WinBox64，需要执行以下步骤：

1. 从 [Wine macOS builds page](https://github.com/Gcenx/macOS_Wine_builds/releases) 安装最新的 Wine（wine-devel-7.X-osx64.tar.xz），并确保已从 MikroTik 下载页面下载 [WinBox64.exe 可执行文件](https://mt.lv/winbox64)。
2. 使用“open file with”> Wine64.app 启动 WinBox64.exe。

### 在 Linux 上运行 WinBox {#run-winbox-on-linux}

可以使用 Wine 模拟软件在 Linux 上运行 WinBox。请确保已安装 Microsoft 字体包，否则可能会出现显示异常。

## 接口概览 {#interface-overview}

WinBox 界面经过设计，对大多数用户而言足够直观。界面由以下部分组成：

- 顶部的主工具栏，用户可在其中添加各种信息字段，例如 CPU 和内存使用率。
- 左侧的菜单栏：所有可用菜单和子菜单的列表。该列表会随已安装的软件包而变化。例如，如果 IPv6 软件包已禁用，则不会显示 **IPv6** 菜单及其所有子菜单。
- 工作区：打开所有菜单窗口的区域。

![](/img/4364a0cd0d4b63d0.webp)

标题栏显示的信息用于标识 WinBox 会话是在哪台路由器上打开的。信息按以下格式显示：

```
[username]@[Router's IP or MAC] ( [RouterID] ) - WinBox [ROS version] on [RB model] ([platform])

```

从上面的截图中可以看到，用户 **krisjanis** 已使用 IPv4/IPv6 地址 **[fe80::4e5e:cff:fef6:c0ab%3]** 登录路由器。路由器 ID 为 **3C18-Krisjanis\_GW**，当前安装的 RouterOS 版本为 **v6.36rc6**，RouterBoard 为 **CCR1036-12G-4S**，平台为 **tile**。

主工具栏左侧包含：

- **撤销**
- **重做**
- **安全模式**
- 当前已加载的会话

有关安全模式和撤销已执行操作的更多信息，请参阅[本文](/docs/getting-started/configuration-management)。

On the right side is located:

- An indicator that shows whether the WinBox session uses encryption.
- A WinBox traffic indicator displayed as a green bar.
- Custom info fields that can be added by the user by right-clicking on the toolbar and picking available info fields from the list.

## Work Area and Child Windows

WinBox has an MDI interface meaning that all menu configuration (child) windows are attached to the main (parent) WinBox window and are shown in the work area.

![](/img/f29744586ba9cec8.webp)

Child windows can not be dragged out of the working area. Notice in the screenshot above that the **Interface** window is dragged out of the visible working area and a horizontal scroll bar appeared at the bottom. If any window is outside the visible work area boundaries the vertical and/or horizontal scrollbars will appear.

### Child window menu bar

Each child window has its own toolbar. Most of the windows have the same set of toolbar buttons:

- ![](/img/883766965d361780.webp) **Add** - add a new item to the list.
- ![](/img/93d58ae7b5d3ef41.webp) **Remove** - remove the selected item from the list.
- ![](/img/75ed54893c8f6bc2.png) **Enable** - enable the selected item (the same as **enable** command from console).
- ![](/img/d7e0e7b8749d2475.png) **Disable** - disable the selected item (the same as **disable** command from console).
- ![](/img/d5c7e3b62122a731.png) **Comment** - add or edit a comment.
- ![](/img/53e2f89ba914e7ef.png)  **Sort** - allows you to sort out items depending on various parameters.  [Sorting out displayed items](#sorting-out-displayed-items)

Almost all windows have a quick search input field on the right side of the toolbar. Any text entered in this field is searched through all the items and highlighted as illustrated in the screenshot below.

![](/img/be58bd09dcf01eb9.webp)

Notice that on the right side next to the quick find input field there is a drop-down box. For the currently opened (IP Route) window, this drop-down box allows to quickly sort out items by routing tables. For example, if the **main** is selected, then only routes from the main routing table will be listed.
A similar drop-down box is also in all firewall windows to quickly sort out rules by chains.

### Sorting out displayed items

Almost every window has a **Sort** button. When clicking on this button, several options appear as illustrated in the screenshot below.

![](/img/e027e597d0b92801.webp)

The example shows how to quickly filter out routes that are in the 10.0.0.0/8 range:

1. Press the **Sort** button.
2. Choose **Dst.Address** from the first drop-down box.
3. Choose **in** from the second drop-down box. "in" means that the filter will check if DST address value is in range of the specified network.
4. Enter the network against which values will be compared (in our example enter "10.0.0.0/8").
5. These buttons are to add or remove another filter to the stack.
6. Press the **Filter** button to apply our filter.

As you can see from the screenshot, WinBox sorted out only routes that are within the 10.0.0.0/8 range.

Comparison operators (Number **3** in the screenshot) may be different for each window. For example, the "IP Route" window has only two: **is** and **in**. Other windows may have operators such as "is not", "contains", "contains not".

WinBox allows building a stack of filters. For example, if there is a need to filter by destination address and gateway, then:

- Set the first filter as described in the example above.
- Press the **[+]** button to add another filter bar in the stack.
- Set up a second filter to filter by the gateway.
- Press the **Filter** button to apply filters.

You can also remove unnecessary filters from the stack by pressing the **[-]** button.

### Customizing list of displayed columns

By default, WinBox shows the most commonly used parameters. However, sometimes it is needed to see other parameters, for example, "BGP AS Path" or other BGP attributes to monitor if routes are selected properly.

WinBox allows you to customize displayed columns for each individual window. For example, to add the BGP AS path column:

- Click on the little arrow button (**1**) on the right side of the column titles or right mouse click on the route list.
- From the popped up menu move to **Show Columns** (**2**) and from the sub-menu pick the desired column, in our case click on **BGP AS Path** (**3**).

![](/img/a5ce6d59141eb183.webp)

Changes made to the window layout are saved and the next time WinBox is opened the same column order and size are applied.

#### Detail mode

It is also possible to enable **Detail mode**. In this mode all parameters are displayed in columns, the first column is the parameter name, the second column is the parameter's value.

To enable detail mode, right mouse click on the item list and from the popup menu pick **Detail mode**

![](/img/8cf7d463cef428ca.webp)

#### Category view

It is possible to list items by categories. In this mode, all items will be grouped alphabetically or by another category. For example, items may be categorized alphabetically if sorted by name, and items can also be categorized by type like in the screenshot below.

To enable Category view, right mouse click on the item list and from the popup menu pick **Show Categories**.

![](/img/2d2eb1dc56fd6db0.webp)

### Drag & Drop

It is possible to upload and download files to/from the router using WinBox drag & drop functionality. You can also download the file by pressing the right mouse button on it and selecting "Download".

:::info
Drag & Drop works if WinBox is running on Linux using wine4. Drag and drop between two WinBox windows may fail.

:::

### Traffic monitoring

WinBox can be used as a tool to monitor the traffic of every interface, queue, or firewall rule in real-time. The screenshot below shows Ethernet traffic monitoring graphs.

![](/img/48c48d00be75a9d1.webp)

### Item copy

This shows how easy it is to copy an item in WinBox. In this example, we will use the COPY button to make a Dynamic PPPoE server interface into a Static interface.

This image shows us the initial state. As you see, DR indicates "D" which means Dynamic:

![](/img/19ac0a67df718be8.webp)

Double-Click on the interface and click on COPY:

![](/img/79bc5f683b6c8c5e.webp)

A new interface window will appear, and a new name will be created automatically (in this case pppoe-in1).

![](/img/28de9385ebb17cb8.webp)

After this Down/Up event this interface will be Static:

![](/img/2ae520a470539e86.webp)

## Transferring Settings

- Managed router transfer - In the File menu, use Save As and Open functions to save the managed router list to a file and open it up again on a new workstation.

- Router sessions transfer - In the Tools menu, use Export and Import functions to save existing sessions to a file and import them again on a new workstation.

## WinBox v3 Keyboard Shortcuts

| Shortcut | Description |
| :-- | :-- |
| **Ctrl** + **F** | Find |
| **Ctrl** + **G** | Find Next |
| <kbd>F3</kbd> | Find / Find next |
| **Ctrl** + **M** | Add or edit a comment |
| **Ctrl** + **E**  or **Num+** | Enables a selected setting |
| **Ctrl**+ **D** or **Num-** | Disables a selected setting |
| **Ctrl** + **+** | Zoom in WinBox |
| **Ctrl**+ **-** | Zoom out WinBox |
| <kbd>Tab</kbd> | Choose next control |
| <kbd>Tab</kbd>+<kbd>Shift</kbd> | Choose previous control |
| <kbd>Space</kbd> | Select focused control |
| <kbd>F4</kbd> or **Esc** | Close window |
| <kbd>F6</kbd> | Focus previous window |
| <kbd>F6</kbd>+<kbd>Shift</kbd> | Focus next window |
| <kbd>Insert</kbd> | Add new entry into list |
| <kbd>Delete</kbd> | Delete entry from list |

## WinBox v4 Keyboard Shortcuts

| Shortcut | Description |
| :-- | :-- |
| **Ctrl** + **E** | Enables a selected setting |
| **Ctrl** + **Shift** + **E** | Disables a selected setting |
| **Ctrl/CMD** + **+** | Zoom in WinBox |
| **Ctrl/CMD** + **-** | Zoom out WinBox |
| **Ctrl/CMD**+ **0** | Reset zoom |
| **Ctrl** + **Tab** | Choose next tab |
| **Ctrl** + **Shift** + **Tab** | Choose previous tab |
| **Tab** | Choose next control |
| **Shift** + **Tab** | Choose previous control |
| **Space** | Select focused control |
| **Ctrl + F4**or **Alt**/**Cmd + W** | Close window |
| **Alt** + **A**/ **Cmd** + **Shift** + **S** | Focus previous window |
| **Alt**/**Cmd** + **S** | Focus next window |
| **Delete** | Delete entry from the list |
| **Alt**/**Cmd**+ **Opt** + **F** | Global menu search |
| **Alt**/**Cmd** + **T** | Open a new Terminal window |

## Troubleshooting

##### WinBox cannot connect to the router's IP address, devices do not show up in the Neighbors list

Make sure that the Windows firewall is set to allow WinBox connections through Private and/or Public network interfaces in the Windows firewall. It can be changed in *Control Panel\System and Security\Windows Defender Firewall\Allowed applications*. Or disable the Windows firewall.

##### I get an error '(port 20561) timed out' when connecting to routers mac address

Windows (7/8) does not allow MAC connection if file and print sharing is disabled.

##### I can't find my device in WinBox IPv4 Neighbors list or MAC connection fails with "ERROR could not connect to XX-XX-XX-XX-XX-XX"

Most of the network drivers will not enable IP stack unless your host device has an IP configuration. Set IPv4 configuration on your host device.

*Sometimes the device will be discovered due to caching, but MAC connection will still fail with "ERROR: could not connect to XX:XX:XX:XX:XX:XX".*

:::warning
WinBox MAC-ADDRESS connection requires an MTU value set to 1500, unfragmented. Other values can perform poorly - loss of connectivity can occur.

:::
