---
sidebar_key: "hardware/leds"
sidebar_position: 4
title: "LED"
description: "RouterOS 支持在受支持的设备上自定义 LED 行为，用于指示无线信号强度、接口流量活动及其他状态。用户可为无线信号强度、以太网活动或调制解调器信号等特定功能配置单个 LED，但需留意有关硬件限制的警告。"
tags:
  - 'leds'
  - 'system-configuration'
source: https://manual.mikrotik.com/docs/hardware/leds
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

`/system/leds` 菜单用于设置设备各 LED 的显示内容：接口流量或链路速率、无线信号强度、调制解调器信号、PoE 输出状态、CAPsMAN 连接，或可由脚本切换的固定开启或关闭状态。

:::warning
并非所有板卡都具备支持此功能所需的硬件能力。
:::

## 查看 LED 配置 {#view-the-led-configuration}

每台设备都有各自的默认 LED 条目，以 `*`（默认）标志标记。例如，hAP ac³ 会显示每个以太网端口的流量以及 ether5 的 PoE 输出状态：

```ros
[admin@MikroTik] > /system/leds/print
Flags: * - DEFAULT
Columns: TYPE, INTERFACE, LEDS
#   TYPE                INTERFACE  LEDS   
0 * poe-out                        poe-led
1 * interface-activity  ether1     led1   
2 * interface-activity  ether2     led2   
3 * interface-activity  ether3     led3   
4 * interface-activity  ether4     led4   
5 * interface-activity  ether5     led5   
```

:::warning
在 RB Groove 上，默认条目使用五个 LED 显示无线信号强度，使用一个 LED 显示以太网活动。
:::

不同设备的 LED 名称有所不同。要列出设备的 LED，请输入 `/system/leds/add leds=`，然后按 <kbd>Tab</kbd>。

## 更改 LED 显示的内容 {#change-what-an-led-shows}

一个 LED 只能属于一个条目。如果为已使用的 LED 再添加第二个条目，操作会失败并提示 `One led can't have multiple assigments!`，因此应改为修改现有条目。例如，让 ether1 的 LED 仅显示接收的流量：

```ros
/system/leds/set [find leds=led1] type=interface-receive \
    interface=ether1
```

要将条目恢复为默认值，请重置该条目：

```ros
/system/leds/reset [find leds=led1]
```

### 从脚本控制 LED {#control-an-led-from-a-script}

`on` 和 `off` 类型会使 LED 永久点亮或保持熄灭，因此脚本可以将 LED 用作信号：

```ros
/system/leds/set [find leds=led1] type=on
/system/leds/set [find leds=led1] type=off
```

在 RB951 上启用 User ACT LED 以显示当前 CAP 状态：

```ros
/system/leds/add leds=user-led type=ap-cap
```

### 显示调制解调器信号强度 {#show-the-modem-signal-strength}

调制解调器示例会新增条目。它们仅对未被其他条目使用的 LED 有效；当设备的默认条目已使用这些 LED 时，请改用 `set` 修改这些条目。

调制解调器信号强度的完整范围为 -113..-51。`modem-signal-threshold` 提高 LED 显示的最弱信号，本示例中提高到 -91，因此 LED 显示的范围为 -91..-51。该范围按条目中的 LED 数量等分。信号高于 -91 时第一个 LED 点亮，信号达到 -51 时最后一个 LED 点亮。

```ros
/system/leds/add interface=lte1 leds=led1,led2,led3,led4,led5 \
    modem-signal-threshold=-91 type=modem-signal
```

### 显示调制解调器接入技术 {#show-the-modem-access-technology}

`modem-technology` 类型按调制解调器技术代际依次点亮 LED：GSM、3G、LTE。条目中的 LED 数量决定每个 LED 显示的内容：

- 1 个 LED：LTE 活动时，`led1` 点亮。
- 2 个 LED：`led1` - 3G，`led2` - LTE。
- 3 个 LED：`led1` - GSM，`led2` - 3G，`led3` - LTE。

```ros
/system/leds/add interface=lte1 leds=led1,led2,led3 \
    type=modem-technology
```

## 关闭所有 LED（LED 深色模式） {#turn-off-all-leds-led-dark-mode}

`/system/leds/settings` 中的 `all-leds-off` 用于设置设备的所有 LED 是否关闭以及何时关闭：`immediate`、`after-1min`、`after-1h` 或 `never`（默认）：

```ros
/system/leds/settings/set all-leds-off=immediate
```

