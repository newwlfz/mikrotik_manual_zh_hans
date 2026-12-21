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
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "WinBox v3（旧版）"
---

:::warning
本页介绍旧版 WinBox v3 应用，这是一个 Windows 程序，在 Linux 和 macOS 上只能通过 Wine 运行。MikroTik 现已提供 **WinBox v4**，这是面向 Windows、Linux 和 macOS 的原生跨平台应用。当前版本请参阅 [WinBox v4 文档](./winbox.md)。
:::

WinBox 是一个用于管理 MikroTik RouterOS 的小型工具，具有快速、简洁的图形界面。它是原生 Win32/Win64 二进制程序，也可通过 Wine 在 **Linux** 和 **macOS (OSX)** 上运行。WinBox 界面功能尽可能贴近控制台功能，因此手册中没有单独的 WinBox 章节。部分高级配置和系统关键配置无法在 WinBox 中完成，例如更改接口的 MAC 地址。

WinBox v3.14 及更高版本使用以下安全特性：

- WinBox.exe 使用由 SIA Mikrotīkls (MikroTik) 颁发的 Extended Validation 证书签名。
- WinBox 使用 ECSRP 进行密钥交换和身份验证（需要较新版本的 WinBox）。
- 双方都会验证对方知道密码（无法实施中间人攻击）。
- 在 RoMON 模式下，WinBox 需要最新版本的 agent 才能连接到运行最新版本的路由器。
- WinBox 使用 AES128-CBC-SHA 作为加密算法（需要 WinBox v3.14 及更高版本）。

## 启动 WinBox {#start-winbox}

