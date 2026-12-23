---
sidebar_key: "cli-reference/interface/bridge/vlan/mvrp"
sidebar_position: 1
title: "mvrp"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/vlan/mvrp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/bridge/vlan/mvrp 
**类型：** Directory

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="bridge" typ="iface_enum">MVRP 属性所属的网桥接口。</ArgTableRow>
<ArgTableRow arg="port" typ="iface_enum">MVRP 属性所属的网桥端口。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">跟踪该 MVRP 属性所对应的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="registrar-state" typ="enum (IN | LV | MT) { IN:1, LV:2, MT:3 }">
记录其他参与者所声明属性的注册状态的 Registrar 状态机。其状态可以是 IN、LV 或 MT：
- IN - 已注册。
- LV - 之前已注册，但当前正在超时。
- MT - 未注册。
</ArgTableRow>

<ArgTableRow arg="applicant-state" typ="enum (Very anxious Observer | Very anxious Passive | Very anxious New | Anxious New | Anxious Active | Quiet Active | Leaving Active | Anxious Observer | Quiet Observer | Anxious Passive | Quiet Passive | Leaving Observer) { Very anxious Observer:1, Very anxious Passive:2, Very anxious New:3, Anxious New:4, Anxious Active:5, Quiet Active:6, Leaving Active:7, Anxious Observer:8, Quiet Observer:9, Anxious Passive:10, Quiet Passive:11, Leaving Observer:12 }">
声明属性的 Applicant 状态机。其状态可以是 VO、VP、VN、AN、AA、QA、LA、AO、QO、AP、QP 或 LO。每个状态由两个字母组成。第一个字母表示状态：
- V - 非常焦虑。
- A - 焦虑。
- Q - 平静。
- L - 即将离开。
第二个字母表示成员资格状态：
- A - 活跃成员。
- P - 被动成员。
- O - 观察者。
- N - 新成员。
例如，VP 表示“非常焦虑，被动成员”。
</ArgTableRow>
<ArgTableRow arg="last-event" typ="enum (New | JoinIn | In | JoinEmpty | Empty | Leave) { New:0, JoinIn:1, In:2, JoinEmpty:3, Empty:4, Leave:5 }">该属性最后处理的 MVRP 事件。</ArgTableRow>
</ArgTable>