在不支持 LED 深色模式的设备上，该命令会失败并提示 `This feature is not supported on this board!`。要使用按钮切换深色模式，请参阅[使用 Mode 按钮切换 LED 深色模式](./routerboard.md#toggle-led-dark-mode-with-the-mode-button)。

以下设备支持 LED 暗模式；但受设备设计限制，部分 LED 仍无法关闭。

### 室内设备 {#indoor-devices}

| RouterBoard | LED 说明 |
| :-- | :-- |
| **CRS305-1G-4S+; CRS309-1G-8S+** | 关闭除以太网 LED 和电源 LED 之外的所有 LED |
| **RB5009UG+S+IN; RB5009UPr+S+** | 关闭所有 LED |
| **L009UiGS-RM; L009UiGS-2HaxD-IN** | 关闭 PWR、USR 和 Ether1 LED |
| **L41G-2axD; L41G-2axD&FG621-EA (hAP ax lite series)** | 关闭除以太网 LED 之外的所有 LED |
| **RB760iGS (hEX S)** | 关闭电源 LED 和 SFP LED |
| **E50UG** | 关闭除 Ethernet1 LED 之外的所有 LED |
| **RB924i-2nD-BT5&BG77; RB924iR-2nD-BT5&BG77 (KNOT series)** | 关闭所有 LED |
| **RB951Ui-2HnD** | 关闭除电源 LED 之外的所有 LED |
| **RB951Ui-2nD (hAP); RB952Ui-5ac2nD (hAP ac lite); RB952Ui-5ac2nD-TC (hAP ac lite TC)** | 关闭除电源 LED 之外的所有 LED |
| **RB962UiGS-5HacT2HnT (hAP ac)** | 关闭除 Port5 PoE LED 之外的所有 LED |
| **RBcAP2n; RBcAP2nD (cAP)** | 关闭所有 LED |
| **RBcAPGi-5acD2nD (cAP ac); RBcAPGi-5acD2nD-XL (cAP XL ac)** | 关闭所有 LED |
| **cAPGi-5HaxD2HaxD (cAP ax)** | 关闭除以太网 LED 之外的所有 LED |
| **RBD25G/RB25GR-5HPacQD2HPnD (Audience)** | 关闭除以太网 LED 之外的所有 LED |
| **RBD52G-5HacD2HnD-TC (hAP ac^2)** | 关闭所有 LED |
| **RBD53iG-5HacD2HnD (hAP ac^3)** | 关闭所有 LED |
| **RBD53G-5HacD2HnD-TC (Chateau series)** | 关闭所有 LED |
| **RBwsAP5Hac2nD (wsAP ac lite)** | 关闭所有 LED |
| **C52iG-5HaxD2HaxD-TC (hAP ax^2)** | 关闭除以太网 LED 之外的所有 LED |
| **C53UiG+5HPaxD2HPaxD (hAP ax^3)** | 关闭除以太网 LED 之外的所有 LED |
| **S53UG+5HaxD2HaxD-TC (Chateau ax series)** | 关闭除以太网 LED 之外的所有 LED |

### 无线系统 {#wireless-systems}

| RouterBoard | LED 说明 |
| :-- | :-- |
| **CME22-2n-BG77 (CME Gateway)** | 关闭所有 LED |
| **CubeG-5ac60ay (Cube 60Pro ac); CubeG-5ac60ay-SA (CubeSA 60Pro ac)** | 关闭所有 LED |
| **CubeG-5ac60ad (Cube 60G ac)** | 关闭所有 LED |
| **RB912R-2nD-LTm (ltAP mini / ltAP mini LTE kit)** | 关闭所有 LED |
| **RB912UAG-6HPnD (BaseBox 6)** | 关闭所有 LED |
| **RBD23UGS-5HPacD2HnD (NetMetal ac^2)** | 关闭所有 LED |
| **L11UG-5HaxD; L11UG-5HaxD-NB (NetBox 5 ax)** | 关闭所有 LED |
| **L22UGS-5HaxD2HaxD-15S (mANTBox ax 15s)** | 关闭所有 LED |
| **L23UGSR-5HaxD2HaxD; L23UGSR-5HaxD2HaxD-NM (NetMetal ax)** | 关闭所有 LED |
| **RBLDF-2nD (LDF 2); RBLDF-5nD (LDF 5); RBLHGR** | 关闭所有 LED |
| **RBLDFG-5acD (LDF 5 ac)** | 除以太网 LED 外，关闭所有 LED |
| **RBLHG2nD (LHG 2); RBLHG2nD-XL (LHG XL 2)** | 关闭所有 LED |
| **RBLHG5nD (LHG 5); RBLHG5HPnD (LHG HP5); RBLHG5HPnD-XL (LHG XL HP5)** | 关闭所有 LED |
| **RBLHGG-5acD (LHG 5 ac); RBLHGG-5acD-XL (LHG XL 5 ac); RBLHGG-5HPacD2HPnD (LHG XL 52 ac); RBSXTsqG-5acD (SXTsq 5 ac)** | 除以太网 LED 外，关闭所有 LED |
| **RBLHGG-60ad (Wireless Wire Dish)** | 关闭所有 LED |
| **LHGGM&EG18-EA (LHG LTE18 kit); ATLGM&EG18-EA (ATL LTE18 kit)** | 关闭所有 LED |
| **RBLtAP-2HnD (LtAP)** | 除以太网 LED 外，关闭所有 LED |
| **RBSXTsq-60ad (SXTsq Lite60); RBCube-60ad (Cube Lite60)** | 关闭所有 LED |
| **RBwAPG-60ad (Wireless Wire)** | 关闭所有 LED |
| **RBwAPGR-5HacD2HnD (wAP ac)** | 除以太网 LED 外，关闭所有 LED |

所有 LED 属性和取值均在 CLI 参考中说明：[`/system/leds`](./leds.md) 和 [`/system/leds/settings`](../cli-reference/system/leds/settings.md)。
