---
sidebar_key: "cli-reference/disk/btrfs/subvolume"
sidebar_position: 2
title: "subvolume"
source: https://manual.mikrotik.com/docs/cli-reference/disk/btrfs/subvolume
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## disk/btrfs/subvolume
**条件：** !smips
**系统能力：** storage
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">该条目是文件系统的根子卷，显示为 `<FS_ROOT>`；它随文件系统自动创建。</ArgTableRow>
<ArgTableRow arg="S" typ="snapshot">该子卷是使用 `parent` 参数创建的快照。</ArgTableRow>
<ArgTableRow arg="r" typ="read-only">该子卷为只读。</ArgTableRow>
<ArgTableRow arg="D" typ="dead">该子卷已失效，例如正在被删除。</ArgTableRow>
<ArgTableRow arg="M" typ="mounted">子卷挂载在其 `mountpoint` 下（`mount=yes`）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="fs" typ="enum" mandatory="1">子卷所属 Btrfs 文件系统的标签，如 [`filesystem`](./filesystem.md) 中所示。</ArgTableRow>
<ArgTableRow arg="parent" typ="enum">Subvolume the new subvolume is created from. With `parent`, the new subvolume becomes a snapshot of the parent and shares its content at the time of creation. See [Btrfs 子卷和快照](../../../storage/btrfs/snapshots.md).</ArgTableRow>
<ArgTableRow arg="name" typ="string">子卷的名称。类似路径的名称（例如 `Snapshots/backup-10`）会将子卷置于另一个子卷内；此时 `top-level` 显示包含它的子卷。</ArgTableRow>
<ArgTableRow arg="read-only" typ="bool">子卷是否为只读（`r - READ-ONLY` 标志）。默认：否。</ArgTableRow>
<ArgTableRow arg="mount" typ="bool">子卷是否挂载在其 `mountpoint` 下（`M - MOUNTED` 标志）。默认：否。</ArgTableRow>
<ArgTableRow arg="mountpoint" typ="string">子卷所挂载的挂载点，相对于文件系统挂载点。默认为子卷名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="top-level" typ="enum">子卷所在的顶级子卷，例如 `Snapshots`；当子卷直接位于文件系统根目录下时为 `<FS_ROOT>`。</ArgTableRow>
<ArgTableRow arg="fullname" typ="string">子卷在文件系统中的完整路径，例如 `Snapshots/backup-10`。</ArgTableRow>
<ArgTableRow arg="uuid" typ="string">子卷的 UUID。</ArgTableRow>
<ArgTableRow arg="received-uuid" typ="string">使用 Btrfs [`transfer`](./transfer.md) 接收该子卷时，发送端上该子卷的 UUID；对于本地创建的子卷，此值为空。</ArgTableRow>
<ArgTableRow arg="creation-time" typ="date">子卷的创建日期和时间。</ArgTableRow>
<ArgTableRow arg="subvolume-id" typ="num">子卷的 Btrfs ID 号。</ArgTableRow>
<ArgTableRow arg="generation" typ="num">Btrfs 子卷的事务代。</ArgTableRow>
<ArgTableRow arg="dead" typ="bool">子卷是否为死子卷（`D - DEAD` 标志）。</ArgTableRow>
<ArgTableRow arg="snapshot" typ="bool">子卷是否为快照（`S - SNAPSHOT` 标志）。</ArgTableRow>
<ArgTableRow arg="send-trans-id" typ="num">子卷参与的最近一次发送的 Btrfs 事务 ID。</ArgTableRow>
<ArgTableRow arg="send-time" typ="date">子卷上次通过 Btrfs 传输发送的时间。</ArgTableRow>
<ArgTableRow arg="recv-trans-id" typ="num">创建该子卷的接收操作的 Btrfs 事务 ID。</ArgTableRow>
<ArgTableRow arg="recv-time" typ="date">子卷通过 Btrfs 传输接收的时间。</ArgTableRow>
<ArgTableRow arg="snapshots" typ="multi { array-id, snapshot: enum
 }">从该子卷创建的快照。</ArgTableRow>
<ArgTableRow arg="path" typ="string">子卷通过 Btrfs [`transfer`](./transfer.md) 接收到的路径（接收端的 `file=`）；对于本地创建的子卷，该字段为空。</ArgTableRow>
</ArgTable>
