---
sidebar_key: "cli-reference"
title: "CLI 参考"
description: "CLI 参考文档按控制台路径说明 RouterOS 的命令菜单和属性。使用本节可查阅 RouterOS 功能的命令语法、配置对象和操作命令。"
source: https://manual.mikrotik.com/docs/cli-reference
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:18:38.219Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CLI 参考"
---

CLI 参考文档按控制台路径说明 RouterOS 命令菜单和属性。使用本节查阅 RouterOS 功能的命令语法、配置对象和操作命令。

## 参数类型 {#argument-types}

- **address** — 通用地址参数，呈现为 `address (flags=...)`；参见下方的[地址标志](/docs/cli-reference#address-flags)
- **alt** — 备选类型，可接受多种不同值类型中的一种
- **as** — 自治系统号（用于 BGP 路由）
- **bool** — 布尔值（true/false、yes/no）
- **cfg** — 配置条目标识符
- **composite** — 作为一组处理的多个参数的组合
- **date** — 日期和时间值
- **enum** — 枚举器，预定义值列在括号中
- **expr** — 表达式或条件（用于路由过滤器和脚本）
- **file** — 文件路径或名称引用
- **iface_enum** — 接口选择列表，通常可接受接口名称或预定义值，如 `all`、`none`、`dynamic`、`slave`；值列在花括号中
- **ipAddr** — IPv4 地址
- **ip6Addr** — IPv6 地址
- **ipPrefix** — 带前缀长度的 IPv4 地址
- **ip6Prefix** — 带前缀长度的 IPv6 地址
- **ipRange** — IPv4 地址范围
- **macAddr** — MAC 地址（可指定完整地址或使用通配符）
- **meter** — 信号质量级别，通常以 dBm 表示
- **multi** — 多值参数，接受已定义集合中的多个值
- **num** — 无符号整数，可用范围限制（例如 `[3 .. 20]`、`[.. 10]`、`[4 ..]`）；如果未明确指定，则为 32 位范围
- **numericon** — 显示时带单位后缀的数值
- **object** — 结构化值列表（例如地址表或配置项表）
- **pic** — 图片/位图值
- **range** — 数值范围（例如一组端口）
- **remote** — 对远程对象的引用（例如路由过滤器规则）
- **script** — 脚本源代码；呈现为 `alt { script: string }` 的参数接受 `/system script` 中现有脚本的名称，或内联脚本源代码
- **string** — 文本字符串
- **super** — 接受多种不同参数类型的复合类型；子类型列在花括号中，例如 `super { bool, time }`
- **switch** — 不带显式值参数的开关
- **time** — 持续时间或间隔，通常以秒为单位，可包含 `s`、`m`、`h`、`d` 等单位
- **timezone** — 时区或 UTC 偏移值
- **ubit** — 带命名位的位域，支持的位名称列在括号中，例如 `ubit (ip, ipv6)`
- **value** — 独立值标识符（通常用作 composite 或 enum 的一部分）
- **varName** — 变量名称引用（用于脚本）

参数类型可以嵌套，例如 `super {num, time, super {bool, ip}}`。

## 标准列表条目属性 {#standard-list-entry-properties}

列表菜单（即条目可添加、删除和重新排序的菜单）共享一组在各处行为一致的属性和命令，因此不会在每个菜单页的参数表中重复列出：

- **`comment`** — 条目的自由格式文本注释，限制为 16 KB
- **`disabled`** — 为 `yes` 时，条目处于非活动状态但仍保留在配置中；此类条目在列表中会标记为 `X`。`enable` 和 `disable` 命令用于切换此状态
- **`copy-from`** — `add` 命令的参数：以现有条目为基础创建新条目的副本
- **`place-before`** — `add` 和 `move` 命令的参数：将条目放置在列表中另一个条目的前面

## 标准打印修饰符 {#standard-print-modifiers}

`print` 命令还接受一些输出修饰符，这些修饰符同样未在各菜单页面中列出：

- **`detail`** — 打印每个条目的全部属性，而不是简要摘要
- **`as-value`** — 以值的形式而非格式化字符串返回输出，供脚本使用

## address-flags

**address** 类型呈现为 `address (flags=...)`，其中标志定义可接受的地址格式：

| 标志 | 含义 |
|------|---------|
| 4    | IPv4 地址 |
| 6    | IPv6 地址 |
| D    | DNS 名称（主机名） |
| i    | 接口名称本身作为值，代替地址（例如点对点接口作为路由网关） |
| /    | 带子网掩码的地址（CIDR 前缀） |
| v    | VRF（虚拟路由与转发实例） |
| %    | 地址上的接口后缀（区域说明符），例如 `fe80::1%ether1` 或 `00:11:22:33:44:55%ether1` |
| R    | 路由区分符 |
| S    | 自由格式前缀（例如 EVPN 前缀） |
| \+   | 地址列表 |
| :    | 端口或区域说明符 |
| L    | 链路本地地址 |
| m    | 组播地址 |

`i` 标志与 `%` 标志的区别在于接口出现的位置。使用 `i` 时，接口名称本身代替地址。使用 `%` 时，接口仅是附加在完整地址后的限定符，用于区分整个路由器范围内不唯一的地址，例如 IPv6 链路本地地址。

注意，`%interface` 后缀本身是 IPv6 链路本地寻址的一部分：没有区域说明符，链路本地地址不明确，因此任何接受 IPv6 地址的参数（标志 `6`）都接受 `link-local%interface`，即使其标志列表中不包含 `%`。`%` 标志表示该参数更广泛地支持此后缀，例如用于为 MAC Ping 选择出接口。
