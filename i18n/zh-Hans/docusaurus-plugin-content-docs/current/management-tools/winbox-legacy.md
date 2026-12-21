---
sidebar_key: "management-tools/winbox-legacy"
sidebar_position: 3
title: "WinBox v3（旧版）"
description: "WinBox v3 是用于管理 MikroTik RouterOS 的旧版 GUI 工具：一个原生 Windows 程序，可通过 Wine 在 Linux 和 macOS 上运行。如需原生跨平台应用程序，请使用 WinBox v4。"
tags:
  - 'winbox'
  - 'legacy'
  - 'v3'
  - 'management'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/management-tools/winbox-legacy
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:45:14.631Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "WinBox v3（旧版）"
---

:::warning
本页介绍旧版 WinBox v3 应用，这是一个 Windows 程序，在 Linux 和 macOS 上只能通过 Wine 运行。MikroTik 现已提供 **WinBox v4**，这是面向 Windows、Linux 和 macOS 的原生跨平台应用。当前版本请参阅 [WinBox v4 文档](/docs/management-tools/winbox)。
:::

WinBox 是一款小型实用工具，通过快速、简洁的图形界面管理 MikroTik RouterOS。它是原生的 Win32/Win64 二进制程序，但可通过 Wine 在 **Linux** 和 **macOS (OSX)** 上运行。WinBox 的所有界面功能都尽可能与控制台功能保持一致，因此手册中没有 WinBox 相关章节。某些高级配置和系统关键配置无法通过 WinBox 完成，例如修改接口的 MAC 地址。

从 WinBox v3.14 开始，使用以下安全功能：

- WinBox.exe 由 SIA Mikrotīkls（MikroTik）签发的扩展验证（Extended Validation）证书签名。
- WinBox 使用 ECSRP 进行密钥交换和身份验证（需要较新版本的 WinBox）。
- 双方都会验证对方是否知道密码（因此不可能发生中间人攻击）。
- RoMON 模式下的 WinBox 要求 agent 为最新版本，才能连接到运行最新版本的路由器。
- WinBox 使用 AES128-CBC-SHA 作为加密算法（需要 WinBox v3.14 及更高版本）。

## 启动 WinBox {#starting-winbox}

