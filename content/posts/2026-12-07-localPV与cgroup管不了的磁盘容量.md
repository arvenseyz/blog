---
title: "local PV 与 cgroup 管不了的磁盘容量"
date: 2026-12-07T10:50:00+08:00
tags:
  - "Kubernetes"
  - "存储"
  - "cgroup"
  - "localPV"
categories:
  - "技术"
---

"hostPath 挂一个固定目录，不就是一个本地盘了吗？"

物理动作确实一样，但 hostPath 有一个无解的缺陷：**存储位置是节点的属性，调度器看不见**。于是出现最经典的事故：Pod 被调度到没有那块盘的节点，`DirectoryOrCreate` 静默建一个空目录，应用以为自己是全新实例。

local PV 就是 hostPath 那件事的正规化版本。而顺着"本地盘为什么没有硬配额"这条线，会碰到一个更深的问题：**cgroup 为什么能隔离 CPU、内存、IO，却隔离不了磁盘容量？**

## 一、local PV：把路径变成一种资源

```yaml
kind: PersistentVolume
spec:
  capacity: { storage: 100Gi }
  accessModes: [ReadWriteOnce]
  local: { path: /data/ssd/vol1 }
  nodeAffinity:            # 必填，API 会校验
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - { key: kubernetes.io/hostname, operator: In, values: [node-3] }
```

走完 PV/PVC 流水线之后，换来的东西：

| | hostPath | local PV |
|---|---|---|
| 调度感知 | 无 | **强制 nodeAffinity** |
| 绑定关系 | 无，多 Pod 可乱挂 | PVC↔PV 一对一，排他 |
| 生命周期 | 没人删、没人清 | `reclaimPolicy` 管理 |
| 谁能指定路径 | 任何能写 Pod 的人 | 只有能建 PV/SC 的人 |
| 数据可靠性 | 节点挂了就没了 | **完全一样** |

最后一行的意思：**local PV 提升的是可管理性，不是可靠性。**

两个必须一起配的细节：

1. 存储类的 `volumeBindingMode` 必须是 `WaitForFirstConsumer`，否则 PVC 会在没有 Pod 时就绑定到某台节点，之后 Pod 可能永远调度不上去
2. **PV 的 `capacity` 不是配额**。`100Gi` 只是绑定和调度时的声明值，实际写 300G 也照样写得进去——只有把盘写满才会报 ENOSPC

## 二、为什么 cgroup 没有"磁盘容量"控制器

cgroup v2 的控制器，执法方式只有三种：

| 资源 | 控制器 | 执法方式 | 资源性质 |
|---|---|---|---|
| CPU 时间 | `cpu.max` | **节流**：摘下运行队列，下周期再给 | 速率 |
| 内存 | `memory.max` | **回收**：丢缓存 → 换出 → OOM kill | 存量，但可回收 |
| IO 带宽 | `io.max` | **排队**：超限的 bio 挂起 | 速率 |
| 进程数 | `pids.max` | **拒绝**：fork 返回 EAGAIN | 稀缺槽位 |
| 磁盘容量 | —— | —— | 存量，**不可回收** |

规律：**cgroup 只能对"能节流"或"能回收"的资源设硬限制。** 磁盘容量两个都不满足。

**不能节流。** CPU 节流的代价只是"任务晚点跑"。而写入被卡住会持有文件系统事务、inode 锁、甚至应用层业务锁——一个持有数据库行锁的进程被配额阻塞，会把整个数据库拖死。

**不能回收。** 内存不够时内核有一套通用回收流程，不需要知道数据是谁的。磁盘上的字节是用户数据，内核既不知道能不能删，也不知道删了会出什么事故。

**归属模糊。** 就算想拦，一个字节属于哪个 cgroup 也说不清：

- 硬链接：一个 inode 两个名字
- reflink/CoW：两个文件共享同一批物理块
- 稀疏文件：`truncate -s 1T` 声明 1TB，实际占 0 块
- 进程迁移：写过文件的进程早就换了 cgroup

文件系统里能记住的身份是 inode 的 UID/GID 和 project ID——那是持久化在磁盘上的；cgroup 是进程的临时运行时属性，进程一死就没了。**cgroup 的单位是进程，磁盘容量的单位是字节，两者对不上。**

**异步回写。** `write()` 只是把数据放进 page cache 就返回成功，真正的块分配发生在几秒后的回写线程里。此时原进程可能已经退出，`ENOSPC` 报给谁？这正是 mmap 写文件遇到磁盘满时进程被 SIGBUS 打死的原因。

## 三、现实中的容量隔离：先分区，再限额

既然 cgroup 做不了，行业里怎么做的？思路都是同一句话：**与其在共享空间里按进程分额度，不如先给每组人划一块独立空间。**

| 方式 | 机制 | 粒度 |
|---|---|---|
| XFS project quota | 目录树打 project ID，`prjquota` 挂载 | 一个目录子树 |
| btrfs qgroup | 子卷配额 | 一个子卷 |
| ZFS dataset | 数据集配额 | 一个数据集 |
| LVM thin pool | 每容器一个逻辑卷 | 一个块设备 |

共同点：**都要求"这份数据在文件系统里独占一个子树或一个卷"**。一旦独占，配额就是简单的空间加法。Docker 用 overlay2 + XFS `pquota` 支持 `--storage-opt size=10G`，用的就是这个。

这条路属于 **mount namespace / 文件系统层**，不是 cgroup 层——这也解释了为什么 K8s 的 `ephemeral-storage` 只有驱逐这种软手段：它要兼容所有存储后端，而这些配额机制不是每个后端都有。

一个绝妙的对照，正好呼应 emptyDir：**`medium: Memory` 的 emptyDir 有真正的硬限额，因为 tmpfs 本质是内存，走的还是 `memory` cgroup 的计费。** 同一份数据放磁盘上 cgroup 管不了，放内存里立刻管得死死的。

## 四、有状态应用在 K8s 上的前提

用 local PV 或任何单节点存储跑数据库，必须先接受三件事：

1. **没有副本**：节点挂了数据就挂。可靠性必须由应用层提供——MySQL 主从/MGR、Kafka 多副本、ES 多分片
2. **快照不是备份**：块级快照是崩溃一致性的，不是应用一致性的。拍快照时数据库可能正写到一半，恢复要靠 redo 崩溃恢复。要应用一致性，得自己 `FLUSH TABLES WITH READ LOCK` 编排，或者干脆用 xtrabackup 这类工具
3. **快照和源盘通常在同一存储系统**：源盘被误删、账号被误操作，快照可能一起没。真正的备份必须跨故障域

## 收口

- **hostPath 是物理动作，local PV 是治理模型**：物理动作相同，后者把"谁决定、谁能用、调度是否可见"纳入了集群
- **cgroup 隔离不了磁盘容量，不是内核偷懒**：容量既不能节流也不能回收，归属还说不清；解法在文件系统层（project quota / 子卷 / 卷）
- **本地盘 + K8s 的组合，可靠性永远靠应用层**：存储层只负责"调度正确"和"删除可控"

系列导读见 [K8s 存储体系总览]({{< relref "/posts/2026-12-07-K8s存储体系总览容器没有硬盘之后" >}})。
