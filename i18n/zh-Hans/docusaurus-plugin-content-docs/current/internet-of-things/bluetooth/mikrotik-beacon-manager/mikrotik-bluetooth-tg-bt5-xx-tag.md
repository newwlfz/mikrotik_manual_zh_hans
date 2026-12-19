---
sidebar_key: "internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-bluetooth-tg-bt5-xx-tag"
sidebar_position: 3
title: "MikroTik Bluetooth TG-BT5-XX 标签更新日志"
source: https://manual.mikrotik.com/docs/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-bluetooth-tg-bt5-xx-tag
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "MikroTik Bluetooth TG-BT5-XX 标签更新日志"
---

## 2.5.0

- 新增广播类型“Device Name”。
- 降低设备在活动期间的功耗。对于短间隔广播，功耗降低效果将很明显。
- 启用带温度数据的信标时，可降低功耗。
- 降低 WDT（Watchdog 定时器）功耗。当启用任何广播间隔小于 7 秒的信标时，此改动将生效。

## 2.4.0

- 在所有广播中包含 ad flags 字段。
- 新增禁用密码保护的功能。
- 新增禁用加速度计的功能。
- 新增一个选项，使 MikroTik 格式载荷能够检测加速度计是否已禁用（flags 字段现在可指示加速度计的禁用状态）。
- 允许设置非标准广播间隔。
- 新增用于禁用某个广播信道的配置选项。
- 实现可配置的可连接广播，允许在无需按住磁铁的情况下，以可配置状态连接到标签。
- 为加速度计新增配置选项，用于设置滤波器类型：HPF、LPF（高通或低通滤波器）。
- 改进日志记录。

## 2.3.1

- 提升设备性能。

## 2.3.0

- 升级 Bluetooth 协议栈版本。
- 提升设备性能。

## 2.2.0

- 新增对非标准广播间隔的支持。

## 2.1.0

- 修复从出厂休眠模式唤醒后出现的时序不一致问题。
- 优化设备进入配置模式前的 LED 显示行为。

## 2.0.0

- 限制将唤醒阈值设置为 0g。
- 新增写保护功能。
- 提高唤醒阈值的最小有效值。
- 升级 Bluetooth 协议栈版本。

## 1.6.0

- 提升数据日志的稳定性。
- 新增选项，允许用户手动校准传感器的温度（偏移）。

## 1.5.0

- 新增触发器 Impact。
- 新增 Data Logs。

## 1.4.0

- 新增将设备重置回广播模式的选项。
- 新增清除已保存日志消息的选项。
- 新增 Unix Time 参数。