WinBox loader 可从 [MikroTik 下载页面](https://www.mikrotik.com/download) 下载。下载 WinBox.exe 后，双击该文件，即会弹出 WinBox loader 窗口。WinBox loader 有两种模式：simple（默认启用）和 advanced。

### 简单模式 {#simple-mode}

首次打开 WinBox 加载器时，将使用简单模式布局：

![WinBox loader in simple mode with Connect To, Login and Password fields and the Neighbors list](/img/2386fa4e45dcbbe8.webp)

要连接到路由器，请输入路由器的 IP 或 MAC 地址，指定用户名和密码（如有），然后选择 **Connect** 按钮。还可以在 IP 地址后输入端口号，并用冒号分隔，例如 192.168.88.1:9999。端口可在 RouterOS 的 **services** 菜单中更改。

:::warning
建议尽可能使用 IP 地址。MAC 会话使用网络广播，并非 100% 可靠。
:::

您也可以使用邻居发现来列出可用路由器。使用 **Neighbors** 选项卡：

![WinBox loader Neighbors tab with the Refresh button and a list of discovered routers](/img/8458e9e261d09be6.webp)

在发现的路由器列表中，可以选择 IP 或 MAC 地址列来连接该路由器。如果选择 IP 地址，则使用 IP 进行连接；如果选择 MAC 地址，则使用 MAC 地址连接该路由器。

:::info
邻居发现还会显示与 WinBox 不兼容的设备，例如 Cisco 路由器或任何使用 CDP（Cisco Discovery Protocol）的其他设备。如果尝试连接 SwOS 设备，则通过 Web 浏览器建立连接
:::

#### 按钮/复选框及其他字段 {#buttonscheck-boxes-and-other-fields}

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

![WinBox loader in advanced mode with extra Session, Note, Group and RoMON Agent fields](/img/65025ace540ede2e.webp)

#### 按钮/复选框及其他字段 {#buttonscheck-boxes-and-other-fields-1}

Buttons/check-boxes

- **Browse** - 浏览特定会话的文件目录。
- **Keep Password** - 如果未勾选，密码不会保存到列表中。
- **Autosave session** - 自动为已连接的设备保存会话。
- **Open In New Window** - 在新窗口中打开路由器并保持加载器开启，以便连接更多路由器。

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

```text
winbox.exe [<connect-to> [<login> [<password>]] <session|workspace>]
```

例如（不设密码）：

```text
winbox.exe 10.5.101.1 admin "" "<own>"
```

该命令以用户“admin”无密码连接到路由器 10.5.101.1，并使用 session|workspace `<own>`。

也可以通过命令行自动传入 connect to、user 和 password 参数，从而通过 RoMON 连接路由器。此时，必须将 RoMON Agent 保存在 Managed routers 列表中，以便 WinBox 获知该设备的用户名和密码：

```text
winbox.exe --romon [<romon-agent> [<connect-to> [<login> [<password>]]] <session|workspace>]
```

例如（不设密码）：

```text
winbox.exe --romon 10.5.101.1 D4:CA:6D:E1:B5:7D admin "" "<own>"
```

使用 RoMON Agent 通过 10.5.101.1 连接到路由器 D4:CA:6D:E1:B5:7D，用户为 “admin”，不使用密码，并应用 `session|workspace` `<own>`。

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

- 顶部的主工具栏，用户可在其中添加各种信息字段，例如 CPU 和内存使用情况。
- 左侧的菜单栏 - 列出所有可用的菜单和子菜单。该列表会随已安装的软件包而变化。例如，如果 IPv6 软件包已禁用，则不会显示 **IPv6** 菜单及其所有子菜单。
- 工作区 - 打开所有菜单窗口的区域。

![WinBox main window with labelled title bar, undo/redo, menu bar, work area and secure mode indicator](/img/4364a0cd0d4b63d0.webp)

标题栏显示的信息用于标识 WinBox 会话是在哪台路由器上打开的。信息按以下格式显示：

```text
[username]@[Router's IP or MAC] ( [RouterID] ) - WinBox [ROS version] on [RB model] ([platform])
```

从截图中可以看到，用户 **krisjanis** 已使用 IPv4/IPv6 地址 **[fe80::4e5e:cff:fef6:c0ab%3]** 登录路由器。路由器 ID 为 **3C18-Krisjanis\_GW**，当前安装的 RouterOS 版本为 **v6.36rc6**，RouterBoard 为 **CCR1036-12G-4S**，平台为 **tile**。

主工具栏左侧包含：

- **撤销**
- **重做**
- **安全模式**
- 当前已加载的会话

有关安全模式和撤销已执行操作的更多信息，请参阅[本文](/docs/getting-started/configuration-management)。

位于右侧的是：

- 指示 WinBox 会话是否使用加密的指示器。
- 以绿色条形显示的 WinBox 流量指示器。
- 自定义信息字段，用户可通过右键单击工具栏并从列表中选择可用的信息字段来添加。

## 工作区和子窗口 {#work-area-and-child-windows}

WinBox 采用 MDI 界面，这意味着所有菜单配置（子）窗口都附加到主（父）WinBox 窗口，并显示在工作区中。

![WinBox work area with Route List and Interface List child windows open](/img/f29744586ba9cec8.webp)

子窗口不能被拖出工作区。在截图中，**Interface** 窗口被拖出了可见的工作区，底部出现了水平滚动条。只要有窗口位于可见工作区的边界之外，就会出现垂直和/或水平滚动条。

### 子窗口菜单栏 {#child-window-menu-bar}

每个子窗口都有自己的工具栏。多数窗口的工具栏按钮相同：

- ![添加按钮（红色加号）](/img/883766965d361780.webp) **Add** - 向列表中添加新项。
- ![移除按钮（减号）](/img/93d58ae7b5d3ef41.webp) **Remove** - 从列表中移除所选项。
- ![启用按钮（蓝色对勾）](/img/75ed54893c8f6bc2.png) **Enable** - 启用所选项（与控制台中的 **enable** 命令相同）。
- ![禁用按钮（红色叉号）](/img/d7e0e7b8749d2475.png) **Disable** - 禁用所选项（与控制台中的 **disable** 命令相同）。
- ![注释按钮（黄色便签）](/img/d5c7e3b62122a731.png) **Comment** - 添加或编辑注释。
- ![排序按钮（漏斗）](/img/53e2f89ba914e7ef.png)  **Sort** - 可根据多种参数对项目排序。  [对显示的项目进行排序](/docs/management-tools/winbox-legacy#sorting-out-displayed-items)

几乎所有窗口的工具栏右侧都有一个快速搜索输入框。在该输入框中输入的任何文本都会在所有项目中搜索，并如下方截图所示高亮显示。

![WinBox Route List with quick search text highlighted in matching routes and the routing table drop-down open](/img/be58bd09dcf01eb9.webp)

请注意，快速查找输入框右侧有一个下拉框。对于当前打开的（IP Route）窗口，该下拉框可按路由表快速筛选项目。例如，如果选择了 **main**，则仅列出 main 路由表中的路由。
所有防火墙窗口中也有类似的下拉框，用于按链快速筛选规则。

### 筛选显示的项目 {#sorting-out-displayed-items}

几乎每个窗口都有 **Sort** 按钮。选择该按钮后会出现多个选项，如下图所示。

![WinBox Route List filter bar with numbered callouts filtering Dst. Address in 10.0.0.0/8](/img/e027e597d0b92801.webp)

以下示例展示如何快速筛选出位于 10.0.0.0/8 范围内的路由：

1. 点击 **排序** 按钮。
2. 在第一个下拉框中选择 **Dst.Address**。
3. 在第二个下拉框中选择 **in**。“in” 表示过滤器检查目标地址值是否在指定网络的范围内。
4. 输入用于比较数值的网络（在本示例中输入 “10.0.0.0/8”）。
5. 这些按钮用于向堆栈中添加或移除另一个过滤器。
6. 点击 **过滤** 按钮以应用该过滤器。

从截图中可以看到，WinBox 只筛选出了位于 10.0.0.0/8 范围内的路由。

比较运算符（截图中编号 **3**）可能因窗口而异。例如，“IP Route” 窗口只有两个：**is** 和 **in**。其他窗口可能有 “is not”、“contains”、“contains not” 等运算符。

WinBox 支持构建过滤器堆栈。例如，若需要按目的地址和网关进行过滤，则：

- 按上一示例所述设置第一个过滤器。
- 点击 **[+]** 按钮，在堆叠中添加另一个过滤器栏。
- 设置第二个过滤器，按网关过滤。
- 点击 **Filter** 按钮应用过滤器。

也可以按 **[-]** 按钮从堆栈中移除不需要的过滤器。

### 自定义显示的列 {#customizing-list-of-displayed-columns}

默认情况下，WinBox 显示最常用的参数。不过，有时需要查看其他参数，例如“BGP AS Path”或其他 BGP 属性，以监控路由是否被正确选择。

WinBox 允许为每个单独的窗口自定义显示的列。例如，要添加 BGP AS Path 列：

- 选择列标题右侧的小箭头按钮，或在路由列表上单击右键。
- 在弹出的菜单中移至 **Show Columns**，然后从子菜单中选取所需的列，在本例中为 **BGP AS Path**。带有勾选标记的列已显示。

![WinBox Route List context menu with Show Columns submenu listing available columns](/img/a5ce6d59141eb183.webp)

对窗口布局所做的更改会被保存，下次打开 WinBox 时将应用相同的列顺序和列宽。

#### 详细模式 {#detail-mode}

也可以启用 **Detail mode**。在此模式下，所有参数都以列的形式显示：第一列是参数名称，第二列是参数值。

要启用详细模式，请右键单击项目列表，然后从弹出菜单中选择 **Detail mode**。

![WinBox OSPF Neighbors list in detail mode with Detail Mode selected in the context menu](/img/8cf7d463cef428ca.webp)

#### 分类视图 {#category-view}

可以按类别列出条目。在此模式下，所有条目会按字母顺序或其他类别分组。例如，按名称排序时，条目可按字母顺序归类；也可以按类型归类，如下图所示。

要启用分类视图，请右键单击条目列表，然后在弹出菜单中选择 **Show Categories**。

![WinBox OSPF LSA list grouped by type with Show Categories selected in the context menu](/img/2d2eb1dc56fd6db0.webp)

### 拖放 {#drag--drop}

可以使用 WinBox 的拖放功能向路由器上传文件或从路由器下载文件。也可以在文件上单击鼠标右键并选择“Download”来下载该文件。

:::info
如果 WinBox 在 Linux 上通过 wine4 运行，则拖放功能可用。在两个 WinBox 窗口之间拖放可能会失败。
:::

### 流量监控 {#traffic-monitoring}

WinBox 可用于实时监控每个接口、队列或防火墙规则的流量。以下截图展示了以太网流量监控图。

![WinBox interface Traffic tab with Tx/Rx rate counters and live traffic graphs](/img/48c48d00be75a9d1.webp)

### 复制条目 {#item-copy}

以下演示在 WinBox 中复制项目有多么简单。在此示例中，使用 COPY 按钮将动态 PPPoE 服务器接口转换为静态接口。

此图显示了初始状态。如图所示，DR 表示“D”，即 Dynamic：

![WinBox PPP Interface list with a dynamic PPPoE server binding marked DR](/img/19ac0a67df718be8.webp)

双击接口并选择 COPY：

![WinBox PPPoE server binding interface window with the Copy button highlighted](/img/79bc5f683b6c8c5e.webp)

将出现新的接口窗口，并自动创建新名称（此处为 pppoe-in1）。

![WinBox New Interface window with the auto-generated name pppoe-in1 and the OK button highlighted](/img/28de9385ebb17cb8.webp)

在此 Down/Up 事件之后，该接口为 Static：

![WinBox PPP Interface list showing the copied pppoe-in1 interface as static and running (R)](/img/2ae520a470539e86.webp)

## 传输设置 {#transferring-settings}

- 受管路由器传输 - 在 File 菜单中，使用 Save As 和 Open 功能将受管路由器列表保存到文件，并在新的工作站上重新打开。

- 路由器会话传输 - 在 Tools 菜单中，使用 Export 和 Import 功能将现有会话保存到文件，然后在新工作站上重新导入。

## WinBox v3 键盘快捷键 {#winbox-v3-keyboard-shortcuts}

| 快捷键 | 说明 |
| :-- | :-- |
| <kbd>Control</kbd>+<kbd>F</kbd> | 查找 |
| <kbd>Control</kbd>+<kbd>G</kbd> | 查找下一个 |
| <kbd>F3</kbd> | 查找 / 查找下一个 |
| <kbd>Control</kbd>+<kbd>M</kbd> | 添加或编辑注释 |
| <kbd>Control</kbd>+<kbd>E</kbd> 或 <kbd>Num+</kbd> | 启用所选设置 |
| <kbd>Control</kbd>+<kbd>D</kbd> 或 <kbd>Num-</kbd> | 禁用所选设置 |
| <kbd>Control</kbd>+<kbd>+</kbd> | 放大 WinBox |
| <kbd>Control</kbd>+<kbd>-</kbd> | 缩小 WinBox |
| <kbd>Tab</kbd> | 选择下一个控件 |
| <kbd>Tab</kbd>+<kbd>Shift</kbd> | 选择上一个控件 |
| <kbd>Space</kbd> | 选中当前聚焦的控件 |
| <kbd>F4</kbd> 或 <kbd>Esc</kbd> | 关闭窗口 |
| <kbd>F6</kbd> | 聚焦上一个窗口 |
| <kbd>F6</kbd>+<kbd>Shift</kbd> | 聚焦下一个窗口 |
| <kbd>Insert</kbd> | 向列表中添加新条目 |
| <kbd>Delete</kbd> | 从列表中删除条目 |

## WinBox v4 键盘快捷键 {#winbox-v4-keyboard-shortcuts}

请参阅 WinBox v4 页面中的 [Keyboard Shortcuts](/docs/management-tools/winbox#keyboard-shortcuts)。

## 故障排除 {#troubleshooting}

### WinBox 无法连接到路由器 IP 地址，Neighbors 列表中不显示设备 {#winbox-cannot-connect-to-the-routers-ip-address-devices-do-not-show-up-in-the-neighbors-list}

确保 Windows 防火墙已设置为允许 WinBox 连接通过 Windows 防火墙中的 Private 和/或 Public 网络接口。可在 *Control Panel\System and Security\Windows Defender Firewall\Allowed applications* 中更改。或者禁用 Windows 防火墙。

### 通过路由器 MAC 地址连接时出现错误“(port 20561) timed out” {#i-get-an-error-port-20561-timed-out-when-connecting-to-the-routers-mac-address}

如果文件和打印机共享已禁用，Windows (7/8) 不允许 MAC 连接。

### 在 WinBox 的 IPv4 Neighbors 列表中找不到设备，或 MAC 连接失败并提示“ERROR could not connect to XX-XX-XX-XX-XX-XX” {#i-cant-find-my-device-in-winbox-ipv4-neighbors-list-or-mac-connection-fails-with-error-could-not-connect-to-xx-xx-xx-xx-xx-xx}

大多数网络驱动只有在主机设备具有 IP 配置时才会启用 IP 协议栈。请在主机设备上设置 IPv4 配置。

*有时设备会因缓存而被发现，但 MAC 连接仍会失败，并提示“ERROR: could not connect to XX:XX:XX:XX:XX:XX”。*

:::warning
WinBox MAC-ADDRESS 连接要求 MTU 值设置为 1500，且不分片。使用其他值可能导致性能不佳，并可能发生连接中断。
:::