从 [MikroTik 下载页面](https://www.mikrotik.com/download) 下载 WinBox 加载器。打开下载的 WinBox.exe，WinBox 加载器窗口随即打开。WinBox 加载器有两种模式：默认启用的 simple 模式和 advanced 模式。

### 简单模式 {#simple-mode}

首次打开 WinBox 加载器时，使用 simple 模式的布局：

![WinBox loader in simple mode with Connect To, Login and Password fields and the Neighbors list](/img/2386fa4e45dcbbe8.webp)

要连接到路由器，输入路由器的 IP 或 MAC 地址，输入用户名和密码（如有），然后选择 **Connect** 按钮。也可以在 IP 地址后输入端口号，以冒号分隔，例如 192.168.88.1:9999。可以在 RouterOS 的 [services](../system-information-and-utilities/services.md) 菜单中更改端口。

:::warning
尽可能使用 IP 地址。MAC 会话使用网络广播，并非 100% 可靠。
:::

您也可以使用邻居发现来列出可用路由器。使用 **Neighbors** 选项卡：

![WinBox loader Neighbors tab with the Refresh button and a list of discovered routers](/img/8458e9e261d09be6.webp)

在已发现的路由器列表中，选择 IP 或 MAC 地址列以连接到该路由器。如果选择 IP 地址，WinBox 将使用 IP 地址连接。如果选择 MAC 地址，WinBox 将使用 MAC 地址连接。

:::info
邻居发现还会显示与 WinBox 不兼容的设备，例如 Cisco 路由器或任何其他使用 CDP（Cisco Discovery Protocol）的设备。如果尝试连接到 SwOS 设备，连接将在 Web 浏览器中打开。
:::

#### 简单模式按钮和字段 {#simple-mode-buttons-and-fields}

- **Connect** - 连接到路由器。
- **Connect To RoMON** - 连接到 [RoMON](./romon.md) 代理。
- **Add/Set** - 在 **Managed** 选项卡中保存或编辑已保存路由器列表中的条目。
- **Open In New Window** - 保持加载器在后台打开，并为每个连接到的设备打开一个新窗口。
- **Connect To:** - 路由器的目标 IP 或 MAC 地址。
- **Login** - 用于身份验证的用户名。
- **Password** - 用于身份验证的密码。
- **Keep Password** - 如果未勾选，密码不会保存到列表中。

#### 加载器菜单 {#loader-menu}

- **文件**
  - **新建** - 在指定位置创建新的受管路由器列表。
  - **打开** - 打开受管路由器列表文件。
  - **另存为** - 将当前受管路由器列表保存到文件。
  - **退出** - 退出 WinBox 加载器。

- **工具**
  - **高级模式** - 启用或禁用高级模式视图。
  - **导入** - 导入已保存的会话文件。
  - **导出** - 导出已保存的会话文件。
  - **移动会话文件夹** - 更改会话文件的存储路径。
  - **清除缓存** - 清除 WinBox 缓存。
  - **检查更新** - 检查 WinBox 加载器的更新。

### 高级模式 {#advanced-mode}

要显示更多 WinBox 加载器参数，请通过 **Tools > Advanced Mode** 启用高级模式：

![WinBox loader in advanced mode with extra Session, Note, Group and RoMON Agent fields](/img/65025ace540ede2e.webp)

#### 高级模式按钮和字段 {#advanced-mode-buttons-and-fields}

按钮和复选框：

- **Browse** - 浏览特定会话的文件目录。
- **Keep Password** - 如果未勾选，密码不会保存到列表中。
- **Autosave Session** - 自动保存所连接设备的会话。
- **Open In New Window** - 在新窗口中打开路由器并保持加载器打开，以便连接更多路由器。

Fields:

- **Session** - 已保存的路由器会话。
- **Note** - 分配给已保存路由器条目的备注。
- **Group** - 已保存路由器条目所属的组。
- **RoMON Agent** - 从可用设备列表中选择 RoMON 代理。

:::danger
受管理的路由器列表已加密，但**如果**未为其设置主密码，其他 WinBox 仍可加载该列表！
:::

### 命令行 {#command-line}

可以使用命令行自动传递 connect-to 地址、用户、密码和会话（WinBox 4 中为“workspace”）参数：

```text
winbox.exe [<connect-to> [<login> [<password>]] <session|workspace>]
```

例如，不带密码：

```text
winbox.exe 192.168.99.1 admin "" "<own>"
```

此命令以用户 “admin” 且无密码的方式连接到路由器 192.168.99.1，并使用会话或工作区 `<own>`。

也可以使用命令行自动传入 connect-to 地址、用户和密码参数，从而通过 RoMON 连接到路由器。在这种情况下，RoMON 代理必须已保存在受管路由器列表中，这样 WinBox 才能知道该设备的用户名和密码：

```text
winbox.exe --romon [<romon-agent> [<connect-to> [<login> [<password>]]] <session|workspace>]
```

例如，无密码时：

```text
winbox.exe --romon 192.168.99.1 D4:CA:6D:E1:B5:7D admin "" "<own>"
```

此命令通过 RoMON 代理 192.168.99.1 以用户 “admin” 且无密码的方式连接到路由器 D4:CA:6D:E1:B5:7D，并应用会话或工作区 `<own>`。

### IPv6 连接 {#ipv6-connectivity}

WinBox 支持 IPv6 连接。要连接到路由器的 IPv6 地址，请将该地址放在方括号中，与 Web 浏览器连接 IPv6 服务器时的做法相同。例如：

```text
[2001:db8::1]
```

要连接到链路本地地址，请在 `%` 符号后输入接口索引：

```text
[fe80::a00:27ff:fe70:e88c%2]
```

要将 WinBox 连接到非默认端口，请在右方括号后输入端口号。

WinBox 邻居发现功能可发现启用了 IPv6 的路由器。每台启用了 IPv6 的路由器都有两个条目：一个包含 IPv4 地址，另一个包含 IPv6 链路本地地址。选择要连接的条目。

### 在 macOS 上运行 WinBox {#run-winbox-on-macos}

从 macOS 10.15 Catalina 开始，Apple 移除了对 32 位应用程序的支持，因此常规版 Wine 和常规版 WinBox 在该操作系统上不再可用。Wine 为 macOS 提供了 64 位版本，MikroTik 也提供了特殊的 [WinBox64.exe](https://mt.lv/winbox64) 版本。

运行 WinBox64：

1. 从 [Wine macOS 构建页面](https://github.com/Gcenx/macOS_Wine_builds/releases) 安装最新的 Wine（wine-devel-7.X-osx64.tar.xz），并从 MikroTik 下载页面下载 [WinBox64.exe 可执行文件](https://mt.lv/winbox64)。
2. 使用 Wine64.app 打开 WinBox64.exe（“打开方式”> Wine64.app）。

### 在 Linux 上运行 WinBox {#run-winbox-on-linux}

在 Linux 上运行 WinBox 时，请使用 Wine 模拟软件。请安装 Microsoft 字体包，否则 WinBox 窗口可能显示失真。

## 界面概览 {#interface-overview}

WinBox 界面的设计对大多数用户而言直观易用。界面由以下部分组成：

- 顶部的主工具栏，可在此添加信息字段，例如 CPU 和内存使用率。
- 左侧的菜单栏，列出所有可用菜单和子菜单。该列表取决于已安装的软件包。例如，仅当安装了 `container` 软件包时，才会显示 **Container** 菜单。
- 工作区，所有菜单窗口均在此打开。

![WinBox main window with labelled title bar, undo/redo, menu bar, work area and secure mode indicator](/img/4364a0cd0d4b63d0.webp)

标题栏显示当前 WinBox 会话所连接的路由器。信息格式如下：

```text
[username]@[Router's IP or MAC] ( [RouterID] ) - WinBox [ROS version] on [RB model] ([platform])
```

在截图中，用户 **krisjanis** 已使用 IPv4/IPv6 地址 **[fe80::4e5e:cff:fef6:c0ab%3]** 登录路由器。路由器 ID 为 **3C18-Krisjanis\_GW**，标题栏还显示已安装的 RouterOS 版本，RouterBOARD 为 **CCR1036-12G-4S**，平台为 **tile**。

主工具栏左侧包含：

- **Undo**
- **Redo**
- **Safe Mode**
- 已加载的会话

有关安全模式和撤销操作，请参阅[配置管理](../getting-started/configuration-management.md#work-safely-with-safe-mode)。

右侧包含：

- 一个指示器，显示 WinBox 会话是否使用加密。
- 一个以绿色条显示的 WinBox 流量指示器。
- 自定义信息字段。要添加一个，右键单击工具栏，然后从列表中选择一个信息字段。

## 工作区和子窗口 {#work-area-and-child-windows}

WinBox 采用 MDI 接口：所有菜单配置（子）窗口都附加到 WinBox 主（父）窗口，并显示在工作区中。

![WinBox work area with Route List and Interface List child windows open](/img/f29744586ba9cec8.webp)

无法将子窗口拖出工作区。在截图中，**Interface** 窗口被拖出可见工作区，底部出现水平滚动条。如果任何窗口位于可见工作区边界之外，则会出现垂直或水平滚动条。

### 子窗口工具栏 {#child-window-toolbar}

每个子窗口都有自己的工具栏。大多数窗口具有相同的工具栏按钮集合：

- ![添加按钮（红色加号）](/img/883766965d361780.webp) **Add**：向列表添加新项目。
- ![移除按钮（减号）](/img/93d58ae7b5d3ef41.webp) **Remove**：从列表中移除所选项目。
- ![启用按钮（蓝色对勾）](/img/75ed54893c8f6bc2.png) **Enable**：启用所选项目（与控制台中的 **enable** 命令相同）。
- ![禁用按钮（红色叉号）](/img/d7e0e7b8749d2475.png) **Disable**：禁用所选项目（与控制台中的 **disable** 命令相同）。
- ![注释按钮（黄色便笺）](/img/d5c7e3b62122a731.png) **Comment**：添加或编辑注释。
- ![排序按钮（漏斗）](/img/53e2f89ba914e7ef.png) **Sort**：按各种参数对项目排序，如下一节所示。

几乎所有窗口的工具栏右侧都有快速搜索字段。WinBox 会搜索所有项目以查找在此字段中输入的文本并将其高亮显示，如下图所示。

![WinBox Route List with quick search text highlighted in matching routes and the routing table drop-down open](/img/be58bd09dcf01eb9.webp)

右侧快速搜索字段旁边是一个下拉框。在打开的 IP Route 窗口中，该下拉框按路由表筛选项目。例如，选择 **main** 时，仅列出 main 路由表中的路由。
所有防火墙窗口都有类似的下拉框，用于按链筛选规则。

### 筛选显示的项目 {#filter-displayed-items}

几乎每个窗口都有 **Sort** 按钮。选择该按钮后，会出现若干选项，如下图所示。

![WinBox Route List filter bar with numbered callouts filtering Dst. Address in 10.0.0.0/8](/img/e027e597d0b92801.webp)

该示例演示如何筛选 10.0.0.0/8 范围内的路由：

1. 单击 **Sort** 按钮。
2. 从第一个下拉框中选择 **Dst.Address**。
3. 从第二个下拉框中选择 **in**。“in”表示过滤器检查目标地址值是否位于指定网络的范围内。
4. 输入用于比较的网络（本示例中为“10.0.0.0/8”）。
5. 使用这些按钮可向筛选器堆栈中添加另一个筛选器，或从中移除一个筛选器。
6. 单击 **Filter** 按钮以应用筛选器。

在截图中，WinBox 仅显示 10.0.0.0/8 范围内的路由。

比较运算符（截图中编号 **3** 处）可能因窗口而异。例如，“IP Route”窗口只有两个：**is** 和 **in**。其他窗口则有“is not”、“contains”、“contains not”等运算符。

WinBox 可以构建过滤器堆栈。例如，按目标地址和网关进行过滤：

- 按上一个示例所述设置第一个过滤器。
- 按 **[+]** 按钮向堆栈中添加另一个过滤器栏。
- 设置第二个过滤器以按网关过滤。
- 按 **Filter** 按钮应用过滤器。

要从堆栈中移除过滤器，按 **[-]** 按钮。

### 自定义显示的列 {#customize-the-displayed-columns}

默认情况下，WinBox 显示最常用的参数。要查看其他参数，例如“BGP AS Path”或其他 BGP 属性，以检查路由选择是否正确，请自定义显示的列。每个窗口都有自己的列设置。例如，要添加 BGP AS 路径列：

- 选择列标题右侧的小箭头按钮，或右键单击路由列表。
- 在弹出的菜单中，转到 **Show Columns** 并从子菜单中选择该列，在此例中为 **BGP AS Path**。带有勾选标记的列表示已显示。

![WinBox Route List context menu with Show Columns submenu listing available columns](/img/a5ce6d59141eb183.webp)

WinBox 会保存对窗口布局的更改，并在下次打开 WinBox 时应用相同的列顺序和大小。

#### 详细模式 {#detail-mode}

在 **Detail mode** 中，所有参数都显示在列中：第一列是参数名称，第二列是参数值。

要启用详细模式，右键单击项目列表，然后在弹出菜单中选择 **Detail Mode**。

![WinBox OSPF Neighbors list in detail mode with Detail Mode selected in the context menu](/img/8cf7d463cef428ca.webp)

#### 分类视图 {#category-view}

可以按类别列出项目。在此模式下，所有项目按字母顺序或其他类别分组。例如，按名称排序的项目按字母顺序分类，项目也可以按类型分类，如下图所示。

要启用类别视图，右键单击项目列表，然后在弹出菜单中选择 **Show Categories**。

![WinBox OSPF LSA list grouped by type with Show Categories selected in the context menu](/img/2d2eb1dc56fd6db0.webp)

### 拖放 {#drag-and-drop}

要将文件上传到路由器或从路由器下载文件，请在 WinBox 中拖放文件。也可以右键单击文件并选择 **Download** 进行下载。

:::info
拖放功能仅在 WinBox 运行于 Linux 且使用 wine4 时可用。在两个 WinBox 窗口之间拖放可能会失败。
:::

### 流量监控 {#traffic-monitoring}

WinBox 可以实时监控每个接口、队列或防火墙规则的流量。以下截图显示以太网流量监控图。

![WinBox interface Traffic tab with Tx/Rx rate counters and live traffic graphs](/img/48c48d00be75a9d1.webp)

### 复制项目 {#copy-an-item}

本示例使用 **Copy** 按钮将动态 PPPoE 服务器接口转换为静态接口。

初始状态下，该接口带有 DR 标志，其中“D”表示动态：

![WinBox PPP Interface list with a dynamic PPPoE server binding marked DR](/img/19ac0a67df718be8.webp)

双击该接口并选择 **Copy**：

![WinBox PPPoE server binding interface window with the Copy button highlighted](/img/79bc5f683b6c8c5e.webp)

此时会打开一个新的接口窗口，其名称自动生成（此处为 pppoe-in1）。

![WinBox New Interface window with the auto-generated name pppoe-in1 and the OK button highlighted](/img/28de9385ebb17cb8.webp)

发生此 down 和 up 事件后，接口处于静态状态：

![WinBox PPP Interface list showing the copied pppoe-in1 interface as static and running (R)](/img/2ae520a470539e86.webp)

## 传输设置 {#transfer-settings}

- **受管路由器传输** - 在 **File** 菜单中，使用 **Save As** 将受管路由器列表保存到文件，使用 **Open** 在新工作站上再次打开该文件。
- **路由器会话传输** - 在 **Tools** 菜单中，使用 **Export** 将现有会话保存到文件，使用 **Import** 在新工作站上重新导入这些会话。

## WinBox v3 键盘快捷键 {#winbox-v3-keyboard-shortcuts}

| 快捷键 | 说明 |
| :-- | :-- |
| <kbd>Control</kbd>+<kbd>F</kbd> | 查找 |
| <kbd>Control</kbd>+<kbd>G</kbd> | 查找下一个 |
| <kbd>F3</kbd> | 查找 / 查找下一个 |
| <kbd>Control</kbd>+<kbd>M</kbd> | 添加或编辑注释 |
| <kbd>Control</kbd>+<kbd>E</kbd> 或 <kbd>Num+</kbd> | 启用所选项 |
| <kbd>Control</kbd>+<kbd>D</kbd> 或 <kbd>Num-</kbd> | 禁用所选项 |
| <kbd>Control</kbd>+<kbd>+</kbd> | 放大 WinBox |
| <kbd>Control</kbd>+<kbd>-</kbd> | 缩小 WinBox |
| <kbd>Tab</kbd> | 选择下一个控件 |
| <kbd>Tab</kbd>+<kbd>Shift</kbd> | 选择上一个控件 |
| <kbd>Space</kbd> | 选择当前获得焦点的控件 |
| <kbd>F4</kbd> 或 <kbd>Esc</kbd> | 关闭窗口 |
| <kbd>F6</kbd> | 将焦点移至上一个窗口 |
| <kbd>F6</kbd>+<kbd>Shift</kbd> | 将焦点移至下一个窗口 |
| <kbd>Insert</kbd> | 向列表添加新条目 |
| <kbd>Delete</kbd> | 从列表删除条目 |

## WinBox v4 键盘快捷键 {#winbox-v4-keyboard-shortcuts}

请参阅 WinBox v4 页面中的 [Keyboard Shortcuts](./winbox.md#keyboard-shortcuts)。

## 故障排除 {#troubleshooting}

### WinBox 无法连接到路由器 IP 地址，Neighbors 列表中不显示设备 {#winbox-cannot-connect-to-the-routers-ip-address-devices-do-not-show-up-in-the-neighbors-list}

确保 Windows 防火墙允许 WinBox 连接通过专用或公用网络接口（或两者）。可以在 *Control Panel\System and Security\Windows Defender Firewall\Allowed applications* 中更改此设置，或禁用 Windows 防火墙。

### MAC 连接失败，报错“（port 20561）timed out” {#mac-connection-fails-with-error-port-20561-timed-out}

如果禁用了文件和打印机共享，Windows（7/8）不允许 MAC 连接。

### 设备未出现在 IPv4 邻居列表中，或 MAC 连接失败并提示“ERROR could not connect to XX-XX-XX-XX-XX-XX” {#the-device-is-missing-from-the-ipv4-neighbors-list-or-mac-connection-fails-with-error-could-not-connect-to-xx-xx-xx-xx-xx-xx}

大多数网络驱动仅在主机设备已配置 IP 时才会启用 IP 协议栈。请在主机设备上设置 IPv4 配置。

有时设备会因缓存而被发现，但 MAC 连接仍会失败并提示“ERROR: could not connect to XX:XX:XX:XX:XX:XX”。

:::warning
WinBox 的 MAC 地址连接要求 MTU 为 1500 且不分片。其他取值可能导致性能不佳，连接也可能中断。
:::
